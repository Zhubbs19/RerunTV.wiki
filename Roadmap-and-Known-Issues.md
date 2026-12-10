# Roadmap and Known Issues

RerunTV is in **beta**. This page is upfront about what is planned and what is limited. It is a plan, not a promise.

## Planned

- **Code signing** for the Windows installers, so SmartScreen stops warning. This needs a certificate and a validated publisher; the plan is to apply to an open-source signing program.

## Recently added

- **One cable-box layout in three skins**: Classic '05, HD '15 and Cloud Guide '16, which replace the other theme packs. New installs start on HD. See [Manual: Picture, Sound, Guide and Theme](Manual-Picture-Sound-and-Themes).
- **IMPORT** under LIBRARY: a folder or drive sorted into series, movies and ads in one page, recordings split into their pieces, and show memory that recognises a show's next files. See [Manual: Household, Library and System](Manual-Household-Library-and-System).
- **Program details from many sources**: .nfo files and tags in your own files, TMDB matches down to the episode, and the new TVmaze Episodes plugin. See [Manual: Channels](Manual-Channels).
- **Broadcast timing**: breaks that land on a show's fades to black, end credits sped up from where they really start, and programs fitted to half-hour and hour slots. See [Manual: Programming](Manual-Programming).
- **Channel presets** and the built-in **Video Splicer** under LIBRARY. See [Manual: Household, Library and System](Manual-Household-Library-and-System).
- **Electron 45**, and plugins that start side by side so the app opens sooner.
- **A demo pack on every release** and an **installer smoke test in CI**.

## Known limitations

- The installers are **unsigned**, so Windows shows a SmartScreen warning. Check downloads as described in [Installation](Installation).
- **Windows is the only platform with packaged installers.** macOS and Linux builds are configured but untested.
- The **LAN features are plain HTTP**, protected by a pairing code, and meant for a network you trust. See [Security](Security).
- **It is vibe-coded and has not been independently audited.** See [How This Project Is Built](How-This-Project-Is-Built).
- **Third-party plugins are trusted code.** Only install plugins you trust. See [Plugins](Plugins).
- **Playback uses the browser engine's codecs**: .mp4 (H.264) and .webm work best, and other formats are converted with ffmpeg on demand. See [Troubleshooting](Troubleshooting).
- The **Android clients** (`android-tv-client» and `android-companion-client») are in the repository but are not part of the installer and are not built by CI. Build them with Gradle.
- Some effects flicker or flash. See [Comfort and Photosensitivity](Comfort-and-Photosensitivity).

## Following along

- [Releases](https://github.com/Zhubbs19/RerunTV/releases) and the in-app **HELP > WHAT'S NEW** list what changed.
- [Discussions](https://github.com/Zhubbs19/RerunTV/discussions) are for questions and ideas, and [Issues](https://github.com/Zhubbs19/RerunTV/issues) are where bugs are tracked.
