# Installation

Windows installers and an experimental Linux AppImage are on the [downloads page](https://zhubbs19.github.io/RerunTV/#/downloads), along with the changelog.

**Linux.** Mark the AppImage executable (`chmod +x RerunTV-<version>-x86_64.AppImage`) and run it. It does not
update itself, your channels are kept in `~/.config/RerunTV`, and features that need FFmpeg use the one from
your package manager. Starting at sign-in is Windows-only for now. Where the system blocks Chromium's sandbox,
as Ubuntu does by default since 24.04, the AppImage starts without it.

**The installers are not code-signed yet.** Windows SmartScreen will probably show "Windows protected
your PC" the first time you run one, and your browser may ask you to confirm the download. That is
expected for a new, unsigned open-source app and does not by itself mean anything is wrong. To go ahead,
click **More info**, then **Run anyway**.

Because the installer is unsigned, check that it really came from this project:

- Download it only from this repository's [Releases page](https://github.com/Zhubbs19/RerunTV/releases).
- Compare its SHA-256 with `SHA256SUMS.txt`, which is attached to each release:
  `Get-FileHash .\RerunTV-Setup-<version>.exe -Algorithm SHA256`
- Or verify the build provenance with the [GitHub CLI](https://cli.github.com/):
  `gh attestation verify .\RerunTV-Setup-<version>.exe --repo Zhubbs19/RerunTV`

If you would rather not run an unsigned installer, [build it from source](Building-from-Source). Signing the installers
is planned, and this section will be updated when it happens. Report anything suspicious through
[SECURITY.md](https://github.com/Zhubbs19/RerunTV/blob/master/SECURITY.md).

## First run

A new install opens a short three-page setup before Channel Setup:

1. **Welcome**: what RerunTV changes and what it does not (your media stays where it is, setup autosaves and keeps backups, network features are optional).
2. **Choose how it looks**: *Full retro look* (the default), *Gentle* (no screen flicker or channel-change static) or *Minimal* (the CRT effect off as well). See [Comfort and Photosensitivity](Comfort-and-Photosensitivity).
3. **Choose how RerunTV updates**: before the app opens, after it opens (install when you quit, or ask when ready), only when you ask, or never. See [Updates and Versions](Updates-and-Versions).

Then you land on **Channel Setup**. Continue with the [Quick Start](Quick-Start).

On a TV, the same choices are in a remote-driven wizard (welcome, channels, look, updates, remote check).

## Where your data lives

RerunTV is portable: your channels, settings, backups, plugins and library live in a **`userData`** folder next to the app, so the whole box can be copied or backed up as one folder. Setup keeps rotating backups of your settings, and the app takes a backup before an update installs. Before any big change, copy the `userData` folder somewhere safe.

## Requirements

- Windows for the packaged installers. The source also runs where Electron does, and macOS and Linux builds are configured but untested.
- [ffmpeg](https://ffmpeg.org/download.html) on your PATH is optional. It is only needed to convert videos the built-in player cannot decode. See [Supported video formats](Troubleshooting#video-will-not-play-or-the-picture-is-black).

Building from source instead? See [Building from Source](Building-from-Source).
