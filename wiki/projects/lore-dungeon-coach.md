---
type: project
title: Lore Dungeon Coach
aliases: [Coach, Lore Coach]
tags: [web-app, self-development]
status: active
lang: en
created: 2026-11-29
updated: 2026-12-05
sources: ["[[coach-note]]", "[[coach-repo-docs]]"]
related: ["[[lore-dungeon-book-shop]]", "[[lore-online]]"]
uses: []
depends_on: []
part_of: ["[[lore-dungeon]]"]
---
# Lore Dungeon Coach

A web app that helps people build and develop their skills and potential: content- and survey-based,
for individuals who want to evolve ([[coach-note]]). Refined 2026-11-29; plan approved 2026-11-29; **built (C0–C10a),
live since 2026-12-04 (C11) on coach.loredungeon.com** ([[coach-repo-docs]]). Repo `~/Projects/lore-dungeon/coach`, GitHub `ImAHungover/lore-coach` (public),
plan `docs/plan.md`. On loredungeon.com it stays "coming soon" with the waiting list until Coach opens.

## Status (review by the knowledge session, 2026-12-04)
20 commits, 257 tests, every slice reviewed independently (`coach-reviewer`, Opus, high effort) before it counted.
| Slice | What it gives | State |
|---|---|---|
| C0–C1 | Worker scaffold (Hono pages, EN/HU/DE, crisis box); sign-in with the Lore Dungeon account, Coach consent, settings | Done |
| C2 | My data: JSON export, printable page, delete Coach data; Lore Online events (signed out everywhere, delete) | Done, all three events tested end to end |
| C3–C4 | Big Five test (50 IPIP items, 5 pages), results with bands, history; suggestions per trait and band | Done; HU/DE items marked not validated |
| C5–C6 | Gratitude journal; 7-column thought record with feelings before/after and average change; free text encrypted per account (AES-GCM, key from `COACH_DATA_KEY`) | Done |
| C7 | 4-week programme (one task a day) and "Your week" look back | Done |
| C8–C9 | Reminders (daily, weekly, 3-monthly retake, own); `.ics` calendar files; email reminders with double opt-in and one-click unsubscribe | Done; real sending untested |
| C10 | Real Lore Online sign-in and events; production client secret made by Lore Online | Done; live with C11 (a real sign-in not yet verified) |
| C10a | Today dashboard, month calendar, history with filters, read-only entry views (owner's UX slice) | Done, committed `aa734cd` |
| v1.6 adaptation | Lore Online contract v1.6 (code check before /token, "too many sign-in tries") | Reviewed; committed `452c1a2` (2026-12-04, pushed) |
| **C11** | Go-live | **Live 2026-12-04** (`43a2fb2`, Worker `lore-dungeon-coach-production` 97cfa63c); see Go-live below |
| C12–C14 | Values (3–5, weekly "did I live by it"), quarterly goals (1–3, tied to a value, if–then plan, weekly progress, quarter review), personal shield (coat of arms from values, Big Five strengths, goals, proud moments, motto) | **Planned 2026-12-05** (owner), Coach `docs/plan.md` §6.2, choices Q7–Q11. **C12 values** pushed 2026-12-05 (9b80010, not deployed; owner: no notice needed for v1-consent accounts, own values kept, HU/DE wording confirmed). **C13 quarterly goals** pushed 2026-12-05 (2c26817, not deployed): `/goals`, weekly progress check, quarter review with carry-over, "quarter review" reminder kind (migration rebuilds `reminders`). **C14 personal shield built and reviewed 2026-12-05** (owner approved mockups; review: ready after minor fixes, all fixed); pushed 2026-12-06 (c6837bd, review gaps closed in aa2cb08; not deployed): `/shield` with 16 own symbols and 7 colours, motto, "proud" lines (pickable from the gratitude journal), strengths lines from `content/<lang>/strengths.md` (draft), one kept copy per quarter, print and SVG download (migration 0006). Before deploy: Lore Online publishes the updated Coach privacy section (now naming goals and the shield); owner checks HU/DE goals and shield texts and the strengths lines; Q8–Q11 as proposed. **Deployed 2026-12-06** (Coach 7744535, Worker f686fb9e) after Lore Online published the privacy section (419a1d5), the owner's text check, Q8–Q11 decided and the pre-deploy review (ready; its two minors fixed) |

**Changed from earlier decisions:** Q1 (owner, 2026-12-03): reminder emails go through Cloudflare Email Sending,
which sends to any address only on **Workers Paid ($5/month)**; the owner upgrades before C11. This is the first
paid item in the otherwise free-tier stack ([[one-lore-dungeon-account]]). Also decided: weekly check-in is a
reminder only (Q3), a guided 4-week programme in v1 (Q5), free text encrypted in the app (Q2). Proposed, not yet
confirmed: keep the 50 raw answers (Q4), band limits 39/60 (Q6).

**C11 checklist (from `docs/plan.md`):** upgrade to Workers Paid and onboard loredungeon.com for Email Sending,
confirm `MAIL_FROM`; D1 with `--jurisdiction eu`; coach.loredungeon.com as a custom domain (no challenge or Bot Fight
Mode on `/api/lore-events`); secrets `LORE_CLIENT_SECRET` (from `~/.lore-online/coach-client-secret.txt`, then delete
the file), `COACH_DATA_KEY`, `COACH_COOKIE_KEY`; production `vars` and rate-limit binding; Workers Logs without
headers, cookies or query strings; `docs/operations.md`; **DPIA (`docs/dpia.md`) drafted 2026-12-04, sign-off open**; Lore Online's
staged privacy copy updated; smoke test with real Discord and Google sign-in.

**Waiting for the owner:** check of the HU/DE test items (e.g. HU item 40), the
English "gender" wording (IPIP says "same sex"), suggestion and programme texts in three languages, the German
label "Probier", HU/DE names of the Tools groups, week 4 task 3 pointing at reminders; Q4 and Q6.

**Not tested yet:** real phones, Safari and Firefox, screen readers, importing `.ics` into Google/Apple/Outlook,
real email delivery and one-click unsubscribe in Gmail/Outlook, production. Known limits: "show older" can skip part
of a day at about 250+ entries of one kind; five time zones with irregular rules are exact for about six years.

## Go-live (2026-12-04)
From `docs/plan.md` ([[coach-repo-docs]]); not logged by the Coach session in this wiki.
- **Owner steps done:** Workers Paid; Email Sending on loredungeon.com (DNS, DMARC `p=reject`, 200 emails a day to
  start); D1 `coach` with jurisdiction **eu**; secrets set (the client secret file deleted; data key kept in the owner's
  password manager); Always Use HTTPS on.
- **Pre-deploy review** (coach-reviewer, Opus, high): ready after minor fixes (truer log and retention texts, Coach's
  own rate-limit `namespace_id` 26121, stricter `tools/predeploy.mjs` guard).
- **Deployed** on the owner's "Deploy now": `43a2fb2`, version 97cfa63c, migrations 0001–0003 on the EU database;
  headers, https redirect, `/health`, the events endpoint and the sign-in redirect checked live. Lore Online then
  published Coach's section in `/privacy` ([[lore-online]]).
- **Fix after go-live:** Month · Week · List switcher on all three calendar pages (`bcc3175`, deployed d01800ae).
- **Tool hints** (one line per tool in the menu and on its start page; HU/DE wait for the owner): `a16aa25`,
  committed and pushed, **not deployed** (owner: "Commit and push no deploy"). 263 tests.
- **Still open:** the `content/` check, DPIA sign-off, the owner's OK on the privacy text (the owner chose to go live
  before these); not yet verified live: a real Google/Discord sign-in, consent, an entry, My data, sign-out, delete,
  a Lore Online event for a real account, a real reminder email, what Workers Logs store.

## What it does
- A **personality test**, then **smart suggestions** for development.
- **Surveys and journals:** personality test; self-awareness and development test; a 7-column
  form / journal; a gratitude journal; more later.
- **Scheduling:** surveys run as a **regular programme** or **one-time**, with calendar management.
- **Content** is editable and uploadable (to be decided).
- **Registration** with a **Google or Apple** account.

## Links to the rest of the portfolio (my reading, not decided)
- [[lore-dungeon-book-shop]] plans psychology **workbooks** in Hungarian and English; Coach could carry
  the same exercises as interactive forms.
- [[lore-online]] already runs Google sign-in, accounts, privacy pages and Delete my data on Cloudflare;
  Coach could reuse that account system or stay separate. Lore Online dropped Apple sign-in on
  2026-11-21 (Apple needs a paid developer account; one already exists for notarizing the games).

## Open questions
- Who is it for: anyone, or my own coaching clients too? Free, paid, or part of the book shop?
- What are the "smart suggestions": fixed rules from test results, content picked by a person, or AI-generated?
- Which personality test (an existing licensed one, a free one such as the Big Five, or my own)?
- What is the 7-column form exactly (e.g. the 7-column thought record used in cognitive therapy)?
- Content: who writes and uploads it, in which languages (Hungarian, English)?
- Calendar: reminders by email or push, or a link to Google / Apple calendars?
- Web only, or a phone app later?
- Shared Lore Dungeon accounts with the games, or its own?
- **Privacy:** personality results and journals are very personal, and some answers can count as health
  data under GDPR, which has stricter rules. Where is it stored, who can read it, encryption, and Delete my data.

## Decisions (Q&A 2026-11-29)
| Topic | Decision |
|---|---|
| Audience | Anyone, self-service (own clients can use it too) |
| Personality test | Big Five from the free, public-domain IPIP item pool |
| Suggestions | Fixed rules per result range now; optional AI later |
| First version (MVP) | Personality test + results; gratitude journal; 7-column thought record (CBT); reminders / schedule |
| Sign-in | ~~Google + email link~~ replaced: the Lore Dungeon account (Lore Online) with Google and Discord; Apple later |
| Privacy | Private by design: own EU Supabase, each user sees only own data, nobody reads entries in normal operation, export + delete my data, clear consent |
| Languages | EN / HU / DE from the start, like the site |
| Build and hosting | ~~Lovable + own Supabase~~ replaced: Cloudflare Workers + D1, built by a Claude Code session, at coach.loredungeon.com ([[one-lore-dungeon-account]]) |
| Price | Free for now |
| Reminders | Email reminders and "add to calendar" |
| 7-column form | Standard CBT thought record: situation, mood, automatic thought, evidence for, evidence against, balanced thought, new mood |
| Content | Drafted by AI (Claude), checked by the owner, in all three languages |

These replace the open questions on audience, test, suggestions, 7-column form, content, calendar, sign-in and
privacy below the line "Open questions" (kept for history). Apple sign-in from the original note is moved to later.

## What it needs (checked 2026-11-29)
- **Nothing built yet:** no repo, no Lovable project, no database.
- ~~**Supabase:** the free plan allows two active projects per organisation. Active now: lore-dungeon-website;
  "resultlab site" is paused. Coach would take the second free slot.~~ No longer needed: Coach uses Cloudflare D1.
- **Big Five items in Hungarian and German:** IPIP items are public domain in English; a published, checked
  Hungarian and German version of the 50-item set still has to be found, or translated and marked as unvalidated.
- **Email sending** for reminders (a free tier such as Resend, or Cloudflare Email) and the sending domain's records.
- **Sensitive data:** answers can count as health data under GDPR (special category): explicit consent, privacy
  page, export and delete, no third-party analytics on journal pages, no AI on personal data until decided.
- **Disclaimer:** Coach is not therapy; crisis line pointers on the journal pages.
- **Content:** suggestion texts per Big Five result range, programme texts, all in EN/HU/DE (Claude drafts, owner checks).

## Decisions, round 2 (Q&A 2026-11-29)
| Topic | Decision |
|---|---|
| Address and accounts | coach.loredungeon.com; ~~own accounts~~ replaced: one Lore Dungeon account, Coach data kept separate and opt-in |
| Reminder rhythm | Daily (gratitude journal), weekly check-in, Big Five retake every 3 months, and user-set days and times |
| HU/DE test | If no checked Hungarian/German version is found: Claude translates, owner checks, the test says the HU/DE version is not scientifically validated |
| Sharing with a coach | Version 2, opt-in: a user shares a chosen result or entry with a named coach and can revoke it any time |

## Still open
- Which AI provider and model for later suggestions, and consent for sending answers to it.
- ~~Default programme length.~~ 4 weeks (owner, 2026-11-29).

## One account (Q&A 2026-11-29, round 3)
See [[one-lore-dungeon-account]]: Lore Online is the account service (Google, Discord); Coach is a new repo built
by a Claude Code session on Workers + D1, with its own database keyed by account ID, opt-in consent on first use,
and "delete Coach data only". Needs from Lore Online first: web sign-in for other sites, signed tokens, public key.
