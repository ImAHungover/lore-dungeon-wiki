
Need a webpage for individual players to check stats 

- Individual player stats page
	- played matches
	- death stats (which map, which stage)
	- scores/rank
	- accessible post login/registration
	- spent time

Player stats — Q&A 2026-11-22
| Question | Answer |
|---|---|
| Where | Web page on loredungeon.com + a link from the game's Lore Online panel |
| Which games count | Online matches + offline games uploaded from the game |
| Offline results | Stats only (marked offline), not on leaderboards |
| Death stats | Per map and stage; what killed you; death heat map on the arena |
| Rank | Leaderboard position; best scores; 1v1 record |
| Who can see it | Only the player, after sign-in |
| Time spent | Per mode (solo, co-op, 1v1, Battle) |
| History | All time as totals; match-by-match list for the last 90 days |
| Offline upload | Automatically when signed in; kept and sent later when offline |
| Languages | English + Hungarian |
| Lore Chess later | Same page, one tab per game |
| Extras | Nothing more for now |

Remaining questions — Q&A 2026-11-22
| Question | Answer |
|---|---|
| Offline couch games | Counted for the signed-in player only, marked as couch; player 2 stays anonymous |
| Which step | Both stats pages now, before Lore Chess online |
| How the pages are built | Served by the room-service Worker (like /admin and /privacy) |
| Admin alert threshold | Two levels: 70% warning, 90% urgent |
| Charts | A small chart library (e.g. uPlot or Chart.js) bundled with the pages |
