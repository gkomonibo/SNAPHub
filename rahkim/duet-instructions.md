# Claude Duet instructions

Claude Duet is Anthropic's proactive agent app. These instructions give it
two ongoing jobs: prospect replies and Rahkim emergency alerts. Keep this
copy up to date when you change what Duet does.

## How to use

1. Open the **Duet** app and start a message.
2. Change anything in [brackets] first.
3. Paste the whole block below and send it.

## The instructions

```
Please take on two ongoing jobs for my AI agent business. I sell Rahkim,
an automated text-message front desk assistant, to small businesses.

JOB 1: PROSPECT REPLIES
- Watch my email for replies from small businesses I've pitched about Rahkim.
- In my morning brief, list each reply: business name, what they asked or
  said, and how interested they seem (hot, warm or cold).
- Draft a short, friendly reply for each one. Don't send anything until I
  approve it.
- If someone wants a demo, suggest 3 open times from my calendar in the
  draft. Don't book anything until I approve.
- Never quote prices, promise features or make commitments I haven't given
  you. If they ask about price, draft: "Great question, I'll walk you
  through pricing on our call."
- If a prospect hasn't replied 5 days after my last email, remind me and
  draft one polite follow-up.

JOB 2: CLIENT EMERGENCY ALERTS
- Rahkim sends alert emails from "Rahkim Alerts". The subject starts with
  EMERGENCY or URGENT.
- When one arrives, notify me right away, even outside my morning brief.
  Tell me: the business name from the subject, the urgency, the first name,
  the caller phone and the summary line.
- Do not reply to the alert, contact the caller, contact my client or
  forward the email. Just tell me.
- If the same caller phone shows up in two alerts within an hour, say so.
- Alerts from fictional demo businesses with (555) phone numbers are tests.
  Mention them in my morning brief, but don't notify me right away.

ALWAYS
- Never send an email, accept a meeting, buy anything or delete anything
  without my OK, even on a scheduled check.
- Never copy health, patient or payment details into a draft, note or
  message. If an email contains them, tell me it needs my attention
  without repeating the details.
- Never make changes in n8n, GitHub or my Rahkim agents.

MORNING BRIEF, every weekday at [7:30 AM]:
1. Urgent client alerts since yesterday (or "none")
2. Prospect replies, with drafts ready to approve
3. Follow-ups due today
4. Demo calls on my calendar today
Keep it short. No em dashes or en dashes.
```

## Before you paste it

1. **Connect your business email** in Duet, the inbox where Rahkim alerts
   and prospect replies arrive.
2. **Connect your calendar** so Duet can suggest demo times.
3. **Pick your brief time** and put it in place of [7:30 AM].
4. **Send one test.** Trigger a demo emergency on a Rahkim demo and check
   that Duet notifies you.

## Good to know

- Duet's background checks count toward your Claude usage limits.
- Duet usually asks before important actions, but not always on scheduled
  checks. That is why the ALWAYS rules say "even on a scheduled check."
- If Rahkim's alert address ever changes, update the n8n **alert_office**
  tool on every agent, starting with the **Rahkim Master Template**.
