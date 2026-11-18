---
type: decision
title: Room service in TypeScript
aliases: [ADR 0001]
tags: [architecture, online]
status: stable
lang: en
created: 2026-11-18
updated: 2026-11-18
sources: ["[[lore-online-repo-docs]]"]
related: ["[[lore-online]]", "[[multiplayer-engine-design]]"]
supersedes: []
---
# Room service in TypeScript

Recorded in the Lore Online repo as ADR 0001, accepted 2026-11-18 ([[lore-online-repo-docs]]).

## Context
The room service runs on the Cloudflare free plan and needs Durable Objects with WebSocket
hibernation and alarms, D1, request checks generated from the contract's JSON schemas, local tests,
and very little CPU per request.

## Options
TypeScript (first-class Cloudflare support), Rust (`workers-rs` via WebAssembly), Go (no real path).

## Decision
**TypeScript** with the **Hono** router, **wrangler**, **vitest** with Cloudflare's workers pool, and
**AJV standalone** request checks generated from `schemas/` at build time.

## Consequences
- Full access to every Cloudflare feature; fast local tests; schemas drive the checks.
- Two languages in the system (TypeScript room service, GDScript games): small shared rules such as
  the invite-code alphabet and name rules are written twice. This does not touch the game rules, which
  stay one GDScript copy per game ([[multiplayer-engine-design]]).
