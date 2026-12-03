---
type: project
title: Stats pages
aliases: [admin stats, player stats page, individual stats]
tags: [online, web, stats]
status: done
lang: en
created: 2026-11-22
updated: 2026-12-03
sources: ["[[admin-stats-note]]", "[[individual-stats-note]]", "[[lore-online-repo-docs-2026-11-24]]", "[[lore-online-account-plan]]"]
related: ["[[multiplayer-engine]]"]
uses: []
depends_on: ["[[lore-online]]"]
part_of: ["[[lore-online]]"]
---
# Stats pages

Two web pages planned on top of the [[lore-online]] room service: richer stats with diagrams on the
**admin page** ([[admin-stats-note]]) and a **personal stats page** for each signed-in player
([[individual-stats-note]]). Both refined 2026-11-22. **Built now, before Lore Chess online** (decided 2026-11-22).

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
- New: per-day counts for **country**, **game version**, **returning players** and **upgrades**.
- Alert email: **Cloudflare Email Routing** with a `send_email` binding locked to my verified address,
  free on every plan ([[admin-alert-email]]).

## Player stats page (for each player) — refined 2026-11-22
([[individual-stats-note]], Q&A 2026-11-22)

**Where and who:** a web page on `loredungeon.com`, opened from a link in the game's Lore Online panel;
**only the player** sees it, after Discord or Google sign-in. **English and Hungarian.** Lore Chess joins
later as **a tab per game** on the same page.

| Section | What it shows |
|---|---|
| Matches | Played matches: **online** and **offline** (offline marked as such); match list for the **last 90 days**, totals for all time |
| Deaths | **Per map and stage**; **what killed you** (own orb, partner's orb, opponent, skeleton kind, closing walls); a **heat map** of the arena tiles where you die |
| Rank | **Leaderboard position** (co-op score, 1v1 wins); **best scores**; **1v1 record** (wins, losses, win rate) |
| Time | Time played **per mode**: solo, co-op, 1v1, Battle |

**Offline games** are uploaded **automatically when signed in** (queued on the computer and sent later
if offline). The server cannot check them, so they count in **personal stats only, never on leaderboards**.

## What it needs (my reading of the current setup)
- **Already there:** players, matches and results in D1; co-op score and 1v1 wins leaderboards; result
  reports with stages cleared, lives left, deaths, skeletons blasted and rounds won; match start and end
  times (for online time per mode).
- **Death details** (map, stage, cause, tile) are not reported today: Lore Bomber's rules would record
  each death as an event, and the result report gets a **deaths list** — a protocol change owned by the
  Lore Online session; the game's part is owned by the Lore Bomber session.
- **Offline upload** is new: a signed-in endpoint for offline game summaries, rate-limited and marked
  unverified; Lore Bomber keeps a local queue. Couch games are one computer and one signed-in player —
  which player do they count for?
- **Web sign-in** with Discord and Google on the page itself (the add-on's sign-in flow may be reusable).
- **Privacy:** offline uploads and death positions are new personal data — the privacy policy, the
  90-day match list and **Delete my data** must cover them; daily totals stay as in the admin rules.

## Decisions on the remaining questions (2026-11-22)
| Question | Decision |
|---|---|
| When | **Both pages now**, before Lore Chess online (Step 3) |
| How | **Served by the room-service Worker**, like `/admin` and `/privacy`: same data and sign-in, no new hosting |
| Charts | A **small chart library** (e.g. uPlot or Chart.js) bundled with the pages |
| Offline couch games | Counted for the **signed-in player only**, marked as couch; player 2 stays anonymous |
| Admin alerts | **Two levels: 70% warning, 90% urgent** (banner and email, [[admin-alert-email]]) |

## Handover (2026-11-22)
Handed to the sessions as `docs/handover-stats-pages.md` in `lore-online` and `lore-bomber`.

## Build status (2026-11-23, Lore Online session)
- **Built and reviewed, not live yet:** contract v1.2 (owner-approved), daily totals and match facts, the admin
  stats page (`/admin/stats`, uPlot), free-tier use from Cloudflare's analytics with banner and alert email
  (70% / 90%), player stats data (online and offline, 90-day game list, totals, death counts; Delete my data removes
  them), the player page (`/stats`, own Discord/Google sign-in, 7-day page cookie, EN + HU, SVG heat map) and add-on
  0.4.0 (My stats, "Upload offline games" switch, one-time explanation, offline queue and uploads). Each slice had an
  independent Opus review.
- **Release plan** (`docs/stats-pages-plan.md` "ST8" in `lore-online`, waiting for the owner): Lore Bomber's next
  release with add-on 0.4.0 first (the privacy notice needs add-on 0.3.1+), then the room service deploy
  (migrations 0005–0007, privacy policy 2026-11-23), then the owner's Email Routing and analytics token, then Bomber
  turns its v1.2 report fields on, then a live test.

## Live (2026-11-24, Lore Online session)
- **Done and live since 2026-11-23** (room service with Bomber 0.13.0, add-on 0.4.0; the test alert email arrived;
  free-tier reads hourly). Live test 2026-11-23: 6 co-op matches between two players, every result with map, play
  time and deaths, the games on `/stats`. Closed by the owner 2026-11-24; a live 1v1 and an offline upload are still
  to see (covered by tests). Known Bomber issue: `disconnected` set for both players at a normal end (harmless so far).

## UX redesign (2026-11-24, from the Lore Online repo)
- **UX1–UX3 built, reviewed and deployed 2026-11-24** (Worker `3d87ac03`): admin charts by meaning, KPI tiles with
  sparklines and 70%/90% levels, outcome bars; the player page with hero tiles, rank first, weekly activity, per-mode
  cards, score trend, stage grid and heat map v2 ([[lore-online-repo-docs-2026-11-24]]).
- **Seen by the owner 2026-11-25:** the signed-in `/stats` and `/admin/stats` live, approved ("looks amazing").
- **Live check (2026-11-24, Bomber 0.15.0; production logs and D1, Lore Online session):** three online 1v1 matches
  `completed` (server ready in 3–10 s; results, rounds won and deaths stored for both players; no one flagged
  `disconnected`), six offline solo games stored, no errors. **No second `/v1/servers/ready`** after any result: Edgegap's
  restart `always` was the cause and `never` fixed it. Not seen yet in production: online co-op on 0.15.0 (the owner
  reports playing it; the last stored co-op matches are 2026-11-23 on 0.13.0), offline couch co-op, and a stage 6+ death (**seen 2026-11-25**: an offline solo game reached stage 7, two stage 7 deaths stored).
- **First online co-op on Bomber 0.16.1 (2026-11-26, 21:02–21:26 UTC, Lore Online session):** four matches `completed`, scores
  and leaderboard rows stored, no disconnects. The owner's account has Discord (linked 2026-11-26) and Google; which provider
  signed in per match is not recorded ([[lore-online]]).
- **Google online check answered (2026-11-27, Lore Online session):** the owner's Google-account co-op match on 0.16.0
  (2026-11-26) is on the leaderboard and on `/stats` (map, duration, 6 deaths with causes). A friend's Discord account
  signed in (no games yet). Production is on Bomber 0.17.0 since 2026-11-27 (more co-op power-ups, scores not comparable
  with 0.16.x); no 0.17.0 online match, online 1v1 on 0.16.x+ or friend's match seen yet ([[lore-bomber]]).
- **Production on Bomber 0.18.0 (2026-11-27 evening, Lore Online session):** co-op power-ups equal to solo per mage, so
  co-op scores are not comparable with 0.17.0; clients older than 0.18.0 get "please update the game". No real 0.18.0
  online match, online 1v1 on 0.16.x+ or friend's match seen yet ([[lore-online]], [[lore-bomber]]).
- **Production on Bomber 0.19.0 (2026-11-28 evening, Lore Online session):** twelve stages in four acts, co-op adds a
  runner, stage select; clients older than 0.19.0 get "please update the game". Stages up to 12 fit contract v1.3's 20
  (no contract change). Not seen yet: a real 0.19.0 online match, stages 8–12 on the stats pages ([[lore-online]], [[lore-bomber]]).
- **Later starts not on the stats pages (Bomber 0.19.0, Lore Bomber's plan D4/D5):** an offline game started from a later
  stage with stage select is not uploaded (contract §5.6 refuses a death past "stages cleared + 1"), and online co-op
  always starts on stage 1; changing either needs a contract change in Lore Online ([[lore-bomber]]).
- **Bomber 0.19.1 live test (2026-11-29):** a co-op match stored (300 points); the 1v1 right after never started
  because the co-op server held the only Edgegap slot. **Fixed by quick quit** (contract v1.4, add-on 0.8.0), live
  with **Bomber 0.20.0** since 2026-11-29 evening (Worker `c11d01e5`). Not seen yet: a real 0.20.0 match with a quit,
  an online 1v1 on 0.16.x+ ([[lore-online]], [[lore-bomber]]).
- **Web font:** back to the system font on 2026-12-03 (JetBrains Mono from 2026-11-29 dropped for readability, deployed 2026-12-03 as Worker `0f0f9bdd`, pushed).
- **Lore Dungeon account (A3 built 2026-11-30, not deployed):** `/stats` accepts the shared account browser session
  (`lore_account`) from the new `/account` page; its own older sign-in still works and is to be retired later; signing
  out on `/stats` also ends the account session in that browser ([[lore-online-account-plan]]).
- **Account session live (2026-12-02, Worker `3d558f43`):** A3 went live with the A8 release; the owner's sign-in on
  `/account` works. `/stats`' own older sign-in is still on and still to be retired ([[lore-online]]).
- Privacy policy 2026-11-24 now names "stages cleared"; contract v1.3 allows stages up to 20 (Bomber 0.15.0's seven stages).
- Bomber 0.14.0 (2026-11-24) fixed the `disconnected` flag and redesigned its in-game Scores and stats pages ([[lore-bomber]]).

## Open questions
- None left from the Q&A. The Lore Online and Lore Bomber sessions plan the build (protocol changes for
  the deaths list and offline uploads, the pages, the privacy policy update).
