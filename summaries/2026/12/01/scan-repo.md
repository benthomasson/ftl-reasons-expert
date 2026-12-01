---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Scan: repo

# Reconnaissance Report: `ftl-reasons`

## 1. Critical Files (ordered by importance)

| # | File | Why it matters |
|---|------|----------------|
| 1 | `reasons/cli.py` | Primary entry point (`reasons` script). Wires every user-facing command (add, retract, assert, nogood, trace, challenge, defend, import, export, compact, check-stale) to the engine. The command surface *is* the feature inventory. |
| 2 | `reasons/storage.py` | Almost certainly the persistence + data model core: SQLite schema for nodes, justifications, nogoods, propagation log, and the read/write primitives every other module calls. Everything else sits on top of this. |
| 3 | `reasons/verify.py` | The truth-maintenance algorithm itself — recomputing IN/OUT from justifications, propagation, retraction cascade, and restoration. This is the heart of the system per the README. |
| 4 | `reasons/contradictions.py` | Nogood detection + dependency-directed backtracking (retract the *responsible premise* with minimal disruption). The distinguishing feature vs. a naive TMS. |
| 5 | `reasons/derive.py` | Implements justification validity (SL/CP, inlist/outlist) — the actual semantics of "is this reason valid?" that `verify` calls into. |
| 6 | `reasons/network.py` | Dependency graph traversal: finding dependents, tracing back to premises, reachability/integrity checks. `trace`, cascade, and backtracking all depend on this. |
| 7 | `reasons/__init__.py` | Public package surface + version. Fastest way to see what's meant to be consumed externally vs. internal. |
| 8 | `reasons/api.py` | Programmatic (non-CLI) API — the second consumer surface alongside MCP; clarifies the "real" object model independent of argparse. |
| 9 | `reasons/mcp_server.py` | Second declared entry point (`reasons-mcp`). Exposes the system to LLM agents; pairs with `mcp_client.py` and signals the agent-integration goal. |
| 10 | `reasons/ask.py` | Query layer (README shows `reasons ask` behavior + LLM-backed Q&A). Reveals how questions map onto the belief graph. |
| 11 | `tests/conftest.py` | Test fixtures reveal how storage/DB is initialized and torn down, and hint at the intended "happy path" construction of a belief network. |
| 12 | `reasons/merkle.py` | Content hashing for source tracking (`check-stale`, `hash-sources`). **Notable:** present in `reasons/` but missing from `reasons_lib/` → flags the duplication as divergence, not a mirror. |
| 13 | `reasons/pg.py` | Optional Postgres backend. Confirms storage is abstracted behind an interface and defines the second persistence shape. |
| 14 | `reasons/llm.py` | Optional LLM abstraction (Anthropic/Vertex/OpenAI/Langfuse extras). Isolates the AI layer from the deterministic TMS core. |

**Critical recon note:** `reasons/` and `reasons_lib/` are near-identical duplicated packages, both declared in `pyproject.toml`. They already diverge (`merkle.py` exists only in `reasons/`). Confirm which is canonical before touching either — this is the single biggest architectural unknown.

## 2. Architecture Sketch

This is a **layered truth-maintenance engine**: `storage.py` defines a SQLite (optionally Postgres via `pg.py`) persistence model of nodes, justifications, and nogoods; `network.py` + `derive.py` + `verify.py` implement the propagation algorithm (SL/CP validity with inlist/outlist, cascading retraction, restoration, dependency-directed backtracking in `contradictions.py`). The engine is wrapped by at least three interface layers — a CLI (`cli.py`), an MCP server (`mcp_server.py`), and a programmatic API (`api.py`) — all sharing the storage layer. Cross-cutting feature modules (import/export, `check-stale`, `compact`, `build_wiki`, `cluster`, `llm`, `mind_service`) sit *around* the core and are optional via extras. Almost no runtime dependencies — the core is pure Python by design.

## 3. Module Map

**Core engine (understand these first)**
- `storage.py`, `verify.py`, `derive.py`, `network.py`, `contradictions.py`, `repair.py`, `repair_premises.py`, `compact.py`, `metadata.py`

**Persistence / infrastructure**
- `storage.py` (SQLite), `pg.py` (Postgres), `merkle.py` (content hashing), `pubsub.py`, `network.py`

**Interfaces / entry points**
- `cli.py` (main), `api.py`, `mcp_server.py` + `mcp_client.py`, `mind_service.py`

**Reasoning extensions (review / argumentation)**
- `review.py`, `review_justifications.py`, `review_premises.py`, `propose_update.py`, `report_belief.py`, `report_gated.py`, `ask.py`

**Import / export / docs**
- `import_beliefs.py`, `import_agent.py`, `export_card.py`, `export_markdown.py`, `build_wiki.py`, `check_stale.py`

**Optional ML / LLM**
- `llm.py`, `cluster.py`, `hf.py`

**Duplicate package**
- `reasons_lib/` — mirrored subset (missing `merkle.py`); determine canonical status before editing

## 4. Exploration Strategy

1. **Surface first:** `reasons/__init__.py` → `reasons/cli.py` (read the argparse dispatch) to enumerate what the system *claims* to do.
2. **Data model:** `reasons/storage.py` — schema + CRUD primitives. Nothing else is comprehensible without this.
3. **Core semantics:** `reasons/derive.py` (justification validity) → `reasons/verify.py` (propagation/cascade/restoration) → `reasons/network.py` (graph traversal).
4. **The "smart" part:** `reasons/contradictions.py` — nogoods and dependency-directed backtracking.
5. **Alternate surfaces:** `reasons/api.py`, then `reasons/mcp_server.py`.
6. **Behavioral spec:** `tests/conftest.py` + `test_backtracking.py`, `test_contradictions.py`, `test_dialectical.py`, `test_outlist.py` — tests are the most precise description of intended semantics.
7. **Optional/external layers last:** `llm.py`, `pg.py`, `cluster.py`, `merkle.py`.
8. **Resolve the duplication:** diff `reasons/` vs `reasons_lib/` before any edit.

## Topics to Explore

- [general] `reasons-vs-reasons-lib-duplication` — Two near-identical packages are both shipped; `reasons_lib` is already missing `merkle.py`. Which is canonical, and is one a legacy rename still retained for compatibility?
- [file] `reasons/cli.py` — Command dispatch and the authoritative inventory of system capabilities; entry point `reasons`.
- [function] `reasons/cli.py:main` — Wires argparse to the engine for every documented command.
- [file] `reasons/storage.py` — SQLite schema + persistence primitives (nodes, justifications, nogoods, log) that every other module builds on.
- [file] `reasons/derive.py` — Justification-validity semantics (SL/CP, inlist/outlist) — the formal core of "why is a belief believed?"
- [file] `reasons/verify.py` — Propagation, retraction cascade, and restoration algorithm; the TMS heart.
- [function] `reasons/verify.py:propagate` (or equivalent recompute) — Recomputes all truth values after an assert/retract; the cascade entry point.
- [file] `reasons/contradictions.py` — Nogood recording and dependency-directed backtracking (minimal-disruption premise retraction).
- [file] `reasons/network.py` — Dependency-graph traversal: `trace` back to premises, find dependents, integrity checks.
- [file] `reasons/api.py` — Programmatic object model, distinct from the CLI/MCP surfaces; clarifies the "real" API.
- [general] `non-monotonic-outlist` — The outlist mechanism (`--unless`) enabling default reasoning and dialectical challenge/defend; inspect `derive.py` + `test_outlist.py` + `test_dialectical.py`.
- [file] `reasons/mcp_server.py` — Second entry point (`reasons-mcp`); how the belief network is exposed to LLM agents.
- [file] `reasons/merkle.py` — Content hashing used by `check-stale`/`hash-sources`; also the divergence marker between the two packages.
- [file] `tests/conftest.py` — Fixture conventions: how a belief network is constructed/cleaned in tests; the fastest way to learn the intended happy path.
- [general] `review-and-repair-pipeline` — `review*.py`, `repair*.py`, `propose_update.py`, `report_*.py` form a secondary layer above the core; understand how belief revision/curation is orchestrated.
- [file] `reasons/pg.py` — Postgres backend showing the storage abstraction boundary; confirms multi-backend design.
