# SNAPHub

Working repo for Gesiye's AI agent business and faceless content pages.
Plain Markdown docs only; there is no app code or build step.

## What lives where

- `rahkim/`: Rahkim, the SMS front-desk agent sold to small businesses.
  The agents themselves live in n8n (project "Personal", Agents). This
  folder holds the playbooks around them: demo checklist, industry rules
  library, test set, changelog, a backup copy of the core rules and the Claude Duet
  instructions.
- `content/comment-to-dm/`: Instagram comment-to-DM carousels and the prompt
  pack lead magnet.
- `content/faceless-pages/`: launch plan and voice guides for the faceless
  Instagram pages.
- `reference/`: checks and reviews to reread before a decision, such as the
  safety review of third-party Claude Code plugins.

## Rules for every change

- The agent's name is spelled **Rahkim** everywhere (n8n, docs, copy).
- Never use em dashes or en dashes in any file, copy or agent text. Use a
  colon, comma, period or parentheses instead.
- Write for a non-technical reader: short sentences, numbered steps, bold
  for the button or field to tap.
- Rahkim's CORE RULES are changed only in the n8n **Rahkim Master Template**,
  then copied to the demos. Log every core rule change in
  `rahkim/changelog.md` with the date.
- Never publish an n8n agent, connect a texting number, or put a real
  client's details in this repo without Gesiye's explicit go-ahead.
- No client names, phone numbers, emails or patient details in commits. Demo
  businesses are fictional and say so.
- Health clients need a signed HIPAA BAA before real patient texts flow.

## Commits

- One topic per commit, imperative subject line, for example
  "Add roofing rules to the Rahkim industry library".
- Work on a branch and open a pull request; Gesiye merges.
