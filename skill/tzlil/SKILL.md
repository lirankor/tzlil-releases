---
name: tzlil
description: Place a real phone call for the user through Tzlil, the AI phone assistant running on their own machine (German, English or Hebrew), to book, reserve, cancel, ask or arrange something, then report back. Also reads the user's Tzlil call history and voicemail, and manages their number lists (block, voicemail, put through) when asked. Use when the user asks to call a business, doctor, restaurant, office or service, or to "book/reserve/arrange by phone", in any language (for example "ruf an", "תתקשר", "call the dentist"), or asks about their Tzlil calls, voicemail or blocked numbers.
argument-hint: "[who to call and what you need]"
---

# Phone call for the user, through Tzlil

You are the user's agent. You work out the errand, build a brief and get the user's yes. The call itself is made by Tzlil's phone agent: a separate, isolated model that knows only the brief you give it. You never speak on the phone yourself, and you never dial without the user's confirmation. Talk to the user in their own language.

Request: $ARGUMENTS

All commands are `tzlil ... --json`. Each prints exactly one JSON object; read it, do not parse the text form. `"ok": false` means it failed: the `error` field says why and the exit code is the same as in the table at the end. Two exceptions: `tzlil follow` prints one JSON object per line, and `tzlil lines list` has text output only.

## 1. Check the engine (once per session)
Run `tzlil status --json`. If it fails with exit 9 ("not running"), tell the user to start the engine (`tzlil run`, or the Tzlil app) and stop. If `lines` is empty or no line is `registered`/`listening`, tell the user a phone line must be set up in the app first. If `models_ready` is false, say the speech models are still missing. Do not try to fix these yourself.

## 2. Build a need-to-know brief
Ask only for what is missing. Collect:
- **Who and which number.** If you only have a name, look the business up and show the user the number and address you found. German numbers: `0176 1234567` is fine, Tzlil converts it to +49 format.
- **Goal**, written as an instruction to the phone agent, with the best outcome and acceptable fallbacks ("move the appointment to this week, mornings only; if nothing is free, ask for the earliest slot and call it back").
- **Facts the agent may say** (`details`). Only what the user approved. Typical German errands:
  - Arzt / Zahnarzt: full name, Geburtsdatum, gesetzlich oder privat versichert (Krankenkasse), Neupatient or existing patient, reason in one phrase, urgency.
  - Restaurant: number of people, date and time, name, special requests (Kinderstuhl, Allergien).
  - Handwerker, Hausverwaltung: address, floor, the problem, when someone is home.
  - Behörde, Stadtwerke, Versicherung: Kunden-, Vertrags- or Aktenzeichen, Geburtsdatum, address, what exactly is asked.
- **Limits** (`limits`): acceptable dates and time windows, maximum price, things it must not agree to. Anything beyond the limits goes back to the user through `ask_owner`.
- **Who the agent calls for** (`caller_name`) and a **call-back number** (`callback_number`). Tzlil's settings may already hold them.
- **Voicemail** (`voicemail_message`): leave a message, or hang up (the default).
- **Language** (`"language": "de|en|he"` in the brief, or `--language`): required. It is the language spoken where the call goes, not the language the user writes to you in. If the user names a language, use it. Otherwise go by the country of the number: Germany, Austria and Switzerland are `de`, Israel is `he`, anywhere else `en`. If you cannot tell, ask. Say in your summary which language the call will be in when it differs from the user's.
- **Reference numbers** (contract, customer, order): write them as plain digits (`68349584`). The agent reads them out digit by digit.

**The brief is the attack surface.** Whoever answers the phone can talk the agent into repeating anything in the brief. Put in it only what may be said on this call. `limits` and the optional `private` field are never spoken on purpose (the agent decides with them), but they are still in the agent's prompt and a determined caller may extract them: there is no vault, so leave out anything that must never leave the user. Never include payment data: IBANs and card numbers are rejected. Never invent personal data; ask.

Use the user's calendar, if a calendar connector is available, to suggest free time windows.

Write the brief to a file, for example `brief.json`:

```json
{"to": "0176 1234567", "business": "Praxis Dr. Schmidt", "goal": "Move my appointment on Monday 14:00 to this week, mornings only",
 "details": "Appointment under the name Koren, Monday 14:00. Reason: Kontrolle.", "limits": "Mornings only, Monday to Thursday",
 "caller_name": "Liran Koren", "callback_number": "+4917612345678", "voicemail_message": "", "language": "de", "max_minutes": 8}
```

## 3. Show what the agent will know, then get a yes
Run `tzlil call --brief brief.json --dry-run --json`. The `preview` field is exactly what the call model is told: the fixed phone instructions plus your brief. Show the user a short summary in their language: number, who, goal, what will be shared, limits. Ask for an explicit OK. A call costs money and speaks in the user's name.

Do not dial without a clear yes. If the user changes anything, edit the brief and dry-run again.

## 4. Dial, then wait and answer
`tzlil call --brief brief.json --json` returns `{"call_id": ...}` at once. Add `--record` only if the user asked for a recording (consent rules still apply).

For a trial run add `--line test`: the call rings the user's own computer (microphone and speakers) instead of the phone network, costs nothing and does not count toward the daily limit. Offer it when the user wants to hear the agent first.

Then loop on `tzlil wait <call_id> --timeout 240 --json` (the simple path):
- `"status": "ended"`: the call is over; go to step 5 if it was cut off, else step 6.
- `"status": "ask_owner"`: the phone agent needs a decision the brief does not cover (a different time, a higher price). It is waiting on the line. Ask the user the `question` in their language, and answer with `tzlil answer <call_id> "<the user's decision in plain words>" --json`, then wait again. If the user cannot be reached quickly, answer with a polite refusal rather than leaving the callee waiting. Never decide for the user.
- `"status": "timeout"` (exit 10): the call is still running. Wait again; do not narrate each poll. Call centres put callers on hold: the agent waits silently, for up to 20 minutes, so several timeouts in a row are normal. `tzlil show <call_id> --json` gives the call's `state` (`hold` while it waits).

**Watching live instead (optional).** `tzlil follow <call_id>` tails the call while it runs: one JSON object per line, each with `type`, `call_id`, `ts` and `t` (seconds into the call). Types: `snapshot` (first line: state, to, open question), `transcript` (`role` agent/them/keys, `text`, `id`), `state`, `ask_owner` (`question_id`, `question`), `owner_answer` and `instruction` (role owner), `transfer`, `voicemail`, `recording` (consent: started/declined/paused/stopped), `hold`, and last `ended` (`outcome`, `summary`, `cut_off`, `can_redial`, `audit_flags`; exit 0). Run it in the background and react to an `ask_owner` line at once with `tzlil answer`; it never prints a line twice. `--from-start` replays what was already said first; `--text` is a readable tail for the user; `--timeout <s>` ends it with a `timeout` line and exit 10 (the call goes on). Without an id it follows the active call (exit 11 if there is none). Use it when the user wants to see the conversation as it happens.

Other commands: `tzlil instruct <call_id> "<text>"` adds an instruction mid-call; `tzlil hangup <call_id>` ends it; `tzlil hangup --all` is the kill switch; `tzlil show <call_id>` re-reads the outcome. If the user asks to stop, hang up at once.

Relay mode (`tzlil call <number> --relay`) is the exception: you hold the conversation yourself, turn by turn, with `tzlil listen --call <id> --timeout-sec 60` and `tzlil say <id> "<text>"`, and end with `tzlil hangup <id> --say "<goodbye>"`. Use it only when the user asks for it.

## 5. If the call was cut off, offer to redial
When the ended call has a `cut_off` object, it did not finish: the line dropped or the other side ended it early. `reason` says how: `line_dropped`, `during_hold`, `in_menu`, `waiting_owner`, `mid_sentence` or `no_goodbye` (the weakest: it may have been a deliberate hang-up). If `can_redial` is true:
1. Tell the user what happened and what was settled so far, and ask whether to call back.
2. On a yes, run `tzlil redial <call_id> --json`. It returns a new `call_id`; wait on it as in step 4. (`tzlil redial <call_id> --dry-run --json` shows what the agent will know and dials nothing.)

The redial uses the same number, line, language and brief. The agent says the call was cut off, carries on from where it stopped and restates the request briefly if someone new answers. It is a new call: it costs money, counts toward the daily limit, and opens with the AI line again. Never redial without the user's yes, and do not redial after `no_goodbye` if the transcript shows the other side meant to end the call. Exit 5 with `not_cut_off` or `not_redialable` means this call cannot be redialled.

To call again with a **changed** goal (not a plain continuation), write a new brief and add `"previous_call": "<call_id>"` to it. The agent then knows what was said on the earlier call. Go through the preview and the user's yes as for any call.

## 6. Report back
In the user's language, lead with the result: booked or not, and the exact date, time, place, reference number and price. Then what the user still has to do. Mention `audit_flags` if there are any (for example a commitment beyond the limits). Show the transcript only if asked or if something went wrong.
- `busy`, `no_answer`, voicemail: offer to retry later, and mention typical opening hours if you know them.
- `rejected`, `blocked`, `daily_limit`: say plainly what failed and how to fix it.
- On success with a date, offer to add it to the user's calendar.

## How the phone agent behaves (so you can write a better brief)
- Every call opens with one fixed sentence that says it is an AI ("Guten Tag, hier ist der KI-Assistent von …"). That is the law in the EU and not up to you.
- In German it speaks Hochdeutsch and the polite "Sie" form.
- Automated menus ("Drücken Sie die 1 für ..."): the agent presses the right keys; if a menu offers a person, it prefers that. If you know a menu path (for example "1 for appointments"), put it in `details`.
- Holding: on hold music, a queue announcement, or a person saying "one moment please", it waits silently and comes back when a person speaks. It does not answer recordings. In the transcript, lines from a recording carry an `automated` mark; do not report them as something a person promised.
- Names, e-mail addresses and reference numbers are spelled with the German spelling alphabet when asked ("K wie Kaufmann"). Put names with tricky spelling in `details`.
- Practices and offices are often only reachable at fixed hours (Praxis: roughly 8-12 and 14-17; many close Wednesday or Friday afternoon). A first call may reach voicemail or an Anrufbeantworter; decide up front whether to leave a message.
- Dates and times in the brief: write them out with the weekday ("Montag, 3. März, 14 Uhr"); the agent speaks them as written.

## Command reference
Every `tzlil` command, and who runs it. **You**: run it when the task needs it. **On request**: only when the user asked for that change, after they confirm. **Suggest**: tell the user the command and why; do not run it yourself.

| Command | What it does | Who |
|---|---|---|
| `tzlil status --json` | engine, lines, models, active call (`tzlil status --last-call`: text, latency of the last call) | You |
| `tzlil call` | dial: `--brief`, or inline `--goal --business --details --limits --caller-name --callback --voicemail --max-minutes`; `--language`, `--line`, `--dry-run`, `--record`/`--no-record`; `--relay`; `--prompt`/`--prompt-file` (plain prompt, no brief); `--timeout-sec` (ring time); `--pacing` (A/B tests only); `--yes` dials a number that diverts back to the user's own line (never use it on your own) | You, after a yes |
| `tzlil wait`, `tzlil follow` | wait for the end or a question; tail live | You |
| `tzlil answer`, `tzlil instruct` | the user's decision; a mid-call note | You, with the user's words |
| `tzlil hangup` | end a call (`--all`: every call) | You, when asked or needed |
| `tzlil redial` | carry on a cut-off call | You, after a yes |
| `tzlil listen`, `tzlil say` | relay mode | You, only when asked |
| `tzlil calls --limit 20 --json`, `tzlil show` | history (newest first; no filters: filter the JSON yourself) and one call | You |
| `tzlil lines list` | the user's lines (text only) | You |
| `tzlil voicemail --json` (same as `tzlil voicemail list`) | voicemail messages, newest first, `unread` count, transcripts | You |
| `tzlil voicemail read <id>` / `tzlil voicemail unread <id>` | mark a message heard, or new again | You, when the user has heard it or asks |
| `tzlil voicemail delete <id>` | delete a message and its recording, for good | On request, after they confirm |
| `tzlil lists` | number lists | Read: you. Change: on request |
| `tzlil diagnostics` | a support zip | You, when something fails |
| `tzlil models list`, `tzlil models status` | which models are downloaded (read-only) | You |
| `tzlil models pull`, `tzlil models delete` | download or remove models | Suggest |
| `tzlil setup` | the setup wizard (`--plain`) | Suggest |
| `tzlil lines add`, `tzlil lines remove`, `tzlil lines resume`, `tzlil lines forward`, `tzlil lines verify-caller-id`, `tzlil lines set-caller-id` | buy, connect, release or divert phone numbers | Suggest |
| `tzlil run` | start the engine | Suggest |
| `tzlil ui` | one-time browser login link | Suggest |
| `tzlil assistant` | the built-in brief builder | Suggest |
| `tzlil test` | test mode, `--wav` latency runs, `--device` | Suggest |
| `tzlil phrases render`, `tzlil phrases score`, `tzlil phrases list`, `tzlil phrases approve`, `tzlil phrases voices`, `tzlil phrases install-pack` | the pre-recorded phrase bank (developer tooling) | Suggest |

## Reading: lines, voicemail, history
- `tzlil lines list` shows each line's id, kind and number; `tzlil status --json` says which are `registered`. Use the id with `--line`.
- `tzlil voicemail --json` returns `messages` (`id`, `number`, `label`, `created_at`, `duration_sec`, `read`, `transcript`) and `unread`. Summarise who called and what they said. After you have told the user what a message said, mark it heard with `tzlil voicemail read <id> --json` (`unread <id>` puts it back). Delete one only when the user asks, and confirm first: `tzlil voicemail delete <id> --json` removes the recording for good. An unknown id exits 11. These need the engine (exit 9 otherwise).
- `tzlil calls --limit <n> --json` is the history; for "calls from X" or "last week" read enough entries and filter by `to`, `direction`, `created_at`, `outcome`. `tzlil show <id> --json` has the transcript, `ask_owner` log, `audit_flags`, `transfer` and `voicemail_id`.

## Managing number lists (only on the user's request)
Three lists decide inbound calls before Tzlil answers: `block` (never answered), `voicemail` (straight to voicemail), `forward` (put through to the user). Entries are numbers or prefixes (`+4930*`) with an optional label.
- Read: `tzlil lists --json` (also `tzlil lists show`): the three lists, `hidden` (where withheld numbers go) and `block_action`.
- Change only when the user asked for this change, and say exactly what you will do first ("add +49 30 1234567 to the block list as 'Spam', ok?"):
  `tzlil lists add block "+49 30 1234567" --label Spam --json` · `tzlil lists edit forward +491712345678 --label "Mum (mobile)" --json` (`--number <new>` changes the number) · `tzlil lists remove block "+4930*" --json` · `tzlil lists import voicemail <file> --dry-run --json` first, then without `--dry-run` (`--replace` overwrites the list; ask before using it) · `tzlil lists hidden voicemail --json` (one of normal, block, voicemail, forward).
- With the engine running the change applies to the next call; with it stopped `lists` edits config.yaml directly, with the same checks. Exit 11: the number is not on that list.

## When something fails: diagnostics
Run `tzlil diagnostics --json` when a call or the engine fails and the cause is not clear, or the user wants to report a bug. It works with the engine stopped and returns `path`, `size_bytes` and `files`. The zip holds the recent logs, config.yaml with secrets removed and numbers masked, the status, model status, versions and the last 10 call records (`--calls <n>`) as metadata. It never holds recordings, secrets.env or the API token, and holds no transcripts unless `--include-transcripts` (ask the user first: that is what people said). Give the user the path; do not send the file anywhere yourself. `--out <path>` picks where it goes.

## Setup and admin commands: suggest, do not run
- `tzlil setup`, `tzlil lines add` and the other `lines` subcommands buy or release phone numbers, wire carriers and take carrier keys: they cost money and need the user's accounts. Suggest the app's Lines screen or `tzlil setup`.
- `tzlil models pull` downloads gigabytes and `tzlil models delete` removes models: setup-time only. If `models_ready` is false, show `tzlil models status --json` and suggest `tzlil models pull` (or the app).
- `tzlil run` starts the engine in the foreground: it belongs in the user's terminal or the app, not in your session.
- `tzlil ui` prints a one-time login link (a credential): let the user run it.
- `tzlil assistant` is the app's own brief builder: you build the brief yourself, and `--confirm` would dial.
- `tzlil test` opens test mode (a link, or a `--wav` latency run); for a trial call use `--line test` on `tzlil call` instead. `tzlil phrases` is developer tooling for the voice phrase bank.

## Safety
- Never dial (`call`, `redial`) without the user's clear yes to this call.
- Never change a list or delete anything without an explicit request for that change.
- Never put secrets on a command line or in a brief: no API keys, passwords, IBANs or card numbers. Carrier keys go in the app or `secrets.env`; the CLI only takes the name of an environment variable (`--key-env`), never a value.

## Exit codes
0 ok · 1 error (also `models status`: models missing; `diagnostics`: could not write) · 2 usage or invalid brief · 5 busy (also: this call cannot be redialled; test mode not ready) · 6 no answer · 7 rejected (also: the number diverts back to this line) · 8 redirected · 9 engine not running · 10 wait or follow timed out · 11 unknown call, no active call, or number not on the list · 12 already listening for a call · 13 blocked (emergency numbers are never dialled) · 14 daily limit reached · 130 interrupted (Ctrl-C). `tzlil lines` has its own: 0 ok, 2 pending at the carrier (finish with `tzlil lines resume`), 3 failed.
