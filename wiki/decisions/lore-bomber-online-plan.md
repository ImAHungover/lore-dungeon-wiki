---
type: decision
title: Lore Bomber online plan
aliases: []
tags: [games, online, roadmap]
status: stable
lang: en
created: 2026-11-17
updated: 2026-11-18
sources: ["[[lore-bomber-refinement]]", "[[lore-bomber-repo-docs]]"]
related: ["[[lore-bomber]]", "[[multiplayer-engine]]", "[[lore-chess-online-plan]]"]
supersedes: []
---
# Lore Bomber online plan

## Context
[[lore-bomber]] 0.5.0 has single player and couch co-op. The refinement planned online co-op
(separate lives) and 1v1 (with skeletons); couch co-op shipped with shared lives, and couch
Battle without skeletons. [[lore-chess]] decided online before Steam ([[lore-chess-online-plan]]).

## Decision (Q&A 2026-11-17, [[lore-bomber-refinement]])
| Topic | Decision |
|---|---|
| Order | Couch Battle 0.6.0 first, then online |
| Online modes | **Co-op first**, then 1v1 |
| Online co-op lives | **Shared**, same rules as couch co-op (replaces "separate lives") |
| Online 1v1 skeletons | **Room setting**: on or off |
| Rooms | **Shared Lore Dungeon room service** with Lore Chess |
| Finding players | **Invite code only** at first |
| Sign-in | Same Lore Dungeon sign-in as Lore Chess: guest first, accounts later |
| Game server hosting | **Edgegap** (managed game hosting), EU first ([[multiplayer-engine-design]]) |
| Couch pair online | Not at first |
| Online scores | **Online leaderboards** on the server |
| 4 players | **Online only** (no 4-player couch) |
| Steam | After online play |
| Short drop (2026-11-18) | **Keep going**: no pause; the absent mage stands still and can be hit; the seat stays open for the rest of the match |

## How it is built (chosen while building 2a, 2026-11-18, [[lore-bomber-repo-docs]])
| Topic | Choice | Why |
|---|---|---|
| What goes over the network | The server runs the rules as **referee** and sends each tick's **inputs** plus a **checksum** every second; clients run the same rules | The rules are whole-number and seeded, so the same inputs give the same game; a few bytes per tick instead of the arena; the view stays as offline |
| Smooth controls | **Prediction of the own mage** only: a copy of the confirmed arena run ahead with unconfirmed inputs | Instant movement; everything else stays exactly as the server has it |
| Rejoin | Replay the server's **input log** | Works from any point of the match with no state snapshots |
| Online screens | The **Lore Online add-on's panel**, restyled | One copy of sign-in, rooms, fixed messages, Report and profile for both games |

## Milestones (repo `docs/roadmap.md`, updated 2026-11-17)
- **1.75** couch Battle (0.6.0)
- **2a** online foundation + co-op: headless Godot server, prediction, sign-in, invite-code rooms,
  managed hosting, reconnects, shared lives, co-op leaderboards, second hero model, beta
- **2b** online 1v1: best of three, 3-min rounds, sudden death, skeletons on/off
- **3** four players online (battle)
- **4** Steam
- Later: public rooms and quick match, couch pair online, "A pinch of RPG", more power-ups, curse

## Consequences
- One rule set for co-op on couch and online.
- The shared room service must start Godot game servers on a managed host and collect results —
  the first real requirement for the [[multiplayer-engine]].
- Lore Bomber is the **first game online** ([[multiplayer-engine-design]]).
