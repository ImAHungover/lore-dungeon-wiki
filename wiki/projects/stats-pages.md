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
([[individual-stats-note]]). Not scheduled in a step yet.

## Admin stats (for me)
Builds on the existing admin page (reports, mute/ban/delete, daily usage), behind Cloudflare Access.
- Players and **new players** over time.
- Reports and matches.
- Daily usage.
- An overview page.
- Time spent playing.
- Shown with **diagrams**.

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
- Which step: alongside Step 3 (Lore Chess online) or later?
- Only online matches, or also offline games uploaded from the player's computer?
- Do guests see anything, or only accounts? (the note says after login)
- Chart library and how the pages are built (served by the Worker, or a separate static site).
- Lore Chess stats later on the same page?
