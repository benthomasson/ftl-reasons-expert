---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Scan: repo

# Repository Reconnaissance: `ftl-reasons`

A Truth Maintenance System (Doyle 1979) packaged as a CLI (`reasons`) plus an MCP server (`reasons-mcp`), with a large secondary layer for LLM-assisted belief review, semantic search, source-provenance checking, and import/export. Below is a prioritized view of what to read first and why.

---

## 1. Critical Files

| # | File | Why it matters |
|---|------|----------------|
| 1 | `CLAUDE.md` | Fastest orientation: project conventions, intent, and rules for agents/contributors. Complements `README.md`, which already documents the domain model (nodes, SL/CP justifications, outlist, nogoods, retraction cascade). |
| 2 | `reasons/cli.py` | **Primary entry point** (`reasons = "reasons.cli:main"`). The `main` dispatch plus one handler per command in the README is the most compact map of the entire feature surface and which modules each command touches. |
| 3 | `reasons/api.py` | **Programmatic seam** used by tests and (likely) every non-CLI caller. Understanding this reveals the "public vocabulary" of the engine — the set of operations a belief graph supports. |
| 4 | `reasons/storage.py` | **Persistence + schema.** SQLite (`reasons.db`) is where all state lives. Almost every feature module reads/writes here; the table layout encodes the node/justification/nogood/dependent model directly. |
| 5 | `reasons/network.py` | The belief graph / propagation layer — or an HTTP fetch layer (**ambiguous**; `test_network_cache.py` suggests caching, but the README consistently calls the belief graph "the network"). Resolve this early; it is either the heart of the TMS or a peripheral client. |
| 6 | `reasons/metadata.py` | Shared data-model conventions: node metadata fields, justification labels, confidence/source tags. Cross-cutting; reading it first makes the rest of the modules legible. |
| 7 | `reasons/verify.py` | Encodes the **invariants** that define correctness (no dangling dependents, consistent IN/OUT, valid nogoods). The tests (`test_dependents_integrity`, `test_backtracking`) mirror these. |
| 8 | `reasons/mcp_server.py` | **Second entry point** (`reasons-mcp`). Shows how the engine is exposed as agent tools, which is a good proxy for the "stable" API subset. |
| 9 | `reasons/import_beliefs.py` | Defines the **canonical `beliefs.md` interchange format** and auto-detects `nogoods.md`. Understanding this gives you a concrete, human-readable example of the whole model. |
| 10 | `reasons/check_stale.py` | Largest single feature by README word count: source pinning, line hashes, MOVED/STALE semantics, git fallback. Complex, high-risk logic worth reading carefully. |
| 11 | `reasons/compact.py` | Token-budgeted summarization for context injection — a headline use case and a good example of how the graph is traversed for output. |
| 12 | `reasons/embeddings.py` | Semantic search infrastructure, including subtle correctness concerns (per-request embedding, L2 normalization, dimension-change detection). Introduces the network/endpoint layer. |
| 13 | `reasons/derive.py` | Derivation logic (and likely defeater classification / budgeted search) — the "interesting" reasoning above plain propagation. |
| 14 | `tests/conftest.py` | Reveals how the system is bootstrapped in tests (fixtures for DB, CLI invocation, node creation). The cheapest way to learn the correct minimal setup. |
| 15 | `pyproject.toml` | Optional-dependency groups (`pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) precisely delineate which modules are core (zero deps) vs. optional layers. |

---

## 2. Architecture Sketch

The system is a **stateful belief store** built on SQLite: `storage.py` owns the schema and CRUD for nodes, justifications, nogoods, dependents, source pins, and embeddings, while a propagation layer (most likely `network.py`, possibly with `api.py` orchestrating) implements IN/OUT recomputation, the retraction cascade, restoration, and dependency-directed backtracking to premises. Two front doors sit on top — `cli.py` for humans and `mcp_server.py` for agents — both passing through `api.py`. Around that core is a **feature ring**: LLM-assisted reasoning and review (`ask`, `derive`, `review*`, `propose_update`, `report_*`, `repair*`), semantic search (`embeddings`, `cluster`, `hf`), provenance (`check_stale`, `check_quotes`, `merkle`, `export_card`), and interchange (`import_beliefs`, `import_agent`, `export_markdown`, `pg`). Notably, `reasons/` and `reasons_lib/` are near-duplicates with the same file names, but only `reasons/` is referenced by entry points and `reasons_lib/` omits newer modules (`check_quotes`, `embeddings`, `merkle`, `review_justifications`) — treat `reasons_lib/` as legacy/mirror until proven otherwise.

---

## 3. Module Map

- **Core engine & persistence** — `storage.py`, `network.py`, `api.py`, `metadata.py`, `verify.py`, `merkle.py`
- **Entry points / interfaces** — `cli.py` (human CLI), `mcp_server.py` + `mcp_client.py` (agent tools), `api.py` (library)
- **Reasoning & augmentation** — `derive.py`, `ask.py`, `compact.py`, `contradictions.py`, `propose_update.py`, `review.py`, `review_justifications.py`, `review_premises.py`, `repair.py`, `repair_premises.py`, `report_belief.py`, `report_gated.py`, `cluster.py`
- **Provenance & source freshness** — `check_stale.py`, `check_quotes.py`, `export_card.py`, plus `pin-lines`/`hash-sources` commands in `cli.py`
- **Interchange & ingestion** — `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `build_wiki.py`, `hf.py`, `pg.py`
- **Infrastructure & external services** — `llm.py`, `embeddings.py`, `network.py` (if HTTP), `pubsub.py`, `mind_service.py`
- **Tests** — `tests/conftest.py` plus ~70 test modules mirroring each feature; strongest signal for behavior (`test_backtracking`, `test_dialectical`, `test_dependents_integrity`, `test_migrate_defeaters`, `test_outlist`, `test_any_mode`).
- **Docs/config** — `CLAUDE.md`, `README.md`, `CHANGELOG.md`, `pyproject.toml`, `.claude/skills/reasons`.

---

## 4. Exploration Strategy

1. **Orient** — `CLAUDE.md`, `pyproject.toml`, then the `reasons` command table in `README.md` (already given). Establish the vocabulary: node, premise, SL/CP justification, inlist, outlist, nogood, cascade, restoration.
2. **Follow the entry point** — read `reasons/cli.py::main` and skim every command handler's imports. This yields a dependency fan-out map of the whole package in one pass.
3. **Core loop** — `api.py` → `storage.py` (schema first) → `network.py` (resolve the ambiguity: graph engine vs. HTTP client). Cross-check with `tests/conftest.py`, `tests/test_storage.py`, `tests/test_api.py`, `tests/test_backtracking.py`.
4. **Data model** — `metadata.py` + `verify.py` to learn the invariants that keep the graph consistent; match against `test_dependents_integrity`, `test_migrate_defeaters`.
5. **Interchange** — `import_beliefs.py` and `export_markdown.py`; a `beliefs.md` sample is the fastest concrete mental model of the schema.
6. **One complex feature end-to-end** — `check_stale.py` (pinning + hashes, highest complexity) or `compact.py` (short, output-oriented). Prefer `compact.py` first.
7. **Reasoning layer** — `derive.py`, then `ask.py`, `propose_update.py`, `review*`, `repair*`, consulting `test_derive*`, `test_dialectical`, `test_classify_defeaters`.
8. **Edges** — `mcp_server.py`, `embeddings.py`, `pg.py`, `hf.py`, `pubsub.py`, `mind_service.py`.
9. **Resolve duplication** — diff `reasons_lib/` vs `reasons/`; decide which is canonical before any refactor.

---

## Topics to Explore

- [file] `CLAUDE.md` — Project conventions, intent, and agent-facing rules; cheapest orientation before reading code.
- [file] `reasons/cli.py` — Primary entry point and complete command surface; each handler maps a feature to its module.
- [function] `reasons/cli.py:main` — The dispatcher that reveals the full set of commands and their module dependencies.
- [file] `reasons/api.py` — The programmatic seam; defines the stable vocabulary of operations over the belief graph.
- [file] `reasons/storage.py` — SQLite schema and CRUD for nodes/justifications/nogoods/dependents/pins/embeddings; the source of truth for state.
- [file] `reasons/network.py` — Likely the dependency-network propagation engine (or an HTTP layer — confirm via `test_network_cache.py`); either way, a pivot point for the architecture.
- [file] `reasons/metadata.py` — Shared node/justification metadata conventions used across most modules.
- [file] `reasons/verify.py` — Encodes the invariants that define correctness (dangling dependents, IN/OUT consistency, nogood validity).
- [file] `reasons/mcp_server.py` — Second entry point; shows the stable engine subset exposed as agent tools.
- [file] `reasons/import_beliefs.py` — Canonical `beliefs.md` / `nogoods.md` interchange format; fastest concrete model of the schema.
- [file] `reasons/check_stale.py` — Most complex feature: source pinning, line hashes, MOVED vs STALE, git fallback.
- [file] `reasons/compact.py` — Token-budgeted graph summarization; small, self-contained example of graph traversal for output.
- [file] `tests/conftest.py` — Test fixtures revealing minimal bootstrap and the intended usage pattern.
- [general] `reasons-vs-reasons_lib` — Near-duplicate packages with diverging module sets; determine which is canonical and why both ship.
- [general] `truth-maintenance-invariants` — SL/CP justification semantics, outlist non-monotonicity, nogood handling, and cascade/restoration rules that every module assumes.
