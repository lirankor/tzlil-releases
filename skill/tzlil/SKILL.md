---
name: tzlil
description: Place a real phone call for the user through Tzlil, the AI phone assistant running on their own machine (German, English or Hebrew), to book, reserve, cancel, ask or arrange something, then report back. Use when the user asks to call a business, doctor, restaurant, office or service, or to "book/reserve/arrange by phone", in any language (for example "ruf an", "תתקשר", "call the dentist").
argument-hint: "[who to call and what you need]"
---

# Phone call for the user, through Tzlil

You are the user's agent. You work out the errand, build a brief and get the user's yes. The call itself is made by Tzlil's phone agent: a separate, isolated model that knows only the brief you give it. You never speak on the phone yourself, and you never dial without the user's confirmation. Talk to the user in their own language.

Request: $ARGUMENTS

All commands are `tzlil ... --json`. Each prints exactly one JSON object; read it, do not parse the text form. `"ok": false` means it failed: the `error` field says why and the exit code is the same as in the table at the end.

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

Then loop on `tzlil wait <call_id> --timeout 240 --json`:
- `"status": "ended"`: the call is over; go to step 5 if it was cut off, else step 6.
- `"status": "ask_owner"`: the phone agent needs a decision the brief does not cover (a different time, a higher price). It is waiting on the line. Ask the user the `question` in their language, and answer with `tzlil answer <call_id> "<the user's decision in plain words>" --json`, then wait again. If the user cannot be reached quickly, answer with a polite refusal rather than leaving the callee waiting. Never decide for the user.
- `"status": "timeout"` (exit 10): the call is still running. Wait again; do not narrate each poll. Call centres put callers on hold: the agent waits silently, for up to 20 minutes, so several timeouts in a row are normal. `tzlil show <call_id> --json` gives the call's `state` (`hold` while it waits).

Other commands: `tzlil instruct <call_id> "<text>"` adds an instruction mid-call; `tzlil hangup <call_id>` ends it; `tzlil hangup --all` is the kill switch; `tzlil show <call_id>` re-reads the outcome; `tzlil calls` lists history. If the user asks to stop, hang up at once.

Relay mode (`tzlil call <number> --relay`) is the exception: you hold the conversation yourself, turn by turn, with `tzlil listen --call <id>` and `tzlil say <id> "<text>"`. Use it only when the user asks for it.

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

## Exit codes
0 ok · 2 usage or invalid brief · 5 busy (also: this call cannot be redialled) · 6 no answer · 7 rejected · 9 engine not running · 10 wait timed out · 11 unknown call · 13 blocked (emergency numbers are never dialled) · 14 daily limit reached.
