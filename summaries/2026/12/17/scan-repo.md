---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Scan: repo

# Reconnaissance Report: `ftl-reasons`

## 1. Critical Files

| # | File | Why it matters |
|---|------|----------------|
| 1 | `pyproject.toml` | Defines the two entry points (`reasons.cli:main`, `reasons.mcp_server:main`) and, more importantly, partitions the codebase into core (`dependencies = []`) vs. optional extras (`pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`). This is the map of what is a hard dependency versus an optionally-imported subsystem. |
| 2 | `reasons/__init__.py` | The public programmatic surface. Also the fastest way to answer the biggest structural question in this repo: why `reasons/` and `reasons_lib/` contain near-identical module lists. |
| 3 | `reasons/cli.py` | Primary user entry point and the widest integration seam — every README command (`add`, `retract`, `nogood`, `trace`, `check-stale`, `embed`, `compact`, …) is dispatched here. Reading it reveals which modules are actually load-bearing. |
| 4 | `reasons/storage.py` | The SQLite persistence layer. The real data model (nodes, justifications, inlist/outlist, nogoods, embeddings, source pins, audit log) lives in its schema, not in the README prose. Almost every test ultimately exercises this. |
| 5 | `reasons/derive.py` | The TMS engine: propagation, retraction cascades, restoration. README describes the semantics precisely ("restoration without rederivation"), so this file is the ground truth for whether the implementation matches Doyle's algorithm. |
| 6 | `reasons/contradictions.py` | Nogood detection and **dependency-directed backtracking** — the most algorithmically distinctive feature of the project and the hardest to get right. |
| 7 | `reasons/api.py` | The façade between transport layers (CLI, MCP, MCP client) and storage/engine. Clarifies the intended abstraction boundary and is likely the best import target for new code. |
| 8 | `reasons/verify.py` | Invariant checker. Reading the invariants it asserts is the fastest way to understand what the author believes must *always* be true about the belief graph (no dangling dependents, no stale IN nodes, etc.). |
| 9 | `reasons/network.py` | Name suggests graph traversal / dependency-network operations (dependents, ancestors, trace). Given README's `trace` and `--has-dependents`, this is likely where graph queries live. |
| 10 | `reasons/metadata.py` | Source provenance, line pins, and content hashes. `check-stale` and `check-quotes` both depend on it; this is a large, subtle surface (MOVED vs STALE, pin upgrades, binary files). |
| 11 | `reasons/check_stale.py` | The most intricate documented behavior in the README (git fallback, line-pin hashing, `--upgrade-hashes`, MOVED reporting). Representative of the project's "beliefs are attached to real source" philosophy. |
| 12 | `reasons/mcp_server.py` | Second entry point. Defines how agents consume the belief network as tools; `test_ask_mcp.py` and `test_mcp_server.py` suggest it is a first-class, non-trivial surface. |
| 13 | `reasons_lib/__init__.py` (plus a diff of `reasons/cli.py`) | Must determine whether `reasons_lib` is a vendored copy, a shim, a compatibility alias, or the actual library with `reasons` as a thin wrapper. This affects every future change. |
| 14 | `tests/conftest.py` | Fixtures encode the canonical way to construct a DB and exercise the API. Often more informative than the README about intended usage and setup/teardown semantics. |
| 15 | `CLAUDE.md` (and `.claude/skills/reasons`) | Project-specific conventions and the agent skill definition. Explains how the repo is meant to be driven by an LLM agent, which is clearly a supported workflow here. |

---

## 2. Architecture Sketch

`ftl-reasons` is a CLI-first **Truth Maintenance System** backed by SQLite, where a belief graph of nodes, justifications (SL/CP with inlist/outlist), and nogoods is persisted in `storage.py` and mutated through an API/engine layer. `derive.py` implements forward propagation and the retraction/restoration cascade, while `contradictions.py` implements dependency-directed backtracking to a responsible premise; `verify.py` enforces graph invariants. A façade (`api.py`) sits between the engine and two transports: the argparse/CLI in `cli.py` and an MCP server in `mcp_server.py`, both of which also expose retrieval features (embeddings, similar, ask) and markdown/wiki import-export. Optional subsystems are cleanly gated by extras in `pyproject.toml`: Postgres (`pg.py`), clustering (`cluster.py`, `sentence-transformers`), LLM providers (`llm.py`, `api.py`, `vertex`, `openai`, `langfuse`), and MCP. The parallel `reasons/` and `reasons_lib/` trees are the one unexplained structural anomaly and should be resolved before trusting any module path.

---

## 3. Module Map

- **Core engine / TMS semantics** — `derive.py`, `contradictions.py`, `verify.py`, `repair.py`, `repair_premises.py`, `network.py`
- **Persistence & data model** — `storage.py` (SQLite), `pg.py` (Postgres), `metadata.py`, `merkle.py`
- **Entry points & transport** — `reasons/cli.py`, `mcp_server.py`, `mcp_client.py`, `api.py`, `mind_service.py`
- **Retrieval & reasoning helpers** — `embeddings.py`, `cluster.py`, `ask.py`, `compact.py`, `llm.py`, `hf.py`
- **Import/export & interop** — `import_beliefs.py`, `import_agent.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`
- **Source integrity** — `check_stale.py`, `check_quotes.py`, `metadata.py` (pins/hashes)
- **Review & proposal workflows** — `review.py`, `review_premises.py`, `review_justifications.py`, `propose_update.py`, `report_belief.py`, `report_gated.py`
- **Knowledge sharing / events** — `pubsub.py`, `mind_service.py`, `mcp_client.py`
- **Tests** — `tests/` (≈2,149 tests, one file per module/feature, strongly mirroring the module map)
- **Distribution** — `reasons/` (entry-point package) vs `reasons_lib/` (near-duplicate library tree — resolve this first)

---

## 4. Exploration Strategy

1. **Packaging & duplication first** — `pyproject.toml`, `reasons/__init__.py`, `reasons_lib/__init__.py`, diff `reasons/cli.py` vs `reasons_lib/cli.py`. Do not read further until you know which tree is canonical.
2. **Data model** — `storage.py` schema, then `metadata.py`. Everything else is a consumer of these tables.
3. **Engine semantics** — `derive.py` → `contradictions.py` → `verify.py`. Read alongside the README's retraction/nogood examples and `tests/test_backtracking.py`, `test_defeat_justification.py`, `test_any_mode.py`.
4. **Facade & transport** — `api.py`, then `cli.py:main` and its subcommand wiring, then `mcp_server.py:main`.
5. **Cross-cutting subsystems** — source integrity (`check_stale.py`, `check_quotes.py`) and retrieval (`embeddings.py`, `compact.py`, `ask.py`), each gated by an optional dependency.
6. **Test fixtures & conventions** — `tests/conftest.py`, `CLAUDE.md`; use `test_roundtrip.py` and `test_api.py` as executable documentation.

---

## Topics to Explore

- [file] `pyproject.toml` — Defines entry points and the core-vs-optional dependency partition that shapes the entire architecture.
- [general] `reasons-vs-reasons_lib` — The two near-identical packages must be reconciled before any change; determine canonical source, vendoring, or shim status.
- [file] `reasons/__init__.py` — Public import surface; reveals intended external API and how `reasons` relates to `reasons_lib`.
- [function] `reasons/cli.py:main` — Command dispatch hub; maps every README command to its module and exposes the true integration surface.
- [file] `reasons/storage.py` — SQLite schema and CRUD; the authoritative data model for nodes, justifications, nogoods, embeddings, and pins.
- [file] `reasons/derive.py` — Core TMS propagation engine implementing retraction cascades and restoration-without-rederivation.
- [general] `retraction-cascade-and-restoration` — The central semantic guarantee of the project; needs to be traced from `derive.py` through `verify.py` and the propagation tests.
- [file] `reasons/contradictions.py` — Nogood handling and dependency-directed backtracking, the project's most distinctive and failure-prone algorithm.
- [file] `reasons/api.py` — The engine façade shared by CLI and MCP; clarifies where new logic should be added.
- [file] `reasons/verify.py` — Encodes the invariants the graph must satisfy; a compact specification of intended behavior.
- [file] `reasons/metadata.py` — Source provenance, line pins, and content hashes underpinning `check-stale` and `check-quotes`.
- [file] `reasons/check_stale.py` — The most nuanced documented behavior (STALE vs MOVED, git fallback, hash upgrades); a stress test of the metadata model.
- [function] `reasons/mcp_server.py:main` — Second entry point; defines the agent-facing tool interface and its dependency on the MCP extra.
- [general] `optional-dependency-boundaries` — How `pg`, `cluster`, `mcp`, `api`, `vertex`, `openai`, `langfuse` are imported lazily and tested; key to not breaking zero-dependency installs.
- [file] `tests/conftest.py` — Canonical fixture setup for DB lifecycle and API construction; executable documentation of intended usage.
- [general] `checked-in-reasons.db` — Determine whether `reasons.db` at repo root is an intentional demo/seed DB, a test fixture, or an accidental artifact affecting `reasons init` and test isolation.
