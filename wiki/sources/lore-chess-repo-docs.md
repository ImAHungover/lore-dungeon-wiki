---
type: source
title: Lore Chess repository docs (v1.11.0)
aliases: []
tags: [source, repo]
status: stable
lang: en
created: 2026-11-17
updated: 2026-11-17
raw: "~/Projects/lore-dungeon/chess/"
sources: []
related: []
---
# Lore Chess repository docs (v1.11.0)

Code repository (private): `~/Projects/lore-dungeon/chess/`. Read: `README.md`,
`docs/architecture.md`, `docs/roadmap.md`, `docs/distribution-plan.md`,
`docs/delivery-plan-3d.md`, `docs/store/itch-page.md`, release notes 1.8.3–1.11.0.
Version in `project.godot`: **1.11.0**. First commit 2026-11-01.

## Summary
Lore Chess is a released **single-player chess game against Stockfish**, with 2D and 3D
boards, puzzles, stats and game review. Its roadmap leads to Steam, online play, ranks and
tournaments.

## Key points
- Godot 4 / GDScript; Macs (Apple Silicon + Intel), Windows, Linux AppImage.
- Opponent: **Stockfish 19** as a separate program (GPL; source offered with every build).
- 2D or 3D board; 3D is a torch-lit dungeon where KayKit Adventurers and Skeletons **fight on
  every capture** (original work, inspired by classic animated chess, nothing copied).
- Local two-player with "turn board"; clocks; puzzles with a puzzle rating; Library of finished
  games; Stockfish game review; Stats screen with a game rating and ranks
  (Squire, Knight, Champion, Warlord, Lich King) and named fights.
- Layers: `scripts/core` (rules, no scenes, perft-tested), `scripts/ai` (Stockfish over UCI),
  `scripts/game`, `scripts/ui`.
- 1.11.0: Lore Bomber's fonts and living menu — the two games share one look.
- Distribution: private code repo (paid KayKit source files may not be published), public
  `lore-chess-releases`, Homebrew, Scoop, itch.io, AppImage; winget and Flathub considered.
- **Roadmap:** 1 local stats (done) → 2 Steam launch with achievements and cloud saves →
  3 online play (Cloudflare Workers + Durable Objects + D1, TypeScript port of the move rules,
  Godot WebSocketPeer client, Steam sign-in) → 4 Glicko-2 ranks per time control, leaderboards →
  5 **Arena** tournaments (later Swiss and private). Mobile still to be decided.

## Differences from earlier wiki pages
- Earlier notes ([[multiplayer-note]]) pictured chess as **asynchronous rooms lasting days**,
  1–4 rooms per player, round-robin and playoff tournaments up to 16 players. The chess roadmap
  instead plans **live games with clocks**, quick match and invites, and **Arena** tournaments.
- Earlier pages did not mention Stockfish, puzzles, 3D fights or Steam.

## Pages updated
- [[lore-chess]], [[lore-dungeon-games]], [[multiplayer-engine]],
  [[turn-based-and-real-time-multiplayer]], [[lore-dungeon-release-pipeline]], [[stockfish]], [[kaykit]]
