---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Scan: repo

# Reconnaissance: `ftl-reasons` (Truth Maintenance System)

## Notable first observation

The repo ships **two parallel packages with near-identical module lists**: `reasons/` and `reasons_lib/`. The only structural difference visible is that `reasons/merkle.py` exists but `reasons_lib/merkle.py` does not. `pyproject.toml` declares both packages, but the entry points (`reasons.cli:main`, `reasons.mcp_server:main`) target `reasons`. This duplication is the single most important thing to understand early — it determines which tree is authoritative and whether `reasons_lib` is a compatibility shim, a rename-in-progress, or dead code.

## Critical Files

1. **`pyproject.toml`** — Declares both `reasons` and `reasons_lib` packages and both console entry points. Also reveals optional-dependency tiers (`pg`, `cluster`, `mcp`, `llm`) which map directly onto the "extra" modules in the source tree.

2. **`reasons/__init__.py`** — The public API surface. What is re-exported here is a strong proxy for what the maintainers consider the "core" of the TMS; also the fastest way to detect whether `reasons` shims `reasons_lib` or vice versa.

3. **`reasons/cli.py`** — Primary entry point and command dispatcher. The README lists ~20 commands (`add`, `retract`, `assert`, `explain`, `trace`, `nogood`, `challenge`, `defend`, `propagate`, `check-stale`, `compact`, `import-beliefs`, `export`, …). This file is the map of every capability and how it is wired.

4. **`reasons/storage.py`** — Almost certainly the data model and persistence layer: schema for **nodes**, **justifications** (SL/CP, inlist/outlist), **nogoods**, and the propagation **log**. This is where the TMS's truth maintenance invariants are encoded or from which they are read.

5. **`reasons/api.py`** — The programmatic service layer that mirrors CLI commands. If there is a central `TMS` class with `add_node`, `retract`, `assert`, `propagate`, `explain`, `trace`, it likely lives here (or is re-exported here from `storage.py`/`network.py`).

6. **`reasons/network.py`** and **`tests/test_network.py`** — Needs investigation: either the **justification graph** (belief network, cascade traversal) or the **mind-service network transport** (given `mind_service.py`, `mcp_client.py`, `pubsub.py`). The presence of `test_network_cache.py` hints at an HTTP/sync client; but the name collides with the belief-graph concept, so confirm early.

7. **`reasons/contradictions.py`** — Nogood management and **dependency-directed backtracking**. This is the algorithmically hardest part of the README and likely the deepest non-trivial file.

8. **`reasons/mcp_server.py`** — Second entry point (`reasons-mcp`). Determines how the tool is exposed to LLM agents via the Model Context Protocol; important for the "distributed mind" story.

9. **`reasons/check_stale.py`** — Source-hash staleness detection (`reasons check-stale`, `hash-sources`). Depends on **`merkle.py`**, which is missing from `reasons_lib` — a decisive clue about which tree is current.

10. **`reasons/pg.py`** — Postgres backend + backend-dispatch (paired with `tests/test_pg_dispatch.py`). Confirms the architecture supports pluggable storage; useful for understanding the storage abstraction boundary.

11. **`reasons_lib/__init__.py`** — Read alongside `reasons/__init__.py` to resolve the duplication question (shim vs. fork vs. legacy).

12. **`tests/test_cli.py`, `tests/test_storage.py`, `tests/test_network.py`, `tests/test_add_justification.py`, `tests/test_backtracking.py`** — Behavioral specs for the core. The tests are named one-to-one with modules, so reading the test file is often faster than reading the implementation.

13. **`CLAUDE.md`** (and `.claude/skills/reasons`)** — Project-specific operating instructions and a possible skill definition. Tells you the maintainers' intended workflows and conventions.

14. **`README.md`** — Already provided; functions as the conceptual spec (Doyle 1979 TMS, SL/CP justifications, inlist/outlist, cascade, restoration, dialectical challenge/defend).

15. **`.forge/proposed-entries.json` and `.forge/report.json`** — Likely auto-generated metadata from some "forge" pipeline; lower priority, but a quick look may reveal the intended public surface / wiki entries.

## Architecture Sketch

This is a **Truth Maintenance System** re-implemented in Python, layered on top of a pluggable storage backend (`storage.py` for SQLite, `pg.py` for Postgres). The core model is a graph of **nodes** (premises and derived beliefs), **justifications** (SL/CP, with inlist/outlist for non-monotonic reasoning), and **nogoods** (contradictions); the engine maintains truth values via **retraction cascades** and **restoration** and resolves conflicts through **dependency-directed backtracking** (`contradictions.py`). A large `cli.py` exposes ~20 commands, mirrored by a programmatic `api.py`, with two official front doors: the CLI (`reasons`) and an MCP server (`reasons-mcp`). Layered capabilities — LLM derivation (`derive.py`, `llm.py`, `ask.py`), import/export (`import_beliefs.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`), source-staleness hashing (`check_stale.py`, `merkle.py`), and dialectical review (`review*.py`, `report*.py`) — live in sibling modules and depend on the core. A second package, `reasons_lib`, duplicates the module tree minus `merkle.py`, strongly suggesting a rename/compat shim that must be resolved before trusting any file listing.

## Module Map

- **Core engine / data model**: `storage.py`, `api.py`, `network.py` (confirm), `contradictions.py`, `merkle.py`, `verify.py`, `metadata.py`
- **CLI & service surfaces**: `cli.py`, `mcp_server.py`, `mcp_client.py`, `mind_service.py`, `pubsub.py`, `hf.py`
- **Reasoning & derivation**: `derive.py`, `ask.py`, `llm.py`, `cluster.py`, `propose_update.py`, `import_agent.py`
- **Belief ingestion / export**: `import_beliefs.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`
- **Quality / review / repair**: `review.py`, `review_justifications.py`, `review_premises.py`, `repair.py`, `repair_premises.py`, `report_belief.py`, `report_gated.py`
- **Source tracking**: `check_stale.py`, `merkle.py` (hashing)
- **Persistence backends**: `storage.py` (SQLite), `pg.py` (Postgres) — with `tests/test_pg_dispatch.py` indicating a dispatch/abstraction layer
- **Packaging / infra**: `pyproject.toml`, `README.md`, `CLAUDE.md`, `.github/workflows/tests.yml`, `.forge/`, `.claude/skills/`

## Exploration Strategy

1. **Resolve the duplication first**: diff `reasons/` vs `reasons_lib/` (start with `__init__.py` and `cli.py`). Everything downstream depends on which tree is authoritative.
2. **Read `pyproject.toml` + `README.md`** (done) to fix the vocabulary: node, justification, SL/CP, inlist/outlist, nogood, cascade, restoration.
3. **Trace entry points**: `reasons/cli.py:main` → dispatch → `api.py` → core engine. Then `mcp_server.py` for the second door.
4. **Study the data model in `storage.py`** — tables, invariants, and how justifications are stored (this shapes the whole system).
5. **Then the engine**: `api.py`/`network.py` for propagation, and `contradictions.py` for backtracking.
6. **Then the layered modules** (import/export, derivation, stale-checking) as needed, using the matching `tests/test_*.py` file as the spec.

## Topics to Explore

- [file] `pyproject.toml` — Two declared packages, two entry points, and optional-dependency tiers that map onto the module tree; the fastest way to fix the vocabulary and packaging boundaries.
- [file] `reasons/__init__.py` — Public API surface of the primary package; reveals what is considered "core" and whether `reasons` shims `reasons_lib`.
- [file] `reasons/cli.py:main` — The central dispatcher wiring every README command; the map of all features and their call targets.
- [file] `reasons/storage.py` — Data model and persistence: nodes, justifications (SL/CP, inlist/outlist), nogoods, and the propagation log. The contracts that everything else obeys.
- [file] `reasons/api.py` — Suspected home of the programmatic TMS operations (`add`, `retract`, `assert`, `propagate`, `explain`, `trace`); the layer the CLI and tests exercise.
- [file] `reasons/network.py` — Ambiguous by name: either the belief-graph traversal/cascade engine or the mind-service transport client. Confirm via `tests/test_network.py` and `tests/test_network_cache.py` before trusting it.
- [file] `reasons/contradictions.py` — Nogood detection and dependency-directed backtracking; the algorithmic core behind `reasons nogood A B`.
- [file] `reasons/mcp_server.py` — Second console entry point (`reasons-mcp`), exposing the TMS to LLM agents; important for the "distributed mind" orientation of this project.
- [file] `reasons/pg.py` — Alternate Postgres backend and storage dispatch; clarifies whether storage is abstracted or if `storage.py` is SQLite-only.
- [file] `reasons/check_stale.py` — Source-hash staleness detection (`reasons check-stale`, `hash-sources`); the reason `merkle.py` exists in one tree but not the other.
- [file] `reasons_lib/__init__.py` — Read side-by-side with `reasons/__init__.py` to settle whether `reasons_lib` is a shim, a legacy fork, or dead code.
- [general] `reasons-vs-reasons_lib-duplication` — Determine the authoritative package before reading anything else; the presence of `merkle.py` only in `reasons/` suggests `reasons` is current, but this must be verified.
- [general] `truth-maintenance-core-concepts` — Doyle TMS model as implemented here: SL/CP justifications, inlist/outlist for non-monotonic defaults, retraction cascade, restoration, dependency-directed backtracking, and the dialectical `challenge`/`defend` layer.
- [file] `tests/test_add_justification.py` + `tests/test_backtracking.py` — Behavioral specs for the two hardest core operations; often faster to read than the implementation.
- [file] `CLAUDE.md` — Maintainer-authored operating instructions and intended workflows; explains conventions and possibly the `reasons_lib` situation.
