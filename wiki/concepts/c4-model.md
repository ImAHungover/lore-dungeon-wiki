---
type: concept
title: C4 Model
aliases: [C4]
tags: [architecture, diagrams]
status: draft
lang: en
created: 2026-11-04
updated: 2026-11-04
sources: []
related: ["[[mermaid]]"]
---
# C4 Model

A way to diagram software architecture at four zoom levels:
1. **Context** — the system, its users and external systems.
2. **Container** — apps, services, databases inside the system.
3. **Component** — parts inside one container.
4. **Code** — classes/modules (rarely drawn by hand).

In this wiki C4 diagrams are written with [[mermaid]] on project pages. Later they can be
generated from the `uses` / `depends_on` / `part_of` frontmatter fields.
