---
type: project
title: Lore Chess
aliases: [lore-chess, chess]
tags: [games, released]
status: stable
lang: en
created: 2026-11-04
updated: 2026-11-30
version: 1.11.0
repo: "~/Projects/lore-dungeon/chess"
sources: ["[[game-ideas-note]]", "[[multiplayer-note]]", "[[lore-chess-repo-docs]]", "[[chess-note]]"]
related: ["[[turn-based-and-real-time-multiplayer]]", "[[lore-bomber]]", "[[lore-chess-online-plan]]"]
uses: ["[[godot]]", "[[stockfish]]", "[[kaykit]]", "[[lore-dungeon-release-pipeline]]"]
depends_on: []
part_of: ["[[lore-dungeon-games]]"]
---
# Lore Chess

A [[lore-dungeon]] chess game: play against [[stockfish]] or a friend on one computer, on a 2D
board or in a 3D dungeon where pieces fight on every capture. **Released; current version
1.11.0** ([[lore-chess-repo-docs]]).

## What it has today
- Opponent: Stockfish 19 at several levels; local two-player with optional "turn board".
- 2D and 3D boards; 3D uses [[kaykit]] Adventurers and Skeletons, with capture fights and named fights.
- Clocks, puzzles with a puzzle rating, a Library of finished games, Stockfish game review,
  evaluation bar, undo and hints (an assisted game counts as played, not won).
- Stats screen: game rating with ranks Squire, Knight, Champion, Warlord, Lich King; record by
  level and clock; streaks; special moves.
- Same fonts and living menu as [[lore-bomber]] (1.11.0).
- **JetBrains Mono and Bomber's menu columns (2026-11-29, `8e37863`, pushed, not released):** JetBrains Mono everywhere
  (Alegreya SC and Uncial Antiqua removed), main menu follows Lore Bomber's menu rules (gold » « marks, fixed widths,
  keys and gamepad work at once). Still version 1.11.0.
- Builds for Macs, Windows, Linux through the [[lore-dungeon-release-pipeline]].

## How it is built
- [[godot]] 4, GDScript. `scripts/core` holds the rules (no scenes, perft-tested),
  `scripts/ai` the Stockfish connection (UCI), `scripts/game` match support, `scripts/ui` the screens.
- Stockfish runs as a separate program and is copied into each build; it is GPL, so its source
  is offered with every release.

## Plan from my note ([[chess-note]])
| Part | Scope | State |
|---|---|---|
| Local | Basics of the game, local stats, ranking vs Stockfish | **done** (game rating and ranks in Stats) |
| Online milestone 1 | A **live** room where you play with player 2, on the [[multiplayer-engine]] | next |
| Online milestone 2 | **Arena** tournaments (playoff later, to refine) | planned |
| Later | Steam launch; slow (correspondence) games; playoffs | later |

Decided 2026-11-17 ([[lore-chess-online-plan]]): **multiplayer engine before Steam**, **live games
first**, **Arena first**.

The repo's `docs/roadmap.md` was updated to this order on 2026-11-17 (not committed yet).

## Roadmap (repo)
| Phase | Ships | State |
|---|---|---|
| 1 Local stats | Stats screen, game rating, puzzle rating history | done |
| 2 Online play | Live games with clocks; quick match and invites; server is the referee | next |
| 3 Tournaments | **Arena** tournaments with standings; Swiss, private and playoff later | planned |
| 4 Ranks | Glicko-2 per time control, ranked quick match, leaderboards (order with 3 open) | planned |
| 5 Steam launch | Store page, GodotSteam, achievements, Steam Cloud, Steam Deck check | after online |
| Later | Slow (correspondence) games; playoff tournaments | idea |
| ? Mobile | iOS/Android | to be decided after phase 3 (Stockfish on iOS and GPL questions) |

Online stack (decided 2026-11-17, [[multiplayer-engine-design]]): a **Godot game server on Edgegap**
running the existing GDScript rules (no TypeScript port), many games per server; rooms, profiles,
leaderboards and tournaments on the shared Cloudflare room service; guest sign-in first, accounts
later, Steam sign-in at the Steam launch. Goes online **after Lore Bomber**. The repo roadmap was
updated to this on 2026-11-17 (not committed).

## Differences from earlier plans (resolved)
The multiplayer note ([[multiplayer-note]]) planned chess as asynchronous rooms lasting days
(1–4 rooms per player, round-robin and playoff up to 16, invalid or draw on timeout). Resolved by
[[lore-chess-online-plan]]: **live games first**; those slow-room rules are kept for a possible
later slow-games mode.

## Open questions
- Ranks after Arena (decided). 
- Playoff format, to refine later.
- Steam: free or paid?
- Mobile: yes or no, after phase 3.
