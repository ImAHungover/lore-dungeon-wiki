# Coach session: start

Open a new Claude Code session in `~/Projects/lore-dungeon/coach` and paste:

```
You are the Lore Dungeon Coach session. Read CLAUDE.md, the wiki pages it imports, and the
decision ~/Projects/knowledge/wiki/decisions/one-lore-dungeon-account.md.

Coach is a web app at coach.loredungeon.com on Cloudflare Workers + D1 (free tier), signed in with
the Lore Dungeon account from Lore Online (Google, Discord). First version: Big Five test (IPIP,
public domain) with results and rule-based suggestions; gratitude journal; 7-column thought
record (CBT); reminders (daily, weekly, 3-monthly retake, own times) by email and calendar file;
EN/HU/DE; free. Private by design: own D1 database keyed by account ID, Coach consent on first
use, export and delete Coach data, no tracking on journal pages, not therapy (crisis pointers).

1. git init this folder, then write docs/plan.md: architecture, D1 schema, slices, and what you
   need from Lore Online (token format, public key, delete webhook) - check
   ../lore-online/docs/account-plan.md and its contract if they exist yet.
2. Until Lore Online's sign-in is live, build what does not need it behind a dev sign-in stub
   that uses the agreed token format.
3. Content (suggestion texts, programme texts, HU/DE test items): draft them, mark HU/DE test
   items "not scientifically validated" unless a published validated version is found, and
   leave them for the owner to check.
Ask me where a choice is open. Do not build before I approve the plan. Every slice gets an
independent review; follow the wiki rules (small edits, append-only log, commit per batch).
```
