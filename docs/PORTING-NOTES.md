# LordOS on Artix (dinit + elogind): porting notes

How LordOS was brought up on Artix without systemd: what was tried, what each attempt showed, and what finally
worked. Written 2026-12-17, updated 2026-12-20 (parts 3 and 4 added). Environment: KVM/QEMU VM (Q35, virtio-gpu, 8 GB RAM), Artix kernel
7.3.8-artix1-1, dinit as PID 1, elogind, upstream LordOS commit `2e9f4d0` (0.8.10.1-beta). The current state and the
install steps are in the [README](../README.md); this file is the history and the reasoning.

**Outcome:** `lord-sessiond` runs as a dinit service and shows the login screen or autologins; apps, Xwayland,
Restart / Shut down, Photos, wallpaper downloads and new users all work. Part 1 below is how it was first made to
boot; part 2 is what was found afterwards.

## Part 1: getting it to boot

### How LordOS starts a session

- `lord-sessiond` runs as **root** and is a system service. It opens `/dev/dri/card1`, runs the login screen (a
  `lord-server --greeter` running as the system user `lordos-greeter`), and starts one
  `lord-server --headless 1280x800 --user <name>` per session.
- `lord-server` is the compositor. It opens DRM/KMS and evdev directly, with no libseat or libinput.
- Upstream ships a systemd unit with `Delegate=yes` and `Conflicts=getty@tty1.service`. dinit has no direct
  equivalent; sessiond builds its own cgroup tree through `/run/lordos/cgroup.sock` instead.

### What was tried, in order

| # | Attempt | What it showed | Verdict |
|---|---------|----------------|---------|
| 1 | `sudo lord-server` from a clean VT, standalone | Desktop renders; file manager, Falcon and terminal work (~633 MB) | The baseline: the compositor and apps work on Artix |
| 2 | SDDM session file, `Exec=lord-sessiond` | Black screen. SDDM runs the command as the user and sessiond refuses non-root | **Dead end.** sessiond is a system service, not a display-manager session |
| 3 | SDDM `wayland-session` wrapper exporting `DBUS_SESSION_BUS_ADDRESS` | No effect; sessiond is not started by SDDM | Irrelevant to LordOS |
| 4 | dinit service plus wrapper creating `/run/user/1000` | Plumbing works; the `no /run/user/1000` log line goes away once the directory exists before sessiond starts | Needed, but not the blocker |
| 5 | PAM stack with `session include system-login` (the pattern from the `cutefish-dm` package) | Correct for Artix, but sessiond only calls `pam_authenticate`, never opens a PAM session | Kept; the scripts create `/run/user/<uid>` |
| 6 | A script to free the DRM device (stop SDDM, kill Xorg/kwin, terminate sessions) | Still `--headless`. It ran from a logged-in VT while a Plasma session and SDDM kept restarting | **Contaminated test** |
| 7 | Hypothesis: sessiond must call logind `TakeDevice` | `fuser` later showed sessiond itself holds the card and the session has DRM master | **Wrong.** No logind session is involved |
| 8 | Boot straight into the dinit service with no Plasma/SDDM session running | Desktop appeared, first frame about 12 s after boot | The first working state |

### What was misread

The primer's diagnosis was that `--headless` meant lord-server could not get DRM master because elogind held the
card, and that sessiond needed a `TakeDevice` patch. That was wrong:

- `--headless 1280x800` is just how sessiond starts every session. The log reports the session's
  `first frame on the monitor`, and `fuser` shows `lord-sessiond` holding `card1` and `lord-server` holding it with
  master (`F...m`).
- With a clean boot, `loginctl list-sessions` is empty. elogind does not hold the card at all.
- The earlier failures were most likely caused by competing sessions (Plasma, SDDM, a logged-in VT) holding the
  display. That fits the evidence; it was not proven by removing each one separately.

### The three fixes that made it boot properly

1. **Boot into LordOS with nothing else holding the display.** Disable SDDM and start `lordos` as the session.
2. **A session bus.** `lordos-dbus` creates `/run/user/<uid>` and runs a user `dbus-daemon` on it.
3. **A one-line cgroup fix** (`dinit-service-root.patch`). Every dock or start-menu launch was refused with
   `cgroup: lord-sessiond refused app-lordos-<app>.scope: err not in the session leaf`, and Xwayland exited 126.
   Sessiond only accepts a placement request from a process whose cgroup equals
   `<service root>/lordos-session-<uid>/server` (`cgroup_place_serve()` in `server/src/sec/cgroup.c`). The service
   root comes from `cgroup_self()`, which caches its first answer. Most likely, under dinit the cached path is `/`,
   so the expected path begins with `//`. Stripping trailing slashes removed all the symptoms. The exact expected
   string was never captured, so the cause is inferred; the fix is verified.

After fixes 2 and 3 the first frame appears about 5.8 s after boot, instead of about 12 s. The 5 s wait for a
session bus in the old logs was probably the difference; it was not measured separately.

## Part 2: what was found after it booted

These were found one at a time by using the desktop and reading the per-user logs in
`/var/log/lordos/users/<user>/` and the source. Most are the same kind of problem: upstream assumes systemd, apt
or a Debian-style install.

### Restart and Shut down did nothing (`dinit-power.patch`)

The menu shows its message and `lord-sessiond.log` says `reboot requested by <user>`, then nothing. In
`power()` (`server/src/remote/sessiond.c`) sessiond runs `/usr/bin/systemctl reboot|poweroff|suspend`. There is no
`systemctl` on Artix, so the `execve` fails silently. The patch runs `/usr/lib/lordos/bin/lordos-power` instead,
which calls `loginctl reboot|poweroff|suspend` and falls back to `/usr/bin/reboot` / `poweroff`. Verified. Sleep is
mapped the same way and was not tested.

### Photos: "media helper (lord-media) is not available"

Greyed-out File menu items, empty preview, and that message. The package built only `lord-server` and
`lord-sessiond`. Upstream ships about 35 helper programs in `/usr/lib/lordos/bin` (media, documents, OCR, mail,
themes and others); its packaging script notes that a package without one of them loses that feature. The PKGBUILD
now builds 37 of them, one target at a time with `make -k`, and prints a warning for any that fails. Left out on
purpose: the ones that touch the system (`lord-netd`, `lord-pkexec`,
`lord-autoinstall`), the ones that need a model download, and `lord-rdesk` (needs `freerdp`). Verified: Photos works.

### Wallpaper download: "Invalid argument"

The download is a root helper that reads its catalog from `/usr/share/backgrounds/lordos/motion.json`
(`server/src/hw/wallpaper_admin.c`) and requires it to be root-owned. The package had put the wallpapers only under
`/usr/lib/lordos/assets/wallpapers`. Upstream's Debian packaging installs the pictures, thumbnails and
`motion.json` in `/usr/share/backgrounds/lordos` and links the assets folder to it; the PKGBUILD does the same.
The exact failing call was not traced; the fix is verified.

### `lordos-mcp` did not compile (`mcp-call-once.patch`)

`src/cli/lordosmcp.c:111: error: conflicting types for 'call_once'`. A static function of that name clashes with
the one declared by `<threads.h>` on current glibc. Renamed to `dbus_call_once` (three places). It builds; the
connector itself has not been exercised.

### A new user could not log in (`dinit-user-runtime.patch`)

A user created in Settings > Users was listed at the login screen but the desktop never came up. What was checked,
in order:

1. `/etc/shadow` had a `$y$` hash and `/home/<user>` existed, and `su - <user>` accepted the password, so Settings had
   created the account correctly.
2. The login code only needs a normal uid and a real shell, then compares the password with `crypt_r()`.
3. After the password check, `sd_session_get()` (`server/src/remote/sess.c`) runs
   `systemctl start user@<uid>.service`, then starts the session only if `/run/user/<uid>` exists. On systemd that
   unit creates the folder. Here nothing did, except for `kev`, whose folder `lordos-start` creates at boot.
4. A first fix (run a script instead of `systemctl`, creating the folder and the user's bus) got past that check:
   the log changed to `new session for test`. But the new session's compositor log then said
   `unable to open lockfile /run/user/1001/wayland-N.lock`, and sessiond gave up after 20 s.
5. Running the script by hand under `sh -x` showed every step succeed and the folder gone straight afterwards.
   The script had started the bus with `runuser`, which opens a PAM session. On Artix that registers a login with
   elogind; when `runuser` returned, the user had no sessions left and elogind removed `/run/user/<uid>`. (This is
   the explanation that fits; it could not be reproduced in the sandbox used to prepare the fix, which has no
   elogind.) `kev` was never affected because `lordos-dbus` keeps its `runuser` alive. The earlier
   `su - <user>` check had presumably done the same.
6. Starting the bus with `setpriv` (no PAM, no logind session) fixed it. Verified with a second user (uid 1001).

### Lessons

- **Read the per-user logs first.** `/var/log/lordos/users/<user>/apps/<app>.log` and `compositor.log` said what was
  wrong in the Wayland-socket, helper and cgroup cases.
- **grep upstream for systemd.** `grep -rn 'systemctl\|loginctl' server/src` finds the places that need a mapping.
  Some are not mapped yet (see below).
- **Compare with upstream's packaging.** `tools/iso/mkdeb.sh` lists what a working install contains: helpers,
  wallpapers, data folders. Missing files there explain "not available" messages.
- **Do not test with `su` or `runuser`.** They open PAM sessions and change what elogind does.
- **Check a fix by effect.** A patch that makes the symptom go away does not prove the guessed cause; the notes above
  say which causes are inferred.

## Part 3: replaying it on a fresh VM, and one feature that was parked

### What a fresh Artix VM showed

The old VM had accumulated state, so the repo had never been built from nothing. Replaying the README on a fresh VM
found these, in order:

1. **`git` is not in `base-devel`.** The README now lists it.
2. **`There are 128 providers available for tessdata`.** `tesseract` needs one tessdata package and pacman asks which;
   it only never asked on the old VM because `tesseract-data-eng` was already installed. The PKGBUILD now depends on
   `tesseract-data-eng`.
3. **`lord-sessiond needs libsrtp2 and usrsctp ... Stop`.** The Makefile asks `pkg-config` for `usrsctp`; Artix's
   `libusrsctp` has no `usrsctp.pc`. `prepare()` wrote one, but `build()` never looked at it, so the build only worked
   where an earlier install had left a copy in `/usr/lib/pkgconfig`. `build()` now sets `PKG_CONFIG_PATH`.
4. **`dinitctl disable sddm` / `enable lordos` act immediately.** From inside a live desktop that ends the session and
   starts LordOS on top of it. `dinitctl --offline` edits `/etc/dinit.d/boot.d` without touching running services.

### Per-app network restriction (`lord-netperm`): first attempt, parked (second attempt in part 6)

Settings > Privacy > App network access says "The lord-netperm service is not running: rules are saved but not
enforced". What was learned about it:

- `lord-netperm` is a root service that enforces the rules with cgroup BPF programs. It builds with `clang` (without
  it, it still builds but enforces nothing; the build prints a warning).
- It hard-codes systemd's cgroup layout: it attaches to `system.slice/lordos.service` and treats the cgroup four levels
  below the root as an app scope (`SCOPE_LEVEL` 4, in `server/src/netperm/`). Under dinit, `lord-sessiond` runs at the
  cgroup root, so it would find no sessions.
- The depth is a runtime setting, not baked into the BPF code, so the chosen route was not to patch netperm but to give
  LordOS the systemd layout: `lordos-start` created `system.slice/lordos.service`, moved itself in before starting
  sessiond, and a dinit service ran `lord-netperm`.
- **Result: it broke the VM**, which had to be restored. The cause was not diagnosed. Candidates are the cgroup move in
  `lordos-start` (it changes where every session and app scope is created) and the BPF programs themselves, but neither
  was tested alone.
- If it is retried: take a VM snapshot first, change the cgroup layout on its own and confirm apps and Xwayland still
  start, and only then add `lord-netperm`.

## Part 4: the other Settings pages

After the replay on a fresh VM the remaining pages were checked one by one. Each message was looked up in
`assets/locales/en/errors.json` and then in the C code that raises it.

- **Remote desktop** ("needs the LordOS session service"): `sessiond_pid()` in `remote_admin.c` runs
  `systemctl show --property=MainPID lordos.service`. Replaced by `lordos-mainpid` (`pgrep -o -x lord-sessiond`; the
  oldest of the two sessiond processes is the one dinit started). The switch now turns on and shows the address.
- **Cloud** ("engine lordos-rclone isn't installed"): the page expects an rclone at `/usr/lib/lordos/rclone/rclone`.
  Upstream builds its own package for it. Linking Artix's `rclone` (1.76.1, upstream asks for 1.75.2 or newer) there
  makes the page list providers; none were tried.
- **Web Apps**: `lord-web` is the WPE WebKit runtime; it is built only when the WPE development files are found. Artix
  has a single `wpewebkit` package (2.54.5 at the time), no separate `libwpe` or `wpebackend-fdo`, and adding it as a
  dependency was enough for the build to produce `lord-web`.
- **Date and time, automatic time** ("code 127", then "code 1"): `hw_admin.c` runs `timedatectl set-ntp`. A wrapper
  (`lordos-timedatectl`) now starts or stops the NTP service with `dinitctl`, and tolerates "already enabled", which
  `dinitctl` reports as an error. The toggle still does not hold. The page reads the state over D-Bus from systemd's
  timedated (`org.freedesktop.timedate1`), which does not exist here; that is the likeliest reason, not a confirmed one.
- **Updates, Flathub, AI "open brain", the store's "get web app"**: all print "There is no package list yet" or "no
  package sources (/etc/apt/sources.list.d)". They are built on apt's package lists. Out of scope without a pacman
  backend.
- **Android**: the 404 is the Android add-on (LordOS-bridge), still in progress upstream.
- **Photos looked broken after a system update** and was not: ~/Pictures was empty on the fresh VM, so the library had
  nothing selected and File > Open was greyed out. An `ldd` check had found no missing library.

### The fan service, and a pattern in the breakages

`lord-fand` (Settings > Cooling) was left out because it is a root service, and the page says "The fan service
(lord-fand) is not running". A build that added it as a dinit service, with `waits-for = lord-fand` in
`lordos.dinit`, plus the time fix and `lord-web`, left the VM unbootable (a screen of errors on the console and a menu
of retry, abort, reboot or shutdown); the VM had to be restored. Rebuilding with the time fix and `lord-web` but
without the fan part worked. By elimination the cause is the fan service or the way it was wired into boot; it was not
diagnosed further. The earlier network-filter attempt had the same shape: a new root service and a `waits-for` line in
`lordos.dinit`. A disk-full theory was checked and rejected (17 GB free).

Working rules that came out of this: snapshot the VM before every build, change one risky thing at a time, never make
`lordos.dinit` wait for something new until the service has been started by hand and shown to be harmless, and keep
the changes that cannot affect booting (a script that only runs on demand) separate from the ones that can.

## Packaging and build facts

- `libgbm`, `libegl` and `libgles` come from `mesa`; `libcrypt` is `libxcrypt`. Debian's `libsrtp2` is Artix's
  `libsrtp`, and `libusrsctp-dev` is `libusrsctp` (minus the pkg-config file).
- Artix's `libusrsctp` has no `usrsctp.pc`. The Makefile (around line 1632) skips `lord-sessiond` unless
  `pkg-config --exists usrsctp` succeeds, so the PKGBUILD creates the file.
- `npm install` prints a blocked esbuild postinstall warning; the theme build works anyway.
- `lord-sessiond` references both `login` and `lordos` as PAM service names; which one is used for which call was
  never confirmed.
- Package files that already exist by hand (`/etc/pam.d/lordos`, `usrsctp.pc`, sessiond) conflict with pacman: remove
  them first or install with `--overwrite`. Dinit files in `backup=` arrive as `.pacnew` if a copy exists, which left
  the system pointing at deleted `/usr/local/bin` scripts once.
- `dinitctl reload <service>` is required after editing a service file; `restart` alone keeps the old definition.

### Build and test items that are not in the package

These came up while building the upstream test suites. None affects the installed package.

- `wlfuzz-client` needs `-lm` added to its link line.
- The `xdg-activation-v1` client protocol files for `wlfuzz-client`, `handoff-client` and `droidact-client` had to be
  generated by hand; the rule is in `mk/web.mk` but is not reached for those targets.
- `cube-test` overflowed `faces[CUBE_FACES_MAX]` when `req(10, ...)` was called; clamping the loop fixed it.
- Suites that passed: bidi (18 checks), ime, shape, sign (64/64), cube (1189/1189 after the clamp).
- Upstream compiler warnings worth reporting: `X509_get_subject_name` discards `const` (`rtc.c`, `sessiond.c`), and
  `SSL_set1_host` is deprecated in OpenSSL 4.0.

## Left over from the early attempts (not needed)

- `/usr/share/wayland-sessions/lordos.desktop` (the dead end in step 2)
- `/usr/local/share/sddm/scripts/wayland-session` and the `SessionCommand=` line in `/etc/sddm.conf`
- `/etc/dinit.d/lordos.env` (never referenced by the final service)
- A hand-made copy of LordOS under `/usr/local/lib/lordos` (about 3,800 files); moving it aside changed nothing
- A script for freeing the DRM device

## Part 5: fan control

`lord-fand` is now built by the PKGBUILD and runs as its own dinit service (`depends-on = local.target`), through
`lord-fand-start`, which hands the fans back with `lord-fand --restore` when the daemon stops. `lordos` does not wait
for it. It was first started by hand, then enabled with `dinitctl --offline enable lord-fand`. This replaces the
parked state described in part 4. In a VM the Cooling page says the firmware cools the computer, and the warning is
gone. Fan control on real hardware is untested.

A full replay of the README on a fresh VM, from GitHub alone, worked with pkgrel 14.

## Part 6: per-app network restriction, second attempt

Checked first on the running VM: `lord-sessiond` runs in `/supervisor` at the cgroup root and the sessions are
`/lordos-session-1000/<app>.scope`, so app scopes are at level 2, not level 4. The kernel has `BPF_SYSCALL`,
`CGROUP_BPF`, `BPF_LSM` and BTF. `clang` was not installed.

This time the cgroup layout was left alone and `lord-netperm` was changed to fit it (`netperm-dinit-layout.patch`, a few
lines in `server/src/netperm/netperm.c`): no `system.slice/lordos.service` path, `SVC_LEVEL` 0 so scopes are at level 2,
`USER_LEVEL` 62 (there is no `user.slice` union under dinit), and the programs attach to the cgroup root. The BPF
programs allow everything unless an app has a rule, and they are links that detach when the service exits, so a failure
should leave everything allowed. The PKGBUILD now has `clang` as a build dependency, builds `lord-netperm`, and
installs `lord-netperm-start` and a dinit service (`depends-on = local.target`, no restart) that is enabled
separately.

What was tested, in order: started by hand (11 programs attached); Falkon blocked by a "block all except" rule and then
working again when it was removed; blocklists loaded; stopped by hand; then enabled with
`dinitctl --offline enable lord-netperm` and rebooted. It started at boot and the rule was still enforced.

Limits and oddities: blocklists are capped at 600,000 domains in total (`FWL_MAX_DOMAINS`), and a selection over that is
rejected with "too many entries" while the previous lists stay. The log line "attached to  (scopes at level 2)" has an
empty name because the cgroup path is empty now; cosmetic. The cause of the first failure was never diagnosed; changing
the layout is the likeliest, since this version leaves it alone and works. Real hardware is untested.

## Open items

- **Settings > Updates** is apt-only; a pacman backend does not exist.
- **Other `systemctl` calls** in `server/src/remote`: the SSH toggle (`ssh_admin.c`), remote-desktop status
  (`remote_admin.c`), and stopping `lordos-text-login.service` (`sessiond.c`). Not mapped, not tested.
- **PAM session.** Sessiond does not open one, so logind does not know the user (`lock: not in a logind session`).
  The `cutefish-dm` package shows the Artix PAM stack for this; the patch would add `pam_open_session` /
  `pam_close_session` around a session. Not done.
- Sleep / suspend, and the `lordos-net-terminal.scope` refusal seen before the cgroup fix, have not been re-checked.
- `lordos-start` and `lordos-dbus` still hard-code `kev` / uid 1000. They may be redundant now that
  `lordos-user-runtime` exists; not tested.
- Other data files from upstream's Debian packaging may still be missing.
- Bare metal, other GPUs and multiple seats are untested.
- Settings > Date and time: turning automatic time on starts `chronyd`, but the switch does not reflect it. The page
  reads `org.freedesktop.timedate1` over D-Bus (`server/src/hw/hw.c`), which is a systemd service. Left as is.
- Remote desktop and Cloud switch on, but no remote connection and no cloud login were tried.
