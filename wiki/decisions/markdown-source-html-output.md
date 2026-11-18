---
type: decision
title: Markdown source, HTML output
aliases: []
tags: [architecture]
status: stable
lang: en
created: 2026-11-04
updated: 2026-11-04
sources: []
related: ["[[knowledge-base]]"]
supersedes: []
---
# Markdown source, HTML output

## Context
[[knowledge-base]] must last for years and be shareable/presentable. [[obsidian]] is great
for one person but weak for collaboration and presenting.

## Options considered
| | Markdown wiki → HTML built by script | HTML wiki written by the LLM |
|---|---|---|
| LLM token cost | low | ~2–3× higher |
| Edit reliability | high | drift, broken tags |
| Design changes | one template | rewrite pages |
| Git diffs | clean | noisy |
| Page richness | markdown + Mermaid | full freedom |

## Decision
Wiki pages are **markdown** (Obsidian conventions, `[[wikilinks]]`). A small build script
will generate the static HTML site (backlinks, graph, [[pagefind]] search, [[mermaid]] diagrams).
Ready-made option if wanted: Quartz.

## Consequences
- The wiki stays readable in any editor and in Obsidian.
- Design and features live in the script, not in pages.
- Rich layouts need script support (or an allowed embedded-HTML exception).
