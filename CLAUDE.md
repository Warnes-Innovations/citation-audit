# CLAUDE.md — citation-audit

## What this repo is

Python CLI, MCP server, VS Code Copilot agents, and shared skill for auditing
LaTeX and Markdown citations and classifying assertions by type (asserted-fact,
original-synthesis, derived-conclusion, own-contribution, definition,
established-convention, narrative, unknown).

Agent definitions: `.github/agents/citation-{auditor,alternatives,finder}.agent.md`  
Shared skill: `.github/skills/citation-audit-common/SKILL.md`

## Build & test

```bash
uv sync --extra dev    # install editable + dev deps
uv run pytest          # run all tests
```

## Important invariants

1. **Assertion IDs** are stable hashes: `"a-" + sha256(f"{doc_stem}:{text}")[:8]`
   Do not change this scheme — existing audit artifacts depend on it.

2. **Atomic writes**: `core/index.py:save()` uses `tempfile + os.replace`.
   Always use `save()` — never write `index.json` directly.

3. **No HTTP outside `core/library.py`**: This package's `core/` modules make
   network calls **only** in `core/library.py` (paper retrieval via Unpaywall,
   PubMed, bioRxiv, Semantic Scholar, doi.org — for the shared paper library).
   All other `core/` modules are network-free. Agents make their own HTTP
   requests for citation validation (Crossref, Google Scholar); `library.py`
   is the sole in-package HTTP surface and must stay the sole one.

4. **`.audit/` layout** (the stub files `core/scaffold.py` creates; agents add
   `source.pdf`/`source.txt`, `scholar-query.html`, and extra `publication.md`
   fields per `citation-audit-common` — see that skill for the full schema):
   ```
   <doc_parent>/.audit/<doc_stem>/<bibtex_label>/publication.md
   <doc_parent>/.audit/<doc_stem>/<bibtex_label>/citation_<label>.md
   <doc_parent>/.audit/<doc_stem>/<bibtex_label>/summary.md
   <doc_parent>/.audit/<doc_stem>/<bibtex_label>/source.pdf   # agent-added (downloaded full text)
   <doc_parent>/.audit/<doc_stem>/<bibtex_label>/scholar-query.html  # agent-added
   <doc_parent>/.audit/<doc_stem>/assertions/<id>/assertion.md
   <doc_parent>/.audit/<doc_stem>/index.json
   ```

## Installation

`install.sh` installs the editable package and links the shared skill:

```bash
./install.sh           # sync deps, link ~/.codex/skills/ and ~/.copilot/skills/
./install.sh --no-test # skip test run
./install.sh --tool    # also install as a global uv tool
```

Running `~/src/agent-config/setup.sh` has the same effect for the skill links.

## Slash commands

Prompt files from agent-config are linked into `.claude/commands/` by `setup.sh`.
