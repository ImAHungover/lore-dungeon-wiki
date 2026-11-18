---
type: concept
title: LLM Wiki Pattern
aliases: [LLM wiki, Karpathy wiki]
tags: [knowledge-management, llm]
status: draft
lang: en
created: 2026-11-04
updated: 2026-11-04
sources: []
related: ["[[andrej-karpathy]]", "[[knowledge-base]]"]
---
# LLM Wiki Pattern

A way to build a personal knowledge base described by [[andrej-karpathy]]: instead of
re-searching raw documents for every question (as in RAG), an LLM **incrementally builds and
maintains a wiki** of interlinked markdown pages from the sources.

## Parts
- **Raw sources** — immutable inputs curated by the human.
- **Wiki** — LLM-written pages: summaries, entities, concepts, syntheses, cross-links.
- **Schema** — a file (e.g. `CLAUDE.md` / `AGENTS.md`) telling the LLM the structure and workflows.
- **index.md** and **log.md** — catalog and history, so the LLM can navigate.

## Operations
- **Ingest** a source → update many pages.
- **Query** the wiki → answer, optionally save as a new page.
- **Lint** → find contradictions, orphans, gaps.

## Why it works
Knowledge compounds: cross-references and syntheses are written once and kept current,
and the bookkeeping that makes humans abandon wikis is done by the LLM.
