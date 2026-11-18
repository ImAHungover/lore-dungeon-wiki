---
type: source
title: Lore Online repository docs (Step 1, 2026-11-18)
aliases: []
tags: [source, repo]
status: stable
lang: en
created: 2026-11-18
updated: 2026-11-18
raw: "~/Projects/lore-dungeon/lore-online/"
sources: []
related: []
---
# Lore Online repository docs (Step 1, 2026-11-18)

Code repository: `~/Projects/lore-dungeon/lore-online/`. Read: `README.md`, `docs/protocol.md`,
`docs/step-1-plan.md`, `docs/free-tier-check.md`, `docs/adr/0001-room-service-language.md`,
`addons/lore_online/plugin.cfg`, git log (2026-11-17 → 2026-11-18, 21 commits).

## Summary
The Lore Online session finished Step 0 and most of Step 1 in two days: protocol v1 approved,
room service built, tested and **deployed to Cloudflare**, a real **Edgegap** match run end to end
in the cloud, Godot add-on v0.2.0 in English and Hungarian, admin and privacy pages live.

## Key points
- **Protocol v1** (`docs/protocol.md` + `schemas/`), approved 2026-11-18 after a review: guest sign-in,
  profile and names, rooms and invite codes, room WebSocket, fixed messages, reports, leaderboards,
  Delete my data, Edgegap start, server ready call, **join token + ENet hello**, signed result report,
  errors, limits and moderation, admin, privacy hooks. Accounts are reserved for Step 2.
- **ADR 0001:** room service in **TypeScript** with **Hono**, wrangler, vitest with the Cloudflare
  workers pool, and **AJV standalone** checks generated from the JSON schemas (Workers forbid `eval`).
  Rust and Go were considered.
- **Step 1 slices:** S1 scaffold, S2 guest auth + profile, S3 rooms (Room Durable Object, WebSocket
  hibernation), S4 game-server protocol + Edgegap client + local e2e, S4b real Edgegap match,
  S7 Godot add-on, S5 leaderboards/reports/delete my data/daily job, S6 admin + privacy page,
  S8 production deploy + cloud e2e + **Cloudflare Access on /admin** — all done. **S9** (Bomber
  integration and friends beta) is in progress with the Lore Bomber session.
- **Free-tier check:** Cloudflare free plan fits if Room Durable Objects hibernate; Edgegap free trial
  allows **one match at a time** — enough for a closed friends beta. After the trial, pay as you go,
  roughly **$4–5 a month for 300 matches** (marked "verify"). Cold start 10–14 s (90 s ready timer).
- Edgegap placed a server in **São Paulo** for Hungarian players by IP; the room service now sends player
  coordinates, which gave **Milan**.
- Godot add-on `addons/lore_online` **v0.2.0**: client (sign-in, rooms, invite code, lobby, fixed messages,
  Report, Delete my data, EN + HU) and server helpers; copied into each game.
- Open points in the protocol: chat age limit before public rooms; friends and invites by friend;
  for chess (many matches per server) one server secret **per deployment** with the match ID in the
  join token; Bomber co-op reconnect length.

## Pages updated
- [[lore-online]], [[multiplayer-engine]], [[multiplayer-engine-design]], [[room-service-typescript]]
