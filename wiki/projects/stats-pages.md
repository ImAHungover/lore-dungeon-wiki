---
type: project
title: Stats pages
aliases: [admin stats, player stats page, individual stats]
tags: [online, web, stats]
status: draft
lang: en
created: 2026-11-22
updated: 2026-11-22
sources: ["[[admin-stats-note]]", "[[individual-stats-note]]"]
related: ["[[multiplayer-engine]]"]
uses: []
depends_on: ["[[lore-online]]"]
part_of: ["[[lore-online]]"]
---
# Stats pages

Two web pages planned on top of the [[lore-online]] room service: richer stats with diagrams on the
**admin page** ([[admin-stats-note]]) and a **personal stats page** for each signed-in player
([[individual-stats-note]]). Admin stats refined 2026-11-22; the player page is next. Not scheduled in a step yet.

## Admin stats (for me) — refined 2026-11-22
Builds on the existing admin page (reports with context, mute/ban/delete, close room, daily usage),
behind Cloudflare Access ([[admin-stats-note]], Q&A 2026-11-22).

**Layout:** last **30 days**, simple **line and bar charts**, works on **desktop and phone**.

| Section | What it shows |
|---|---|
| **Health at a glance** (top) | Today vs yesterday: players, matches, errors, free-tier use, open reports; red banner when near a limit |
| Players | New players per day (guests and accounts); active players daily and weekly; returning players; guest → account upgrades |
| Matches | Matches per day by mode (co-op, 1v1; chess later); match length; how matches end (finished, abandoned, forfeit, failed to start); server start time on Edgegap; stage and map reached in co-op |
| Time | Total play time per day |
| Costs and limits | Free-tier use vs limits (Cloudflare requests, Durable Object time, D1, Edgegap); estimated cost after the free tier; **alert at a limit by banner and email** |
| Versions and places | Game versions in use; countries (counted per day only) |

**Data rules:** country is stored **only as daily counts**, nothing per player; **daily totals are kept
forever** (small, anonymous); raw match rows follow the privacy policy.

### What the data already covers (checked in the Lore Online repo, 2026-11-22)
- The daily job already writes **`usage_daily`** (day, metric, value), and D1 has players, devices,
  identities, matches (with deploy time, end time, end reason) and match players — most charts can be
  computed from these.
- Result reports already carry co-op **stagesCleared**, **livesLeft**, per-player **deaths** and
  skeletons blasted; 1v1 **roundsWon** and deaths. Whether the **map** of each match is stored is to check.
- New: per-day counts for **country**, **game version**, **returning players** and **upgrades**; an
  **email sender** for alerts (a Cloudflare email binding or a mail service) — to be decided by the
  Lore Online session.

## Player stats page (for each player)
- Only for **signed-in players** (Discord or Google accounts, available since add-on 0.3.0).
- Played matches.
- **Death stats: which map and which stage.**
- Scores and rank.
- Time spent.

## What it needs (my reading of the current setup)
- The room service already stores players, matches and results in D1 (leaderboards: co-op score,
  1v1 wins), so matches, scores and ranks can come from data that exists.
- **Death stats per map and stage** and **time spent** are not sent to the server today: Lore Bomber
  keeps lives lost and other lifetime stats only on the player's computer. They need new fields in
  the **result report** — a protocol change owned by the Lore Online session.
- Personal stats are personal data: the privacy policy and **Delete my data** must cover them.
- Where the page lives: the own domain `loredungeon.com` (room service on `online.loredungeon.com`).

## Open questions
- Admin stats: which email service for alerts; what counts as "near a limit" (e.g. 80%).
- Which step: alongside Step 3 (Lore Chess online) or later?
- Only online matches, or also offline games uploaded from the player's computer?
- Do guests see anything, or only accounts? (the note says after login)
- Chart library and how the pages are built (served by the Worker, or a separate static site).
- Lore Chess stats later on the same page?
