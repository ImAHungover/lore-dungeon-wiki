---
type: project
title: Lore Dungeon Coach
aliases: [Coach, Lore Coach]
tags: [web-app, self-development]
status: active
lang: en
created: 2026-11-29
updated: 2026-12-04
sources: ["[[coach-note]]"]
related: ["[[lore-dungeon-book-shop]]", "[[lore-online]]"]
uses: []
depends_on: []
part_of: ["[[lore-dungeon]]"]
---
# Lore Dungeon Coach

A web app that helps people build and develop their skills and potential: content- and survey-based,
for individuals who want to evolve ([[coach-note]]). Refined 2026-11-29. **Plan approved 2026-11-29; C0 (scaffold), C1 (sign-in, consent, settings; tested end to end against Lore Online's local sign-in) C2 (export, delete, Lore Online events, clean-up; delete events tested against Lore Online's local A4) C3 (Big Five test, results, history; HU/DE items still the owner's unchecked drafts) C4 (suggestions per trait and band from the owner's draft texts in `content/`) and C5 (gratitude journal; Coach's own encryption of journal text with a per-account key from the secret `COACH_DATA_KEY`) C6 (7-column thought record with mood trend, encrypted) C7 (4-week programme and "your week") C8 (reminders page and `.ics` calendar files, own reminder labels encrypted) and C9 (email reminders with double opt-in and one-click unsubscribe, sent by Cloudflare Email Sending; the owner upgrades to Workers Paid before go-live) and C10 (real Lore Online sign-in and events, tested against Lore Online's current code locally; production client secret made by the Lore Online session 2026-12-03; Coach's sign-in rate limit uses Cloudflare rate-limit namespace_id 1001, account-wide: don't reuse it) done; C10a (home dashboard, month calendar, history, read-only entry views with previous/next; nothing new stored; added by the owner 2026-12-03 after a UX review) done 2026-12-03, reviewed, committed aa734cd and pushed; adaptation to Lore Online contract v1.6 (code format check before /token, "Too many sign-in tries" message, invalid_client logged) reviewed 2026-12-03 evening, not committed yet; next C11 (go-live)**; Coach's privacy section approved 2026-12-02 and staged in Lore Online's policy until Coach opens; repo on GitHub `ImAHungover/lore-coach` (earlier: plan written (repo `~/Projects/lore-dungeon/coach`, `docs/plan.md`: Worker + D1 in the EU, slices C0–C11, owner's answers: Cloudflare email first, free text encrypted in the app, weekly check-in a reminder only, a guided **4-week programme** in v1; sign-in built against Lore Online's contract v1.5 §13; dev server on port 8789)); no validated HU/DE 50-item IPIP set found, so HU/DE items are drafts marked not validated. On loredungeon.com
it stays "coming soon" with the waiting list until the first version works.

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
