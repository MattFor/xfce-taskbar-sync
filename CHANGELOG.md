# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `xfce4-tasklist-build` builder and embedded patch to sync drag-and-drop taskbar window order across every XFCE panel on the same frame.
- Cross-panel drag-and-drop reordering between taskbars on different monitors.
- X11 order persistence across `xfce4-panel -r` via `_XFCE_TASKLIST_DND_ORDER`.
- POSIX `install` script with `--build`, `--all`, and `--dry-run`.
