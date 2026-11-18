# Lore Bomber — refinement

Status: **open** (draft, still being refined)
Started: 2026-11-14
Previously called: "Bomberman remake"

## Vision
Lore Bomber is a Lore Dungeon game that **feels like the original Bomberman**: same grid
arena, same bombs-and-blasts rules, same quick rounds. Someone who played the classic should
feel at home within seconds.

It is a clone of the **gameplay**, not of the brand: own name, own characters, own art,
own sounds and music. Never use the name "Bomberman", its characters or its assets
(the name and characters are trademarks/copyright of the original owner; game rules are not).

## Decisions — Q&A 2026-11-14
| Question | Answer |
|---|---|
| Art style | **Decide later** (placeholder shapes in milestone 1) |
| Platform | **Desktop app** |
| Milestone 1 stages | **5 stages** |
| Single-player lives and score | **Lives + score + high-score list** |
| Milestone 1 power-ups | **Bomb up, fire up, speed up** |
| Curse (skull) | **Yes**, in the game (after milestone 1) |
| Co-op lives | **Separate lives** per player |
| Co-op friendly fire | **On** (classic) |
| 1v1 match | **Best of 3** rounds |
| 1v1 round | **3 minutes + sudden death** |
| 4-player battle | **Yes, later** (after milestone 2) |
| Arena theme | **Stone dungeon**: stone pillars, crates and rubble |
| Technology | **Godot** game engine |
| Operating systems | **macOS, Windows, Linux** |
| Stage difficulty | **More enemies, tougher enemy types, shorter timer** per stage |
| Curse modes | No preference yet (classic: battle) |

## Core gameplay (classic rules)
### Arena
- Top-down grid, classic size **13 × 11** tiles inside the outer wall.
- **Hard blocks**: indestructible pillars on every second tile (checkerboard pattern) plus the border.
- **Soft blocks**: destructible, randomly placed; start corners are kept free so players can move.
- Movement in 4 directions, tile-based, smooth between tiles.

### Bombs
- Press a button to drop a bomb on your tile.
- Fuse of about **3 seconds**, then it explodes.
- The blast goes in a **cross** (+ shape), length = fire range.
- Blasts stop at hard blocks; they destroy the first soft block they hit and stop there.
- Blasts **trigger other bombs** (chain reactions).
- You can't walk through bombs (unless you have the matching power-up).
- Blasts kill players and enemies, **including yourself**.

### Power-ups
Hidden under soft blocks, revealed when the block is destroyed. Blasts can destroy power-ups.

| Power-up | Effect | Notes |
|---|---|---|
| Bomb up | +1 bomb at a time | core |
| Fire up | +1 blast range | core |
| Speed up | faster movement | core |
| Kick | kick a bomb so it slides | core |
| Full fire | maximum blast range | rarer |
| Remote | detonate your bombs with a button | rarer |
| Bomb pass / Wall pass | walk through bombs / soft blocks | single-player only? |
| Curse (skull) | random bad effect for a while, passes on by touch | yes (after milestone 1) |

Starting stats: 1 bomb, range 1 (to confirm).
Milestone 1 power-ups: bomb up, fire up, speed up.

## Game modes
### 1. Co-op (2 players) — story / stage mode (milestone 2)
- Two players clear stages together against **AI enemies**.
- Classic stage rule: clear all enemies → the **exit gate** (hidden under a soft block) opens.
- Hitting the exit gate with a blast spawns extra enemies (classic penalty).
- Stage timer (classic: 200 s); when it runs out, extra fast enemies appear.
- **Separate lives** per player; a player out of lives waits for the next stage.
- **Friendly fire on** (classic).

### 2. 1v1 — battle with AI enemies (decided, milestone 2)
- The two players **fight each other and the AI enemies** on the map.
- Win: last player standing. Being killed by an enemy also counts as a loss for that round.
- Match = **best of 3** rounds; round time **3 minutes**.
- **Sudden death on**: near the end of the round timer, hard blocks start filling the arena
  from the outside in (classic battle rule).

### Single-player (milestone 1)
- One player clears stages against AI enemies, with the same stage rules as co-op
  (exit gate, stage timer, lives). Co-op and 1v1 come in milestone 2.

### Later (decided: yes)
- Battle with up to 4 players (classic battle mode), after milestone 2.

## Enemies (own designs, Lore Dungeon theme)
Classic roles to copy, with new looks:
- slow wanderer (easy)
- faster wanderer
- chaser (moves toward the nearest player)
- wall-walker (moves through soft blocks)
- tough one (takes 2 hits)

## Lore Dungeon look and feel
- Theme (decided): **stone dungeon** — hard blocks = stone pillars, soft blocks = crates and rubble.
- Hero: own character (e.g. a small dungeon explorer / apprentice mage).
- Bombs: could be "rune orbs" or potion flasks — must still read instantly as bombs.
- Art style: **decide later**; milestone 1 uses placeholder shapes.
- Sound and music: own, chiptune style.

## Multiplayer and technical notes
- **Real-time** game: runs on the real-time server of the Lore Dungeon multiplayer engine
  (not the turn-based backend used by chess).
- **Server-authoritative**: the server decides bomb timers, blasts and deaths; clients send input.
- Fixed tick rate (e.g. 20–30 ticks/s) with client-side smoothing.
- Rooms: co-op room (2 players), 1v1 room (2 players); public or friends-only, as in the engine rules.
- Room duration and round timers come from the default configuration per game type.
- Milestone 1 needs no server; the game logic should still be written so it can later run
  on the server unchanged (milestone 2).
- Platform (decided): **desktop app** built with **Godot**, for **macOS, Windows and Linux**.
  Controls: keyboard + gamepad.
- Milestone 2 networking: Godot's built-in multiplayer, with a dedicated (headless) Godot
  server as the authoritative real-time server.

## Milestones (decided 2026-11-14)
### Milestone 1 — single-player mode
One player against AI enemies, no networking. Builds the core game and its feel.
1. Godot project; one arena: hard + soft blocks.
2. Movement, bombs, blasts, chain reactions.
3. Power-ups: bomb up, fire up, speed up (more later).
4. AI enemies (start with the slow wanderer, then add more types).
5. Stage rules: exit gate under a soft block, stage timer, lives.
6. **5 stages** that get harder: more enemies, tougher enemy types, shorter timer.
7. Score and a local high-score list.

Done when: a player can play through all 5 stages from start to finish.

### Milestone 2 — 2-player multiplayer
Two players online, on the real-time server of the multiplayer engine.
1. Real-time server, server-authoritative game logic (reuse the milestone 1 rules).
2. Rooms: public or friends-only.
3. **Co-op** (2 players) through the single-player stages.
4. **1v1** battle: players fight each other and the AI enemies; rounds, sudden death.

Done when: two players on different computers can play co-op and 1v1 smoothly.

### Later
- Battle with up to 4 players (decided: yes).
- Curse power-up, more power-ups, enemies and stages.

## Open questions
- Art style (decided to decide later): pixel art or simple vector?
- Hero and enemy names / designs.
- Curse: which effects, and in which modes? (no preference yet; classic is battle only)
- How does the Godot real-time server fit the shared Lore Dungeon room service
  (rooms, access, tournaments)?

## Multiplayer roadmap — Q&A 2026-11-17
| Question | Answer |
|---|---|
| Couch Battle (0.6.0) before online work? | **Yes, Battle first** |
| Which online mode first? | **Co-op first**, then 1v1 |
| Skeletons in online 1v1? | **Room setting**: the room creator chooses |
| Online co-op lives | **Shared, like couch co-op** (5 shared lives, comeback with shield) |
| Rooms and matchmaking | **Shared Lore Dungeon room service with Lore Chess** |
| Finding each other in the first online release | **Invite code only** (friends-only) |
| Sign-in | **Same as Lore Chess** (one Lore Dungeon sign-in, still to be decided) |
| Hosting the Godot game server | **Managed game hosting** (e.g. Fly.io or Edgegap) |
| Steam | **Same as chess: after online play** |
| 4-player battle | **Online only** (no 4-player couch) |
| Couch pair joining online rooms | **Not at first**: one player per computer |
| Online scores and stats | **Online leaderboards** on the server |
