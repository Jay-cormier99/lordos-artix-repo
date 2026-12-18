# LordOS on Artix (dinit + elogind): porting notes

How LordOS was brought up on Artix without systemd: what was tried, what each attempt showed, and what
finally worked. Written 2026-12-17 from the debugging primer and the sessions that followed. Environment:
KVM/QEMU VM (Q35, virtio-gpu, 8 GB RAM), Artix kernel 7.3.8-artix1-1, dinit as PID 1, elogind, upstream
LordOS commit `2e9f4d0` (0.8.10.1-beta).

**Outcome:** `lord-sessiond` runs as a dinit service, autologins, and shows the desktop. Apps launch from the
dock and start menu, and Xwayland works. The three changes that made the difference are at the end of the
timeline. The install steps are in the README.

## How LordOS starts a session

- `lord-sessiond` runs as **root** and is a system service. It opens `/dev/dri/card1`, runs the login screen
  (a `lord-server --greeter` running as the system user `lordos-greeter`), and starts one
  `lord-server --headless 1280x800 --user <name>` per session.
- `lord-server` is the compositor. It opens DRM/KMS and evdev directly, with no libseat or libinput.
- Upstream ships a systemd unit with `Delegate=yes` and `Conflicts=getty@tty1.service`. There is no direct
  equivalent in dinit; sessiond builds its own cgroup tree through `/run/lordos/cgroup.sock` instead.

## What was tried, in order

| # | Attempt | What it showed | Verdict |
|---|---------|----------------|---------|
| 1 | `sudo lord-server` from a clean VT, standalone | Desktop renders; file manager, Falcon and terminal work (~633 MB) | The baseline: the compositor and apps work on Artix |
| 2 | SDDM session file, `Exec=lord-sessiond` | Black screen. SDDM runs the command as the user and sessiond refuses non-root | **Dead end.** sessiond is a system service, not a display-manager session |
| 3 | SDDM `wayland-session` wrapper exporting `DBUS_SESSION_BUS_ADDRESS` | No effect; sessiond is not started by SDDM | Irrelevant to LordOS (harmless for a Plasma fallback) |
| 4 | dinit service plus wrapper creating `/run/user/1000` | Plumbing works; the `no /run/user/1000` log line goes away once the directory exists before sessiond starts | Needed, but not the blocker |
| 5 | PAM stack with `session include system-login` (the pattern from the Cutefish port) | Correct for Artix, but sessiond only calls `pam_authenticate`, never opens a PAM session, so nothing creates `/run/user/1000` | Kept, but the wrapper does the real work |
| 6 | A script to free the DRM device (stop SDDM, kill Xorg/kwin, terminate sessions) | Still `--headless`. It ran from a logged-in VT while a Plasma session and SDDM kept restarting | **Contaminated test.** See "What was misread" |
| 7 | Hypothesis: sessiond must call logind `TakeDevice` | `fuser` later showed sessiond itself holds the card and the session has DRM master | **Wrong.** No logind session is involved at all |
| 8 | Boot straight into the dinit service with no Plasma/SDDM session running | Desktop appeared, first frame about 12 s after boot (earlier boots into the login screen took about 9 s) | The first working state |

## What was misread

The primer's one-sentence diagnosis was that `--headless` meant lord-server could not get DRM master because
elogind held the card, and that sessiond needed a `TakeDevice` patch. That was wrong:

- `--headless 1280x800` is just how sessiond starts every session. The log reports the session's
  `first frame on the monitor`, and `fuser` shows `lord-sessiond` holding `card1` and `lord-server` holding it
  with master (`F...m`).
- With a clean boot, `loginctl list-sessions` is empty. elogind does not hold the card at all.
- The earlier failures were most likely caused by competing sessions (Plasma, SDDM, a logged-in VT) holding the
  display. This is the explanation that fits the evidence; it was not proven by removing each one separately.

## The three fixes that made it work

1. **Boot into LordOS with nothing else holding the display.** Disable SDDM (`dinitctl disable sddm`) and start
   `lordos` as the session. SDDM can come back if it was already running; reboot, or stop it and kill Xorg/kwin.
2. **A session bus.** Nothing created `/run/user/1000/bus` once Plasma was gone, so sessiond logged
   `no session bus ... the session starts without it`. The `lordos-dbus` service creates the directory and runs a
   user `dbus-daemon` on that path; `lordos` depends on it.
3. **A one-line cgroup fix** (`lordos/dinit-service-root.patch`). Every dock or start-menu launch was refused:

   ```
   cgroup: lord-sessiond refused app-lordos-firefox.scope: err not in the session leaf
   apps: could not place the app in its own scope: not launched
   xwayland: could not enter lordos-xwayland.scope: not started
   ```

   Sessiond only accepts a placement request from a process whose cgroup equals
   `<service root>/lordos-session-<uid>/server` (`cgroup_place_serve()` in `server/src/sec/cgroup.c`). The
   service root comes from `service_root()` and `cgroup_self()`, which caches its first answer. Most likely, under
   dinit the cached path is `/`, which makes the expected path begin with `//`. Stripping trailing slashes in
   `service_root()` removed all three symptoms. The exact expected string was never captured, so the cause is
   inferred; the fix is verified.

After fixes 2 and 3 the first frame appears about 5.8 s after boot, instead of about 12 s. The 5 s wait for a
session bus that showed in the old logs was probably the difference; it was not measured separately.

## Packaging and build facts

- `libgbm`, `libegl` and `libgles` come from `mesa`; `libcrypt` is `libxcrypt`. Debian's `libsrtp2` is Artix's
  `libsrtp`, and `libusrsctp-dev` is `libusrsctp` (minus the pkg-config file).
- Artix's `libusrsctp` has no `usrsctp.pc`. The Makefile (around line 1632) skips `lord-sessiond` unless
  `pkg-config --exists usrsctp` succeeds, so the PKGBUILD creates the file.
- `npm install` prints a blocked esbuild postinstall warning; the theme build works anyway.
- `lord-sessiond` references both `login` and `lordos` as PAM service names; which one is used for which call
  was never confirmed.
- Package files that already exist by hand (`/etc/pam.d/lordos`, `usrsctp.pc`, sessiond) conflict with pacman:
  remove them first or install with `--overwrite`. Dinit files in `backup=` arrive as `.pacnew` if a copy exists.
- `dinitctl reload <service>` is required after editing a service file; `restart` alone keeps the old definition.

### Build and test items that are not in the package

These came up while building the upstream test suites. None of them affects the installed package.

- `wlfuzz-client` needs `-lm` added to its link line.
- The `xdg-activation-v1` client protocol files for `wlfuzz-client`, `handoff-client` and `droidact-client` had
  to be generated by hand; the rule is in `mk/web.mk` but is not reached for those targets.
- `cube-test` overflowed `faces[CUBE_FACES_MAX]` when `req(10, ...)` was called; clamping the loop to
  `CUBE_FACES_MAX` fixed it.
- Suites that passed: bidi (18 checks), ime, shape, sign (64/64), cube (1189/1189 after the clamp).
- Upstream compiler warnings worth reporting: `X509_get_subject_name` discards `const` (`rtc.c`, `sessiond.c`),
  and `SSL_set1_host` is deprecated in OpenSSL 4.0.

## Left over from the early attempts (not needed)

These existed on the original VM and are not part of the working setup:

- `/usr/share/wayland-sessions/lordos.desktop` (the dead end in step 2)
- `/usr/local/share/sddm/scripts/wayland-session` and the `SessionCommand=` line in `/etc/sddm.conf`
- `/etc/dinit.d/lordos.env` (never referenced by the final service)
- A hand-made copy of LordOS under `/usr/local/lib/lordos` (about 3,800 files), not used by the running session
- A script for freeing the DRM device

## Open items

- The login screen: autologin was used for the first working desktop. Tested 2026-12-18 with autologin off:
  the greeter appears and logging in as the user works. User switching and other users are untested.
- Another user: the wrapper scripts create `/run/user/1000` and run the bus as `kev`, so a second user would
  have no session bus.
- Bare metal, other GPUs and multiple seats are untested.
- Whether the `lordos-net-terminal.scope` refusal seen before the fix is also gone.
- A clean-VM install has not been run from the README yet.
