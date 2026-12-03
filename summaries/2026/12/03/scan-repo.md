---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Scan: repo

# Initial Reconnaissance: `ftl-reasons`

The repo is a single-purpose library implementing Doyle's Truth Maintenance System, with a CLI + MCP surface and several optional LLM/infra integrations packaged as extras. Below is a first-pass map, plus a topic queue.

Two things stand out immediately and should shape exploration:

1. **The codebase ships two near-identical packages** — `reasons/` and `reasons_lib/` — with identical filenames modulo a few (`merkle.py` is only in `reasons/`; `network.py` only in `reasons/`; `reasons_lib` has `network.py` too). `pyproject.toml` installs *both* (`packages = ["reasons", "reasons_lib"]`) and points entry points at `reasons.*`. Understanding whether this is a vendored fork, a migration in progress, or a compatibility shim is the single highest-leverage question before reading downstream modules.
2. **The domain model is implicit in the persistence layer.** There is no dedicated `models.py` / `types.py`; node/justification/nogood definitions almost certainly live in `storage.py` and are consumed everywhere.

---

## 1. Critical Files

| # | File | Why it matters |
|---|------|----------------|
| 1 | `pyproject.toml` | Declares the two-package layout, entry points (`reasons` → `reasons.cli:main`, `reasons-mcp` → `reasons.mcp_server:main`), and the optional-extra boundaries (`pg`, `cluster`, `mcp`, `api`, `llm`, `vertex`). The extras list *is* the architecture: core is dependency-free. |
| 2 | `reasons/__init__.py` | The public Python API surface. Whatever it re-exports defines the "supported" contracts versus internal helpers. Read this before anything else to learn what's considered stable. |
| 3 | `reasons/cli.py` | Primary entry point. Every README command (`add`, `retract`, `assert`, `nogood`, `trace`, `challenge`, `defend`, `check-stale`, `compact`, …) is registered here. The command table is a compact spec of the domain. |
| 4 | `reasons/api.py` | The seam between adapters (CLI/MCP) and the engine. Expected to be the single programmatic facade; if it is thin, most logic lives in `storage.py`/`network.py`. |
| 5 | `reasons/storage.py` | De facto shared types + SQLite persistence. Node states (IN/OUT), premise vs derived, SL/CP justifications, inlist/outlist, nogoods, propagation log, and source-hash metadata are defined or materialized here. |
| 6 | `reasons/network.py` | Almost certainly the dependency-graph / propagation engine: justification validation, retraction cascade, restoration, nogood backtracking. The core algorithm of the whole project. |
| 7 | `reasons/pg.py` | Postgres backend behind the `pg` extra. Its existence proves `storage.py` defines an abstraction boundary — read both together to see which methods are the real contract. |
| 8 | `reasons/mcp_server.py` | Second entry point (`reasons-mcp`). The tool surface for agent use; worth understanding because it likely mirrors `cli.py` 1:1 and reveals the intended "agent-facing" API. |
| 9 | `reasons/contradictions.py` | Nogood detection and dependency-directed backtracking — the distinguishing feature per the README. Traces backward through justifications to retract the responsible *premise*. |
| 10 | `reasons/check_stale.py` | Source-hash freshness checking. Introduces the `source` metadata concept (file path + hash) that threads through `add`, `hash-sources`, and `metadata.py`. |
| 11 | `reasons_lib/` (directory) | The duplicate. Determine its relationship to `reasons/` early — it will otherwise waste a large fraction of reading time. |
| 12 | `tests/conftest.py` | Fixtures reveal the intended construction path (in-memory vs file DB, seeding, teardown) and the invariants maintainers rely on. |
| 13 | `tests/test_network.py` / `tests/test_backtracking.py` | Executable specifications for the two hardest algorithms (propagation and backtracking). Read after `network.py` to confirm behavior. |
| 14 | `CLAUDE.md` | Agent-oriented project notes. Frequently the most concise accurate architecture description in a repo of this shape. |
| 15 | `README.md` + `CHANGELOG.md` | README encodes the conceptual model; CHANGELOG (at v0.59.0) likely records structural refactors — useful for explaining the `reasons_lib` fork. |

---

## 2. Architecture Sketch

The project is a **thin-adapter, fat-core** design. `cli.py` and `mcp_server.py` are two front-ends over `api.py`, which mediates all access to the persistence layer in `storage.py` (SQLite by default, `pg.py` for Postgres). The actual reasoning lives in `network.py` — a belief graph where nodes carry truth values and justifications (SL/CP, with inlist/outlist for non-monotonic defaults), and where assertion/retraction triggers cascading recomputation. A ring of *workflow* modules — `derive.py`, `contradictions.py`, `verify.py`, `check_stale.py`, `propose_update.py`, `review*.py`, `repair*.py` — implement higher-level operations on top of that engine (proposal review, staleness, repair), while `llm.py`, `hf.py`, `cluster.py`, `mind_service.py`, `pubsub.py` are optional integrations gated behind extras and kept out of the core dependency graph. Interop is handled by `import_beliefs.py` / `import_agent.py` / `export_markdown.py` / `export_card.py` / `build_wiki.py`, which convert between the internal network and external markdown/JSON registries.

The `reasons_lib/` twin suggests either an in-flight rename/namespace split or a vendored copy; until resolved, treat `reasons/` as canonical (it's what the entry points reference and the only one containing `merkle.py` and `network.py`).

---

## 3. Module Map

**Entry points & adapters**
- `reasons/cli.py`, `reasons/mcp_server.py`, `reasons/mcp_client.py`, `reasons/__init__.py`, `reasons/api.py`

**Core engine & persistence**
- `reasons/storage.py`, `reasons/pg.py`, `reasons/network.py`, `reasons/derive.py`, `reasons/contradictions.py`, `reasons/verify.py`, `reasons/metadata.py`, `reasons/merkle.py`, `reasons/propose_update.py`

**Reasoning workflows (TMS-derived operations)**
- `reasons/ask.py`, `reasons/review.py`, `reasons/review_justifications.py`, `reasons/review_premises.py`, `reasons/repair.py`, `reasons/repair_premises.py`, `reasons/check_stale.py`, `reasons/report_belief.py`, `reasons/report_gated.py`, `reasons/compact.py`

**Import / export / interop**
- `reasons/import_beliefs.py`, `reasons/import_agent.py`, `reasons/export_markdown.py`, `reasons/export_card.py`, `reasons/build_wiki.py`

**Optional integrations (extra-gated)**
- `reasons/llm.py`, `reasons/hf.py`, `reasons/cluster.py`, `reasons/mind_service.py`, `reasons/pubsub.py`

**Tests**
- `tests/conftest.py` + ~60 behavioral tests, grouped implicitly by feature (`test_backtracking`, `test_dialectical`, `test_dependents_integrity`, `test_nogood_id`, `test_pin_sources`, `test_migrate_defeaters`, …)

**Meta**
- `pyproject.toml`, `CLAUDE.md`, `README.md`, `CHANGELOG.md`, `.github/workflows/tests.yml`

---

## 4. Exploration Strategy

1. **Resolve packaging first** — `pyproject.toml`, then diff `reasons/` vs `reasons_lib/` (`ls`/`diff` on filenames and a couple of files) and skim `CHANGELOG.md`. Do not read feature modules until you know which tree is authoritative.
2. **Read the public surface** — `reasons/__init__.py`, then `reasons/api.py`. This tells you what the supported operations are before you drown in helpers.
3. **Entry points next** — `reasons/cli.py` (`main` + the command dispatch table) and `reasons/mcp_server.py`. Compare their tool/command lists; they should be isomorphic.
4. **Domain model** — `reasons/storage.py`. This is where node/justification/nogood are actually defined. Read the schema (DDL) before the methods.
5. **Core algorithm** — `reasons/network.py`, then `reasons/contradictions.py`. Follow one path end-to-end: *retract a premise → cascade → nogood → backtrack*.
6. **Confirm with tests** — `tests/conftest.py`, `tests/test_network.py`, `tests/test_backtracking.py`, `tests/test_dialectical.py`. Tests are the cheapest way to validate your mental model.
7. **Backend abstraction** — `reasons/pg.py` only after `storage.py`, to see which methods actually matter.
8. **Workflows, in dependency order** — `check_stale.py` → `metadata.py` (source-hash concept) → `derive.py` → `verify.py` → `propose_update.py` → `review*.py` / `repair*.py`.
9. **Interop last** — `import_beliefs.py`, `export_markdown.py`, `build_wiki.py`, `compact.py`.
10. **Ignore integrations** (`llm.py`, `hf.py`, `cluster.py`, `mind_service.py`, `pubsub.py`) until core is solid — they're extras and should not affect the core algorithm.

---

## Topics to Explore

- [file] `pyproject.toml` — Single source of truth for package layout (two packages!), entry points, and the extra boundaries that define what is core vs. optional.
- [general] `reasons-vs-reasons_lib-duplication` — The highest-priority ambiguity: determine whether `reasons_lib/` is a vendored fork, a migration target, or a compat shim before reading feature code.
- [file] `reasons/__init__.py` — Defines the supported public API surface; separates contract from internal helpers.
- [file] `reasons/cli.py` — Primary entry point; the registered command table is a compact spec of every domain operation.
- [function] `reasons/cli.py:main` — Command dispatch; shows how arguments map onto API calls and where defaults/DB paths are resolved.
- [file] `reasons/api.py` — The facade between CLI/MCP adapters and the engine; reveals the real unit of composition.
- [file] `reasons/storage.py` — De facto shared types (node, justification, nogood, propagation log, source hashes) plus SQLite schema; read DDL before methods.
- [general] `node-justification-nogood-model` — The core domain vocabulary (IN/OUT, premise vs derived, SL/CP, inlist/outlist) as actually implemented, not as described in the README.
- [file] `reasons/network.py` — The dependency-graph/propagation engine; the algorithm the entire project exists to implement.
- [general] `retraction-cascade-and-restoration` — The defining behavior: OUT cascades to invalid dependents; IN triggers incremental restoration without rederivation.
- [general] `dependency-directed-backtracking` — Nogood handling: trace justifications backward to retract the minimal responsible premise; the project's differentiator.
- [file] `reasons/pg.py` — Postgres backend; comparing against `storage.py` isolates the true storage interface from SQLite-specific detail.
- [file] `reasons/mcp_server.py` — Second entry point (`reasons-mcp`); its tool list should mirror `cli.py` and exposes the agent-facing contract.
- [file] `reasons/check_stale.py` — Introduces the source/hash metadata concept that threads through `add`, `hash-sources`, and `metadata.py`.
- [file] `tests/conftest.py` — Fixtures and DB construction reveal intended usage patterns and invariants assumed across the suite.
- [file] `tests/test_backtracking.py` — Executable spec for the hardest algorithm; use it to validate your `network.py`/`contradictions.py` reading.
- [file] `CLAUDE.md` — Agent-oriented project notes; frequently the most concise accurate description of intent and conventions.
