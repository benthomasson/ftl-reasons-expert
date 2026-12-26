---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Repo Overview

# Reasons — Repository Overview

**TL;DR:** `ftl-reasons` is a zero-dependency, CLI-first implementation of Doyle's (1979) Truth Maintenance System. It stores beliefs as nodes in a persistent dependency graph (SQLite by default), computes IN/OUT status from justifications, and automatically propagates retractions and restorations through the graph. It's designed to ground beliefs about a codebase — with source hashes, line pinning, and quote verification — and to be consumed by AI agents via MCP.

---

## 1. Purpose

The project solves **belief rot**: as a codebase evolves, recorded claims about it ("the graph is static", "this file uses LangGraph") silently become false, and conclusions built on them become untrustworthy.

Reasons addresses this by making beliefs **first-class, dependency-tracked objects**:

- Every derived belief records *why* it's believed (justifications referencing antecedent nodes).
- Retracting a premise **cascades** through dependents; restoring it **automatically restores** them ("restoration without rederivation").
- Contradictions are recorded as **nogoods**, and **dependency-directed backtracking** retracts the *responsible premise* rather than an arbitrary node.
- Beliefs cite **source files**, and integrity tooling (`check-stale`, `check-quotes`, `pin-lines`) detects when the code has drifted out from under the belief.

It's simultaneously a personal epistemics tool and an agent substrate — the `.claude/skills/reasons/SKILL.md`, the MCP server, and `compact` (token-budgeted context injection) all point at AI-assistant use.

## 2. Architecture

The system is layered, with an unusually strict discipline: **the core has no dependencies at all** (`dependencies = []` in `pyproject.toml`). Everything heavy is an opt-in extra.

```
Frontends:        cli.py, mcp_server.py, api.py, mind_service.py
                        │
Feature modules:  import_*, export_*, check_stale, check_quotes,
                  embeddings, cluster, ask, derive, repair*, review*,
                  propose_update, verify, report_*, build_wiki, compact
                        │
Core engine:      network.py (propagation), contradictions.py (nogoods
                  & backtracking), storage.py ↔ pg.py (persistence dispatch)
                        │
Cross-cutting:    llm.py, pubsub.py, metadata.py, merkle.py
```

**The two-package layout is the most notable (and most confusing) architectural feature.** `reasons/` and `reasons_lib/` have nearly identical module lists — 33 modules appear in both. `reasons/` uniquely contains `check_quotes.py`, `embeddings.py`, and `merkle.py`. Since both console-script entry points target `reasons/`, the likely reading is that `reasons_lib/` is the extracted core and `reasons/` is the user-facing package that wraps or extends it — but **verify the import direction in `reasons/cli.py` before relying on that**. This is either a façade pattern or a mid-flight refactor (we're at v0.59.0).

Other patterns worth naming:
- **Backend dispatch** in persistence: `storage.py` (SQLite, the `reasons.db` file) routes to `pg.py` when the `pg` extra is present — evidenced by `tests/test_pg_dispatch.py`.
- **Event-driven change notification**: `pubsub.py` publishes graph changes; `mind_service.py` appears to be a long-running service exposing the "mind."
- **Lazy optional imports**: with zero base dependencies, `llm.py`, `cluster.py`, and `mcp_server.py` must guard their imports of langchain/sentence-transformers/mcp.

## 3. Key Components

| Module | Responsibility |
|---|---|
| `reasons/network.py` | The heart: node states (IN/OUT), SL/CP justifications, inlist/outlist validity, retraction cascades, restoration. `tests/test_network_cache.py` suggests propagation results are cached. |
| `reasons/contradictions.py` | Nogood recording and dependency-directed backtracking to the responsible premise. |
| `reasons/storage.py` + `pg.py` | Persistence. SQLite default; Postgres backend behind a dispatch point. |
| `reasons/cli.py` | Subcommand dispatch (`add`, `retract`, `assert`, `explain`, `challenge`, `defend`, `nogood`, `trace`, `check-stale`, `embed`, `similar`, …). |
| `reasons/mcp_server.py` | Second entry point (`reasons-mcp`): exposes the belief network to MCP-capable agents (`tests/test_mcp_server.py`, `tests/test_ask_mcp.py`). |
| `reasons/check_stale.py` / `check_quotes.py` | Source-grounding: hash comparison (whole-file, pinned-line, and `--git` modes) and quotation verification (`«…»` in belief text must exist in source). |
| `reasons/embeddings.py` | Vectors from any OpenAI-compatible endpoint (e.g., local llama.cpp), stored per node+model with a text hash; one-text-per-request by default to work around flaky embedding servers. |
| `reasons/import_beliefs.py` / `export_markdown.py` | Round-trippable `beliefs.md`/`nogoods.md` interchange format (`tests/test_roundtrip.py`). |
| `reasons/ask.py` + `llm.py` | Q&A over the network, with LLM providers (Anthropic, Vertex, OpenAI) behind extras and Langfuse for observability. |
| `reasons/repair.py`, `review*.py`, `propose_update.py`, `verify.py`, `report_gated.py` | Agent-driven belief maintenance: proposals, gated changes, reviews, and repair of premises/justifications. |
| `reasons/merkle.py` | Merkle-tree integrity (likely over the propagation log). |

Note that the CLI exposes only a subset of modules — several (`build_wiki.py`, `hf.py`, `import_agent.py`, `mind_service.py`) exist for programmatic, service, or MCP consumption.

## 4. Data Flow

1. **Ingest**: beliefs enter via `reasons add`, `import-beliefs` (markdown registries with auto-detected `nogoods.md`), `import_agent.py`, or `hf.py`. Each node gets an ID, text, type (premise vs. derived), and optional source references.
2. **Structure**: justifications link antecedent → consequent (inlist: must be IN; outlist: must be OUT). Nogoods link contradictory sets.
3. **Propagate**: `network.py` recomputes IN/OUT. `retract`/`assert` cascade; restoration is automatic; `reasons log` shows the audit trail; `merkle.py`/`pubsub.py` handle integrity and notifications.
4. **Ground**: `hash-sources` backfills source hashes; `pin-lines` binds a belief to specific lines with their own hash; `check-stale` re-verifies (reporting STALE vs. MOVED); `check-quotes` validates quoted text.
5. **Consume**: query commands (`status`, `explain`, `trace`, `search`, `similar`, `lookup`); exports (JSON, `export-markdown`, `build_wiki`, `export_card`, `compact` for token-budgeted LLM context); agent surfaces (`mcp_server`, `mind_service`, `api`).

## 5. Dependencies

The base package installs **nothing** — a deliberate choice that makes `uvx ftl-reasons <command>` work anywhere with Python ≥3.10. Extras are feature-scoped:

| Extra | Packages | Why |
|---|---|---|
| `pg` | psycopg 3 | Postgres storage backend |
| `cluster` | sentence-transformers, scikit-learn | Semantic clustering of beliefs |
| `llm` / `api` / `vertex` / `openai` / `langfuse` | langchain-anthropic, langchain-google-vertexai, openai, langfuse | LLM-backed ask/derive; observability |
| `mcp` | mcp | Agent protocol server |
| `test` | pytest, pytest-cov, pyyaml | Testing (pyyaml presumably for beliefs.md frontmatter) |

Notably, **semantic search needs no dependency at all** — `embeddings.py` speaks raw HTTP to any `/v1/embeddings` endpoint, which is why a local llama.cpp server works out of the box.

## 6. Entry Points

Two console scripts (`[project.scripts]` in `pyproject.toml`):

- **`reasons`** → `reasons.cli:main` — the primary interface; ~25 subcommands.
- **`reasons-mcp`** → `reasons.mcp_server:main` — MCP server so coding agents can query and mutate the belief network.

CI lives in `.github/workflows/tests.yml`; the suite is 2,149 tests across ~75 files in `tests/`.

## 7. Configuration

- **Install-time**: extras in `pyproject.toml` gate every optional capability.
- **Environment**: `REASONS_EMBED_URL` and `REASONS_EMBED_MODEL` for the embeddings endpoint; `tests/test_hf_default_org.py` implies a configurable default HF organization for `hf.py`.
- **Database**: `reasons init` creates `reasons.db` in the working directory — configuration is per-project, stored *in* the database, not in config files.
- **Visibility model**: access tags (`--visible-to`), OUT-node hiding in `search`/`lookup`, and `--status`/`--show-out` flags control what surfaces — including what gets *sent* to embedding endpoints.
- **Agent behavior**: `CLAUDE.md` and `.claude/skills/reasons/SKILL.md` configure how Claude Code uses the tool.

## 8. Module Boundaries

Inferred rules (confirm in code):

1. **Frontends import downward; nothing imports frontends.** `cli.py`, `mcp_server.py`, `api.py`, `mind_service.py` are leaves consumed only by entry points.
2. **`storage.py` owns the schema.** All persistence flows through it; `pg.py` is a backend behind its dispatch — no other module should touch the database directly.
3. **Feature modules depend on the core (`network.py`, `storage.py`), never the reverse.** The propagation engine knows nothing about embeddings, staleness, or LLMs.
4. **Optional-dependency modules guard imports.** With zero base deps, `llm.py`/`cluster.py`/`mcp_server.py` must fail gracefully when extras are absent.
5. **The `reasons/` ↔ `reasons_lib/` boundary is undefined from the tree alone** — this is the one boundary I'd want to see explicitly documented or verified before adding code.

## 9. Extension Points

- **New CLI command**: follow the established pattern — a feature module (e.g., `reasons/foo.py`) plus dispatch in `cli.py`, plus `tests/test_foo.py`. Every existing command maps 1:1 to a module.
- **New storage backend**: implement alongside `pg.py` and hook into the `storage.py` dispatch.
- **New interchange format**: add to the `import_*` / `export_*` / `build_wiki` family; `tests/test_roundtrip.py` is the template.
- **New LLM provider**: extend `llm.py` and add an extra in `pyproject.toml`.
- **Agent maintenance workflows**: the `review*` / `propose_update` / `verify` / `report_gated` cluster is a pipeline designed to be extended with new gating strategies.

## 10. Known Constraints

- **Single-writer, local-first**: SQLite file per working directory. This is a personal/agent-local tool, not a multi-user server (Postgres helps, but note the README's "SQLite only" for embedding vectors — the pg backend has no vector store).
- **Source grounding requires the source tree**: `check-stale`/`check-quotes` need the referenced files present (and optionally git history for `--git` mode).
- **Privacy is opt-out, not opt-in**: `embed` sends node text (including OUT and access-tagged nodes) to the endpoint by default; `--status IN` and `--visible-to` limit exposure.
- **Similarity is advisory by design**: the README explicitly states similarity scores are never grounds for merging, retracting, or justifying beliefs — that takes a reader or the network's own justifications/nogoods.
- **Python ≥3.10**, and the zero-dep core means no async framework — the TMS engine is synchronous.

---

## Topics to Explore

- [file] `reasons/network.py` — The propagation engine: how IN/OUT status is computed, how retraction cascades and restoration work, and where the cache (per `tests/test_network_cache.py`) lives.
- [file] `reasons/contradictions.py` — Nogood recording and dependency-directed backtracking — the algorithmically most interesting part of Doyle's TMS and this repo.
- [general] `reasons-vs-reasons-lib-split` — Why two near-identical packages exist, which one imports which, and whether `reasons_lib` is the extractable core or a mid-refactor artifact.
- [function] `reasons/cli.py:main` — The subcommand dispatch table; the fastest map from user-facing commands to the module implementing each.
- [file] `reasons/storage.py` — The SQLite schema and the dispatch point to `pg.py`; everything about persistence, vector storage, and access-tag enforcement flows from here.

## Beliefs

- `core-runtime-has-zero-dependencies` — The base `ftl-reasons` install declares `dependencies = []`; the TMS runs entirely on the stdlib (SQLite), and every heavy library sits behind an optional extra.
- `storage-dispatches-between-sqlite-and-postgres` — `reasons/storage.py` persists to `reasons.db` (SQLite) by default and dispatches to the `pg.py` backend when the `pg` extra provides psycopg.
- `nogood-causes-targeted-premise-retraction` — Recording a nogood triggers dependency-directed backtracking that retracts the responsible premise (not an arbitrary node), cascading to its dependents.
- `outlist-enables-non-monotonic-defaults` — An SL justification is valid only while its outlist nodes are OUT, so `--unless y` encodes "believe X unless Y" and defaults flip automatically when the defeater is asserted.
- `reasons-extends-reasons-lib` — The `reasons/` package contains every module in `reasons_lib/` plus `check_quotes.py`, `embeddings.py`, and `merkle.py`, which exist only in `reasons/`.
