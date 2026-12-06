---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Repo Overview

# Reasons — Truth Maintenance System: Repository Overview

## Purpose

`ftl-reasons` is a pure-Python implementation of **Doyle's (1979) Truth Maintenance System (TMS)**. It maintains a dependency network of beliefs where each node is either `IN` (believed) or `OUT` (retracted), and truth values auto-propagate: when a premise is retracted, every dependent whose justification becomes invalid is automatically retracted (retraction cascade), and when the premise is restored, dependents are recomputed (restoration without rederivation).

The core problems solved:

- **Incremental belief revision** — retract/assert a single node and let the system recompute downstream state.
- **Dependency-directed backtracking** — when a contradiction (a *nogood*) is asserted, trace the justification graph backward and retract the *responsible premise* with minimal disruption, rather than an arbitrary node.
- **Non-monotonic reasoning** — justifications carry `outlist` constraints ("believe X unless Y is IN"), supporting defaults and dialectical argumentation (`challenge` / `defend`).
- **Source freshness** — hash source files (SL justifications may pin source references) and detect when evidence has gone stale.

It is exposed as a CLI tool, a Python library API, and an MCP (Model Context Protocol) server so LLM agents can manipulate beliefs programmatically.

## Architecture

The project is layered into distinct strata. The **core TMS engine runs on the Python standard library alone** — `pyproject.toml` declares `dependencies = []`. Every capability beyond the core (databases, embeddings, LLM calls, MCP transport) is gated behind an optional extra.

```
┌──────────────────────────────────────────────────────────┐
│  Presentation:  cli.py  │  mcp_server.py / mcp_client.py │
├──────────────────────────────────────────────────────────┤
│  Workflow:      ask.py  propose_update.py  review*.py    │
│                 challenge/defend (via api)  repair*.py   │
│                 cluster.py  compact.py  build_wiki.py    │
├──────────────────────────────────────────────────────────┤
│  Integrations:  llm.py  hf.py  mind_service.py  network  │
│                 import_beliefs.py  export_markdown.py    │
├──────────────────────────────────────────────────────────┤
│  Public API:    api.py                                   │
├──────────────────────────────────────────────────────────┤
│  Engine:        derive.py  contradictions.py  verify.py  │
│                 check_stale.py  check_quotes.py  merkle  │
├──────────────────────────────────────────────────────────┤
│  Persistence:   storage.py (SQLite) │ pg.py (Postgres)   │
└──────────────────────────────────────────────────────────┘
```

### Design patterns

- **Backend strategy** — `storage.py` and `pg.py` provide parallel persistence implementations; the rest of the engine talks through the API layer.
- **Optional-extras gating** — LLMs, embeddings, MCP, Postgres, HuggingFace are all lazy imports behind namespaced extras, so `pip install ftl-reasons` yields a zero-dependency tool.
- **Justification polymorphism** — SL (support-list: all inlist IN, all outlist OUT) and CP (conditional-proof) justifications are handled uniformly by `derive.py`.
- **Merkle-rooted integrity** — `merkle.py` provides content-addressed digests of the belief graph for change detection.
- **Interop-first persistence** — `import_beliefs.py` / `export_markdown.py` implement a round-trippable `beliefs.md` + `nogoods.md` registry format, so the tool can be swapped in around an existing Markdown-based belief store.

## Key Components

| Module | Responsibility |
|---|---|
| `reasons/api.py` | Public programmatic surface used by CLI, MCP server, and downstream integrations |
| `reasons/cli.py` | Argument parsing and command dispatch (`init`, `add`, `retract`, `assert`, `nogood`, `explain`, `trace`, `challenge`, `defend`, `compact`, `import-beliefs`, `export-markdown`, …) |
| `reasons/storage.py` | Default SQLite persistence (`reasons.db`); nodes, justifications, nogoods, propagation log |
| `reasons/pg.py` | Optional Postgres backend (`pg` / `test-pg` extras, `psycopg>=3.1`) |
| `reasons/derive.py` | SL/CP justification evaluation and truth propagation; the heart of retraction/restoration |
| `reasons/contradictions.py` | Nogood handling and dependency-directed backtracking |
| `reasons/verify.py` | Consistency checking over the belief graph |
| `reasons/check_stale.py` | Compares pinned source-file hashes against current filesystem state |
| `reasons/check_quotes.py` | Validates that quoted text in belief descriptions actually appears in the referred source files (extra `**` visible-to` flagging) |
| `reasons/merkle.py` | Composite digests for graph-integrity and diff-oriented operations |
| `reasons/network.py` | Higher-level operations over the dependency graph (dependents, transitive dependence) |
| `reasons/metadata.py` | Node metadata and tags (access tags, source types) |
| `reasons/compact.py` | Token-budgeted summary for context injection |
| `reasons/cluster.py` | Sentence-transformers + scikit-learn clustering (`cluster` extra) |
| `reasons/llm.py`, `reasons/ask.py` | LLM provider abstraction and natural-language querying (`llm`, `api`, `vertex`, `openai` extras) |
| `reasons/mind_service.py` | Service-layer orchestration of mind-facing operations |
| `reasons/mcp_server.py` / `mcp_client.py` | Model Context Protocol adapter (`mcp` extra) — `reasons-mcp` console script |
| `reasons/import_beliefs.py` | Imports `beliefs.md` registries (auto-detects sibling `nogoods.md`) |
| `reasons/export_markdown.py`, `export_card.py` | Interop exports — markdown registry and summary cards |
| `reasons/propose_update.py`, `review*.py` | Human-in-the-loop edit-and-review workflow |
| `reasons/repair.py`, `repair_premises.py` | Automated repair of inconsistent premises/justifications |
| `reasons/pubsub.py` | Event/notification hook for propagation changes |
| `reasons/hf.py` | HuggingFace long-term storage of belief snapshots |
| `reasons/build_wiki.py` | Render the belief graph as a browsable wiki |

### Duplicate packages: `reasons/` vs `reasons_lib/`

`pyproject.toml` packages both `reasons` and `reasons_lib`, and the file lists are near-identical. Differences are telling: `reasons/` contains `check_quotes.py` and `merkle.py`, both absent from `reasons_lib/`. **Both entry points point at `reasons.cli:main` and `reasons.mcp_server:main`**, not at `reasons_lib`. This strongly suggests `reasons` is the active/current namespace (receiving new modules) and `reasons_lib` is a legacy or mirrored distribution retained for backward compatibility. New code should go in `reasons/`.

## Data Flow

A typical command flows as:

```
CLI argv ─▶ reasons.cli.main
              │  (argparse + command dispatch)
              ▼
        reasons.api (create/retract/assert/nogood/explain/…)
              │
              ├─▶ storage.py (SQLite)   or   pg.py (Postgres)
              │       read/write nodes, justifications, nogoods, log
              │
              ▼
        derive / contradictions
              │  evaluate SL/CP justifications
              │  compute IN/OUT transitions
              │  propagate cascades, run DDB on nogoods
              ▼
        persisted state + propagation log
              │
              ▼
        text/JSON/markdown output
```

- **Inputs**: CLI arguments, JSON via `import-beliefs`, imported registries.
- **Transformations**: justifications are evaluated against current IN/OUT truth values; the algorithm iterates until a fixed point; contradictions trigger backtracking.
- **Outputs**: `status`/`show`/`explain`/`trace` text, JSON `export`, `beliefs.md`-compatible markdown, wiki HTML, MCP tool results, LLM answers via `ask.py`.

Integration modules don't touch storage directly — they go through `api.py`, which keeps the persistence contract in one place.

## Dependencies

Core is deliberately dependency-free (`dependencies = []`). Everything else is opt-in:

| Extra | Packages | Why |
|---|---|---|
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Test suite (2,149 tests per README) and YAML fixtures |
| `pg` / `test-pg` | `psycopg[binary]>=3.1` | Postgres backend in `pg.py` |
| `cluster` | `sentence-transformers>=2.2`, `scikit-learn>=1.2` | Semantic clustering in `cluster.py` |
| `mcp` | `mcp>=1.0` | Model Context Protocol server/client |
| `api` | `langchain-anthropic>=0.3` | Anthropic-backed LLM for `ask.py` |
| `vertex` | `langchain-google-vertexai>=2.0` | Vertex AI provider |
| `openai` | `openai>=1.0` | OpenAI provider |
| `langfuse` | `langfuse>=2.0` | LLM tracing |
| `llm` | combiner for Anthropic + Vertex + Langfuse | Full LLM stack |

The rationale is clear: TMS sanity must not depend on SQLite vs. Postgres vs. LLM provider choices, and lightweight installs (CLI, library) stay snappy.

## Entry Points

From `pyproject.toml`:

- **`reasons`** → `reasons.cli:main` — the primary CLI.
- **`reasons-mcp`** → `reasons.mcp_server:main` — MCP server for LLM agent integration.

Python callers can also import directly from `reasons.api`.

## Configuration

- **Database location**: defaults to `reasons.db` in the working directory (from README's `reasons init`); the `pg` extra switches to Postgres.
- **Feature flags by install**: which extras are installed determines whether `check_quotes`, `cluster`, LLM answer paths, MCP, HuggingFace, and Postgres are usable.
- **Runtime budgets**: `reasons compact --budget N`, `--no-truncate`; `derive` respects a budget (see `tests/test_derive_budget.py`).
- **Source visibility**: `check-quotes` accepts `--visible-to` to scope which tagged beliefs are checked — driven by `metadata.py`.
- **YAML test fixtures**: `pytest` config (`testpaths = ["tests"]`) plus `pyyaml` in test extras.

There is no dedicated `config.py`; behavior is driven by CLI flags and import-time optionality, which keeps zero-config installs working.

## Module Boundaries

Although not explicitly enforced by a linter config, the dependency direction is consistent with the layer diagram:

1. **`storage.py` / `pg.py` may not import engine or presentation modules** — they are sinks.
2. **The engine (`derive`, `contradictions`, `verify`, `check_stale`, `check_quotes`, `merkle`, `network`, `metadata`) may import `storage`/`pg` only via `api`-level abstractions; it must never import `cli`, `mcp_server`, `llm`, `hf`, or `mind_service`.**
3. **`api.py` is the sanctioned bridge** between presentation/integrations and the engine + storage.
4. **Integration modules (`llm`, `ask`, `hf`, `mcp_*`, `cluster`, `mind_service`) must lazy-import their optional dependency** so the core stays importable without extras installed.
5. **`reasons_lib/` is not a dependency of `reasons/`** — it is a separate distribution of the same lineage. Never add an import from `reasons` into `reasons_lib` (or vice versa) to avoid bicoupling.
6. **CLI, MCP, and lib API cross the same boundary** — all three must call `api.py`; they must not reimplement propagation logic.

## Extension Points

| Goal | Where to add it |
|---|---|
| New persistence backend | New `storage_x.py` alongside `storage.py`/`pg.py`; dispatch in `api.py` |
| New justification subtype | Extend `derive.py` (evaluation) + `contradictions.py` (nogood interaction) + validation in `verify.py` |
| New CLI command | Add subparser in `reasons/cli.py`, method on the `api.py` object |
| New export format | Model on `export_markdown.py` / `export_card.py` |
| New LLM provider | Add a branch in `llm.py`, new extra in `pyproject.toml`, tests in `tests/test_llm.py` |
| New MCP tool | Register in `mcp_server.py`; the tool body should call `api.py`, not storage |
| New review/repair workflow | Follow `propose_update.py` / `review.py` / `repair.py` pattern |
| New source-integrity rule | Sit alongside `check_stale.py` / `check_quotes.py` and hook into `verify.py` |
| New clustering algorithm | `cluster.py`, behind the `cluster` extra |

## Known Constraints

- **Python ≥ 3.10** (declared in `pyproject.toml`).
- **Single-process, single-writer model** for the SQLite backend. There is no explicit lock service module in the tree; concurrency is handled by SQLite itself, and the CLI is designed as a one-shot command per invocation. Postgres is the escape hatch for multi-writer scenarios (`pg.py`).
- **Zero-dependency core is a hard invariant** — any new engine code must not import `psycopg`, `mcp`, `langchain*`, `openai`, `sentence-transformers`, `scikit-learn`, or `langfuse`.
- **Duplicate package maintenance burden** — `reasons/` and `reasons_lib/` must be kept in mind; the file list already diverges (missing `check_quotes.py`, `merkle.py` in `reasons_lib/`), so reconciling is a real cost.
- **Source-file coupling** — `check_stale` and `check_quotes` require the original source files to be present at the paths recorded in justification sources; they're filesystem-bound, not hermetically reproducible.
- **Optional-feature failure mode** — calling an LLM/MCP/cluster/pg path without the corresponding extra installed will surface an `ImportError`; the CLI does not guarantee graceful degradation for every feature.
- **`beliefs.md` interop is a fixed schema** — `import_beliefs.py` and `export_markdown.py` must round-trip; do not unilaterally extend the format.

---

## Topics to Explore

- [file] `reasons/derive.py` — The propagation algorithm: how SL/CP justifications are evaluated and how cascades reach a fixed point
- [file] `reasons/contradictions.py` — Dependency-directed backtracking: how a nogood identifies the responsible premise to retract
- [function] `reasons/cli.py:main` — The full command surface and how each subcommand reaches the engine
- [general] `reasons-vs-reasons-lib` — Why two packages exist and how diverging module sets should be reconciled
- [file] `reasons/storage.py` — The schema for nodes, justifications, nogoods, and the propagation audit log

## Beliefs

- `ftl-reasons-has-zero-runtime-dependencies` — The `[project]` section of `pyproject.toml` declares `dependencies = []`; all capability modules are behind extras.
- `reasons-implements-doyles-1979-tms` — The README explicitly targets Doyle (1979) *A Truth Maintenance System*, with SL/CP justifications, outlist, and dependency-directed backtracking.
- `reasons-cli-entry-point-maps-to-cli-main` — The console script `reasons` resolves to `reasons.cli:main` in `pyproject.toml`.
- `reasons-mcp-entry-point-maps-to-mcp-server-main` — The console script `reasons-mcp` resolves to `reasons.mcp_server:main`, exposing the belief graph over MCP.
- `reasons-duplicates-reasons-lib-without-check-quotes-or-merkle` — Both `reasons/` and `reasons_lib/` are packaged, but `reasons_lib/` lacks `check_quotes.py` and `merkle.py`, indicating `reasons/` is the newer, diverging copy.
- `supports-non-monotonic-reasoning-via-outlist` — Justifications accept `--unless` (outlist) constraints, enabling default reasoning and challenge/defend argumentation.
