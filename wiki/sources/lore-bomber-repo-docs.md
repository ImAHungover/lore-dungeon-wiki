---
type: source
title: Lore Bomber repository docs (v0.6.0)
aliases: []
tags: [source, repo]
status: stable
lang: en
created: 2026-11-17
updated: 2026-11-18
raw: "~/Projects/lore-dungeon/lore-bomber/"
sources: []
related: []
---
# Lore Bomber repository docs (v0.6.0)

Code repository (private): `~/Projects/lore-dungeon/lore-bomber/`. Read: `README.md`,
`docs/vision.md`, `docs/architecture.md`, `docs/roadmap.md`, `docs/couch-multiplayer.md`,
`docs/store/itch-page.md`, `docs/online.md`, release notes 0.2.0–0.6.0, `CLAUDE.md`. Version in
`project.godot`: **0.6.0** (re-read 2026-11-18 after the 0.6.0 release; online work re-read
2026-11-18, commits up to `9123639`, not released).

## Summary
Lore Bomber is built and released. Milestone 1 (single player) is done, milestone 1.5
(polish and builds) mostly done, milestone 1.75 (couch multiplayer) **done**: couch co-op
shipped in 0.5.0 and couch Battle in 0.6.0. Online play (milestone 2a, online co-op) is **in
progress**: the Bomber side is built and played on one machine against the local room service,
not released yet.

## Key points
- Godot 4.7, GDScript, Forward+ renderer; macOS (signed, notarized), Windows, Linux AppImage.
- **3D low-poly** dungeon with **KayKit** packs (CC0); hero = KayKit Mage; bombs = **rune orbs**;
  enemies = six kinds of **skeletons**. Three maps: Stone Dungeon, Old Library, Deep Forest.
- Classic rules kept: 13 × 11 arena, 3 s fuse, cross blast, chain reactions, self-damage, gate,
  timer with hunters. Power-ups: orb up, fire up, speed up, kick (from stage 2).
- Five stages, 3 lives, score, high scores and lifetime stats; Easy / Normal / Hard.
- Sound and music **generated in code**, modern style (nu skool breakbeat), not chiptune.
- Fonts Uncial Antiqua (titles) and Alegreya SC (text), shared with Lore Chess.
- Architecture: rules layer (`BomberSim`, `BomberRun`, `Stages`) with no nodes, whole numbers,
  30 ticks/s, seeded and deterministic — built to run on a headless server in milestone 2.
- Couch co-op (0.5.0): player 1 keyboard, player 2 gamepad; **5 shared lives**, fallen mage
  returns with a shield, one extra skeleton per stage, own score list.
- Couch Battle (0.6.0): each other only, no skeletons, **best of three**, 3-minute rounds, each
  round a fresh arena with more power-ups (15) and no carry-over. With **one minute left, 113
  stone walls drop in a spiral** from the edge, one every half second, crushing blocks,
  power-ups, orbs and mages (shield or not). A draw, or time running out with both standing,
  is **played again**. Lifetime stats count battles, rounds and wins per colour; no score list.
  Rules in `BattleRun` (`scripts/sim/battle_run.gd`), arena in `Stages.BATTLE`.
- Four players are **online only** (decided 2026-11-17); couch play stays at two.
- `CLAUDE.md` imports the shared wiki: [[index]], [[multiplayer-engine-design]], [[lore-online]], [[lore-bomber]].
- Distribution: public `lore-bomber-releases` repo, Homebrew tap, Scoop bucket, itch.io,
  one `tools/release.sh`.
- Later ideas: "A pinch of RPG" mode with classes, more power-ups, curse, public rooms, couch pair online.

## Differences from the refinement ([[lore-bomber-refinement]])
- Art style decided: 3D low-poly KayKit (refinement: decide later).
- Sound: modern breakbeat, not chiptune. The itch.io page text still says "chiptune spirit".
- Couch co-op uses **shared** lives; the refinement's **separate** lives stay planned for online co-op.
- Extra milestones added: 1.5 (polish and builds) and 1.75 (couch multiplayer).

## Pages updated
- [[lore-bomber]], [[lore-dungeon-games]], [[multiplayer-engine]], [[lore-dungeon-release-pipeline]],
  [[lore-dungeon]], [[kaykit]], [[godot]], [[itch-io]]

## Online (milestone 2a, in progress; `docs/online.md`)
- **Server referees, everyone runs the same rules**: the headless game server runs `BomberRun` at
  30 ticks/s; each tick it sends every client the inputs it used (a few bytes) and a state
  **checksum** once a second; clients run the same deterministic rules from those inputs.
- **Prediction** of the player's own mage: the client copies the confirmed arena
  (`BomberSim.copy()`) and runs its own inputs the server has not used yet; everything else is
  drawn as confirmed. Tested under 200 ms fake lag (`--lag=` on the server).
- **Rejoin**: the server keeps every tick's inputs; a returning player catches up by replaying
  them. A **short drop does not pause** the match; the absent mage stands still (decided
  2026-11-18). Own mage marked by an **arrow on its ring** and "(you)" in the HUD.
- **Two front doors** on the server: a dev door (`-- --server`) and the **Lore Online door**
  (`LORE_*` environment): signed join tokens, signed ready call and co-op result report through
  the Lore Online add-on (copied into `addons/lore_online`, 0.2.0).
- **Online screens**: "Play online" opens the Lore Online add-on's panel in the game's look (guest
  name, create/join by invite code, lobby with Ready, settings, fixed messages, Report, profile).
- Tools: `tools/net_test.gd`, `tools/predict_test.gd`, `tools/lore_door_test.gd`,
  `tools/online_screens_test.gd`, and `tools/online_local.sh` (runs a snapshot of Lore Online's
  room service and launcher locally, starting Bomber servers).
- Left on the Bomber side: the **Edgegap server image**; the deployed room service's address in
  the game; co-op leaderboard in the game; beta.
