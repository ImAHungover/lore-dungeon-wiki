---
type: log
title: Log
---
# Log

Append-only. Newest at the bottom. Format: `## [YYYY-MM-DD] action | title`

## [2026-11-04] init | Vault created
- Set up `raw/`, `wiki/`, `templates/`, schema (`CLAUDE.md`).
- Seeded pages from the initial design discussion: [[lore-dungeon]], [[markdown-source-html-output]], [[multi-language-approach]], [[llm-wiki-pattern]], [[c4-model]], [[andrej-karpathy]], [[obsidian]], [[pagefind]], [[mermaid]], [[overview]].

## [2026-11-04] ingest | First raw notes (portfolio, Lore Dungeon, games, books) + Resultlab images
- Correction: "Lore Dungeon" is a product brand in the portfolio, not the name of this wiki. The wiki's own page is now [[knowledge-base]]; [[lore-dungeon]] now describes the brand. Links in decisions/concepts/entities, README and the CLAUDE.md title updated.
- Sources created: [[freelancer-portfolio-note]], [[lore-dungeon-note]], [[books-note]], [[multiplayer-note]], [[game-ideas-note]], [[resultlab-logo-concepts]].
- Pages created: [[freelance-portfolio]], [[lore-dungeon-games]], [[multiplayer-engine]], [[lore-chess]], [[lore-bomber]], [[witchcraft-game]], [[lore-dungeon-book-shop]], [[lore-dungeon-toy-shop]], [[resultlab]], [[knowledge-base]].
- Pages updated: [[lore-dungeon]] (rewritten), [[overview]], [[index]].
- Skipped: `raw/lore-dungeon/Toys/Toys.md` (empty).
- Open questions recorded on pages: link `~/Projects/chess` and `~/Projects/resultlab`? Resultlab services and final logo; multiplayer real-time vs turn-based.

## [2026-11-07] ingest | Games in Multiplayer (updated note)
- Source updated: [[multiplayer-note]] (backend engine, rooms by player count, per-game room rules).
- Decision created: [[turn-based-and-real-time-multiplayer]] — shared room service + turn-based backend + real-time server; chess can ship first.
- Pages updated: [[multiplayer-engine]] (modes table, room types, new C4 container diagram), [[lore-chess]], [[lore-bomber]], [[witchcraft-game]], [[lore-dungeon-games]], [[index]].
- Resolved: real-time vs turn-based question (both needed).
- New open questions: chess time limit per game or per move, timeout rule, tournament duration/tie-break, playoff bracket sizes, Bomberman 1v1 with AI enemies.

## [2026-11-07] ingest | Games in Multiplayer (answers)
- Source updated: [[multiplayer-note]].
- Answered: room duration is configurable per game and room type with a default configuration (3 days as the chess starting point); tournaments max 16 players; timeout makes a game invalid or a draw; Bomberman 1v1 = players fight each other and AI enemies.
- Pages updated: [[lore-chess]], [[multiplayer-engine]], [[lore-bomber]].
- Still open: invalid vs draw on timeout, duration per game vs per move, tournament duration (16-player round-robin = 120 games), tie-break, playoff bracket sizes.

## [2026-11-14] ingest | Lore Bomber refinement
- Source created: [[lore-bomber-refinement]].
- Rename: "Bomberman remake" is now **Lore Bomber**; page `bomberman-remake` replaced by [[lore-bomber]] and all links updated (including earlier log entries).
- Decision created: [[lore-bomber-godot]] (Godot desktop app for macOS, Windows, Linux).
- Entity created: [[godot]].
- Pages updated: [[lore-dungeon-games]], [[multiplayer-engine]], [[index]].
- Remaining questions (art style, names, curse, room-service integration) to be refined during development.

## [2026-11-14] lint | Consistency pass after Lore Bomber
- Checked all raw files against source pages: no new raw files since the Lore Bomber ingest.
- Fixed leftover "Bomberman" wording: [[multiplayer-engine]] C4 diagram, [[turn-based-and-real-time-multiplayer]] consequences (now point to [[lore-bomber]] and [[lore-bomber-godot]]).
- Noted: `raw/resultlab/` is an empty folder; `raw/lore-dungeon/Toys/Toys.md` is still empty.

## [2026-11-17] ingest | Delivered games: Lore Chess 1.11.0 and Lore Bomber 0.5.0
- New sources: [[lore-chess-repo-docs]], [[lore-bomber-repo-docs]] (repo docs in `~/Projects/lore-dungeon/`; not in `raw/`).
- Rewritten: [[lore-chess]] (now a released Stockfish chess game with a Steam → online → ranks → tournaments roadmap), [[lore-bomber]] (released; status, versions, modes, enemies, build).
- Updated: [[multiplayer-engine]], [[turn-based-and-real-time-multiplayer]], [[lore-bomber-godot]], [[lore-dungeon-games]], [[lore-dungeon]], [[freelance-portfolio]], [[godot]], [[overview]], [[index]].
- New: [[lore-dungeon-release-pipeline]], [[stockfish]], [[kaykit]], [[itch-io]].
- Contradictions flagged: chess as async multi-day rooms ([[multiplayer-note]]) vs live clocks + Arena tournaments (chess roadmap); couch co-op shared lives vs online co-op separate lives (both kept, different modes); Bomber store text says "chiptune" but sound is breakbeat.
- Open: one shared room service or a server per game (Cloudflare for chess, headless Godot for Bomber).

## [2026-11-17] ingest | Chess note
- Source created: [[chess-note]] (`raw/lore-dungeon/Games/lore-chess/Chess.md`).
- Updated: [[lore-chess]] (local part marked done; online milestone 1 = room with player 2, milestone 2 = tournament/playoff; mapped to repo phases 3 and 5), [[multiplayer-engine]], [[index]].
- Open: playoff (note) vs Arena-first (repo roadmap); whether Steam comes before online; live vs correspondence play still undecided.

## [2026-11-17] decision | Lore Chess online plan
- Raw: answers appended to `raw/lore-dungeon/Games/lore-chess/Chess.md` (at my request) as "Decisions (2026-11-17)".
- Decision created: [[lore-chess-online-plan]] — multiplayer engine before Steam; live games first, slow games maybe later; Arena first, playoff later.
- Contradiction resolved: async multi-day chess rooms vs live clocks → live first; slow-room rules deferred.
- Updated: [[chess-note]], [[lore-chess]], [[multiplayer-engine]], [[lore-dungeon-games]], [[index]].
- New open questions: where online ranks fit; sign-in without Steam. Repo `docs/roadmap.md` still lists Steam as phase 2.

## [2026-11-17] update | Lore Chess repo roadmap
- At my request, `~/Projects/lore-dungeon/chess/docs/roadmap.md` updated to [[lore-chess-online-plan]]: decisions table; phases reordered to 1 local stats, 2 online play (live, sign-in without Steam), 3 Arena tournaments, 4 ranks, 5 Steam launch; Later section for slow games and playoffs; steps table renumbered. Not committed.
- Wiki updated: [[lore-chess]], [[lore-chess-online-plan]].

## [2026-11-17] decision | Lore Bomber multiplayer roadmap
- Q&A recorded in `raw/lore-dungeon/Games/lore-bomber/refinment.md` ("Multiplayer roadmap — Q&A 2026-11-17").
- Decision created: [[lore-bomber-online-plan]].
- Repo updated (not committed): `lore-bomber/docs/roadmap.md` (decisions table; milestones 2a co-op, 2b 1v1, 3 four players online, 4 Steam; Later and open questions) and `docs/architecture.md` (room service and hosting).
- Superseded: online co-op "separate lives" → shared lives; online 1v1 "with skeletons" → room setting; couch seats 3–4 dropped (4 players online only).
- Updated: [[lore-bomber]], [[multiplayer-engine]], [[lore-bomber-refinement]], [[index]].

## [2026-11-17] decision | Multiplayer engine design
- Q&A recorded in `raw/lore-dungeon/Games/Games in Multiplayer.md` ("Multiplayer engine — Q&A 2026-11-17").
- Decision created: [[multiplayer-engine-design]] — Cloudflare room service + D1; Godot game servers on Edgegap for both games (chess reuses GDScript rules); signed join tokens; guest first; shared profile; EU first; free text chat; free tiers; Bomber online first; chess ranks after Arena; Report button.
- Rewritten: [[multiplayer-engine]]. Updated: [[multiplayer-note]], [[turn-based-and-real-time-multiplayer]], [[lore-chess-online-plan]], [[lore-bomber-online-plan]], [[lore-chess]], [[lore-bomber]], [[index]].
- Superseded: chess TypeScript port on Cloudflare Durable Objects. Repo roadmaps not yet updated for this.

## [2026-11-17] update | Repo roadmaps aligned with the engine design
- At my request, updated (not committed): `chess/docs/roadmap.md` (Godot game server on Edgegap instead of TypeScript port; Cloudflare room service; join tokens; guest first; shared profile; invite code first, quick match later; free text chat with safety tools; free tiers; Bomber first; ranks after Arena; steps 3, 4 and 8), `lore-bomber/docs/roadmap.md` (decisions table, milestone 2a tasks, open questions) and `lore-bomber/docs/architecture.md` (Cloudflare + Edgegap, join tokens).
- Wiki: [[lore-chess]], [[multiplayer-engine]], [[multiplayer-engine-design]].

## [2026-11-17] decision | Online delivery plan
- Q&A recorded in `raw/lore-dungeon/Games/Games in Multiplayer.md` ("Online delivery — Q&A 2026-11-17").
- Created: [[lore-online]] — three Claude Code sessions, decisions, and steps 0–4 with actions per session.
- Updated: [[multiplayer-engine]], [[multiplayer-engine-design]], [[multiplayer-note]], [[index]].
- Flagged: fixed messages only until accounts (step 2); no chat age limit — revisit before public rooms.

## [2026-11-18] update | Lore Bomber 0.6.0 released
- Couch Battle shipped in 0.6.0 (best of three, closing stone walls, draws replayed, battle stats); milestone 1.75 done. Released to GitHub, Homebrew, Scoop and itch.io.
- Repo got a `CLAUDE.md` importing the shared wiki ([[index]], [[multiplayer-engine-design]], [[lore-online]], [[lore-bomber]]).
- Updated: [[lore-bomber-repo-docs]] (now v0.6.0), [[lore-bomber]], [[lore-online]] (Bomber step 0: items 1–2 done, 3 open, 4 waits for the contract), [[lore-dungeon-games]], [[lore-dungeon]], [[lore-bomber-godot]], [[overview]], [[index]].
- Still open: milestone 1.5 leftovers were not folded into 0.6.0; itch.io text still says "chiptune".

## [2026-11-18] update | Lore Bomber Windows test, itch.io text
- Windows build tested by me and plays well; Linux and pad tests still open ([[lore-bomber]], [[lore-online]]).
- New itch.io description in the repo's `docs/store/itch-page.md`: breakbeat instead of chiptune, couch co-op and Battle, kick; waiting to be pasted on itch.io.

## [2026-11-18] ingest | Lore Online repo docs
- Read `~/Projects/lore-dungeon/lore-online` (protocol, step-1 plan, free-tier check, ADR 0001, git log to `5f5a58b`).
- Created: [[lore-online-repo-docs]].
- Updated: [[lore-online]] (status section; Step 0 done for Lore Online and me; Bomber item 4 done; Step 1 slices), [[multiplayer-engine]] (being built; free-tier question answered), [[lore-bomber]] (milestone 2a row), [[overview]], [[index]].
- Lore Bomber repo: `CLAUDE.md` now points to the contract; roadmap 2a chat item changed to fixed messages, chat for accounts in 2b (matches [[lore-online]] step 2).

## [2026-11-18] update | Lore Bomber online co-op built; Lore Online S5–S8
- Lore Bomber (not released, commits to `9123639`): game server as referee sending each tick's inputs and a checksum; own-mage prediction; rejoin from the input log; arrow on the own mage's ring; the Lore Online door (join tokens, signed ready and result) with the add-on 0.2.0; "Play online" with the add-on's panel. Played end to end on one Mac against the local room service. Tests: net, prediction, Lore Online door, online screens.
- Decision recorded in [[lore-bomber-online-plan]]: a short drop does **not** pause the match (I chose "keep going"); plus how the netcode is built.
- Lore Online: S5 (leaderboards, reports, Delete my data), S6 (admin, privacy page), S8 (production deploy, cloud e2e) done; Access on `/admin` still a hand step.
- Updated: [[lore-bomber]], [[lore-bomber-repo-docs]], [[lore-bomber-online-plan]], [[lore-online]], [[lore-online-repo-docs]], [[multiplayer-engine]], [[overview]], [[index]].
- Open: the Bomber Edgegap image (the room service still deploys the reference server); the deployed address in the game; leaving early still waits the 2-minute abandoned rule.

## [2026-11-18] ingest | Late repo changes; repair after a write clash
- No new files in `raw/`. Read the three repos' git logs and docs up to `63355e8` (Lore Online) and `c86e24a` (Lore Bomber).
- Mistake: this ingest rewrote [[lore-online-repo-docs]] in full and appended a duplicate update to [[lore-bomber-repo-docs]], over the versions the game sessions had written earlier today. The duplicate was removed. [[lore-online-repo-docs]] now holds this session's version, which covers the repo up to S8 and Access; the earlier session's wording is lost.
- New decision: [[room-service-typescript]] (ADR 0001).
- Updated: [[lore-online]] (Access on `/admin` done; Bomber image pushed), [[lore-bomber]] (image status; stale README and sign-in row flagged), [[multiplayer-engine-design]], [[knowledge-base]] (how sessions share the wiki), [[index]].

## [2026-11-18] update | Version history and rules for several sessions (knowledge session)
- The vault is now a git repository (`main`, first commit `92b2616`), so overwrites can be seen and undone.
- `CLAUDE.md` got a "Several sessions write here" section: re-read before editing, change only the lines needed, never rewrite a whole existing file, `log.md` append-only, name the session in the log, commit after each batch, no destructive git commands.

## [2026-11-19] update | Bomber online co-op played, first leaderboard score (Lore Bomber session)
- Two-window match through the deployed room service and Edgegap: names right (add-on 0.2.1), smooth; left early, so "abandoned" with team score 225, the first `bomber/coop-score` entry.
- Bomber's Scores page now turns (left/right) to an Online Co-op page: the best ten teams from the room service, own team marked; no sign-in needed.
- Bomber roadmap: room service, online co-op and online leaderboards ticked; guests on leaderboards settled by the contract. Left in 2a: 0.7.0 release and friends beta.
- Updated: [[lore-bomber]].

## [2026-11-19] update | Sessions load the wiki rules (knowledge session)
- `CLAUDE.md` of `chess` (`41beaf9`), `lore-bomber` (`a92ce61`) and `lore-online` (`549954e`) now imports `~/Projects/knowledge/CLAUDE.md`, so every session starts with the wiki schema and the several-sessions rules.
- A private GitHub repository for the wiki is planned for later.

## [2026-11-19] update | Bomber 0.7.0 server live, architecture docs (Lore Online session)
- Production switched to Edgegap version `bomber-0.7.0-96825b9` (0.6.0 version deleted; free plan holds two), clients must be Bomber 0.7.0+; test deploy ready in about 7 s (Milan).
- Lore Online repo: new `docs/architecture.md` (Mermaid C4 context, container, component and deployment diagrams; room states; data model) and `docs/operations.md` (deploy, rollback, secrets, switching server versions, incidents).
- Updated: [[lore-online]].

## [2026-11-19] update | Lore Bomber 0.7.0 released (Lore Bomber session)
- 0.7.0 on GitHub, Homebrew, Scoop and itch.io: online co-op by invite code, online leaderboard, Rejoin after a lost connection, menus with the mouse.
- Production room service runs `bomber-0.7.0-96825b9` on Edgegap and turns away clients older than 0.7.0 (set by the Lore Online session).
- Slow next match (about a minute) traced to Edgegap's single free slot; Lore Online's fix (retry every 5 s, stop the old server early) waits for the user's OK.
- Updated: [[lore-bomber]].

## [2026-11-21] update | Lore Bomber 0.8.0 released (Lore Bomber session)
- 0.8.0 on GitHub, Homebrew, Scoop and itch.io: a new Hard built around enemies, Easy dropped, mouse on the whole menu row, a gold working sign while rooms and games start.
- The room offers only Normal and Hard through Lore Online add-on 0.2.2; Lore Online keeps "easy" valid for 0.7.0 clients.
- Server image `bomber-0.8.0-45d1531` pushed; Lore Online switches Edgegap and sets the 0.8.0 minimum after the user's OK. Until then 0.8.0 cannot play online.
- Updated: [[lore-bomber]].

## [2026-11-21] update | Step 1 done, Step 2 plan approved (Lore Online session)
- Friends beta played: three completed matches; the next-match delay (Edgegap's single slot) was fixed. Production moved to Bomber 0.8.0's server (`bomber-0.8.0-45d1531`, clients 0.8.0+). Test players removed.
- Step 2 plan approved: Discord and Google sign-in (Apple dropped, Steam later), own domain loredungeon.com (`online.loredungeon.com`), Bomber online 1v1 with a match-wins leaderboard; room chat moved to Step 4; Edgegap stays free.
- Updated: [[lore-online]].

## [2026-11-21] update | Online 1v1 built (Lore Bomber session)
- Bomber's game server and client play Lore Online duel rooms (contract v1.1): best of three, skeletons on or off, a missing mage pauses the match and forfeits after 60 s; result report per §7.4. Tested end to end against the local room service; 1v1 leaderboard page added. Not released: needs a Bomber release and server image, then Lore Online switches Edgegap.
- Updated: [[lore-bomber]].

## [2026-11-21] update | Step 2: contract v1.1, 1v1 live, own domain (Lore Online session)
- T0 done: privacy policy filled in; inactive players deleted after 24 months, reports after 90 days.
- S1: contract v1.1 approved after an independent review (browser sign-in with a confirm code, duel rules and per-opponent win cap, `easy` removed).
- S2: `bomber/duel` and the `bomber/duel-wins` board live in production; the Edgegap server stays Bomber 0.8.0 until Bomber ships its 1v1 image (S9).
- S3: `loredungeon.com` bought at Cloudflare; room service on `https://online.loredungeon.com` (game servers report there), `/admin` behind Access on both hosts, cloud match green; workers.dev kept for released builds. Next: S4 provider apps.
- Updated: [[lore-online]].

## [2026-11-21] release | Lore Bomber 0.9.0 (Lore Bomber session)
- Online 1v1 (skeletons on or off), the 1v1 leaderboard page, the room service at online.loredungeon.com. Server image `bomber-0.9.0-e3468af` pushed; Lore Online switches Edgegap and the minimum client with the user's OK.
- Updated: [[lore-bomber]].

## [2026-11-21] update | Production on Bomber 0.9.0 with online 1v1 (Lore Online session)
- Edgegap version `bomber-0.8.0-45d1531` replaced by `bomber-0.9.0-e3468af` (co-op and 1v1); `MIN_CLIENT_VERSIONS` bomber 0.9.0. Test start ready in about 8 s.
- Updated: [[lore-online]].

## [2026-11-21] update | Bomber 0.9.0 tested online with friends (Lore Bomber session)
- The user played a real 0.9.0 match in the cloud and reports it works well.
- Updated: [[lore-bomber]].

## [2026-11-22] update | Bomber takes in Lore Online add-on 0.3.0 (Lore Bomber session)
- Account sign-in (Discord, Google) and the panel's 1v1 lobby; Bomber's duel workaround removed. Tests and local co-op and 1v1 matches pass. Not released yet.
- Updated: [[lore-bomber]].

## [2026-11-22] update | Bomber tries seven explosion versions (Lore Bomber session)
- From Binbun's Stylized Explosion FX (CC0), behind `--explosion`; view only, classic stays the default until one is picked. Not released.
- Updated: [[lore-bomber]].

## [2026-11-22] update | Bomber's explosion picked: Fire and smoke (Lore Bomber session)
- Default on Forward+ (2454780); the other trial versions and `--explosion` removed; OpenGL keeps the older flames. Not released.
- Updated: [[lore-bomber]].

## [2026-11-22] update | Bomber's Deep Forest picked: KayKit Forest Nature (Lore Bomber session, Deep Forest)
- Approved by the user after a side-by-side trial; the code-drawn forest is removed (23b43f6 on claude/determined-northcutt-1f06ca). View only. Not merged or released yet.
- Updated: [[lore-bomber]], [[kaykit]].

## [2026-11-22] update | Bomber's KayKit Deep Forest merged (Lore Bomber session, Deep Forest)
- Local main fast-forwarded to 23b43f6 at the user's word; not pushed or released yet.
- Updated: [[lore-bomber]].

## [2026-11-22] update | Bomber's OpenGL blast fix merged (Lore Bomber session)
- ea01a7b on main: the fallback blast no longer overflows in long chains, and the screenshot tool captures a blast again. Not released.

## [2026-11-22] update | Bomber's KayKit Old Library picked (Lore Bomber session, Old Library)
- The user picked the library built from Dungeon 1.1 pieces; the code-drawn one is removed on
  claude/determined-davinci-1ea791 (b3c670c). Not merged, pushed or released.
- Updated: [[lore-bomber]], [[kaykit]].

## [2026-11-22] update | Bomber's KayKit Old Library merged (Lore Bomber session, Old Library)
- Local main fast-forwarded to b3c670c at the user's word; not pushed or released yet.
- Updated: [[lore-bomber]].

## [2026-11-22] update | Bomber's Old Library pushed (Lore Bomber session)
- main b3c670c is on GitHub, at the user's word, after tests on a fresh import. Not released.

## [2026-11-22] update | Bomber's Deep Forest and Stone Dungeon reworked (Lore Bomber session, maps rework)
- Local main fast-forwarded to bc5723a after the user approved the look; not pushed or released yet.
- Updated: [[lore-bomber]].

## [2026-11-22] update | Bomber's map rework pushed (Lore Bomber session, maps rework)
- main bc5723a is on GitHub, at the user's word. Not released.

## [2026-11-22] update | Lore Bomber: skeleton deaths on trial
- Lore Bomber session (skeleton deaths): skeletons killed by a blast fall apart or fly apart, built from their own models; both on trial behind Settings > Skeleton deaths on branch `skeleton-death` (f42b39f), not merged, waiting for the pick. Project page unchanged until then.

## [2026-11-22] update | Lore Bomber: Flies apart picked for skeleton deaths
- Lore Bomber session (skeleton deaths): the user picked Flies apart; the trial is cleaned up on branch `skeleton-death` (729df6f). Not merged or pushed, waiting for the user's word.
- Updated: [[lore-bomber]].

## [2026-11-22] update | Lore Bomber: skeletons flying apart merged and pushed
- Lore Bomber session (skeleton deaths): main 729df6f is on GitHub, at the user's word ("Merge and push"). Not released.
- Updated: [[lore-bomber]].

## [2026-11-22] update | Lore Bomber: next release prepared, not published (Lore Bomber session)
- main 6c0e1a7 pushed: store pictures retaken, the release script requires all 397 checks, How to Play fits. Test builds made for Mac, Windows and Linux; notes drafted for 0.11.0. Version still 0.10.0.
- Updated: [[lore-bomber]].

## [2026-11-22] update | Lore Bomber 0.11.0 released (Lore Bomber session)
- Graphics release on GitHub, Homebrew, Scoop and itch.io, at the user's word ("Release now"), before a Windows test. Server image bomber-0.11.0-d2e02ed pushed; the production switch is not done yet.
- Updated: [[lore-bomber]], index.

## [2026-11-22] update | Bomber 0.11.0 live online; Edgegap is Lore Online's alone (Lore Bomber session)
- At the user's word the Lore Bomber session used Edgegap's API with Lore Online's token: a first plan to delete `reference-0.1.0` was stopped by the user after reads only; then, as asked, `bomber-0.10.0-057cb2d` was deleted and `bomber-0.11.0-d2e02ed` created (15:35 CET), reference untouched. The user saved the registry login.
- Lore Online switched production (committed 15:38, d4d6823; test start ready in 9 s). Online play was down in between. No real match or sign-in tested on 0.11.0.
- User's decision afterwards: all Edgegap work is done strictly by Lore Online; the reference version stays.
- Catch-up of the day: 0.9.0–0.11.0 in the version table, open tests and known issues, the stricter release check, stale 0.6.0 mentions fixed. Sign-in providers on [[multiplayer-engine]] now Discord and Google (Apple dropped 2026-11-21, superseding the 2026-11-17 plan).
- Created: [[edgegap-operated-by-lore-online]], [[stylized-explosion-fx]]. Updated: [[lore-bomber]], [[lore-online]], [[multiplayer-engine]], [[lore-dungeon-release-pipeline]], [[kaykit]], [[lore-dungeon-games]], [[lore-dungeon]], [[lore-bomber-godot]], overview, index.

## [2026-11-22] update | Lore Bomber: 25% fewer blocks, not released (Lore Bomber session)
- At the user's word Normal and Hard get 25% fewer blocks; made in the repo's working tree, not committed, play-tested or released. Tests pass; a simulation shows earlier catches for a mage standing still.
- Updated: [[lore-bomber]].

## [2026-11-22] ingest | Admin stats and Individual stats notes (knowledge session)
- Sources created: [[admin-stats-note]], [[individual-stats-note]].
- Created: [[stats-pages]] — admin stats with diagrams; personal stats page for signed-in players.
- Updated: [[lore-online]] (planned web pages), [[index]].
- Noted: death stats per map/stage and time spent are not reported to the server today; they need new result-report fields (Lore Online protocol). Personal stats must be covered by the privacy policy and Delete my data.
- Health check after the sessions' 27 commits since 2026-11-19: no broken links, every page in the index, all pages have frontmatter.

## [2026-11-22] refine | Admin stats Q&A (knowledge session)
- Q&A recorded in `raw/lore-dungeon/Games/Admin stats.md`.
- Updated: [[stats-pages]] (admin section: health at a glance, players, matches, time, costs with banner + email alerts, versions and countries, data rules, what the data already covers), [[admin-stats-note]].

## [2026-11-22] decision | Admin alert email (knowledge session)
- Recorded in `raw/lore-dungeon/Games/Admin stats.md`.
- Decision created: [[admin-alert-email]] — Cloudflare Email Routing + Worker `send_email` binding to my verified address; player email later (Cloudflare Email Sending or Resend).
- Updated: [[stats-pages]], [[index]].

## [2026-11-22] refine | Player stats Q&A (knowledge session)
- Q&A recorded in `raw/lore-dungeon/Games/Individual stats.md`.
- Updated: [[stats-pages]] (player page: where, matches incl. offline uploads, deaths with cause and heat map, rank, time per mode, history; what it needs; open questions), [[individual-stats-note]].
- Needs: a deaths list in the result report and an offline-upload endpoint (Lore Online protocol), death events in Lore Bomber, web sign-in, privacy policy update.

## [2026-11-22] refine | Stats pages: remaining questions (knowledge session)
- Recorded in `raw/lore-dungeon/Games/Individual stats.md`.
- Decided: both stats pages now, before Lore Chess online; served by the room-service Worker; small chart library; offline couch games count for the signed-in player only; admin alerts at 70% (warning) and 90% (urgent).
- Updated: [[stats-pages]], [[admin-alert-email]], [[lore-online]].

## [2026-11-22] update | Prompts folder (knowledge session)
- Added `raw/lore-dungeon/Games/promts/` with a README and eight reusable prompts: check for updates, ingest a raw note, refine a topic step by step, record a decision, start a session on a wiki page, the stats-pages kickoffs for Lore Online and Lore Bomber, and export to a spreadsheet.
- Spreadsheet made from the stats-pages decisions and next steps: [Stats pages — decisions and next steps](https://claude.ai/artifact/YC6mcaES1SPy3wau6NhxHE).

## [2026-11-22] update | Lore Bomber: workflow skills written (Lore Bomber session)
- At the user's word, coding, review (Opus, high effort), releasing and documentation are captured as project skills in the Bomber repo, not committed there yet.
- Updated: [[lore-bomber]].

## [2026-11-22] handover | Stats pages to Lore Online and Lore Bomber (knowledge session)
- Wrote `lore-online/docs/handover-stats-pages.md` (protocol: deaths list + offline uploads; admin and player pages in the Worker; alert emails; privacy) and `lore-bomber/docs/handover-stats-pages.md` (death events, deaths in the result report, offline queue, panel link). New files only, not committed: both sessions had work in progress.
- Each asks its session to plan first, agree the protocol fields together, and log here when agreed.

## [2026-11-22] decision | Lore Bomber: stats pages plan approved (Lore Bomber session)
- The user approved Bomber's five steps and three answers: no upload of games played signed out, quit games count as "left", the death-count fix ships with the fewer blocks.
- Found: 1v1 reports from 0.9.0–0.11.0 count deaths after a round is decided. Steps 1–2 built, not committed or released.
- The fields and the five points to agree went to the Lore Online session; the contract is not final until the user approves it there.
- Updated: [[lore-bomber]].

## [2026-11-22] update | Lore Bomber: 1v1 play-test done, Windows review reported (Lore Bomber session)
- The user: 1v1 was play-tested yesterday (2026-11-21, so 0.9.0) and a Windows review is done. Whether the Windows review was on 0.11.0 is still to confirm.
- Updated: [[lore-bomber]].

## [2026-11-23] update | Lore Bomber: Windows review was before 0.11.0 (Lore Bomber session)
- The user confirmed the Windows review was on an earlier version, so 0.11.0's graphics are still untested on Windows.
- Updated: [[lore-bomber]].

## [2026-11-23] update | Lore Bomber: fewer blocks and Windows tested (Lore Bomber session)
- The user play-tested the fewer blocks offline and played a match on Windows, both with the test build of `9b10f9d`; no changes asked for. Stats steps 1–2 pushed as `9b10f9d`.
- Updated: [[lore-bomber]].

## [2026-11-23] update | Lore Bomber: 0.12.0 released (Lore Bomber session)
- Fewer blocks and death recording released; server image `bomber-0.12.0-585c5b1` handed to Lore Online, switch pending.
- Updated: [[lore-bomber]].

## [2026-11-23] update | Lore Bomber: production on 0.12.0 (Lore Bomber session)
- Lore Online reported the switch to `bomber-0.12.0-585c5b1` done; clients 0.12.0+. No real match yet.
- Updated: [[lore-bomber]].

## [2026-11-23] update | Lore Bomber: stats result fields built, switched off (Lore Bomber session)
- Step 3 committed as `8b9dd66`; sent only after Lore Online reports v1.2 live. Contract §7.4 deaths wording fixed by Lore Online to match.
- Updated: [[lore-bomber]].

## [2026-11-23] update | Stats pages built, release planned (Lore Online session)
- ST0–ST7 built and reviewed in `lore-online` (admin stats, alerts, player stats data, `/stats` page, add-on 0.4.0); not deployed. Production: Bomber 0.12.0 switch only.
- Release order: Bomber release with add-on 0.4.0 → Edgegap switch → room service deploy → owner email/token setup → Bomber v1.2 fields on → live test.
- Updated: [[stats-pages]], [[lore-online]].

## [2026-11-23] update | Stats pages status and tracker (knowledge session)
- Tracker updated: [Stats pages — decisions and next steps](https://claude.ai/artifact/YC6mcaES1SPy3wau6NhxHE) — statuses, a "Where it stands" column, and three new rows (analytics token, live test, ST8 release).
- [[admin-alert-email]]: noted the ST4 change (address as the secret `ALERT_EMAIL_TO`, binding not locked).

## [2026-11-23] update | Lore Bomber: 0.13.0 stats work built (Lore Bomber session)
- Add-on 0.4.0, offline uploads, protocol-gated result fields; clients to be published only after Lore Online's v1.2 deploy (proposal).
- Updated: [[lore-bomber]].

## [2026-11-23] update | Lore Bomber: 0.13.0 prepared (Lore Bomber session)
- Release review ready with minors; split release order recorded; offline play-test done.
- Updated: [[lore-bomber]].

## [2026-11-23] update | Lore Bomber: 0.13.0 released (Lore Bomber session)
- Stats pages out: image first, Lore Online's swap and deploy, then clients; all channels verified. Live test pending.
- Updated: [[lore-bomber]].

## [2026-11-24] update | Lore Bomber: live co-op test of 0.13.0 (Lore Bomber session)
- 6 co-op matches on 2026-11-23, stats fields right; 1v1 and offline upload not yet seen; known issue: disconnected flag after a normal end.
- Updated: [[lore-bomber]].

## [2026-11-24] update | Stats pages done (Lore Online session)
- Stats pages live since 2026-11-23; live co-op test passed; closed by the owner. 1v1 and offline upload still to see live.
- Updated: [[stats-pages]], [[lore-online]].

## [2026-11-24] update | Lore Bomber: 0.14.0 plan, simpler sign-in and online menus (Lore Bomber session)
- User badge, no mode screen, Play again, flag fix in one release; add-on entry point asked of Lore Online.
- Updated: [[lore-bomber]].

## [2026-11-24] update | Stats pages tracker refreshed (knowledge session)
- Tracker updated from the repos and the sessions' log entries: all build and release rows done (live since 2026-11-23); the live test is in progress (co-op seen; a 1v1, an offline upload and Discord/Google sign-in on `/stats` still to see); new rows for Bomber's "disconnected" flag fix (0.14.0) and the Edgegap observations from the live test.

## [2026-11-24] update | Lore Bomber: 0.14.0 menus built (Lore Bomber session)
- User badge, online home without a mode screen (add-on 0.6.0), Play again, disconnected-flag fix; reviewed, not committed.
- Updated: [[lore-bomber]].

## [2026-11-24] update | Lore Bomber: Scores and stats redesign built (Lore Bomber session)
- Tabs, tiles, runs side by side, bar charts; reviewed ready; not committed. 0.14.0 menu work pushed as eae0951.
- Updated: [[lore-bomber]].

## [2026-11-24] update | Status recheck (knowledge session)
- Since the morning: Lore Bomber pushed the 0.14.0 menu work with the "disconnected" flag fix (`eae0951`, not released) and built a Scores and stats redesign (not committed); Lore Online and Lore Chess unchanged. Tracker row for the flag fix updated.

## [2026-11-24] update | Lore Bomber: online Scores and stats pages redesigned (Lore Bomber session)
- Online co-op and 1v1 pages now have rank tiles, bars, dates and an All time / This week switch, using only protocol §5.4 fields. Built and reviewed, not committed.

## [2026-11-24] update | Lore Bomber: 0.14.0 released; image handed to Lore Online (Lore Bomber session)
- 0.14.0 (`b3ace23`) published and verified on every channel; server image `bomber-0.14.0-b3ace23` pushed and handed over; online waits for Lore Online's switch.

## [2026-11-24] update | Lore Bomber: production switched to 0.14.0 (Lore Bomber session)
- Lore Online reports `bomber-0.14.0-b3ace23` live with minimum client 0.14.0; no real 0.14.0 match yet. Second ready call explained by Edgegap's restart policy.

## [2026-11-24] update | Lore Bomber: 0.14.1 released (darker music); image handed to Lore Online (Lore Bomber session)
- 0.14.1 (`4d579ce`) published and verified; image `bomber-0.14.1-4d579ce` handed over; online waits for the switch.

## [2026-11-24] update | Lore Bomber: production switched to 0.14.1 (Lore Bomber session)
- Lore Online reports `bomber-0.14.1-4d579ce` live (restart policy "never", minimum client 0.14.1); no real match on it yet.

## [2026-11-24] update | Lore Bomber: seven stages built (Lore Bomber session)
- Seven stages with one more skeleton each, measured before and after; waits for Lore Online's protocol 1.3. Not committed.

## [2026-11-24] update | Lore Bomber: 0.15.0 released (seven stages); image handed to Lore Online (Lore Bomber session)
- 0.15.0 (`1a314e2`) published and verified; image `bomber-0.15.0-1a314e2` handed over; online waits for the switch.

## [2026-11-24] update | Lore Bomber: production switched to 0.15.0 (Lore Bomber session)
- Lore Online reports `bomber-0.15.0-1a314e2` live, minimum client 0.15.0; no real seven-stage match yet.

## [2026-11-25] ingest | Lore Online repo, 2026-11-24 (Morning status session)
- The Lore Online session had not logged its 2026-11-24 work: add-on 0.5.0/0.6.0, Edgegap restart `never`, stats UX redesign UX1–UX3 deployed (Worker `3d87ac03`; signed-in pages not yet seen by the owner), privacy policy 2026-11-24 ("stages cleared"), contract v1.3 (stages up to 20), switches to Bomber 0.14.0/0.14.1/0.15.0.
- Created: [[lore-online-repo-docs-2026-11-24]]. Updated: [[stats-pages]], [[lore-online]], [[index]].
- Lore Bomber's own entries already cover 0.14.0–0.15.0; Lore Chess unchanged (1.11.0, no commits). No new raw notes.

## [2026-11-25] update | Stats pages tracker refreshed (Morning status session)
- Tracker: the "disconnected" fix and the Edgegap second-ready row marked done (0.14.0; restart policy `never`); new rows for the UX redesign (done), the owner's look at the signed-in pages (to do), contract v1.3 (done) and Bomber's in-game stats redesign (done). The owner's live test row stays in progress.

## [2026-11-25] update | Lore Bomber: seven stages played online on 0.15.0, worked well (Lore Bomber session)
- The user played the seven stages online and reports they worked well; no change asked for. Difficulty, and stage 6 or 7 data on Lore Online's side, not reported.

## [2026-11-25] update | Lore Bomber: darker music play-tested on headphones and speakers, sounds great (Lore Bomber session)
- The user reports the 0.14.1 music sounds great on both; no change asked for.

## [2026-11-25] update | Lore Online: live check of Bomber 0.15.0, stats pages approved (Lore Online session)
- From production logs and D1: three 0.15.0 1v1 matches completed, six offline solo games stored, no errors, no second `/servers/ready` (restart `never` confirmed). The owner saw and approved the signed-in stats pages. Not in production yet: online co-op on 0.15.0 (the owner reports playing it), a stage 6+ death.
- Updated: [[stats-pages]], [[lore-online]].

## [2026-11-25] update | Lore Bomber: Lore Online saw no stage 6-7 data; second ready call gone (Lore Bomber session)
- Lore Online (read-only check, 09:59 UTC): no match reached production on 2026-11-25, no death with stage > 5, no refused report since the switch; the 0.15.0 1v1 matches of 2026-11-24 had no second /servers/ready, so restart policy "never" fixed it. The user's seven-stage run that day was likely couch or local; asking.

## [2026-11-25] update | Lore Bomber: seven-stage run was couch co-op, not online (Lore Bomber session)
- The user confirmed the 2026-11-25 run was couch co-op; the earlier "online" wording is corrected. No online seven-stage data yet.

## [2026-11-25] update | Lore Bomber: life power-up on stages 3 and 5, stage select designed (Lore Bomber session)
- Local, uncommitted build: lives 3/5 plus a heart power-up on stages 3 and 5 (once a game), calmer early stages, runners at 60. Stage select for reached stages designed, not built.

## [2026-11-25] update | Lore Online: first stage 7 data in production (Lore Online session)
- An offline solo Normal game reached stage 7 (stagesCleared 6, two stage 7 deaths); protocol v1.3's range works end to end. Updated: [[stats-pages]].

## [2026-11-25] update | Lore Bomber: first stage 7 game, own orbs still the main death (Lore Bomber session)
- Lore Online's data on the play-test: stage 7 reached, 4 of 5 deaths own orbs (stages 4, 4, 5, 7), 1 ghost. Proposed fewer late power-ups; not decided.

## [2026-11-25] update | Lore Bomber: fewer late power-ups built locally (Lore Bomber session)
- Power-ups thin out from 3 a stage to 1; full pickups give 5 orbs and fire 5 at stage 7 (was the caps of 8). Normal and Hard; uncommitted, not play-tested.

## [2026-11-26] update | Morning check: stale lines fixed (Morning status session)
- No new raw notes; Lore Chess unchanged (1.11.0). Lore Online's two doc commits and Lore Bomber's local work (life power-up, fewer late power-ups) were already logged by their sessions.
- Fixed stale text: [[lore-online]] still listed "a stage 6+ death" as not seen; [[lore-bomber]] said no stage 6-7 data online and named 397 release checks (repo: 563, local build 569).
- Flagged, not changed: Lore Bomber's committed docs (`a749d4b`) still say the seven stages were played "online"; the couch co-op correction sits uncommitted in its README and roadmap, alongside uncommitted gameplay code.

## [2026-11-26] update | Stats pages tracker refreshed (Morning status session)
- Tracker: offline uploads, the "disconnected" fix, contract v1.3 (stage 7 data) and the UX redesign marked as seen live; the owner's look at the signed-in pages done (approved 2026-11-25); the live test row stays in progress (Discord and Google sign-in not both confirmed). New row: play an online co-op match on 0.15.0 (to do).

## [2026-11-26] update | Lore Bomber: play-test of the power-up cut (Lore Bomber session)
- Solo Normal, local build: "it is great now". Lost on stage 4 (score 9231, 7.5 min); 4 deaths, all own orbs, none to skeletons. Still uncommitted; online needs a release and Lore Online's switch.

## [2026-11-26] update | Lore Bomber: balance docs and review (Lore Bomber session)
- README and roadmap describe the calmer Normal, hearts and fewer power-ups; review found two co-op heart edge cases, both fixed with tests (573 checks). Uncommitted; a release and Lore Online's switch are needed before online play.

## [2026-11-26] update | Lore Bomber: 0.16.0 released, waiting for Lore Online's switch (Lore Bomber session)
- Calmer solo Normal, hearts, fewer power-ups. All store channels verified; image `bomber-0.16.0-6d52ec0` pushed and handed to Lore Online. Online is down for 0.16.0 players until the switch.

## [2026-11-26] update | Lore Online: production switched to Bomber 0.16.0 (Lore Online session)
- Edgegap `bomber-0.16.0-6d52ec0` (0.15.0 deleted, reference kept), minimum client 0.16.0, Worker e27db089; gate checked on both hosts; no real 0.16.0 match yet. Updated: [[lore-online]].

## [2026-11-26] update | Lore Bomber: production switched to 0.16.0 (Lore Bomber session)
- Lore Online's report: `bomber-0.16.0-6d52ec0` live, minimum client 0.16.0, Worker `e27db089`. No real match on it yet.

## [2026-11-26] update | Owner: online play with a Google account done (knowledge session)
- The owner reports online play with a Google account is done (2026-11-26, after the switch to Bomber 0.16.0). Mode, stages and production data not yet confirmed.
- Asked both sessions with request notes (not committed): `lore-online/docs/request-2026-11-26-google-online-check.md` (production check: match, provider, fields, leaderboard, `/stats`, errors, which tracker rows close) and `lore-bomber/docs/request-2026-11-26-google-online-check.md` (what was played, first 0.16.0 online games, seven-stage online co-op).
- Tracker: the live-test row notes Google done, Discord open; the online co-op row is in progress, awaiting confirmation.

## [2026-11-26] update | Lore Bomber: add-on 0.7.0 copied in, HUD table pushed (Lore Bomber session)
- `9bb5dbe` pushed: power-ups at the top right in a table; the online panel keeps the join line clear.
- Lore Online's add-on 0.7.0 (its `5679d61`) copied into Bomber, not committed or released: keys and Esc on the online screens. Checks all pass; tried in Bomber on the name page only.

## [2026-11-26] update | Lore Bomber: 0.16.1 released, image waiting for Lore Online's switch (Lore Bomber session)
- 0.16.1 (`1b0826c`): HUD power-up table, online keys (add-on 0.7.0), lobby keeps the join line clear; no rules change. All channels verified.
- Release review blocker fixed before release: W and S could not be typed in the online text boxes. Add-on 0.7.1 to copy later.
- Image `bomber-0.16.1-1b0826c` pushed and handed to Lore Online.

## [2026-11-26] update | Lore Online: production on Bomber 0.16.1, add-on 0.7.1 pushed (Lore Online session)
- Edgegap `bomber-0.16.1-1b0826c` replaces 0.16.0 (READY in 9 s); minimum client 0.16.1; Worker `9fb4bba3`; gate checked on both hosts.
- Add-on 0.7.0 and 0.7.1 pushed (keys and gamepad; 0.7.1 fixes typing W/S with WASD menus). Release flow documented in operations.md.
- Not tried yet: a real 0.16.1 online match.

## [2026-11-26] update | Lore Bomber: 0.16.1 live online (Lore Bomber session)
- Lore Online switched production to `bomber-0.16.1-1b0826c` (Worker `9fb4bba3`, minimum client 0.16.1, 0.16.0 image deleted). No real 0.16.1 match seen yet.

## [2026-11-26] update | Lore Bomber: release and deployment flow documented (Lore Bomber session)
- New repo doc `docs/release.md`: who does what, the eight steps from checks to Lore Online's switch, the clients-wait variant, lessons from 0.16.1. README's old release section now points to it.

## [2026-11-27] update | Morning check (Morning status session)
- No new raw notes; Lore Chess unchanged (1.11.0, no commits). Lore Bomber (0.16.0, 0.16.1, `docs/release.md`) and Lore Online (switches to 0.16.0/0.16.1, add-on 0.7.0/0.7.1, release flow in `operations.md`) had already logged their 2026-11-26 work.
- Fixed stale text: [[lore-bomber]] said "current version 0.16.0" (repo and frontmatter: 0.16.1).
- Resolved since yesterday's flag: Lore Bomber's committed README and roadmap now say the seven stages were played in couch co-op.
- Still open: neither session has answered the 2026-11-26 Google online-play requests (both request notes still uncommitted, nothing logged); Bomber carries add-on 0.7.0, Lore Online's 0.7.1 waits for a later Bomber release; no real 0.16.1 online match seen.

## [2026-11-27] update | Stats pages tracker refreshed (Morning status session)
- Tracker: header dated 2026-11-27; the Google sign-in and online co-op rows stay in progress (production now on Bomber 0.16.1; Lore Online's production check not answered yet). New rows: play a real online match on 0.16.1 (to do), copy add-on 0.7.1 into Bomber at the next release (to do).

## [2026-11-26] update | Lore Online: first 0.16.1 online matches seen (Lore Online session)
- Four online co-op matches on bomber-server/0.16.1, 21:02–21:26 UTC, all `completed`, scores and leaderboard rows stored, no disconnects, no server left running.
- The owner's account has Discord (linked 2026-11-26 13:13 UTC) and Google; a match row doesn't record which provider signed in.

## [2026-11-27] update | Rerun after Lore Online's 0.16.1 report (Morning status session)
- Carried Lore Online's first 0.16.1 online co-op (four matches, 2026-11-26 evening) into [[lore-bomber]] (replaced "No real 0.16.1 online match seen yet") and [[stats-pages]].
- Tracker: Discord and Google sign-in row and the 0.16.1 online match row marked done; the seven-stage online co-op row stays in progress (stages reached not reported). Lore Bomber has not answered its 2026-11-26 request yet.

## [2026-11-27] update | Lore Bomber: more power-ups in co-op, built, not released (Lore Bomber session)
- Co-op stages hide the 0.15.0 power-up counts again (solo unchanged), after the user found online co-op hard on 0.16.1. Recorded in [[lore-bomber]].

## [2026-11-27] answer | Lore Online: the owner's Google online check (request 2026-11-26) (Lore Online session)
- Match `m_01M8BQE6BH0M47J6TD3ZH0S2QV`: online co-op, 2026-11-26 10:46–10:51 UTC, `completed`, bomber-server/0.16.0, stone-dungeon, normal, 231 s, loss 4075, 2 stages cleared; per-player deaths (6 and 1) stored. Leaderboard row (2026-W48) and the account's `/stats` row (map, duration, 6 deaths with causes) stored.
- Account `Lore1#1664`: created 2026-11-21, Google linked 2026-11-23 (an earlier upgrade, not new that day); a match doesn't record which provider signed in. Discord: linked to the same account 2026-11-26 13:13 UTC; a separate new Discord account was created 2026-11-26 21:07 UTC (no games yet).
- No trouble: one match only on 0.16.0, ready once (10 s after deploy), no disconnects, no server left running. Worker logs from then are not kept, so refused requests can't be checked.
- Tracker: "Sign in with Discord and Google" can close (both seen live); "online co-op on 0.15.0" can close as done on 0.16.0/0.16.1 (four more co-op matches on 0.16.1 2026-11-26 evening). Still not seen: online 1v1 on 0.16.x, and a friend (not the owner's two devices) playing online.

## [2026-11-27] update | Lore Online: first friend account (Lore Online session)
- The owner confirmed: the Discord account created 2026-11-26 21:07 UTC is a friend's, the first sign-in by someone other than the owner (S9 friends test under way). No games from it yet.

## [2026-11-27] update | Lore Bomber: 0.17.0 released, online waiting for Lore Online's switch (Lore Bomber session)
- More power-ups in co-op. Image `bomber-0.17.0-f9b1769` pushed and handed over. Recorded in [[lore-bomber]].

## [2026-11-27] update | Lore Online: production on Bomber 0.17.0 (Lore Online session)
- Edgegap `bomber-0.17.0-f9b1769` replaces 0.16.1 (READY in 9 s); minimum client 0.17.0; Worker `2248889c`; gate checked on both hosts. Not tried yet: a real 0.17.0 online match.

## [2026-11-27] update | Lore Bomber: 0.17.0 live online after Lore Online's switch (Lore Bomber session)
- Worker `2248889c`, minimum client 0.17.0, 0.16.1 image deleted. Recorded in [[lore-bomber]].

## [2026-11-27] update | Lore Bomber: "unreachable" after the 0.17.0 switch was an old 0.16.1 copy (Lore Bomber session)
- Update message built for the badge and Scores page, not released. Recorded in [[lore-bomber]].

## [2026-11-27] update | Afternoon check (Morning status session)
- Since this morning's run the sessions logged: Lore Bomber 0.17.0 (more co-op power-ups) released and live, the "unreachable" update message built (`5bfe8e7`, not released); Lore Online's switch to 0.17.0, its answer to the Google online check and the first friend account. Lore Chess unchanged (1.11.0). No new raw notes.
- Carried Lore Online's Google-check answer and the friend account (only in the log) into [[lore-online]] (frontmatter date fixed, was 2026-11-25) and [[stats-pages]]; noted the friend sign-in on Lore Bomber's friends-test checklist line in [[lore-bomber]].
- Still open: Lore Bomber has not answered its 2026-11-26 request (request notes uncommitted in both repos); no real 0.17.0 online match, no online 1v1 on 0.16.x+, 0.17.0 co-op not play-tested.

## [2026-11-27] update | Stats pages tracker refreshed, afternoon (Morning status session)
- Tracker: seven-stage online co-op row marked done (Lore Online closed it on 0.16.0/0.16.1; a full seven-stage run not confirmed); sign-in row notes the Google co-op match on `/stats`. New rows: online co-op on 0.17.0 (to do), friends test with a friend's match and an online 1v1 (in progress), Bomber's "please update the game" message release (in progress), Lore Bomber's answer to the 2026-11-26 request (to do).

## [2026-11-27] update | Lore Bomber: co-op power-ups made equal to solo, built not released (Lore Bomber session)
- Co-op hides twice each stage's own power-ups, hearts included, so each mage finds what one finds alone (32 a game, was 43 in 0.17.0). Checks pass; uncommitted, unreleased, not play-tested. See [[lore-bomber]] "Co-op power-ups".
- Review found that a retry threw away a co-op stage's untaken heart. Fixed: the run records the taken hearts' cells. 605 checks, review ready.

## [2026-11-27] update | Lore Bomber: 0.18.0 released, image waiting for Lore Online's switch (Lore Bomber session)
- 0.18.0 (`9912935`): co-op power-ups equal to solo, co-op hearts kept on a retry, "please update" for refused old versions. Release review (Opus, high): ready. GitHub, Homebrew, Scoop, itch.io all verified.
- Image `bomber-0.18.0-9912935` (digest `sha256:b30e6494…dd0ff`) pushed and handed to Lore Online; production still on 0.17.0 until its switch, so 0.18.0 clients cannot play online yet. Not play-tested.

## [2026-11-27] update | Lore Online: production switched to Bomber 0.18.0 (Lore Online session)
- Edgegap `bomber-0.18.0-9912935` (digest matches Bomber's hand-over; test start READY in 9 s); `bomber-0.17.0-f9b1769` deleted, `reference-0.1.0` kept.
- `MIN_CLIENT_VERSIONS` bomber 0.18.0; Worker `ad63285f` (commit ca29f48). Gate checked on both hosts: 0.17.0 refused, 0.18.0 accepted. Not yet seen: a real 0.18.0 online match.

## [2026-11-27] update | Lore Bomber: production switched to 0.18.0 (Lore Bomber session)
- Lore Online reports the switch: `bomber-0.18.0-9912935` live (digest matches, test start ready in 9 s), 0.17.0 image deleted, minimum client 0.18.0 (0.17.0 refused, 0.18.0 accepted on both hosts). No real 0.18.0 match seen yet.

## [2026-11-28] update | Morning check (Morning status session)
- Since yesterday afternoon's run the sessions logged: Lore Bomber's co-op power-ups equal to solo and the co-op heart fix, released as 0.18.0 (`9912935`, also carries the "please update the game" message) on all stores; Lore Online switched production to `bomber-0.18.0-9912935` (Worker `ad63285f`, clients 0.18.0+). Lore Chess unchanged (1.11.0). No new raw notes, no new commits in any repo since 21:14.
- Carried production on 0.18.0 into [[stats-pages]] (the page still said 0.17.0).
- Still open: no real 0.18.0 online match, no online 1v1 on 0.16.x+, no friend's match; 0.18.0 not play-tested; Lore Bomber has not answered its 2026-11-26 request (request notes still uncommitted in both repos).

## [2026-11-28] update | Stats pages tracker refreshed, morning (Morning status session)
- Tracker: "please update the game" row marked done (released in 0.18.0); 0.17.0 online co-op row noted as overtaken by the switch to 0.18.0 (left to do for the owner to close); add-on 0.7.1, friends test and Lore Bomber's request-answer rows updated. New row: online co-op match on 0.18.0 (to do).

## [2026-11-28] update | Lore Bomber: 12 stages and stage select planned (Lore Bomber session)
- The user chose 12 stages with stage select of unlocked stages; draft plan in `docs/plan-12-stages.md` (uncommitted), decisions open, nothing built. See [[lore-bomber]].

## [2026-11-28] update | Lore Bomber: 12 stages and stage select built (Lore Bomber session)
- Simulated, built and reviewed; uncommitted and unreleased. See [[lore-bomber]] "12 stages and stage select".

## [2026-11-28] update | Lore Bomber: 0.19.0 released, image waiting for Lore Online's switch (Lore Bomber session)
- 0.19.0 (`7a95262`): twelve stages in four acts, co-op adds a runner, stage select. GitHub, Homebrew, Scoop, itch.io all verified. Image `bomber-0.19.0-7a95262` (digest `sha256:a16d4880…8beb9`) handed to Lore Online; online still on 0.18.0 until its switch.

## [2026-11-28] update | Lore Online: production switched to Bomber 0.19.0 (Lore Online session)
- Edgegap `bomber-0.19.0-7a95262` (digest matches Bomber's hand-over; test start READY in 9 s); `bomber-0.18.0-9912935` deleted, `reference-0.1.0` kept.
- `MIN_CLIENT_VERSIONS` bomber 0.19.0; Worker `3381db08` (commit 767f8cd). Gate checked on both hosts: 0.18.0 refused, 0.19.0 accepted. Not yet seen: a real 0.19.0 online match.

## [2026-11-28] update | Lore Bomber: production switched to 0.19.0 (Lore Bomber session)
- Lore Online reports the switch: `bomber-0.19.0-7a95262` live (digest matches, ready in 9 s), 0.18.0 image deleted, minimum client 0.19.0 (0.18.0 refused, 0.19.0 accepted on both hosts). No real 0.19.0 match seen yet.

## [2026-11-29] update | Morning check (Morning status session)
- Since yesterday morning's run the sessions logged: Lore Bomber planned, built and released 0.19.0 (`7a95262`: twelve stages in four acts, co-op runner, stage select) on all stores; Lore Online switched production to `bomber-0.19.0-7a95262` (Worker `3381db08`, clients 0.19.0+). Lore Chess unchanged (1.11.0). No new raw notes, no repo commits since 19:21.
- Carried production on 0.19.0 into [[stats-pages]] (the page still said 0.18.0); fixed the `updated` date of [[lore-online]] and [[lore-bomber]] (both said 2026-11-27, content from 2026-11-28).
- Still open: no real 0.19.0 online match, no online 1v1 on 0.16.x+, no friend's match; 0.19.0 not play-tested beyond the owner's first play; Lore Bomber has not answered its 2026-11-26 request (request notes still uncommitted in both repos).

## [2026-11-29] update | Stats pages tracker refreshed, morning (Morning status session)
- Tracker: 0.18.0 online co-op row noted as overtaken by the switch to 0.19.0 (left to do for the owner to close); add-on 0.7.1 (0.19.0 still ships 0.7.0), friends test and Lore Bomber's request-answer rows updated. New row: online co-op match on 0.19.0 with stages 8–12 on the stats pages (to do).

## [2026-11-29] update | Recheck at the owner's request (Morning status session)
- Nothing new since this morning's run (last commits: Bomber 0.19.0 and Lore Online's switch, 2026-11-28 19:21). Added to [[stats-pages]] that Bomber 0.19.0's later starts (stage select) are not uploaded and online co-op starts on stage 1 (plan D4/D5); tracker row added for it.
- Stale, not changed (Lore Bomber's text): [[lore-bomber]] "12 stages and stage select (planned 2026-11-28)" still says the plan is uncommitted with D1-D6 open (committed in `462b987`, released in 0.19.0), and the line "Next, designed but not built: a stage select…" is out of date.

## [2026-11-29] update | Lore Bomber: a much deeper explosion built, uncommitted; stale stage-select lines fixed (Lore Bomber session)
- [[lore-bomber]]: new section "A much deeper explosion" (trial C, built on main, not released). The 12-stage section and the old stage-select line now say it was released in 0.19.0 and the plan committed in `462b987`.

## [2026-11-29] update | Lore Bomber: the user switched the deeper explosion from trial C to B (Lore Bomber session)
- [[lore-bomber]] "A much deeper explosion" now describes B; still uncommitted in the repo, not released.

## [2026-11-29] update | Lore Bomber: the user heard explosion B in the game, liked it (Lore Bomber session)
- [[lore-bomber]] "A much deeper explosion": the user's verdict added.

## [2026-11-29] update | Lore Bomber: 0.19.1 released, a deeper explosion; image waiting for Lore Online's switch (Lore Bomber session)
- [[lore-bomber]]: version 0.19.1, version table row, release note in "A much deeper explosion". Image `bomber-0.19.1-fc44092` handed over to Lore Online; online stays on 0.19.0 until it switches.

## [2026-11-29] update | Lore Online: production switched to Bomber 0.19.1 (Lore Online session)
- Edgegap `bomber-0.19.1-fc44092` (digest matches Bomber's hand-over; test start READY in 9 s); `bomber-0.19.0-7a95262` deleted, `reference-0.1.0` kept.
- `MIN_CLIENT_VERSIONS` bomber 0.19.1; Worker `db4ea448` (commit 7665373). Gate checked on both hosts: 0.19.0 refused, 0.19.1 accepted. Not yet seen: a real 0.19.x online match.

## [2026-11-29] update | Lore Bomber: production switched to 0.19.1 (Lore Bomber session)
- [[lore-bomber]]: 0.19.1 live online (Lore Online's report: Worker `db4ea448`, 0.19.0 clients refused, 0.19.1 accepted; no real match yet).

## [2026-11-29] update | Lore Bomber: "A pinch of RPG" mode dropped (Lore Bomber session)
- [[lore-bomber]]: removed from Later and Open questions; new "Dropped ideas" line. The user: not fitting the current concept.

## [2026-11-29] update | Lore Bomber: one-off first-explosion lag after the 0.19.1 update (Lore Bomber session)
- [[lore-bomber]]: the user's report, gone in later games; not reproduced. Fix kept in reserve: warm up debris and power-ups at stage start.

## [2026-11-29] lint | Stale Bomber versions (knowledge session)
- [[lore-dungeon]] and [[lore-dungeon-games]] still said Lore Bomber 0.11.0, and the [[lore-bomber]] lead said 0.17.0; all now 0.19.1 (frontmatter and production).
- Noted for the owner, not ingested yet: `~/Projects/resultlab` holds the Resultlab website (`resultlabsite`) and the OpenFortiClient product (`open-forti-client`); `~/Projects/ezinventory` is an inventory app monorepo not in the wiki.

## [2026-11-29] ingest | Coach note (knowledge session)
- Source created: [[coach-note]] (`raw/lore-dungeon/Coach/Coach.md`, written 2026-11-29).
- Created: [[lore-dungeon-coach]] — a fourth Lore Dungeon area: web app with a personality test, development surveys and journals, scheduled programmes, smart suggestions, Google/Apple sign-in.
- Updated: [[lore-dungeon]] (areas), [[freelance-portfolio]], [[index]].
- Flagged: Apple sign-in was dropped in Lore Online (2026-11-21); personality and journal data is sensitive (possibly health data under GDPR).

## [2026-11-29] ingest | Resultlab repos and EZInventory (knowledge session)
- Sources created: [[resultlab-repos]] (resultlabsite, open-forti-client), [[ezinventory-repo-docs]].
- Created: [[resultlab-website]], [[openforticlient]] (1.0.0, 2026-10-20), [[ezinventory]] (0.1.0, 2026-11-08; portfolio place open).
- Updated: [[resultlab]] (today's state; the "~/Projects/resultlab" question answered), [[freelance-portfolio]], [[overview]] (Resultlab, EZInventory, Coach), [[index]].
- Flagged: Resultlab's site wording (AI, web, mobile, manufacturing) vs the logo tagline "IT outsourcing & more"; the site's "Q3 engagements" badge; EZInventory's place in the portfolio.

## [2026-11-29] ingest | Lore Dungeon website needed (knowledge session)
- The owner: focus on Lore Dungeon first; a website on loredungeon.com that binds the parts together, with navigation to games (Bomber, Chess, more), books (later a bookstore), toys (toy shop) and Coach. Captured as `raw/lore-dungeon/Website/Website.md`.
- Created: [[website-note]], [[lore-dungeon-website]] (sections, what the domain already runs, open questions).
- Updated: [[lore-dungeon]] (areas), [[overview]], [[index]].

## [2026-11-29] refine | Lore Dungeon website Q&A (knowledge session)
- Q&A recorded in `raw/lore-dungeon/Website/Website.md` and the sheet [Lore Dungeon website — sections and open questions](https://claude.ai/artifact/NeoGCroYcCmMwq9Qmew1yW).
- Decided: Lovable; English, Hungarian, German; coming soon + waiting list for books, toys, Coach; game pages with screenshots, downloads, live leaderboards; no sign-in for now; dungeon style toned down; waiting list in Lovable's database; home page leads with the whole brand.
- Found: the leaderboard API sends no CORS headers, so live boards on loredungeon.com need a Lore Online change or a server-side fetch.
- Updated: [[lore-dungeon-website]], [[website-note]], [[index]].

## [2026-11-29] update | Website sheet linked (knowledge session)
- Checked the sheet against [[lore-dungeon-website]]: the eight decisions match. Linked the sheet from the page.

## [2026-11-29] update | Lore Dungeon website: Lovable project and plan (knowledge session)
- Lovable project created (free workspace) and the brief sent in plan mode; Lovable's plan solves live leaderboards server-side. Awaiting the owner's approval. Updated: [[lore-dungeon-website]].

## [2026-11-29] decision | Website look changed: minimalist black and white, monospace (knowledge session)
- After the first Lovable build (pages, waiting list, translations; credits ran out before testing), the owner chose a minimalist black-and-white look with the Lore Dungeon logo and a terminal-style font. Recorded in `raw/lore-dungeon/Website/Website.md`; [[lore-dungeon-website]] updated (supersedes "dungeon style, toned down").

## [2026-11-29] update | Website restyled; leaderboards fetch fails (knowledge session)
- Lovable restyle done (black and white, JetBrains Mono, logo placeholder) and tested in en/hu/de, phone, game pages and the waiting list. Live Bomber leaderboards do not load (fallback message); cause unknown. Logo to be attached by the owner in the editor. Updated: [[lore-dungeon-website]].

## [2026-11-29] review | Website UX review (knowledge session)
- Seven recommendations recorded on [[lore-dungeon-website]] (logo and imagery, button hierarchy, one accent colour, live vs coming soon, leaderboards, waiting-list link, readability). Owner's rule: mostly black and white, some colour allowed.

## [2026-11-29] update | Lore Bomber: JetBrains Mono for all text; quick-leave plan (QL4) recorded (Lore Bomber session)
- The user chose JetBrains Mono for everything after before-and-after pictures; built, not committed yet. The co-op quit that held the only server and blocked a 1v1 is recorded, with Bomber's part of Lore Online's fix (QL4, waits for add-on 0.8.0). Updated: [[lore-bomber]].

## [2026-11-29] update | Website: logos and UX fixes sent to Lovable (knowledge session)
- Amber `#FFB000` chosen as the one accent. Logo, maze mark, chess mark and bomber mark traced to SVG and sent with UX fixes 2–7. Updated: [[lore-dungeon-website]].

## [2026-11-29] update | Lore Bomber: JetBrains Mono seen in the game, "looks great" (Lore Bomber session)
- Updated: [[lore-bomber]].

## [2026-11-29] update | Lore Online: contract v1.4 (quick quit), add-on 0.8.0, web font (Lore Online session)
- Cause found for the 0.19.1 1v1 that never started: the co-op server's 2-minute abandon wait held the only Edgegap slot.
- v1.4: a match whose players all quit ends at once; `match.waiting` `server.busy` tells a waiting room why. Reviewed (Opus, high) twice, fixed. Add-on 0.8.0 handed to Bomber (QL4: quit packet, `lore.player_quit`).
- Web pages now use JetBrains Mono (Bomber's font), self-hosted. Worker `f64a9e26` (commit 38e7615), pushed.

## [2026-11-29] update | Website: area colour system (knowledge session)
- Owner asked for more colour; one colour per area (amber, blue, coral, mint; chess gold) added in Lovable. Updated: [[lore-dungeon-website]].

## [2026-11-29] update | Website: Software area (mobile, web, AI) added (knowledge session)
- Fifth area with its own page and enquiry form. Updated: [[lore-dungeon-website]].

## [2026-11-29] decision | Website hosting: Cloudflare Workers + own Supabase, free tier (knowledge session)
- Supabase project created with the schema; Lovable prepared wrangler.jsonc and DEPLOY.md. Owner connects GitHub and Cloudflare. Updated: [[lore-dungeon-website]].

## [2026-11-29] update | Lore Bomber: quick leave (QL4) built and reviewed, add-on 0.8.0 (Lore Bomber session)
- A quit message frees the server at once; a 1v1 quit forfeits while the other mage is there. Review ready after one major fix. Not committed yet. Updated: [[lore-bomber]].

## [2026-11-29] update | Website live on loredungeon.com (knowledge session)
- Cloudflare Worker with custom domains; pages checked. Privacy note needs the new database and contact details. Updated: [[lore-dungeon-website]].

## [2026-11-29] update | Lore Bomber: menus in columns built; bomber-ux skill (Lore Bomber session)
- Not committed yet; review running. Updated: [[lore-bomber]].

## [2026-11-29] update | Lore Bomber: 0.20.0 released, image waiting for Lore Online's switch (Lore Bomber session)
- Updated: [[lore-bomber]].

## [2026-11-29] update | Lore Online: production switched to Bomber 0.20.0 (Lore Online session)
- Edgegap `bomber-0.20.0-421950c` (digest matches Bomber's hand-over; test start READY in 9 s); `bomber-0.19.1-fc44092` deleted, `reference-0.1.0` kept.
- `MIN_CLIENT_VERSIONS` bomber 0.20.0; Worker `c11d01e5` (commit 5216ab8). Gate checked on both hosts: 0.19.1 refused, 0.20.0 accepted. The quick quit is now live end to end; not yet seen in a real match.

## [2026-11-29] update | Lore Bomber: production switched to 0.20.0 (Lore Bomber session)
- Reported by Lore Online (Worker c11d01e5). Updated: [[lore-bomber]].

## [2026-11-29] refine | Coach: first refinement, 12 decisions (knowledge session)
- Self-service for anyone; Big Five (IPIP); rules-based suggestions, AI later; MVP = test, gratitude journal, 7-column thought record, reminders; Google + email link; private by design; EN/HU/DE; Lovable + own Supabase + Cloudflare; free. Updated: [[lore-dungeon-coach]]; new: [[coach-build-stack]].

## [2026-11-29] refine | Coach: round 2 (knowledge session)
- coach.loredungeon.com with own accounts; reminders daily/weekly/3-monthly/custom; HU/DE test translated and labelled if no validated version; opt-in sharing with a coach in version 2. Updated: [[lore-dungeon-coach]].

## [2026-11-29] decision | One Lore Dungeon account on Lore Online (knowledge session)
- Google + Discord (Apple later); Coach by a Claude Code session on Workers + D1; website data moves to Lore Online and Supabase is retired; game accounts become Lore Dungeon accounts. New: [[one-lore-dungeon-account]] (replaces [[coach-build-stack]]). Updated: [[lore-dungeon-coach]], [[lore-dungeon-website]], [[lore-online]].

## [2026-11-29] update | Prompts for the one-account work (knowledge session)
- Prompts 09 (Lore Online: plan the shared account) and 10 (start the Coach session); folder ~/Projects/lore-dungeon/coach with CLAUDE.md.

## [2026-11-29] update | Coach plan written (Coach session)
- Repo `~/Projects/lore-dungeon/coach` created; `docs/plan.md` (architecture, D1 schema, slices C0–C11, Lore Online needs: code + PKCE, ES256 id_token, JWKS, signed delete webhook) and `content/` drafts (Big Five items EN/HU/DE, suggestions, crisis pointers) wait for the owner. Updated: [[lore-dungeon-coach]].

## [2026-11-29] update | Coach choices answered (Coach session)
- Owner: Cloudflare Email Sending first (Resend fallback), app-level encryption of free text, weekly check-in reminder only, 4-week start programme in v1 (texts drafted EN/HU/DE). Coach plan §5 now follows Lore Online's contract v1.5 §13. Updated: [[lore-dungeon-coach]].

## [2026-11-29] update | Coach plan approved, C0 done (Coach session)
- Owner approved `docs/plan.md`. C0 built and independently reviewed: Worker (Hono JSX), EN/HU/DE, strict CSP, crisis box, D1 migration 0001, 20 tests. Next: C1 sign-in with the dev stub. Updated: [[lore-dungeon-coach]].

## [2026-11-29] update | Coach C1 done (Coach session)
- Coach signs in with the Lore Dungeon account (contract v1.5 §13): dev stub, ES256 token checks, 1-day sessions with sva, sign-out through Lore Online's logout, Coach's own consent, settings; independently reviewed; tested end to end against Lore Online's local A2. Repo pushed to GitHub (ImAHungover/lore-coach). Updated: [[lore-dungeon-coach]].

## [2026-11-30] update | Coach C2 done (Coach session)
- My data: JSON export, printable page, delete Coach data; `/api/lore-events` (app.data_delete, account.deleted, account.signed_out) tested with stub-signed events; hourly clean-up in one 15-minute cron; independently reviewed. Next C3 (Big Five test). Updated: [[lore-dungeon-coach]].

## [2026-11-30] update | Coach: workflow skills taken over from Lore Bomber (Coach session)
- coach-code, coach-ux, coach-review (coach-reviewer on Opus, high effort), coach-release, coach-docs in the Coach repo; commit, push and deploy now wait for the owner's word, as in Lore Bomber. Not yet committed in the Coach repo.

## [2026-11-30] update | Morning check (Morning status session)
- Since yesterday's runs the sessions logged: Lore Bomber 0.19.1 (deeper explosion), JetBrains Mono, menus in columns and quick quit, released as 0.20.0; Lore Online the quick quit (contract v1.4, add-on 0.8.0), the web font and switches to 0.19.1 and 0.20.0; the knowledge session the website, Coach and the one-account decision; the Coach session C0–C2. No new raw notes.
- Not yet recorded, now ingested: Lore Online's account slices (plan A0–A8 and contract v1.5 approved, A1 done, A2 and A4 built; 10 commits not pushed, nothing deployed, later A4 changes uncommitted). New: [[lore-online-account-plan]]. Updated: [[lore-online]], [[one-lore-dungeon-account]], [[stats-pages]] (0.19.1 live test, quick quit on 0.20.0, web font, A3), [[index]].
- Lore Chess: `8e37863` (JetBrains Mono, Bomber's menu columns; pushed, not released, still 1.11.0) added to [[lore-chess]].
- Stale, not changed: the Coach session's last entry says its workflow skills are not yet committed; they are (`ec534a4`, pushed). Bomber's roadmap still has "Copy add-on 0.7.1" open, though 0.20.0 ships add-on 0.8.0, which includes 0.7.1.

## [2026-11-30] update | Stats pages tracker refreshed, morning (Morning status session)
- Header date 2026-11-30. Add-on 0.7.1 row set to done (in add-on 0.8.0, Bomber 0.20.0); friends test, 0.19.0 match and later-starts rows updated. New rows: quick quit (done), a 0.20.0 co-op-quit-then-1v1 check for the owner (to do), web font (done), Lore Dungeon account A3 for /stats (in progress).

## [2026-11-30] update | Coach: C3 Big Five test built (Coach session)
- Test (5 pages, stored only when finished), results with bands, history with language and HU/DE not-validated notes; reviewed by coach-reviewer (Opus, high): fixed, then ready. Not committed in the Coach repo yet. Updated: [[lore-dungeon-coach]].

## [2026-12-01] update | Morning check (Morning status session)
- Since yesterday's run the sessions logged only Coach C3 (Coach session). No new raw notes. Lore Chess (1.11.0) and Lore Bomber (0.20.0): no new commits.
- Not yet recorded, now ingested: Lore Online A4 review fixes (`810dee2`), admin Delete player sends events at once (`0322574`, found by Coach's test), **A3 account page built and reviewed** (`fae81ca`, `a48a351`; `/stats` accepts the account session). 13 commits ahead of origin, nothing deployed. Updated: [[lore-online]], [[lore-online-account-plan]], [[stats-pages]], [[one-lore-dungeon-account]].
- Stale, not changed: the Coach session's C3 entry says "not committed in the Coach repo yet"; it is (`6dc6a70`, pushed).

## [2026-12-01] update | Stats pages tracker refreshed, morning (Morning status session)
- Header date 2026-12-01. Account row (A3 built, 13 commits not pushed, nothing deployed) and the Bomber Google-check row updated. New row: retire the stats page's own older sign-in once the account session is live (to do).

## [2026-12-02] update | Lore Online: website forms, one privacy policy, docs (Lore Online session)
- A5 (website waiting list and enquiries, contract §14 v1.6), A6 (one privacy policy EN/HU/DE, approved by the owner; record of processing) and A7 (docs) built and reviewed. Waiting list kept 24 months after joining (owner). Coach's full privacy section staged until Coach opens.
- Not pushed (23 commits ahead), not deployed. Next: A8 release.

## [2026-12-02] update | Lore Online: the Lore Dungeon account and website forms deployed (Lore Online session)
- Worker `3d558f43` live: JWKS, `/v1/oauth/*`, `/account`, app events, the website forms (`/v1/site/*`, Turnstile on) and the new privacy policy (EN/HU/DE, 2026-12-02; the games show the policy notice). Migrations 0008–0010 applied; the owner set the signing key and the Turnstile secret.
- Next: a real account sign-in; the website switches its forms to `/v1/site/*` (contract §14), then Supabase is retired; Coach's client secret and privacy section when Coach opens.

## [2026-12-02] update | Lore Online: hand-off for the website's forms (Lore Online session)
- What the site must change to use Lore Online's forms (Turnstile site key, endpoints, manage link in the URL fragment, error texts, privacy link) and the checks before retiring Supabase: `~/Projects/lore-dungeon/lore-online/docs/website-forms-handoff.md`. For the session that builds the site.

## [2026-12-03] update | Coach: C4 suggestions built, privacy section approved (Coach session)
- Suggestions on the results page from the owner's draft Markdown (strict build, fingerprint test); reviewed by coach-reviewer (Opus, high): fixed, then ready. Coach's section of the shared privacy policy approved by the owner (full version) on 2026-12-02 and staged by Lore Online until Coach opens. C4 not yet committed in the Coach repo. Updated: [[lore-dungeon-coach]].

## [2026-12-03] update | Morning check (Morning status session)
- Since yesterday's run the sessions logged: Lore Online A5–A7, the A8 deploy (Worker `3d558f43`) and the website-forms hand-off; Coach C4 and its privacy section. No new raw notes. Lore Chess (1.11.0) and Lore Bomber (0.20.0): no new commits.
- Not yet recorded, now ingested: the owner's sign-in on `/account` works (`1d428fa`); Lore Online `main` is pushed (even with origin); the account session is live on `/stats`; the website's forms switch is still open. Updated: [[lore-online-account-plan]], [[lore-online]], [[stats-pages]], [[one-lore-dungeon-account]], [[lore-dungeon-website]], [[index]].
- Stale, not changed: Lore Online's `docs/account-plan.md` "A8 release steps" still says production has migrations 0008–0010 not applied and no signing key or Turnstile secret, under the note that they were done (warning added on [[lore-online-account-plan]]). The Coach session's C4 entry says C4 is not committed; still true (10 files modified in the Coach repo).

## [2026-12-03] update | Stats pages tracker refreshed, morning (Morning status session)
- Header date 2026-12-03. Account row set to done (deployed 2026-12-02, the owner's sign-in works, pushed); older /stats sign-in and Bomber Google-check rows re-checked. New rows: switch the website's forms to Lore Online, then retire Supabase (to do); A8 step 5 live form post from loredungeon.com (to do).

## [2026-12-03] update | Lore Online web pages back to the system font (Lore Online session)
- The owner found the system font easier to read: JetBrains Mono and `/fonts/` removed (`ef0b19e`, review fixes `bde5b0d`), committed locally, not pushed or deployed. Updated: [[lore-online]], [[stats-pages]].

## [2026-12-03] update | Coach: C5 gratitude journal and encryption (Coach session)
- Journal per day with edit/delete and day navigation; journal text encrypted (AES-GCM, HKDF per account, `v1:` values); export decrypts and marks unreadable rows. Reviewed by coach-reviewer (Opus, high): fixed, then ready. Not yet committed in the Coach repo. Updated: [[lore-dungeon-coach]].
- Later: deployed (Worker `0f0f9bdd`), checked live on both hosts (system font, no @font-face, no font-src, `/fonts` 404), pushed. Updated: [[lore-online]], [[stats-pages]].
- The owner signed in on `/account` again after the deploy: works with the system font.

## [2026-12-03] update | Coach: C6 thought record (Coach session)
- 7-column CBT thought record, encrypted, with strongest-feeling trend; reviewed by coach-reviewer (Opus, high): fixed, then ready. Not yet committed in the Coach repo. Updated: [[lore-dungeon-coach]].

## [2026-12-03] update | Coach: C7 programme and "your week" (Coach session)
- 4-week start programme (progress only stored) and a read-only weekly look-back page; reviewed by coach-reviewer (Opus, high): fixed, then ready. Week 4 draft texts reworded to promise no reminders before C8. Not yet committed in the Coach repo. Updated: [[lore-dungeon-coach]].

## [2026-12-03] update | Coach: C8 reminders and calendar files (Coach session)
- Reminders page (gratitude, weekly check-in, Big Five retake every 3 months, own reminders) and `.ics` calendar files with a time zone computed per account; reviewed by coach-reviewer (Opus, high): fixed, then ready. No email yet (C9). Not yet committed in the Coach repo. Updated: [[lore-dungeon-coach]].

## [2026-12-03] update | Coach: C9 email reminders (Coach session)
- Email reminders: confirmed address (double opt-in, encrypted), 15-minute cron sender, one-click unsubscribe, programme-day reminders. Q1 decided by the owner: Cloudflare Email Sending on Workers Paid (upgrade before go-live), no new processor. Reviewed by coach-reviewer (Opus, high): fixed, then ready. Not yet committed in the Coach repo. Updated: [[lore-dungeon-coach]].
- Coach C10: Coach's production client secret made (owner's file `~/.lore-online/coach-client-secret.txt`, never printed), its hash in `env.production` ACCOUNT_CLIENTS (`3081046`), deployed as Worker `b89297c9`, checked live (the real secret passes the client check, a wrong one gets 401), pushed. Coach's own go-live (C11) sets the secret in Coach.

## [2026-12-03] update | Coach: C10 real Lore Online sign-in (Coach session)
- Sign-in, sign-out, silent sign-in and the app events (signed out everywhere, delete my data) tested against Lore Online's current code locally; Coach's production client secret made and deployed by the Lore Online session. Reviewed by coach-reviewer (Opus, high): ready after minor fixes (sign-in rate limit, consent after a deletion, fail closed on missing config). Rate-limit namespace_id 1001 is Coach's. Production sign-in waits for C11. Not yet committed in the Coach repo. Updated: [[lore-dungeon-coach]].

## [2026-12-03] update | Coach: slice C10a planned (Coach session)
- UX review of Coach's signed-in pages: the home was a row of buttons with no status. Designed a Today dashboard, month calendar, history with filters, read-only entry views with previous/next, and top-bar / phone-tab navigation (Figma drafts, then a working trial with sample data). The owner made it slice C10a before go-live (C11). Nothing new stored. Updated: [[lore-dungeon-coach]].

## [2026-12-03] update | Coach: C10a home, calendar, history and entry pages done (Coach session)
- Signed-in home is now "Today" (what is due and done, week strip, recent, coming up); month calendar with planned reminders; history with type and month filters; read-only thought-record view with Older / Newer; new top bar and phone tab bar. Read only, nothing new stored. Reviewed by coach-reviewer (Opus, high): ready after fixes (the tab title showed entry text; reads past 500 rows; filters). Known limit: "show older" can skip part of a day at 250+ entries a day. HU/DE wording waits for the owner. Not yet committed in the Coach repo. Updated: [[lore-dungeon-coach]].

## [2026-12-03] update | Coach: C10a committed and pushed (Coach session)
- Commit aa734cd on `ImAHungover/lore-coach` main; also: My results in the top bar, Tools grouped (Write, Grow, Know yourself, Reminders). Next: C11 go-live. Updated: [[lore-dungeon-coach]].
- `/token` rate limits reworked after Coach's C10 review (`c13a5f0`, review fixes `34b311c`, `cf41511`, `384f180`; three Opus reviews): the client check comes first and only its failures count per address (30/min); issued tokens count per app (600/min, checked before the code is used); codes per account at `/authorize` (10/min, 200/day, over it the app gets `error=temporarily_unavailable`). Contract v1.6 note. Deployed as Worker `959a6460`, checked live, pushed; Coach told.

## [2026-12-04] update | Morning check (Morning status session)
- Since yesterday's run the sessions logged: Lore Online system font (deployed `0f0f9bdd`), Coach's production client secret (`b89297c9`) and the `/token` rate limits (`959a6460`); Coach C5–C10a (committed `aa734cd`, pushed). No new raw notes. Lore Chess (1.11.0) and Lore Bomber (0.20.0): no new commits.
- Not yet recorded, now ingested: the `/token` rate limits on [[lore-online]]; Coach's uncommitted contract v1.6 adaptation (6 files modified in the Coach repo, `docs/plan.md` 2026-12-03 evening) on [[lore-dungeon-coach]].
- Stale, not changed: the Coach entries for C5–C9 and C10 say "not yet committed in the Coach repo"; they are (`22e457c`…`52c5add`, pushed). The Coach C5 entry also holds a Lore Online bullet (system font deploy `0f0f9bdd`) that belongs to the Lore Online font entry.

## [2026-12-04] update | Stats pages tracker refreshed, morning (Morning status session)
- Header date 2026-12-04. JetBrains Mono row marked as replaced; friend test, Bomber Google-check, older /stats sign-in and website-forms rows re-checked (no change). New rows (done): web pages back to the system font (`0f0f9bdd`), Coach's production client secret (`b89297c9`), `/token` rate limits per app (`959a6460`).

## [2026-12-04] update | Lore Bomber: game text to the system font, like Lore Online's web pages (Lore Bomber session)
- On the user's word ("check with online and apply that font"): SystemFont with Lore Online's stack, JetBrains Mono removed, menu grid measured in pixels. Built and checked (all checks pass, Mac pictures on Forward+ and OpenGL); not committed, not released; Windows, Linux and 4K not seen.

## [2026-12-04] update | Lore Bomber: system font committed and pushed `be061af` (Lore Bomber session)
- Review (Opus, high): ready, 5 minor, fixed or noted. Not released.

## [2026-12-04] review | Coach progress reviewed (knowledge session)
- C0–C10a built and reviewed (20 commits, 257 tests); v1.6 adaptation reviewed but not committed; next C11 go-live. Q1 means Workers Paid ($5/month) for reminder emails, the first paid item. DPIA not started; HU/DE content and wording checks wait for the owner. Coach page intro condensed into a Status section. Updated: [[lore-dungeon-coach]].

## [2026-12-04] update | Shared font rule (Lore Online session)
- Text in the player's system font in the games and on Lore Online's pages; sign-in codes in a monospace system font (Lore Online add-on 0.8.1, the web code box). The old-scroll fonts line replaced. Updated: [[lore-dungeon]].

## [2026-12-04] update | Lore Bomber: add-on 0.8.1 copied in (Lore Bomber session)
- From lore-online `7708871` on the user's "Copy it in"; checks pass; uncommitted in Bomber, not released.

## [2026-12-04] update | Lore Bomber: add-on 0.8.1 pushed `11a7f58` (Lore Bomber session)
- Not released; the next release carries the system font and 0.8.1.

## [2026-12-04] update | Lore Bomber: 0.20.1 released (Lore Bomber session)
- `4fa56e3`, tag v0.20.1, on the user's "release it": system font, add-on 0.8.1, new store pictures. All channels verified; image `bomber-0.20.1-4fa56e3` pushed and handed to Lore Online; waiting for their switch.

## [2026-12-04] release | Production on Lore Bomber 0.20.1 (Lore Online session)
- Edgegap `bomber-0.20.1-4fa56e3` (test start READY in 8 s; 0.20.0's version deleted, `reference-0.1.0` kept), minimum client 0.20.1, Worker 3a9b9a5a (1f50005); version gate checked on both hosts. No match played on it yet. Updated: [[lore-online]].

## [2026-12-04] update | Lore Bomber: 0.20.1 live online (Lore Bomber session)
- Lore Online switched to `bomber-0.20.1-4fa56e3` (Worker `3a9b9a5a`, minimum client 0.20.1, 0.20.0 refused). No real match on 0.20.1 yet.

## [2026-12-04] release | Privacy policy with Coach's section (Lore Online session)
- Coach is live, so `/privacy` (EN/HU/DE, dated 2026-12-04) now holds Coach's own section, approved by the owner; Coach's D1 jurisdiction `eu` checked; the log-line check stays with Coach. Worker 62f5fe9f (a6f3e04). Games show their policy-change notice. Updated: [[lore-online]], [[lore-dungeon-coach]].

## [2026-12-05] update | Morning check (Morning status session)
- Since yesterday's run the sessions logged: Lore Bomber system font, add-on 0.8.1 and **0.20.1 released and live online** (Worker `3a9b9a5a`); Lore Online's shared font rule, the 0.20.1 switch and the privacy policy with Coach's section (Worker `62f5fe9f`); a knowledge-session Coach review. No new raw notes. Lore Chess (1.11.0): no new commits.
- Not yet recorded, now ingested: **Coach C11 go-live 2026-12-04** (`43a2fb2`, version 97cfa63c), the calendar fix (`bcc3175`, deployed), the tool hints (`a16aa25`, pushed, not deployed) and the v1.6 adaptation commit (`452c1a2`); Lore Online's 2026-12-04 items on its page (the Lore Online session's two log entries name [[lore-online]] and [[lore-dungeon-coach]] as updated, but those commits changed only `log.md`) and the DE/HU privacy wording fix `2cc61ae` (deploy not recorded). Created: [[coach-repo-docs]]. Updated: [[lore-dungeon-coach]], [[lore-online]], [[index]].
- Flagged, not changed: an uncommitted edit in `wiki/projects/lore-dungeon-website.md` puts a stray "Ļ" before the `# Lore Dungeon website` heading (not from this session; left out of this commit). The Coach page's "stays coming soon on loredungeon.com until Coach opens" is now out of date while the website is not built.

## [2026-12-05] update | Stats pages tracker refreshed, morning (Morning status session)
- Header date 2026-12-05. Rows re-checked and updated for production on Bomber 0.20.1 (friend test, stages 8–12, quick-quit check), Coach's go-live (client secret, v1.6 adaptation committed `452c1a2`); website-forms, A8 step 5, older /stats sign-in and Google-check rows re-checked (no change). New rows: Bomber 0.20.1 release (done), production switch to 0.20.1 (done), privacy policy with Coach's section (done; DE/HU fix `2cc61ae` deploy not recorded), play a real match on 0.20.1 (to do), Coach live checks with a real account (to do).

## [2026-12-05] update | Coach: C12–C14 planned (values, quarterly goals, personal shield) (Coach session)
- Owner asked for more self-awareness tooling and chose values, quarterly goals with tracking, and the personal coat of arms (a values-clarification exercise, not a validated test). Planned as slices C12–C14 in Coach `docs/plan.md` §6.2 with open choices Q7–Q11; not started. Updated: [[lore-dungeon-coach]].

## [2026-12-05] update | Coach: C12 values built and reviewed (Coach session)
- Values page, weekly check, Today/week/history wiring, export and delete; consent text v2 names values and religious or philosophical beliefs. Review: fix first, then ready after fixes. Not committed or deployed; deploy waits for Lore Online to publish the updated Coach privacy section and the owner's choice on v1-consent accounts. Updated: [[lore-dungeon-coach]].

## [2026-12-05] update | Coach: C13 quarterly goals built and reviewed, C12 pushed (Coach session)

## [2026-12-05] update | Coach: C13 pushed, C14 personal shield built and reviewed (Coach session)
- C13 committed and pushed (2c26817). C14 mockups approved ("Build it like this"); `/shield` built with strengths texts as a new owner-checked draft; independent review ready after minor fixes, all fixed. Not committed or deployed. Updated: [[lore-dungeon-coach]].

## [2026-12-06] update | Morning check (Morning status session)
- Since yesterday's run: Lore Chess (1.11.0), Lore Bomber (0.20.1) and Lore Online have no new commits or doc changes; no new raw notes. Only the Coach session worked (C12 values `9b80010`, C12 deploy decisions `1358493`, C13 goals `2c26817` pushed; C14 shield built, uncommitted), and it recorded all of it on [[lore-dungeon-coach]]. Nothing to ingest.
- Stats pages tracker refreshed: header date 2026-12-06, open rows re-checked (no change); new row: Lore Online publishes the updated Coach privacy section before Coach deploys C12–C14 (to do).
- Flagged, not changed: the stray "Ļ" before the `# Lore Dungeon website` heading is still an uncommitted edit (not from this session; left out of this commit). The Coach C13 log entry above has a heading but no body.

## [2026-12-06] update | Coach: C14 personal shield committed and pushed (c6837bd, not deployed) (Coach session)

## [2026-12-06] update | Coach: C14 review gaps closed and pushed (aa2cb08, not deployed) (Coach session)

## [2026-12-06] update | Lore Online: Coach privacy section C12–C14 live (Lore Online session)
- `/privacy` EN/HU/DE dated 2026-12-06 with Coach's values, quarterly goals and shield (commit `419a1d5`, Worker `c303cf28`), approved by the owner, HU/DE checked by the Coach session. Updated: [[lore-online]]. Not changed: the C12–C14 row on [[lore-dungeon-coach]] (Coach session's page) still says Lore Online must publish first.

## [2026-12-06] update | Coach: C12–C14 (values, goals, shield) and tool hints deployed (7744535, Worker f686fb9e) (Coach session)
