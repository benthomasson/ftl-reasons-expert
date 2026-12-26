---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Scan: repo

# Codebase Reconnaissance: ftl-reasons

## Critical Files

| # | File | Why it matters |
|---|------|----------------|
| 1 | `reasons/network.py` | The TMS core. Node/justification data model, IN/OUT propagation, retraction cascades, restoration, nogoods. Every other module orbits this. |
| 2 | `reasons/cli.py` | Primary entry point (`reasons.cli:main`). ~30 subcommands — effectively a complete index of the system's capabilities. |
| 3 | `reasons/storage.py` | Persistence layer (SQLite). All features flow through it; round-trip fidelity is heavily tested (`test_storage`, `test_roundtrip`). |
| 4 | `reasons/metadata.py` | Provenance layer: sources, line pins, content hashes, access tags, topics. Extends the pure TMS into a verifiable belief registry. |
| 5 | `reasons/contradictions.py` | Nogood detection/processing — home of the project's headline feature, dependency-directed backtracking. |
| 6 | `reasons/pg.py` | Postgres backend + backend dispatch (`test_pg_dispatch` reveals how storage is abstracted). |
| 7 | `reasons/mcp_server.py` | Second entry point (`reasons-mcp`). The primary machine-facing surface — exposes Reasons as tools for LLM agents. |
| 8 | `reasons/llm.py` | LLM provider abstraction (langchain anthropic/vertex/openai + langfuse). Foundation for ask/derive/review/repair features. |
| 9 | `reasons/ask.py` | Question-answering over the belief network; the main integration point between the LLM layer and the core (also consumes `mcp_client.py` per `test_ask_mcp`). |
| 10 | `reasons/check_stale.py` | Staleness checking against cited source files, incl. pinned-lines/MOVED logic — one of the most intricate features documented in the README. |
| 11 | `reasons/import_beliefs.py` | The beliefs.md interchange format (auto-detects nogoods.md); pairs with `export_markdown.py` for round-tripping. |
| 12 | `CLAUDE.md` | Repo's self-authored orientation notes — likely the fastest architecture summary available. |
| 13 | `tests/conftest.py` | Shared fixtures; shows canonical setup and doubles as executable documentation. |
| 14 | `reasons_lib/` (directory) | **Open question**: near-identical duplicate of `reasons/` missing only `embeddings.py`, `check_quotes.py`, `merkle.py`. Determine its role (vendored snapshot? synced library?) before reading deeply, or you risk studying the wrong copy. |

## Architecture Sketch

Layered architecture around a dependency-graph engine: at the center, a truth-maintenance engine (`network.py`) implementing Doyle's 1979 TMS — nodes with IN/OUT labels, SL/CP justifications with inlists/outlists, and contradiction-triggered dependency-directed backtracking. State persists through a storage abstraction (`storage.py` for SQLite, `pg.py` for Postgres with dispatch between them), enriched by a metadata layer tracking sources, line pins, content hashes, and access tags. Two main surfaces expose the engine: a rich CLI (`cli.py`) for humans and an MCP server (`mcp_server.py`) for agents, with an LLM layer (`llm.py`, `ask.py`, `derive.py`, `review*`, `repair*`, `propose_update.py`) turning the belief network into agent epistemic memory. Provenance-verification tools (`check_stale.py`, `check_quotes.py`, `merkle.py`) check beliefs against the source files they cite, and import/export modules provide a beliefs.md interchange format. The `reasons_lib` package duplicates nearly all of `reasons` — its role needs early clarification.

## Module Map

| Group | Files |
|-------|-------|
| **Core engine** (`reasons/`) | `network.py`, `contradictions.py`, `verify.py` |
| **Persistence** | `storage.py` (SQLite), `pg.py` (Postgres + dispatch) |
| **Provenance & verification** | `metadata.py`, `check_stale.py`, `check_quotes.py`, `merkle.py` |
| **Interfaces/surfaces** | `cli.py`, `mcp_server.py`, `api.py`, `mind_service.py`, `pubsub.py` |
| **Interchange/import-export** | `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `hf.py`, `build_wiki.py` |
| **LLM/agent epistemics** | `llm.py`, `ask.py`, `derive.py`, `compact.py`, `review*.py`, `repair*.py`, `propose_update.py`, `report_*.py`, `mcp_client.py` |
| **Semantic search** | `embeddings.py`, `cluster.py` |
| **`reasons_lib/`** | Near-duplicate of `reasons/` (minus embeddings, check_quotes, merkle) — role TBD |
| **`tests/`** | 2,149 pytest tests, ~1:1 with modules; `conftest.py` holds shared fixtures |
| **Root** | `pyproject.toml` (extras define the optional subsystems), `CLAUDE.md`, `CHANGELOG.md`, `reasons.db` (committed default DB) |

## Exploration Strategy

1. **Orientation**: `CLAUDE.md` → skim `CHANGELOG.md` head (0.59.0 = long-lived, many iterations).
2. **Command surface**: `reasons/cli.py` — map each subcommand to its owning module.
3. **Core engine**: `reasons/network.py` (data model, propagate, retract/assert, nogood handling), then `contradictions.py` + `verify.py` for backtracking details.
4. **Persistence**: `storage.py` → `pg.py` (understand the dispatch).
5. **Provenance**: `metadata.py` → `check_stale.py` / `check_quotes.py` / `merkle.py`.
6. **Interchange**: `import_beliefs.py` + `export_markdown.py` (round-trip guarantees).
7. **Agent layer**: `llm.py` → `ask.py` → `derive.py` → review/repair/propose_update; then `mcp_server.py` + `mcp_client.py`.
8. **Executable spec**: `tests/conftest.py`, then `test_backtracking.py`, `test_dialectical.py`, `test_deduplication.py`.
9. **Resolve the duplication**: diff `reasons/` vs `reasons_lib/` early.

## Topics to Explore

- [file] `CLAUDE.md` — Self-authored orientation notes; fastest path to architecture, conventions, and design intent (note also `.claude/skills/reasons`).
- [file] `reasons/cli.py` — Primary entry point; the subcommand dispatch table is a complete map of which module owns each feature.
- [file] `reasons/network.py` — The TMS core: nodes, justifications, IN/OUT propagation, retraction cascades, restoration. Everything else depends on this.
- [general] `nogoods & dependency-directed backtracking` — The project's headline feature: how contradictions trace backward through the justification graph to retract a responsible premise with minimal disruption.
- [file] `reasons/contradictions.py` — Nogood detection and processing; clarifies the responsibility split with `network.py`.
- [general] `non-monotonic justification (inlist/outlist)` — "Believe X unless Y" semantics underpin default reasoning and the challenge/defend dialectic; central to the data model.
- [file] `reasons/storage.py` — SQLite persistence and the storage interface every feature traverses; round-trip fidelity is the most-tested property in the suite.
- [file] `reasons/pg.py` — Postgres backend and the dispatch mechanism between backends (`test_pg_dispatch`); reveals how storage is abstracted.
- [file] `reasons/metadata.py` — Source pins, line pins, content hashes, access tags, topics — the provenance layer that turns an abstract TMS into a verifiable belief registry.
- [file] `reasons/check_stale.py` — Staleness checking against cited source files, including pinned-lines and MOVED detection; among the most intricate logic in the README.
- [file] `reasons/import_beliefs.py` — The beliefs.md interchange format (with auto-detected nogoods.md); pair with `export_markdown.py` to understand round-tripping.
- [file] `reasons/llm.py` — LLM provider abstraction (langchain anthropic/vertex/openai + langfuse); foundation for `ask.py`, `derive.py`, and the review/repair workflow.
- [function] `reasons/mcp_server.py:main` — Second confirmed entry point; the MCP tool surface that makes the belief network available to LLM agents.
- [file] `tests/conftest.py` — Shared fixtures showing canonical setup (temp DBs, node factories); doubles as executable documentation of intended usage.
- [general] `reasons vs reasons_lib duplication` — Near-identical packages (lib lacks `embeddings.py`, `check_quotes.py`, `merkle.py`); determine import direction or sync mechanism before deep reading to avoid studying the wrong copy.
