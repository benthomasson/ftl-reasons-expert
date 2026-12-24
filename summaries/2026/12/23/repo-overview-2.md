---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Repo Overview

# ftl-reasons — Repository Overview

## 1. Purpose

This is a modern implementation of **Doyle's (1979) Truth Maintenance System (TMS)** — a belief network where nodes carry truth values (IN/OUT), justifications link them, and truth-value changes propagate automatically through the dependency graph.

The problem it solves: **maintaining a consistent, auditable set of beliefs whose derivations are explicit**. When a premise is retracted, everything that depended on it cascades OUT; when it's restored, dependents come back IN *without rederivation*. Contradictions (`nogoods`) trigger **dependency-directed backtracking** that retracts the *responsible premise* rather than an arbitrary node.

What makes this more than a CS exercise is the modern layer on top: beliefs are **source-grounded** (pinned to files, lines, and quotes in a codebase), **semantically searchable** (embeddings), **LLM-interrogable** (ask/derive/review), and exposed to AI agents via **MCP**. It's a persistent belief store for humans *and* agents — the README's example importing `~/git/physics-pi-meta/beliefs.md` shows it's used to track research arguments, not just toy graphs.

## 2. Architecture

The architecture is **layered with a stdlib-only core**:

```
┌─ Surfaces:   cli.py, mcp_server.py, api.py, mind_service.py
├─ Intelligence: llm.py, ask.py, derive.py, propose_update.py, review*.py, embeddings.py, cluster.py
├─ Grounding:  check_stale.py, check_quotes.py, merkle.py, metadata.py
├─ Core:       network.py, storage.py, verify.py, repair*.py
└─ Backends:   SQLite (storage.py), Postgres (pg.py)
```

The most striking structural decision is the **dual package**: `reasons/` and `reasons_lib/` are near-mirror images. `reasons_lib` contains every module except `check_quotes.py`, `embeddings.py`, and `merkle.py`. Both console-script entry points resolve into `reasons/`. Combined with `tests/test_pg.py` and `tests/test_pg_dispatch.py`, the most plausible reading is that `pg.py` **dispatches between the two packages** at runtime — likely `reasons` (SQLite, `reasons.db`) vs. a Postgres-backed variant — but the tree alone doesn't confirm this. Treat `tests/test_pg_dispatch.py` as the ground truth for why the mirror exists. The three missing modules align with README's explicit note that embeddings are "SQLite only."

A second key pattern: **the CLI and MCP server are twin frontends** over the same engine. `mcp_server.py` exposes the belief network to LLM clients the way `cli.py` exposes it to humans.

## 3. Key Components

| Module | Responsibility |
|---|---|
| `reasons/network.py` | The heart: nodes, SL/CP justifications, outlists, propagation, retraction cascades, nogoods, dependency-directed backtracking, challenge/defend |
| `reasons/storage.py`, `reasons/pg.py` | Persistence — SQLite by default, Postgres via the `pg` extra |
| `reasons/cli.py` | Dispatches ~30 subcommands (`add`, `retract`, `explain`, `trace`, `nogood`, `check-stale`, …) |
| `reasons/mcp_server.py`, `mcp_client.py`, `pubsub.py`, `mind_service.py` | Agent integration and service-mode runtime; pubsub broadcasts belief changes |
| `reasons/llm.py` | Provider abstraction over Anthropic/Vertex/OpenAI with Langfuse tracing |
| `reasons/ask.py`, `derive.py`, `propose_update.py`, `review.py`, `review_premises.py`, `review_justifications.py` | LLM-assisted querying, justification derivation, and network auditing |
| `reasons/embeddings.py`, `cluster.py`, `contradictions.py` | Semantic layer: vector similarity, clustering (sentence-transformers + scikit-learn), contradiction detection |
| `reasons/check_stale.py`, `check_quotes.py` | Source integrity: hash comparison, line pinning (with MOVED detection), quote verification |
| `reasons/import_beliefs.py`, `import_agent.py`, `hf.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py` | Interchange: beliefs.md registries (with auto-detected `nogoods.md`), JSON, Hugging Face datasets, wiki generation |
| `reasons/compact.py`, `report_belief.py`, `report_gated.py` | Token-budgeted summaries and reports for context injection |
| `reasons/repair.py`, `repair_premises.py`, `verify.py` | Maintenance: fixing dangling dependents, verifying network integrity |

Note that tests are largely **behavior-named, not module-named** — `test_dialectical.py`, `test_backtracking.py`, `test_sync_agent.py`, and `test_research.py` have no same-named module; they exercise cross-cutting behavior living in `network.py`, `api.py`, and `mind_service.py`.

## 4. Data Flow

**Belief lifecycle (core loop):**
`reasons add` → `network.py` creates node + justification → `storage.py` persists → propagation recomputes IN/OUT → audit trail (surfaced by `reasons log`). `retract`/`assert` cascade through dependents; `nogood` records a contradiction and backtracks to a premise; `challenge`/`defend` manipulate outlist-based justifications dialectically.

**Grounding pipeline:**
`add --source "repo:path"` → `hash-sources` backfills file hashes → `pin-lines` pins line ranges with line-text hashes → `check-stale` re-hashes and reports STALE vs. MOVED (a pinned node is stale only if *its pinned lines* changed) → `check-quotes` verifies `«…»` quotations against source text, exiting 1 on a miss.

**Semantic pipeline:**
`embed` → one-text-per-request HTTP POST to any OpenAI-compatible endpoint (`REASONS_EMBED_URL`) → L2-normalized vectors stored per node+model with the text hash they were computed from → `similar` ranks by cosine; `cluster` groups nodes with ML models.

**Agent pipeline:**
LLM client ↔ `reasons-mcp` server → network queries; `ask`/`derive`/`review*` → `llm.py` → provider; `propose_update` drafts changes; `pubsub` notifies subscribers; `mind_service.py` runs it as a long-lived service.

**Interchange:** `beliefs.md` + `nogoods.md` → `import-beliefs` (cascades then work on imported graphs) ↔ `export-markdown` (round-trip tested in `test_roundtrip.py`); `export` emits JSON.

## 5. Dependencies

**The core installs with zero runtime dependencies.** Every integration is an optional extra — a deliberate decision keeping the TMS engine installable anywhere:

- `pg` (psycopg) — Postgres backend
- `cluster` (sentence-transformers, scikit-learn) — `cluster.py`
- `mcp` — `mcp_server.py`/`mcp_client.py`
- `llm`/`api`/`vertex` (langchain-anthropic, langchain-google-vertexai) — LLM providers; `langfuse` adds tracing
- `openai` — LLM calls

Notably, `embeddings.py` **deliberately avoids** the openai package — it speaks plain HTTP to any OpenAI-compatible endpoint ("No extra dependency is needed"), which is why a local llama.cpp server works.

## 6. Entry Points

- **`reasons`** → `reasons/cli.py:main` — the primary interface (~30 subcommands per the README table)
- **`reasons-mcp`** → `reasons/mcp_server.py:main` — MCP server for agent consumption

Both are installable via pip/uv or runnable without installing via `uvx ftl-reasons`. Everything is also importable as a Python library.

## 7. Configuration

- **`pyproject.toml`** — extras matrix defines feature sets; `packages = ["reasons", "reasons_lib"]` ships both; pytest configured with `testpaths = ["tests"]`
- **Environment variables** — `REASONS_EMBED_URL`, `REASONS_EMBED_MODEL` for the embedding endpoint; provider API keys presumably follow their SDKs' conventions
- **Database location** — `reasons.db` in the working directory (the one at repo root is almost certainly a dev artifact); Postgres via the `pg` extra
- **Per-command flags** — visibility (`--visible-to`, access tags per `test_access_tags.py`), output shaping (`--budget`, `--show-out`, `--format json`), grounding (`--git`, `--upgrade-hashes`)
- **AI-assisted dev config** — `.claude/skills/reasons/SKILL.md` and `CLAUDE.md` indicate the repo is developed with Claude Code; `.github/workflows/tests.yml` runs the suite

## 8. Module Boundaries

Inferred rules (the tree strongly implies, but doesn't prove, these):

1. **The core (`network.py`, `storage.py`, `verify.py`, `metadata.py`) never imports integration modules** — it's the zero-dependency layer.
2. **Integration modules (`llm.py`, `cluster.py`, `embeddings.py`, `api.py`) import the core, never the reverse** — LLM/ML features degrade gracefully when extras aren't installed.
3. **`cli.py` and `mcp_server.py` are thin dispatchers** over library modules — no business logic.
4. **`storage.py` isolates persistence** so `pg.py` (and the `reasons_lib` mirror) can swap backends without touching `network.py`.
5. **`reasons` and `reasons_lib` are isolated namespaces** — the mirroring suggests generated or parallel code paths selected by dispatch, not cross-imports.

## 9. Extension Points

- **New subcommand** — add a handler in `cli.py` backed by a new module (follow `check_quotes.py` as a recent example: new module in `reasons/`, new test file, README table row)
- **New import/export format** — mirror `import_beliefs.py` or `export_markdown.py`
- **New LLM provider** — extend `llm.py` and add an extra
- **New storage backend** — follow the `pg.py` / `reasons_lib` precedent
- **New MCP tools** — extend `mcp_server.py`; `pubsub.py` enables event-driven subscribers
- **New repair/audit strategies** — `repair*.py` and `review*.py` are pluggable maintenance passes

## 10. Known Constraints

- **Python ≥ 3.10**; SQLite default is single-file, single-writer — this is a personal/workstation tool, not a multi-tenant service (though `mind_service.py` + `pubsub.py` suggest a service mode)
- **Embeddings are SQLite-only** (README states this explicitly) — consistent with their absence from `reasons_lib`
- **Embedding server reliability caveats** — batches are disabled by default because some llama.cpp builds silently return altered vectors; a model whose vector dimension changes under the same name is a hard error in both `embed` and `similar`
- **Privacy default**: `embed` sends *every* node's text to the endpoint — OUT and access-tagged included — unless `--status IN` / `--visible-to` restrict it
- **Search hides OUT nodes by default** (`--show-out` opts in)
- **Grounding limits**: binary/non-UTF-8 files are checked whole (no line pinning); `check-quotes` exits 1 on any missing quote — designed for CI gating
- **Nogood policy**: backtracking deliberately targets *premises*, which means recording a contradiction can retract something you believed by default — surprising if you expect arbitrary-node resolution

---

## Topics to Explore

- [file] `reasons/network.py` — The TMS core: propagation, retraction cascades, nogood-driven backtracking, outlists, and challenge/defend — everything else is scaffolding around this
- [general] `reasons-vs-reasons-lib` — Why do two mirrored packages ship in one distribution? Read `tests/test_pg_dispatch.py` and `reasons/pg.py` to understand the dispatch and which backend each namespace serves
- [file] `reasons/mcp_server.py` — How the belief network is exposed to LLM agents as tools, and how `mcp_client.py` and `pubsub.py` complete the agent integration loop
- [general] `source-grounding-pipeline` — Trace how `hash-sources`, `pin-lines`, `check-stale`, and `check-quotes` interlock to keep beliefs honest against a changing codebase, including the MOVED-detection logic
- [file] `tests/test_dialectical.py` — The challenge/defend tests reveal how non-monotonic outlist justifications implement formal argumentation on top of the base TMS

## Beliefs

- `core-has-zero-required-dependencies` — The package installs with no runtime dependencies; Postgres, MCP, clustering, and all LLM providers are opt-in extras in `pyproject.toml`
- `backtracking-retracts-a-premise` — Recording a nogood triggers dependency-directed backtracking that retracts a responsible premise, not an arbitrary node
- `assert-restores-dependents-without-rederivation` — Re-asserting a retracted premise automatically brings cascaded dependents back IN without re-running their derivations
- `embeddings-are-sqlite-only` — Embedding vectors are stored per node and model in SQLite only; the Postgres path does not support them
- `reasons-lib-omits-three-modules` — `reasons_lib/` mirrors `reasons/` but omits `check_quotes.py`, `embeddings.py`, and `merkle.py`, while both console-script entry points resolve into `reasons/`
