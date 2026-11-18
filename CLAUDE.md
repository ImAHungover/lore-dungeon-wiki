# Knowledge Base — Wiki Schema

You are the maintainer of this wiki. The human curates sources and asks questions;
you read, write, link and keep everything consistent. Follow this file exactly.

## Layers
| Folder | Owner | Rule |
|---|---|---|
| `raw/` | Human | Source material (markdown notes, clippings, transcripts). **Never edit or delete.** Images go in `raw/assets/`. |
| `wiki/` | LLM | All knowledge pages. You create and update them. |
| `templates/` | Human | Page templates. Use them as the shape for new pages. |
| `site/` (later) | Script | Generated HTML. Never edit by hand. |

## Page types and folders
| `type` | Folder | What it holds |
|---|---|---|
| `source` | `wiki/sources/` | Summary of one raw file: key points, claims, what it changed in the wiki |
| `entity` | `wiki/entities/` | A concrete thing: person, tool, library, service, organization |
| `concept` | `wiki/concepts/` | An idea, pattern, technique or term |
| `project` | `wiki/projects/` | One of my projects: goal, status, stack, architecture |
| `decision` | `wiki/decisions/` | A decision with context, options, choice and consequences |
| `synthesis` | `wiki/synthesis/` | Comparisons, analyses, answers to questions worth keeping |

Special pages: `wiki/index.md` (catalog of every page), `wiki/log.md` (append-only history),
`wiki/overview.md` (the big picture, kept short).

## Page rules
- **One idea per page.** If a page covers several topics, split it and link the parts.
- **File names:** lowercase kebab-case, language-neutral, stable (`postgres.md`, `llm-wiki-pattern.md`). Never rename without updating all links.
- **Title:** the first `# Heading` matches `title` in frontmatter.
- **Every page starts with frontmatter:**

```yaml
---
type: concept            # source | entity | concept | project | decision | synthesis
title: LLM Wiki Pattern
aliases: []
tags: []
status: draft            # draft | stable | outdated
lang: en
created: 2026-11-04
updated: 2026-11-04
sources: ["[[source-page]]"]   # wiki/sources pages this page is based on
related: []              # loose links
uses: []                 # for projects/entities: things it uses
depends_on: []           # hard dependencies
part_of: []              # parent project/system
supersedes: []           # for decisions: older decision it replaces
---
```
- Relationship fields hold `[[wikilinks]]`. They become typed edges in the graph and feed C4 diagrams later.
- **Links:** use `[[page-name]]` or `[[page-name|label]]`. Link the first mention of every entity/concept that has (or deserves) a page.
- **Claims trace back to sources:** when a statement comes from a source, cite it inline as `([[source-page]])`.
- **Contradictions:** never silently overwrite. Add a `> [!warning] Contradiction` callout naming both sources, and note it in the log.
- **Diagrams:** use Mermaid code blocks. Architecture uses Mermaid C4 (`C4Context`, `C4Container`).
- Write in clear, compact English. Prefer bullet points and short sections.

## Several sessions write here
The Lore Chess, Lore Bomber and Lore Online Claude Code sessions (and claude.ai chats) all edit this
wiki, sometimes at the same time. Every session follows these rules:
- **Re-read a page right before editing it**, even if you read it earlier in the session.
- **Change only the lines you need** with small edits. **Never rewrite a whole existing file**
  (no `cat >` / full-file writes over an existing page); create new files only for new pages.
- **`log.md` is append-only**: add your entry at the end, never edit or reorder other entries.
- Log which session made the change (e.g. "Lore Bomber session") in your log entry.
- The vault is a git repository: after a batch of edits, **commit** with a short message naming the
  session (`git add -A && git commit -m "Lore Bomber session: 0.6.0 released"`). Check `git status`
  first; if another session's changes are uncommitted, commit them separately or together with a
  message saying so. Never use `git reset --hard`, `git checkout -- <file>` or force pushes.
- If a page changed under you (your edit no longer matches), re-read it and merge; never overwrite.

## Workflows

### Ingest (human: "ingest raw/<file>")
1. Read the raw file fully.
2. Create `wiki/sources/<name>.md` with a summary and key points.
3. Update or create every affected entity / concept / project / decision page (often 5–15 pages).
4. Add new pages to `wiki/index.md` under the right heading, with a one-line description.
5. Append to `wiki/log.md`: `## [YYYY-MM-DD] ingest | <title>` and a list of pages created/updated.

### Query (human asks a question)
1. Read `wiki/index.md` to find relevant pages, then read them.
2. Answer with links to the pages used.
3. If the answer is worth keeping, save it as a `synthesis` page, index it and log it.

### Lint (human: "lint the wiki")
Check and report (fix what is safe, ask about the rest):
- broken `[[links]]` and orphan pages (no inbound links)
- pages missing from `index.md`
- missing/invalid frontmatter fields
- unresolved contradictions, `status: outdated` pages
- concepts mentioned often but without their own page
Log the lint run in `wiki/log.md`.

## Languages
Canonical language is English (`lang: en`). Translations are added later as
`<name>.<lang>.md` next to the canonical page, generated from it, with
`translation_of` and `source_updated` in frontmatter. Do not translate unless asked.
