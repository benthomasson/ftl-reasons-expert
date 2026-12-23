---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Scan: repo

# Reconnaissance Report: `ftl-reasons`

## 1. Critical Files

| # | File | Why it matters |
|---|------|----------------|
| 1 | `reasons/cli.py` | **Primary entry point** (`reasons = reasons.cli:main`). The README's command table is demonstrably incomplete (tests reference `ask`, `research`, `summarize`, `sync-agent`, review/repair workflows that aren't documented), so this file is the *authoritative* feature surface and shows how every module wires together. |
| 2 | `reasons/network.py` | **Core domain engine.** The belief network — nodes, SL/CP justifications, inlist/outlist, IN/OUT propagation, retraction cascades, restoration, nogoods, dependency-directed backtracking. This is the reason the project exists (Doyle 1979 TMS). |
| 3 | `reasons/storage.py` | **Persistence foundation.** The project declares *zero runtime dependencies*, so this is almost certainly stdlib `sqlite3` against `reasons.db`. Every feature touches it; the schema *is* the data model. |
| 4 | `reasons/verify.py` | **Consistency layer** (inferred). Test names like `test_dependents_integrity.py`, `test_dangling_dependents.py`, `test_verify.py` suggest this validates justification validity and graph integrity — the correctness guarantee behind `explain`, `propagate`, and the dependents cache (`test_network_cache.py`). |
| 5 | `reasons/metadata.py` | **Keystone for the integrity features.** Source references, hashes, line pins, access tags, and text hashes all appear here (or are coordinated from here), underpinning `check_stale`, `check_quotes`, `pin-lines`, `hash-sources`, and embedding staleness. |
| 6 | `reasons/mcp_server.py` | **Second entry point** (`reasons-mcp`). Defines the tool API AI agents consume. Reveals the intended integration model: this project is designed to be an agent's belief substrate, not just a CLI. |
| 7 | `reasons/llm.py` | **LLM provider abstraction.** The granular optional extras (`api`, `vertex`, `langfuse`, `openai`, `llm`) all appear to feed one abstraction layer used by derive/ask/review/repair workflows. |
| 8 | `reasons/derive.py` | **Flagship agentic workflow** (inferred): LLM-driven derivation of beliefs/justifications. `test_derive_budget.py` implies token-budget management, confirming LLM involvement. |
| 9 | `reasons/check_stale.py` | **Most intricate integrity logic.** Per the README: line-level pin hashing, MOVED detection, `--git` mode against pinned commits, `--upgrade-hashes`. High algorithmic density; likely the hairiest pure logic in the repo. |
| 10 | `reasons/contradictions.py` | **Nogood machinery.** Contradiction detection and, per test names (`test_dialectical.py`, `test_defeat_justification.py`, `test_classify_defeaters.py`), probably the challenge/defend/defeater dialectical system — the second-most-important TMS concept after propagation. |
| 11 | `reasons/api.py` | **Name ambiguity to resolve immediately.** Is it the public Python API, or an LLM-API integration? (The `api` extra = `langchain-anthropic` is a suspicious clue.) Determines how you read all other modules' import relationships. |
| 12 | `reasons/pg.py` | **Backend abstraction boundary.** Optional Postgres support with a dispatch mechanism (`test_pg_dispatch.py`, `test_pg.py`). Understanding the storage interface requires knowing how dispatch works. |
| 13 | `tests/conftest.py` | **Test harness + tiebreaker.** Which package do the tests import — `reasons` or `reasons_lib`? This file answers the repo's biggest structural question. |
| 14 | `CLAUDE.md` | **Orientation doc** for AI-assisted development; almost certainly contains architecture notes and conventions that shortcut everything below. |
| 15 | `reasons/import_beliefs.py` | **The human-readable data model.** The beliefs.md interchange format (with auto-detected nogoods.md) is how real data enters and leaves the system; parsing it clarifies the node/justification/nogood model fast. |

## 2. Architecture Sketch

The heart is a Doyle-style truth maintenance engine — a directed graph of belief nodes with IN/OUT labels and justifications (inlist/outlist) — almost certainly centered in `network.py` with `verify.py` as its consistency layer and `contradictions.py` handling nogoods and dialectical defeat. It sits on a swappable persistence layer: stdlib SQLite by default (`storage.py`), with optional Postgres via a dispatch mechanism (`pg.py`), consistent with the project's notable zero-runtime-dependency policy (all heavy features are gated behind optional extras). Around this core are two rings: a **source-integrity ring** (`metadata`, `check_stale`, `check_quotes`, `merkle`) that ties beliefs to evidence in source files, and an **AI/agent ring** (`llm`, `derive`, `ask`, embeddings/cluster, review/repair/propose_update workflows) that automates belief maintenance. Delivery surfaces are `cli.py`, `mcp_server.py` (agent tool API), and likely `api.py`/`mind_service.py`/`pubsub.py`, with import/export to beliefs.md, JSON, wiki, and Hugging Face. **The dominant anomaly:** `reasons/` and `reasons_lib/` are near-identical 33-module mirrors (with `reasons/` additionally containing `check_quotes.py`, `embeddings.py`, `merkle.py`) — resolving whether `reasons_lib` is a shim, a generated snapshot, or a divergent fork is the first-order question, because it determines which package is authoritative.

## 3. Module Map

| Path | Responsibility |
|------|----------------|
| `reasons/` | Main package. Sub-groups: **Core TMS** (`network`, `verify`, `contradictions`); **Persistence** (`storage`, `pg`, `merkle`); **Source integrity** (`metadata`, `check_stale`, `check_quotes`); **AI/LLM workflows** (`llm`, `derive`, `ask`, `compact`, `embeddings`, `cluster`, `review*`, `repair*`, `propose_update`, `report_*`); **Surfaces** (`cli`, `mcp_server`, `mcp_client`, `api`, `mind_service`, `pubsub`); **Interchange** (`import_beliefs`, `import_agent`, `export_markdown`, `export_card`, `build_wiki`, `hf`) |
| `reasons_lib/` | Near-complete mirror of `reasons/` minus `check_quotes`/`embeddings`/`merkle`. Purpose unknown — possibly a library-only copy embedded in agent projects (`test_sync_agent.py` is a hint) or a generated compatibility snapshot |
| `tests/` | 60 files / 2,149 tests — the de facto behavioral spec; covers features the README doesn't document |
| `.github/workflows/` | CI; will reveal which optional extras are exercised in the test matrix |
| `.claude/skills/reasons` | AI-assistant skill definition; dev-process artifact, may contain usage docs |
| Root | `pyproject.toml` (zero-dep policy + extras), `CLAUDE.md`/`CHANGELOG.md` (orientation), `reasons.db` (a live dev DB sitting at repo root — check whether committing it is intentional) |

## 4. Exploration Strategy

1. **Orientation:** `CLAUDE.md` → `CHANGELOG.md` (recent evolution) → diff the `reasons/` vs `reasons_lib/` file lists → read both `__init__.py` files to detect shim/re-export relationships → check `tests/conftest.py` imports to identify the package under test.
2. **Entry points:** `cli.py` (build the *real* command table vs. the README's), then `mcp_server.py` (the tool inventory).
3. **Data model:** `storage.py` (schema) → `metadata.py` (sources, pins, tags).
4. **Core engine:** `network.py` → `verify.py` → `contradictions.py`, with Doyle's TMS concepts in hand; then read `test_backtracking.py`, `test_dialectical.py`, `test_outlist.py` as behavioral spec.
5. **Integrity ring:** `check_stale.py` → `check_quotes.py` → `merkle.py`.
6. **AI ring:** `llm.py` → `derive.py` → `ask.py` → the review/repair/propose_update loop.
7. **Periphery:** `pg.py` dispatch, import/export formats, `hf.py`, `pubsub.py`, `mind_service.py`.
8. **CI:** `tests.yml` to see which extras are actually tested.

## Topics to Explore

- [file] `CLAUDE.md` — Fastest orientation; conventions and likely architecture notes for a heavily AI-assisted codebase
- [file] `reasons/cli.py` — The authoritative command surface; reveals undocumented features and how modules compose
- [function] `reasons/cli.py:main` — Declared entry point; the arg-parsing dispatcher that maps every feature to its module
- [file] `reasons/network.py` — Core TMS engine: propagation, cascades, restoration, nogoods, backtracking — the heart of the system
- [file] `reasons/storage.py` — SQLite schema and persistence; the data model everything else depends on
- [file] `reasons/verify.py` — Likely the justification-validity and graph-integrity checker backing `explain`/`propagate`
- [file] `reasons/metadata.py` — Sources, hashes, line pins, access tags; keystone for all integrity and embedding-staleness features
- [file] `reasons/mcp_server.py` — Agent-facing tool API; second entry point; reveals the intended integration model
- [file] `reasons/llm.py` — LLM provider abstraction explaining the granular optional extras (anthropic/vertex/openai/langfuse)
- [file] `reasons/derive.py` — LLM-driven belief derivation; the flagship agentic workflow
- [file] `reasons/check_stale.py` — Densest pure logic: line-pin hashing, MOVED detection, git-mode verification
- [file] `reasons/contradictions.py` — Nogood detection and the dialectical challenge/defend/defeater machinery
- [file] `reasons/api.py` — Ambiguous name (public API vs. LLM-API integration); resolve early to calibrate all import relationships
- [file] `reasons/pg.py` — Postgres backend and the storage dispatch pattern; defines the persistence abstraction boundary
- [general] `reasons vs reasons_lib duplication` — The repo's biggest open question: shim, fork, or generated copy? Determines which package is authoritative and how tests bind to it

*(Also worth queueing once the duplication is resolved: `tests/conftest.py` for the test harness, and `reasons/import_beliefs.py` for the beliefs.md interchange format.)*
