---
type: source
title: "Note: Games in Multiplayer"
aliases: []
tags: [source]
status: stable
lang: en
created: 2026-11-04
updated: 2026-11-17
raw: "raw/lore-dungeon/Games/Games in Multiplayer.md"
sources: []
related: []
---
# Note: Games in Multiplayer

Raw: `raw/lore-dungeon/Games/Games in Multiplayer.md`

## Summary
Requirements for the multiplayer side of Lore Dungeon games, with per-game room rules
(extended 2026-11-05 and 2026-11-07).

## Key points
- Needs a multiplayer **backend** engine supporting different game types.
- Online tournaments and co-op sessions, depending on the game type.
- Rooms per game type and expected player count, with room times (schedules).
- Room access: public, or closed to friends / known players.
- **Chess:** one player can create 1–4 rooms (chess can be slow). Room types: 1v1;
  tournament (everyone plays everyone, top ranker wins); playoff (knockout).
  Room duration: 3 days as the initial idea, or **configurable** per game and game type,
  with a **default configuration**. Tournaments: **max 16 players**; timing matters.
  On **timeout** the game is **invalid or a draw**.
- **Bomberman:** 2-player co-op; 1v1 where the two players fight each other **and** AI enemies on the map.
- **RPG / Magicka-like game:** online co-op, maybe 4 players.

## Engine Q&A (2026-11-17)
Room service on Cloudflare; Godot game servers on Edgegap for both games (chess reuses its GDScript
rules); signed join tokens; guest first, accounts later; one shared profile; Europe first; free text
chat; free tiers only; Bomber online first; chess ranks after Arena; server referee + Report button.

## Online delivery Q&A (2026-11-17)
Three sessions; shared Godot add-on in `lore-online`; Markdown + JSON schema contract; ENet/UDP for
Bomber; admin page for reports; guests by device ID + name, on leaderboards; Google/Apple/Discord
accounts; room chat for accounts with filter and rate limit; no chat age limit; privacy policy,
delete my data, 30-day chat; online session starts now with the contract.

## Pages updated
- [[lore-online]], [[multiplayer-engine-design]]
- [[multiplayer-engine]], [[turn-based-and-real-time-multiplayer]], [[lore-chess]],
  [[lore-bomber]], [[witchcraft-game]], [[lore-dungeon-games]]
