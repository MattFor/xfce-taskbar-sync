# XFCE Taskbar Sync

[![CI](https://github.com/MattFor/xfce-taskbar-sync/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/xfce-taskbar-sync/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/MattFor/xfce-taskbar-sync)](https://github.com/MattFor/xfce-taskbar-sync/releases/latest)
[![License: GPL-2.0-or-later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue.svg)](LICENSE)

Sync XFCE taskbar drag-and-drop window order across every panel in real time.

![An XFCE desktop with a panel at the top and one at the bottom: both taskbars list Mousepad, Thunar, the image viewer and Terminal in the same order](docs/images/synced-taskbars.png)

![Both taskbars while Mousepad is dragged to the front of the top one: on the drop, the bottom taskbar takes the same order in the same frame](docs/images/drag.gif)

## Features

- Drag a window button on one panel, and every other panel shows the new order in the same frame.
- Drag a window button from the taskbar on one monitor to the taskbar on another.
- On X11, the order stays after `xfce4-panel -r`. The plugin keeps it in the `_XFCE_TASKLIST_DND_ORDER` root window property.
- Icon geometry stays the same on all panels. Keyboard tools that read `_NET_WM_ICON_GEOMETRY`, such as [xfce-tiler](https://github.com/MattFor/xfce-tiler), follow the current order.
- It installs into `~/.local`, needs no root access and does not change `/usr`.

## Requirements

- Linux with the XFCE panel, and each Window Buttons item set to "None, allow drag-and-drop"
- `bash`, `gcc`, `pkg-config`, `curl`, `patch`, `tar`
- Development headers for `xfce4-panel`, GTK 3, `libxfce4ui`, `libxfce4util`, `xfconf` and X11 (distro packages are listed in [docs/details.md](docs/details.md))

## Install

```sh
git clone https://github.com/MattFor/xfce-taskbar-sync
cd xfce-taskbar-sync
./install --all
```

`./install --all` puts `xfce4-tasklist-build` into `~/.local/bin`, builds the patched `libtasklist.so` into `~/.local` and restarts `xfce4-panel`. To see the steps first, run `./install --dry-run --all`.

## Usage

```sh
xfce4-tasklist-build              # build for the installed xfce4-panel (skips if current)
xfce4-tasklist-build --restart    # build if needed, then restart xfce4-panel
xfce4-tasklist-build --force      # rebuild even when the stamp matches
xfce4-tasklist-build --patch      # print the unified diff against xfce4-panel
xfce4-tasklist-build --uninstall --restart  # return to the system tasklist plugin
```

Run `xfce4-tasklist-build` again after each system upgrade of `xfce4-panel`. [docs/details.md](docs/details.md) tells how the override works, which packages each distro needs and how to fix problems.

## Removal

```sh
xfce4-tasklist-build --uninstall --restart
rm -f ~/.local/bin/xfce4-tasklist-build
```

## License

GPLv2 or later, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).
