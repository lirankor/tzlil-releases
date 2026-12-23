# Tzlil (צליל) – Phone Assistant: downloads

Installers and update files for **Tzlil**, a local AI phone assistant. It places and answers calls over your own SIP line,
speaks German, English and Hebrew, and asks you when it needs a decision. Speech runs on your computer; only the
"brain" (the language model you choose) is a cloud API.

This repository holds release files only. The source code is in a separate repository.

## Download

| System | File |
|---|---|
| macOS (Apple Silicon) | [Tzlil-macos-arm64.dmg](https://github.com/lirankor/tzlil-releases/releases/latest/download/Tzlil-macos-arm64.dmg) |
| Linux (x64) | [Tzlil-linux-x64.AppImage](https://github.com/lirankor/tzlil-releases/releases/latest/download/Tzlil-linux-x64.AppImage) · [.deb](https://github.com/lirankor/tzlil-releases/releases/latest/download/Tzlil-linux-x64.deb) |

All versions and their notes: [Releases](https://github.com/lirankor/tzlil-releases/releases).

## Install

- **macOS:** open the `.dmg` and drag Tzlil to Applications. The app is not signed by Apple yet, so the first time,
  right-click Tzlil and choose **Open**, then confirm. If macOS still refuses:
  `xattr -dr com.apple.quarantine /Applications/Tzlil.app`
- **Linux:** `chmod +x Tzlil-linux-x64.AppImage && ./Tzlil-linux-x64.AppImage`, or `sudo apt install ./Tzlil-linux-x64.deb`.

The first start installs the voice engine and downloads the speech models (a few GB, once).

## Updates

Tzlil checks this repository for a new version when it starts and once a day, and tells you when one is ready
(Settings → About sets automatic, notify only, or off). It never updates during a call. Every update is signed, and
the app refuses files that are not.

`latest.json` in each release is the file the app reads to find updates; do not edit it by hand.

## Status

Pre-release test builds. A real call spends money on your SIP account and speaks for you: start with a test call to
your own phone.
