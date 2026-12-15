# SNAPHub

**AI agents and automation for small businesses, built and documented by [Gesiye Komonibo](https://linkedin.com/in/gesiye-komonibo-ba5b3841).**

SNAPHub is the working repo behind my AI agent practice. The agents run in
[n8n](https://n8n.io); this repo holds everything around them: the rules
they follow, the test set that gates every launch, the change log, and the
playbooks I use to demo and deploy them.

Start here: **[Rahkim case study](portfolio/rahkim-case-study.md)**

## Featured project: Rahkim, an SMS front desk agent

Small offices miss calls all day, and every missed call can be a lost
customer. Rahkim texts people back, answers questions from the business's
own facts, collects booking requests, spots emergencies, and logs every
request for the front desk.

- **7 industry demos** live in n8n: dental, HVAC and plumbing, med spa,
  chiropractic and PT, vet clinic, property management, and injury law intake
- **One master template, many clients:** shared core rules plus a
  per-client facts block and a per-industry rules block
- **Safety first:** emergency instructions come before anything else, with
  an instant office alert
- **Compliance built in:** STOP, HELP and START handling (including Spanish
  opt-out words), no payment details by text, no symptoms in logs
- **Tested before launch:** a 20-case test set, and any failure blocks go-live

| File | What it shows |
|---|---|
| [`rahkim/core-rules-backup.md`](rahkim/core-rules-backup.md) | The full system prompt rules every client shares |
| [`rahkim/industry-rules.md`](rahkim/industry-rules.md) | Emergency, urgent and never-advise rules for each industry |
| [`rahkim/test-set.md`](rahkim/test-set.md) | The 20-case pre-launch test set |
| [`rahkim/changelog.md`](rahkim/changelog.md) | Every rule change, the bugs testing found, and how they were fixed |
| [`rahkim/prospect-demo-checklist.md`](rahkim/prospect-demo-checklist.md) | How a demo is tailored to a prospect and how a client goes live |

## Also in this repo

- **`content/comment-to-dm/`:** an Instagram comment-to-DM automation (n8n
  webhook to DM) with carousel scripts and a lead magnet prompt pack
- **`content/faceless-pages/`:** launch plan for faceless content pages
- **`reference/`:** a safety review of third-party Claude Code plugins
  before installing them

## How I work

1. **Scope the job first.** Decide what the agent should and should never do
   before writing a prompt.
2. **Write rules for the worst case.** Emergencies, privacy, prompt injection
   and opt-outs are designed in, not patched later.
3. **Test, then log.** Every change is retested and recorded with the date.
4. **Plain language.** Docs are written so a business owner can follow them.

## About me

Technical Account Manager with 10+ years in technical support and customer
success across SaaS in construction, waste management, consumer tech and
fintech. I build AI agents and automations with n8n and Claude.

- LinkedIn: [linkedin.com/in/gesiye-komonibo-ba5b3841](https://linkedin.com/in/gesiye-komonibo-ba5b3841)
- Email: gkomonibo@outlook.com

All demo businesses in this repo are fictional. No client or patient data
is stored here.
