---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Repo Overview

# Reasons (`ftl-reasons`) — Engineering Overview

**TL;DR:** A zero-dependency Python implementation of Doyle's 1979 Truth Maintenance System (TMS). You record beliefs as nodes in a dependency graph, justify derived beliefs with support lists, and the engine keeps everything consistent: retract a premise and dependents cascade OUT; restore it and they come back IN without rederivation; record a contradiction and it backtracks to the *responsible premise*. It's CLI-first, SQLite-backed, and explicitly designed to be operated by both humans and AI agents (MCP server, token-budgeted summaries, source-file verification).

---

## 1. Purpose

The project solves **epistemic bookkeeping for interdependent claims**. When you maintain dozens of conclusions that rest on premises that rest on source-code observations, three problems arise:

1. **Consistency**: If a foundation falls, everything built on it should fall too — automatically.
2. **Restoration**: If the foundation returns, dependents should return *without re-deriving them*.
3. **Blame assignment**: When two beliefs contradict, you need to find the *responsible premise*, not an arbitrary node — Doyle's dependency-directed backtracking.

Reasons implements this as a belief network where nodes are IN/OUT, justifications are support lists (SL: node is IN iff all antecedents IN) with **outlists** for non-monotonic defaults ("believe X unless Y"), **nogoods** record contradictions, and a challenge/defend dialectic (implemented as defeaters — see `test_defeat_justification.py`, `test_dialectical.py`) lets beliefs be formally contested.

A distinctive design goal: the registry is meant to be **verifiable against reality**. Nodes carry `--source` references to actual files, `pin-lines` anchors them to specific lines with content hashes, `check-stale` detects drift, and `check-quotes` verifies that quoted text («…») actually exists in the source. This makes it a trust-but-verify layer for agent- or human-generated claims.

## 2. Architecture

Layered, with a hard zero-dependency core:

```
Interfaces:        cli.py, api.py, mcp_server.py, mcp_client.py, mind_service.py, ask.py
Enrichment / IO:   import_beliefs.py, import_agent.py, hf.py, export_*.py, build_wiki.py,
                   compact.py, cluster.py, embeddings.py, llm.py
Source integrity:  metadata.py, check_stale.py, check_quotes.py, merkle.py
Domain engine:     network.py, derive.py, verify.py, contradictions.py, propose_update.py,
                   repair.py, repair_premises.py, review*.py, report*.py
Persistence:       storage.py (SQLite), pg.py (PostgreSQL dispatch), pubsub.py (events)
```

**The most unusual architectural feature is the dual package.** `reasons/` and `reasons_lib/` contain nearly identical module trees. Differences:

- `reasons/` is the canonical package and the sole target of both console scripts (per `pyproject.toml` entry points).
- `reasons_lib/` mirrors it **minus exactly three modules**: `check_quotes.py`, `embeddings.py`, and `merkle.py`.

The rationale isn't documented in the material provided, but `tests/test_sync_agent.py` strongly suggests tooling keeps the trees synchronized, and `import_agent.py` hints at an agent-embedding use case (perhaps a self-contained copy for shipping inside another agent's context, consistent with the `.claude/skills/reasons/SKILL.md` skill file and `CLAUDE.md` in the repo root — this is a Claude Code-assisted codebase). **Treat "a change to a shared module must land in both trees" as a working constraint until confirmed otherwise.**

Other notable decisions:

- **`dependencies = []`** — the core engine runs on the stdlib (`sqlite3`). Every heavy capability is an optional extra. This keeps `uvx ftl-reasons` install-free and minimizes the audit surface for a tool whose whole point is trust.
- **Storage is pluggable via dispatch, not inheritance** — `test_pg_dispatch.py` implies a dispatch mechanism selects SQLite vs. PostgreSQL at runtime rather than a class hierarchy.
- **Event-driven side effects** — `pubsub.py` publishes propagation events; the `log` command's audit trail is the durable record.

## 3. Key Components

| Module | Responsibility |
|---|---|
| `reasons/derive.py` | The heart: propagates IN/OUT through justification graphs; handles cascades, restoration, and budgeted derivation (`test_derive_budget.py`) |
| `reasons/contradictions.py` + `propose_update.py` | Nogood detection and dependency-directed backtracking to the responsible premise |
| `reasons/network.py` | The dependency-graph model with caching (`test_network_cache.py`), dependents integrity checks |
| `reasons/storage.py` / `pg.py` | SQLite persistence and round-tripping; Postgres backend behind the `pg` extra |
| `reasons/metadata.py` | Sources, hashes, line pins, access tags on nodes |
| `reasons/check_stale.py` | Re-hashes source files; line-pinned nodes go stale only if *those lines* changed; MOVED detection; `--git` mode validates against the pinned commit |
| `reasons/check_quotes.py` | Verifies quotations in belief text exist in source files (reasons-only) |
| `reasons/embeddings.py` | Semantic embeddings against any OpenAI-compatible endpoint; L2-normalized, stored per node+model with text hash (reasons-only) |
| `reasons/mcp_server.py` / `mcp_client.py` | Model Context Protocol server (`reasons-mcp`) and client — the agent-facing surface |
| `reasons/compact.py` | Token-budgeted summary for LLM context injection |
| `reasons/cli.py` | ~25 subcommands; the primary human interface |
| `reasons/ask.py` + `llm.py` | LLM-backed Q&A over the belief base (Anthropic/Vertex/OpenAI/Langfuse behind extras) |
| `reasons/merkle.py` | Merkle-tree hashing, likely fingerprinting belief-network state for sync/integrity verification (reasons-only) |
| `reasons/hf.py` | Hugging Face integration for importing belief registries (`test_import_hf.py`, `test_hf_default_org.py`) |
| `reasons/import_beliefs.py` / `export_markdown.py` | Round-trip with a plain-text `beliefs.md` + `nogoods.md` format — the interchange format with other systems |

## 4. Data Flow

**Write path (the core loop):**
`reasons add` → node + justification persisted via `storage.py` → `derive.py` recomputes closure → `pubsub.py` emits events → `log` records the audit trail.

**Contradiction path:**
`reasons nogood A B` → `contradictions.py` records the nogood → `propose_update.py` traces backward through justifications → retracts the responsible *premise* → cascade.

**Source-integrity path (write-time):**
`add --source` → `hash-sources` / `pin-lines ID START END` store file/line hashes in `metadata.py`. Later, `check-stale` re-hashes and classifies fresh/STALE/MOVED; `check-quotes` validates inline quotations.

**Import path:**
`beliefs.md`/`nogoods.md` → `import_beliefs.py` → nodes with statuses and nogoods → propagation works immediately on the imported graph. Also JSON (`test_import_json.py`), agent exports (`import_agent.py`), Hugging Face (`hf.py`).

**Embedding path:**
`reasons embed` → node text → external OpenAI-compatible endpoint (one text per request by default — see §10) → L2-normalized vector + text hash stored in SQLite → `reasons similar QUERY` ranks by cosine.

**Consumption path:**
`status`, `explain` (why is this node IN/OUT?), `trace` (which premises does this rest on?), `search`/`lookup`/`similar`, `compact`, and exports (`export` JSON, `export-markdown`, `build_wiki.py`, `export_card.py`).

## 5. Dependencies

The base install has **zero runtime dependencies** — a deliberate choice. Everything else is opt-in:

| Extra | Packages | Why |
|---|---|---|
| `pg` | psycopg ≥3.1 | PostgreSQL backend |
| `cluster` | sentence-transformers, scikit-learn | `cluster.py` — semantic grouping of beliefs |
| `mcp` | mcp ≥1.0 | MCP server for agent tool use |
| `api` / `vertex` / `openai` / `langfuse` / `llm` | langchain-anthropic, langchain-google-vertexai, openai, langfuse | LLM providers for `ask.py`/`llm.py` |
| `test` / `test-pg` | pytest, pytest-cov, pyyaml (+psycopg) | 2,149 tests across ~69 test files |

Note that **semantic search needs no dependency at all** — `embeddings.py` talks raw HTTP to any `/v1/embeddings` endpoint.

## 6. Entry Points

Two console scripts (both resolving into `reasons`, never `reasons_lib`):

- `reasons` → `reasons.cli:main` — the human CLI (`reasons init`, `add`, `retract`, `nogood`, `explain`, …)
- `reasons-mcp` → `reasons.mcp_server:main` — MCP server so AI agents operate the belief network as tools

Programmatically, `reasons.api` is the library surface (per `test_api.py`). Installable via pip, `uv tool install`, or run ad-hoc via `uvx ftl-reasons`.

## 7. Configuration

- **Packaging extras** (§5) — capability selection at install time.
- **Environment variables**: `REASONS_EMBED_URL`, `REASONS_EMBED_MODEL` point at the embedding endpoint (e.g., a local llama.cpp server).
- **CLI flags** carry most runtime configuration: `--budget` (compact), `--top`/`--format` (similar), `--batch-size`/`--check` (embed), `--status IN`/`--visible-to TAG` (privacy scoping for embed), `--git`/`--upgrade-hashes` (check-stale).
- **Database location**: `reasons.db` (SQLite) in the working directory — note one is committed at the repo root, i.e., a live registry is kept in version control (dogfooding).
- **pytest**: `testpaths = ["tests"]`; CI in `.github/workflows/tests.yml`.
- **Agent-assistant config**: `CLAUDE.md` and `.claude/skills/reasons/SKILL.md` configure Claude Code for this repo.

## 8. Module Boundaries

1. **Zero-dep invariant**: core modules (`storage`, `derive`, `network`, `verify`, `contradictions`) must import cleanly with no third-party packages. Optional-import discipline lives in the feature modules (`pg.py`, `cluster.py`, `mcp_server.py`, `llm.py`).
2. **Interfaces compose, engines don't import interfaces**: `cli.py`/`api.py`/`mcp_server.py` wire commands to engine calls; the engine never reaches back up.
3. **Persistence behind storage**: engine code talks to `storage.py`'s interface; `pg.py` is an alternate backend selected via dispatch, not a parallel code path in every module.
4. **The reasons/reasons_lib sync rule**: mirrored modules exist in both trees and must stay aligned (enforced/tested by `test_sync_agent.py`); `check_quotes`, `embeddings`, and `merkle` are `reasons`-only.

## 9. Extension Points

- **New CLI subcommand**: implement a focused module (the `report_*.py` / `review_*.py` / `export_*.py` pattern — one concern per file) and wire it into `cli.py`.
- **New import/export format**: mirror `import_beliefs.py` ↔ `export_markdown.py`; the round-trip tests (`test_roundtrip.py`, `test_import_json.py`) show the expected contract.
- **New agent surface**: add tools to `mcp_server.py`; consume via `mcp_client.py`.
- **New storage backend**: follow the dispatch pattern exercised by `test_pg_dispatch.py`.
- **New LLM provider**: `llm.py` plus a pyproject extra (the `api`/`vertex`/`openai` extras are the template).
- **New embedding backend**: anything OpenAI-compatible works already via `REASONS_EMBED_URL`.

## 10. Known Constraints

- **Python ≥ 3.10**; setuptools build.
- **Embeddings are SQLite-only** — vectors are stored in the SQLite database per node and model; there is no Postgres vector path.
- **Single-writer CLI model**: the core is a local, file-backed tool; there's no concurrent multi-user server in the core (MCP server is the network surface).
- **Embedding privacy**: `embed` sends node text (including OUT and access-tagged nodes) to the endpoint by default; `--status IN` and `--visible-to` are the mitigations.
- **Embedding trust**: local servers have produced silently altered vectors for batched/concurrent requests, so `embed` sends one text per request by default and `--batch-size`/`--check` verify batch-invariance before trusting it. A model that changes dimension under the same name is an error.
- **Similarity is advisory**: the README is explicit that cosine scores are hints for a reader, never grounds for merge/retract/justify — only justifications and nogoods change belief status.
- **Test matrix**: plain tests need only the `test` extra; Postgres tests need `test-pg`.

---

## Topics to Explore

- [file] `reasons/derive.py` — The propagation engine: how IN/OUT closure is computed, how retraction cascades and restoration-without-rederivation are implemented, and what the derivation budget (test_derive_budget.py) guards against
- [file] `reasons/propose_update.py` — Dependency-directed backtracking: how a nogood is traced backward through the justification graph to pick the responsible premise instead of an arbitrary node
- [file] `reasons/check_stale.py` — The source-integrity machinery: line-pin hashing, MOVED vs STALE classification, and the `--git` mode that validates against the pinned commit
- [general] `reasons-lib-sync` — How `reasons_lib/` is kept aligned with `reasons/` (see `tests/test_sync_agent.py` and `reasons/import_agent.py`) and why a near-duplicate package ships at all
- [function] `reasons/mcp_server.py:main` — The agent-facing surface: which TMS operations are exposed as MCP tools and how agents drive belief changes

## Beliefs

- `core-has-zero-runtime-dependencies` — The base install declares `dependencies = []`; the TMS engine runs entirely on the Python stdlib (SQLite via `sqlite3`), with every heavier feature gated behind optional extras.
- `pg-extra-enables-postgres-storage` — The PostgreSQL backend requires installing the `pg` extra (psycopg ≥3.1); SQLite `reasons.db` is the default and only dependency-free storage.
- `reasons-lib-omits-check-quotes-embeddings-merkle` — `reasons_lib/` mirrors `reasons/` module-for-module except that `check_quotes.py`, `embeddings.py`, and `merkle.py` exist only in `reasons/`.
- `console-scripts-target-reasons-not-reasons-lib` — Both entry points (`reasons` → `reasons.cli:main` and `reasons-mcp` → `reasons.mcp_server:main`) resolve into the `reasons` package; nothing in `pyproject.toml` references `reasons_lib`.
- `outlist-implements-non-monotonic-justifications` — An SL justification is valid iff all inlist nodes are IN *and* all outlist nodes are OUT, which is what makes "believe X unless Y" defaults and the challenge/defend dialectic work.
