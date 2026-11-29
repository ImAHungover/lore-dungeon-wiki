---
type: project
title: EZInventory
aliases: [ezinventory]
tags: [enterprise, inventory]
status: draft
lang: en
created: 2026-11-29
updated: 2026-11-29
version: 0.1.0
repo: "~/Projects/ezinventory"
sources: ["[[ezinventory-repo-docs]]"]
related: ["[[freelance-portfolio]]"]
uses: []
depends_on: []
part_of: []
---
# EZInventory

An **inventory and lifecycle management system** for large enterprises with mixed IT and OT estates
([[ezinventory-repo-docs]]): where each device is, what it is, when it reaches end of life, and whether its
firmware is supported. **0.1.0 released 2026-11-08**; work since 2026-03-21.

## What it has (0.1.0)
- Assets with filters, detail view and effective end-of-life date; EoL report and dashboard with a locations map.
- Locations, suppliers and product models (with baseline firmware).
- Device self-registration and reconciliation; a read-only **Redfish** connector for server BMCs.
- OIDC sign-in (Keycloak) with Viewer and Admin roles; OpenAPI contract; CI with SonarCloud and secret scanning.
- In progress: release images with SBOMs and vulnerability scans; a hardened device registration key.

## How it is built
React 19 + antd + Vite frontend, **Quarkus** Java backend, Postgres, Keycloak; Docker. Delivered through
supervised Claude Code sessions and GitHub Issues.

## Open questions
- **Where does it belong?** Part of the [[freelance-portfolio]] (e.g. a [[resultlab]] product or client work),
  or a separate project? It is not in the portfolio notes yet.
- Who is it for, and is it to be sold, hosted or open-sourced?
