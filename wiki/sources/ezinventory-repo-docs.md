---
type: source
title: EZInventory repository docs (2026-11-29)
aliases: []
tags: [source, repo]
status: stable
lang: en
created: 2026-11-29
updated: 2026-11-29
raw: "~/Projects/ezinventory/"
sources: []
related: []
---
# EZInventory repository docs (2026-11-29)

Read on 2026-11-29: `README.md`, `docs/vision.md`, `CHANGELOG.md`, the docs list and the git log
(195 commits since 2026-03-21) of `~/Projects/ezinventory` (GitHub `ImAHungover/ezinventory`).

## Summary
An inventory and lifecycle management system for large enterprises with mixed IT and OT estates. Version
**0.1.0** released 2026-11-08; release artifacts in progress.

## Key points
- Vision: one estate-wide view of network-visible hardware from many vendors (Supermicro, HPE, Diebold, NCR,
  Dahua/Hikvision, Hanshow, Juniper) by country and location; **end-of-life** planning; **firmware** files and a
  defined, auditable update method; a common asset model. Out of scope: patch management, real-time telemetry.
- 0.1.0: asset list and detail, EoL report and dashboard with a locations map, locations / vendors / product
  models, **device self-registration** and reconciliation, a read-only **Redfish** connector for BMCs, OIDC
  sign-in with Viewer and Admin roles, OpenAPI contract, CI with SonarCloud and secret scanning.
- Stack: React 19 + antd 6 + Vite (frontend), **Quarkus** 3.40 Java (backend), Postgres 18, Keycloak; Docker
  images with SBOMs (not published).
- Way of working: supervised Claude Code sessions with GitHub Issues (`/deliver <issue>`), ADRs, owner gates.

## Pages updated
- [[ezinventory]], [[freelance-portfolio]]
