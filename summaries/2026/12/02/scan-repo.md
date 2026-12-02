---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Scan: repo

## 1. Critical Files

| File | Why it matters |
|---|---|
| `README.md` | Defines the domain model: IN/OUT nodes, premises, SL/CP justifications, outlist non-monotonicity, nogoods, retraction cascades, restoration, and dependency-directed backtracking. Read first. |
| `pyproject.toml` | Declares package layout, CLI entry points (`reasons.cli:main`, `reasons.mcp_server:main`), optional dependency groups, and supported integrations. |
| `reasons/cli.py` | Primary entry point. Likely maps all CLI commands (`add`, `retract`, `nogood`, `explain`, `trace`, `challenge`, etc.) to core library functions. |
| `reasons/api.py` | Likely the programmatic façade shared by CLI, MCP, and tests. Important for understanding the stable public operations. |
| `reasons/storage.py` | Likely the core persistence and truth-maintenance engine: SQLite schema, node/justification storage, propagation, retraction, and restoration. |
| `reasons/metadata.py` | Likely shared node/justification metadata structures, source references, hashes, and serialization helpers. |
| `reasons/derive.py` | Likely handles derived nodes, justifications, and dependent recomputation. Central to how beliefs are added and propagated. |
| `reasons/verify.py` | Likely enforces truth-value consistency, propagation invariants, and dependency integrity. Critical for correctness. |
| `reasons/contradictions.py` | Implements nogood handling and dependency-directed backtracking, one of the project’s main differentiators. |
| `reasons/repair.py` / `reasons/repair_premises.py` | Likely contains repair/backtracking helpers used when contradictions or invalid premises are detected. |
| `reasons/mcp_server.py` | Secondary entry point (`reasons-mcp`). Exposes the belief system through the Model Context Protocol; important for agent/tool integration. |
| `reasons/pg.py` | Optional PostgreSQL backend. Useful for understanding backend abstraction and whether storage is SQLite-specific. |
| `reasons/import_beliefs.py` | Implements compatibility with the external `beliefs.md` format and nogood auto-detection. Important for real-world import workflows. |
| `reasons/check_stale.py` | Implements source-hash staleness checking, showing how source metadata flows through the system. |
| `tests/conftest.py` | Test fixtures likely reveal canonical database setup, expected API usage, and propagation scenarios. |

## 2. Architecture Sketch

The project likely uses a layered architecture: CLI and MCP entry points call into a programmatic API, which delegates to a SQLite-backed truth-maintenance engine centered around `storage.py`, `derive.py`, `verify.py`, and `contradictions.py`. The core domain is a dependency graph of nodes and justifications, with propagation logic for retraction/restoration and nogood-driven dependency-directed backtracking. Optional modules add PostgreSQL persistence, MCP/LLM integrations, import/export compatibility, stale-source checks, and reporting/compaction utilities. The near-duplicate `reasons` and `reasons_lib` packages suggest either a vendored compatibility layer, an in-progress refactor, or legacy duplication that must be clarified early.

## 3. Module Map

- **Entry points / interfaces**
  - `reasons/cli.py` — CLI command dispatch.
  - `reasons/mcp_server.py`, `reasons/mcp_client.py` — MCP integration.
  - `reasons/api.py`, `reasons/__init__.py` — library/public API surface.

- **Core TMS engine**
  - `storage.py`, `derive.py`, `verify.py`, `contradictions.py`, `repair.py`, `repair_premises.py`, `metadata.py`, `merkle.py`.
  - Likely responsible for nodes, justifications, nogoods, propagation, backtracking, integrity checks.

- **Persistence / backends**
  - `storage.py` — likely SQLite.
  - `pg.py` — PostgreSQL backend.
  - `merkle.py` — hashing/verification helpers.

- **Ingestion, export, and maintenance**
  - `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`, `check_stale.py`, `compact.py`, `report_belief.py`, `report_gated.py`.

- **Reasoning / integrations / workflows**
  - `ask.py`, `llm.py`, `hf.py`, `network.py`, `cluster.py`, `propose_update.py`, `review.py`, `review_justifications.py`, `review_premises.py`, `mind_service.py`, `pubsub.py`, `contradictions.py`.

- **Tests and project metadata**
  - `tests/`, `pyproject.toml`, `README.md`, `CLAUDE.md`, `.github/workflows/tests.yml`.
  - Tests are extensive and likely encode the intended semantics better than docstrings alone.

## 4. Exploration Strategy

1. Read `README.md` and `pyproject.toml` to understand the domain model and entry points.
2. Inspect `reasons/cli.py` to see how commands map to modules.
3. Follow CLI calls into `reasons/api.py` and `reasons/storage.py`.
4. Study `metadata.py`, `derive.py`, and `verify.py` to understand the core data model and propagation.
5. Study `contradictions.py` and `repair.py` for nogood handling and backtracking.
6. Use `tests/conftest.py` plus core tests such as `test_storage.py`, `test_derive.py`, `test_contradictions.py`, and `test_verify.py` to confirm behavior.
7. Only then inspect MCP, PostgreSQL, LLM, import/export, and reporting modules.
8. Finally, compare `reasons/` and `reasons_lib/` to determine which package is authoritative.

## Topics to Explore

- [file] `README.md` — Defines the TMS domain model, command semantics, and core concepts such as justifications, nogoods, and backtracking.
- [file] `pyproject.toml` — Shows entry points, optional dependencies, package layout, and integration surfaces.
- [function] `reasons/cli.py:main` — Primary CLI entry point and command dispatcher; reveals the public command-to-module map.
- [file] `reasons/api.py` — Likely the programmatic façade used by CLI, MCP, and tests; critical for understanding stable operations.
- [file] `reasons/storage.py` — Likely the core persistence and propagation engine; most important file for TMS behavior.
- [file] `reasons/metadata.py` — Likely shared node/justification/source metadata structures used across storage, import, and stale checks.
- [file] `reasons/derive.py` — Likely implements derived-node justification and dependent recomputation.
- [file] `reasons/verify.py` — Likely enforces truth-maintenance invariants and dependency consistency.
- [file] `reasons/contradictions.py` — Implements nogoods and dependency-directed backtracking, a central project differentiator.
- [file] `reasons/repair.py` — Likely contains repair logic used after contradictions or invalid premises.
- [function] `reasons/mcp_server.py:main` — Secondary entry point exposing the system through MCP.
- [file] `reasons/pg.py` — Optional PostgreSQL backend; clarifies storage abstraction and backend dispatch.
- [file] `reasons/import_beliefs.py` — Implements import compatibility with `beliefs.md` and nogood files.
- [file] `tests/conftest.py` — Reveals canonical test database setup and expected core API usage.
- [general] `reasons-vs-reasons_lib-duplication` — Determine why two near-identical packages exist and which one is authoritative.
