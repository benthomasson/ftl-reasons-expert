---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Scan: repo

# Repository Reconnaissance: `ftl-reasons`

## 1. Critical Files to Understand First

| # | File | Why it matters |
|---|------|----------------|
| 1 | `README.md` | The only doc that fully explains the domain model (IN/OUT nodes, SL/CP justifications, inlist/outlist, nogoods, retraction cascade, restoration, dependency-directed backtracking). Every other file maps to a concept here. |
| 2 | `CLAUDE.md` | Agent-facing conventions file. Usually contains architecture notes, invariants, and "how to run/verify" instructions — often more current than README. |
| 3 | `pyproject.toml` | Declares the two entry points (`reasons.cli:main`, `reasons.mcp_server:main`), the two shipped packages (`reasons`, `reasons_lib`), and the dependency-free core with heavy optional extras (`pg`, `mcp`, `llm`, `cluster`, `api`, `vertex`, `openai`). Tells you the intended layering: pure-Python core + pluggable backends. |
| 4 | `reasons/__init__.py` | Public API surface of the library. Reveals which functions/classes are considered canonical (`add_node`, `retract`, `assert`, `explain`, etc.) versus internal helpers. |
| 5 | `reasons/storage.py` | Almost certainly the persistence + truth-value engine: SQLite schema (`reasons.db`), node/justification/nogood records, and the `propagate`/cascade logic referenced by the `reasons propagate`, `reasons retract`, `reasons assert` CLI commands. Start here to understand the data model. |
| 6 | `reasons/cli.py` | Primary entry point. Maps every user-facing command in the README to library functions — the single best "table of contents" for the whole system. |
| 7 | `reasons/contradictions.py` | Home of nogoods and dependency-directed backtracking — the algorithmically hardest, most distinctive part of a TMS. Correctness here defines the system's value. |
| 8 | `reasons/metadata.py` | Node metadata, source pinning, labels, and probably the fields `check_stale`, `hash-sources`, and `export-markdown` depend on. Cross-cutting type definitions live here. |
| 9 | `reasons/merkle.py` | Source-hashing primitive that powers `hash-sources` and stale detection. Small but load-bearing for the "beliefs grounded in sources" workflow. |
| 10 | `reasons/check_stale.py` | Turns merkle hashes into the `reasons check-stale` report (`5 fresh, 14 STALE`). Key user-facing integrity feature. |
| 11 | `reasons/mcp_server.py` | Second declared entry point — exposes the belief network as an MCP tool server. Important if the project's primary consumption mode is agent tooling. |
| 12 | `reasons/derive.py` + `reasons/ask.py` | LLM-facing reasoning layer. `test_derive.py`/`test_derive_budget.py` and `test_ask.py`/`test_ask_mcp.py` suggest these do prompt-driven belief derivation and Q&A with token budgets. |
| 13 | `reasons/network.py` | **Caution:** despite the name this is likely *not* the TMS propagation engine — `test_network.py` and `test_network_cache.py` point to a cached remote client (paired with `mind_service.py`, `pg.py`, `pubsub.py`). Confirm this early to avoid confusing it with the core graph algorithms. |
| 14 | `tests/conftest.py` | Test fixtures are the most reliable "how do I call this?" documentation. Expect in-memory or temp-file SQLite setup and canonical node/justification builders. |
| 15 | `reasons_lib/` (whole package) | A near-mirror of `reasons/` with a one-file delta (`merkle.py` missing in `reasons_lib`, `storage.py` present in both). You must resolve whether one is the implementation and the other a shim/legacy alias, or generated — otherwise you'll read everything twice and edit the wrong copy. |

## 2. Architecture Sketch

`ftl-reasons` is a **CLI-first, dependency-free Python library implementing a Doyle-style Truth Maintenance System**, with SQLite as the default store (`reasons.db`) and optional Postgres (`pg.py`), MCP (`mcp_server.py`/`mcp_client.py`), LLM (`llm.py`, `api.py`), and embedding (`cluster.py`, `compact.py`) backends activated via extras. The core is a **belief graph of IN/OUT nodes with SL/CP justifications and outlists**, propagated inside `storage.py`/`contradictions.py`, where retraction cascades and restoration are computed and nogoods trigger dependency-directed backtracking to a minimal responsible premise. On top of this core sit thin **presentation layers**: `cli.py` (CLI), `mcp_server.py` (agent tools), `ask.py`/`derive.py` (LLM query/derivation), and `import_beliefs.py`/`export_markdown.py`/`export_card.py` (beliefs.md interchange). A **maintenance/agent tier** (`check_stale.py`, `merkle.py`, `propose_update.py`, `review_*.py`, `repair_*.py`, `contradictions.py`) reconciles the graph against external sources and human review. The duplicated `reasons/` and `reasons_lib/` packages indicate either an in-progress rename or a public/compat split that must be clarified before touching shared logic.

## 3. Module Map

- **Core TMS engine:** `storage.py`, `contradictions.py`, `metadata.py`, plus `derive.py` if it is graph-level rather than LLM-level. Owns nodes, justifications, nogoods, propagation, cascade, restoration.
- **Entry points / interfaces:** `cli.py` (main), `mcp_server.py`, `mcp_client.py`, `api.py`, `mind_service.py`.
- **Reasoning & query over beliefs:** `ask.py`, `explain`/`trace` (likely in `cli.py` or `storage.py`), `derive.py`, `repair.py`, `repair_premises.py`.
- **Source integrity:** `merkle.py`, `metadata.py`, `check_stale.py`, `hf.py`, `import_agent.py`, `import_beliefs.py`, `import_json` (tested).
- **Interchange / export:** `export_markdown.py`, `export_card.py`, `import_beliefs.py`, `import_agent.py`.
- **Summarization / context shaping:** `compact.py`, `cluster.py`, `build_wiki.py`.
- **Maintenance agents & review loop:** `propose_update.py`, `review.py`, `review_justifications.py`, `review_premises.py`, `report_belief.py`, `report_gated.py`.
- **Integrations / infra:** `pg.py`, `pubsub.py`, `network.py`, `llm.py`, `api.py`, `hf.py`, `cluster.py`.
- **Config, CI, tooling:** `pyproject.toml`, `.github/workflows/tests.yml`, `CLAUDE.md`, `.claude/skills/reasons/`, `.forge/{report,proposed-entries}.json`.
- **Tests:** `tests/` — 60+ files; treat `conftest.py` + a small slice (`test_storage.py`, `test_contradictions.py`, `test_merkle.py`, `test_propose_update.py`) as the executable spec.
- **Duplicated code:** `reasons/` vs `reasons_lib/` — identical file list; must be disambiguated.

## 4. Exploration Strategy

1. **Context first:** `README.md` → `CLAUDE.md` → `pyproject.toml`. Lock the domain vocabulary (IN/OUT, SL/CP, inlist/outlist, nogood, cascade, restoration).
2. **Resolve the duplication:** diff `reasons/` vs `reasons_lib/` for one or two files (e.g. `merkle.py`, `storage.py`) to determine which is authoritative. Do this before reading any implementation.
3. **Data model:** `reasons/__init__.py` → `reasons/storage.py`. Understand node/justification/nogood tables and the propagate function; this is the spine.
4. **Public surface:** `reasons/cli.py` and its `main`. This enumerates every capability and points into the modules that implement each command.
5. **Core algorithm:** `reasons/contradictions.py` (nogoods, DDB) and, if applicable, `reasons/derive.py`. Back this with `tests/test_contradictions.py`, `test_backtracking.py`, `test_dialectical.py`, `test_defeat_justification.py`.
6. **Metadata & integrity:** `reasons/metadata.py` → `reasons/merkle.py` → `reasons/check_stale.py`, validated by `test_merkle.py`/`test_check_stale*.py`.
7. **Integration tiers (only after core):** `mcp_server.py`, `ask.py`, `derive.py`, `propose_update.py`, `compact.py`, `cluster.py`, `pg.py`, `network.py`.
8. **Read tests last-but-continuously:** `tests/conftest.py` plus the tests co-located with each module as you go; they encode invariants (e.g. `test_dependents_integrity.py`, `test_dangling_dependents.py`, `test_roundtrip.py`) that no doc states.

---

## Topics to Explore

- [file] `README.md` — Canonical explanation of the TMS domain model (IN/OUT, SL/CP, outlist, nogood, cascade, restoration); anchors all terminology.
- [file] `CLAUDE.md` — Repository conventions, invariants, and run/verify instructions; often supersedes README for architecture truth.
- [file] `pyproject.toml` — Reveals packaging split (`reasons` + `reasons_lib`), entry points (`cli:main`, `mcp_server:main`), and the dependency-free-core / optional-backend architecture.
- [general] `reasons-vs-reasons_lib` — Two near-identical packages ship together; you must determine which is authoritative before reading or editing core logic.
- [file] `reasons/__init__.py` — Defines the public API surface; tells you which functions/classes are canonical for external callers.
- [file] `reasons/storage.py` — Persistence + propagation engine and the node/justification/nogood data model; the conceptual spine of the system.
- [file] `reasons/cli.py` — Primary entry point mapping every README command to library code; best table of contents for the codebase.
- [function] `reasons/cli.py:main` — Top-level CLI dispatch; shows how argparse subcommands route to core, MCP, import/export, and maintenance operations.
- [file] `reasons/contradictions.py` — Nogood recording and dependency-directed backtracking; the algorithmically hardest and most distinctive logic.
- [file] `reasons/derive.py` — Belief derivation path; confirm whether it is graph-level justification construction or LLM-assisted reasoning (tests: `test_derive.py`, `test_derive_budget.py`).
- [file] `reasons/metadata.py` — Node metadata, source pinning, and labels; cross-cutting type definitions reused by stale-checking and export.
- [file] `reasons/merkle.py` — Source-hashing primitive underpinning `hash-sources` and `check-stale`; small but load-bearing for source integrity.
- [file] `reasons/check_stale.py` — Implements the `reasons check-stale` report; connects merkle hashes to user-visible belief freshness.
- [file] `reasons/network.py` — Clarify its true role: `test_network.py` / `test_network_cache.py` suggest a cached remote client, not the TMS propagation engine.
- [file] `tests/conftest.py` — Test fixtures and canonical node/justification builders; the most reliable executable documentation of the public API.
