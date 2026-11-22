---
type: entity
title: Stylized Explosion FX
aliases: [Binbun explosion pack, BinbunVFX]
tags: [assets, effects]
status: stable
lang: en
created: 2026-11-22
updated: 2026-11-22
sources: []
related: ["[[lore-bomber]]", "[[kaykit]]", "[[godot]]"]
---
# Stylized Explosion FX

Explosion effect pack for [[godot]] by Binbun3D (bun3d.com), CC0 with no attribution required.

- [[lore-bomber]] uses its **Fire and smoke** look since 0.11.0, picked from seven versions on trial.
- Forward+ only there: the OpenGL fallback keeps the game's own flames.
- The original pack is in `~/Projects/assets/fx/`; the game has only what it uses, in
  `assets/BinbunVFX_Vol2/`.
- Known noise in Lore Bomber: two shader-leak errors at exit, and 24 `draw_passes` out-of-bounds
  errors while exporting (none in the built game).
