---
type: decision
title: Lore Chess online plan
aliases: []
tags: [games, online, roadmap]
status: stable
lang: en
created: 2026-11-17
updated: 2026-11-17
sources: ["[[chess-note]]", "[[lore-chess-repo-docs]]"]
related: ["[[lore-chess]]", "[[multiplayer-engine]]"]
supersedes: []
---
# Lore Chess online plan

## Context
The [[lore-chess]] repo roadmap ([[lore-chess-repo-docs]]) put a Steam launch before online play,
planned live games and Arena tournaments. Earlier notes ([[multiplayer-note]]) pictured slow,
multi-day rooms and round-robin / playoff tournaments. My chess note ([[chess-note]]) set two
online milestones: a room with player 2, then tournaments / playoffs.

## Decision ([[chess-note]], 2026-11-17)
1. **Multiplayer engine before Steam.** Build online play on the [[multiplayer-engine]] first;
   onboard to Steam after it is done.
2. **Live games first.** Real-time games with clocks. Slow (correspondence, multi-day) games
   maybe later.
3. **Arena tournaments first.** Playoff (knockout) is a later idea, still to be refined.

## Order
| Step | What |
|---|---|
| done | Local game, local stats, rating vs Stockfish |
| Online 1 | Live room with player 2 (invite / quick match) on the multiplayer engine |
| Online 2 | Arena tournaments |
| later | Steam launch (achievements, cloud saves), playoffs, slow games |

## Consequences
- The repo's `docs/roadmap.md` was updated on 2026-11-17: phases are now 1 local stats, 2 online play,
  3 tournaments, 4 ranks, 5 Steam launch, plus a Later section (slow games, playoffs).
- The multi-day room rules in [[multiplayer-note]] (1–4 rooms, 3-day duration, timeout = invalid or
  draw, round-robin up to 16) are **deferred** to the later slow-games mode.
- Ranks (repo phase 4) are not placed yet: before or after Arena tournaments?
- Sign-in decided in [[multiplayer-engine-design]]: guest first, accounts later.
- Server decided in [[multiplayer-engine-design]]: a Godot game server on Edgegap running the GDScript
  rules (not the Cloudflare TypeScript port in the repo roadmap). Bomber goes online first.
- Ranks come after Arena tournaments.
