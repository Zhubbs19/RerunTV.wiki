# RerunTV wiki

A desktop simulator of an old broadcast cable box. Point channels at folders in your own
media library, then surf channels like it's live TV — complete with CRT scanlines, screen
flicker, a channel-change static burst, and an early-2000s digital program guide.

**The signature feature:** channels are never "restarted." Each channel gets an anchor time
the moment you assign it, and whenever you tune in, the app calculates what *would* be
playing right now if that folder had been looping continuously since then — just like
flipping to a real channel mid-show. Nothing runs in the background; it's arithmetic
against the wall clock, so closing the app for a week costs nothing and the schedule is
still "correct" when you come back.

| | |
| --- | --- |
| ![Live TV](https://raw.githubusercontent.com/Zhubbs19/RerunTV/master/docs/screenshots/live.jpg) | ![Program guide](https://raw.githubusercontent.com/Zhubbs19/RerunTV/master/docs/screenshots/guide.jpg) |
| ![Channel setup](https://raw.githubusercontent.com/Zhubbs19/RerunTV/master/docs/screenshots/setup.png) | ![Time machine](https://raw.githubusercontent.com/Zhubbs19/RerunTV/master/docs/screenshots/time-machine.jpg) |

*(Screenshots show the bundled synthetic demo library, not real shows.)*

> **Vibe-coded.** RerunTV was written almost entirely by an AI coding agent (Claude Code) under the project owner's direction, and it has not had an independent code review or security audit. See [How This Project Is Built](How-This-Project-Is-Built).

> **Beta software.** Releases are numbered `0.2.0-beta.N`. The Windows installers are **not code-signed yet**, so Windows will warn you the first time you run one. See [Installation](Installation) for why and how to check a download.

## Start here

- [Installation](Installation): download, the SmartScreen warning, first run, where your data lives
- [Quick Start](Quick-Start): your first channel in a few minutes, or try the demo library
- [Keyboard Controls](Keyboard-Controls): every key, plus the time machine
- [Comfort and Photosensitivity](Comfort-and-Photosensitivity): flicker, static and flashing effects and how to turn them down

## Learn the app

- [Features](Features): the full feature list
- The manual, by topic: [Getting started](Manual-Getting-Started) · [Channels](Manual-Channels) · [Programming](Manual-Programming) · [Picture, sound and themes](Manual-Picture-Sound-and-Themes) · [Household, library and system](Manual-Household-Library-and-System) · [Special channels](Manual-Special-Channels) · [The setup screen](Manual-Using-the-Setup-Screen) · [The plug-ins tab](Manual-Plugins-Tab)
- [Plugins](Plugins) and [Themes](Themes)
- [Headless, LAN and Remotes](Headless-LAN-and-Remotes)
- [Updates and Versions](Updates-and-Versions)

## Get help

- [Troubleshooting](Troubleshooting), the [FAQ](FAQ) and the [Roadmap and Known Issues](Roadmap-and-Known-Issues)
- [Ask a question or share an idea](https://github.com/Zhubbs19/RerunTV/discussions) (Discussions)
- [Report a bug or ask for a feature](https://github.com/Zhubbs19/RerunTV/issues/new/choose)
- Security issues: [Security](Security) (please report privately)

## Build on it

- [How This Project Is Built](How-This-Project-Is-Built) (it is vibe-coded, with an AI coding agent)
- [Building from Source](Building-from-Source), [Development](Development), [Architecture](Architecture)
- [Plugin Development](Plugin-Development)

RerunTV is MIT licensed and is not affiliated with or endorsed by any broadcaster, network or studio. It ships no media: you bring your own.
