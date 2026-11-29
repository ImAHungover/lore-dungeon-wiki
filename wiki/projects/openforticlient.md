---
type: project
title: OpenFortiClient
aliases: [open-forti-client, OFC]
tags: [product, open-source, macos, vpn]
status: stable
lang: en
created: 2026-11-29
updated: 2026-11-29
version: 1.0.0
repo: "~/Projects/resultlab/open-forti-client"
sources: ["[[resultlab-repos]]"]
related: ["[[resultlab-website]]"]
uses: []
depends_on: []
part_of: ["[[resultlab]]"]
---
# OpenFortiClient

A [[resultlab]] open-source product ([[resultlab-repos]]): a free macOS client for **Fortinet SSL-VPN**
gateways, an alternative to FortiClient VPN, whose macOS version can ignore other active VPN routes.
**Released 1.0.0 on 2026-10-20.**

## What it has
- Connect / disconnect with status; password, one-time password and client certificate login.
- Several connections, each with several gateways tried in order; passwords in the Keychain.
- "Always up" reconnect, auto-connect, menu bar icon, notifications, backup and restore, logs.
- Install: `brew install --cask imahungover/tap/openforticlient`, or the notarised DMG (Apple Silicon, macOS 14+).

## How it is built
- **.NET MAUI** (Mac Catalyst) UI; a bundled **openfortivpn** 1.24.1 (GPLv3, built from source with OpenSSL),
  run as root by an `SMAppService` privileged helper that accepts only this app.
- Engine behind an `IVpnEngine` interface, so a custom engine can come later; Windows possible later from the same code.
- Uses the same Homebrew tap as the Lore Dungeon games ([[lore-dungeon-release-pipeline]]).

## Next and open
- "Connect first" is the next step (2026-10-20); the **IPsec** spike is parked (FortiOS 7.6.3 dropped SSL-VPN
  tunnel mode, so IPsec matters long term). SAML/SSO not supported.
- No commits since 2026-10-20: still active, or done for now?
