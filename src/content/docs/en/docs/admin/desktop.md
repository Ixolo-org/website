---
title: "Wayland desktop (experimental)"
description: "KDE Plasma and LXQt on Qt 6 and the wlcompd compositor, with a graphical login: what it needs, how to get it, how to start it, and what does not work yet."
sidebar:
  order: 6
---

:::caution[Experimental]
The desktop is opt-in and built out of tree. It is not in the CI image or the
default build, and it is not covered by the automated tests. Expect rough
edges, and keep a text console or a serial console at hand.
:::

{{name}} has two graphical desktops, **KDE Plasma** 6.3 and **LXQt** 2.4,
both drawn by Qt 6 on a native Wayland compositor, `wlcompd`, and a graphical
login screen. Everything is rendered in software into the UEFI framebuffer.
There is no X11 and no GPU driver.

## How it fits together

```text
 plasmashell  or  lxqt-panel, qterminal ...    Qt 6 and KDE Frameworks 6
      \           |           /                 Qt raster engine, no OpenGL
       \          |          /
        Wayland protocol over a Unix socket; pixels in POSIX shared memory
                  |
              wlcompd                           compositor and window manager
               /     \
        /dev/fb0    /dev/kbdmux, /dev/mousemux  pixman + FreeType
           |               |
       fb driver      input server <- PS/2 keyboard and mouse (pckbd)
           |
     UEFI GOP framebuffer
```

- **`/dev/fb0`**: the `fb` driver exposes the linear framebuffer that the UEFI
  firmware's Graphics Output Protocol (GOP) set up at boot. That is why the
  desktop needs UEFI: a BIOS boot has no framebuffer for it.
- **`wlcompd`**: a Wayland compositor written for {{name}}. It is in the base
  system. It composites with pixman, draws title bars with FreeType, and
  implements `xdg-shell`, `wlr-layer-shell` (for the panel),
  `wlr-foreign-toplevel-management` (for the task bar), `ext-workspace` (four
  virtual desktops), KDE's `org_kde_plasma_shell` and
  `org_kde_plasma_window_management`, the clipboard and server-side
  decorations. Translucent windows are blended.
- **Qt 6** (6.12.1), with its raster paint engine. Clients draw into
  `wl_shm` buffers, which are POSIX shared memory files on the tmpfs at
  `/var/shm`.
- **KDE Plasma** 6.3.5 on KDE Frameworks 6.10: `plasmashell` from
  plasma-workspace, part of plasma-desktop, and Breeze with its icons.
  KWin is not used: `wlcompd` takes its place.
- **LXQt** 2.4: `lxqt-session`, `lxqt-panel`, `qterminal`, `lxqt-config`,
  `lxqt-about`.
- GLib 2.80 and D-Bus 1.16 underneath both.

The stack is built as shared libraries, which Plasma needs because it loads
its plugins at run time. `MINIX_DESKTOP_LINK=static` still builds the older
all-static LXQt desktop. How the compositor came about is in
[Wayland on MINIX](/en/docs/design/wayland/).

## Requirements

| | Needed |
|---|---|
| Firmware | **UEFI** with GOP. In QEMU: OVMF. |
| Memory | 2 GB is what the commands below use; the minimum has not been measured yet. |
| Keyboard and mouse | **PS/2** (QEMU's default devices). USB keyboards and mice are not supported. |
| Graphics | Any card the firmware can drive with GOP. No GPU acceleration is used. |
| Image | One built with the desktop (see below). |

## Getting an image with the desktop

The CI ISO and a default build contain neither desktop. Check for them with:

```sh
ls /usr/bin/plasmashell /usr/bin/lxqt-session
```

To build an image with it, you need a full build of the system first, as in
[building from source](/en/docs/develop/building/). Then
`releasetools/build-desktop.sh` fetches the pinned upstream sources, patches
them, cross-compiles them in dependency order and installs them into the build's
`DESTDIR`. `MKDESKTOP=yes` lays the result over the ISO:

```sh
DESTDIR=$PWD/obj.amd64/destdir.amd64 \
TOOLDIR=$PWD/obj.amd64/tooldir.Linux-x86_64 \
QT_HOST_PATH=/usr \
  sh releasetools/build-desktop.sh
MKDESKTOP=yes UEFI=yes OBJ=obj.amd64 CREATE_IMAGE_ONLY=1 IMG={{iso}} \
  bash releasetools/amd64_cdimage.sh
```

The host needs `meson`, `ninja`, `cmake`, `curl`, `patch`, `pkg-config`,
`sha256sum` and a host Qt of exactly the same version (6.12.1), pointed to by
`QT_HOST_PATH`. The manifest of sources pins a sha256 for every source, and
the script refuses a download that does not match. When you bump a version,
regenerate the checksums with `sh releasetools/build-desktop.sh checksums`.
All the details, including how to put the desktop in the installation sets
instead of overlaying the ISO, are in
[building the desktop](/en/docs/design/desktop-build/).

:::caution[A static desktop must be relinked]
This applies only to a desktop built with `MINIX_DESKTOP_LINK=static`.
Static programs carry their own copy of libc and libpthread, and
[PR #488]({{repo}}/pull/488) (cancellation points) and
[PR #530]({{repo}}/pull/530) (process-shared objects) changed how those talk
to the system. Relink such a desktop against the current libraries, or
rebuild it: `releasetools/devtools/relink_desktop.sh` relinks the ten static
desktop programs from an existing desktop build tree.
:::

## Starting it

Boot under UEFI. In QEMU, with OVMF's code and variable files (the paths
depend on your distribution):

```sh
cp /usr/share/OVMF/OVMF_VARS_4M.fd my_vars.fd
qemu-system-x86_64 -enable-kvm -cpu host -m 2G -smp 2 -vga std \
  -drive if=pflash,unit=0,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
  -drive if=pflash,unit=1,format=raw,file=my_vars.fd \
  -cdrom {{iso}}
```

Log in on the console and run one of:

```sh
startplasma      # KDE Plasma
startlxqt        # LXQt
```

Each does everything: it starts the `fb` driver, `wlcompd` and a D-Bus
session bus, then the desktop. It keeps its sockets and logs in
`$XDG_RUNTIME_DIR`, by default `/tmp/runtime-<uid>`, mode 0700. Plasma's
session ends when you choose **Log Out**; `startplasma` then stops what it
started and you are back at the shell.

### Graphical login

To boot to a login screen instead, set this in `/etc/rc.conf`:

```sh
wlgreetd=YES
```

`wlgreetd` starts the compositor and shows the login screen, which runs as
the unprivileged `_greeter` account. It checks the password as `login`
does, and starts KDE Plasma or LXQt (whichever are installed) as the user,
through their login shell. Only the logged-in user can connect to the
compositor. At logout it kills what the user left running, restarts the
compositor and shows the login screen again. **Restart** and **Shut Down**
in Plasma's menu go through `wlgreetd`, which logs the user out first. See
`wlgreetd(8)`.

### Compositor only

Windows get a title bar drawn by the compositor, with a close box on the right
and a resize grip in the bottom-right corner. Open a terminal from the panel's
menu.

To start only the compositor at boot, set `wlcompd=YES` in `/etc/rc.conf`.
That starts no desktop session. It takes over the framebuffer and the
keyboard, so the framebuffer becomes the main console; the serial console
keeps working. Do not enable `fbcompd` or `wlgreetd` at the same time.

## What works and what does not

Works:

- **Plasma:** the panel with its launcher, calendar and task manager (list,
  activate, minimize and close windows), translucency, KDE's Log Out
  confirmation, and Restart and Shut Down under `wlgreetd`.
- **LXQt:** the panel, docked at the top: menu, quick launch, task bar, the
  pager with four virtual desktops, "show desktop" and a world clock.
  `qterminal`, with a shell on a pseudo-terminal.
- Moving, resizing and closing windows; menus and pop-ups; copy and paste;
  all three mouse buttons.
- The graphical login: a wrong password is refused, and logout returns to
  the login screen with the session cleaned up.

`lxqt-config` and `lxqt-about` are built too, but have had less testing.
Only `root` has been tested, since the live CD has no other account.

Does not work, or is not there:

- **In Plasma:** virtual desktops, the volume applet, suspend and
  hibernate. The screen locker, the KDE wallet and the system monitor's
  process views are stubbed out or not built: they depend on Linux services
  or libraries {{name}} does not have yet. The
  [roadmap](/en/docs/design/roadmap/) lists each one.
- **Logins are not recorded** in `utmpx` and `wtmpx`, so `who` does not show
  desktop users.
- **Drag and drop**, and the maximize, minimize and fullscreen requests that
  programs make themselves.
- **LXQt panel plugins** outside the built-in set in a static build, which
  cannot load plugins at run time. The CPU, network, volume, sensors,
  keyboard-layout and system-tray plugins need libraries {{name}} does not
  have.
- **Global keyboard shortcuts** (`lxqt-globalkeys`): Wayland gives a client no
  way to grab other clients' keys, and `wlcompd` has no protocol for it.
- **X11 programs**: there is no X server and no XWayland.
- **OpenGL**, hardware acceleration, video playback.
- **USB keyboards and mice**, and keyboard layouts other than US.
- A file manager, a web browser and other applications: only the components
  listed above are built.

## Reporting desktop bugs

Collect these before you report:

- `$XDG_RUNTIME_DIR/wlcompd.log` and `$XDG_RUNTIME_DIR/plasmashell.log` or
  `$XDG_RUNTIME_DIR/lxqt-session.log` (by default in `/tmp/runtime-0` when
  you run as root);
- with the graphical login: `/var/log/wlcompd.log`,
  `/var/run/user/<uid>/session.log` and `/var/run/user/32/wlgreeter.log`;
- how you built the image: the `{{branch}}` commit, and whether it was
  overlaid with `MKDESKTOP=yes` or put in the sets, and whether it is the
  shared or the static build;
- the QEMU command line or the hardware, and the firmware;
- what you did, what you expected and what happened. A screenshot helps.

Then report it at {{issues}}. If it is a crash of a system service (for
example `fb` or the input server), say so: those are bugs in {{name}}, not in
KDE or LXQt.

## Further reading

- [Wayland on MINIX: status](/en/docs/design/wayland/)
- [Building the desktop into an image](/en/docs/design/desktop-build/)
- In the source tree: `external/qt6/README.md`, `external/lxqt/README.md`,
  `external/kf6/README.md`
