---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Scan: repo

## Critical Files

1. `README.md` — Canonical description of the domain model: nodes, IN/OUT truth values, SL/CP justifications, outlists, nogoods, retraction cascades, restoration, and dependency-directed backtracking. Read this before source code.

2. `pyproject.toml` — Defines the shipped packages, console scripts (`reasons`, `reasons-mcp`), optional dependency groups, test configuration, and the unusual dual-package setup (`reasons` and `reasons_lib`).

3. `reasons/cli.py` — Primary executable entry point (`reasons.cli:main`). Likely contains command registration/dispatch and reveals the practical surface area of the system.

4. `reasons/mcp_server.py` — Secondary entry point (`reasons.mcp_server:main`). Shows how the TMS is exposed as MCP tools and whether MCP reuses the same API/core as the CLI.

5. `reasons/api.py` — Likely the programmatic facade used by the CLI, MCP server, and tests. Important for understanding orchestration boundaries between commands, core logic, and storage.

6. `reasons/network.py` — Most likely the core Truth Maintenance System engine: propagation, justification validity, retraction/restoration cascades, and nogood/backtracking behavior.

7. `reasons/storage.py` — Persistence layer for nodes, justifications, nogoods, truth values, and metadata. Key for understanding schema, transaction boundaries, and SQLite behavior.

8. `reasons/metadata.py` — Likely handles source hashes, line pins, access tags, visibility, and other node metadata. Important because `check-stale`, `pin-lines`, and filtered queries depend on it.

9. `reasons/derive.py` — Likely implements derived-node workflows and/or derivation-related commands. Worth reading after `network.py` to see how justifications are created and evaluated.

10. `reasons/verify.py` — Likely contains integrity checks or invariant validation. Useful for learning what the system considers an internally consistent belief graph.

11. `reasons/import_beliefs.py` — Imports the external `beliefs.md` registry format, including nogoods. Critical for understanding the project’s main external data interchange format.

12. `tests/conftest.py` — Test fixtures reveal intended API usage, database setup, temporary graph construction, and common assumptions. This is often faster than reverse-engineering from production code.

13. `reasons_lib/api.py` and corresponding files — The repository ships both `reasons` and `reasons_lib`. Determine whether `reasons_lib` is a compatibility shim, stale mirror, or independent library copy. Do not assume they are identical.

## Architecture Sketch

This is a Python CLI- and MCP-fronted Truth Maintenance System. Entry points likely route commands/tools through an API facade, which orchestrates a core network engine over a persistence layer storing nodes, justifications, nogoods, truth values, and metadata. SQLite is the default store (`reasons.db`), with optional PostgreSQL support via `pg.py`. Around this core are import/export, markdown/wiki generation, source-staleness checking, semantic embedding, clustering, LLM, and review workflows. The duplicated `reasons`/`reasons_lib` packages suggest either compatibility packaging or an unresolved split that should be investigated early.

## Module Map

- `reasons/` — Primary application package.
  - Entry/orchestration: `cli.py`, `mcp_server.py`, `api.py`, `mind_service.py`
  - TMS core: `network.py`, `derive.py`, `verify.py`, `contradictions.py`, `repair.py`, `repair_premises.py`, `propose_update.py`
  - Persistence/metadata: `storage.py`, `pg.py`, `metadata.py`, `merkle.py`, `pubsub.py`
  - Belief workflows: `check_stale.py`, `check_quotes.py`, `compact.py`, `review*.py`, `report*.py`, `ask.py`
  - Import/export/integrations: `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`, `llm.py`, `hf.py`, `mcp_client.py`, `embeddings.py`, `cluster.py`

- `reasons_lib/` — Mirror/library variant of much of `reasons/`. Needs explicit comparison to determine canonical status and drift risk.

- `tests/` — Feature-oriented pytest suite. Serves as executable specification for propagation, backtracking, import/export, stale checks, MCP, storage, and CLI behavior.

- `.github/workflows/tests.yml` — CI configuration; useful for exact test invocation and environment expectations.

- Root files — `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `pyproject.toml`, and `reasons.db`. `reasons.db` is likely a sample/generated database useful for inspecting actual schema and data shape.

## Exploration Strategy

1. Read `README.md` and `pyproject.toml` to establish vocabulary, entry points, and package layout.
2. Read `tests/conftest.py` and one or two representative tests to learn intended API usage.
3. Follow the CLI path: `reasons/cli.py` → `reasons/api.py`.
4. Study `reasons/storage.py` to understand persistence and schema.
5. Study `reasons/network.py` as the conceptual core, then `derive.py` and `verify.py`.
6. Trace metadata-sensitive behavior through `metadata.py`, `check_stale.py`, and `check_quotes.py`.
7. Examine import/export flows starting with `import_beliefs.py` and `export_markdown.py`.
8. Inspect `mcp_server.py` after the API/core boundary is clear.
9. Compare `reasons_lib` against `reasons` only after the canonical path is understood.
10. Treat optional integrations (`llm.py`, `embeddings.py`, `cluster.py`, `pg.py`) as adapters and explore last.

## Topics to Explore

- [file] `README.md` — Establishes the TMS domain model and expected CLI behavior before reading implementation.
- [file] `pyproject.toml` — Reveals entry points, shipped packages, optional dependencies, and the `reasons`/`reasons_lib` packaging question.
- [function] `reasons/cli.py:main` — Starting point for command dispatch and the executable surface of the tool.
- [file] `reasons/mcp_server.py` — Shows how the system is exposed as MCP tools and whether it shares the CLI/API path.
- [file] `reasons/api.py` — Likely central facade connecting commands, core TMS operations, and storage.
- [file] `reasons/storage.py` — Defines persistence schema and transaction behavior for nodes, justifications, and nogoods.
- [file] `reasons/network.py` — Core propagation, retraction cascade, restoration, and nogood engine.
- [general] `truth-maintenance-core` — Understand nodes, IN/OUT state, SL/CP justifications, outlists, and belief propagation.
- [general] `dependency-directed-backtracking` — Core correctness concept for nogood handling and minimal premise retraction.
- [file] `reasons/metadata.py` — Source hashes, line pins, access tags, and visibility affect stale checks and queries.
- [file] `reasons/derive.py` — Explains how derived beliefs and justifications are created or recomputed.
- [file] `reasons/verify.py` — Reveals invariants and integrity checks used to validate the belief graph.
- [file] `reasons/import_beliefs.py` — Main external registry import path, including conversion of beliefs and nogoods.
- [file] `tests/conftest.py` — Fastest route to intended API usage, fixtures, and test graph setup.
- [general] `reasons-vs-reasons_lib` — Determine whether `reasons_lib` is legacy, mirrored, or compatibility packaging, and identify drift risk.
