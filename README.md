# ViPlex USB Editor for NovaStar T10

Build a playlist of posters and videos on Windows, preview each page on a **256 × 768 portrait canvas**, and export a `nova` folder for a NovaStar T10 player. You can start with a blank folder or edit a compatible ViPlex USB export. The editor works locally. The USB drive carries the finished program to the player.

This project targets one display configuration and the package layout observed in five ViPlex exports. **Test on a spare USB drive before using a live display.** The automated checks verify the files. Playback on the physical T10 is still awaiting confirmation.

[Setup](#setup) · [First export](#first-export) · [Editing](#editing) · [Publishing](#publishing) · [Recovery](#recovery) · [Troubleshooting](#troubleshooting) · [Development](#development)

## Setup

### Run the Windows release

Open [viplex-replacement v1](https://github.com/jaesmade/viplex-wrapper/releases/tag/v1), download **viplex-replacement-v1.exe** under **Assets**, and run it on 64-bit Windows (x64). The executable includes the .NET runtime. You only need [FFmpeg](#optional-ffmpeg-setup) for trims or fades. Continue with [First export](#first-export) to make a USB program.

### Build from source

Use Windows with the .NET 10 SDK. Open PowerShell in the repository root and run these commands to build and launch the editor.

```powershell
dotnet build ViPlexWrapper.slnx
dotnet run --project src/ViPlex.Windows
```

The desktop app uses Windows Presentation Foundation (WPF). After a Debug build, you can also launch `src\ViPlex.Windows\bin\Debug\net10.0-windows\ViPlex.Windows.exe` directly.

### Optional FFmpeg setup

Trimming or adding fades requires a [Windows build of FFmpeg](https://ffmpeg.org/download.html) with `libx264`. The editor looks for `ffmpeg.exe` in this order.

1. Beside the editor executable, either `viplex-replacement-v1.exe` or `ViPlex.Windows.exe`.
2. In `%LOCALAPPDATA%\ViPlex T10\Tools`.
3. In a directory on `PATH`.

If you installed it on `PATH`, open a new PowerShell window and run `ffmpeg -encoders | Select-String libx264`. Restart the editor so it picks up the updated environment.

## First export

### Turn one poster into a USB program

1. Create an empty folder such as `C:\T10\Event`. Choose **Open USB or folder** and select it. When the editor finds no `nova` folder or an empty one, it opens **Create USB program**.
2. Enter a program name such as `Event` and the username and password for the intended player. The program name becomes a folder name, so use a valid Windows filename.
3. Choose **Add media…**, select your JPEG or PNG, then choose **Create program**. The editor prepares **Set 1** locally. The destination is still unchanged.
4. Check the portrait preview. Use **Edit image** if the poster needs repositioning. Choose **Edit page…** to change the default 10-second hold time.
5. Choose **Prepare set** and select **Plug and play**. Use **Choose export folder…** to select `C:\T10\Event`. Confirm the displayed path ends in `Event\nova`, then choose **Export set**.
6. Reopen the exported folder to check the page order and settings. For a blank USB drive, copy the entire `nova` folder to the drive root. If the drive is `E:`, the file should be at `E:\nova\command.json`. Avoid nesting the event folder or a second `nova` directory.

For a drive that already has a program, use [Write to USB](#publishing) so the editor backs up the previous package. Manually merging folders in File Explorer can leave obsolete files behind.

> **Keep packages private.** The Base64 content in `command.json` can contain player credentials. Anyone with the file can read them. Keep generated packages, reference exports and backups out of Git and public issue reports.

### Start from an existing export

Choose **Open USB or folder** and select the drive root, the folder containing `nova`, or `nova` itself. The editor validates the active program and loads its pages in playback order. Keep the source accessible until publishing finishes. To preserve the original, export to a separate parent folder.

## Editing

A **program** is the named content the player receives. A **set** is a working playlist in the editor. A **page** displays one full-screen image or video.

**New set…** starts another playlist with the current player settings and playback mode. **Rename…** changes the set label in this session. The exported program keeps its original name or the name entered when creating the set.

**Only the selected set is published.** To keep several versions, export each to its own parent folder before closing the editor or opening another workspace. For example, `Morning\nova` and `Evening\nova` can coexist on your PC. Choose one for the drive root.

| Task | Controls and behavior |
| --- | --- |
| Build the playlist | **Add pages…** appends one page per file. Use **Duplicate**, **Move up**, **Move down** and **Remove** to arrange playback. Keep at least one page. |
| Reuse a file | **Import media** adds a reusable item to the media strip. Select a page and click the item to apply it. Importing alone leaves the playlist unchanged. |
| Replace a page's media | **Replace media** accepts another image for an image or another video for a video. To switch types, add the new page, move it into position and remove the old one. |
| Adjust a poster | Choose **Edit image**, drag the image or its corner handles, then choose **Done editing**. **Reset image** restores the centered fit. |
| Check a video | Select the page and choose **Play video**. Check the trim, volume and fades in the preview. |

### Page timing and schedules

Select **Edit page…**, adjust the settings and choose **Apply changes**.

- **Images** accept JPEG and PNG files. Set a positive hold time in seconds. **Apply to all images in this set** copies the hold time to the other image pages.
- **Videos** require H.264/AVC in an MP4 container. Set volume from 0 to 100%. Trim start and end are positions in seconds within the source. For example, start at 5 and end at 20 to play 15 seconds.
- **Repeat count** must be at least 1. A 10-second page repeated three times contributes 30 seconds to the set summary.
- **Schedules** accept optional start and end dates and at least one weekday. The editor preserves existing schedules it cannot edit. The set duration totals all pages and repeats, even if a schedule excludes some pages on a given day.
- **Fades** go from or to black. Set both to zero for a cut. Their combined time must fit inside the image hold or trimmed clip. A trimmed or faded page must last at least 0.1 seconds.

### What happens to the media

The canvas has a **1:3 width-to-height ratio**. Design posters in that shape and check small lettering at display size. Untouched files can retain their source resolution. A custom image placement produces a 256 × 768 PNG and JPEG thumbnail. Areas outside the canvas are clipped and uncovered space is black.

Trims and fades render during export as 256 × 768 H.264 video at 30 fps. A still image with a fade becomes an MP4, so it reopens as a video. Keep your original files if you want to adjust the crop, timing or transitions later.

## Publishing

Choose **Prepare set**. Check the set name, program, page count and duration. Playback mode controls what the **player** is asked to do.

| Mode | Effect on the T10 |
| --- | --- |
| **Plug and play** | Requests playback from the inserted USB drive. This is the default for a new program on a blank destination. |
| **Copy and replace** | Requests import into internal storage, overwrite and playback. Use this when you intend to replace the stored program. |

The destination controls where **Windows** writes the package. Either mode can replace an existing destination `nova` folder after confirmation.

- **Choose export folder… → Export set** writes `nova` inside the selected parent directory.
- **Choose USB drive… → Use this drive → Write to USB** writes to the selected removable drive's root. Check the drive letter and destination before confirming. Wait for completion before safely ejecting it.

### Automatic cleanup

When the playlist changes, the editor cleans the temporary package before publishing. It removes unreferenced ViPlex media and thumbnails with hash-based names, plus known configuration files and thumbnails from inactive programs with a manifest. Assets shared by remaining pages stay in the package. The editor reopens the result to validate it.

An unchanged export keeps the entire source tree. Switching playback mode alone updates only the command. If you open a package with old videos and want a fresh poster-only program, create a **New set…** with just the poster and export it to a new folder.

Cleanup happens in staging. Publishing to the original location replaces that location's entire `nova` directory. Files beside `nova` stay in place.

## Recovery

Before replacing an existing `nova`, the editor saves and verifies a local backup under `%LOCALAPPDATA%\ViPlex T10\Backups`. The completion message shows its location. **The backup covers only the destination `nova` folder.** Restoring it cannot recover a program overwritten in the T10's internal storage.

1. Choose **Restore USB backup** and select the dated backup directory. Keep its `snapshot.json` and `nova` folder together.
2. Select the target removable drive and confirm the path. Restoring over an open source can discard unpublished edits to that set.
3. The editor compares the backup with its snapshot and backs up any current destination `nova` before replacement. After completion, reopen the drive to check the restored content.

If a write fails, the editor attempts to roll back the change. If it reports a recovery folder, keep that folder and the reported backup until you have verified the recovered program.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The editor rejects an existing export | Confirm the folder contains a complete `nova` package. Use a local copy without symbolic links or junctions. Check the supported layout below. |
| An MP4 fails to import | Check that the video stream is H.264/AVC. Changing a file extension does not convert the codec. |
| Export fails after adding a fade or trim | Verify `ffmpeg.exe` and `libx264` are available. Check the trim endpoints and combined fade duration. |
| The USB drive is missing or changed | Check that Windows reports it as a ready removable drive. Choose **Refresh** and reselect it after reconnecting. |
| A write reports insufficient space | Allow room for a complete incoming package alongside the existing one, plus space on the PC for staging and backups. |
| The player ignores the drive | Check for `nova\command.json` directly under the drive root. Test a known-good official ViPlex export on the same player and drive before changing the program. |

## Development

### Package layout

A freshly created package has this structure. Filenames in angle brackets vary by program and media content.

```text
nova/
├── command.json
├── media/
│   └── <hash>.<jpg|jpeg|png|mp4>
├── program/
│   └── <program-name>/
│       ├── planlist.json
│       ├── playlist0.json
│       ├── playSolutionRelation.json
│       ├── play_solution.json
│       ├── schedule_constraint.json
│       └── <hash>.jpg
└── viplex_terminal/
    └── media/
```

`command.json` selects the active program and playback flags. `planlist.json` is the manifest of configuration files, media and thumbnails. `playlist0.json` defines the ordered pages. The other JSON files link the playback task, schedule and playlist. Renaming or replacing individual files by hand can invalidate these references, sizes and MD5 hashes.

The reader accepts one active program with one ordered 256 × 768 playlist and one full-screen media widget per page. Multiple regions, nested widgets, background media and separate audio lists are outside the supported layout.

### Code map

| Component | Responsibilities |
| --- | --- |
| [ViPlex.Windows](src/ViPlex.Windows) | WPF workspace, media cache, image composition, FFmpeg rendering, destination and restore dialogs |
| [ViPlex.Core](src/ViPlex.Core) | `NovaPackage` validates the input. `PackageCreator` builds new programs. `PackageBuilder` stages edits, refreshes references and cleans the output. |
| [PackagePublisher](src/ViPlex.Core/PackagePublisher.cs) | Checks the selected volume, verifies copies against file snapshots, backs up the destination and swaps in the prepared directory |
| [ViPlex.Core.Tests](tests/ViPlex.Core.Tests) | Runs reference checks with temporary output directories |

### Verification

The test runner needs five reference exports kept outside the repository. Place `picture`, `videoplayback`, `multipic`, `multivid` and `plugnply` under one directory. Replace the example path below with that directory.

```powershell
dotnet run --project tests/ViPlex.Core.Tests -- 'D:\Projects\references\viplex'
```

These checks cover package creation, playlist edits, shared media, cleanup, validation, publishing and restore. Hardware checks still include new programs, firmware and USB filesystem compatibility, two successive **Copy and replace** revisions, and the command size calculation when pages reuse media.

See [MASTER.md](MASTER.md#verification) for the project checks, [MILESTONES.md](MILESTONES.md) for recorded results, the [implementation plan](docs/superpowers/plans/2026-11-24-viplex-usb-wrapper.md) for format research, and [AGENTS.md](AGENTS.md) for the commit workflow.
