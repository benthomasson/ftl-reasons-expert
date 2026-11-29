---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Scan: repo

# Reconnaissance: `ftl-reasons` (Truth Maintenance System)

Below is a first-pass map. One thing jumps out immediately and should shape the whole exploration: **the repo ships two nearly-identical packages**, `reasons/` and `reasons_lib/`, both declared in `pyproject.toml`. Determining which is canonical (and how they differ — e.g. `merkles.py` exists only in `reasons/`) is a prerequisite for reading any core file.

---

## 1. Critical Files

| # | File | Why it matters |
|---|------|----------------|
| 1 | `pyproject.toml` | Declares **two** packages (`reasons`, `reasons_lib`) and two entry points: `reasons.cli:main` and `reasons.mcp_server:main`. All optional-dependency groups (`pg`, `mcp`, `llm`, `cluster`, `vertex`, `openai`) map to isolated feature modules — a good index of "optional surfaces." |
| 2 | `CLAUDE.md` | AI-agent conventions for this repo. Often documents architecture, invariants, and "how to work here" that the README omits. Read early. |
| 3 | `README.md` | The **domain model**: nodes (IN/OUT), premises vs. derived, SL/CP justifications, outlist (non-monotonic), nogoods, dependency-directed backtracking, challenge/defend. This is the specification every module implements. |
| 4 | `reasons/cli.py` | Primary entry point. The ~25 subcommands (`add`, `retract`, `assert`, `nogood`, `trace`, `challenge`, `defend`, `compact`, `import-beliefs`, …) are effectively a **table of contents** for the whole library. Fastest way to learn what the package does and where each verb lives. |
| 5 | `reasons/api.py` | Likely the programmatic facade the CLI/MCP/tests all call. Confirms the public surface and reveals whether core logic is in `api` or delegated to `network`/`derive`/`storage`. |
| 6 | `reasons/network.py` | Almost certainly the **core data model** — the belief graph, node struct, edge/justification representation. Start here for types. |
| 7 | `reasons/derive.py` | The propagation/derivation engine (verify: is this the truth-value cascade, or a higher-level "derive answers" module?). Given tests `test_derive.py` + `test_derive_budget.py`, it's central and budget-aware. |
| 8 | `reasons/storage.py` | Persistence (default SQLite `reasons.db`). Defines the schema and serialization; determines how the graph is materialized. |
| 9 | `reasons/metadata.py` | Shared metadata/node types (source, hash, labels, access tags). `test_metadata_extended.py` suggests it's non-trivial and pervasive. |
| 10 | `reasons/contradictions.py` | Nogood detection + **dependency-directed backtracking** — the hardest algorithmic piece and the system's differentiator per README. |
| 11 | `reasons/repair.py` / `repair_premises.py` | Likely the "minimal-disruption retraction" / repair logic that follows contradiction detection. Compare against `contradictions.py` to see the split. |
| 12 | `reasons/mcp_server.py` | Second entry point — exposes the library over the Model Context Protocol. Shows what the system considers a "public tool surface" for LLM agents. |
| 13 | `reasons/pg.py` | Postgres backend (`pg` extra). Reveals the storage abstraction boundary and how dispatch works (`test_pg_dispatch.py`). |
| 14 | `reasons/verify.py` + `reasons/merkle.py` | Integrity/verification layer — hashing and (presumably) tamper-evidence over the belief network. Read together; note `merkle` lives only in `reasons/`. |
| 15 | `tests/conftest.py` | Test fixtures are a **cheat-sheet for the data model**: how nodes/justifications/nogoods are constructed in-memory vs. persisted. Cheapest way to see idiomatic usage. |

---

## 2. Architecture Sketch

`ftl-reasons` is a **single-process Python library implementing Doyle's Truth Maintenance System**, layered as: a persistence layer (`storage.py`/`pg.py`) → a core belief-graph model (`network.py`, `metadata.py`) → a propagation/derivation engine (`derive.py`) plus contradiction handling and dependency-directed backtracking (`contradictions.py`, `repair*.py`) → a programmatic facade (`api.py`) → thin adapters (`cli.py`, `mcp_server.py`). Truth values (`IN`/`OUT`) are recomputed through the justification graph, with cascade retraction and restoration; non-monotonic `outlist` justifications and `challenge`/`defend` dialectics ride on top of the same propagation. Around this core sits a **knowledge-management harness** (import/export: `import_beliefs`, `export_markdown`, `build_wiki`, `export_card`; context tooling: `compact`, `search` via `network`, `cluster`, `check_stale`) and an **LLM/ML integration tier** (`llm.py`, `hf.py`, `ask.py`, `mind_service.py`, `pubsub.py`) gated behind optional extras. Everything is packaged twice (`reasons/` and `reasons_lib/`), so a key architectural question is whether `reasons_lib/` is a vendored copy, a staged refactor, or an accidental duplicate.

---

## 3. Module Map

- **Core TMS engine**: `network.py`, `derive.py`, `contradictions.py`, `repair.py`, `repair_premises.py`, `storage.py`, `metadata.py`, `verify.py`
- **Public interfaces / adapters**: `api.py`, `cli.py`, `mcp_server.py`, `mcp_client.py`
- **Persistence backends**: `storage.py` (SQLite default), `pg.py` (Postgres)
- **Import / export / interop**: `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`, `report_belief.py`, `report_gated.py`
- **Reasoning & review tooling**: `ask.py`, `derive.py` (budgeted), `compact.py`, `cluster.py`, `check_stale.py`, `review.py`, `review_justifications.py`, `review_premises.py`, `propose_update.py`
- **LLM / ML integration (optional extras)**: `llm.py`, `hf.py`, `mind_service.py`, `pubsub.py` (event bus?)
- **Integrity / verification**: `merkle.py`, `verify.py`
- **Duplicate package**: `reasons_lib/` — mirrors `reasons/` minus `merkle.py`; resolve canonicality first
- **Config / tooling**: `pyproject.toml`, `CLAUDE.md`, `.claude/skills/reasons`, `.forge/{proposed-entries,report}.json`
- **Tests**: `tests/` — flat, one test module per source module; also encodes the domain (e.g. `test_backtracking.py`, `test_dialectical.py`, `test_outlist.py`)

---

## 4. Exploration Strategy

1. **Orient**: `pyproject.toml` + `README.md` + `CLAUDE.md` (already partly covered) — establish domain vocabulary and the dual-package question.
2. **Entry point first**: `cli.py` → follow one full command path (`add` → `status` → `retract`) to see which modules it touches.
3. **Public API**: `api.py` — confirm the facade and where core logic truly lives.
4. **Data model**: `network.py` + `metadata.py`, cross-checked against `tests/conftest.py`.
5. **Algorithms**: `derive.py` (propagation) → `contradictions.py` → `repair.py` (DDB).
6. **Persistence**: `storage.py`, then `pg.py` for the abstraction boundary.
7. **Second surface**: `mcp_server.py` to see what "tools" the system exposes to agents.
8. **Width**: skim peripheral clusters (`import_beliefs`/`export_markdown`/`build_wiki`; `ask`/`compact`/`cluster`; `llm`/`hf`) once the core is solid. `verify.py`/`merkle.py` last unless integrity is in scope.

---

## Topics to Explore

- [general] `dual-package-reasons-vs-reasons_lib` — Determine which of `reasons/` and `reasons_lib/` is canonical (diff them; check imports, git history). Everything else depends on this answer.
- [file] `pyproject.toml` — Package declarations, entry points, and the optional-extra → module mapping that indexes the feature surface.
- [file] `CLAUDE.md` — Repo conventions and likely-stated architecture/invariants; read before touching code.
- [file] `reasons/cli.py` — Primary entry point; the subcommand set acts as a table of contents for the entire library.
- [function] `reasons/cli.py:main` — Command dispatch and setup (DB init, config resolution); the CLI's spine.
- [file] `reasons/api.py` — Programmatic facade; establishes the real public API and whether core logic is centralized here.
- [file] `reasons/network.py` — Core belief-graph data model (nodes, justifications, dependents); the shared type center of gravity.
- [file] `reasons/metadata.py` — Node metadata (source, hash, labels, tags); pervasive shared types that shape storage and export.
- [file] `reasons/derive.py` — Truth-value propagation / derivation engine; likely the algorithmic heart of the TMS.
- [file] `reasons/contradictions.py` — Nogood detection and the entry to dependency-directed backtracking.
- [file] `reasons/repair.py` — Minimal-disruption premise retraction/repair following contradictions; pairs with `contradictions.py`.
- [file] `reasons/storage.py` — SQLite schema and serialization; defines how the graph is persisted and reloaded.
- [file] `reasons/pg.py` — Postgres backend; reveals the storage abstraction boundary via `test_pg_dispatch.py`.
- [file] `reasons/mcp_server.py` — MCP entry point; defines the agent-facing tool surface and mirrors CLI semantics.
- [file] `reasons/verify.py` — Integrity/verification layer; pair with `merkle.py` (exists only in `reasons/`) to understand tamper-evidence.
- [file] `tests/conftest.py` — Fixtures that demonstrate idiomatic node/justification/nogood construction; fastest way to learn data-model usage.
