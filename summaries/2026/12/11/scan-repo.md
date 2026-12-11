---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Scan: repo

## Critical Files

- `README.md` — The best specification of the domain model: nodes, premises, SL/CP justifications, outlists, nogoods, retraction cascades, restoration, and backtracking. Read this before code.
- `pyproject.toml` — Defines the two console entry points (`reasons.cli:main`, `reasons.mcp_server:main`), optional dependencies, test config, and the fact that both `reasons` and `reasons_lib` are packaged.
- `reasons/cli.py` — Primary user entry point. This is the command dispatcher that shows how user-facing operations map to internal modules.
- `reasons/mcp_server.py` — Second entry point. Important if the system is exposed as MCP tools; likely wraps the same service/API layer as the CLI.
- `reasons/api.py` — Likely the public programmatic facade. Important because CLI, MCP server, and tests may all route through it.
- `reasons/storage.py` — Persistence boundary and likely SQLite schema. Critical for understanding how nodes, justifications, nogoods, propagation state, hashes, and metadata are represented.
- `reasons/network.py` — Likely core dependency graph / propagation engine. The README’s retraction cascade and restoration behavior probably lives here or is coordinated here.
- `reasons/mind_service.py` — Likely the service layer coordinating storage, propagation, and reasoning operations. Important bridge between entry points and domain logic.
- `reasons/derive.py` — Core reasoning/derivation module. Important for understanding how derived nodes and justifications are created and recomputed.
- `reasons/contradictions.py` — Nogood handling and dependency-directed backtracking. This is one of the central differentiators described in the README.
- `reasons/repair.py` — Likely handles repair/backtracking workflows or inconsistent-justification recovery. Relevant to integrity and correctness.
- `reasons/import_beliefs.py` — Interchange boundary for `beliefs.md` / `nogoods.md`. Important because the project uses a markdown registry format as an external knowledge source.
- `reasons/check_stale.py` — Implements source hashing, line pinning, stale detection, and moved-line reporting. A distinctive feature and a good example of source-integrity logic.
- `tests/conftest.py` — Test fixtures and database setup. Often reveals the intended public API, expected storage shape, and core invariants faster than reading implementation files.

## Architecture Sketch

This is a SQLite-backed Truth Maintenance System with a dependency graph of beliefs, justifications, nogoods, and propagation history. The primary entry points are the CLI and MCP server, both likely delegating into an API/service layer that coordinates storage and the core TMS propagation engine. The domain core appears centered on `storage.py`, `network.py`, `mind_service.py`, `derive.py`, `contradictions.py`, and `repair.py`, with surrounding modules for import/export, source staleness checks, embeddings, LLM/MCP integration, and reporting. A major reconnaissance risk is that `reasons/` and `reasons_lib/` contain near-identical module trees; determine which package is authoritative before editing or tracing imports.

## Module Map

- `reasons/` — Primary application package.
  - Entry/UI: `cli.py`, `mcp_server.py`, `api.py`
  - Core TMS/reasoning: `network.py`, `mind_service.py`, `derive.py`, `contradictions.py`, `repair.py`, `verify.py`, `compact.py`
  - Persistence/state: `storage.py`, `pg.py`, `metadata.py`, `merkle.py`, `pubsub.py`
  - Import/export/interchange: `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`, `report_*.py`
  - Source integrity/semantic search: `check_stale.py`, `check_quotes.py`, `embeddings.py`, `hf.py`
  - LLM/MCP/network integrations: `llm.py`, `mcp_client.py`, `mcp_server.py`, `network.py`
- `reasons_lib/` — Appears to mirror `reasons/`; likely legacy, compatibility, or refactor-in-progress package. Verify by diffing and checking imports.
- `tests/` — Extensive behavior specification. Read `conftest.py` first, then core tests around storage, propagation, backtracking, dependents, contradictions, repair, and verify.
- `.github/workflows/tests.yml` — CI behavior and supported test matrix.
- `.claude/skills/reasons` — Project-specific agent skill/instructions; may contain architectural or workflow guidance.
- Root files — `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `pyproject.toml`, and `reasons.db` provide domain context, configuration, history, and a sample/seed database.

## Exploration Strategy

1. Read `README.md`, `pyproject.toml`, and `tests/conftest.py` to establish domain vocabulary, entry points, and test fixtures.
2. Diff `reasons/` and `reasons_lib/` early to identify the authoritative package and avoid tracing the wrong copy.
3. Trace the CLI entry point: `reasons/cli.py:main` into `api.py`, `mind_service.py`, `storage.py`, and `network.py`.
4. Read core behavior tests: `test_storage.py`, `test_network.py`, `test_backtracking.py`, `test_dependents_integrity.py`, `test_contradictions.py`, `test_repair.py`, and `test_verify.py`.
5. Work outward to command-specific modules: import/export, stale checks, embeddings, MCP, LLM integration, and reporting.

## Topics to Explore

- [file] `README.md` — Domain model, command surface, and TMS semantics.
- [file] `pyproject.toml` — Entry points, optional dependencies, test config, and dual-package packaging.
- [function] `reasons/cli.py:main` — Primary command dispatcher and map of user operations to internal modules.
- [file] `reasons/mcp_server.py` — MCP entry point and tool exposure layer.
- [file] `reasons/api.py` — Programmatic facade likely shared by CLI, MCP, and tests.
- [file] `reasons/storage.py` — SQLite schema, persistence boundary, and node/justification representation.
- [file] `reasons/network.py` — Likely core dependency graph, propagation, retraction, and restoration engine.
- [file] `reasons/mind_service.py` — Service-layer orchestration across storage and reasoning operations.
- [file] `reasons/derive.py` — Derivation logic for nodes and justifications.
- [file] `reasons/contradictions.py` — Nogood handling and dependency-directed backtracking.
- [file] `reasons/repair.py` — Repair/backtracking/recovery workflows and integrity handling.
- [file] `reasons/import_beliefs.py` — Import of `beliefs.md` and `nogoods.md`; external format compatibility.
- [file] `reasons/check_stale.py` — Source hashing, line pinning, stale detection, and moved-line reporting.
- [file] `tests/conftest.py` — Test fixtures revealing expected API, database setup, and core invariants.
- [general] `reasons-lib-mirror` — Determine whether `reasons_lib/` is legacy, compatibility, or a parallel implementation before editing or tracing imports.
