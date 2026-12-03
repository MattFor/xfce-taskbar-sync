# Details

## How it works

Stock `xfce4-panel` keeps a private window list inside each Window Buttons (`tasklist`) widget. When you drag a button on one monitor's panel, the other panels keep their old order.

`xfce4-panel` scans `$XDG_DATA_HOME/xfce4/panel/plugins` (usually `~/.local/share/xfce4/panel/plugins`) and its matching library directory before `/usr`. When it finds `tasklist.desktop` there, it loads the matching user `libtasklist.so` and skips the system copy.

Because `tasklist` is an internal panel plugin, every panel's Window Buttons widget runs inside the same `xfce4-panel` process. The patched `libtasklist.so` keeps one module-wide `shared_dnd_order` list of `XfwWindow` pointers:

- Opening a window appends it once to `shared_dnd_order` and registers a weak reference so closing it cleans up the entry automatically.
- Dropping a dragged button updates `shared_dnd_order`, re-sorts every `XfceTasklist` set to drag-and-drop order, and queues resize and redraw on all of them.
- Drag motion accepts buttons from any `XfceTasklist` widget, so you can drag a button across panels on different monitors.
- On X11, each reorder writes the window IDs to `_XFCE_TASKLIST_DND_ORDER` on the root window. When `xfce4-panel` restarts, it reads that property during startup so open windows return in the same order, then drops the snapshot once idle so reused XIDs append normally.

## Build dependencies

`xfce4-tasklist-build` compiles only `plugins/tasklist/` and `common/` from the matching upstream `xfce4-panel` tarball on `archive.xfce.org`. If `libxfce4windowing` development headers are not installed, it fetches the matching `libxfce4windowing` tarball headers into a temporary directory and links against the installed shared library.

| Distro        | Packages                                                                                                    |
|---------------|-------------------------------------------------------------------------------------------------------------|
| Void Linux    | `gcc pkg-config curl patch xfce4-panel-devel`                                                               |
| Arch Linux    | `gcc pkgconf curl patch xfce4-panel`                                                                        |
| Fedora        | `gcc pkgconf-pkg-config curl patch xfce4-panel-devel libxfce4ui-devel xfconf-devel libxfce4windowing-devel` |
| Debian/Ubuntu | `gcc pkg-config curl patch libxfce4panel-2.0-dev libxfce4ui-2-dev libxfconf-0-dev libxfce4windowing-0-dev`  |

The script derives the install path from `pkg-config --variable=libdir libxfce4panel-2.0` and `XDG_DATA_HOME`, so multiarch paths such as `/usr/lib/x86_64-linux-gnu` map to `~/.local/lib/x86_64-linux-gnu/xfce4/panel/plugins`.

## Rebuilding after upgrades

`xfce4-tasklist-build` records the installed `xfce4-panel` version, `libxfce4windowing` version, and patch hash in `libtasklist.version`. Running it when nothing changed exits immediately, so it is safe to call from an update script or hook:

```sh
command -v xfce4-tasklist-build >/dev/null 2>&1 && xfce4-tasklist-build
```

Use `--tarball-dir DIR` to build offline from pre-downloaded `xfce4-panel` and `libxfce4windowing` tarballs.

## Troubleshooting

Check that the running panel loaded the user plugin:

```sh
grep libtasklist "/proc/$(pgrep -u "$(id -u)" -x xfce4-panel | head -n 1)/maps"
```

The mapped path should be under `$HOME/.local`. If it still points to `/usr`, restart the panel with `xfce4-panel -r` and check that `tasklist.desktop` exists in `${XDG_DATA_HOME:-$HOME/.local/share}/xfce4/panel/plugins`.

If buttons do not reorder when dragged, open each Window Buttons item's Properties dialog and set Sorting order to "None, allow drag-and-drop" (`sort-order = 4`).
