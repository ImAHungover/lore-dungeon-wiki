---
type: source
title: Lore Online account plan (2026-11-30)
aliases: []
tags: [source, repo, accounts]
status: stable
lang: en
created: 2026-11-30
updated: 2026-12-03
raw: "~/Projects/lore-dungeon/lore-online/docs/account-plan.md"
sources: []
related: ["[[lore-online]]", "[[one-lore-dungeon-account]]", "[[lore-online-repo-docs-2026-11-24]]"]
---
# Lore Online account plan (2026-11-30)

Code repository: `~/Projects/lore-dungeon/lore-online/`. Read by the morning status session on 2026-11-30:
git log since 2026-11-29 08:30 UTC (21 commits, `7665373` → `b858d77`), `docs/account-plan.md` and the working tree.
The Lore Online session logged its quick-quit, font and 0.20.0 switch work in the wiki, but not the account slices.

## Key points
- **Plan A0–A8** "Lore Online becomes the Lore Dungeon account" (`df99f08`), from the knowledge session's request
  ([[one-lore-dungeon-account]]); design review (Opus, high) folded in; **approved by the owner 2026-11-29** with
  contract **v1.5 §13** (ID token, JWKS, authorize/token, app events) (`739e0b6`).
- **Owner's answers:** no refresh tokens (apps keep about 7-day sessions, then re-check with `prompt=none`); new
  accounts from the website or Coach allowed with a display name; no waiting-list emails for now; account pages and
  policy in EN/HU/DE. Not asked yet, defaults stand: ES256, Turnstile on the website forms, 24-month retention.
- **A1 done** (`57fe830`, review fixes `e3fc048`): ES256 signing keys, JWKS at `/.well-known/jwks.json`,
  `tools/make-signing-key.mjs`, key runbook. Not deployed; the production key is not set.
- **A2 built** (`2ce2ac2`, review fixes `fe70a5f`): `/v1/oauth/authorize`, `/token`, `/logout`, browser session,
  name and consent pages EN/HU/DE, per-app IDs, migration 0008. The review found a critical bug (real browsers
  could not finish a provider sign-in), fixed. Coach's dev client on port 8789 is in the local client list.
- **A4 built** (`b858d77`, 2026-11-30 07:27): signed app-events outbox (migration 0009) on Delete my data,
  inactivity, admin deletion, per-app delete and sign out everywhere; retried with back-off, given up after 7 days
  with an owner alert. The plan header lists review fixes; further changes to A4 files are **uncommitted**.
- **Update 2026-12-01 (morning status session; commits `810dee2`, `0322574`, `fae81ca`, `a48a351`):** A4 review
  fixes committed; admin Delete player sends events at once (found by Coach's test); **A3 built** (`/account` page,
  `/stats` accepts the account session), Opus (high) review: 2 medium, 7 low, fixed. 13 commits ahead of origin, not
  deployed. The bullets below are as of 2026-11-30 morning.
- **Update 2026-12-03 (morning status session; commits `03d026b` → `5f8ccfd`):** A5–A7 built and reviewed, A6 policy
  approved by the owner; **A8 deployed 2026-12-02** (Worker `3d558f43`, migrations 0008–0010, signing key and Turnstile
  secret set by the owner); **the owner signed in on `/account` — works** (`1d428fa`); `main` is pushed (even with
  origin). Not yet: a real form post from loredungeon.com (A8 step 5); the site's changes are in
  `docs/website-forms-handoff.md` (`5f8ccfd`).

> [!warning] Stale text in the repo plan
> `docs/account-plan.md` "A8 release steps" still has the pre-release line "Production today: … migrations 0008–0010
> not applied; no `ACCOUNT_SIGNING_KEYS` or `TURNSTILE_SECRET`" right under the "Done 2026-12-02" note. The Done note
> and the commits say the release happened. Left for the Lore Online session to fix.
- **Not done (2026-11-30):** A3 (`/account` page; `/stats` will use the same session), A5 (website forms API), A6 (one privacy
  policy), A7 (docs), A8 (release: secrets, migration, deploy).
- **Waiting on the owner:** `main` is **10 commits ahead of origin** (not pushed); nothing of A1–A4 is deployed.
  `docs/request-2026-11-29-lore-dungeon-account.md` and `docs/request-2026-11-26-google-online-check.md` are untracked.
