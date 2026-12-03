---
type: decision
title: One Lore Dungeon account on one stack
aliases: [Lore Dungeon account, shared account]
tags: [architecture, accounts, privacy]
status: accepted
lang: en
created: 2026-11-29
updated: 2026-12-03
sources: ["[[coach-note]]", "[[lore-online-account-plan]]"]
related: ["[[lore-online]]", "[[lore-dungeon-coach]]", "[[lore-dungeon-website]]"]
supersedes: ["[[coach-build-stack]]"]
---
# One Lore Dungeon account on one stack

## Context
Games (via [[lore-online]]), the website ([[lore-dungeon-website]]) and [[lore-dungeon-coach]] each needed sign-in
or data. Lore Online already runs guest and full accounts with Google and Discord sign-in, linking, the game
confirm code, privacy policy, Delete my data and an admin page on Cloudflare Workers + D1 (free tier). Coach had
been planned on Lovable + its own Supabase with its own accounts; the website stores its waiting list and
enquiries in Supabase.

## Options
1. Separate accounts per app (previous plan).
2. One account on Supabase Auth: games would have to move their accounts; sign-in tied to a pausing free database.
3. One account on Lore Online (Cloudflare) for everything.

## Decision (owner, 2026-11-29)
Option 3: **Lore Online becomes the Lore Dungeon account service and everything runs on Cloudflare.**
| Topic | Decision |
|---|---|
| Sign-in | Google and Discord; Apple later |
| Coach | Built by a Claude Code session in a new repo (Workers + D1), at coach.loredungeon.com |
| Website data | Waiting list and enquiries move to Lore Online; the website's Supabase project is retired afterwards |
| Existing accounts | Game accounts (e.g. `Lore1#1664`) become Lore Dungeon accounts; guests stay game-only until they sign in; Coach is opt-in on first use |

## Progress
- 2026-11-30: Lore Online's plan A0–A8 approved; A1, A2, A4 built locally, not deployed ([[lore-online-account-plan]]).
- 2026-11-30 (later): A3 account page built and reviewed; still local, not pushed or deployed ([[lore-online-account-plan]]).
- 2026-12-02: A5–A8 done; deployed (Worker `3d558f43`), pushed; the owner's sign-in on `/account` works. Website forms
  live on Lore Online, waiting for the site's switch; then Supabase is retired ([[lore-online-account-plan]]).

## Design rules
- **Shared identity, separate data:** the account holds identity only; each app keeps its own D1 database keyed by
  account ID. Coach journals never sit in the games' database.
- **Web sign-in for other sites:** Lore Online sends users back only to approved addresses (loredungeon.com,
  coach.loredungeon.com), issues short-lived signed tokens and publishes the public key so apps check tokens themselves.
- **Consent per app:** the first Coach visit asks for Coach's own consent (sensitive data, GDPR special category).
- **Delete my data:** per app ("Coach data only") and for everything.
- **One privacy policy** for all apps with a Coach section, plus a short data-protection assessment for Coach.

## Consequences
- Replaces [[coach-build-stack]] (Lovable + own Supabase, own accounts, Google + email link).
- Lore Online becomes critical: if it is down, all sign-ins are down.
- Coach loses Lovable's quick building; the website keeps Lovable and calls Lore Online over HTTPS.
- Removes the Supabase pause risk and the two-free-projects limit once the website has moved.
- Account security needs the stricter care of sensitive data, kept manageable by the data split.

Sheet: https://claude.ai/artifact/4BbCUnoD2tHFjg6Nry2AtS (decisions, changes, rules, next steps; 2026-11-29)
