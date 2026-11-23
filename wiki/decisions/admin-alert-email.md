---
type: decision
title: Admin alert email via Cloudflare
aliases: [alert email, email alerts]
tags: [online, email, admin]
status: stable
lang: en
created: 2026-11-22
updated: 2026-11-22
sources: ["[[admin-stats-note]]"]
related: ["[[stats-pages]]", "[[lore-online]]"]
supersedes: []
---
# Admin alert email via Cloudflare

## Context
The admin stats page sends an alert by banner and email when free-tier use nears a limit
([[stats-pages]]). The room service runs on Cloudflare Workers, free plan only.

## Options considered
| Option | Sends to | Cost | Fit |
|---|---|---|---|
| **Cloudflare Email Routing + Worker `send_email` binding** | only verified addresses in the account | free on every plan; does not count toward sending quotas | alerts to myself |
| Cloudflare Email Sending | anyone | Workers Paid plan; public beta since April 2026 | mail to players, later |
| Resend | anyone | free 3,000 emails a month, 100 a day; API key as a Worker secret | mail to players, later |
| SendGrid | anyone | free plan removed in 2025 | no |

## Decision (2026-11-22, [[admin-stats-note]])
**Try Cloudflare first:** turn on Email Routing for `loredungeon.com`, verify my own address, and give
the room-service Worker a `send_email` binding locked to that one address (`destination_address`).
The daily job sends the near-limit alert through it.

## Consequences
- No new service, key or cost; stays within the free tiers.
- It can only send to verified addresses, never to players. Player email (if ever needed) is a later
  choice between Cloudflare Email Sending and Resend.
- Hand step for me: enable Email Routing and click the verification link.
- Threshold decided: **70% warning, 90% urgent**.
- Built differently in one detail (Lore Online ST4, 2026-11-23): the binding is **not** locked with
  `destination_address`, so the owner's address stays out of git; the address is the secret
  `ALERT_EMAIL_TO`, and Email Routing still delivers only to verified addresses.
