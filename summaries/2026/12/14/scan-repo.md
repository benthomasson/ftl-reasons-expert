---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Scan: repo

# Recon: `ftl-reasons` (v0.59.0)

A zero-dependency-required Python implementation of Doyle's 1979 Truth Maintenance System, shipped as a CLI plus an MCP server. Two things stand out before reading any code: **there are two near-identical packages** (`reasons/` and `reasons_lib/`), and the surface area (37 modules) is far larger than the core algorithm — most files are *verbs* around a small engine.

---

## 1. Critical Files

| # | File | Why it matters |
|---|------|----------------|
| 1 | `reasons/cli.py` | Primary entry point (`reasons = reasons.cli:main`). The command table is the most compact, complete inventory of what the system can do — read this second, after the README. |
| 2 | `reasons/storage.py` | The persistence layer and de-facto **data model**: nodes, truth values, justifications, inlist/outlist, nogoods, source pins, embeddings. Nearly every other module imports it. This is where the schema is defined; understand it before the algorithm. |
| 3 | `reasons/network.py` | Almost certainly the TMS engine: propagation, retraction cascade, restoration, dependency-directed backtracking. The intellectual core and the thing all the tests exercise. |
| 4 | `reasons/derive.py` | Justification construction — SL vs CP, `--sl`/`--unless` semantics, dependency wiring. Defines how the graph is *built*, complementing how it is *propagated*. |
| 5 | `reasons/api.py` | Programmatic facade + shared types. Likely the stable contract consumed by `mcp_server`, `mind_service`, `ask`, and the LLM layers. Cheapest way to see the intended public API without the CLI's argparse noise. |
| 6 | `reasons/contradictions.py` | Nogoods and the backtracking search — the feature the project is actually *about* ("dependency-directed backtracking" is in the package description). |
| 7 | `reasons/metadata.py` | Cross-cutting: sources, hashes, line pins, access tags, timestamps. Touched by `check_stale`, `check_quotes`, `pin-lines`, `export`, and `embed` filtering — a hub you cannot skip. |
| 8 | `reasons/mcp_server.py` | Second entry point (`reasons-mcp`). Its tool schemas reveal the *agent-facing* API and how the maintainers expect LLMs to drive the network. Pairs with `mcp_client.py`. |
| 9 | `reasons/import_beliefs.py` + `reasons/export_markdown.py` | Define the external interchange format (`beliefs.md` + `nogoods.md`). Round-trip fidelity here (`tests/test_roundtrip.py`) constrains the internal model more than anything else. |
| 10 | `reasons/pg.py` | The Postgres backend. Reading it in parallel with `storage.py` exposes where the storage *abstraction boundary* actually is — and where it leaks (see `tests/test_pg_dispatch.py`). |
| 11 | `reasons/merkle.py` | Present only in `reasons/`, not `reasons_lib/`; paired with `tests/test_sync_agent.py` and `import_agent.py`. Likely content-addressed hashing for syncing networks between instances. Small file, high signal about intended deployment topology. |
| 12 | `tests/conftest.py` | Fixtures show how a network/DB is constructed and torn down. Fastest possible route to a working mental model of the domain API and its invariants. |
| 13 | `CLAUDE.md` | Repo-local conventions for agents; may already contain the architecture summary and the reasons/reasons_lib rationale. Check early — it can invalidate inferences below. |
| 14 | `reasons_lib/` (whole dir) | **Resolve this first.** It mirrors `reasons/` minus `check_quotes.py` and `merkle.py`. Both are in `packages = [...]`. Is it a vendored copy for embedding in another project, a git-subtree sync target, or dead duplication? Every later decision depends on which package is canonical. |

---

## 2. Architecture Sketch

This is a **CLI-first, SQLite-backed TMS** with a small algorithmic core (nodes, SL/CP justifications, inlist/outlist, nogoods, propagation) surrounded by a large ring of thin command handlers. Persistence is abstracted behind a storage layer with SQLite as the default and Postgres as an optional backend (`pg` extra), and the same layer holds adjacent concerns — source hashes and line pins, per-model embedding vectors, access tags — so `storage.py` is much more than a DAO. The system is deliberately dependency-free at runtime (`dependencies = []`), with everything else gated behind extras: `pg`, `cluster`, `mcp`, `api`/`llm`, `vertex`, `langfuse`, `openai`. Above the engine sit three consumer surfaces — the CLI, an MCP server, and a `mind_service` + `pubsub` service layer — plus ingestion/egress adapters (`import_beliefs`, `export_markdown`, `export_card`, `hf`, `import_agent`) and a set of LLM-assisted curation workflows (`review*`, `repair*`, `propose_update`, `derive`, `ask`). The bet is that the graph engine stays pure and cheap while the "believing agent" concerns grow outward.

---

## 3. Module Map

**Core engine (read first)**
- `storage.py`, `network.py`, `derive.py`, `verify.py`, `contradictions.py`, `metadata.py`, `merkle.py`

**Entry points / surfaces**
- `cli.py` (human), `mcp_server.py` + `mcp_client.py` (agent), `api.py` (library), `mind_service.py` + `pubsub.py` (service/long-running)

**Interchange & ingestion**
- `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `hf.py`, `build_wiki.py`

**Curation / LLM workflows** (all consumers of the engine, not the engine)
- `ask.py`, `derive.py`, `review.py`, `review_justifications.py`, `review_premises.py`, `repair.py`, `repair_premises.py`, `propose_update.py`, `report_belief.py`, `report_gated.py`, `llm.py`

**Search & retrieval**
- `embeddings.py`, `cluster.py`, `compact.py`

**Source-fidelity tooling**
- `check_stale.py`, `check_quotes.py`, `metadata.py` (pin/hash), `verify.py`

**Backends**
- `storage.py` (SQLite), `pg.py` (Postgres)

**Ops / packaging**
- `.github/workflows/tests.yml`, `pyproject.toml`, `CLAUDE.md`, `CHANGELOG.md`, `tests/`

> Note: `reasons.db` at the repo root is almost certainly a committed demo/test artifact, not configuration. Confirm it isn't load-bearing for any test before treating it as meaningful.

---

## 4. Exploration Strategy

1. **Disambiguate the duplication.** Diff `reasons/` against `reasons_lib/` (a `diff -rq` or the sync test in `tests/test_sync_agent.py`) and read `CLAUDE.md`. Do not read 37 modules twice.
2. **Entry point down.** `pyproject.toml` → `reasons/cli.py:main` → the subcommand table. You now know every capability and its name.
3. **Data model before algorithm.** `storage.py` (schema, truth values, how justifications are stored) → `tests/conftest.py` → `reasons/api.py`. Build the vocabulary: node, truth value, justification, inlist, outlist, nogood, source pin.
4. **The algorithm.** `derive.py` (how justifications get created) → `network.py` (propagate / cascade / restore / backtrack) → `contradictions.py`. Read alongside the two tests that encode the crispest invariants: `test_backtracking.py` and `test_defeat_with_scope.py`.
5. **Cross-cutting metadata.** `metadata.py`, then `verify.py` and `check_stale.py` — this is where the model gets its real-world weight (sources, hashes, staleness).
6. **Adapters.** `import_beliefs.py` + `export_markdown.py` + `test_roundtrip.py` — the format is the contract.
7. **Periphery, in decreasing centrality.** `mcp_server.py` (agent surface) → `pg.py` (second backend, tests the abstraction) → `compact.py`/`embeddings.py` (retrieval) → the `review*`/`repair*`/`llm.py` cluster (optional extras, largely independent).
8. **Skip on pass one:** `hf.py`, `export_card.py`, `build_wiki.py`, `cluster.py`, `network_cache`, `langfuse`/`vertex` integration — leaf features whose contracts are visible from the CLI table.

---

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Resolve the two-package duplication (`reasons/` vs `reasons_lib/`); determine which is canonical and whether this is vendoring, a sync target, or dead code. Everything downstream depends on this.
- [file] `CLAUDE.md` — Repo-local conventions and possibly an existing architecture summary; may make several inferences below moot.
- [file] `reasons/cli.py` — Primary entry point; the subcommand table is the complete capability inventory of the project.
- [function] `reasons/cli.py:main` — The dispatch root; shows how extras are conditionally imported and how the CLI degrades without optional deps.
- [file] `reasons/storage.py` — Persistence layer and de-facto data model: schema for nodes, justifications, inlists/outlists, nogoods, source pins, embeddings. Read before any algorithm file.
- [general] `truth-maintenance-data-model` — The core vocabulary: node, IN/OUT truth value, premise vs derived, justification, inlist/outlist, nogood. Needed before reading the propagation code.
- [file] `reasons/derive.py` — How justifications (SL vs CP) and dependencies are constructed; the graph-building half of the engine.
- [file] `reasons/network.py` — The TMS engine: propagation, retraction cascade, restoration, backtracking entry points.
- [file] `reasons/contradictions.py` — Nogood handling and dependency-directed backtracking; the project's distinguishing feature per its own description.
- [file] `tests/conftest.py` — Fixtures reveal how a network is constructed, isolated, and torn down — fastest route to the working domain API.
- [file] `reasons/api.py` — Programmatic facade and shared types; the stable contract consumed by the MCP server, service layer, and LLM workflows.
- [file] `reasons/mcp_server.py` — Second entry point; tool schemas document the intended agent-facing API.
- [file] `reasons/metadata.py` — Cross-cutting hub for sources, content hashes, line pins, and access tags; touched by staleness, quoting, export, and embedding filters.
- [file] `reasons/import_beliefs.py` — The `beliefs.md` ingestion format; with `export_markdown.py` it defines the external contract the internal model must satisfy.
- [file] `reasons/pg.py` — The Postgres backend; reading it against `storage.py` exposes where the storage abstraction genuinely separates and where it leaks.
- [general] `optional-extras-boundary` — How `pyproject` extras (`pg`, `cluster`, `mcp`, `llm`, `api`, `vertex`, `langfuse`, `openai`) map to lazily-imported modules, and what the zero-dependency core can actually do on its own.
