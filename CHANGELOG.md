# Changelog

What changed in each version of Tzlil. The app shows the newest entry when it offers an update ("What's new").
Version numbers: **X.0.0** a major change, **0.X.0** new features, **0.0.X** fixes only. Dates are UTC.

## 0.2.0 – 2026-12-23

### New
- **Put callers through to you.** Tzlil can connect a caller to your phone, with two ways to do it:
  - **Announced** (the default): the caller hears "one moment, I'll put you through" and hold music. You hear who is
    calling and why, then press 1 to take the call or 2 to decline. Saying yes or no works too.
  - **Straight through:** your phone rings and the caller is connected as soon as you answer.

  If you decline or don't answer, Tzlil takes a message or sends the caller to voicemail. The part of the call after
  you're connected is never recorded.
- **Number lists**, checked before Tzlil answers:
  - **Blocked:** rejected without being answered.
  - **Straight to voicemail.**
  - **Put through to you.**

  Lists take exact numbers or prefixes like `+4930*`, each with a label, and there's a setting for withheld numbers.
  You can also paste a whole list.
- **Voicemail.** A greeting in the caller's language, a tone, up to two minutes, and a written transcript. A new
  Voicemail screen has playback and an unread badge.
- **Hold music.** Three excerpts from Kimiko Ishizaka's *Open Goldberg Variations* (CC0) and one original loop. You
  can preview them and set the volume.
- **Automatic updates.** Tzlil checks for a new version when it starts and once a day. When one exists it shows a
  notification and a banner ("Update now", "Later", "Skip this version"). Settings → About sets automatic, notify
  only, or off. Tzlil never updates during a call, and every update is signed.
- **Restart engine.** A line you just added can start without quitting the app.
- **Agent skill for Claude Code**, covering every `tzlil` command:
  - `tzlil follow` lets an agent watch a call live, line by line, and answer the phone agent's questions straight away.
  - Voicemail can be read, marked as heard and deleted from the command line.
  - Number lists can be managed on request.

### Fixed
- **First start.** A fresh install could stop while downloading the speech models ("HTTP 404"). It now completes.

### Improved
- **Start-up screen.** An ordinary start shows a calm splash. The step-by-step setup screen only appears when the voice
  engine is being installed.

## 0.1.0 – 2026-12-22

First test builds for macOS (Apple Silicon) and Linux (x64).

- **Calls from a short brief.** Describe the call to the assistant or fill in the form, check what the agent knows,
  confirm, and follow the live transcript. When something isn't covered by the brief, Tzlil asks you mid-call.
- **German, English and Hebrew.** Speech recognition and voices run on your computer. The "brain" is a cloud model of
  your choice: Gemini, DeepSeek, Claude and others.
- **Natural conversation.** Short "mm-hm"s and "one moment"s while it thinks, it knows when the other side has finished
  speaking, and it keeps the other side's greeting in full.
- **Answering calls** for a narrow purpose (take a message, answer common questions), with answering hours and
  allow/deny lists.
- **The test line.** Try calls on your own computer, with no phone line and no cost.
- **Call review.** Rate lines, add notes, replay calls and export them.
- **Design.** Light, dark and system themes. Hang-up buttons are red and call buttons are green, and each always shows
  an icon and a word, so they stay clear for colour-blind users.
