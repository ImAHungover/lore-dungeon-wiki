---
type: decision
title: Coach build stack
aliases: [Coach stack]
tags: [architecture, coach]
status: superseded
lang: en
created: 2026-11-29
updated: 2026-11-29
sources: ["[[coach-note]]"]
related: ["[[lore-dungeon-coach]]", "[[lore-dungeon-website]]"]
supersedes: []
---
# Coach build stack

> **Superseded 2026-11-29 by [[one-lore-dungeon-account]]** (one account on Lore Online, Coach on Cloudflare).

## Context
[[lore-dungeon-coach]] stores very personal data (personality results, journals) and must stay on free tiers.
[[lore-dungeon-website]] already runs on Lovable (editor) + Cloudflare Workers (free) + own Supabase (free, Frankfurt).

## Options
1. Lovable + own Supabase + Cloudflare, as a separate app (coach.loredungeon.com).
2. Pages inside the website, sharing its Supabase project.
3. A separate repo built by a Claude Code session, like the games.

## Decision (owner, 2026-11-29)
Option 1: build in Lovable, own Supabase project in the EU, hosted on Cloudflare's free tier, sign-in with Google
and email link (Supabase Auth). Private by design, EN/HU/DE, free for now.

## Consequences
- Uses the second free Supabase project slot in the organisation.
- Keeps personal Coach data apart from the website's waiting list and enquiries.
- Same deploy path as the website (Lovable → GitHub → Cloudflare Workers Builds); schema changes must also be
  applied to the production Supabase project.
