
- admin page with stats and diagrams:
	- player  / new players overview, reports, matches
	- daily usage
	- overview
	- spent time

Admin stats — Q&A 2026-11-22
| Question | Answer |
|---|---|
| First thing on the page | Health at a glance: today vs yesterday (players, matches, errors, free-tier use, open reports) |
| Player numbers | New players per day; active players (daily / weekly); returning players; guest → account upgrades |
| Match numbers | Matches per day by mode; match length and how they end; server start time; stage / map reached |
| Time spent | Total play time per day |
| Diagrams | Simple line and bar charts |
| Time range | Last 30 days only |
| Costs and limits | Free-tier use vs limits; estimated cost after the free tier; alert when near a limit |
| Alert channel | Both: red banner on the admin page and an email |
| Devices and versions | Game versions in use; country / region |
| Country storage | Country only, counted per day; nothing kept per player |
| Retention | Daily totals kept forever; raw match rows follow the privacy policy |
| Where to open it | Desktop and phone |

Alert email — decided 2026-11-22
- Try Cloudflare first: Email Routing on loredungeon.com, the Worker's send_email binding locked to my own verified address. Free on every plan.
- Later, if players ever need email: Cloudflare Email Sending (Workers Paid, beta) or Resend (free 3,000 a month, 100 a day).
