---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Repo Overview

# Repository Overview: `ftl-reasons`

## Purpose

`ftl-reasons` is a Python implementation of **Doyle's (1979) Truth Maintenance System (TMS)** — a belief-network engine that tracks beliefs as nodes, reasons about them via dependency-directed justifications, and automatically retracts/restores beliefs as their support changes. It solves the "what should I believe, given what I've observed and retracted" problem with **cascading retraction**, **restoration without rederivation**, **dependency-directed backtracking** from contradictions (nogoods), and **non-monotonic default reasoning** via outlists.

Beyond the pure TMS core, the repo extends it toward an **agent-facing beliefs service**: dialectical argumentation (challenge/defend), source-staleness checking, LLM-backed querying/clustering, a token-budgeted `compact` view for context injection, MCP integration, a HuggingFace dataset bridge, and a Postgres backend — with a crew of optional extras so the core stays dependency-free.

---

## Architecture

The codebase layers roughly like this (top → bottom):

```
┌───────────────────────────────────────────────┐
│ Interfaces: cli.py, mcp_server.py, api.py      │
├───────────────────────────────────────────────┤
│ Services: mind_service.py, pubsub.py,          │
│           mcp_client.py                        │
├───────────────────────────────────────────────┤
│ Operations: derive, contradictions, verify,    │
│             repair*, review*, propose_update,  │
│             import_/export_, check_stale,      │
│             compact, cluster, ask, build_wiki  │
├───────────────────────────────────────────────┤
│ Domain model: network.py, metadata.py, merkle  │
├───────────────────────────────────────────────┤
│ Persistence: storage.py (SQLite), pg.py (PG)   │
└───────────────────────────────────────────────┘
```

Two things stand out architecturally:

1. **Zero required dependencies.** `[project].dependencies = []`. Everything beyond `sqlite3`, `hashlib`, `json`, `argparse` and friends is gated behind optional extras. This is a deliberate design constraint — the TMS core is meant to be importable from anywhere (agents, cron jobs, air-gapped machines) without a dependency supply chain.
2. **Two parallel package trees** — `reasons/` and `reasons_lib/` contain the same module list and both are installed via `[tool.setuptools] packages = ["reasons", "reasons_lib"]`. This is almost certainly a **back-compat / dual-module import alias** (e.g. `reasons` for the CLI, `reasons_lib` for library consumers). It's the single most unusual structural decision in the repo and means any change must be applied to both trees (or one is a re-export shim — verify before editing).

There is no DI framework or ORM; persistence is direct SQL against a single SQLite file (`reasons.db`), with a Postgres swap-in via `pg.py`.

---

## Key Components

### Persistence & domain model
| Module | Responsibility |
|---|---|
| `reasons/storage.py` | SQLite CRUD for nodes, justifications, nogoods, edges — the canonical store |
| `reasons/pg.py` | Parallel Postgres backend (gated by `pg` extra → `psycopg[binary]`) |
| `reasons/network.py` | Graph operations over nodes: dependents/antecedent traversal, `trace` to premises |
| `reasons/metadata.py` | Node metadata: source references, source hashes, access tags, pins |
| `reasons/merkle.py` | Merkle hashing — likely for content integrity across export/import and `verify` |

### TMS core
| Module | Responsibility |
|---|---|
| `reasons/derive.py` | Create derived nodes from SL/CP justifications |
| `reasons/contradictions.py` | Record nogoods and perform dependency-directed backtracking |
| `reasons/verify.py` | Recompute truth values, check justification validity, detect dangling dependents |
| `reasons/check_stale.py` | Hash source files and mark nodes as `STALE` when their sources change |

### Dialectical / argumentation layer
| Module | Responsibility |
|---|---|
| `reasons/propose_update.py` | Propose a belief-graph change (candidate edit) |
| `reasons/review.py`, `review_justifications.py`, `review_premises.py` | Audit proposals |
| `reasons/repair.py`, `repair_premises.py` | Automated repair when a nogood or stale source breaks support |
| `reasons/report_belief.py`, `report_gated.py` | Gated reporting — probably "only report beliefs that pass a consistency/coverage gate" |
| `reasons/import_agent.py` | Ingest beliefs from another agent's store |

### I/O
- `import_beliefs.py` — beliefs.md registry importer (auto-detects `nogoods.md`)
- `export_markdown.py` — round-trippable beliefs.md writer
- `export_card.py` — single-belief "card" export
- `hf.py` — HuggingFace dataset import/export (behind `hf`… actually no explicit extra — likely uses stdlib HTTP + optional)

### LLM / semantic features
- `llm.py` — provider abstraction over Anthropic, Vertex, OpenAI, Langfuse (each gated by its own extra)
- `ask.py` — natural-language query against the belief graph
- `cluster.py` — embedding clustering via `sentence-transformers` + `scikit-learn` (`cluster` extra)
- `build_wiki.py` — generate a wiki-style narrative from the belief graph
- `compact.py` — **token-budgeted summary** for context injection into an LLM

### Services & protocols
- `cli.py` — argparse-driven CLI (the `reasons` entry point)
- `mcp_server.py` / `mcp_client.py` — Model Context Protocol bridge (`reasons-mcp` entry point)
- `api.py` — programmatic Python API wrapping the store/network for embedding
- `pubsub.py` — in-process event bus for propagation / service integration
- `mind_service.py` — long-running service (daemon) mode

---

## Data Flow

**Typical mutation path (`reasons add … --sl a --unless y`):**

1. `cli.main()` parses argv → dispatches to the relevant operation.
2. `api.py` (or `storage.py` directly) opens the SQLite connection, loads the target node and its justification graph.
3. `derive.py` constructs the `SL` justification (inlist = `a`, outlist = `y`) and persists it via `storage.py`.
4. `verify.py` recomputes the node's truth value by walking every justification: inlist all `IN` and outlist all `OUT`.
5. If the node flips, `network.py` enumerates dependents and recurses — the **retraction cascade / restoration**.
6. If the newly-derived node collides with an existing nogood, `contradictions.py` performs **dependency-directed backtracking**, walking back through the justification graph to find the responsible premise and retracting *that* premise first.
7. `pubsub.py` emits a change event; `mind_service.py` (if running) can react.
8. The CLI prints the affected set, or `export`/`export_markdown` serializes the whole graph.

**Read paths:**
- `explain` → `network.py` walks backward producing a human-readable trace.
- `trace` → `network.py` collects all premise ancestors.
- `check-stale` → `check_stale.py` re-hashes each source referenced in `metadata.py` and diffs against the stored hash.
- `compact` → `compact.py` prunes to a token budget (premises first, high-fan-in first, then dependents).
- `ask` / `build_wiki` → `llm.py` composes an LLM prompt from the compacted graph; the model answers, but doesn't mutate.

**Interchange format:** JSON (`export`) and a **beliefs.md** markdown dialect (round-trippable via `import_beliefs.py` ↔ `export_markdown.py`). Tests like `test_roundtrip.py` and `test_import_beliefs.py` cover this contract.

---

## Dependencies

Core (`dependencies = []`) relies only on the stdlib — notably `sqlite3`, `hashlib` (source hashes + merkle), `json`, `argparse`, `pathlib`.

Optional extras, each gating a distinct capability:

| Extra | Package(s) | Gates |
|---|---|---|
| `test` | pytest, pytest-cov, pyyaml | Test suite |
| `pg` | `psycopg[binary]>=3.1` | `pg.py` Postgres backend |
| `cluster` | sentence-transformers, scikit-learn | `cluster.py` embedding clustering |
| `mcp` | `mcp>=1.0` | `mcp_server.py` / `mcp_client.py` |
| `api` | `langchain-anthropic>=0.3` | Anthropic LLM provider |
| `vertex` | `langchain-google-vertexai>=2.0` | Google Vertex LLM provider |
| `openai` | `openai>=1.0` | OpenAI provider |
| `langfuse` | `langfuse>=2.0` | LLM observability |
| `llm` | union of the four above | Full LLM stack |

The extras split exists so a TMS-only consumer pays nothing and an agent consumer selects just the provider it uses.

---

## Entry Points

- `reasons = "reasons.cli:main"` — the primary CLI.
- `reasons-mcp = "reasons.mcp_server:main"` — the MCP server, exposing the belief store as tools to an MCP-capable agent.
- Library consumers should import from the `reasons_lib` package (or `reasons.api`) — see *Known Constraints* for the duplication caveat.

There is also a **Claude Skill** definition at `.claude/skills/reasons/SKILL.md` and a `CLAUDE.md` for agent context — the repo is explicitly designed to be driven by LLM agents as well as humans.

---

## Configuration

Configuration is deliberately thin:

- **Storage backend:** SQLite file (`reasons.db`, created by `reasons init`) by default; Postgres when `pg` extra is installed and a DSN is provided.
- **LLM providers:** selected via extras and typically env vars (`ANTHROPIC_API_KEY`, `GOOGLE_APPLICATION_CREDENTIALS`, `OPENAI_API_KEY`).
- **Per-command budgets:** `compact --budget N`, `derive --budget`, `check-stale` thresholds — configured at call time, not globally.
- **Source tracking:** source hashes stored in node metadata (`metadata.py`); `hash-sources --force` backfills on migration.
- **Test discovery:** `[tool.pytest.ini_options].testpaths = ["tests"]`.
- **Python version:** `requires-python = ">=3.10"` (uses `match`, union types, `tomllib`).

There is no central `config.yml` or env-var schema file; the project prefers flags over files.

---

## Module Boundaries

The library is intended to be layered as:

- `cli.py`, `mcp_server.py`, `api.py` → may import from the operations and domain layers.
- Operations (`derive`, `contradictions`, `verify`, `import_*`, `export_*`, `check_stale`, `compact`, `cluster`, `ask`, `build_wiki`, `repair*`, `review*`, `propose_update`, `report_*`) → may import the domain model and persistence.
- Domain (`network.py`, `metadata.py`, `merkle.py`, `storage.py`, `pg.py`) → should not know about the CLI, MCP, or LLM providers.

There is no visible `import-linter` or `__all__` contract enforcing this; the boundary is a convention, not machine-checked. The single biggest risk to the boundary is the **`reasons/` ↔ `reasons_lib/` mirror** — because both packages exist side-by-side and both are installed, an "import from `reasons.x`" inside `reasons_lib` will silently work and hide drift between the two trees. Nothing in the tree suggests a generated or symlinked source of truth, so this pairing is effectively a **duplication hazard**.

---

## Extension Points

Where a developer adds new capability:

- **New CLI verb:** add a handler in `cli.py` and a corresponding module (mirror into `reasons_lib/` if the duplication persists). Register in the `Commands` table in `README.md`.
- **New justification type** (e.g. `TH`/theorem, `CP` extensions): extend `derive.py` and the validation logic in `verify.py`, plus the type dispatch in `contradictions.py`.
- **New storage backend:** mirror `pg.py` — a module exposing the same primitives as `storage.py`, selected by a flag/env var.
- **New LLM provider:** implement a thin adapter in `llm.py` gated by a new extra in `pyproject.toml`.
- **New export/interchange format:** add a module beside `export_markdown.py` / `export_card.py`, with a round-trip test in `tests/`.
- **New MCP tool:** add to `mcp_server.py`'s tool registry; the CLI operations are the natural backing implementations.

---

## Known Constraints

- **Single-writer SQLite** is the default persistence model. Concurrent access relies on SQLite's file locking; there is no evidence of a connection pool, WAL tuning, or an async driver in `storage.py`. For multi-user or high-concurrency use, `pg.py` is the escape hatch.
- **Propagation is synchronous** within a process. There's no background worker beyond the optional `mind_service.py` daemon; long dependency chains are walked depth-first at command execution time.
- **Two parallel packages** (`reasons` and `reasons_lib`) must be kept in sync — a real maintenance constraint and an easy source of "works in one import path but not the other" bugs.
- **Optional extras mean feature-gated failures.** A `MCP`-flavored startup without the `mcp` extra will fail at import; similarly `ask`, `cluster`, `build_wiki`, and `pg` need their extras.
- **Python ≥ 3.10** and a writable working directory (or configurable DB path) are required for the default CLI flow.
- **Zero-dependency core** is a hard invariant — adding anything to `[project].dependencies` should be treated as a design decision, not a convenience.

---

## Topics to Explore

- [file] `reasons/storage.py` — The canonical SQLite persistence layer; every operation ultimately round-trips through it, and its schema is the de-facto domain model.
- [file] `reasons/contradictions.py` — Implements the nogood + dependency-directed-backtracking algorithm that makes Doyle's TMS non-trivial; this is where the "retract the responsible premise" logic lives.
- [function] `reasons/cli.py:main` — The argparse dispatcher; the fastest map of every user-facing verb to its backing module.
- [general] `reasons-vs-reasons-lib-duplication` — The two parallel packages are installed together, and their relationship (alias vs. duplicate vs. diverged) determines how every change should be landed. Inspect `__init__.py` in both before editing.
- [general] `mcp-tool-surface` — `mcp_server.py` + `.claude/skills/reasons/SKILL.md` define how an LLM agent is expected to drive this belief engine; the tool surface is the agent's contract.

---

## Beliefs

- `core-has-no-required-dependencies` — `[project].dependencies` in `pyproject.toml` is `[]`; every non-stdlib capability is gated behind an optional extra.
- `reasons-lib-mirrors-reasons-package` — `reasons_lib/` contains a module list that parallels `reasons/`, and both are installed via `[tool.setuptools].packages = ["reasons", "reasons_lib"]`.
- `sqlite-is-default-persistence-backend` — `reasons init` creates `reasons.db`, and Postgres is only available through the optional `pg` extra (`psycopg[binary]`).
- `mcp-server-is-a-console-script` — `reasons-mcp` is registered in `[project.scripts]` and targets `reasons.mcp_server:main`, with the `mcp` dependency behind its own extra.
- `llm-features-require-optional-extras` — `ask.py`, `llm.py`, and `cluster.py` need `api`/`vertex`/`openai`/`langfuse`/`cluster` extras; a base install cannot import them.
- `tests-run-via-pytest-on-tests-directory` — `[tool.pytest.ini_options].testpaths = ["tests"]`, and `tests.yml` in `.github/workflows/` is the CI trigger.
