---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Scan: repo

# Repository Reconnaissance: ftl-reasons

## 1. Critical Files

| File | Why it matters |
|------|----------------|
| `reasons/network.py` | **The core engine.** The TMS domain logic (nodes, IN/OUT status, SL/CP justifications, propagation, retraction cascades, restoration) must live here — nearly every other module operates on this graph. |
| `reasons/storage.py` | **Persistence layer.** The SQLite schema and round-trip logic; every feature reads/writes through it. Understanding the schema is understanding the data model. |
| `reasons/cli.py` | **Primary entry point** (`reasons = reasons.cli:main`). Its dispatch table is a complete map of the ~30 commands to their feature modules. |
| `reasons/api.py` | **Programmatic surface.** Likely the interface the 2,149 tests and services build on — often a better read than the CLI for understanding intended usage. |
| `reasons/contradictions.py` | **The differentiating feature.** Nogood recording and dependency-directed backtracking — the algorithmically interesting part of Doyle's TMS. |
| `reasons/derive.py` | Derivation/recomputation logic for derived nodes (with budgeting per `test_derive_budget`) — the other half of the propagation story. |
| `reasons/metadata.py` | Source references, hashes, and pin-lines. The backbone of the source-grounding subsystem (`check-stale`, `check-quotes`, `hash-sources`) that makes beliefs auditable against real files. |
| `reasons/llm.py` | **Shared LLM client** behind a large ring of AI-backed features (`ask`, `review*`, `repair*`, `cluster`, `build_wiki`, `compact`). One integration point for many modules. |
| `reasons/mcp_server.py` | **Second entry point** (`reasons-mcp = reasons.mcp_server:main`). Defines the agent-facing tool surface — tells you what external agents can do with the system. |
| `reasons/pg.py` | Postgres backend. Combined with `storage.py` and `test_pg_dispatch`, reveals the storage abstraction boundary and dispatch pattern. |
| `reasons/import_beliefs.py` | The `beliefs.md` registry format — the human-readable interchange format that pairs with `export_markdown.py` for round-tripping. |
| `reasons/pubsub.py` | Change-event mechanism — how the system notifies subscribers when beliefs flip IN/OUT. Key to the service-oriented architecture. |
| `tests/conftest.py` | Shared fixtures show how the system is instantiated in practice (in-memory vs. file DB, seeded networks). Fastest way to learn the API. |

**Open question to resolve immediately:** `reasons/` and `reasons_lib/` are near-duplicates (33 of 35 files shared; `reasons/` adds `check_quotes.py`, `embeddings.py`, `merkle.py`). Entry points bind to `reasons.*`, so that's the live package — but check both `__init__.py` files and `CLAUDE.md`/`CHANGELOG.md` to determine whether `reasons_lib` is a legacy copy, a sync target, or a wrapper layer.

## 2. Architecture Sketch

This is a layered, dependency-free core with opt-in integrations: a truth-maintenance engine (`network.py`, `contradictions.py`, `derive.py`) operates on a belief graph persisted through a storage abstraction (`storage.py` for SQLite, `pg.py` for Postgres), with `metadata.py` anchoring beliefs to source files via hashes and line pins. Above the core sit three interfaces — `cli.py` (human), `mcp_server.py` (agent), and `api.py` (programmatic) — plus `pubsub.py`/`mind_service.py` for event-driven and long-running access. A wide ring of feature modules (import/export, check-stale, check-quotes, compact, cluster, embeddings, review, repair, ask, build_wiki) orchestrates the core and increasingly leans on `llm.py`. The deliberate `dependencies = []` in pyproject keeps the core stdlib-only, with every integration (pg, LLM, clustering, MCP) behind an optional extra.

## 3. Module Map

**`reasons/`** — the live package:
- **Core engine:** `network.py`, `contradictions.py`, `derive.py`, `verify.py`, `repair.py`, `repair_premises.py`, `merkle.py` (integrity/state hashing)
- **Persistence & grounding:** `storage.py`, `pg.py`, `metadata.py`
- **Interfaces:** `cli.py`, `api.py`, `mcp_server.py`, `mcp_client.py`, `mind_service.py`, `pubsub.py`
- **LLM-backed workflows:** `llm.py`, `ask.py`, `review.py`, `review_premises.py`, `review_justifications.py`, `propose_update.py`, `report_belief.py`, `report_gated.py`, `cluster.py`, `compact.py`, `build_wiki.py`
- **Source grounding & I/O:** `check_stale.py`, `check_quotes.py`, `embeddings.py`, `import_beliefs.py`, `import_agent.py`, `hf.py`, `export_markdown.py`, `export_card.py`

**`reasons_lib/`** — near-duplicate of the above; relationship unverified (likely legacy or mirrored copy).

**`tests/`** — 2,149 pytest tests mirroring features nearly 1:1; `conftest.py` holds shared fixtures.

**Support** — `.github/workflows/tests.yml` (CI, likely SQLite + pg matrix), `.claude/skills/reasons` (agent workflow docs), root `CLAUDE.md`/`CHANGELOG.md` (project conventions and history).

## 4. Exploration Strategy

1. **Context first:** `CLAUDE.md` and `CHANGELOG.md` — the changelog likely explains the `reasons`/`reasons_lib` split.
2. **Resolve the duplication:** both `__init__.py` files — confirm which package is canonical before deep reading.
3. **Entry points:** `reasons/cli.py:main` → scan the dispatch table as a feature index; then `reasons/mcp_server.py:main` for the agent tool surface.
4. **Core engine:** `network.py` (domain model + propagation) → `contradictions.py` (nogoods/backtracking) → `derive.py` → `storage.py` (schema).
5. **Usage patterns:** `api.py` + `tests/conftest.py` + one engine test (`test_network.py`) to see the intended programming model.
6. **Signature subsystem:** `metadata.py` → `check_stale.py` → `check_quotes.py` — the source-grounding machinery that distinguishes this from a toy TMS.
7. **Integration ring:** `llm.py` → `ask.py` → `pubsub.py` → `pg.py` — then sweep LLM workflow modules (`review*`, `repair*`, `import_beliefs.py` ↔ `export_markdown.py`) as needed.

## Topics to Explore

- [general] `truth-maintenance-system` — Doyle's TMS vocabulary (IN/OUT nodes, premises vs. derived, SL/CP justifications, inlist/outlist, nogoods, dependency-directed backtracking) — the conceptual key to every file in the repo
- [file] `reasons/network.py` — core belief-graph engine: nodes, justifications, propagation, retraction cascades, restoration
- [file] `reasons/storage.py` — SQLite persistence layer and schema; the data model in code form
- [function] `reasons/cli.py:main` — CLI entry point; its command dispatch is the fastest index to all ~30 features
- [file] `reasons/api.py` — programmatic surface that tests and services build on
- [file] `reasons/contradictions.py` — nogood recording and dependency-directed backtracking; the system's signature algorithm
- [file] `reasons/derive.py` — derivation and recomputation logic for derived nodes (including budgeting)
- [file] `reasons/metadata.py` — source hashes, pin-lines, and the grounding data that check-stale and check-quotes depend on
- [file] `reasons/check_stale.py` — staleness detection binding beliefs to evolving source files (whole-file, pinned-line, MOVED, and git-mode semantics)
- [file] `reasons/llm.py` — shared LLM client underlying all AI-backed workflows; single integration point for many modules
- [file] `reasons/ask.py` — retrieval and answering over the belief network; the flagship LLM workflow
- [file] `reasons/mcp_server.py` — agent-facing MCP tool server; second entry point defining external automation surface
- [file] `reasons/pg.py` — Postgres backend and storage dispatch pattern; the boundary of the persistence abstraction
- [file] `reasons/import_beliefs.py` — the beliefs.md interchange format and import pipeline, paired with export-markdown round-tripping
- [general] `reasons-vs-reasons-lib` — the near-duplicated package; resolving which is canonical (and why the copy exists) is a prerequisite for confident deep reading
