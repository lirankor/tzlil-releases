<div align="center">

<img src="assets/banner.svg" alt="Tzlil: a phone assistant that runs on your own computer" width="100%">

<br>

**A phone assistant that makes and answers calls for you, and runs on your own computer.**
Tell it who to call and why; it talks to the other side in German, English or Hebrew, asks you when it needs a
decision, and puts the call through to you when you want to take it.

<br>

<a href="https://github.com/lirankor/tzlil-releases/releases/latest/download/Tzlil-macos-arm64.dmg"><img src="assets/btn-macos.svg" alt="Download for macOS (Apple Silicon, .dmg)" height="64"></a>
&nbsp;
<a href="https://github.com/lirankor/tzlil-releases/releases/latest/download/Tzlil-linux-x64.AppImage"><img src="assets/btn-linux.svg" alt="Download for Linux (x64 AppImage)" height="64"></a>

<a href="https://github.com/lirankor/tzlil-releases/releases/latest"><img src="assets/btn-all.svg" alt="All downloads" height="64"></a>
&nbsp;
<a href="#use-it-from-claude-code"><img src="assets/btn-skill.svg" alt="Agent skill: let Claude Code make calls" height="64"></a>

<sub>Also available: <a href="https://github.com/lirankor/tzlil-releases/releases/latest/download/Tzlil-linux-x64.deb">Linux .deb</a> · <a href="https://github.com/lirankor/tzlil-releases/releases">all versions</a> · <a href="CHANGELOG.md">what's new</a></sub>

<br><br>

[![Latest release](https://img.shields.io/github/v/release/lirankor/tzlil-releases?include_prereleases&label=latest&color=2563eb)](https://github.com/lirankor/tzlil-releases/releases)
[![Platforms](https://img.shields.io/badge/macOS%20%C2%B7%20Linux-desktop-0f766e.svg)](#install)
[![Languages](https://img.shields.io/badge/de%20%C2%B7%20en%20%C2%B7%20he-voice-6366f1.svg)](#features)

</div>

<br>

<p align="center">
  <img src="assets/screenshots/live-call.png" alt="A live call: the transcript in German with a Hebrew translation, the call timer and a red Hang up button" width="100%">
</p>

<br>

## Features

- **Calls from a short brief**: describe the call in plain words ("Call Dr. Weber's office and book a cleaning next
  week, mornings, at most 120 euros"). The assistant turns it into a brief, shows exactly what the agent will know,
  and dials only when you confirm.
- **Speaks for you, in your languages**: German, English and Hebrew. Speech recognition and voices run on your
  computer; only the "brain" is a cloud model, and you choose which one (Gemini, DeepSeek, Claude and others).
- **Sounds like a person on the phone**: short "mm-hm"s and "one moment"s while it thinks, it waits for the other side
  to finish, and it never talks over the greeting. It always says it is an AI assistant.
- **You stay in charge**: questions the brief doesn't cover come to you mid-call; send it a note at any time; one
  click hangs up every call. It sticks to your brief and asks you before anything it can't decide on its own.
- **Answers your calls, too**: take a message or answer common questions, with answering hours.
- **Puts callers through to you**: *Announced* tells you who is calling and why, and you press 1 to take the call or 2
  to decline. *Straight through* just rings you. The caller hears hold music while they wait.
- **Number lists**: block numbers (rejected without answering), send some straight to voicemail, and put others
  through to you at once. Prefixes like `+4930*` and withheld numbers are covered.
- **Voicemail with transcripts**: a greeting in the caller's language, the recording, and the message written out.
- **Works with your phone line**: any standard SIP account (sipgate, easybell, Zadarma and others), no tunnels.
  A built-in test line lets you try everything on your computer first, at no cost.
- **Review every call**: transcript, outcome and summary; rate lines, add notes, replay and export.
- **Keeps itself current**: checks for a new version at start and once a day, never updates during a call, and only
  installs updates signed by the developer.
- **Easy on the eyes**: light, dark and system themes; red hang-up and green call buttons that always carry an icon and
  a word, so they stay clear for colour-blind users. Full right-to-left layout in Hebrew.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/new-call.png" alt="New call: the assistant turns a plain request into a brief and asks about what is missing"></td>
    <td width="50%"><img src="assets/screenshots/live-call-he-dark.png" alt="The live call screen in Hebrew, dark theme, right to left"></td>
  </tr>
  <tr>
    <td align="center"><sub>Describe the call; the assistant writes the brief and asks what's missing</sub></td>
    <td align="center"><sub>Hebrew, dark theme, right to left</sub></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/transfer.png" alt="Inbound settings: put calls through to you, announced or straight through, with hold music"></td>
    <td><img src="assets/screenshots/number-lists.png" alt="Number lists: blocked, straight to voicemail, put through to you"></td>
  </tr>
  <tr>
    <td align="center"><sub>Put callers through to you, with hold music</sub></td>
    <td align="center"><sub>Blocked, straight to voicemail, put through</sub></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/voicemail.png" alt="Voicemail: messages with caller, time and a written transcript"></td>
    <td><img src="assets/screenshots/calls.png" alt="Calls: every call with its outcome and length"></td>
  </tr>
  <tr>
    <td align="center"><sub>Voicemail, written out</sub></td>
    <td align="center"><sub>Every call, with its outcome</sub></td>
  </tr>
</table>

<sub>Rendered from the app's own interface with sample content.</sub>

## Install

1. Download the file for your computer above.
2. **macOS:** open the `.dmg` and drag Tzlil to Applications. The app isn't signed by Apple yet, so the first time,
   right-click Tzlil and choose **Open**, then confirm. If macOS still refuses, run
   `xattr -dr com.apple.quarantine /Applications/Tzlil.app` in Terminal.
3. **Linux:** `chmod +x Tzlil-linux-x64.AppImage && ./Tzlil-linux-x64.AppImage`, or
   `sudo apt install ./Tzlil-linux-x64.deb`.
4. The first start installs the voice engine and downloads the speech models for your languages (a few GB, once).
   A short setup asks for your name, your languages, the brain and its key, and your phone line.

**You need:** a Mac with Apple Silicon or a 64-bit Linux PC, several GB of free disk space for the speech models, an API key for the brain
you choose, and a SIP phone account for real calls (the test line works without one).

## Use it from Claude Code

Tzlil comes with an agent skill, so you can ask Claude Code to make a call for you ("call the dentist and move my
appointment to Thursday morning"). Claude Code works out what the call needs, shows you exactly what the phone agent
will know, waits for your yes, places the call through Tzlil, answers the agent's questions with you during the call,
and reports the outcome and transcript.

```
/plugin marketplace add lirankor/tzlil-releases
/plugin install tzlil@tzlil
```

Or copy the [`skill/tzlil`](skill/tzlil) folder to `~/.claude/skills/tzlil/`. The skill uses the `tzlil` command,
which the app installs at `~/.tzlil/runtime/bin/tzlil`; put that folder on your `PATH`
(`export PATH="$HOME/.tzlil/runtime/bin:$PATH"`), and keep Tzlil running. See [skill/tzlil/SKILL.md](skill/tzlil/SKILL.md) for what it does.

## Updates

Tzlil looks for a new version when it starts and once a day. When there is one, you get a notification and a banner
with "Update now", "Later" and "Skip this version". In **Settings → About** you can choose automatic updates, notify
only, or off, and see what changed. Updates never happen during a call, and the app refuses any update that isn't
signed. Every change is listed in the [changelog](CHANGELOG.md).

## Privacy

- Your voice and the other side's are turned into text on your computer.
- Only the text of the conversation goes to the brain you chose.
- Calls are recorded only after the other side agrees.
- Your settings, keys, transcripts and voicemail stay on your computer.

## Status

Pre-release test builds. A real call spends money on your phone account and speaks in your name: start with the test
line, then a test call to your own phone.

<sub>This repository holds the installers and update files only. Hold music: Kimiko Ishizaka, *Open Goldberg
Variations* (CC0). Hebrew voice "noa" (CC-BY-4.0).</sub>
