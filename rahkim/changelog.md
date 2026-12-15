# Rahkim changelog

Core rule changes are made in the n8n **Rahkim Master Template** first.
Demos and client copies are updated from it.

## 2026-12-15: Master Template upgrade (draft, not yet copied to demos)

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

## Demos still on older core rules

The Dental and HVAC demos were checked and are behind the Master Template;
the other five were built the same day and likely are too. They are missing the
context line, alert_office, HELP and START handling, the PII guardrail and
everything above. The Dental demo is on the oldest version (no STOP line in
the first message, no urgency column).
