---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Repo Overview

# ftl-reasons — Repository Overview

## Purpose

`ftl-reasons` is a Python implementation of **Doyle's (1979) Truth Maintenance System (TMS)** with modern extensions for AI-agent workflows. It models beliefs as a dependency graph of **nodes** and **justifications**, automatically retracting or restoring dependents as antecedents change, and resolving contradictions via **dependency-directed backtracking** (choosing the responsible *premise* to retract rather than an arbitrary node).

Beyond the classic TMS it adds:
- **Non-monotonic reasoning** via an `outlist` on justifications ("believe X unless Y is believed").
- **Dialectical argumentation**: explicit `challenge`/`defend` verbs that create dialectical nodes and retract/restore targets.
- **Integration with LLMs and MCP** so agent harnesses can read and mutate beliefs programmatically.
- **AI-oriented tooling**: semantic clustering (`cluster.py`), token-budgeted summaries (`compact.py`), staleness detection against source-file hashes (`check_stale.py`), and human-in-loop review workflows (`review*.py`, `repair_premises.py`).

The problem it solves is *belief hygiene*: when an assumption changes, you need every conclusion that depends on it — and only those — to be retracted or restored, with a defensible audit trail, and ideally a machine-readable graph that an LLM agent can reason over.

## Architecture

The system is a layered application with a **persisted graph core**:

```
┌────────────────────────────────────────────────────────────┐
│  Entry points:  cli.py  |  mcp_server.py  |  api.py        │
├────────────────────────────────────────────────────────────┤
│  Operations:    derive.py  contradictions.py  verify.py    │
│                 repair.py  propose_update.py  review*.py   │
├────────────────────────────────────────────────────────────┤
│  Graph model:   network.py  metadata.py  merkle.py         │
├────────────────────────────────────────────────────────────┤
│  Persistence:   storage.py (SQLite)  |  pg.py (PostgreSQL) │
└────────────────────────────────────────────────────────────┘
```

Four design properties stand out:

1. **Thin shell, thick model.** CLI and MCP commands are veneers over functional operations that manipulate the `network.py` graph. The graph is the single source of truth; storage is a persistence detail behind `storage.py`.
2. **Everything is a transaction on the graph.** Add / retract / assert / nogood / challenge / defend all reduce to mutating nodes + justifications and re-running propagation (`propagate`).
3. **Optionality by extra, not by code path.** Zero required dependencies. SQLite (stdlib), PostgreSQL (`pg` extra), MCP (`mcp`), LLM providers (`llm`, `openai`, `vertex`), semantic clustering (`cluster`), and Langfuse observability (`langfuse`) are all opt-in extras that unlock the corresponding modules.
4. **Dual package namespacing (`reasons` + `reasons_lib`)** — see "Known Constraints"; this looks transitional but is packaged.

## Key Components

### Core TMS engine
- **`reasons/network.py`** — the in-memory dependency graph (nodes, justifications, dependents). All TMS primitives operate here.
- **`reasons/derive.py`** — recomputes IN/OUT truth values; implements the SL/CP/outlist validity rules and the retraction/restoration cascade.
- **`reasons/contradictions.py`** — nogood detection and dependency-directed backtracking to the responsible premise.
- **`reasons/verify.py`**, **`reasons/repair.py`**, **`reasons/repair_premises.py`** — integrity checks and repair operations (e.g. dangling premisies; `tests/test_dependents_integrity.py`, `tests/test_dangling_dependents.py`).
- **`reasons/metadata.py`** — per-node metadata (source, tags, hashes, access scoping).

### Persistence
- **`reasons/storage.py`** — SQLite backend and (presumably) a backend-selection layer keyed by the `pg` extra.
- **`reasons/pg.py`** — PostgreSQL backend, enabling multi-user/server deployments (`tests/test_pg.py`, `test_pg_dispatch.py`).
- **`reasons/merkle.py`** — content hashing for graph integrity; only present in `reasons/`, not `reasons_lib/`.

### Ingestion and export
- **`reasons/import_beliefs.py`** — parses a `beliefs.md` registry + `nogoods.md` sidecar.
- **`reasons/import_agent.py`**, **`reasons/hf.py`** — ingest from agent transcripts and HuggingFace datasets.
- **`reasons/export_markdown.py`**, **`reasons/export_card.py`** — render to `beliefs.md`-compatible markdown or model cards (`tests/test_export_*.py`).
- **`reasons/build_wiki.py`** — assembles a wiki-style site from the graph.

### AI/LLM integrations
- **`reasons/llm.py`**, **`reasons/api.py`** — provider-agnostic LLM plumbing (LangChain-backed via the `llm` extra).
- **`reasons/ask.py`** — natural-language Q&A grounded in the belief graph (`tests/test_ask.py`, `test_ask_mcp.py`).
- **`reasons/cluster.py`** — semantic clustering of nodes (sentence-transformers + scikit-learn).
- **`reasons/compact.py`** — token-budgeted summary for LLM context injection.
- **`reasons/propose_update.py`** — LLM-driven proposal of new beliefs/justifications (`tests/test_propose_update.py`).

### Agent protocol
- **`reasons/mcp_server.py`** / **`reasons/mcp_client.py`** — Model Context Protocol server and client. `reasons-mcp` console script is the server (`tests/test_mcp_server.py`).

### Workflow and reporting
- **`reasons/review.py`**, **`review_justifications.py`**, **`review_premises.py`** — human-in-loop review of AI-proposed changes.
- **`reasons/report_belief.py`**, **`report_gated.py`** — gated reporting (access-control aware; see `tests/test_access_tags.py`, `test_hide_out.py`).
- **`reasons/mind_service.py`** — service-style wrapper intended to expose the graph to long-lived harnesses (MCP/API).
- **`reasons/pubsub.py`** — internal event bus for change notifications.
- **`reasons/check_stale.py`** — hash-based staleness check for premise sources.

## Data Flow

For a typical CLI command (`reasons retract foo`):

1. **Parse (verb dispatch)** — `cli.py` translates the argv verb into a call on the operation modules.
2. **Load graph** — `storage.py` (or `pg.py`) reads nodes/justifications into `network.py`'s in-memory form; `merkle.py` may verify integrity.
3. **Mutate** — the requested node is flipped (e.g. premise goes OUT).
4. **Propagate** — `derive.py` recomputes every dependent: any SL justification whose inlist is broken becomes invalid; CP justifications are checked for consistency; outlist conditions are re-evaluated.
5. **Backtrack if needed** — when a nogood is recorded, `contradictions.py` walks the justification graph backwards and picks the premise whose retraction has minimal disruption.
6. **Persist and audit** — new node states and a `propagation log` row are written; `pubsub.py` may broadcast.
7. **Render** — the CLI prints status/changes; MCP returns structured JSON; `export_markdown.py` / `compact.py` render for human or LLM consumption.

Importers (`import_beliefs.py`, `import_agent.py`, `hf.py`) push this same flow in reverse: parse file → create nodes → assert/derive → persist. Exporters are pure read paths.

## Dependencies

**Required: none.** `pyproject.toml` declares `dependencies = []`. SQLite support comes from the stdlib.

**Optional, by extra:**

| Extra | Package(s) | Unlocks |
|-------|------------|---------|
| `pg` / `test-pg` | `psycopg[binary]` | `pg.py` PostgreSQL backend |
| `mcp` | `mcp` | `mcp_server.py` / `mcp_client.py` |
| `cluster` | `sentence-transformers`, `scikit-learn` | `cluster.py` |
| `api` / `llm` | `langchain-anthropic`, `langchain-google-vertexai`, `langfuse` | LLM providers and observability |
| `vertex` | `langchain-google-vertexai` | GCP Vertex AI |
| `openai` | `openai` | OpenAI client |
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Test runner |

Rationale for keeping them optional: the TMS core is deployable in air-gapped, dependency-free environments. AI/agent features are additive.

## Entry Points

Two console scripts, both rooted in the `reasons` package:

- **`reasons = "reasons.cli:main"`** — the primary CLI (all verbs listed in the README).
- **`reasons-mcp = "reasons.mcp_server:main"`** — an MCP server for agent harnesses (`tests/test_mcp_server.py`, `test_ask_mcp.py`).

There is also a `reasons/api.py` module — the Python functional API intended for programmatic use from notebooks, scripts, and the MCP server. It is not a network-facing HTTP API despite the name.

## Configuration

Configuration is intentionally minimal:

- **`pyproject.toml`** — packaging, extras, scripts. `packages = ["reasons", "reasons_lib"]`; `requires-python >= 3.10`; version `0.59.0`.
- **`[tool.pytest.ini_options]`** — `testpaths = ["tests"]` — the only test config; there's no coverage threshold baked in despite `pytest-cov` being in the extra.
- **`.github/workflows/tests.yml`** — CI is a single pytest job.
- **Runtime config** is largely per-project: `reasons init` creates a local `reasons.db`; behavior toggles (e.g. `--budget` for `compact`, `--status` for `list`, `--force` for `hash-sources`) are CLI flags rather than persistent config.
- **`.claude/skills/reasons/SKILL.md` and `CLAUDE.md`** — the repo ships a `SKILL.md` so Claude Code agents can learn to invoke `reasons` correctly. This is an unusual artifact: a first-class integration target, not a build file.

## Module Boundaries

Inferred layering rules that a maintainer should preserve:

- **`cli.py`, `mcp_server.py`, `mind_service.py` are leaf clients.** They should import `api.py` / operations modules / `network.py`, not each other, and should not touch `storage.py` directly.
- **`api.py` is the sanctioned programmatic surface.** New entry points (web, notebooks, other agents) should build on `api.py` rather than `network.py` directly.
- **Operations modules (`derive.py`, `contradictions.py`, `verify.py`, `repair.py`, `propose_update.py`) depend on `network.py` and `metadata.py`, and are allowed to call `storage.py` for transactions.** They must not import `cli.py`, `mcp_server.py`, or `ask.py`.
- **Storage is behind `storage.py`.** The only module that should touch SQLite directly is `storage.py`; the only module that should touch `psycopg` is `pg.py`. `test_pg_dispatch.py` exists specifically to catch violations of this rule.
- **Importers/exporters/analytics (`import_*.py`, `export_*.py`, `check_stale.py`, `cluster.py`, `compact.py`, `ask.py`, `build_wiki.py`) are read/write adapters.** They depend on `network.py` and (for import) operations; nothing imports them from core.
- **`merkle.py` is a cross-cutting integrity utility** used by `network.py`/`storage.py`; it should not pull in domain modules.

If importing `reasons_lib` becomes a requirement, the safest posture is to treat it as a **deprecated alias package** — do not grow new code there.

## Extension Points

- **New CLI verbs** → add to `cli.py`, back it with a new function in `api.py` (or an existing operations module), add a test under `tests/`.
- **New storage backend** (e.g. DuckDB, Postgres-as-a-service) → mirror `pg.py` and add a dispatch branch in `storage.py`. `tests/test_pg_dispatch.py` shows the pattern.
- **New importer** (e.g. Obsidian, Notion) → follow `import_beliefs.py` / `import_agent.py`: parse to nodes → call `network.py`/`api.py`.
- **New exporter** → follow `export_markdown.py` / `export_card.py`; register a new CLI verb.
- **New LLM provider** → add an extra in `pyproject.toml` and a branch in `llm.py`; `propose_update.py` and `ask.py` should stay provider-agnostic.
- **New MCP tools** → register in `mcp_server.py`; keep the tool logic in `api.py` so `reasons` and `reasons-mcp` stay in sync.
- **New integrity checks** → add to `verify.py` / `repair.py`, not to `storage.py`.

## Known Constraints

- **Single-writer / local-first by default.** SQLite backend, no daemon, no server. PostgreSQL is the (optional) path to multi-writer deployments — but there's no documented concurrency/transaction-isolation contract, so parallel writers should be a deliberate decision (`pg.py`, `tests/test_pg.py`, `test_pg_dispatch.py` are the places to interrogate).
- **Python ≥ 3.10 required** (per `pyproject.toml`). The codebase uses `match`/`case`, modern typing, and relies on the stdlib SQLite — so it will not run on 3.9.
- **The `reasons` / `reasons_lib` duplication is a live constraint, not a stub.** Both are declared as packages. `reasons_lib/` mirrors every module in `reasons/` *except* `merkle.py`, and every console script and import path points at `reasons`. This strongly suggests `reasons` is the canonical package and `reasons_lib` is a shim or legacy artifact — but any change to shared behavior must be applied to the correct one, or explicitly diff-tested. `tests/test_merkle.py` only exercises `reasons` — a hint about which side is authoritative.
- **Test suite size vs. test file count.** README claims 211 tests; the `tests/` directory lists 73 files. Parametrized tests account for the difference — when adding tests, follow the existing parametrization-heavy style rather than one-assertion-per-file.
- **LLM features require outbound network.** Anything touching `llm.py`, `ask.py`, `propose_update.py`, `cluster.py` needs access to an LLM provider or HuggingFace Hub; the core TMS does not.
- **MCP is optional and versioned.** `mcp>=1.0` is the only MCP version constraint. `mcp_server.py` is the server; `mcp_client.py` lets Reasons consume remote MCP tools — treat both as integration surfaces with their own compatibility windows.

## Topics to Explore

- [file] `reasons/network.py` — The in-memory belief graph that every TMS operation mutates; start here to understand node/justification representation, the outlist, and the dependents index.
- [file] `reasons/derive.py` — Implements the SL/CP/outlist validity rules and the retraction/restoration cascade; this is where the TMS semantics actually live.
- [file] `reasons/storage.py` — The boundary between the graph model and persistence; governs SQLite→Postgres dispatch and is the reference for adding backends.
- [file] `reasons/mcp_server.py` — Exposes the TMS to AI agents; useful for understanding the intended external contract (`tests/test_mcp_server.py`, `test_ask_mcp.py`).
- [general] `reasons-vs-reasons-lib` — Why two near-identical packages exist; determine whether `reasons_lib` is a rename-in-progress, a legacy shim, or a fork, before touching shared modules or `merkle.py`.

## Beliefs

- `reasons-is-canonical-package` — Both console-script entry points (`reasons` and `reasons-mcp`) resolve into the `reasons` package; `reasons_lib` is packaged but not wired to any entry point.
- `reasons-lib-lags-behind-reasons` — `reasons_lib/` mirrors `reasons/` except it is missing `merkle.py`, while `reasons/` ships that module and `tests/test_merkle.py` exercises it.
- `tms-core-has-zero-required-dependencies` — `pyproject.toml` declares `dependencies = []`; SQLite reliance is stdlib-only and every external integration is an optional extra.
- `outlist-enables-nonmonotonic-reasoning` — Default reasoning is implemented via justification outlists, exercised by `reasons add ID "text" --unless Y` and covered by `tests/test_any_mode.py` and `tests/test_dialectical.py`.
- `postgres-backend-is-optional-via-psycopg-extra` — PostgreSQL persistence is unlocked by the `pg` extra (`psycopg[binary]>=3.1`) and is isolated to `reasons/pg.py` behind the `reasons/storage.py` dispatcher.
