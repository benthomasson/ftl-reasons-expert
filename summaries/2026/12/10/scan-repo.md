---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Scan: repo

# Reconnaissance Report: `ftl-reasons`

## 1. Critical Files

| # | File | Why it matters |
|---|------|-----------------|
| 1 | `README.md` | Canonical domain spec — nodes, IN/OUT, SL/CP justifications, outlists, nogoods, retraction cascade, backtracking. Read first to internalize the model before any code. |
| 2 | `pyproject.toml` | Declares **two** importable packages (`reasons`, `reasons_lib`), two console scripts (`reasons`, `reasons-mcp`), zero runtime deps, plugin-style extras. Reveals the mirror-package puzzle. |
| 3 | `reasons/cli.py` | Primary entry point (`reasons = reasons.cli:main`). Every documented command routes through here; it's the best map of what the system can do. |
| 4 | `reasons/storage.py` | Almost certainly the SQLite schema + persistence layer — nodes, justifications, nogoods, metadata, embeddings, merkle pins. Core data model lives here. |
| 5 | `reasons/derive.py` | Name + tests (`test_derive.py`, `test_derive_budget.py`) point to the **propagation engine**: retraction cascade, restoration-without-rederivation, truth-value recomputation. |
| 6 | `reasons/verify.py` / `reasons/contradictions.py` | The pair that implements Doyle's TMS verification and **dependency-directed backtracking** on nogoods — the headline feature. |
| 7 | `reasons/api.py` | Programmatic surface, likely reused by both CLI and MCP. The "clean" internal contract. |
| 8 | `reasons/mcp_server.py` | Second entry point (`reasons-mcp`). Tells you how the belief store is exposed to agents/LLMs. |
| 9 | `reasons/metadata.py` | Node metadata (access tags, source pins, hash backfill) — cross-cutting concern touching nearly every module and every test. |
| 10 | `reasons/llm.py` | Multi-provider LLM abstraction (anthropic/vertex/openai/langfuse) underpinning `ask`, `derive`, `mind_service`, `review*`. |
| 11 | `reasons_lib/__init__.py` + `reasons/__init__.py` | The **mirror packages** must be understood before trusting which copy is canonical (see below). |
| 12 | `tests/conftest.py` | Shows how to construct a TMS in-memory / on-temp-db — the fastest way to get a runnable mental model. |
| 13 | `reasons/embeddings.py` | Self-contained semantic-search subsystem (L2 normalization, per-request embedding quirks) — a good case study for how feature modules wrap the core. |
| 14 | `reasons/check_stale.py` (+ `check_quotes.py`, `merkle.py`) | Source-freshness machinery: line pins, hashes, git resolution — the most subtle non-TMS logic and the source of large test files. |
| 15 | `CLAUDE.md` / `.claude/skills/reasons` | Repo-specific agent guidance; likely states which package is canonical and conventions to follow. |

## 2. Architecture Sketch

`ftl-reasons` is a **CLI-first, layered Truth Maintenance System**: a thin `cli.py` parser delegates to business logic, most of which is funneled through `api.py` so the same operations are reusable from `mcp_server.py`. The core TMS engine — node/justification/nogood graph, cascade propagation in `derive.py`, consistency checks in `verify.py`, and backtracking in `contradictions.py` — operates over a persistent model in `storage.py` (SQLite default, Postgres via `pg.py`). Everything else (`llm.py`, `embeddings.py`, `ask.py`, `check_stale.py`, `check_quotes.py`, `build_wiki.py`, `export_*`, `cluster.py`, `merkle.py`, `review*`) is a **feature/plugin layer** wrapped around that core, largely gated by optional extras in `pyproject.toml`. The repo ships **two near-identical packages** (`reasons/` and `reasons_lib/`) — `reasons/` has extra modules (`check_quotes.py`, `merkle.py`) — so an early task is determining which is authoritative vs. vendored/legacy.

## 3. Module Map

- **`reasons/`** — active package: CLI + MCP entry points, TMS engine, storage, feature modules, and extras present only here (`check_quotes.py`, `merkle.py`).
- **`reasons_lib/`** — mirrored copy: same ~30 modules (missing `check_quotes.py` and `merkle.py`). Treat as *possibly* stale/vendored until `__init__.py` files confirm the relationship.
- **`tests/`** — ~70 pytest files; divide into (a) core TMS semantics tests (`test_backtracking`, `test_dialectical`, `test_defeat_*`, `test_outlist`, `test_dependents_integrity`), (b) storage/round-trip (`test_storage`, `test_pg*`, `test_roundtrip`), (c) CLI/feature tests (`test_ask*`, `test_check_stale*`, `test_export*`), (d) integration (`test_mcp_server`, `test_mind_service`).
- **`.github/workflows/tests.yml`** — CI matrix (likely extra-gated for `pg`, `cluster`, `mcp`).
- **`.claude/skills/reasons`** — agent skill/config, likely mirrors CLI semantics for tooling.
- **`reasons.db`** — a checked-in dev database; useful as a schema artifact.
- **Root docs** — `README.md` (spec), `CHANGELOG.md` (evolution), `CLAUDE.md`/`CONTRIBUTING.md` (conventions).

## 4. Exploration Strategy

1. **Domain first**: `README.md` → `CLAUDE.md` to internalize SL/CP/outlist/nogood semantics.
2. **Config**: `pyproject.toml` to map entry points, extras, and the dual-package layout.
3. **Resolve the mirror**: diff `reasons/__init__.py` and `reasons_lib/__init__.py`; `git log` on both directories; confirm which one `import reasons` (and `reasons.cli:main`) actually resolves to.
4. **Outer shell**: `reasons/cli.py:main` — enumerate commands and note which module each delegates to.
5. **Data model**: `reasons/storage.py` — schema for nodes, justifications, nogoods, metadata, embeddings.
6. **Core engine**: `reasons/derive.py` → `reasons/verify.py` → `reasons/contradictions.py` (propagation → consistency → backtracking).
7. **Interfaces**: `reasons/api.py` and `reasons/mcp_server.py`.
8. **Feature layer** (breadth-first): `metadata.py`, `check_stale.py`/`check_quotes.py`/`merkle.py`, `llm.py`, `embeddings.py`, `ask.py`, `compact.py`, `build_wiki.py`, `review*`.
9. **Testing harness**: `tests/conftest.py` and a "golden" propagation test (`test_backtracking.py` or `test_dialectical.py`) to run and mutate.
10. Work outward into `pg.py`, `hf.py`, `cluster.py`, `import_*`/`export_*` only after the core model is solid.

## Topics to Explore

- [file] `README.md` — Canonical TMS semantics (nodes, SL/CP, outlist, nogood, cascade, backtracking); read before any code.
- [file] `pyproject.toml` — Entry points, optional extras, and the unexplained dual-package (`reasons` + `reasons_lib`) layout.
- [general] `reasons-vs-reasons_lib` — Determine which package is canonical/imported vs. vendored legacy; `reasons/` has extra `check_quotes.py` and `merkle.py`.
- [file] `reasons/cli.py` — Primary entry point; command surface and dispatch map to every subsystem.
- [function] `reasons/cli.py:main` — Argument parsing and command routing; best single call site to trace all operations.
- [file] `reasons/storage.py` — SQLite (and pluggable Postgres) persistence: node/justification/nogood/metadata/embedding schema.
- [file] `reasons/derive.py` — Propagation engine: retraction cascade, restoration without rederivation, budgeted derivation.
- [file] `reasons/verify.py` — Consistency/nogood verification wiring into propagation.
- [file] `reasons/contradictions.py` — Dependency-directed backtracking — the headline TMS feature.
- [file] `reasons/api.py` — Programmatic contract shared by CLI and MCP; the "clean" internal interface.
- [file] `reasons/mcp_server.py` — Second entry point (`reasons-mcp`); how beliefs are exposed to LLM agents.
- [file] `reasons/metadata.py` — Cross-cutting node metadata (access tags, source pins, hashes); touches most modules and tests.
- [file] `reasons/llm.py` — Multi-provider LLM abstraction under `ask`, `derive`, `review*`, `mind_service`.
- [file] `tests/conftest.py` — Fixtures that construct a running TMS; fastest way to get an executable mental model.
- [general] `justification-model` — SL vs. CP vs. outlist semantics and how multiple justifications combine for a node's truth value.
