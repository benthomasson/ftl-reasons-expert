---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Repo Overview

# Repository Overview: `ftl-reasons`

## Purpose

`ftl-reasons` is a production-grade implementation of **Doyle's (1979) Truth Maintenance System (TMS)**. It solves a specific problem in knowledge representation and agent reasoning: *when a premise turns out to be wrong, which conclusions must also be retracted, and which can survive on other grounds?*

The system maintains a **belief network** where each node has a truth value (`IN` = believed, `OUT` = retracted) and is either:

- a **premise** (asserted, with no justification), or
- a **derived** node, believed only because at least one of its **justifications** is currently valid.

Justifications come in two flavors — **SL** (Support List: node is IN iff all inlist antecedents are IN) and **CP** (Conditional Proof) — plus an optional **outlist** for non-monotonic ("believe X unless Y is believed") reasoning. When a node flips OUT, the system performs a **retraction cascade** across the dependency graph; when it flips back IN, restoration is automatic and does not require rederivation.

The distinguishing feature vs. merely tracking truth values is **nogoods** — recorded contradictions (sets of nodes that cannot all be IN) — combined with **dependency-directed backtracking**: on detecting a conflict, the engine walks backward through the justification graph to find and retract the *premise* responsible for the contradiction rather than an arbitrary node, minimizing collateral truth-value churn.

## Architecture

The repository follows a **layered hexagonal-ish architecture** with an unusual packaging decision: two almost-identical packages, `reasons/` and `reasons_lib/`, are both installed by `pyproject.toml` (`packages = ["reasons", "reasons_lib"]`).

### Package layering (bottom-up)

1. **Persistence** — `storage.py` (SQLite, the default) and `pg.py` (opt-in PostgreSQL backend). Both serialize the node graph, justifications, premises, and nogoods. `metadata.py` and `merkle.py` handle provenance/audit data (the latter — content-addressing source material — exists only in `reasons/`).
2. **Core engine** — `network.py` (node/justification graph, propagation), `derive.py` (builds derived nodes from source premises), `contradictions.py` and `verify.py` (consistency checks over the graph).
3. **Facade / orchestration** — `api.py` is the programmatic interface that `cli.py` and `mcp_server.py` both call. `mind_service.py` appears to be a long-lived service wrapper (interactive agent).
4. **Numerous feature modules** — everything else.

### Why two packages?

`reasons_lib/` is a **strict subset** of `reasons/` — the same module names minus exactly four files that exist only in `reasons/`:

- `check_quotes.py`
- `merkle.py`
- `review_justifications.py`
- `review_premises.py`

The four omitted modules are precisely the ones that either (a) walk the filesystem aggressively (`check_quotes` opens source files to validate quotations), or (b) are LLM-intensive interactive review workflows. The architectural intent appears to be: **`reasons_lib` is the embeddable library target** that can run on stripped environments, while `reasons` is the full CLI/server distribution. The entry points (`reasons`, `reasons-mcp`) both resolve through `reasons.*`, so `reasons_lib` is only reachable via `import reasons_lib`. The exact reason for maintaining both is **not documented in `pyproject.toml` or `README.md`** — see the "Topics to Explore" section.

### Design patterns

- **Facade**: `api.py` is the sole dependency of `cli.py` and `mcp_server.py`; commands are thin.
- **Strategy / pluggable backends**: storage is abstracted behind `storage.py` (SQLite) with `pg.py` implementing an alternate backend. The `[pg]` extra in `pyproject.toml` gates the `psycopg[binary]>=3.1` dependency.
- **Command module per feature**: `check_stale`, `check_quotes`, `compact`, `build_wiki`, `export_card`, `export_markdown`, `import_agent`, `import_beliefs`, `propose_update`, `repair`, `repair_premises`, `review*`, `report_belief`, `report_gated` each encapsulate one operation. This makes the CLI table in `README.md` a near 1:1 map to files.
- **Observer / event**: `pubsub.py` enables cross-process or in-process notification of propagation events (used by `mind_service.py` presumably).
- **Adapter**: `mcp_client.py` / `mcp_server.py` adapt the belief network to the Model Context Protocol; `hf.py`, `llm.py`, `ask.py`, `cluster.py` adapt to Hugging Face, LangChain providers, and sentence-transformers.

## Key Components

| Module | Responsibility |
|---|---|
| `network.py` | The heart: node registry, justification validity, propagation (assert/retract cascade), dependency-directed backtracking |
| `storage.py` / `pg.py` | Durable state (SQLite default; Postgres opt-in) |
| `api.py` | Programmatic facade — the only module `cli.py` and `mcp_server.py` should call |
| `cli.py` | `reasons` command dispatcher (argparse-style likely) |
| `derive.py` | High-level derivation workflow (add a node *because* of others) |
| `contradictions.py` / `verify.py` | Consistency invariants — detect and report conflicting beliefs |
| `check_stale.py` | Compares stored source-file hashes against the live filesystem to find stale premises |
| `check_quotes.py` | Verifies quoted text in belief bodies actually appears in the cited source files |
| `import_beliefs.py` / `export_markdown.py` / `import_agent.py` | Round-trip with the `beliefs.md` markdown format (see `test_roundtrip.py`) |
| `compact.py` / `build_wiki.py` / `export_card.py` | Token-budgeted and human-readable renderings for LLM context injection |
| `merkle.py` | Content-addressing / integrity verification of source material |
| `llm.py`, `ask.py`, `api.py` | LLM-backed Q&A over the belief graph |
| `cluster.py` | Semantic clustering of related beliefs (sentence-transformers) |
| `propose_update.py`, `repair.py`, `review*.py` | Human/agent-in-the-loop maintenance workflows |
| `mind_service.py` | Presumably a long-running agent service combining TMS + LLM |
| `pubsub.py` | Event broadcast |
| `mcp_server.py` / `mcp_client.py` | Model Context Protocol integration |

## Data Flow

**Write path** (add / retract / assert / challenge / defend / nogood):

```
CLI arg → cli.py → api.py → network.py (propagate)
                                     ↓
                          storage.py (SQLite) or pg.py (Postgres)
```

When `api.py` calls `network.py` to retract a premise, `network.py` walks dependents whose justifications become invalid, flips their truth values, and returns a set of changed nodes. `cli.py` prints this ("Retracted: ...").

**Read / query path**: `cli.py` → `api.py` → `storage.py` → formatting layer (`status`, `show`, `explain`, `trace`, `search`, `list`, `log`) → stdout.

**Audit path** (integrity, no mutation): `check_stale.py` and `check_quotes.py` read source file paths stored as node metadata, hash them (or scan for quoted text), compare against the recorded values, and emit a report. `merkle.py` supports cryptographic verification of this.

**Import / export**: `import_beliefs.py` parses `beliefs.md` (and adjacent `nogoods.md`) into premises, justifications, and nogoods, then feeds them through `api.py`. `export_markdown.py` and `export_card.py` render the current graph back into the same format (round-trip tested by `tests/test_roundtrip.py`).

**LLM path**: `ask.py` → `llm.py` (LangChain providers, gated by `[api]`, `[vertex]`, `[openai]`, `[llm]` extras) → optional `langfuse` tracing → answer. `compact.py` is the intended pre-step for reducing a large graph to a token budget before query.

**MCP path**: `mcp_server.py` exposes TMS operations over the MCP wire protocol; `mcp_client.py` is the corresponding client (used by `ask.py` in agent contexts — see `tests/test_ask_mcp.py`).

## Dependencies

A striking architectural decision: **`dependencies = []`**. The core TMS, CLI, SQLite storage, and all check/export commands have **zero third-party runtime dependencies** — they run on stdlib only. Everything else is opt-in via extras:

- `[pg]` — `psycopg[binary]>=3.1` for the Postgres backend
- `[cluster]` — `sentence-transformers`, `scikit-learn` for semantic clustering
- `[mcp]` — the `mcp` SDK
- `[api]`, `[vertex]`, `[openai]`, `[llm]` — LangChain provider integrations for the LLM story
- `[langfuse]` — observability
- `[test]` / `[test-pg]` — pytest, coverage, pyyaml, and Postgres test path

This is what makes `reasons_lib` viable as a minimal embed: you can vendor it into an agent runtime without pulling LangChain, torch, or a Postgres driver.

Python `>=3.10`. Packaging is plain setuptools with `build-backend = "setuptools.build_meta"`.

## Entry Points

Two console scripts (`[project.scripts]`):

- **`reasons = "reasons.cli:main"`** — the CLI. Primary user-facing surface; its command set is exhaustively documented in the README table.
- **`reasons-mcp = "reasons.mcp_server:main"`** — an MCP server exposing the belief network to LLM tool calls.

Both invoke `api.py`; the CLI should never bypass `api.py` and call `network.py` or `storage.py` directly (that's the layering invariant).

## Configuration

Configuration is largely deferred to the environment and the extras installed, rather than a dedicated config file:

- **Storage location** — SQLite `reasons.db` in the working directory by default (per README `reasons init`), overridable to Postgres by installing `[pg]` and presumably pointing at a connection string (see `pg.py`).
- **LLM providers** — selected/enabled by which optional extras are installed; credentials come from the environment (LangChain/OpenAI/Vertex convention).
- **`pyproject.toml` `[tool.pytest.ini_options]`** — `testpaths = ["tests"]`; tests are run with `uv run --extra test pytest tests/ -v`.
- **CI** — `.github/workflows/tests.yml` (only workflow present).
- **`.claude/skills/reasons/SKILL.md`** — a Claude-shell skill definition that instructs an assistant how to drive the CLI, distinct from runtime configuration.

## Module Boundaries

The architectural rules implied by the layout:

1. **CLI ↔ API ↔ engine ↔ storage**. `cli.py` and `mcp_server.py` talk to `api.py`; `api.py` talks to `network.py`/`derive.py` and `storage.py`. Feature modules like `check_stale.py` and `export_markdown.py` read through `api.py` or `storage.py`, not by re-implementing propagation.
2. **Storage is behind an interface**. `pg.py` mirrors `storage.py`'s surface; nothing above the storage layer should `import psycopg` directly. The `[pg]` extra is only meaningful for `pg.py` and `tests/test_pg*.py`.
3. **Optional-dependency modules are quarantined**. Every file that imports an optional dependency is named after the capability it provides (`llm.py`, `cluster.py`, `mcp_server.py`, `pg.py`, `hf.py`). Importing `reasons` without the extras must not raise — a useful invariant to verify with `python -c "import reasons"`.
4. **`reasons_lib` ⊂ `reasons`**. The library package is deliberately missing four modules. Any new code that depends on `check_quotes`, `merkle`, or the `review_*` interactive workflows must live in `reasons/`, or the library parity is broken.
5. **Persistence round-trip symmetry**: `import_beliefs.py` and `export_markdown.py` must remain mutually inverse (asserted by `test_roundtrip.py`).

## Extension Points

- **New storage backends** — implement the `storage.py` surface in a new module (e.g., `redis.py`), wire the extra into `pyproject.toml`, add a dispatch test alongside `test_pg_dispatch.py`.
- **New integrity checkers** — the `check_stale.py` / `check_quotes.py` pattern: a standalone module that reads node metadata, emits findings, and is surfaced in `cli.py` and `mcp_server.py`.
- **New exports** — `export_markdown.py` and `export_card.py` are templates; a new renderer only consumes `api.py` reads.
- **New LLM providers** — `llm.py` is the seam. Add a provider, add an extra, register it in `ask.py`'s dispatch.
- **New MCP tools** — `mcp_server.py` is the single registration point; `mcp_client.py` mirrors it.
- **New propagation rules** — `network.py` (SL, CP, outlist, dependency-directed backtracking) is where any TMS extension goes; `test_backtracking.py`, `test_dialectical.py`, and `test_any_mode.py` show the existing contract.

## Known Constraints

- **SQLite is single-writer**. The default backend serializes writes; `pg.py` exists for concurrent scenarios but is optional and gated.
- **Python ≥ 3.10** required.
- **Zero-dep core is a hard design constraint**, not a happy accident — adding a required dep to the core path is an architectural change, not an incremental one.
- **MCP and LLM features are optional and not available in the bare install**. `reasons ask` / `reasons-mcp` fail without the corresponding extras.
- **Source-integrity checks are filesystem-coupled** (`check_stale`, `check_quotes`, `merkle`) and therefore skipped in sandboxed environments; this is precisely why they live only in `reasons/` and not `reasons_lib/`.
- **Test suite size** — README claims ~2,149 tests across propagation, cascades, backtracking, imports, exports, and audits. In practice this is the main safety net for refactors of `network.py`.

---

## Topics to Explore

- [file] `reasons/network.py` — The propagation engine: retraction cascade, restoration, dependency-directed backtracking. This is where the Doyle TMS semantics live and where any bug will hurt the most.
- [file] `reasons/api.py` — The contract every caller (CLI, MCP, tests) depends on; worth reading before touching any feature module to see the intended call graph.
- [general] `reasons-vs-reasons_lib` — Why two packages exist and why exactly `check_quotes`, `merkle`, `review_justifications`, and `review_premises` are excluded from `reasons_lib`. Diff `reasons_lib/api.py` vs `reasons/api.py` to find out.
- [file] `reasons/storage.py` — The SQLite schema and the abstraction boundary that `pg.py` reimplements; the right place to understand what's actually persisted vs. recomputed in memory.
- [file] `tests/test_backtracking.py` — Encodes the nogood + dependency-directed backtracking contract; the best executable spec for the TMS's most subtle behavior.
- [file] `.claude/skills/reasons/SKILL.md` — Documents how the CLI is intended to be driven by an LLM agent; reveals real-world usage patterns not obvious from the README.

## Beliefs

- `zero-runtime-dependencies-for-core` — `pyproject.toml` declares `dependencies = []`; every third-party package is behind an optional extra (`pg`, `mcp`, `api`, `vertex`, `openai`, `llm`, `cluster`, `langfuse`), so the core TMS, SQLite storage, CLI, and checks run on the standard library alone.
- `reasons-lib-is-a-strict-subset-of-reasons` — `reasons_lib/` contains every module in `reasons/` except `check_quotes.py`, `merkle.py`, `review_justifications.py`, and `review_premises.py`.
- `cli-and-mcp-both-route-through-api` — Both console entry points (`reasons.cli:main` and `reasons.mcp_server:main`) are expected to call `reasons/api.py` rather than reach into `network.py` or `storage.py` directly, establishing the facade as the single orchestration seam.
- `storage-backends-are-swappable` — `pg.py` implements a second persistence backend alongside `storage.py`, gated by the `pg` extra, and `tests/test_pg_dispatch.py` exists to verify the dispatch layer.
- `markdown-import-export-are-inverse` — `import_beliefs.py` and `export_markdown.py` form a round-trip pair asserted by `tests/test_roundtrip.py`, so the `beliefs.md` markdown format is a durable interchange contract, not just a one-way renderer.
- `optional-deps-are-quarantined-by-file` — Every file that imports an optional dependency is named after its capability (`llm.py`, `cluster.py`, `pg.py`, `hf.py`, `mcp_server.py`, `mcp_client.py`), preserving the guarantee that `import reasons` succeeds in a bare install.
