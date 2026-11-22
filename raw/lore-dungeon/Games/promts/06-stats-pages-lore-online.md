# Lore Online: stats pages

Read `~/Projects/knowledge/wiki/projects/stats-pages.md`, `wiki/decisions/admin-alert-email.md`
and the Lore Online page. Plan Lore Online's part:
- protocol v1 changes: a list of deaths in the result report (map, stage, cause, arena tile)
  and a signed-in endpoint for offline game uploads (unverified, rate-limited, never on leaderboards);
- the admin stats page and the player stats page, served by the room-service Worker, with a small
  chart library, English + Hungarian for the player page;
- the daily counts it needs (countries, game versions, returning players, upgrades);
- alert emails at 70% and 90% through Cloudflare Email Routing to my verified address;
- privacy policy and Delete my data for the new data.
Show me the plan and what you need from the Lore Bomber session before building.
