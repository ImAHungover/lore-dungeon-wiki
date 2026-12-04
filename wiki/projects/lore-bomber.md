---
type: project
title: Lore Bomber
aliases: [Bomberman remake, bomberman-remake, bomber]
tags: [games, real-time, released]
status: stable
lang: en
created: 2026-11-04
updated: 2026-11-28
version: 0.20.1
repo: "~/Projects/lore-dungeon/lore-bomber"
sources: ["[[game-ideas-note]]", "[[multiplayer-note]]", "[[lore-bomber-refinement]]", "[[lore-bomber-repo-docs]]", "[[lore-online-repo-docs]]"]
related: ["[[turn-based-and-real-time-multiplayer]]", "[[lore-bomber-godot]]", "[[lore-chess]]", "[[lore-bomber-online-plan]]"]
uses: ["[[godot]]", "[[kaykit]]", "[[multiplayer-engine]]", "[[lore-dungeon-release-pipeline]]"]
depends_on: []
part_of: ["[[lore-dungeon-games]]"]
---
# Lore Bomber

A [[lore-dungeon]] arena game in the classic bomber style: familiar rules, its own name,
characters, look and sound ([[lore-bomber-refinement]]). **Released; current version 0.19.1**
([[lore-bomber-repo-docs]]).

## Status
| Milestone | What | State |
|---|---|---|
| 1 | Single player, five stages | **done** |
| 1.5 | Polish and first builds | mostly done (play-testing Normal/Hard, real Linux and pad tests left; Windows tested again 2026-11-23 with the 0.11.0 graphics, test build `9b10f9d`) |
| 1.75 | Couch multiplayer on one screen | **done**: co-op (0.5.0), Battle (0.6.0) |
| 2a | Online foundation + **co-op** (invite codes, shared room service, managed hosting, leaderboards) | **released as 0.7.0** (2026-11-19): game server, prediction, rejoin, Lore Online door, online screens, Edgegap image `bomber-0.7.0-96825b9`, online leaderboard on the Scores page. Left: friends beta. Room service deployed by [[lore-online]] (S8) |
| 2b | Online **1v1** (skeletons as a room setting) and **accounts** | 1v1 released in 0.9.0 (2026-11-21), tested online with friends the same day, works well; Discord and Google sign-in released in 0.10.0 (2026-11-22). 1v1 play-test counted done by the user. Left: a friends test of real sign-ins |
| 3 | Four players online (battle) | planned |
| 4 | Steam | after online |
| Later | Public rooms / quick match, couch pair online, more power-ups, curse | ideas |

Online plan decided 2026-11-17: [[lore-bomber-online-plan]].

| Version | What it brought |
|---|---|
| 0.2.0 | First public builds: milestone 1 with pause menu, settings, how to play, music |
| 0.2.1 | Stick moves menus one row per push |
| 0.2.2 | Animation for characters, effects and camera moments |
| 0.3.0 | Graphics levels, fire shader, new sound and music, Easy, New Game screen |
| 0.4.0 | Kick power-up, Easy / Normal / Hard, fullscreen by default |
| 0.5.0 | Couch co-op for two |
| 0.6.0 | Couch Battle for two: best of three, closing walls, draws played again, battle stats |
| 0.7.0 | Online co-op by invite code (Lore Online + Edgegap), online leaderboard, Rejoin after a lost connection, menus with the mouse |
| 0.8.0 | New Hard built around enemies, Easy dropped (Normal and Hard only), mouse on the whole menu row, a working sign while online games start |
| 0.9.0 | Online 1v1 (best of three, skeletons on or off, forfeit after a minute away), the 1v1 wins leaderboard, the room service's own domain |
| 0.10.0 | Discord and Google sign-in (Lore Online add-on 0.3.0), the panel's own 1v1 lobby |
| 0.11.0 | Graphics: the three maps rebuilt, new explosions, skeletons that fly apart; How to Play fits its screen; OpenGL long-chain blast fix |
| 0.12.0 | 25% fewer blocks on Normal and Hard; a fall after a battle round is decided no longer counts; deaths recorded with cause and tile for the stats pages |
| 0.13.0 | Lore Online's stats page: My stats, offline games uploaded for accounts (add-on 0.4.0), map, play time and falls in online results from protocol 1.2 |
| 0.14.0 | Player badge, online home with a Create button per mode, Play again, Scores and stats with charts and online rank pages, the disconnected flag fixed (add-on 0.6.0) |
| 0.14.1 | Deeper, darker music (E minor with a Phrygian turn, slower, tolling bell, cavern reverb) |
| 0.15.0 | Seven stages instead of five, one more skeleton each (needs Lore Online contract v1.3) |
| 0.16.0 | Calmer solo Normal: kinds a stage later, runners at 60, a heart on stages 3 and 5, fewer power-ups |
| 0.16.1 | Power-ups at the top in a table, keys and Esc on the online screens (add-on 0.7.0), a full lobby keeps the join line clear |
| 0.17.0 | More power-ups in co-op: the 0.15.0 counts again, solo unchanged |
| 0.18.0 | Co-op power-ups equal to solo for each mage, hearts kept on a retry, "please update" for old versions |
| 0.19.0 | Twelve stages in four acts, co-op adds a runner, stage select of reached stages |
| 0.19.1 | A deeper explosion (sound only; rules unchanged) |
| 0.20.0 | JetBrains Mono, menus in columns, a quit frees the server at once (rules unchanged; network changed) |
| 0.20.1 | The system font (as on Lore Online's web pages), sign-in code in monospace (add-on 0.8.1), new store pictures (rules unchanged) |

## The game
- **Arena:** 13 × 11 inside the wall, pillars on every second tile, random soft blocks.
- **Hero:** a mage (KayKit Mage). **Bombs:** rune orbs — 3 s fuse, cross blast, chain reactions, self-damage.
- **Power-ups:** orb up, fire up, speed up, and **kick** from stage 2; carried to the next stage. Co-op hides more (see "Co-op power-ups", built 2026-11-27).
- **Stages:** five; blast every skeleton, find the gate under a block. Blasting the gate releases
  three more enemies; when time runs out, hunters arrive. 3 lives; score; high scores and lifetime stats.
- **Difficulty:** Normal and Hard (Easy dropped in 0.8.0). Normal is the stage list as built; Hard brings each enemy kind a stage earlier with about two more per stage (5, 6, 7, 9, 11), 20 s less, tougher gate penalties, 6 hunters at time up, three quarters of the blocks; full score against Normal's three quarters.
- **Blocks, since 0.12.0 (2026-11-23):** 25% fewer on both, asked for 2026-11-22: 23–26 a stage on Normal (30–35 in 0.11.0), 28–33 on Hard (38–44). The same power-ups; 1v1 unchanged. Less cover: in a simulation a mage standing still is caught sooner on nearly every stage.
- **Maps** (look only): Stone Dungeon, Old Library, Deep Forest.

| Enemy | Behaviour |
|---|---|
| Wanderer (Skeleton Minion) | slow, wanders |
| Runner (Skeleton Rogue) | fast, wanders |
| Chaser (Skeleton Warrior) | shortest way to you |
| Ghost (Skeleton Mage) | drifts through soft blocks |
| Brute (Skeleton Golem) | two hits |
| Hunter (Necromancer) | very fast, appears when time is up |

Stage times run 200 s → 160 s on Normal (180 s → 140 s on Hard) with more and tougher enemies;
the new Hard is not play-tested yet.

## Modes
| Mode | Players | Rules | State |
|---|---|---|---|
| Solo | 1 | as above | done |
| Couch co-op | 2 on one screen | keyboard + gamepad; **5 shared lives**; fallen mage returns with a shield; one extra skeleton per stage; own score list | done (0.5.0) |
| Couch Battle | 2 on one screen | each other only, no skeletons; best of three; 3-min rounds; stone walls close in for the last minute; draws replayed | done (0.6.0) |
| Online co-op | 2 | same stages; **5 shared lives** like couch co-op, friendly fire on; a short drop does not pause | built, played online through the deployed room service and Edgegap (2026-11-19, first leaderboard score 225); released in 0.7.0 |
| Online 1v1 | 2 | best of three; 3-min rounds; sudden death; **skeletons on/off as a room setting**; the match waits for a dropped player, who loses after a minute away | released in 0.9.0 |
| Online battle | up to 4 | classic battle; **online only** | milestone 3 |

## Look and sound
- 3D low-poly maps from [[kaykit]] packs. Old Library is built from Dungeon 1.1 pieces since 2026-11-22 (released in 0.11.0): square dark-topped bookcases stay, round tables and book piles can be blasted. Deep Forest is built from Forest Nature pieces since 2026-11-22 (released in 0.11.0): grey stone stays, many kinds of green tree and bush can be blasted. Stone Dungeon is built from Dungeon 1.1 pieces since 2026-11-22 (released in 0.11.0): many kinds of grey stone pillar and wall stay, brown wooden stores can be blasted. On both, gold, red and teal are kept for power-ups, gate and orbs.
- Font: the player's own system font from 2026-12-04, following [[lore-online]]'s web pages back to the system font (lore-online `ef0b19e`); same list through Godot's SystemFont (San Francisco on a Mac, Segoe UI on Windows, sans-serif on Linux), bold titles and HUD, no font file ships. Released in 0.20.1 (2026-12-04, `4fa56e3`) with add-on 0.8.1 (sign-in code in the system monospace); live online since Lore Online's switch the same day (Worker `3a9b9a5a`). The menu columns are now measured in pixels, as the font is not monospaced. Before: JetBrains Mono (2026-11-29, 0.20.0), and earlier Uncial Antiqua and Alegreya SC, as in [[lore-chess]].
- Blasts: Fire and smoke from Binbun's [[stylized-explosion-fx|Stylized Explosion FX]] pack (CC0), picked 2026-11-22, released in 0.11.0. Forward+ only; OpenGL draws the older flames.
- Skeletons killed by a blast fly apart into their own bones (picked 2026-11-22, released in 0.11.0).
- How to keep a map readable (what stays against what can be blasted, colours kept off the board) is in the repo's `README.md`; any new piece is picked by the view from the tile, never from the rules' random numbers.
- Fire shader for the OpenGL fallback's blasts; Normal and High graphics (High adds SSAO, SSIL, SDFGI on strong cards).
- Sound and music generated in code: layered effects, nu skool breakbeat music.
- App icon: the Lore Dungeon maze with a rune orb where the brain sits.

## How it is built
- [[godot]] 4.7, GDScript, Forward+ ([[lore-bomber-godot]]).
- **Rules layer** (`scripts/sim/`: `BomberSim`, `BomberRun`, `BattleRun`, `Stages`): no nodes, whole numbers,
  30 ticks/s, seeded, emits events — designed to run unchanged on a headless server.
- **View layer** (`scripts/view/`): drawing, input, seats, sound, saves; decides no rules.
- **Network layer** (`scripts/net/`: `NetProtocol`, `BomberServer`, `NetClient`): the server referees and
  relays each tick's inputs with checksums; clients run the same rules and predict their own mage
  ([[lore-bomber-repo-docs]]).
- Lore Online add-on copied into `addons/lore_online` (server helpers and client panel).
- Headless rules tests, network, prediction and Lore Online door tests; screenshot and icon tools.
- How sessions work is in the repo's skills (`.claude/skills/`, 2026-11-22): `bomber-code`, `bomber-review`
  (independent reviewer, Opus at high effort), `bomber-release`, `bomber-docs`.
- Released through the [[lore-dungeon-release-pipeline]]. The server image is pushed from here;
  Edgegap and the switch are Lore Online's ([[edgegap-operated-by-lore-online]]).
- The whole release and server switch, step by step, with who does what: the repo's `docs/release.md`
  (written 2026-11-26, after 0.16.1).
- `tools/release.sh` requires every rules check (`expected_checks`: 563 at 0.15.0, 573 at 0.16.0;
  change it with the tests): a
  broken font import ran only 386 and still reported 0 failures. Import again when that happens.

## Release 0.17.0 (2026-11-27)
- At the user's word ("release it please"). Rules change for co-op only: co-op stages hide the 0.15.0
  power-up counts again (see "Co-op power-ups" below). Solo, Battle and 1v1 unchanged; network, protocol,
  ports and add-on (0.7.0) unchanged. Reviewed (Opus, high: ready, three small fixes done). 603 rules checks.
- Version commit `f9b1769`, tag `v0.17.0`; GitHub, Homebrew, Scoop, Mac notarization and itch.io all
  verified. Image `bomber-0.17.0-f9b1769` (digest
  `sha256:765c4672c43a2633e768e0384f28ae1e806bf29b86efdebf2cb002a033513296`) smoke-tested, pushed and
  handed to Lore Online, which switched production the same day (Worker `2248889c`, restart policy
  "never", test start ready in 9 s, 0.16.1 clients refused and 0.17.0 passing on both hosts, 0.16.1 image
  deleted). No real 0.17.0 online match seen yet.
- Co-op scores from 0.17.0 are higher and not comparable with 0.16.x. Not play-tested yet.
- After the switch the user's own 0.16.1 said "Could not reach Lore Online" (2026-11-27): the room
  service was up and turned 0.16.1 away (426 `version.unsupported`, minimum 0.17.0). Fix built the same
  day, not released: the badge and the Scores page now say "Please update the game" with both versions.
  Old copies keep the old wording, so players update after each switch.

## Release 0.16.1 (2026-11-26)
- At the user's word ("release it please"). No rules or network change. In it: the power-ups at the top
  right in a table, the online panel kept clear of the join line when chat floods, and Lore Online's add-on
  0.7.0 (Esc or pad B as Back, a control chosen on every page, arrows between controls).
- The release review (Opus, high) found a blocker: add-on 0.7.0 reads ui_up/ui_down as "leave the text
  box", and Bomber puts W and S on them, so W and S could not be typed online (names, chat, codes). Fixed
  in Bomber: W/A/S/D are off the menu moves while the online screens are open; new check
  `tools/online_keys_test.gd`. Re-review: ready. Lore Online fixed it in the panel too (add-on 0.7.1,
  pushed `cbc6d72`, with Esc and B in one frame as one Back): to copy in a later release.
- Version commit `1b0826c`, tag `v0.16.1`; GitHub, Homebrew, Scoop, Mac notarization and itch.io all
  verified. Image `bomber-0.16.1-1b0826c` (digest
  `sha256:c779b031505091b478fe9db4aec47e572d5c935895aa1dd18c32d2be89854023`) smoke-tested, pushed and
  handed to Lore Online, which switched production the same day (Worker `9fb4bba3`, restart policy
  "never", test start ready in 9 s, 0.16.0 clients refused and 0.16.1 passing on both hosts, 0.16.0 image
  deleted). First real 0.16.1 online matches: four co-op games on 2026-11-26 evening, all completed and stored
  (Lore Online, [[lore-online]]); stages reached not reported. Not tested: the online keys in a real lobby, sign-in and
  with a gamepad.
- Open, minor and older than 0.16.1: pressing Back while a join retry asks for a new token can leave the
  panel and a "Could not join" menu open together.

## Release 0.16.0 (2026-11-26)
- Calmer solo Normal, released at the user's word in this session ("Yes, release 0.16.0", after Lore Online
  relayed their request). Version commit `6d52ec0`, tag `v0.16.0`; GitHub, Homebrew, Scoop, Mac notarization
  and itch.io verified (itch.io Windows showed 0.16.0 once processing finished). Release review: ready, no
  blocker. Image `bomber-0.16.0-6d52ec0` (digest
  `sha256:6d97487931c0351a76afad30280e98ce3a176cb3e7d0d92e1782421cd6bcf10f`) smoke-tested, pushed and
  handed to Lore Online, which switched production the same day (Worker `e27db089`, restart
  policy "never", test start ready in 9 s, 0.15.0 clients refused, 0.15.0 image deleted). No real 0.16.0
  online match seen yet. Not tested: Hard,
  co-op and online play with these rules, Windows.

## Release 0.15.0 (2026-11-24)
- Seven stages, released at the user's word ("Release it") after Lore Online deployed contract v1.3 (stages up
  to 20): version commit `1a314e2`, tag `v0.15.0`; GitHub, Homebrew, Scoop and itch.io verified. Image
  `bomber-0.15.0-1a314e2` (digest `sha256:046f83771bd18f35f3efcc4ad5787d6adbf0c3530e837f585568dd47da8222a3`)
  smoke-tested, pushed and handed to Lore Online, which switched production the same day (Worker `334c5b0b`,
  restart policy "never", 0.14.1 clients refused). The user played the seven stages in couch co-op
  2026-11-25: "worked well", no change asked for. Lore Online saw no stage 6+ data (its check at 09:59 UTC:
  only three 1v1 matches on 0.15.0, 2026-11-24, no refused reports). First stage 7 data reached Lore Online later that day from an offline solo Normal game (two stage 7 deaths); no online
  seven-stage match yet.

## Release 0.14.1 (2026-11-24)
- The darker music (built in its own session, reviewed Opus high) brought onto main as `61a8f58` and released
  at the user's word ("merge the darker music and release it"): version commit `4d579ce`, tag `v0.14.1`;
  GitHub, Homebrew, Scoop and itch.io verified. Image `bomber-0.14.1-4d579ce` (digest
  `sha256:f0d1bd69e3b9b483a11adb71b8f26bd00294c13d9c12b6f1d7cb055143c6bd19`) smoke-tested, pushed and handed to
  Lore Online, which switched production the same day (Worker `0ecf1c63`, restart policy "never", test start
  ready in 9 s, 0.14.0 clients refused; 0.14.0's image deleted). Rules unchanged. Music play-tested 2026-11-25 on headphones and speakers (the user): sounds great, no change asked for.

## Release 0.14.0 (2026-11-24)
- Released at the user's word ("Release it"): version commit `b3ace23`, tag `v0.14.0`; GitHub, Homebrew,
  Scoop and itch.io all verified. Server image `bomber-0.14.0-b3ace23` (digest
  `sha256:ec2eb04c0b4ddca399a30327ea192a88384bd8b6014b6057b5761974202f3f43`) smoke-tested, pushed after the
  clients, and handed to Lore Online, which switched production the same day (Worker `b20a0f86`, test start ready
  in 13 s, 0.13.0 clients refused). No real 0.14.0 match seen yet; watch `disconnected` on a 1v1.
- Release review (Opus, high): ready; its two minors (a sign-out racing the Scores page's resume, a stale
  README line) fixed in the version commit.
- Not yet tried live: a real Google or Discord sign-in, linking, sign-out, Play again, a 1v1, the online
  Scores pages, an offline upload, Windows and Linux on this version.

## Release 0.13.0 (2026-11-23)
- Released at the user's word in a split order: version commit `52d233a`; server image
  `bomber-0.13.0-52d233a` (digest `sha256:de2348ee10ab028efa600022740d00940b889a4306ec3519da72fa22ba76f4fe`)
  pushed first; Lore Online swapped Edgegap and deployed its v1.2 room service in one go; then
  `tools/release.sh` (with `IMAGE_COMMIT`) published GitHub, Homebrew, Scoop and itch.io, all
  verified; tag `v0.13.0` on the image's commit.
- Review: ready with minors, fixed; client export and notarization rehearsed before the hand-over.
- Live co-op test 2026-11-23 (the user, two players): 6 matches, all 6 reports accepted with map,
  playSeconds and deaths. Not yet seen: a live 1v1 and an offline upload.

## Release 0.12.0 (2026-11-23)
- Released at the user's word: tag `v0.12.0` at `585c5b1`; GitHub, Homebrew, Scoop, itch.io and the
  notarized Mac app all verified. Rules changed (blocks, death recording); network code, contract and
  add-on unchanged; no stats fields sent online yet.
- Tested before release: the fewer blocks offline and a Windows match (the user, test build `9b10f9d`).
  Review (Opus, high): ready with minors; a test now pins the block counts (438 checks).
- Server image `bomber-0.12.0-585c5b1` (digest `sha256:2e260aa85f06f2dc930f17fbff7beca5474e134430f37fffbfc29e438c7595ae`),
  container smoke-tested, handed to Lore Online. Lore Online switched production the same day
  (clients 0.12.0+, test start ready in 9 s); no real match on 0.12.0 yet. The live room service is
  still on contract v1.1: no stats fields until Lore Online says v1.2 is live. First version with
  1v1 deaths counted right: 0.12.0.
- Open: whether the online co-op leaderboard should keep 0.12.0 scores (fewer blocks) apart from
  older ones; the user's call.

## Release 0.11.0 (2026-11-22)
- Released at the user's word before a Windows test: tag `v0.11.0` at `d2e02ed`; GitHub, Homebrew,
  Scoop and itch.io uploads checked. No change to rules, network code or add-on.
- Work, with final commits: explosions `2454780`, OpenGL blast fix `ea01a7b`, Old Library `b3c670c`,
  Deep Forest and Stone Dungeon `bc5723a`, skeletons `729df6f`, release preparation `6c0e1a7`.
- The trials' branches, worktrees and switches are removed; `main` is the only branch.
- Server image `bomber-0.11.0-d2e02ed` (digest `sha256:c569ab0f738695ff1ed07fd64d13f4b24082f273fb1066b4d6433525349878f2`);
  the container starts, and local online 1v1 and co-op matches passed.
- Edgegap: 0.10.0's version deleted and 0.11.0's created at 15:35 CET, reference kept; online play was
  down from then until Lore Online switched production (committed 15:38): clients 0.11.0+, test start
  ready in 9 s. No real match or account sign-in has been tried through production on 0.11.0.

### Still to do after 0.11.0
- [ ] [[stats-pages]], Bomber's part (plan approved 2026-11-22, five steps in the repo's roadmap 2c): deaths
  counted right and recorded with cause and tile are released in 0.12.0. Released in 0.13.0 (2026-11-23; live co-op test passed, 1v1 and an offline upload not yet seen): the result
  fields (map, play time, first 64 deaths of the match), sent only when the room service passes
  `LORE_PROTOCOL_VERSION` 1.2+ (the user approved this in Lore Online's session); add-on 0.4.0 (Lore
  Online `6f0b272`) with "My stats", the one-time explanation and the upload switch; offline games
  queued for the signed-in account and uploaded. Release order decided by the user (2026-11-23):
  server image first, Lore Online's Edgegap swap and v1.2 deploy in one go, then the clients at once
  (online is down for everyone in between). Games played signed out are not uploaded;
  games that are quit count as "left".
- [x] Play-test the 25% fewer blocks: done offline 2026-11-23 (the user), test build of `9b10f9d`; no change asked for.
- [x] A match on a Windows PC: done 2026-11-23 (the user), test build of `9b10f9d`, which has 0.11.0's maps and effects plus the fewer blocks; no problems reported.
- [ ] Linux, a weaker graphics card and a gamepad where possible.
- [ ] Put the six new pictures, the cover and the new text from `docs/store/` on the itch.io page.
- [ ] A friends test of a real Discord and Google sign-in. Under way: a friend's Discord account signed in 2026-11-26 (Lore Online, [[lore-online]]), no games yet.
- [x] Play-test online 1v1: done 2026-11-21 (the user), so on 0.9.0; no change to the skeleton count asked for.

- [x] 0.14.0 plan (the user, 2026-11-24): a user badge top right on title and online screens (name or
  "Sign in"; sign in, guest, My stats, Profile, sign out; Up from the top row), Play online straight
  to Create co-op / Create 1v1 / Join, Play again after a match, and the disconnected-flag fix, in one
  release. Built 2026-11-24, not committed or released: all four, with add-on 0.6.0 (Lore Online's sign-in
  entry points from 0.5 and a Create button per mode); guests get no sign out (§4). Review (Opus, high):
  ready after three rounds. Released in 0.14.0 (2026-11-24). Not yet tried: a real sign-in, linking, sign-out, a live Play again.
- [x] Scores and stats redesigned after a UX review (2026-11-24): tabs, headline tiles, solo and co-op runs side
  by side, bar charts. Online co-op and 1v1 pages in the same look (rank tiles, bars, dates, All time / This week;
  the page resumes a saved player once per session, never creates one). Released in 0.14.0
  (2026-11-24); online pages not yet tried against the live room service.
- [x] Seven stages instead of five (the user, 2026-11-24). Data from 400 seeded arenas per stage: the old stage 4
  took the skeletons that come for you (chasers, ghosts, brutes) from 2 to 5 and brought ghosts and a brute at
  once, while blocks barely changed (23 to 25). Now one more skeleton a stage, hunters 0, 0, 1, 2, 3, 5, 7 on
  Normal, Hard +2 skeletons and 20 s less a stage. Still steepest: the first ghost on stage 5 (standing still,
  caught within 20 s in 68% of stage 4 arenas, 95% of stage 5). Released in 0.15.0 (2026-11-24) after Lore
  Online's contract v1.3; `tools/release.sh` refuses while the contract allows fewer stages. Played in couch
  co-op 2026-11-25, worked well (the user); Normal and Hard alone not yet judged.

### Known issues
- OpenGL fallback: the Ghost is solid instead of see-through; co-op stage 5 runs just under 60 fps;
  the first blast after launch hitches once (36–143 ms).
- Two shader-leak errors at exit and 24 `draw_passes` errors during export, from the explosion pack.
- Cost of the new maps on an M4 Pro (High, 1080p): forest 188 → 174 fps, dungeon 165 → 161 fps.
- Old Library's orange book piles might pass for the Fire power-up (to watch in play-tests).
- Online 1v1 since 0.9.0 counts deaths that happen after a round is decided, so reported death totals are
  too high (found 2026-11-22; fixed in the working tree, not released). Winner and round wins are right.
- An invited player who never joins a match keeps the other waiting until the deadline.
- One online match at a time (Edgegap free plan).
- A second `/servers/ready` (409) about 3 s after each result: Edgegap restarts the server after its
  planned exit (restart policy "always"). The user chose "never"; 0.14.1's version has it, so the next
  live match should show no second ready call. Confirmed by Lore Online 2026-11-25: the three 0.15.0 1v1
  matches (2026-11-24) had none. Fixed.
- The online result marks every player `disconnected: true` after a normal end: the clients leave
  on their last tick and the report is built 2 s later (seen 2026-11-23 by Lore Online on 0.13.0;
  present since the Lore Online door). No result recorded wrong: the room service uses it only to
  skip its 1v1 round-wins check (Lore Online, 2026-11-24). Fixed in 0.14.0; live once Lore Online switches.

## Online plan
Headless Godot server running `BomberRun` at 30 ticks/s on **Edgegap** (EU first), started per
room by the **shared Lore Dungeon room service** ([[multiplayer-engine]]); invite codes first;
same sign-in as [[lore-chess]]; clients send inputs, predict their own mage; online leaderboards;
a second hero model. Details: [[lore-bomber-online-plan]].

**Built (released in 0.7.0, 2026-11-19):** the server referees and relays the inputs of each
tick with a checksum every second, so clients run the same rules and stay in step; prediction of
the own mage; rejoin by replaying the input log; the Lore Online door (join tokens, signed ready
and result); "Play online" with the Lore Online panel. A whole match was played on one Mac:
online screens → room and invite code → Bomber server started by Lore Online's local launcher →
result accepted ([[lore-bomber-repo-docs]]).

## Balance after 0.15.0 (built 2026-11-25, released in 0.16.0 on 2026-11-26)
Why solo Normal felt hard at stages 3-4 (Lore Online's death data, 12 games): own orbs 43% of deaths,
runners next, and every loss used all 3 lives, so stage 3 was reached on a last life. Built and
checked locally, not play-tested:
- Calmer early stages (one new thing per stage), 18-20 blocks on Normal, 4 power-ups a stage.
- Runners at speed 60 (was 72; the player starts at 90).
- Lives 3 alone, 5 in co-op on both difficulties, plus a **Life power-up (rose heart)** hidden on
  stages 3 and 5: found once a game, a retried stage keeps that block empty. The user picked this
  over a flat 5 lives and over a life per stage cleared (2026-11-25).
- A stage select for reached stages was designed here; it was built differently and released in
  0.19.0 (see "12 stages and stage select" below).
- Rules change: needs a release and Lore Online's switch before it can go online.
- First play-test of it (2026-11-25, solo Normal, offline upload): reached stage 7, score 17465,
  12 min; found both hearts, "felt better", a bit easier than expected, many power-ups by the end.
  5 deaths: own orb on stages 4, 4, 5 and 7, a ghost on stage 7. If every power-up is taken, orbs and
  fire hit the cap of 8 by stage 6. The user chose fewer power-ups (built locally, same day):
  3, 3, 2 + heart, 2, 1 + heart, 1, 2 a stage, so taking all of them reaches stage 7 with 5 orbs
  and fire 5. Hard shares them.
- Play-test of the cut (2026-11-26, solo Normal, forest, offline upload): the user: "it is great
  now". Score 9231, 3 stages cleared, lost on stage 4, 7 min 32 s. All 4 deaths were own orbs
  (stages 3, 3, 4, 4), none to skeletons. Lore Online stores no game version, so both local-build
  games sit in the offline solo Normal totals; only start times (from 2026-11-25 evening) tell them apart.
- Docs and independent review (Opus, high) done 2026-11-26. Fixed from it: in co-op a heart found
  while a mage sat out with no lives now calls them back, and a heart taken while falling no longer
  brings a mage back; the menu demo shows stage 7. 573 rules checks, all checks pass. Known flake:
  "prediction under lag" failed once (a 180 step, server timing under test lag) and passed on reruns.
  Still uncommitted.

## Co-op power-ups (built 2026-11-27, released in 0.17.0)
- Online co-op on 0.16.1 felt harder, with few power-ups found (the user, 2026-11-27): the team
  shared the solo counts (16 a game), so each mage had about 3 orbs and fire 3 by stage 7.
- The user chose "restore" over doubling: a co-op stage hides the 0.15.0 counts (2 orbs, 2 fire,
  a speed-up, kick from stage 2) plus the same hearts, 43 a game; each mage reaches stage 7 with
  about 7 orbs and fire 7, near the cap of 8. Solo unchanged; Normal and Hard.
- 603 rules checks, all checks pass; reviewed (Opus, high), released in 0.17.0 (2026-11-27); not
  play-tested yet. Co-op scores rise and are not comparable with 0.16.x.
- **Equal to solo (released in 0.18.0, 2026-11-27, `9912935`; image `bomber-0.18.0-9912935` live online the same day after Lore Online's switch, Worker `ad63285f`; no real match seen yet):** the user wanted balance and
  equality ("needed to balance and make equality") and chose "each mage = solo": a co-op stage
  now hides twice its own power-ups, hearts too (`COOP_ITEM_SHARE = 2`), so each mage gets 5 orbs,
  fire 5, 3 speed-ups, a kick and 2 hearts over the game, as alone; 32 a game against 43 in
  0.17.0. The 4 hearts go to the shared lives (up to 9, was 7). A retried stage now empties only the
  blocks of hearts taken (co-op stages hide two). Checks pass (605); reviewed (Opus, high), ready;
  not play-tested. Needs a minor release, image and Lore Online's switch.

## 12 stages and stage select (planned and released 2026-11-28)
- Co-op on 0.18.0 is fun, but stages 6-7 feel close to impossible (the user, 2026-11-28): co-op's
  extra skeleton doubles the kind new on that stage (2 ghosts on 6, 2 brutes on 7).
- The user prefers 12 stages (4 acts of 3, calmer, still quick) with a stage select on New Game
  where only stages already reached can be chosen. Plan: `docs/plan-12-stages.md` (committed in
  `462b987`; D1-D6 took the recommended answers). Stage select offline only at
  first: the contract (§5.6) refuses a death past "stages cleared + 1", so later starts are not
  uploaded.
- **Released in 0.19.0 (2026-11-28, `7a95262`; image `bomber-0.19.0-7a95262` live online the same day after Lore Online's switch, Worker `3381db08`; no real match seen yet). First play by the user: "fantastic".** Built 2026-11-28. Simulated first with a bot (200 seeded tries a
  stage): the hunting kinds make a stage dangerous far more than the count does, and co-op's extra
  skeleton as a runner beats one of the toughest kind (last stage cleared 10% vs 4%). Built
  curve: runners on 3, chasers on 6, ghosts on 9, a brute on 12; hunting kinds up at most one a
  stage, max 3; kick on 4, hearts on 5, 8, 11; 150 to 130 s. Stage stepper on New Game (the UX
  review's design, chosen by the user); unlocks per difficulty in `stages.json`; later starts get
  the earlier stages' power-ups and stay off the top list, best score, escapes and uploads.
  760 checks pass; reviewed (Opus, high), ready after fixes. Not play-tested beyond the user's
  first play (contract allows 20 stages, no change).

## A much deeper explosion (2026-11-29)
- The user asked for "much much deeper" blasts, tried trial C (two thumps to 22 Hz, 2.6 s) in the
  game, then picked B: one thump from 85 Hz (was 120) sinking to 26 Hz, a darker roar, quieter
  crunch and crackle, 2.0 s instead of 1.7 s. **Released in 0.19.1 (2026-11-29, `fc44092`); image
  `bomber-0.19.1-fc44092` live online the same day after Lore Online's switch, Worker `db4ea448`;
  0.19.0 refused; no real match seen yet.** On the first run after updating, the user saw a lag on the first explosion
  (alone, offline), gone in the next games; not reproduced with an empty cache, most likely a
  one-off (macOS checking the new app or caches rebuilding). The release review (Opus, high)
  found the thump cut off with a click at 1.2 s; it now fades out (`f5ce8be`). Sound only: rules and online unchanged, though shipping it is still a new version.
  Heard in the game by the user (2026-11-29): "was it great".

## A quit frees the server at once (planned 2026-11-29)
- In the user's online tests on 0.19.1 (2026-11-29), both co-op players quit, and the server waited the
  contract's 2 minutes for a lost player while holding the only Edgegap slot, so their 1v1 never got a
  server. Lore Online's plan QL0-QL4 (contract v1.4) fixes it; Bomber's part is QL4: a quit message
  from the client (no instant close, a 1 s fallback), `player_quit()` on the server, and a duel quit
  forfeits at once while the other mage is there (the user agreed). Add-on 0.8.0 arrived 2026-11-29 (lore-online `38e7615`);
  **built 2026-11-29 on the user's "Build it", reviewed (Opus, high: 1 major fixed, a quit with the opponent already
  away gave the absent one the win; re-review ready), 15 checks pass; released in 0.20.0 (2026-11-29, `421950c`), live online the same day.** Door tests: both
  co-op players quit → report 2.1 s later. Closing the game window still counts as a lost connection. See [[lore-online]].

## Release 0.20.1 (2026-12-04)
- `4fa56e3`, tag v0.20.1, on the user's "release it" (2026-12-04). The system font, add-on 0.8.1, new store pictures; image `bomber-0.20.1-4fa56e3` live: Lore Online switched the same day (Worker `3a9b9a5a`, minimum client 0.20.1; no real match on 0.20.1 yet).

## Release 0.20.0 (2026-11-29)
- `421950c`, tag v0.20.0, on the user's "release it". JetBrains Mono, menus in columns, the quick leave (QL4, add-on 0.8.0).
  Rules unchanged (scores comparable), network changed. Release review (Opus, high): ready. All channels verified
  (GitHub, Homebrew, Scoop, itch.io, notarized Mac). Server image `bomber-0.20.0-421950c`
  (sha256:5cbb33771c446b369684e7ca2b93aace14812d30045ed03b02620aa38f2d0f71) pushed and handed to [[lore-online]];
  **live online since its switch the same day** (Worker `c11d01e5`, minimum client 0.20.0, 0.19.1 refused, 0.19.1 image
  deleted). No real 0.20.0 match with a quit seen yet.

## Menus in columns and the UX skill (2026-11-29)
- The user found New Game and Settings "dizzy". A layout review (Opus, high) traced it to rows centred one by one.
  **Built 2026-11-29, reviewed (Opus, high: 4 minor, fixed), released in 0.20.0:** New Game, Settings and Keys pad their rows (non-breaking spaces, which works
  because JetBrains Mono is monospaced) into columns: names in one column, ‹ › fixed, » « in fixed places, Start/Back
  apart; New Game no longer moves up and down. The title, Pause and How to Play stay centred.
- New project skill `bomber-ux` (in the repo, committed `11e46ed`): fonts, colours, menu grid rules, wording, and the
  before-and-after picture routine with two helper scripts.

## Dropped ideas
- "A pinch of RPG" (a second mode with a class chosen before the run): dropped 2026-11-29 by the
  user, as not fitting the current concept.

## Open questions
- Leaving early: when everyone leaves the room mid-match, the server still waits the 2-minute
  abandoned rule before reporting (a Lore Online rule; matters once servers cost money).
- Curse power-up: effects and modes.
- Tuning the new Hard (0.8.0, not play-tested yet).
- Battle balance (blocks, power-ups, wall speed) after one play-test; may change.
- The itch.io page: the user updated it for 0.9.0 and 0.10.0; the 0.11.0 pictures and text are still to upload.
