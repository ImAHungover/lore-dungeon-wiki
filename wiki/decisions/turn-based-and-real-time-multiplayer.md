---
type: decision
title: Turn-based and real-time multiplayer
aliases: []
tags: [architecture, games]
status: draft
lang: en
created: 2026-11-07
updated: 2026-11-17
sources: ["[[multiplayer-note]]", "[[lore-chess-repo-docs]]", "[[lore-bomber-repo-docs]]"]
related: ["[[multiplayer-engine]]"]
supersedes: []
---
# Turn-based and real-time multiplayer

## Context
The [[multiplayer-engine]] has to serve very different games ([[multiplayer-note]]):
- [[lore-chess]] with rooms lasting days → **asynchronous, turn-based**: players move whenever they like.
- [[lore-bomber]] and the [[witchcraft-game]] → **real-time**: many updates per second, low latency.

## Options considered
| | One engine for everything | Shared room layer + two game backends |
|---|---|---|
| Complexity | everything must handle real-time | each part stays simple |
| Chess | needlessly heavy | simple API + database |
| Real-time games | fine | dedicated server, built when needed |
| Order of work | all at once | chess first, real-time later |

## Decision
Split the engine:
1. **Room service** shared by all games: rooms, schedules, access (public/friends), tournaments, brackets, results.
2. **Turn-based backend**: moves stored in a database, simple API; notifications when it is your turn.
3. **Real-time server**: authoritative game loop over WebSockets; added when the first real-time game is built.

## Update 2026-11-17
- [[lore-bomber]] follows this split: its rules run unchanged on a headless Godot real-time server.
- [[lore-chess]] plans its turn-based server on **Cloudflare Workers + Durable Objects + D1** with
  live clocks (not multi-day rooms). The split still holds; the room service is not designed yet.

## Update 2026-11-17 (later)
Superseded in part by [[multiplayer-engine-design]]: **both** games now use Godot game servers
(chess too), with the room service on Cloudflare. The split remains in how the servers run —
many light chess games per server vs one real-time Bomber room per server.

## Consequences
- [[lore-chess]] can ship first, without real-time infrastructure.
- [[lore-bomber]] and the RPG reuse the room service; only the game loop is new. Lore Bomber's real-time server will be a headless Godot server ([[lore-bomber-godot]]).
