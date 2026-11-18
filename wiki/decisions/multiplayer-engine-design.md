---
type: decision
title: Multiplayer engine design
aliases: [online architecture]
tags: [architecture, online]
status: stable
lang: en
created: 2026-11-17
updated: 2026-11-17
sources: ["[[multiplayer-note]]"]
related: ["[[multiplayer-engine]]", "[[lore-bomber-online-plan]]", "[[lore-chess-online-plan]]"]
supersedes: []
---
# Multiplayer engine design

## Context
Both games go online before Steam. Earlier plans had two different server stacks: Cloudflare with
a TypeScript port of the chess rules for [[lore-chess]], and Godot servers for [[lore-bomber]].

## Decision (Q&A 2026-11-17, [[multiplayer-note]])
| Topic | Decision |
|---|---|
| Room service | **Cloudflare**: Workers, Durable Objects, D1 — rooms, invite codes, profiles, leaderboards, tournaments |
| Game servers | **Godot game servers** for both games, hosted on **Edgegap** |
| Chess rules online | Run the **existing GDScript rules on a Godot server** — no TypeScript port |
| Handover | **Signed join tokens**: room service gives each player the server address and a short-lived token; the game server checks it and reports the result back with a signed call |
| Sign-in | **Guest first** (device ID + name), accounts later with **Google / Apple / Discord** |
| Profile | **One shared profile** (name, avatar, friends) across games; stats and leaderboards per game |
| Region | **Europe first** |
| Chat | **Room chat**, accounts only, word filter, rate limit; guests get fixed messages |
| Fair play | Server is the referee; **Report button**, reports reviewed on an **admin page** |
| Privacy | Privacy policy, Delete my data, chat kept 30 days |
| Bomber transport | **ENet over UDP** |
| Room service language | **TypeScript + Hono** ([[room-service-typescript]], ADR 0001) |
| Repos | New `lore-dungeon/lore-online` for the room service, contract and shared Godot add-on ([[lore-online]]) |
| Budget | **Free tiers only** at the start |
| First game online | **[[lore-bomber]]**, then [[lore-chess]] |
| Chess ranks | After Arena tournaments |

```mermaid
C4Container
title Lore Dungeon online (decided 2026-11-17)
Person(player, "Player", "Lore Chess / Lore Bomber desktop app")
System_Boundary(cf, "Cloudflare") {
  Container(rooms, "Room service", "Workers + Durable Objects", "Sign-in, profiles, friends, rooms, invite codes, chat, tournaments")
  ContainerDb(d1, "D1", "SQL", "Players, results, leaderboards, reports")
}
System_Boundary(eg, "Edgegap (EU)") {
  Container(gs, "Godot game server", "headless Godot", "Runs BomberSim or the chess rules; referee")
}
Rel(player, rooms, "signs in, creates/joins room, chats", "HTTPS/WebSocket")
Rel(rooms, gs, "starts server for a room", "Edgegap API")
Rel(player, gs, "plays with join token", "WebSocket/UDP")
Rel(gs, rooms, "reports result", "signed call")
Rel(rooms, d1, "reads/writes")
```

## Consequences
- **One rule set per game**, the same code offline and online; the risk of chess rules drifting between
  GDScript and TypeScript is gone.
- Chess games are slow and light, so one chess server should hold **many games at once** to stay within
  free tiers; Bomber needs a server per room.
- **Free text chat** needs, before it is public: a word filter, mute and block, the Report button, a way
  to remove messages and accounts, and a simple process for handling reports (EU rules for user content
  apply to hosted chat).
- **Free tiers only**: check the Cloudflare and Edgegap free limits against expected use; servers should
  stop when rooms are empty.
- Guest players need a device-bound guest ID; leaderboards and ranks may be limited to accounts later.
- Both repo roadmaps were updated to this design on 2026-11-17 (not committed).
