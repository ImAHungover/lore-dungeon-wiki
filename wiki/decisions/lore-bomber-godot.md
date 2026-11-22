---
type: decision
title: Lore Bomber as a Godot desktop app
aliases: []
tags: [architecture, games]
status: stable
lang: en
created: 2026-11-14
updated: 2026-11-17
sources: ["[[lore-bomber-refinement]]", "[[lore-bomber-repo-docs]]"]
related: ["[[lore-bomber]]", "[[multiplayer-engine]]"]
supersedes: []
---
# Lore Bomber as a Godot desktop app

## Context
[[lore-bomber]] needs smooth real-time 2D gameplay, gamepad support, and online play in
milestone 2 ([[lore-bomber-refinement]]).

## Options considered
- **[[godot]]** — free game engine with built-in 2D, tilemaps, input and multiplayer.
- Web stack packaged with Tauri or Electron — same code could also run in a browser.
- Unity — more than this game needs.

## Decision
A **desktop app built with Godot**, for **macOS, Windows and Linux**.

## Outcome (2026-11-17)
Delivered: Godot 4.7, GDScript, Forward+ renderer; signed and notarized Mac builds, Windows,
Linux AppImage; released up to 0.6.0 by then (0.11.0 on 2026-11-22). [[lore-chess]] is also a Godot game, so both share tools,
fonts, assets and the [[lore-dungeon-release-pipeline]].

## Consequences
- One project exports to all three operating systems.
- Milestone 2 can use Godot's built-in multiplayer, with a headless Godot server as the
  authoritative real-time server.
- Open: how that server connects to the shared room service of the [[multiplayer-engine]].
