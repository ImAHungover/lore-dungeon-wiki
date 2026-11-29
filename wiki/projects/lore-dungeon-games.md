---
type: project
title: Lore Dungeon Games
aliases: [games]
tags: [games]
status: draft
lang: en
created: 2026-11-04
updated: 2026-11-22
sources: ["[[lore-dungeon-note]]", "[[game-ideas-note]]", "[[multiplayer-note]]", "[[lore-bomber-refinement]]", "[[lore-bomber-repo-docs]]", "[[lore-chess-repo-docs]]"]
related: []
uses: ["[[multiplayer-engine]]"]
depends_on: []
part_of: ["[[lore-dungeon]]"]
---
# Lore Dungeon Games

The games area of [[lore-dungeon]]: single-player and multiplayer games; multiplayer is the
more complex part ([[lore-dungeon-note]]).

## Games
| Game | State | Version | Repo |
|---|---|---|---|
| [[lore-chess]] | released: vs Stockfish, local 2-player, 2D/3D, puzzles | 1.11.0 | `~/Projects/lore-dungeon/chess` |
| [[lore-bomber]] | released: single player (12 stages, stage select), couch co-op and Battle, online co-op and 1v1 | 0.19.1 | `~/Projects/lore-dungeon/lore-bomber` |
| [[witchcraft-game]] | idea | — | — |

Both released games are [[godot]] desktop apps for macOS, Windows and Linux, share fonts,
[[kaykit]] art and the [[lore-dungeon-release-pipeline]], and are on [[itch-io]].

## Game ideas (multiplayer view)
| Game | Mode | Multiplayer |
|---|---|---|
| [[lore-chess]] | turn-based, live with clocks (slow later) | 1v1 room, then Arena tournaments; playoff later |
| [[lore-bomber]] | real-time, single player first | M1 single player; M2 2-player co-op, 1v1; later 4-player battle |
| [[witchcraft-game]] | real-time | online co-op, up to ~4; game idea still to refine |

## Shared platform
Multiplayer games run on a common [[multiplayer-engine]]: a shared room layer plus a turn-based and a real-time backend ([[turn-based-and-real-time-multiplayer]]).
