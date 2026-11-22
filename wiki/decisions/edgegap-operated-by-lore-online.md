---
type: decision
title: Edgegap is operated by Lore Online
aliases: [server switch ownership]
tags: [online, release, operations]
status: stable
lang: en
created: 2026-11-22
updated: 2026-11-22
sources: []
related: ["[[lore-online]]", "[[lore-bomber]]", "[[lore-dungeon-release-pipeline]]"]
supersedes: []
---
# Edgegap is operated by Lore Online

## Context
- A game's rules version is its version, so every [[lore-bomber]] release needs a new Edgegap app
  version and a production switch, even a graphics-only one.
- Edgegap's free plan holds two app versions: the live game server and `reference-0.1.0`
  ([[lore-online]]'s fake-match server for its cloud test).
- For 0.11.0 (2026-11-22) the Lore Bomber session did the delete and create itself through
  Edgegap's API with Lore Online's token, at the user's word. The user then set the rule below.

## Options considered
- **Delete `reference-0.1.0`** to free the slot (no downtime): rejected by the user, who stopped it
  before anything was deleted.
- **Replace the live game version** (short outage): chosen, as from 0.9.0 to 0.10.0.
- Paid plan with more slots: not taken.

## Decision (user, 2026-11-22)
- "Next time this should be done strictly by lore-online": all Edgegap work and the production
  switch belong to the Lore Online session.
- Do not delete `reference-0.1.0`.

| Step | Who |
|---|---|
| Release the game, push the server image, send tag, digest and changes | the game's session |
| Delete the previous game version, create the new one | Lore Online |
| Set the registry login on the new version (dashboard) | the user |
| Switch `EDGEGAP_VERSION` and `MIN_CLIENT_VERSIONS`, test start, report back | Lore Online, at the user's word |
| Update the game's docs and wiki page | the game's session |

## Consequences
- Game sessions use no Edgegap API, dashboard or token, reads included; they hand questions over.
- Each release has a **short online outage**, from deleting the live version to the switch. Warn
  the user before releasing, and release when someone can do the switch at once.
- A released client cannot play online until the switch.
- A version created through the API has no registry login, so the user's dashboard step stays.
- Deleting an app version keeps its image in the registry, so it can be created again.
- The runbook is Lore Online's `docs/operations.md`.
