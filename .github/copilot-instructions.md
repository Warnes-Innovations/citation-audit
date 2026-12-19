---
applyTo: "**"
---

# citation-audit — Project Instructions

## What this repo is

A Python CLI, MCP server, VS Code Copilot agents, and shared skill for auditing
citations in LaTeX and Markdown documents.

Entry points:
- `citation-audit` — Click CLI
- `citation-audit-mcp` — FastMCP server for use with VS Code / Claude / Cline

Agents (auto-discovered by VS Code when this repo is in the workspace):
- `.github/agents/citation-auditor.agent.md`
- `.github/agents/citation-alternatives.agent.md`
- `.github/agents/citation-finder.agent.md`

Shared skill (linked into `~/.codex/skills/` and `~/.copilot/skills/` by `install.sh`):
- `.github/skills/citation-audit-common/SKILL.md`

## Build & test

```bash
# Install editable with dev deps (requires uv)
uv sync --extra dev

# Run all tests
uv run pytest

# Run with coverage
uv run pytest --cov=citation_audit --cov-report=term-missing
```

## Package layout

```
src/citation_audit/
    __init__.py
    cli.py              # Click CLI entry point
    mcp_server.py       # FastMCP server entry point
    core/
        schema.py       # AssertionRecord, CitationRecord, AuditIndex dataclasses
        index.py        # Atomic read/write of .audit/<doc>/index.json
        scaffold.py     # Create .audit/<doc>/<label>/ stub files
        extractor.py    # Parse .tex/.md → list[Sentence]
        classifier.py   # classify(Sentence) → (AssertionType, needs_citation)
        library.py      # Shared paper library; sole in-package HTTP surface
tests/
    conftest.py         # Shared fixtures (tmp_tex, tmp_cite_tex, tmp_doc_with_index)
    test_schema.py
    test_index.py
    test_scaffold.py
    test_extractor.py
    test_classifier.py
    test_library.py
    test_cli.py         # Uses click.testing.CliRunner
    test_mcp_tools.py   # Calls MCP tool functions directly (no transport)
.github/
    agents/
        citation-auditor.agent.md       # validates citations, scores support
        citation-alternatives.agent.md  # finds replacement sources
        citation-finder.agent.md        # discovers uncited assertions
    skills/
        citation-audit-common/
            SKILL.md    # shared definitions, scoring scale, artifact schema
```

## Conventions

- Python ≥ 3.11, `from __future__ import annotations` in every module
- All public functions use type hints
- No external HTTP calls in this package **except `core/library.py`** (paper
  retrieval for the shared library); all other `core/` modules are network-free.
  Agents do their own HTTP for citation validation (Crossref, Scholar).
- `.audit/` directories are created relative to the source document's parent
- `index.json` is written atomically via `tempfile + os.replace`
- Assertion IDs are `"a-" + sha256(f"{doc_stem}:{text}")[:8]`

## Do not

- Add new dependencies without updating `pyproject.toml`
- Make HTTP requests from within this package outside `core/library.py`
  (`library.py` is the sole in-package HTTP surface)
- Write to `.audit/` outside the functions in `core/scaffold.py` and `core/index.py`
- Change the `assertion_id()` hash scheme (breaks existing IDs in audit artifacts)
- Break the existing CLI surface without updating tests

# BEGIN managed-by-agent-config
## MANDATORY: Read core ruleset, then project instructions

At the start of every task, read the core ruleset `~/src/agent-config/copilot-instructions.md` in full.
Then read this project's own instructions (`.github/copilot-instructions.md` or `AGENTS.md`) if they are not this same file.

## Answer Self-Test (MANDATORY — run before sending every response)

1. If the reader sees only my first sentence, do they do the right next thing?
2. Which claims did I verify, which did I infer, which did I assume — and can the reader tell the difference?
3. What single claim, if wrong, sinks this answer — and did I re-derive it, or just recognize it?
4. What did I do because the words said so that the person wouldn't actually want?
5. If this is wrong, do they find out from me, now — or from the failure, later?

If any answer is uncomfortable, the response isn't ready.
Full rationale and procedures: `~/src/agent-config/docs/OPERATING_MANUAL.md`

## Available Skills

User-level shared skills live in `~/src/agent-config/.github/skills/`.
Examples include review workflows such as `duckflow` and Codex bridge skills such as `flush-codex`.

To read a skill: `read_file` on `SKILL.md` inside the relevant directory.

## Available Slash Command Prompts

Prompt files live in `~/src/agent-config/prompts/`.
Examples include workflow prompts such as `/duckflow` and `/flush`.
When the user invokes a slash command, read the corresponding `.prompt.md` file.

## MCP Tools available in Cline

- Prefer the 'oboe-mcp' MCP tools for OBO session state.
- Do not edit .github/oboe_sessions/*.json directly or use 'obo_helper.py' when 'oboe-mcp' can perform the operation. Fall back to 'oboe-cli' when the MCP server is unavailable.
- **oboe-mcp**: the tools are named `oboe_*` (`oboe_create`, `oboe_next`, `oboe_mark_complete`, …). Read the live tool list from your own session rather than working from a list written down here — this block is committed into several repositories, so any roster copied into it is a snapshot that goes stale silently in all of them. It already did: it shipped 16 `obo_*` names that matched no tool at all, while the server served 23 under the `oboe_` prefix.
- **oboe-cli fallback** (when MCP unavailable): all session-scoped commands take `--session SESSION [--base-dir DIR]`
  - sessions/status/next/complete-session/list/show/in-progress/block/complete/skip/approve/update/merge/create-child/complete-child
  - `create` and `merge` require `--input-file items.json` (items as a JSON array)
  - Example: `oboe-cli --base-dir . --session SESSION.json complete ITEM_ID "resolution text"`
- **markitdown**: Convert documents/URLs to Markdown for reading.
# END managed-by-agent-config
