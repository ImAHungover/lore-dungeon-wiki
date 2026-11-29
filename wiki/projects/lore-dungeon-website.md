---
type: project
title: Lore Dungeon website
aliases: [loredungeon.com, Lore Dungeon homepage, Lore Dungeon hub]
tags: [web, brand]
status: draft
lang: en
created: 2026-11-29
updated: 2026-11-29
sources: ["[[website-note]]"]
related: ["[[lore-online]]", "[[stats-pages]]"]
uses: []
depends_on: []
part_of: ["[[lore-dungeon]]"]
---
# Lore Dungeon website

The front door of [[lore-dungeon]] on **loredungeon.com**: one site that binds the parts together and lets
people navigate to each of them ([[website-note]]). Needed; not designed or built yet (2026-11-29).

## Sections
| Section | Leads to | State of what it points to |
|---|---|---|
| **Games** | [[lore-bomber]], [[lore-chess]], later more (e.g. [[witchcraft-game]]) | Bomber 0.19.1 and Chess 1.11.0 released; downloads on itch.io, Homebrew, Scoop |
| **Books** | [[lore-dungeon-book-shop]] — later a bookstore | idea |
| **Toys** | [[lore-dungeon-toy-shop]] | idea |
| **Coach** | [[lore-dungeon-coach]] — a coaching app | idea |

## What already exists on the domain (from the wiki)
- **loredungeon.com** is owned (bought through Cloudflare Registrar for [[lore-online]], Step 2).
- **online.loredungeon.com** runs the room service, the player stats page `/stats`, `/privacy`, and the admin pages.
- Email Routing is set up on the domain for the admin alerts ([[admin-alert-email]]).
- So the root domain is free for the website, and the site can link to `/stats` and the privacy policy.

## Things to bring in (from the wiki)
- The Lore Dungeon logo (maze with a brain) and the shared game look: Uncial Antiqua and Alegreya SC fonts,
  gold highlights, dungeon scenes from [[kaykit]] art; the games' store images in each repo's `docs/store/`.
- Each game's install links: itch.io pages, `brew install --cask imahungover/tap/<game>`, Scoop, AppImage
  ([[lore-dungeon-release-pipeline]]).

## Open questions
- **Who builds and runs it:** the Lore Online session, a new session, or a site builder? Where is it hosted
  (Cloudflare, like the rest)?
- **Languages:** English and Hungarian, like the stats page?
- **Pages for ideas not built yet** (books, toys, Coach): "coming soon" pages, a waiting list, or hidden until ready?
- **Per-game pages:** screenshots, features, downloads, release notes, leaderboards?
- **Sign-in on the site:** the same Lore Dungeon account (Google, Discord) as the games and `/stats`, and later
  Coach and the shops?
- **Look:** the games' dungeon style for the whole site, or a calmer look that also fits books and Coach?
- Motto on the site: "wise things for wise people"?
