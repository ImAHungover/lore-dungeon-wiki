---
type: project
title: Lore Online
aliases: [lore-online, online repo, online delivery plan]
tags: [online, platform, plan]
status: draft
lang: en
created: 2026-11-17
updated: 2026-12-06
repo: "~/Projects/lore-dungeon/lore-online"
sources: ["[[multiplayer-note]]", "[[lore-online-repo-docs]]", "[[lore-online-repo-docs-2026-11-24]]", "[[lore-online-account-plan]]"]
related: ["[[multiplayer-engine]]", "[[multiplayer-engine-design]]", "[[lore-bomber-online-plan]]", "[[lore-chess-online-plan]]"]
uses: ["[[godot]]"]
depends_on: []
part_of: ["[[multiplayer-engine]]"]
---
# Lore Online

The shared online part of the [[multiplayer-engine]]: its own repository and Claude Code session,
next to the two game sessions. Steps and actions for all three sessions are below
([[multiplayer-note]], Q&A 2026-11-17).

## Status (2026-11-22)
- **Step 0 done** for Lore Online: the contract (**protocol v1**) was approved on 2026-11-18;
  free-tier check and privacy policy draft written ([[lore-online-repo-docs]]).
- **Step 1 nearly done** for Lore Online: slices S1–S8 done — room service, Edgegap check with the
  reference server (S4b), client add-on with panel (S7), leaderboards, reports and Delete my data
  (S5), admin and privacy pages (S6), and the **production deploy** on workers.dev with a cloud
  end-to-end match (S8). **Cloudflare Access on `/admin` is done** (commit `63355e8`)
  ([[lore-online-repo-docs]]). Room service language: [[room-service-typescript]].
- **Lore Bomber's side of S9 is built** (released in 0.7.0 on 2026-11-19): game server behind the Lore Online door,
  prediction, rejoin, "Play online" with the add-on's panel. A whole match was played on one Mac
  against the local room service, with Lore Online's launcher starting Bomber servers
  ([[lore-bomber-repo-docs]]).
- **S9 done (2026-11-19):** production runs Lore Bomber 0.7.0's server (Edgegap version
  `bomber-0.7.0-96825b9`, ready in about 7 s in Milan) and requires Bomber clients 0.7.0+. The first real
  two-player match put a score on the co-op leaderboard.
- **Step 1 done (2026-11-21):** friends beta played (three completed matches; next match starts in 15–20 s
  after the Edgegap slot fix). Production runs **Bomber 0.8.0's server** (`bomber-0.8.0-45d1531`, clients
  0.8.0+). Test players removed.
- **Step 2 plan approved (2026-11-21)** (`docs/step-2-plan.md`): **Discord and Google** sign-in (Apple
  dropped, Steam later), own domain **loredungeon.com** (room service on `online.loredungeon.com`),
  **Bomber online 1v1** with a wins leaderboard. **No room chat** in Step 2 (moved to Step 4 with public
  rooms). Edgegap stays on the free plan.
- **Step 2 progress (2026-11-21):** T0 done (privacy policy filled in; inactive players deleted after
  24 months, reports after 90 days). **S1 contract v1.1 approved** after an independent review (browser
  sign-in with a 6-character confirm code against phishing, duel rules, `easy` removed). **S2 1v1 (`bomber/duel`)
  live** in the room service with the `bomber/duel-wins` board (max 5 wins per opponent per day); production's
  Edgegap server is still Bomber 0.8.0, which cannot play duels yet. **S3 done:** `loredungeon.com` bought
  (Cloudflare Registrar); the room service answers on **`https://online.loredungeon.com`** (game servers
  report there), `/admin` behind Access on both hosts, cloud match green; workers.dev stays for released
  builds. Next: **S4** Discord and Google apps (owner's dashboard steps).
- **Production on Bomber 0.9.0 (2026-11-21):** Edgegap version `bomber-0.9.0-e3468af` plays co-op and
  **1v1**; clients need 0.9.0+ (0.8.0 gets "update the game"). 0.9.0 uses `online.loredungeon.com`.
- **Step 2 S4–S8 done:** Discord and Google apps, account sign-in, link and sign out, add-on 0.3.0
  (code entry, 1v1 lobby), privacy policy for accounts.
- **Production on Bomber 0.10.0 (2026-11-22):** Edgegap `bomber-0.10.0-057cb2d`, clients 0.10.0+.
  A real online match and sign-in from 0.10.0 were not tried.
- **Bomber 0.11.0 (2026-11-22):** Edgegap now has `bomber-0.11.0-d2e02ed` and `reference-0.1.0`
  (0.10.0's version deleted). **Production switched the same day** (commit `d4d6823`): clients
  0.11.0+, 0.10.0 gets "update the game", test start ready in 9 s. Not tried: a real match or sign-in.
- **Edgegap is this session's alone** from now on, and the reference version is kept
  ([[edgegap-operated-by-lore-online]]).
- The cloud test's clients send `bomber/0.11.0` since the switch (they must follow the minimum); not run since.
- **Architecture docs:** C4 diagrams (context, containers, components, deployment), room states and
  data model in the repo's `docs/architecture.md`; deploy and server-version runbook in `docs/operations.md`.
- **2026-11-24:** add-on 0.5.0/0.6.0 (sign-in entry points, Create per mode); Edgegap restart policy `never`;
  production switched to Bomber 0.14.0, 0.14.1 and **0.15.0** (`bomber-0.15.0-1a314e2`, clients 0.15.0+); **contract
  v1.3** (stages up to 20) deployed; [[stats-pages]] UX redesign UX1–UX3 deployed; privacy policy 2026-11-24
  ([[lore-online-repo-docs-2026-11-24]]).
- **Live check 2026-11-24/25:** on 0.15.0, three 1v1 matches and six offline games stored cleanly, and the second
  `/servers/ready` is gone (restart `never` confirmed). The owner saw and approved the new [[stats-pages]] on 2026-11-25.
  Not seen yet in production: online co-op on 0.15.0 (a stage 6+ death was seen 2026-11-25: an offline solo game
  reached stage 7, see [[stats-pages]]). Repo docs (README, architecture, plans)
  brought up to date the same day.
- **Production on Bomber 0.16.0 (2026-11-26):** Edgegap `bomber-0.16.0-6d52ec0` (restart `never`, test start READY in
  9 s), clients 0.16.0+ (0.15.0 gets "update the game"), Worker `e27db089`. 0.15.0's version deleted. Not tried: a real
  0.16.0 online match.
- **Production on Bomber 0.16.1 (2026-11-26 afternoon):** Edgegap `bomber-0.16.1-1b0826c` (test start READY in 9 s),
  clients 0.16.1+ (0.16.0 gets "update the game"), Worker `9fb4bba3`; 0.16.0's version deleted. Add-on 0.7.0 (keys and
  gamepad) ships in it; add-on 0.7.1 (W/S typing in text fields with WASD menus, Esc + B as one Back) is pushed for a
  later Bomber release. Seen live 2026-11-26 21:02–21:26 UTC: four online co-op
  matches on 0.16.1 completed and stored (the owner's account with Discord and Google linked, plus a guest). Lore Online's side of a release is written down in the
  repo's `docs/operations.md` ("A Bomber release, Lore Online's side").
- **Production on Bomber 0.17.0 (2026-11-27):** Edgegap `bomber-0.17.0-f9b1769` (test start READY in 9 s), clients
  0.17.0+ (0.16.1 gets "update the game"), Worker `2248889c`; 0.16.1's version deleted. Co-op hides more power-ups
  again (rules 0.17.0). Not tried: a real 0.17.0 online match.
- **Production on Bomber 0.18.0 (2026-11-27, evening):** Edgegap `bomber-0.18.0-9912935` (digest checked, test start
  READY in 9 s), clients 0.18.0+, Worker `ad63285f`; 0.17.0's version deleted. Co-op power-ups equal to solo per mage
  (rules 0.18.0; co-op scores not comparable with 0.17.0). Not tried: a real 0.18.0 online match.
- **Production on Bomber 0.19.0 (2026-11-28):** Edgegap `bomber-0.19.0-7a95262` (digest checked, test start READY in
  9 s), clients 0.19.0+, Worker `3381db08`; 0.18.0's version deleted. Twelve stages (rules 0.19.0); stages up to 12
  fit contract v1.3's 20, no contract change. Not tried: a real 0.19.0 online match, stages 8–12 on the stats pages.
- **Production on Bomber 0.19.1 (2026-11-29):** Edgegap `bomber-0.19.1-fc44092` (digest checked, test start READY in
  9 s), clients 0.19.1+, Worker `db4ea448`; 0.19.0's version deleted. Sound only, but the server accepts only its own
  game version, so every Bomber release, a patch too, needs the switch. Not tried: a real 0.19.x online match.
- **0.19.1 tested live (2026-11-29):** co-op worked (stored, 300 points), but the 1v1 right after never started: the
  co-op server waited the 2-minute abandon rule after both players quit, holding the only Edgegap slot.
- **Quick quit, contract v1.4 (2026-11-29, plan `docs/quick-leave-plan.md`, approved):** every player quits on
  purpose → the match ends `abandoned` at once; the room says `match.waiting` `server.busy` while another match holds
  the server. Add-on 0.8.0 (`player_quit`, panel text EN/HU; also fixes a seat-replace leak) pushed and handed to
  Bomber for QL4; room service live (Worker `f64a9e26`). The quick end needs Bomber's release + switch.
- **Web font:** JetBrains Mono (2026-11-29) was dropped again on 2026-12-03 for readability: the web pages use the
  visitor's system font, `/fonts/` is gone (`ef0b19e`, `bde5b0d`; deployed 2026-12-03 as Worker `0f0f9bdd`, pushed).
- **Production on Bomber 0.20.0 (2026-11-29):** Edgegap `bomber-0.20.0-421950c` (digest checked, test start READY in
  9 s), clients 0.20.0+, Worker `c11d01e5`; 0.19.1's version deleted. Brings QL4: a quit ends the match at once when
  every player quit, a duel quit forfeits at once. Not tried: a real 0.20.0 online match with a quit.
- **The owner's Google online check (answered 2026-11-27):** online co-op match on 0.16.0 (2026-11-26 10:46 UTC,
  `completed`, 2 stages cleared), leaderboard and `/stats` rows stored; account `Lore1#1664` has Google (linked
  2026-11-23) and Discord (2026-11-26). **First friend account:** a friend's Discord account signed in 2026-11-26
  21:07 UTC (S9 friends test under way), no games yet. Still not seen: online 1v1 on 0.16.x/0.17.0, a friend playing.

## Lore Dungeon account (decided 2026-11-29)
Lore Online becomes the account service for all Lore Dungeon apps ([[one-lore-dungeon-account]]): web sign-in
for loredungeon.com and coach.loredungeon.com, signed short-lived tokens and a public key, a shared account page,
Delete my data per app and for everything, and an API for the website's waiting list and enquiries. Request:
`docs/request-2026-11-29-lore-dungeon-account.md`.
- **Build (2026-11-29/30, from the repo; [[lore-online-account-plan]]):** plan A0–A8 and contract v1.5 §13 approved
  by the owner; A1 done (ES256 keys, JWKS), A2 built (`/v1/oauth/authorize`, `/token`, `/logout`, consent pages),
  A4 built (signed app-events outbox); each reviewed (Opus, high) and fixed. Next: A3 account page, A5 website forms, A6 policy, A8 release.
- **2026-11-30 (from the repo):** A4 review fixes committed (`810dee2`); the admin's Delete player now sends app
  events at once, one `account.deleted` per account (`0322574`, found by Coach's test); **A3 built** — `/account`
  (sign-in, link Discord/Google, apps, per-app delete, sign out here/everywhere, Delete everything after a sign-in in
  the last 10 minutes; `/stats` accepts the account session) (`fae81ca`), reviewed (Opus, high) and fixed (`a48a351`).
  `main` is **13 commits ahead of origin** (not pushed), nothing of A1–A4 deployed. Later: retire `/stats`' own sign-in.
  Next: A5 website forms, A6 policy, A7 docs, A8 release.
- **2026-12-02 (from the repo):** **A5 built** — the website's waiting list and enquiries on Lore Online (contract
  §14, v1.6; CORS for loredungeon.com, Turnstile, hashed manage token in a header, admin `/admin/site` with CSV, kept
  24 months after joining, the owner's choice). **A6** — one short privacy policy (EN original, HU, DE at
  `/privacy?lang=`) and a record of processing, **approved by the owner**; Coach's approved section (full version) is
  staged for when Coach opens. **A7** docs done. Each slice reviewed (Opus, high) and fixed. `main` is **23 commits
  ahead of origin**, nothing of the account work deployed. **Next: A8 release** (deploy, the owner's secrets: signing
  key, Turnstile, Coach's client secret; the website switches its forms; Supabase retired after).
- **2026-12-02: deployed** (Worker `3d558f43`): the account for other sites, the account page, app events, the website
  forms (Turnstile on) and the new privacy policy. Waiting: the website's switch to `/v1/site/*`, then Supabase retired.
- **2026-12-02 evening (from the repo, `1d428fa`, `5f8ccfd`):** the owner signed in on `/account` — works. `main` is
  pushed (even with origin). Still to check: a real form post from loredungeon.com (A8 step 5); hand-off for the site
  in `docs/website-forms-handoff.md` ([[lore-online-account-plan]]).
- **2026-12-03 evening:** `/token` rate limits reworked after Coach's C10 review (`c13a5f0`, `34b311c`, `cf41511`,
  `384f180`): client-check failures count per address (30/min), issued tokens per app (600/min), codes per account at
  `/authorize` (10/min, 200/day; over it the app gets `error=temporarily_unavailable`). Contract v1.6 note. Deployed as
  Worker `959a6460`, pushed.
- **2026-12-04 (from the repo and the log):** add-on 0.8.1 (sign-in code in the player's monospace system font,
  `4af164c`, review fixes `7708871`); production switched to [[lore-bomber]] 0.20.1 (`1f50005`, Edgegap
  `bomber-0.20.1-4fa56e3`, minimum client 0.20.1, Worker `3a9b9a5a`); [[lore-dungeon-coach]] went live, so `/privacy`
  (EN/HU/DE, dated 2026-12-04) now holds Coach's own section, approved by the owner (`a6f3e04`, Worker `62f5fe9f`).
  Then a DE/HU wording fix from Coach's check (`2cc61ae`, "Datumsangaben" instead of "Daten", same date): committed and
  pushed, the generated page holds it; deployed with the 2026-12-06 update. Left: the website's forms (A8 step 5), then
  Supabase retired.
- **2026-12-06:** Coach's privacy section updated for [[lore-dungeon-coach]] C12–C14 (values, quarterly goals, personal
  shield; values and goals can also be religious or philosophical beliefs, Art. 9). EN is Coach's text verbatim; HU/DE
  translated by Lore Online, checked by the Coach session (three wording fixes). Approved by the owner; `/privacy`
  EN/HU/DE dated 2026-12-06 (games show their policy-change notice), commit `419a1d5`, Worker `c303cf28`, pushed;
  docs `f452e06`. Coach's C12–C14 deploy is unblocked.

## Three Claude Code sessions
| Session | Repo | Builds |
|---|---|---|
| **Lore Online** (new) | `~/Projects/lore-dungeon/lore-online` | Cloudflare room service, D1, Edgegap setup, admin page, the contract, the shared Godot add-on |
| **Lore Bomber** | `~/Projects/lore-dungeon/lore-bomber` | Bomber server mode (headless, ENet/UDP), prediction, online screens |
| **Lore Chess** | `~/Projects/lore-dungeon/chess` | Chess server mode (many games per server), online screens |

Game servers live in each game's repo (same rules offline and online). Shared client code is a
**Godot add-on in `lore-online`**, copied into both games.

## Decisions (Q&A 2026-11-17)
| Topic | Decision |
|---|---|
| Contract | **Markdown protocol doc + JSON schemas**, owned by Lore Online |
| Shared client code | Godot add-on in `lore-online` (e.g. `addons/lore_online`), copied into the games |
| Bomber transport | **ENet over UDP** |
| Guests | **Device ID + chosen display name** |
| Leaderboards | **All players**, guests included |
| Accounts later | **Google / Apple / Discord** sign-in |
| Chat | **Room chat only**, word filter, rate limit, **off for guests** (fixed messages for guests) |
| Chat age limit | None |
| Reports | Reviewed by me on a **simple admin page** (mute, ban, delete) |
| Privacy | **Privacy policy**, **Delete my data** button, chat kept **30 days** unless reported |
| Start | **Now, contract only**, while Bomber builds 0.6.0 |

## Steps and actions

### Step 0 — now (in parallel)
**Lore Online session**
1. ~~Create the repo `lore-dungeon/lore-online` with a `CLAUDE.md`~~ — done.
2. ~~Write the **contract**: `docs/protocol.md` + `schemas/*.json`~~ — **protocol v1 approved
   2026-11-18** ([[lore-online-repo-docs]])
   - client ↔ room service: guest sign-in, profile, create/join room by invite code, room state, chat, report, leaderboards, delete my data;
   - room service ↔ game server: start a server on Edgegap, **signed join token** format and expiry, **signed result report**;
   - error codes and versioning.
3. ~~**Free-tier check**~~ — done: Cloudflare fine with hibernation and indexed queries; Edgegap
   free trial runs **one match at a time**; about $4–5 a month after the trial.
4. ~~Draft the **privacy policy**~~ — done (draft).

**Lore Bomber session**
1. ~~Commit the roadmap and architecture changes.~~ Done 2026-11-17.
2. ~~Ship **0.6.0 couch Battle**~~ — released 2026-11-18 ([[lore-bomber-repo-docs]]). The milestone 1.5
   leftovers (tune Normal/Hard, Linux and pad tests) were **not** folded in and stay open; Windows was tested and plays well.
3. Fix the itch.io text ("chiptune" → breakbeat). New text written in `docs/store/itch-page.md` (2026-11-18), with co-op and Battle; to paste into the itch.io page by hand.
4. ~~Add a pointer to the contract in `CLAUDE.md`~~ — done 2026-11-18.

**Lore Chess session**
1. Commit the roadmap changes; add the contract pointer to `CLAUDE.md`.
2. No online work yet; keep improving the local game.

**Me**
1. ~~Review and approve the contract.~~ Approved 2026-11-18.
2. ~~Create Cloudflare and Edgegap accounts (free plans).~~ Done.

### Step 1 — Bomber online co-op (Bomber milestone 2a)
**Done 2026-11-21.** Lore Online worked in slices S1–S9 (`docs/step-1-plan.md`); the friends beta
went well.

**Lore Online**
- Room service MVP on Cloudflare: guest sign-in (device ID + name), shared profile, rooms and
  invite codes, join tokens, result endpoint, **leaderboards (all players)** in D1.
- Edgegap: Bomber server image, start per room, stop when the room ends; EU only.
- Godot add-on v1: sign-in, create/join room, invite-code screen, fixed messages, Report button.
- **Admin page** for reports (mute, ban, delete). Privacy policy page, **Delete my data**,
  30-day chat clean-up job.

**Lore Bomber**
- Headless server export; **ENet/UDP**; join-token check; inputs in, state and events out;
  prediction for the own mage; reconnects; result report.
- Online co-op with shared lives; second hero model; uses the add-on.

**Together:** beta with friends; measure lag; check free-tier usage.

### Step 2 — accounts, own domain, Bomber 1v1 (milestone 2b)
Plan approved 2026-11-21 (`docs/step-2-plan.md`, slices T0, S1–S9). **T0, S1, S2, S3 done** (2026-11-21);
S4–S8 done by 2026-11-22. Bomber released 1v1 in 0.9.0 and accounts in 0.10.0; S9 waits for the
friends test of accounts.
- Lore Online: **Discord / Google** sign-in (Apple dropped 2026-11-21; Steam sign-in in Step 4); guest →
  account upgrade; own domain `loredungeon.com`. Room chat moved to Step 4 (decided 2026-11-21).
- Lore Bomber: online 1v1 (skeletons on/off), 1v1 leaderboards.

### Step 3 — Lore Chess online
- Lore Chess: chess server mode on Edgegap (many games per server, clocks, `scripts/core` as referee);
  invite-code games; uses the add-on.
- Lore Online: chess rooms; then **Arena tournaments**; then **ranks** (Glicko-2).

### Step 4 — later
- Lore Bomber: four players online (milestone 3).
- Both games: **Steam** (achievements, cloud saves, Steam sign-in and friends).
- Public rooms and quick match, with **room chat for accounts** (word filter, rate limit, block); slow chess; playoffs.

## Planned web pages
- [[stats-pages]]: admin stats with diagrams, and a personal stats page for signed-in players. live since 2026-11-23, done 2026-11-24 (live co-op test passed)
  (from my notes of 2026-11-22). **To build now, before Step 3**, served by the room-service Worker.

## Open points
- With chat off for guests and accounts only in step 2, step 1 has **fixed messages only**.
- No chat age limit: chat is accounts-only and room-only, and rooms are friends-only at first.
  Revisit (age limit or stricter rules) **before public rooms or quick match** open chat to strangers.
- Apple sign-in needs an Apple developer account (already used for notarizing); Discord and Google need app registrations.
