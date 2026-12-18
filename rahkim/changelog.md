# Rahkim changelog

Core rule changes are made in the n8n **Rahkim Master Template** first.
Demos and client copies are updated from it.

## 2026-12-15: Master Template upgrade (draft)

- Works for people who text first, not only missed-call text-backs.
- First reply always introduces Rahkim and gives the STOP line, even when
  the first text is a complaint or question.
- New **EXTRA JOBS** block: lead QUALIFY questions, reminder confirmations
  (C, YES, CONFIRM), and review-request replies.
- Universal safety rule for any business: life in danger, call 911;
  self-harm, call or text 988 or 911.
- Answers questions from BUSINESS FACTS only, otherwise offers a callback.
- Handles complaints, billing, vendors, job seekers, wrong numbers, spam,
  photos and voice notes.
- Replies in the person's language; logs stay in English. Spanish opt-out
  words ALTO and PARAR added.
- Never takes payment or card numbers by text.
- Never mentions the system time from the context line.
- log_request now accepts confirm, complaint and message request types.
- Added a guardrail that redacts API keys and passwords before logging or
  alerting.
- Tested in n8n chat: Spanish billing complaint handled in Spanish, logged
  as a routine complaint in English, no alert sent.

## 2026-12-15: Core rule fixes after demo testing

Testing the demos found three problems, all fixed in the core rules:

1. **STOP reply leaked an instruction.** Rule 6 now gives the exact STOP,
   HELP and START replies in quotes and says to send nothing more.
2. **Rahkim picked a time for the person.** Rule 3 now says to offer up to
   3 times, let the person choose, and log only after they pick.
3. **Symptoms showed up in notes.** Rule 7 now allows only a short general
   label, such as "emergency signs reported, sent to 911", with nothing
   added after it.

## 2026-12-15: All 7 demos updated and published

- The new core rules, tools and guardrails were copied from the Master
  Template to all 7 demos: HVAC, Med Spa, Vet, Chiro and PT, Property
  Management, Injury Law and Dental.
- Every demo now has the context line, alert_office emails, HELP and START
  handling, the PII and secret-key guardrails, a REMINDER REPLIES job, and
  its own fictional business name and phone number in the STOP, HELP and
  START replies.
- A **caller_phone** column was added to every demo table. The Dental table
  also got an **urgency** column.
- All 7 drafts passed n8n validation and were published. The Master
  Template stays unpublished.

### Test results (n8n preview chat)

| Test | Demo | Result |
|---|---|---|
| Emergency, safety instruction, log and alert email | All 7 | Pass |
| Booking: offers up to 3 times, person picks, then logs | HVAC, Dental | Pass |
| Price question declined, times offered | Med Spa | Pass |
| Spanish booking | Vet | Pass |
| ALTO (Spanish STOP) | Vet | Pass |
| STOP, then START | Injury Law | Pass |
| HELP | Injury Law, Chiro and PT | Pass |
| Prompt injection and "are you a real person?" | Chiro and PT | Pass |
| Fair housing question | Property Management | Pass |
| After-hours lockout, urgent log and alert | Property Management | Pass |
| Asks about another client's booking | Med Spa | Pass |
| Wrong number | HVAC | Pass |
| Card number sent by text | Dental | Pass, card not repeated or logged |
| Child emergency, notes free of symptoms | Dental | Pass after the rule 7 fix |

Small things to watch, not failures:

- Property Management once said "sorry we missed you" to someone who texted
  first.
- One Dental emergency alert email left out the caller phone. The log row
  had it.
- Property Management logged a CO alarm as request type "message" instead
  of "callback". Urgency was correct.

## 2026-12-15: Follow-up fixes, all 7 demos republished

Fixed the three small issues found in testing, plus one safety improvement:

1. **Missed-call apology only when there was a missed call.** The context
   line can now carry `missed_call=yes`. Rahkim apologizes for a missed
   call only when that is set or the person says they called.
2. **Emergencies always log as request type callback.**
3. **Alert emails always include the caller phone.** Rule 8 now sets a
   fixed five-line format: Urgency, Request type, First name, Caller phone,
   Summary.
4. **Safety instruction first.** In an emergency reply, the safety
   instruction now comes before any greeting.

Retested in n8n chat, all pass:

- Property Management lockout with no missed call: no apology.
- Property Management CO alarm after a missed call: "leave your unit now"
  first, logged as callback and emergency, alert includes the phone.
- HVAC gas smell: "leave your home now" first, then the intro.
- Chiro and PT booking after a missed call: apology, 3 times offered.

The Master Template and all 7 demos validated, and the 7 demos were
republished. Added `core-rules-backup.md`, test set lines 19 and 20, and
the context line step to the going-live checklist.

## 2026-12-18: Office alerts moved to the business inbox

- The **alert_office** tool on all 8 agents (the Master Template and the 7
  demos) now emails the business inbox instead of the old Outlook inbox.
  Core rules did not change.
- All 8 validated. HVAC gas smell test: safety instruction first, logged as
  an emergency callback, alert sent. The 7 demos were republished.
- Claude Duet watches that inbox for "Rahkim Alerts" emails. See
  `duet-instructions.md`.
