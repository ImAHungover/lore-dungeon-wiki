---
type: project
title: Multiplayer Engine
aliases: [multiplayer backend, room service, Lore Dungeon online]
tags: [games, platform, backend]
status: draft
lang: en
created: 2026-11-04
updated: 2026-11-22
sources: ["[[multiplayer-note]]", "[[lore-online-repo-docs]]", "[[lore-bomber-repo-docs]]", "[[lore-chess-repo-docs]]", "[[chess-note]]", "[[lore-bomber-refinement]]"]
related: ["[[multiplayer-engine-design]]", "[[turn-based-and-real-time-multiplayer]]", "[[lore-bomber-online-plan]]", "[[lore-chess-online-plan]]"]
uses: ["[[godot]]"]
depends_on: []
part_of: ["[[lore-dungeon-games]]"]
---
# Multiplayer Engine

The shared online backend for the [[lore-dungeon-games]]. **Live for [[lore-bomber]]** (co-op since 0.7.0, 1v1 since 0.9.0, accounts since 0.10.0), built in [[lore-online]]
(contract v1 approved 2026-11-18; room service Step 1 slices S1–S8 done and **deployed**, Lore
Bomber's game server and online screens built, [[lore-online-repo-docs]]); it comes before
Steam for both games. Design decided 2026-11-17: [[multiplayer-engine-design]]. Delivery steps and the three
Claude Code sessions: [[lore-online]].

## Parts
| Part | Runs on | Does |
|---|---|---|
| **Room service** | Cloudflare Workers + Durable Objects | sign-in, shared profiles and friends, rooms and invite codes, chat, tournaments, reports |
| **Database** | Cloudflare D1 | players, results, leaderboards, reports |
| **Game servers** | headless [[godot]] on Edgegap (EU first) | run the game rules and referee: `BomberSim` for [[lore-bomber]], the GDScript chess rules for [[lore-chess]] |

Handover: the room service starts or picks a game server and gives each player its address and a
short-lived **signed join token**; the server checks the token and **reports the result** back with a
signed call. Details and diagram: [[multiplayer-engine-design]].

## Players
- **Guest first** (device ID + chosen name); accounts with **Discord / Google** since 2026-11-22 (first planned with Apple too, dropped 2026-11-21);
  Steam sign-in when the games reach Steam. Leaderboards include guests.
- **One shared profile** across games (name, avatar, friends); stats and **leaderboards per game**.
- Rooms are **friends-only with invite codes** first; public rooms and quick match later.
- **Room chat only**, for accounts (guests get fixed messages); word filter and rate limit;
  server referee and a **Report button**; reports reviewed on an **admin page**.
- Privacy: privacy policy, **Delete my data**, chat kept 30 days unless reported.
- Bomber talks to its server over **ENet/UDP**.

## Per game
| Game | Online order | Mode | Rooms and modes |
|---|---|---|---|
| [[lore-bomber]] | **first** | real-time, 30 ticks/s, one server per room | co-op (shared lives) → 1v1 (skeletons on/off) → 4-player battle |
| [[lore-chess]] | second | live with clocks; many games per server | room with player 2 → Arena tournaments → ranks (Glicko-2) |
| [[witchcraft-game]] | idea | real-time | online co-op up to ~4 |

Later ideas from [[multiplayer-note]]: slow (correspondence) chess rooms — 1–4 games per player,
about 3 days per game, timeout = invalid or draw; round-robin and playoff tournaments up to 16;
configurable room durations with a default configuration per game type.

## Constraints
- Edgegap is operated by the Lore Online session only ([[edgegap-operated-by-lore-online]]).
- **Free tiers only** at the start; servers stop when rooms are empty.
- **Europe first**; more regions when players come.

## Open questions
- ~~Do the free tiers cover the beta?~~ Yes for a friends beta: Cloudflare with hibernation and indexed queries; Edgegap free trial runs **one match at a time** ([[lore-online-repo-docs]]).
- Chat age limit before public rooms open chat to strangers.
