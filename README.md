# lordos-artix-repo

[LordOS](https://github.com/lordbasex/LordOS) running on **Artix Linux with dinit and elogind**, no systemd.

LordOS is written for systemd: its session manager `lord-sessiond` ships with a systemd unit, and several features
shell out to `systemctl`. This repo packages LordOS for Artix with dinit services, a PAM stack that works there,
a session bus, and a handful of small patches for the places where upstream assumes systemd, apt or an older glibc.

**Status (2026-12-21):** a working proof of concept, tested in one KVM/QEMU VM (Q35, virtio-gpu, Artix kernel
7.3.10-artix1-1) against upstream commit `2e9f4d0` (reports itself as LordOS 0.8.10.1-beta). Package version
`0.8.10.1-15`. Not tested on bare metal. The install steps below were replayed on a fresh Artix VM from this
repository alone (package `-14`): it built, booted, and `lordos`, `lordos-dbus`, `lord-fand` and `elogind` were running.

Verified in that VM:

- dinit starts `lord-sessiond`; the desktop is on screen about 6 s after the kernel starts
- login screen, and optional autologin
- dock and start-menu launching (Firefox, Falcon), and X11 apps through Xwayland
- Restart and Shut down from the menu
- Photos (needs `lord-media`), Settings > Wallpaper > Download and use
- a user created in Settings > Users can log in
- Settings > Sharing > Remote desktop switches on and shows the address (a connection was not tried)
- Settings > Cloud lists the providers (none tried)
- the Web Apps runtime is installed (opening a web app was not tried)
- Photos shows what is in `~/Pictures`; with an empty folder File > Open is greyed out, which is not a fault
- `lord-fand` runs as its own service; Settings > Cooling says the firmware cools the computer (a VM has no fan to drive)

The history of how each of these was found is in [docs/PORTING-NOTES.md](docs/PORTING-NOTES.md).

## Layout

```
lordos/
├── PKGBUILD                     builds lord-server, lord-sessiond and the helper programs, themes and assets
├── dinit-service-root.patch     cgroup fix: dock and start-menu launches were refused
├── dinit-power.patch            Restart / Shut down: sessiond ran /usr/bin/systemctl
├── dinit-user-runtime.patch     new users could not log in: nothing created /run/user/<uid>
├── dinit-settings.patch         Settings: remote desktop (systemctl show) and automatic time (timedatectl)
├── mcp-call-once.patch          lordos-mcp did not compile on current glibc
├── lordos.dinit                 -> /etc/dinit.d/lordos        (lord-sessiond, as root)
├── lordos-dbus.dinit            -> /etc/dinit.d/lordos-dbus   (session bus for the autologin user)
├── lordos-start                 -> /usr/lib/lordos/bin/       (creates /run/user/<uid>, execs lord-sessiond)
├── lordos-dbus                  -> /usr/lib/lordos/bin/       (runs dbus-daemon as the user)
├── lordos-power                 -> /usr/lib/lordos/bin/       (reboot / poweroff / suspend via elogind)
├── lordos-user-runtime          -> /usr/lib/lordos/bin/       (runtime folder and bus for any user at login)
├── lordos-mainpid               -> /usr/lib/lordos/bin/       (prints the process ID of lord-sessiond)
├── lord-fand.dinit              -> /etc/dinit.d/lord-fand     (fan daemon; installed but not enabled)
├── lord-fand-start              -> /usr/lib/lordos/bin/       (runs lord-fand, gives the fans back when it stops)
└── lordos-timedatectl           -> /usr/lib/lordos/bin/       (set-ntp and set-time without timedatectl)
```

The PKGBUILD also generates `/usr/lib/pkgconfig/usrsctp.pc` (Artix's `libusrsctp` has no pkg-config file) and
`/etc/pam.d/lordos`, and installs the wallpapers under `/usr/share/backgrounds/lordos`.

## Install

```sh
sudo pacman -S --needed base-devel git
git clone https://github.com/Jay-cormier99/lordos-artix-repo && cd lordos-artix-repo/lordos
makepkg -si          # downloads the pinned upstream commit (about 490 MB), runs npm install, compiles
```

`makepkg` installs the other build and runtime dependencies itself (`nodejs`, `npm`, `wayland-protocols`, `ffmpeg`,
`libva`, `poppler-glib`, `libarchive`, `tesseract`, `tesseract-data-eng`, `pipewire`, `libsrtp`, `libusrsctp` and
others). Then make LordOS the session and reboot:

```sh
sudo dinitctl --offline disable sddm     # or whichever display manager you use; do not run two sessions
sudo dinitctl --offline enable lordos
sudo dinitctl --offline enable lord-fand   # fan control, its own service
sudo dinitctl --offline enable lord-netperm   # per-app network rules, its own service
ls /etc/dinit.d/boot.d | grep -E 'sddm|lordos|lord-fand'     # lordos and lord-fand listed, sddm not
sudo reboot
```

Use `--offline`. Plain `dinitctl disable` stops the service at once (it would end your desktop session) and plain
`dinitctl enable` starts it at once (LordOS would start on top of the running session). `--offline` only changes what
starts at boot, so it is safe to run from inside a live desktop.

Optional, for X11 apps and something to test with: `sudo pacman -S --needed xorg-xwayland firefox`. (Not yet
verified on a VM that never had Plasma installed.)

Optional, for Flathub in the Store (Settings > Flatpak, then Store > Flathub):

```sh
sudo pacman -S --needed flatpak
```

The Store keeps its Flathub remote in your user's Flatpak, not the system one. If the Flathub page says
`Remote "flathub" not found`, add it once as your normal user (no `sudo`; this is the command the Store itself runs):

```sh
flatpak remote-add --user --if-not-exists --from flathub /usr/lib/lordos/assets/flatpak/flathub.flatpakrepo
```

Close and reopen the Flathub page; the catalogue loads (about 3000 apps), and installing and removing an app worked.

You get the LordOS login screen. For autologin, put `AUTOLOGIN=youruser` in `/etc/lordos/session.conf`
(comment it out again to return to the login screen).

### Your user name and uid

`lordos-start` and `lordos-dbus` still create `/run/user/1000` and its bus for the user `kev`. Users who log in
through the login screen are handled by `lordos-user-runtime` for any uid, so the two `kev` files only matter for
boot-time autologin. To change them, edit before building and refresh the checksums:

```sh
sed -i 's/kev/youruser/g; s#/run/user/1000#/run/user/YOURUID#g' lordos-start lordos-dbus
updpkgsums            # from pacman-contrib
```

Whether they can be dropped entirely now that `lordos-user-runtime` exists has not been tested.

### Replacing a hand-made setup

If you already created `/etc/dinit.d/lordos` by hand, pacman keeps your copy and writes the packaged one as
`.pacnew` (these files are in `backup=`). Move the new ones into place, remove old leftovers, and reload:

```sh
sudo mv /etc/dinit.d/lordos.pacnew /etc/dinit.d/lordos
sudo mv /etc/dinit.d/lordos-dbus.pacnew /etc/dinit.d/lordos-dbus
sudo rm -f /usr/local/bin/lordos-start /usr/local/bin/lordos-dbus /usr/share/wayland-sessions/lordos.desktop
sudo dinitctl reload lordos
```

A hand-made copy of LordOS under `/usr/local/lib/lordos` was not needed: moving it aside changed nothing.
Files you created by hand that the package also installs (`/etc/pam.d/lordos`, `usrsctp.pc`) must be removed
first, or install with `pacman -U --overwrite '<file>'`.

## How it works on Artix

- **`lord-sessiond` is a root system service, not a display-manager session.** It opens `/dev/dri/card1` itself,
  runs the login screen, and starts one `lord-server --headless 1280x800 --user <name>` per session. No logind
  session is involved (`loginctl list-sessions` shows none).
- **Nothing else may hold the display.** Disable SDDM and any other display manager.
- **Session bus.** `lordos-dbus` runs a user `dbus-daemon` on `/run/user/<uid>/bus` for the autologin user, and
  `lordos-user-runtime` does the same on demand for any user at login.
- **PAM.** `/etc/pam.d/lordos` includes `system-login` for the session stage (where Artix keeps `pam_elogind` and
  `pam_rundir`), the same as the `cutefish-dm` package. `lord-sessiond` only calls `pam_authenticate` and never opens
  a PAM session, which is why `/run/user/<uid>` has to be created by the scripts here.
- **cgroups.** Sessiond builds its own tree (`/lordos-session-<uid>/server`) over `/run/lordos/cgroup.sock`; no
  systemd `Delegate=yes` is needed once the cgroup patch is applied.

## What this repo changes, and why

Every row is something that did not work on Artix, how it showed up, and what fixed it.

| Symptom | Cause | Fix | Verified |
|---|---|---|---|
| Dock and start-menu icons do nothing; Xwayland exits 126. Log: `cgroup: lord-sessiond refused app-lordos-<app>.scope: err not in the session leaf` | `cgroup_self()` caches its first answer; under dinit that is `/`, so the expected session path starts with `//` | `dinit-service-root.patch` strips trailing slashes in `service_root()` | the patch removes the symptoms; the cause is inferred from the code |
| No session bus; `no session bus at /run/user/1000/bus` in the sessiond log | Nothing starts a user `dbus-daemon` without Plasma | `lordos-dbus` service | yes |
| Restart and Shut down show a message and do nothing | `lord-sessiond` runs `/usr/bin/systemctl reboot` / `poweroff`; Artix has no `systemctl` | `dinit-power.patch` runs `lordos-power`, which calls `loginctl` (falling back to `reboot` / `poweroff`) | yes |
| Photos: File menu greyed out, no preview, "media helper (lord-media) is not available" | The package built only `lord-server` and `lord-sessiond`, not the helper programs the apps start | PKGBUILD builds and installs 34 helpers (list in the PKGBUILD) | yes |
| Settings > Wallpaper > Download and use: "Invalid argument" | The root download action reads `/usr/share/backgrounds/lordos/motion.json`; the package put the wallpapers only under `/usr/lib/lordos/assets` | PKGBUILD installs them in `/usr/share/backgrounds/lordos` and links `assets/wallpapers` to it, as upstream's Debian package does | yes |
| A user created in Settings > Users appears at login but the desktop never starts | Before a session, sessiond runs `systemctl start user@<uid>.service` and starts the session only if `/run/user/<uid>` exists | `dinit-user-runtime.patch` runs `lordos-user-runtime`: creates the folder and starts that user's bus with `setpriv` | yes (user uid 1001) |
| `lordos-mcp` fails to build | A static `call_once()` clashes with the one in `<threads.h>` on current glibc | `mcp-call-once.patch` renames it | builds; not exercised |
| Settings > Sharing > Remote desktop: "needs the LordOS session service" | lord-server asks `systemctl show lordos.service` for the process ID of lord-sessiond | `dinit-settings.patch` runs `lordos-mainpid` (`pgrep -o -x lord-sessiond`) | the switch turns on and shows the address; no connection tried |
| Settings > Cloud: "engine (lordos-rclone) isn't installed" | The page needs an rclone at `/usr/lib/lordos/rclone/rclone`; upstream ships its own package | the PKGBUILD depends on Artix's `rclone` (1.76.1; upstream asks for 1.75.2 or newer) and links it there | the page lists providers; none tried |
| Settings > Web Apps: "the lordos-web package isn't installed" | The WPE WebKit runtime `lord-web` was not built | the PKGBUILD builds `lord-web` and depends on `wpewebkit` | the message is gone; opening a web app not tried |
| Settings > Date and time: automatic time, "code 127" | It runs `/usr/bin/timedatectl set-ntp`, which does not exist | `dinit-settings.patch` runs `lordos-timedatectl`, which starts or stops the NTP service with `dinitctl` | the command works (`set-ntp true` exits 0 and `chronyd` runs), but the switch on the page does not hold. The page reads its state from `org.freedesktop.timedate1` over D-Bus (`server/src/hw/hw.c`), which is a systemd service Artix lacks; not worked around |
| Settings > Cooling: yellow "The fan service (lord-fand) is not running" | The package never built `lord-fand` | The PKGBUILD builds it and installs `lord-fand-start` and a dinit service that is enabled separately (`dinitctl --offline enable lord-fand`); `lordos` does not wait for it | yes in a VM: the warning is gone; real fan control is untested |
| Settings > Privacy > App network access: "The lord-netperm service is not running" | `lord-netperm` was not installed, and it expects systemd's cgroup layout (`system.slice/lordos.service`, app scopes four levels down) while here the sessions sit directly under the cgroup root | `netperm-dinit-layout.patch` adapts it to the real layout (the layout itself is left alone); the PKGBUILD needs `clang` to build its BPF programs and installs a dinit service that is enabled separately (`dinitctl --offline enable lord-netperm`) | yes in a VM: Falkon was blocked by a "block all except" rule and by blocklists, and worked again when the rule was removed; it also started at boot and kept enforcing after a reboot |

Two details worth knowing, because they cost time:

- `lordos-user-runtime` uses `setpriv`, not `runuser` or `su`. Those open a PAM session, elogind registers a login
  that ends at once, and elogind then removes `/run/user/<uid>` with it.
- The cause of the cgroup refusal is inferred from the code: the exact path sessiond expected was never captured.
  The patch is verified by what it fixes.

### Helpers that are deliberately not installed

`lord-netd`, `lord-pkexec` (replaces the system `pkexec`),
`lord-autoinstall` touch the system and have not been looked at. `lord-tts`, `lord-stt` and
`lord-upscale` need model downloads. `lord-rdesk` needs `freerdp`.

## Packaging gotchas

- `libgbm`, `libegl` and `libgles` come from `mesa`; `libcrypt` is `libxcrypt`. Debian's `libsrtp2` is `libsrtp` here.
- If `libusrsctp` ever ships its own `usrsctp.pc`, drop ours from the PKGBUILD to avoid a file conflict.
- Do not install a `lordos.desktop` for SDDM: `lord-sessiond` refuses to run as a normal user.
- After editing a dinit service file use `dinitctl reload <service>`; `restart` alone keeps the old definition.
- Artix's `libusrsctp` has no `usrsctp.pc`, and `lord-sessiond`'s Makefile asks `pkg-config` for it. `prepare()` writes
  one and `build()` points `PKG_CONFIG_PATH` at it. Before this was fixed the package only built on a machine where an
  earlier install had already left the file in `/usr/lib/pkgconfig`.
- `tesseract` needs one `tessdata` language package and pacman asks which of 128. The PKGBUILD depends on
  `tesseract-data-eng` so it never asks; install other `tesseract-data-*` packages for other OCR languages.
- Helpers are built with `make -k`: one that fails to compile is reported as a `WARNING` in the build output and
  skipped, not fatal. Check with `makepkg ... 2>&1 | tee build.log; grep WARNING build.log`.

## Debugging

```sh
sudo dinitctl list | grep -E 'lordos|sddm|elogind'
sudo dinitctl status lordos lordos-dbus
sudo grep -a 'first frame\|no session bus\|logged in\|failed login' /var/log/lordos/lord-sessiond.log | tail
sudo tail -n 50 /var/log/lordos-sessiond-dinit.log            # sessiond stderr
sudo tail -n 50 /var/log/lordos/users/<user>/compositor.log   # the session's own log
sudo cat /var/log/lordos/users/<user>/apps/<app>.log          # why an app did not start
sudo fuser -v /dev/dri/card*                                  # who holds the display
sudo tail -n 20 /var/log/lord-fand-dinit.log                  # the fan service
```

`lord-sessiond.log` can contain stray non-text bytes, so use `grep -a`.

When something in LordOS does nothing, the pattern so far has been one of three:

1. A message such as "helper (lord-xxx) is not available": a helper program is missing from `/usr/lib/lordos/bin`.
2. A call to `systemctl`, `apt` or another systemd/Debian tool: find it with
   `grep -rn systemctl server/src` in the upstream source and map it onto elogind or dinit.
3. A file or folder that is not where the code looks: compare with what upstream's `tools/iso/mkdeb.sh` installs.

## Known gaps

- **Settings > Updates** says "There are no packages sources (/etc/apt/sources.list.d)". The updater is apt-only;
  a pacman backend would be a new feature. Update with `sudo pacman -Syu`.
- Other places call `systemctl` in the source and have not been mapped or tested: the SSH toggle in Settings
  (`ssh_admin.c`) and stopping `lordos-text-login.service`.
- **Settings > Date and time > automatic time:** the switch does not hold (see the table).
- **Cooling:** fan control is untested on real hardware.
- **Updates, the AI model download and the store's "get web app"** read apt's package list
  ("There is no package list yet"); they need a pacman backend that does not exist. **Flathub does not**: it uses
  `flatpak` (see the optional step under Install). When the Store's own "Turn on Flathub" step did not add the remote,
  the cause was not found; adding it by hand worked.
- **Android** (Settings > Android) answers 404: it is a separate add-on, [LordOS-bridge](https://github.com/lordbasex/LordOS-bridge),
  whose Android image upstream still lists as in progress.
- Sleep / suspend has not been tested. `lordos-power` maps it to `loginctl suspend`.
- The log line `not in a logind session` shows that lock and sleep do not know about the user. Opening a PAM session
  from sessiond, as `cutefish-dm` does, would fix that; it is not done.
- The `lordos-net-terminal.scope` refusal seen before the cgroup fix has not been re-checked.
- Other files upstream's Debian packaging installs (`tools/iso/mkdeb.sh`) have not all been reviewed; some "small
  things" may be missing data files.
- Hard-coded `kev` / uid 1000 in `lordos-start` and `lordos-dbus`.
- Bare metal, other GPUs and multiple seats are untested.
- Firefox prints `MESA-EGL: warning: egl: failed to create dri2 screen` in the virtio-gpu VM and runs anyway.
- **Per-app network restriction** works in a VM (see the table). Blocklists are capped at 600,000 domains in total
  (upstream, `FWL_MAX_DOMAINS`): a selection above that is rejected and the previous lists stay in use. Real
  hardware is untested.
- **Fresh-VM replay:** done on 2026-12-21 with package `-14`, from this repository alone (see Status). Package `-15` (`lord-netperm`) was built on that VM afterwards and not replayed from scratch.

## License

LordOS is MIT licensed upstream; the license is installed to `/usr/share/licenses/lordos/`. The packaging files in
this repo (PKGBUILD, patches, dinit services, scripts, README) are also released under the MIT license; see
[LICENSE](LICENSE).
