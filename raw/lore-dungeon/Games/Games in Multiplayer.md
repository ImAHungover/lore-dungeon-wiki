
Needs a multiplayer backend engine to enable game types, online tournaments, and coop sessions based on the game type
Based on the game type, we should be able to define rooms with room times and allow access for friends or other players. So it can be public or closed to known people. 
We can define game rooms based on game types and expected player numbers.
	Chess:
	 
	1 player can create 1-4 Game rooms (as chess can be slow)
	room types :
	- 1vs1 - 1st player vs 2nd player
	- Tournament - Every player plays with each other; the top ranker wins
	- Playoff - Playoff-style game
Can the room duration be 3 days for the initial, or make it configurable, since it can depend on the game and game type? A tournament can have a maximum of 16 players, and timing matters; there should be a default configuration. It should be an invalid game or a draw on timeout
	Bomberman:
	- Co-op 2-player  
	- 1vs1 - 1th player vs 2nd player - all the enemies on the map ; they are fighting with each other and with AI enemies too.
3rd game: RPG-style / Magicka-like
Online Coop ( maybe 4 players) 

Multiplayer engine — Q&A 2026-11-17
| Question | Answer |
|---|---|
| Sign-in (shared by all games) | Guest first, accounts later (e.g. email link) |
| Where the shared room service runs | Cloudflare (Workers, Durable Objects, D1) |
| How the chess server checks moves | Godot server like Bomber (reuse the GDScript rules, no TypeScript port) |
| Which game goes online first | Lore Bomber |
| Managed host for Godot game servers | Edgegap |
| Handover from room service to game server | Signed join tokens; the server reports results back with a signed call |
| Player profile | One shared profile (name, avatar, friends) across games; stats and leaderboards per game |
| Region at the start | Europe first |
| Chat | Free text chat |
| Hosting budget at the start | Free tiers only |
| Chess ranks vs Arena | Ranks after Arena |
| Fair play | Server referee + Report button |

Online delivery — Q&A 2026-11-17
Sessions: one Claude Code session for chess, one for bomber, one new for the shared online part (3 in total).
| Question | Answer |
|---|---|
| Shared client code (sign-in, rooms, invite codes, chat, report) | Godot add-on in the online repo, copied into both games |
| Contract between sessions | Markdown protocol doc + JSON schemas |
| Bomber network transport | ENet over UDP |
| Who reviews reports | Me, via a simple admin page |
| Guest identity | Device ID + chosen display name |
| Guests on leaderboards | Yes, all players |
| Accounts after guests | Google / Apple / Discord sign-in |
| Chat rules | Word filter, rate limit, room chat only, off for guests |
| When the online session starts | Now, contract only (while Bomber builds 0.6.0) |
| Online repo name | lore-dungeon/lore-online |
| Minimum age for chat | No limit |
| Privacy in the first online release | Privacy policy, Delete my data button, chat kept 30 days |
