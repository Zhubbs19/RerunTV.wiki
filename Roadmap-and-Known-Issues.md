# Roadmap and Known Issues

RerunTV is in **beta**. This page is upfront about what is planned and what is limited. It is a plan, not a promise.

## Planned

- **Code signing** for the Windows installers, so SmartScreen stops warning. This needs a certificate and a validated publisher; the plan is to apply to an open-source signing program.
- **An Electron upgrade** to the next major version, with a full test pass first. The runtime affects the sandboxed preload, the `app://» protocol and the plugin processes, so it will not be merged on a version bump alone.
- **A ready-made demo pack** attached to each release, so people who install RerunTV can try it without Node or ffmpeg.
- **CI that builds and launches the installer** on every push, not only when a release is published.

## Known limitations

- The installers are **unsigned**, so Windows shows a SmartScreen warning. Check downloads as described in [Installation](Installation).
- **Windows is the only platform with packaged installers.** macOS and Linux builds are configured but untested.
- The **LAN features are plain HTTP**, protected by a pairing code, and meant for a network you trust. See [Security](Security).
- **Third-party plugins are trusted code.** Only install plugins you trust. See [Plugins](Plugins).
- **Playback uses the browser engine's codecs**: .mp4 (H.264) and .webm work best, and other formats are converted with ffmpeg on demand. See [Troubleshooting](Troubleshooting).
- The **Android clients** (`android-tv-client» and `android-companion-client») are in the repository but are not part of the installer and are not built by CI. Build them with Gradle.
- Some effects flicker or flash. See [Comfort and Photosensitivity](Comfort-and-Photosensitivity).

## Following along

- [Releases](https://github.com/Zhubbs19/RerunTV/releases) and the in-app **HELP > WHAT'S NEW** list what changed.
- [Issues](https://github.com/Zhubbs19/RerunTV/issues) are where bugs and ideas are tracked.
