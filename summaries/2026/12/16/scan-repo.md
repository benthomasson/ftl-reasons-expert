---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Scan: repo

# Initial Reconnaissance — `ftl-reasons`

## 1. Critical Files (ranked by leverage)

| File | Why it matters |
|---|---|
| `pyproject.toml` | Declares **two** packages (`reasons`, `reasons_lib`), two console scripts (`reasons`, `reasons-mcp`), and a zero-runtime-dependency core with everything else optional (`pg`, `mcp`, `llm`, `cluster`). This is the map of what's load-bearing vs. bolt-on. |
| `README.md` | Only place the domain model is spelled out: node / justification (SL, CP, outlist) / nogood / DDB / non-monotonic reasoning. Essential vocabulary before reading code. |
| `reasons/__init__.py` | The public API surface. If it re-exports from `reasons_lib`, that answers the duplicate-package question immediately. |
| `reasons/cli.py` | Primary entry point (`reasons.cli:main`). ~40 subcommands; this is a live index of every feature the codebase supports. |
| `reasons/network.py` | Almost certainly the in-memory TMS graph: nodes, justifications, nogoods, dependents, propagation. Core logic. |
| `reasons/storage.py` | Persistence + schema for `reasons.db`. Everything (merkle, embeddings, pins, access tags) lands here; the schema is the real data model of record. |
| `reasons/derive.py` | Likely the derivation / dependency-directed-backtracking engine — the algorithm that makes this a TMS rather than a graph store. |
| `reasons/api.py` | Programmatic layer behind the CLI and MCP server; shows the shared contract between both frontends. |
| `reasons/mcp_server.py` | Second entry point (`reasons-mcp`). Exposes the network as MCP tools to LLM agents — a distinct, important consumer. |
| `reasons/verify.py` | Encodes invariants (cycles, dangling dependents, dependents integrity — all have dedicated tests). Best place to learn what "correct" means here. |
| `reasons/metadata.py` | Access tags / `--visible-to` visibility model, which cuts across storage, search, embeddings, and quotes. |
| `reasons_lib/__init__.py` | Needed to resolve why a near-duplicate package ships: stale fork, thin re-export, or a library/server split? |
| `tests/conftest.py` | Fixtures reveal the intended construction path (DB location, network setup, API bootstrap) faster than any single module. |
| `reasons/pg.py` | The Postgres backend is the clearest signal of where the storage abstraction boundary actually sits. |
| `CLAUDE.md` | Repo conventions for agents; likely states the canonical package and editing rules. |

## 2. Architecture Sketch

A pure-stdlib **Truth Maintenance System** library with a graph core (`network.py`) driven by a propagation engine (`derive.py`) and persisted through a storage layer (`storage.py` → SQLite; `pg.py` as an alternate backend). A thin `api.py` sits above storage/network and is consumed by two frontends: an argparse CLI (`cli.py`) and an MCP server (`mcp_server.py`) that exposes the belief network as tools to LLM agents. Optional, dependency-gated feature modules hang off the side — embeddings + clustering for semantic search, HuggingFace import/export, merkle-based sync/pubsub, LLM-assisted review/repair — all persisted into the same database with source-file hashing and line pins for staleness tracking. The shipping of both `reasons` and `reasons_lib` (with `reasons` a strict superset of modules) strongly suggests one is the evolved primary package and the other is a lagging copy or compatibility shim — resolving that is the first real question.

## 3. Module Map

- **`reasons/`** — primary package: CLI, API, MCP server, core TMS (`network`, `derive`, `verify`, `contradictions`), storage (`storage`, `pg`), metadata/access control, stale/quote checking, repair & review workflows, imports/exports.
- **`reasons_lib/`** — near-identical mirror missing `check_quotes`, `merkle`, `repair`, `repair_premises`, `review_justifications`, `review_premises`. Likely legacy or a library-only subset.
- **`tests/`** — 75+ files, behavior-named. Doubles as a feature inventory: propagation, backtracking, defeater scope, access tags, staleness/pins, embeddings, merkle, MCP, Postgres dispatch.
- **`.claude/skills/reasons`** — agent-facing skill definition; encodes the intended CLI usage contract.
- **`.github/workflows/tests.yml`** — how the optional dependency matrix is exercised.
- **Config/docs** — `pyproject.toml` (build + entry points), `README.md` + `CLAUDE.md` + `CHANGELOG.md` (domain + conventions), `reasons.db` (a checked-in example database).

## 4. Exploration Strategy

1. **Orient**: `README.md` → `CLAUDE.md` → `pyproject.toml`. Lock down vocabulary and the two entry points.
2. **Resolve the duplicate**: `reasons/__init__.py` and `reasons_lib/__init__.py` side by side. Decide the canonical package before reading anything else.
3. **Follow the entry**: `cli.py` for the command surface → `api.py` for the shared contract.
4. **Core model**: `network.py` → `derive.py` → `verify.py`, then `storage.py` (schema) and `contradictions.py`.
5. **Outward**: `mcp_server.py` (agent surface), then `metadata.py` (cross-cutting), then optional features (`embeddings`, `check_stale`, `merkle`, `pg`).
6. **Validation**: `tests/conftest.py` plus one end-to-end test (`test_roundtrip.py` or `test_derive.py`) to confirm the intended construction path.

## Topics to Explore

- [general] `package-identity` — Determine why `reasons` and `reasons_lib` both ship and which is canonical; everything downstream depends on this answer.
- [file] `pyproject.toml` — Entry points, optional dependency gates, and the dual-package declaration.
- [file] `README.md` — Canonical statement of the node/justification/nogood/outlist model.
- [file] `reasons/__init__.py` — Public API surface; likely reveals re-export relationships with `reasons_lib`.
- [file] `reasons/cli.py` — Primary entry point; a complete feature index via its ~40 subcommands.
- [function] `reasons/cli.py:main` — Top-level dispatch; shows how commands map to the API layer.
- [file] `reasons/api.py` — Shared programmatic contract consumed by both the CLI and MCP server.
- [file] `reasons/network.py` — Core TMS graph data structure: nodes, justifications, dependents.
- [file] `reasons/derive.py` — Propagation and dependency-directed backtracking engine; the algorithmic heart.
- [file] `reasons/storage.py` — SQLite schema and persistence; the de-facto data model of record.
- [file] `reasons/verify.py` — Invariants (cycles, dangling dependents, dependents integrity); defines correctness.
- [file] `reasons/metadata.py` — Access tags and `--visible-to` filtering that cuts across all queries.
- [file] `reasons/mcp_server.py` — Second entry point; how the network is exposed as LLM tools.
- [file] `reasons/pg.py` — Postgres backend; reveals where the storage abstraction boundary lies.
- [file] `tests/conftest.py` — Fixtures showing the intended bootstrap path and typical network setup.
