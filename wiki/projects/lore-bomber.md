---
type: project
title: Lore Bomber
aliases: [Bomberman remake, bomberman-remake, bomber]
tags: [games, real-time, released]
status: stable
lang: en
created: 2026-11-04
updated: 2026-11-19
version: 0.6.0
repo: "~/Projects/lore-dungeon/lore-bomber"
sources: ["[[game-ideas-note]]", "[[multiplayer-note]]", "[[lore-bomber-refinement]]", "[[lore-bomber-repo-docs]]", "[[lore-online-repo-docs]]"]
related: ["[[turn-based-and-real-time-multiplayer]]", "[[lore-bomber-godot]]", "[[lore-chess]]", "[[lore-bomber-online-plan]]"]
uses: ["[[godot]]", "[[kaykit]]", "[[multiplayer-engine]]", "[[lore-dungeon-release-pipeline]]"]
depends_on: []
part_of: ["[[lore-dungeon-games]]"]
---
# Lore Bomber

A [[lore-dungeon]] arena game in the classic bomber style: familiar rules, its own name,
characters, look and sound ([[lore-bomber-refinement]]). **Released; current version 0.6.0**
([[lore-bomber-repo-docs]]).

## Status
| Milestone | What | State |
|---|---|---|
| 1 | Single player, five stages | **done** |
| 1.5 | Polish and first builds | mostly done (play-testing Normal/Hard, real Linux and pad tests left; Windows tested 2026-11-18) |
| 1.75 | Couch multiplayer on one screen | **done**: co-op (0.5.0), Battle (0.6.0) |
| 2a | Online foundation + **co-op** (invite codes, shared room service, managed hosting, leaderboards) | **in progress**: Bomber side built (game server, prediction, rejoin, Lore Online door, online screens, Edgegap image, online leaderboard on the Scores page); played over the internet through the deployed room service (2026-11-18/19). Left: 0.7.0 release and friends beta. Room service deployed by [[lore-online]] (S8) |
| 2b | Online **1v1** (skeletons as a room setting) | not started |
| 3 | Four players online (battle) | planned |
| 4 | Steam | after online |
| Later | Public rooms / quick match, couch pair online, "A pinch of RPG", more power-ups, curse | ideas |

Online plan decided 2026-11-17: [[lore-bomber-online-plan]].

| Version | What it brought |
|---|---|
| 0.2.0 | First public builds: milestone 1 with pause menu, settings, how to play, music |
| 0.2.1 | Stick moves menus one row per push |
| 0.2.2 | Animation for characters, effects and camera moments |
| 0.3.0 | Graphics levels, fire shader, new sound and music, Easy, New Game screen |
| 0.4.0 | Kick power-up, Easy / Normal / Hard, fullscreen by default |
| 0.5.0 | Couch co-op for two |
| 0.6.0 | Couch Battle for two: best of three, closing walls, draws played again, battle stats |

## The game
- **Arena:** 13 × 11 inside the wall, pillars on every second tile, random soft blocks.
- **Hero:** a mage (KayKit Mage). **Bombs:** rune orbs — 3 s fuse, cross blast, chain reactions, self-damage.
- **Power-ups:** orb up, fire up, speed up, and **kick** from stage 2; carried to the next stage.
- **Stages:** five; blast every skeleton, find the gate under a block. Blasting the gate releases
  three more enemies; when time runs out, hunters arrive. 3 lives; score; high scores and lifetime stats.
- **Difficulty:** Easy / Normal / Hard change the number of soft blocks and the score share.
- **Maps** (look only): Stone Dungeon, Old Library, Deep Forest.

| Enemy | Behaviour |
|---|---|
| Wanderer (Skeleton Minion) | slow, wanders |
| Runner (Skeleton Rogue) | fast, wanders |
| Chaser (Skeleton Warrior) | shortest way to you |
| Ghost (Skeleton Mage) | drifts through soft blocks |
| Brute (Skeleton Golem) | two hits |
| Hunter (Necromancer) | very fast, appears when time is up |

Stage times run 200 s → 160 s with more and tougher enemies; numbers are first guesses
except on Easy.

## Modes
| Mode | Players | Rules | State |
|---|---|---|---|
| Solo | 1 | as above | done |
| Couch co-op | 2 on one screen | keyboard + gamepad; **5 shared lives**; fallen mage returns with a shield; one extra skeleton per stage; own score list | done (0.5.0) |
| Couch Battle | 2 on one screen | each other only, no skeletons; best of three; 3-min rounds; stone walls close in for the last minute; draws replayed | done (0.6.0) |
| Online co-op | 2 | same stages; **5 shared lives** like couch co-op, friendly fire on; a short drop does not pause | built, played online through the deployed room service and Edgegap (2026-11-19, first leaderboard score 225); not released |
| Online 1v1 | 2 | best of three; 3-min rounds; sudden death; **skeletons on/off as a room setting** | milestone 2b |
| Online battle | up to 4 | classic battle; **online only** | milestone 3 |

## Look and sound
- 3D low-poly dungeon from [[kaykit]] packs; Old Library and Deep Forest drawn in code.
- Fonts: Uncial Antiqua (titles), Alegreya SC (text) — shared with [[lore-chess]].
- Fire shader for blasts; Normal and High graphics (High adds SSAO, SSIL, SDFGI on strong cards).
- Sound and music generated in code: layered effects, nu skool breakbeat music.
- App icon: the Lore Dungeon maze with a rune orb where the brain sits.

## How it is built
- [[godot]] 4.7, GDScript, Forward+ ([[lore-bomber-godot]]).
- **Rules layer** (`scripts/sim/`: `BomberSim`, `BomberRun`, `BattleRun`, `Stages`): no nodes, whole numbers,
  30 ticks/s, seeded, emits events — designed to run unchanged on a headless server.
- **View layer** (`scripts/view/`): drawing, input, seats, sound, saves; decides no rules.
- **Network layer** (`scripts/net/`: `NetProtocol`, `BomberServer`, `NetClient`): the server referees and
  relays each tick's inputs with checksums; clients run the same rules and predict their own mage
  ([[lore-bomber-repo-docs]]).
- Lore Online add-on copied into `addons/lore_online` (server helpers and client panel).
- Headless rules tests, network, prediction and Lore Online door tests; screenshot and icon tools.
- Released through the [[lore-dungeon-release-pipeline]].

## Online plan
Headless Godot server running `BomberRun` at 30 ticks/s on **Edgegap** (EU first), started per
room by the **shared Lore Dungeon room service** ([[multiplayer-engine]]); invite codes first;
same sign-in as [[lore-chess]]; clients send inputs, predict their own mage; online leaderboards;
a second hero model. Details: [[lore-bomber-online-plan]].

**Built so far (2026-11-18, not released):** the server referees and relays the inputs of each
tick with a checksum every second, so clients run the same rules and stay in step; prediction of
the own mage; rejoin by replaying the input log; the Lore Online door (join tokens, signed ready
and result); "Play online" with the Lore Online panel. A whole match was played on one Mac:
online screens → room and invite code → Bomber server started by Lore Online's local launcher →
result accepted ([[lore-bomber-repo-docs]]).

## Open questions
- Edgegap: the Bomber server image is built and pushed (`bomber-0.6.0-36ec6b5`); its Edgegap app
  version and pointing the room service at it are left (it still deploys Lore Online's reference server).
- The repo `README.md` status still says "latest release 0.3.0"; the roadmap's sign-in row still says
  "for example an email link" (decision: Google / Apple / Discord).
- Leaving early: when everyone leaves the room mid-match, the server still waits the 2-minute
  abandoned rule before reporting (a Lore Online rule; matters once servers cost money).
- Curse power-up: effects and modes.
- Tuning Normal and Hard (not play-tested yet).
- Battle balance (blocks, power-ups, wall speed) after one play-test; may change.
- "A pinch of RPG": which classes and advantages.
- Should Easy also have fewer skeletons or more time?
- The itch.io description still says "chiptune spirit"; new text (breakbeat, co-op, Battle) is in `docs/store/itch-page.md`, waiting to be pasted on itch.io.
