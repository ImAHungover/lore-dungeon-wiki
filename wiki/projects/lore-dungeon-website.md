---
type: project
title: Lore Dungeon website
aliases: [loredungeon.com, Lore Dungeon homepage, Lore Dungeon hub]
tags: [web, brand]
status: draft
lang: en
created: 2026-11-29
updated: 2026-12-03
sources: ["[[website-note]]"]
related: ["[[lore-online]]", "[[stats-pages]]"]
uses: []
depends_on: []
part_of: ["[[lore-dungeon]]"]
---
# Lore Dungeon website

The front door of [[lore-dungeon]] on **loredungeon.com**: one site that binds the parts together and lets
people navigate to each of them ([[website-note]]). Needed; refined 2026-11-29 (decisions below); not built yet.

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

## Decisions (Q&A 2026-11-29)
Also kept in the sheet [Lore Dungeon website — sections and open questions](https://claude.ai/artifact/NeoGCroYcCmMwq9Qmew1yW) (checked identical 2026-11-29).

| Topic | Decision |
|---|---|
| Builder and hosting | A site builder: **Lovable**. `loredungeon.com` points to it; `online.loredungeon.com` stays with [[lore-online]] |
| Languages | **English, Hungarian and German** |
| Areas not built yet | **"Coming soon" page with a waiting list** (email sign-up) for books, toys and Coach |
| Game pages | **Screenshots and features**, **downloads**, **live leaderboards** (no release notes) |
| Sign-in | **None on the site for now**; players use `/stats`; one shared account later, with Coach or the shops |
| Look | ~~Dungeon style, toned down~~ → **changed 2026-11-29: minimalist black and white**, the Lore Dungeon logo, a **monospace / terminal** font (Consolas where installed, a free web font such as JetBrains Mono otherwise) |
| Waiting list storage | **Lovable's own database**, with a privacy note on the site |
| Home page | **Lore Dungeon as a whole**: brand and motto first, four equal sections |

## What it needs (checked 2026-11-29)
- **Live leaderboards:** the room service's `GET /v1/leaderboards/{game}/{board}` needs no sign-in, but it sends
  **no CORS headers**, so a browser on `loredungeon.com` cannot read it yet. Either Lore Online allows
  `loredungeon.com` (a small change, its contract and repo) or the site fetches the boards server-side.
- **Domain:** `loredungeon.com` is on Cloudflare (DNS and registrar); Lovable needs the root domain's DNS records
  pointed to it, without touching `online.loredungeon.com`.
- **Waiting list:** email addresses are personal data: a privacy note, a clear purpose, and a way to unsubscribe
  and be deleted. Lovable's privacy page and the Lore Online policy should not contradict each other.
- **Content to hand over:** logo, fonts, each game's store text and images from `docs/store/`, install links
  (itch.io, Homebrew, Scoop, AppImage), Coach and shop descriptions from the wiki.
- **Cost:** Lovable builds use workspace credits; hosting a custom domain may need a paid plan (to check).

## Build (Lovable)
- Project created 2026-11-29 in the free Lovable workspace: [editor](https://lovable.dev/projects/cec5bc3e-d8a0-4823-a3b6-6d607a7176fd),
  [preview](https://id-preview--cec5bc3e-d8a0-4823-a3b6-6d607a7176fd.lovable.app). Driven from the knowledge
  session through the Lovable connector; visual tweaks in the Lovable editor.
- Brief sent in plan mode; Lovable's plan (`.lovable/plan.md`): routes per language (`/en`, `/hu`, `/de`), game
  pages with downloads and copy buttons, Bomber leaderboards fetched **server-side** with a 60 s cache (so no CORS
  change needed), a `waitlist_signups` table with consent and an unsubscribe token, translations in one JSON file
  per language. The owner approved the plan in the editor; Lovable built the pages, the waiting list (Lovable Cloud) and the translations, but **the free credits ran out before testing**. The owner then asked for a minimalist black-and-white look with the logo and a monospace font (2026-11-29).
- Owner upgraded the Lovable plan (2026-11-29). **Restyle done** (Lovable, 2026-11-29 15:41 UTC): black and white,
  JetBrains Mono everywhere, 1px borders, inverting buttons, `$` prompt copy boxes, blinking cursor after the motto,
  a `BrandLogo` placeholder ("LORE DUNGEON") waiting for the real logo; dungeon photo removed. Lovable tested
  `/en`, `/hu`, `/de`, phone layout, all game pages and the waiting list (sign-up and delete): all fine.
- **Open:** the live Bomber leaderboards show "The records are temporarily unavailable." — the server-side fetch
  from Lovable to `online.loredungeon.com` failed; cause not known yet (to check with Lore Online: blocked
  request, user agent, or Cloudflare protection). The logo upload from the knowledge session is blocked by its
  network allowlist, so the owner attaches the logo in the Lovable editor.

## UX review (knowledge session, 2026-11-29)
From the home page screenshot and the site's code (no browser was available for other pages). Owner's new rule:
**mostly black and white, some colour allowed** (2026-11-29).
1. Real logo and game imagery: the wordmark appears twice on the home page; game pages show an "image pending"
   box and generic icons (bomb, chess knight). Use the logo, each game's app icon and the store screenshots
   from each repo's `docs/store/`.
2. Button hierarchy: every button and all four nav items are outlined boxes, so nothing is primary. Make the one
   main action per page filled white; nav as plain text links with an underline for the current page.
3. One accent colour, used sparingly (proposed: amber, close to the games' gold) for "available now", the main
   action's hover, focus rings and leaderboard top 3 — everything else stays black and white.
4. Available vs coming soon: three of four home cards are "coming soon"; mark Games as live (accent) and dim the
   coming-soon cards slightly; "Enter the dungeon" should go to Games.
5. Leaderboards: they do not load yet; show the section only once they do, or a quiet line, not an error box.
6. Waiting list: the manage link appears once on screen and is easy to lose; add a copy button and say to save it.
7. Readability: small uppercase labels at ≥ 12 px; grey secondary text at least 4.5:1 contrast; monospace is fine
   for short text, keep paragraphs short.

**Applied (2026-11-29, sent to Lovable by the knowledge session):** accent chosen: amber `#FFB000`. The wiki logo and
the two game marks (`chess/assets/brand/lore_chess_mark.png`, `lore-bomber/assets/brand/lore_bomber_mark.png`) were
traced to SVG (file uploads to Lovable are blocked from Claude's sandbox) and added as `src/assets/brand/`
lore-dungeon-logo, lore-dungeon-mark (maze only: header and favicon), lore-chess-mark and lore-bomber-mark (amber
spark). Fixes 2–7 sent in the same request. Done and checked the same day: logo in the hero, maze mark in the
header, game marks on game cards and pages, plain-text nav with amber underline, one filled "Games" button, amber LIVE badge.
**More colour (owner, 2026-11-29: "simple navigation is not enough"):** one colour per area on a black-and-white base:
Games amber `#FFB000`, Books blue `#4DA3FF`, Toys coral `#FF5C7A`, Coach mint `#3DDC97`; Lore Chess gold `#E8C170`.
Used for nav squares and the filled active tab, card top bars and icons, area page header strips and main buttons,
leaderboard top 3, and a four-colour footer key. Logo stays black and white.
**Software area added (owner, 2026-11-29):** fifth menu item and home card "Software" (violet `#A78BFA`, marked
available): custom mobile apps, web apps and AI solutions built to order. Page `/$lang/software` with three service
blocks, a four-step "how we work" (talk, plan, build, run), a link to the games as own work, and an enquiry form stored
in the Lovable Cloud table `software_enquiries` (insert only, no public read). No invented clients or prices.
Open: who answers enquiries and how they are notified; how this relates to [[resultlab-website]].

## Hosting (decided 2026-11-29: completely free tier)
Owner's choice: **Cloudflare Workers (free) for the site, own Supabase (free) for the data**; Lovable stays the editor.
- Supabase project `lore-dungeon-website` (ref `fwktynkvgnescqnzskdy`, eu-central-1, https://fwktynkvgnescqnzskdy.supabase.co),
  created 2026-11-29 with the two schema files (waiting list, software enquiries). No data moved (only test entries existed).
- The code already reads `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` at run time; Lovable added `wrangler.jsonc`
  (Worker `lore-dungeon-website`, `.output/server/index.mjs`, assets `.output/public`, nodejs_compat) and `DEPLOY.md`.
- Path: Lovable → GitHub sync → Cloudflare Workers Builds (build `npm run build`, deploy `npx wrangler deploy`) →
  custom domains loredungeon.com and www (online.loredungeon.com untouched).
- Lovable preview keeps using Lovable Cloud; every new schema file must also be applied to the production Supabase.
- Risk: free Supabase projects pause after a week of too little database activity; a quiet waiting list could pause it.
- **Live 2026-11-29:** loredungeon.com and www.loredungeon.com serve the Worker (custom domains); email (MX/SPF/DKIM)
  and online.loredungeon.com unchanged. Checked: home, games and privacy pages load. Open: form test against the new
  database; privacy note still says "Lovable Cloud database" and lacks contact/publisher details. Store screenshots still need attaching in the Lovable editor by hand.

## Open questions
- The motto on the site: "wise things for wise people"?
- German texts: who writes or checks them?
- Which Lovable workspace and plan; who keeps the site updated when a game is released?

## Data move (decided 2026-11-29)
Per [[one-lore-dungeon-account]]: the waiting list and software enquiries move to Lore Online (Cloudflare D1); the
website keeps Lovable and calls Lore Online over HTTPS; the Supabase project `lore-dungeon-website` is retired once
the move works. Until then it stays in use.
- 2026-12-02: Lore Online's side is live (`/v1/site/*`, Turnstile on). What the site must change (Turnstile site key,
  endpoints, manage link after `#`, error texts, privacy link) is in Lore Online's `docs/website-forms-handoff.md`
  ([[lore-online]]). The site has not switched yet; Supabase is still in use.
