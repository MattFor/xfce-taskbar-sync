# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 20:04 CET 13-12-2026

### Added

- `xfce4-tasklist-build` builds a patched Window Buttons plugin. A drag on one panel's taskbar reorders every panel in the same frame.
- Drag a window button between the taskbars of different monitors.
- On X11, the order stays after `xfce4-panel -r` (`_XFCE_TASKLIST_DND_ORDER`).
- POSIX `install` script with `--build`, `--all` and `--dry-run`.

[1.0.0]: https://github.com/MattFor/xfce-taskbar-sync/releases/tag/v1.0.0
