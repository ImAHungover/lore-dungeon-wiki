---
type: project
title: Knowledge Base
aliases: [LLM wiki, knowledge, this wiki]
tags: [wiki, knowledge-management]
status: draft
lang: en
created: 2026-11-04
updated: 2026-11-04
sources: []
related: ["[[llm-wiki-pattern]]", "[[freelance-portfolio]]"]
uses: ["[[obsidian]]", "[[mermaid]]"]
depends_on: []
part_of: []
---
# Knowledge Base

This vault: an LLM-maintained wiki for my [[freelance-portfolio]], based on the
[[llm-wiki-pattern]] by [[andrej-karpathy]]. Lives in `~/Projects/knowledge`.

## Goals
- A long-term reference I can come back to for years.
- Shareable and presentable to other people (not locked into one app).

## Architecture
Three layers:
1. `raw/` — my markdown inputs, written in any editor.
2. `wiki/` — markdown pages written by the LLM, following `CLAUDE.md`.
3. `site/` (planned) — static HTML built by a script. See [[markdown-source-html-output]].

```mermaid
C4Container
title Knowledge Base
Person(me, "Me", "Adds sources, asks questions")
System_Boundary(kb, "Knowledge Base") {
  Container(raw, "raw/", "Markdown", "My sources")
  Container(llm, "LLM agent", "Claude", "Ingest, query, lint")
  Container(wiki, "wiki/", "Markdown", "Interlinked knowledge pages")
  Container(build, "Build script", "Python", "Planned: HTML, backlinks, graph, search")
}
Person(reader, "Reader", "Browses the published site")
Rel(me, raw, "writes")
Rel(llm, raw, "reads")
Rel(llm, wiki, "maintains")
Rel(build, wiki, "reads")
Rel(reader, build, "views output of")
```

## Planned features
- HTML output with backlinks, typed graph view, [[pagefind]] search.
- [[c4-model]] diagrams on project pages, later generated from `uses` / `depends_on`.
- Multi-language: see [[multi-language-approach]].

## Shared memory for Claude Code sessions
The `CLAUDE.md` of `chess`, `lore-bomber` and `lore-online` imports this wiki at start-up (index,
engine design, Lore Online and the repo's own game page). Each session also imports the wiki's `CLAUDE.md`
(schema and session rules). The game sessions **edit the wiki directly** and log their changes.
The vault is a git repository; a private GitHub remote is planned for later. Several sessions can write at once, so before an edit a session
should re-read the page, change only the lines it needs, and never rewrite a whole file.

## History
- 2026-11-04: created. First set up under the name "Lore Dungeon"; renamed the same day once
  the raw notes showed [[lore-dungeon]] is a product brand ([[freelancer-portfolio-note]]).
