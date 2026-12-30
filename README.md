# DataballPro

A desktop app for football video analysis: annotate matches, draw on clips and work with
tracking data.

[![Latest release](https://img.shields.io/github/v/release/ouyang1030/DataballPro)](https://github.com/ouyang1030/DataballPro/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ouyang1030/DataballPro/total)](https://github.com/ouyang1030/DataballPro/releases)
[![Documentation](https://img.shields.io/badge/docs-Help%20Center-blue)](https://ouyang1030.github.io/DataballPro/)

**English** | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md)

![The match video and the 2D pitch side by side, with the timeline below; the footage is blurred](pics/main_dashboard.png)

## Download

Get the file for your system from the
[latest release](https://github.com/ouyang1030/DataballPro/releases/latest).

| System  | File                                           | Needs                                                   |
| ------- | ---------------------------------------------- | ------------------------------------------------------- |
| macOS   | `aarch64.dmg`                                  | macOS 13 or later and Apple silicon. No Intel Macs      |
| Windows | `x64-setup.exe`, or `.msi` for managed devices | Windows 10 or 11, x64                                   |
| Linux   | `amd64.AppImage`                               | x86_64 and glibc 2.38 or later, such as in Ubuntu 24.04 |

FFmpeg is included. Only recording from YouTube needs another program,
[yt-dlp](https://github.com/yt-dlp/yt-dlp).

## First start

The installers are not signed yet, so your system may warn you.

**macOS** says that the app is damaged. Run this in Terminal and open the app again:

```bash
xattr -cr /Applications/DataballPro.app
```

**Windows** shows a SmartScreen warning. Click **More info**, then **Run anyway**.

**Linux** needs the file to be executable. If it does not start, install FUSE 2
(`libfuse2t64` on Ubuntu 24.04).

```bash
chmod +x DataballPro_*_amd64.AppImage
./DataballPro_*_amd64.AppImage
```

## What you can do

- **Annotate** a match video, or a live stream while it records, with your own buttons and
  keys. Correct, filter and replay the annotations on a timeline.
- **Draw** on clips: arrows, halos, zones, player tags and more. Drawings can follow players
  and stop the video on a frame. Export the result as MP4.
- **Import** tracking data from TRACAB with Opta F24/F7, TGV with Match XML, FIFA EFI or CSV,
  and watch it on a 2D pitch in time with the video, with Voronoi diagrams, convex hulls,
  formations and marking.
- **Analyse** passes, transitions, running and positions, compare periods and players, and
  measure how far coders agree (Cohen's and Fleiss' κ).
- **Export** annotations, events and tracking data as CSV or JSON, or the clips you choose as
  one MP4.

The app is available in English, Chinese, German, Spanish, French, Japanese, Korean and
Arabic.

## Help

The [Help Center](https://ouyang1030.github.io/DataballPro/) explains everything in English,
Chinese and German. Begin with
[Getting Started](https://ouyang1030.github.io/DataballPro/fundamentals/getting-started/).

## Updates

On macOS and Windows, choose **Check for Updates...** in the app. On Linux, replace the
AppImage with the latest one.

## Your data

A project is a folder on your computer. The app uploads nothing, and player detection runs on
your computer too. It goes online only to look for updates when you ask it to, and to open the
streams and web pages you enter.

## Report a problem

Open an [issue](https://github.com/ouyang1030/DataballPro/issues) with your system, the version
of the app, what you did and what happened. The log files help:

- macOS: `~/Library/Logs/com.databallpro.app/`
- Windows: `%LOCALAPPDATA%\com.databallpro.app\logs\`
- Linux: `~/.local/share/com.databallpro.app/logs/`

They can contain file names and paths, so read them before you attach them.

## License

[PolyForm Noncommercial License 1.0.0](LICENSE): free for research, teaching, personal projects
and other noncommercial use. For commercial use you need a separate license. Open an issue to
ask for one.
