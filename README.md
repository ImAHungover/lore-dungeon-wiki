# Knowledge Base

My private projects knowledge base (portfolio: Lore Dungeon, Resultlab): an LLM-maintained wiki, inspired by Andrej Karpathy's "LLM wiki" idea.

- `raw/` — my sources (any markdown editor). Never edited by the LLM.
- `wiki/` — the knowledge pages, written and maintained by the LLM. Start at [[wiki/index|index]].
- `templates/` — page shapes.
- `CLAUDE.md` — the schema: rules and workflows the LLM follows.

## How to use
1. Drop a markdown file into `raw/`.
2. Ask the LLM (e.g. Claude Code in this folder): **"ingest raw/<file>.md"**.
3. Ask questions: the LLM answers from the wiki and can save good answers as synthesis pages.
4. Now and then: **"lint the wiki"**.

Open this folder as a vault in Obsidian to browse it (graph view is colored by page type).
