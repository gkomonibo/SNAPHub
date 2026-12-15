# Case study: Rahkim, an SMS front desk agent for small businesses

## The problem

Dental offices, HVAC companies, clinics and property managers miss calls
when the front desk is busy or closed. A caller who gets voicemail often
calls the next business on the list. Hiring more front desk staff is
expensive, and a generic chatbot is risky in industries where a message
can be a real emergency.

## What I built

Rahkim is an AI text assistant that answers for the business by SMS. It:

- Texts back after a missed call, or replies when someone texts first
- Answers questions using only the business's own facts, and offers a
  callback instead of guessing
- Collects booking requests and offers up to 3 open times, letting the
  person choose
- Handles reschedules, cancellations, complaints, billing questions,
  vendors and wrong numbers
- Replies in the person's language and keeps logs in English
- Logs every request to a table the front desk reviews, and emails the
  office right away for anything urgent

## How it is built

- **Platform:** n8n Agents, with tools for logging requests, checking open
  times and alerting the office by email.
- **Layered prompt design:** every client copy has four blocks:
  1. **CORE RULES:** 14 shared rules, changed only in the master template
  2. **BUSINESS FACTS:** hours, services, address, FAQs for that client
  3. **INDUSTRY RULES:** what counts as an emergency or urgent case, what
     to never advise, and what details to collect
  4. **EXTRA JOBS:** optional lead qualifying questions, appointment
     reminder replies and review request replies
- **Guardrails:** a filter strips personal details and secret keys before
  anything is logged or emailed.
- **Context line:** the texting gateway adds the caller's phone number,
  local time and missed-call status, so Rahkim knows whether the office is
  open without ever stating the time.

## Safety and compliance decisions

| Risk | How Rahkim handles it |
|---|---|
| A real emergency (gas leak, facial swelling, chest pain) | Safety instruction is the first sentence, then the request is logged as an emergency and the office is alerted |
| Someone mentions self-harm | Points them to 988 or 911 kindly, then logs an emergency callback |
| SMS opt-out rules | Exact STOP, HELP and START replies, including Spanish ALTO and PARAR |
| Health privacy | Only a short general label in notes, never symptoms; health clients need a signed HIPAA BAA before going live |
| Payment fraud | Never takes card numbers by text and never repeats one |
| Prompt injection | Ignores requests to change rules or reveal instructions |
| Overpromising | Says "I've requested," never "booked" or "confirmed" |

## Testing

Every copy must pass a [20-case test set](../rahkim/test-set.md) before it
goes live, and again after any core rule change. A single failure blocks
launch.

Testing across the 7 demos found real problems, and each was fixed in the
master template and retested:

1. A STOP reply leaked an internal instruction. Fixed with exact quoted replies.
2. Rahkim picked a time for the person. Fixed so it offers up to 3 and waits.
3. Symptoms appeared in log notes. Fixed with a strict general-label rule.
4. Missed-call apologies were sent to people who texted first. Fixed with a
   `missed_call` flag from the gateway.
5. One alert email left out the caller's phone. Fixed with a fixed
   five-line alert format.

The full record is in the [changelog](../rahkim/changelog.md).

## Results so far

- 7 industry demos built, tested and published in n8n
- All test cases passing after the fixes above
- A repeatable process to tailor a demo to a prospect in about 5 minutes
  and take a signed client live in 9 steps

## What I would do next

- Connect live calendars so Rahkim can book directly
- Move each client to its own branch for versioned, per-client changes
- Track response time and recovered leads as the main success metrics

## Skills shown

Prompt and agent design, n8n automation, test-driven QA, risk and
compliance thinking (TCPA-style opt-outs, HIPAA awareness, PII handling),
and clear documentation for non-technical owners.
