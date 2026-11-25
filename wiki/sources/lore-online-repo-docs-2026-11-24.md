---
type: source
title: Lore Online repository docs (2026-11-24)
aliases: []
tags: [source, repo]
status: stable
lang: en
created: 2026-11-25
updated: 2026-11-25
raw: "~/Projects/lore-dungeon/lore-online/"
sources: []
related: ["[[lore-online-repo-docs]]"]
---
# Lore Online repository docs (2026-11-24)

Code repository: `~/Projects/lore-dungeon/lore-online/`. Read by the morning status session on 2026-11-25:
git log 2026-11-24 (24 commits, `997315d` → `1356ca5`), `docs/stats-ux-plan.md`, `docs/protocol.md` (v1.3 header),
`docs/operations.md`, `docs/privacy-policy.md`. The Lore Online session did not log this day's work in the wiki
itself; Lore Bomber's log entries cover the production switches.

## Key points
- **Add-on 0.5.0 and 0.6.0** (morning): sign-in entry points for a game's own sign-in menu, and one Create button
  per mode on the panel's main page; used by Bomber 0.14.0.
- **Edgegap restart policy `never`** for new Bomber versions (helper script and runbook); a server without match env
  stays up, so a test start shows READY.
- **Production switches:** Bomber 0.14.0 (`c783a48`), 0.14.1 (`1d77413`), 0.15.0 (`1356ca5`,
  `bomber-0.15.0-1a314e2`, minimum client 0.15.0). Edgegap holds 2 app versions on the free plan.
- **Stats UX redesign UX1–UX3, done and deployed 2026-11-24** (Worker `3d87ac03`, main `631f62e`), from an
  independent UX review asking for "better layout and graphics and some charts":
  - UX1 admin quick wins: charts coloured by meaning, stacked match starts, players split, 0–100 free-tier axis with
    70%/90% lines, two columns, empty charts folded; `/stats` button contrast.
  - UX2 player page: hero tiles, rank first ("#3 of 41"), weekly activity, per-mode cards, score trend, cause bars,
    stage grid, heat map v2, recent games with stage and deaths; page about 59 → 35 KB. Still no scripts on `/stats`.
  - UX3 admin summary: eight KPI tiles with sparklines and levels, 100% outcome bars per mode, bars in tables.
  - Each slice had an Opus review (no critical/high) and fixes. **Seen live: only the sign-in page; the signed-in
    pages wait for the owner.** Known limit: a 1000-row cap per source can skew streaks and weeks.
- **Privacy policy 2026-11-24:** "stages cleared" named among the stats kept per game (stored since ST5, shown since
  UX2). The UX2 review had left this to the owner as a wording change; the session committed it the same afternoon.
- **Contract v1.3** (owner-approved 2026-11-24, for Bomber's seven stages): stage and `stagesCleared` up to 20;
  clients still send `1.2`. A rollback must not go back past v1.3 while a seven-stage Bomber is out. Deployed before
  Bomber 0.15.0 (Lore Bomber roadmap); not yet seen with real stage 6–7 data.
- Untracked in the repo: `docs/stats-ux-admin-after.png`, `docs/stats-ux-player-after.png` (screenshots).

## Pages updated
- [[stats-pages]], [[lore-online]]
