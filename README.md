# XFCE Taskbar Sync

[![CI](https://github.com/MattFor/xfce-taskbar-sync/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/xfce-taskbar-sync/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/MattFor/xfce-taskbar-sync)](https://github.com/MattFor/xfce-taskbar-sync/releases/latest)
[![License: GPL-2.0-or-later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue.svg)](LICENSE)

Sync XFCE taskbar drag-and-drop window order across every panel in real time.

![Two XFCE panels whose taskbars show the same window order after one drag on the top panel](docs/images/synced-taskbars.png)

## Features

- Reordering a window button on one panel updates every other panel on the same frame through a shared order inside `libtasklist.so`.
- Dragging a window button from one monitor's taskbar onto another panel's taskbar works too.
- On X11, the custom order survives `xfce4-panel -r` through the `_XFCE_TASKLIST_DND_ORDER` root window property.
- Button icon geometry stays in sync across panels, so keyboard tools that read `_NET_WM_ICON_GEOMETRY` (such as [xfce-tiler](https://github.com/MattFor/xfce-tiler)) follow the current order.
- Installs into `~/.local` without root privileges or modifying `/usr`.

## Requirements

- Linux with XFCE panel and Window Buttons set to "None, allow drag-and-drop"
- `bash`, `gcc`, `pkg-config`, `curl`, `patch`, `tar`
- Development headers for `xfce4-panel`, GTK 3, `libxfce4ui`, `libxfce4util`, `xfconf` and X11 (distro packages are listed in [docs/details.md](docs/details.md))

## Install

```sh
git clone https://github.com/MattFor/xfce-taskbar-sync
cd xfce-taskbar-sync
./install --all
```

`./install --all` installs `xfce4-tasklist-build` into `~/.local/bin`, compiles the patched `libtasklist.so` into `~/.local`, and restarts `xfce4-panel`. Use `./install --dry-run --all` to preview the steps first.

## Usage

```sh
xfce4-tasklist-build              # build for the installed xfce4-panel (skips if current)
xfce4-tasklist-build --restart    # rebuild if needed and reload xfce4-panel
xfce4-tasklist-build --force      # rebuild even when the stamp matches
xfce4-tasklist-build --patch      # print the unified diff against xfce4-panel
xfce4-tasklist-build --uninstall --restart  # return to the system tasklist plugin
```

Run `xfce4-tasklist-build` again after a system upgrade of `xfce4-panel`. See [docs/details.md](docs/details.md) for how the override works, distro build dependencies, and troubleshooting.

## Removal

```sh
xfce4-tasklist-build --uninstall --restart
rm -f ~/.local/bin/xfce4-tasklist-build
```

## License

GPLv2 or later, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).
