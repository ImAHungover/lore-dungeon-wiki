---
type: source
title: Coach repository docs (C11 go-live)
aliases: []
tags: [source, repo]
status: stable
lang: en
created: 2026-12-05
updated: 2026-12-05
raw: "~/Projects/lore-dungeon/coach/"
sources: []
related: ["[[lore-dungeon-coach]]", "[[lore-online]]"]
---
# Coach repository docs (C11 go-live)

Code repository: `~/Projects/lore-dungeon/coach/` (GitHub `ImAHungover/lore-coach`). Read 2026-12-05 by the
Morning status session: `docs/plan.md` (2026-12-04 entries), `git log` up to `a16aa25`; `docs/operations.md` and
`docs/dpia.md` exist (runbook; DPIA draft for the owner's sign-off).

## Summary
[[lore-dungeon-coach]] went live on 2026-12-04 (slice C11) on `coach.loredungeon.com`, on the owner's "Deploy now".

## Key points
- Prepared: production config (custom domain only, invocation logs off, query strings redacted, traces off),
  http → https in the Worker, a pre-deploy guard (`tools/predeploy.mjs`), runbook and DPIA draft (`00e5d59`).
- Owner steps: Workers Paid, Email Sending on loredungeon.com (200 a day to start), D1 in the EU, secrets, Always Use HTTPS.
- Pre-deploy review ready after minor fixes (`43a2fb2`); deployed as version 97cfa63c, migrations 0001–0003.
- After go-live: calendar view switcher on all three pages (`bcc3175`, deployed d01800ae); tool hints (`a16aa25`),
  pushed, not deployed.
- The v1.6 sign-in adaptation committed as `452c1a2`.
- Open: `content/` check, DPIA sign-off, owner's OK on the privacy text; real sign-in, email and event checks not yet done live.

## What it changed in the wiki
Updated [[lore-dungeon-coach]] (status, Go-live section), [[index]].
