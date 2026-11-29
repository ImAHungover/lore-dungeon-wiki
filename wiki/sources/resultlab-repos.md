---
type: source
title: Resultlab repositories (2026-11-29)
aliases: []
tags: [source, repo]
status: stable
lang: en
created: 2026-11-29
updated: 2026-11-29
raw: "~/Projects/resultlab/"
sources: []
related: []
---
# Resultlab repositories (2026-11-29)

Read on 2026-11-29: `~/Projects/resultlab/resultlabsite` (package.json, routes, `src/i18n/translations.ts`,
git log, 68 commits) and `~/Projects/resultlab/open-forti-client` (README, CHANGELOG, docs list, git log, 9 commits).

## Summary
Resultlab is further along than its logo page said: it has a **live-ready website** describing an engineering
studio, and a **released open-source product**, OpenFortiClient 1.0.0.

## Key points
- **resultlabsite** (GitHub `ImAHungover/resultlabsite`): TanStack Start (React) site on Cloudflare, Tailwind and
  Radix UI; pages Home, Services, Products, About, Contact (form stored in Supabase, sent by email); **English,
  German, Hungarian**. Started 2026-05-12; last change 2026-10-21 (Products page with OpenFortiClient).
- Site message: "Custom software for AI, web, mobile, and manufacturing — built to ship." "A small engineering
  studio building unique business solutions across AI, web, mobile, and manufacturing." Four disciplines:
  **Applied AI** (LLM agents, vision, forecasting), **Web** (internal tools and SaaS; TypeScript, React, Postgres),
  **Mobile** (iOS and Android), **Manufacturing** (MES, OEE, traceability, machine integration). Reply within
  48 hours on weekdays; remote, worldwide. The home badge still says "Now booking Q3 engagements".
- **open-forti-client** (GitHub `ImAHungover/open-forti-client`): **OpenFortiClient 1.0.0**, released 2026-10-20 —
  an open-source macOS (Apple Silicon, macOS 14+) client for **Fortinet SSL-VPN**, a free alternative to FortiClient
  VPN, whose macOS version can ignore other VPN routes. Built with **.NET MAUI** (Mac Catalyst) around a bundled
  **openfortivpn** 1.24.1 (GPLv3) run by a privileged helper; profiles with several gateways, password / OTP /
  certificate login, Keychain, always-up reconnect, menu bar icon. Signed, notarised, `brew install --cask
  imahungover/tap/openforticlient`. Not yet: IPsec (spike parked 2026-10-20), SAML/SSO. "Connect first" is next.

## Pages updated
- [[resultlab]], [[resultlab-website]], [[openforticlient]], [[freelance-portfolio]]
