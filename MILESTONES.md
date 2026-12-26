# Milestones

Record completed milestones for the NovaStar T10 USB editor here, newest first. Include each entry in the same Git commit as the work it describes.

## Completed milestones

### 2026-12-26 — viplex-replacement v1

- Prepared a self-contained Windows x64 release as `viplex-replacement-v1.exe` and added download instructions. FFmpeg remains separate for trims and fades.
- The single-file build launched with a responsive ViPlex USB Editor window. All 25 Release reference checks passed. Physical USB and T10 playback checks remain pending.

### 2026-12-26 — ViPlex editor guide

- Added a [README](README.md) covering setup, a poster-to-USB walkthrough, playlist editing, playback modes, cleanup, backup recovery, troubleshooting and package internals.
- Checked all 16 local README links and anchors and confirmed the Debug executable path. The solution built without warnings or errors and all 25 reference checks passed. Physical T10 playback remains unverified.

### 2026-12-21 — Conventional commit rules

- Replaced the fixed `feat` prefix with ten commit types and documented scopes, breaking changes, message style, and shared history protection.
- Reviewed the repository instructions and checked the documentation diff for whitespace errors. Application checks were unnecessary for this documentation-only change.

### 2026-12-21 — Clean edited USB packages

- Edited playlists now discard unused ViPlex media, thumbnails and inactive program files in staging, then reopen the result for validation. Unchanged and mode-only exports retain the complete tree.
- All 25 reference checks passed, including removal of stale videos and preservation of shared thumbnails. The Debug solution build passed with zero warnings and errors. Physical T10 playback remains untested.

### 2026-11-24 — Editable pages and playback

- Added page names, image hold times, and a set-wide hold time action. Added preset renaming and controls to add, duplicate, move, and remove pages within a set.
- Added per-page repeat counts, date and weekday schedules, and video volume. Video trims and fades to or from black render to H.264 with FFmpeg.
- The Release build passed with zero warnings, and all 24 reference checks passed. Headless WPF checks covered playback input validation, isolated page editing, and reopening a set export with rendered media and the expected settings.
- Live file picker interaction, physical USB writes, and playback on the T10 remain unverified.

### 2026-11-24 — Preset sets and image placement

- Added session-scoped preset sets with independent ordered pages and edits. New sets reuse player authentication from the loaded package. Export and USB write use the selected set.
- Added move, resize, and reset controls for still images. Exports render edited images and their thumbnails on the 256 × 768 display canvas.
- The Release build passed with zero warnings. All 18 core reference checks passed, including new-set playback order and preservation of source authentication.
- Four headless WPF checks passed for set switching, edit and reset controls, drag geometry, and composed folder export.
- Live pointer and dialog interaction, physical USB writes, and playback on the T10 remain unverified.

### 2026-11-24 — Milestone commit format

- Standardized milestone commit messages as `feat: <changes>`.
- Git whitespace check passed for the Markdown changes.

### 2026-11-24 — Initial USB editor

- Added the .NET 10 WPF editor and package library for creating and editing ViPlex packages, exporting to a folder, writing to USB, and restoring backups.
- The [project verification notes](MASTER.md#verification) record a warning-free Release build, 16 passing reference checks, and headless WPF checks.
- T10 hardware validation remained pending.
- Baseline commit `4bb4b2e`.

## Entry template

```markdown
### YYYY-MM-DD — Milestone name

- Summarize what changed.
- Record the checks run and their results.
- Note any pending verification, if applicable.
```
