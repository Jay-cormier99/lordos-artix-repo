# lordos-artix-repo

[LordOS](https://github.com/lordbasex/LordOS) running on **Artix Linux with dinit and elogind**, no systemd.

LordOS ships a systemd unit (`Delegate=yes`, `Conflicts=getty@tty1.service`) for its root session manager,
`lord-sessiond`. This repo replaces that with dinit services, a PAM stack that works on Artix, a session
D-Bus, and a one-line fix for a cgroup check that refused every app launch under dinit.

**Status (2026-12-17):** tested in a KVM/QEMU VM only (Q35, virtio-gpu, Artix kernel 7.3.8-artix1-1),
against upstream commit `2e9f4d0` (reports itself as LordOS 0.8.10.1-beta). Not tested on bare metal.

What works in that VM:

- dinit starts `lord-sessiond`, which autologins the user and shows the desktop (first frame about
  5.8 s after the kernel starts)
- launching Firefox and Falcon from the dock and start menu
- X11 apps through Xwayland (`xclock` runs)
- session bus at `/run/user/1000/bus`

## Layout

```
lordos/
├── PKGBUILD                   builds lord-server, lord-sessiond, themes and assets
├── dinit-service-root.patch   the cgroup fix (see below)
├── lordos.dinit               -> /etc/dinit.d/lordos        (lord-sessiond, as root)
├── lordos-dbus.dinit          -> /etc/dinit.d/lordos-dbus   (session bus for the user)
├── lordos-start               -> /usr/lib/lordos/bin/       (creates /run/user/<uid>, execs lord-sessiond)
└── lordos-dbus                -> /usr/lib/lordos/bin/       (creates /run/user/<uid>, runs dbus-daemon as the user)
```

The PKGBUILD also generates `/usr/lib/pkgconfig/usrsctp.pc` (Artix's `libusrsctp` has no pkg-config file)
and `/etc/pam.d/lordos`.

## Install

```sh
sudo pacman -S --needed base-devel nodejs npm wayland-protocols libsrtp libusrsctp
git clone https://github.com/Jay-cormier99/lordos-artix-repo && cd lordos-artix-repo/lordos
makepkg -si          # downloads the pinned upstream commit (about 490 MB) and runs npm install
```

Then make LordOS the session and reboot:

```sh
sudo dinitctl disable sddm        # or whichever display manager you use; do not run two sessions
sudo dinitctl enable lordos
# autologin, as used here:
echo 'AUTOLOGIN=youruser' | sudo tee /etc/lordos/session.conf
sudo reboot
```

### Your user name and uid

`lordos-start` and `lordos-dbus` are written for user `kev`, uid 1000. For another user, edit them before building,
then refresh the checksums:

```sh
sed -i 's/kev/youruser/g; s#/run/user/1000#/run/user/YOURUID#g' lordos-start lordos-dbus
updpkgsums            # from pacman-contrib
```

### Replacing a hand-made setup

If you already created `/etc/dinit.d/lordos` by hand, pacman keeps your copy and writes the packaged one as
`.pacnew` (the files are in `backup=`). Move the new ones into place, remove old leftovers, and reload:

```sh
sudo mv /etc/dinit.d/lordos.pacnew /etc/dinit.d/lordos
sudo mv /etc/dinit.d/lordos-dbus.pacnew /etc/dinit.d/lordos-dbus
sudo rm -f /usr/local/bin/lordos-start /usr/local/bin/lordos-dbus /usr/share/wayland-sessions/lordos.desktop
sudo dinitctl reload lordos
```

Files you created by hand that the package also installs (for example `/etc/pam.d/lordos` or
`usrsctp.pc`) must be removed first, or install with `pacman -U --overwrite '<file>'`.

## How it works on Artix

- **`lord-sessiond` is a root system service, not a display-manager session.** It opens `/dev/dri/card1` itself,
  runs the login screen, and starts one `lord-server --headless 1280x800 --user <name>` per session; the log
  reports the session's `first frame on the monitor`, so `--headless` is simply how sessiond launches sessions.
  No logind session is involved (`loginctl list-sessions` shows none), so nothing needs logind `TakeDevice`.
- **Nothing else may hold the DRM device.** Earlier attempts failed because SDDM, Xorg or a Plasma session was
  already running. Disable other display managers and boot into LordOS.
- **`lordos-dbus`** starts a session bus on `/run/user/<uid>/bus`. Without it sessiond logs
  `no session bus at /run/user/1000/bus: the session starts without it`, and apps have no bus.
- **PAM and `/run/user/<uid>`:** `/etc/pam.d/lordos` includes `system-login` for the session stage, because on
  Artix `pam_elogind` and `pam_rundir` live there and not in `system-auth`. In practice `lord-sessiond` only calls
  `pam_authenticate` and never opens a PAM session, so nothing creates `/run/user/<uid>`; that is why `lordos-start`
  and `lordos-dbus` create it themselves.
- **cgroups:** sessiond builds its own tree (`/lordos-session-<uid>/server`) over `/run/lordos/cgroup.sock`.
  That works under dinit without systemd's `Delegate=yes`, once the fix below is applied.

## The cgroup fix

Symptoms before the fix: dock and start-menu icons did nothing, and these lines appeared in
`/var/log/lordos/users/<user>/apps/*.log` and `xwayland.log`:

```
cgroup: lord-sessiond refused app-lordos-firefox.scope: err not in the session leaf
apps: could not place the app in its own scope: not launched
xwayland: could not enter lordos-xwayland.scope: not started
```

lord-server places every app in its own scope by asking sessiond (`cgroup_place_serve()` in
`server/src/sec/cgroup.c`). Sessiond accepts only requests from a process whose `/proc/<pid>/cgroup` equals
`<service root>/lordos-session-<uid>/server`. The service root comes from `service_root()`, which calls
`cgroup_self()`, and `cgroup_self()` caches its first answer in a `static` buffer.

Most likely cause: under dinit, services start in the root cgroup and sessiond moves itself into `/supervisor`
afterwards, so the cached path is `/`. That makes the expected path start with `//` and the comparison fail
for every launch. Under systemd the service cgroup is never `/`, so it does not show. This is inferred from the
code; the expected string was not captured from a running sessiond. What is verified is that the patch removes all
three symptoms.

`dinit-service-root.patch` strips trailing slashes from the service root:

```c
    /* dinit: strip trailing slashes */
    l = strlen(out);
    while (l > sizeof CG_ROOT - 1 && out[l - 1] == '/') out[--l] = 0;
```

It applies cleanly to upstream `2e9f4d0` and is applied by `prepare()`. It has not been reported upstream yet.

## Packaging gotchas

- `libgbm`, `libegl` and `libgles` are not separate packages on Arch/Artix; they come from `mesa`.
  `libcrypt` is `libxcrypt`.
- If `libusrsctp` ever ships its own `usrsctp.pc`, drop ours from the PKGBUILD to avoid a file conflict.
- Do not install a `lordos.desktop` for SDDM: `lord-sessiond` refuses to run as a normal user, and a display
  manager runs the session command as the user, so it never starts.
- After editing a dinit service file, use `dinitctl reload <service>`; `restart` alone keeps the old definition.

## Debugging

```sh
sudo dinitctl list | grep -E 'lordos|sddm|elogind'
sudo dinitctl status lordos lordos-dbus
sudo grep -a 'first frame\|no session bus\|autologin' /var/log/lordos/lord-sessiond.log | tail
sudo tail -n 50 /var/log/lordos-sessiond-dinit.log           # sessiond stderr
sudo tail -n 50 /var/log/lordos/users/<user>/compositor.log
sudo cat /var/log/lordos/users/<user>/apps/<app>.log          # why an app did not start
sudo fuser -v /dev/dri/card*                                  # who holds the display
```

`lord-sessiond.log` can contain stray non-text bytes, so use `grep -a`.

## Login screen

The setup above uses autologin. Comment out the `AUTOLOGIN=` line in `/etc/lordos/session.conf` and reboot to
get the login screen instead. Tested on 2026-12-18: the login screen appears and logging in as the user works.
Not re-tested since the fixes: user switching (it worked in an earlier log), a second user, and bare metal.

## Known limitations

- User name and uid are hard-coded in `lordos-start` and `lordos-dbus` (see above).
- Tested in one VM; bare metal, other GPUs and several users are untested.
- Firefox prints `MESA-EGL: warning: egl: failed to create dri2 screen` in the virtio-gpu VM and runs anyway.
- The pinned source is a git commit archive from GitHub; if its checksum ever changes, regenerate it with `updpkgsums`.

## License

LordOS is MIT licensed upstream (copyright iPERFEX and the LordOS contributors); the license is installed to
`/usr/share/licenses/lordos/`.

The packaging files in this repo (PKGBUILD, patch, dinit services, scripts, README) are also released under the MIT license; see LICENSE.

See [docs/PORTING-NOTES.md](docs/PORTING-NOTES.md) for the history: what was tried, and what finally worked.
