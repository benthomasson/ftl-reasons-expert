---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Repo Overview

# ftl-reasons — Repository Overview

`ftl-reasons` (v0.59.0) is a Python implementation of Doyle's 1979 Truth Maintenance System: a belief network where every belief's truth value (IN/OUT) is derived from its justifications, and where retracting a foundation automatically cascades through everything built on top of it. It's a genuinely unusual codebase — a classic AI data structure wrapped in a modern CLI, an MCP server for AI agents, source-provenance checking, and LLM-assisted maintenance workflows.

---

## 1. Purpose

The core problem: **keeping a large set of interdependent beliefs consistent when the foundations change**. In a beliefs registry, wiki, or agent knowledge base, retracting one premise can invalidate dozens of downstream conclusions. Doing this by hand doesn't scale; doing it arbitrarily breaks the wrong things.

`reasons` solves this by making belief status *computed, not stored*:

- **Nodes** are beliefs, IN or OUT. Premises are IN by default; derived nodes are IN because a justification holds.
- **SL justifications** make a node IN when all inlist antecedents are IN *and* all outlist antecedents are OUT — the outlist gives non-monotonic, default reasoning ("believe X unless Y").
- **Retraction cascades and restoration** happen automatically, without rederivation.
- **Nogoods** record contradictions; dependency-directed backtracking retracts the *responsible premise* with minimal disruption, not an arbitrary node.
- **Challenge/defend** adds a dialectical layer — beliefs can be formally attacked and defended via defeater nodes.

On top of the TMS core, the project adds: source provenance (cite a file, pin lines, hash, verify quotes, detect staleness), semantic search via embeddings, token-budgeted summaries for LLM context injection, beliefs.md/JSON/HF interchange, and an MCP server so AI agents can query and manipulate the belief network. The presence of `CLAUDE.md` and `.claude/skills/reasons/SKILL.md` signals that AI-agent operation is a first-class use case, not an afterthought.

## 2. Architecture

The codebase is layered, bottom-up:

| Layer | Modules | Role |
|---|---|---|
| Persistence | `storage.py` (SQLite), `pg.py` (Postgres, optional) | Nodes, justifications, nogoods, metadata, embedding vectors, propagation log |
| Engine | `network.py`, `contradictions.py`, `verify.py`, `merkle.py`, `pubsub.py` | Propagation, cascade/restoration, backtracking, integrity, change events |
| Domain features | `check_stale.py`, `check_quotes.py`, `embeddings.py`, `cluster.py`, `compact.py`, `metadata.py`, `report_belief.py`, `report_gated.py` | Provenance checking, semantic search, summarization, gated reporting |
| Interchange | `import_beliefs.py`, `export_markdown.py`, `export_card.py`, `hf.py`, `import_agent.py`, `build_wiki.py` | beliefs.md round-trip, JSON, Hugging Face, agent cards, wiki generation |
| LLM workflows | `llm.py`, `ask.py`, `derive.py`, `review.py`, `review_premises.py`, `review_justifications.py`, `repair.py`, `repair_premises.py`, `propose_update.py` | An LLM-assisted research/maintenance loop over the belief graph |
| Surfaces | `cli.py`, `mcp_server.py`, `mcp_client.py`, `api.py`, `mind_service.py` | Human CLI, MCP tools for agents, programmatic/service interfaces |

**The defining architectural decision is `dependencies = []` in `pyproject.toml`.** The base install is pure stdlib (`sqlite3` included), which is what makes `uvx ftl-reasons` instant. Every heavyweight feature — Postgres, MCP, LangChain providers, sentence-transformers — is an optional extra. This forces lazy/guarded imports anywhere an optional library is used, and keeps the TMS engine itself free of LLM and infrastructure concerns.

**The most notable structural oddity is the two-package split.** `reasons/` and `reasons_lib/` mirror each other almost module-for-module (~32 shared names, including `cli.py` and `mcp_server.py` in both). Differences:

- Only `reasons/` has `check_quotes.py`, `embeddings.py`, `merkle.py`, and `pubsub.py`.
- Both entry points bind to `reasons.*`, so `reasons` is unambiguously the public package.

The most plausible reading (worth verifying — see Topics to Explore): `reasons_lib` is the embeddable core used by service-oriented consumers (`api.py`, `mind_service.py`), while `reasons` is the CLI-facing package that adds storage/tooling-specific features — embeddings are documented "SQLite only," and `check_quotes.py`/`merkle.py` are file-and-database-centric. The existence of `test_pg_dispatch.py` suggests a dispatch point where storage backends are selected.

## 3. Key Components

- **`reasons/network.py`** — the heart. Propagation engine: computes IN/OUT status, executes retraction cascades and restoration, and (per `test_network_cache.py`) maintains a dependency-graph cache. Nearly everything else is a client of this.
- **`reasons/storage.py` / `reasons/pg.py`** — persistence, with SQLite as default (`reasons.db` in the working directory — the file at the repo root is a local artifact) and Postgres behind the `pg` extra.
- **`reasons/cli.py`** — the command surface. Every README command (`add`, `retract`, `assert`, `explain`, `nogood`, `challenge`, `defend`, `trace`, `check-stale`, `embed`, `similar`, `compact`, …) dispatches through here.
- **`reasons/mcp_server.py` + `mcp_client.py`** — exposes the TMS as MCP tools for AI agents; the client plus `tests/test_ask_mcp.py` and `tests/test_mcp_server.py` define the round-trip contract.
- **`reasons/check_stale.py` / `check_quotes.py`** — provenance integrity: hash backfilling, line-pinned staleness detection (with STALE vs. MOVED distinction), and quote verification with an exit-code contract (1 on a missing quote).
- **`reasons/embeddings.py`** — semantic search vectors against any OpenAI-compatible endpoint, stored per (node, model, text-hash), with deliberate paranoia about nondeterministic local servers.
- **The LLM workflow family** (`derive.py`, `review*.py`, `repair*.py`, `propose_update.py`, `ask.py`, `llm.py`) — inferred from names and tests (`test_derive_budget.py`, `test_research.py`, `test_classify_defeaters.py`): an agentic loop that derives new beliefs from sources, reviews premises and justifications, repairs stale ones, and proposes updates — all subject to the TMS's consistency rules.
- **`reasons/mind_service.py`, `pubsub.py`, `merkle.py`, `import_agent.py`, `export_card.py`** — what looks like a sync/service story: a long-running "mind" holding a live belief state, change notification, Merkle-tree integrity for efficient diffing, and agent-card import/export.

## 4. Data Flow

**Ingestion:** CLI commands (`add`, `import-beliefs` with auto-detected `nogoods.md`), JSON re-import, Hugging Face (`hf.py`), agent cards (`import_agent.py`). Imported claims become nodes with justifications and source references.

**Storage:** everything lands in SQLite — nodes with IN/OUT status, justifications (inlist/outlist), nogoods, source hashes and line pins, metadata, embedding vectors keyed by text hash, and a propagation audit trail (`reasons log`).

**Propagation:** every mutation (retract, assert, challenge, defend, nogood) triggers recomputation. Retracting a premise cascades OUT to dependents whose justifications break; re-asserting restores them without rederivation. A nogood fires dependency-directed backtracking that traces through the justification graph to select the premise to retract.

**Consumption:** `status`/`explain`/`trace` for humans; `search`/`lookup` (keyword) and `similar` (cosine over embeddings) for retrieval; `compact` produces token-budgeted summaries for LLM context injection; `export`/`export-markdown`/`build_wiki.py`/`export_card.py` for interchange; MCP tools and gated reports (`report_gated.py`, with `--visible-to` access tags) for agents.

**Maintenance loop:** `hash-sources` → `check-stale` (line pins distinguish STALE from MOVED) → `check-quotes` → `repair_premises.py` / `propose_update.py` → re-derivation and review. This closes the loop between the belief graph and the source files it cites.

## 5. Dependencies

Runtime: **none**. This is deliberate and load-bearing. Extras:

| Extra | Packages | Why |
|---|---|---|
| `pg` / `test-pg` | `psycopg[binary]` | Postgres backend |
| `mcp` | `mcp>=1.0` | MCP server/client for agent integration |
| `cluster` | `sentence-transformers`, `scikit-learn` | Embedding-based clustering |
| `api`/`vertex`/`openai`/`langfuse`/`llm` | `langchain-anthropic`, `langchain-google-vertexai`, `openai`, `langfuse` | LLM providers and tracing for the workflow layer |
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Test suite (~2,149 tests across 70+ files) |

Notably, **semantic search needs no dependency at all** — `embeddings.py` speaks raw HTTP to any OpenAI-compatible `/v1/embeddings` endpoint (e.g., local llama.cpp), configured via `REASONS_EMBED_URL`/`REASONS_EMBED_MODEL`.

## 6. Entry Points

Two console scripts, defined in `pyproject.toml`:

- `reasons` → `reasons.cli:main` — the full CLI
- `reasons-mcp` → `reasons.mcp_server:main` — the MCP server for AI agents

Runnable via `pip install`, `uv tool install`, or dependency-free via `uvx ftl-reasons`. `api.py` and `mind_service.py` appear to be programmatic/service entry points (inferred from names and tests), not console scripts.

## 7. Configuration

- **Feature surface:** chosen at install time via extras — a deployment without `mcp` or `llm` simply lacks those capabilities.
- **Environment variables:** `REASONS_EMBED_URL`, `REASONS_EMBED_MODEL` (documented); likely others for PG/LLM providers (verify in `pg.py`/`llm.py`).
- **CLI flags:** per-command options (`--budget`, `--top`, `--visible-to`, `--status IN`, `--git`, `--upgrade-hashes`, `--format json`, `--show-out`), including access-tag-based visibility controls.
- **Database location:** defaults to `reasons.db` in the current directory (`reasons init` creates it) — i.e., configuration is per-project/per-working-directory.
- **Test config:** `testpaths = ["tests"]` in `pyproject.toml`; CI in `.github/workflows/tests.yml`.

## 8. Module Boundaries

Rules that hold by construction or strong implication:

1. **Core modules are stdlib-only.** Because `dependencies = []`, `cli.py`, `network.py`, `storage.py`, and the import/export modules cannot import `psycopg`, `mcp`, `langchain`, or `sentence-transformers` at module level. Optional libraries must be imported lazily inside the feature modules that own them.
2. **Dependency direction flows downward:** surfaces (`cli.py`, `mcp_server.py`, `api.py`) → features → engine (`network.py`) → storage. The engine must never depend on the LLM layer, or the zero-dependency install breaks.
3. **`reasons` is the public interface** (entry points bind to it); `reasons_lib` is either the implementation core `reasons` delegates to, or a parallel embeddable library. The import direction between them is the single biggest thing to verify in the source.
4. **Tests exercise behavior through the public surface** — test names map to commands and features (`test_check_stale_pinned_lines.py`, `test_defeat_with_scope.py`), including regression tests tied to specific issues (`test_check_stale_issue25.py`).

## 9. Extension Points

- **New CLI subcommand:** add a handler in `reasons/cli.py` plus a `tests/test_<command>.py` — the established pattern.
- **New interchange format:** pair an `import_*.py` with an `export_*.py` (see `test_roundtrip.py` for the contract).
- **New integrity check:** follow `check_stale.py`/`check_quotes.py` — command + machine-readable `--format json` + exit-code contract.
- **New agent capability:** expose it as an MCP tool in `reasons/mcp_server.py`.
- **New storage backend:** extend the dispatch exercised by `test_pg_dispatch.py`.
- **New LLM provider:** add an extra in `pyproject.toml` and wire it in `llm.py`.
- **New report/gating behavior:** `report_*.py` family, respecting access tags (`--visible-to`).
- **Agent workflows:** `.claude/skills/reasons/SKILL.md` defines the Claude-facing skill.

## 10. Known Constraints

- **Local-first provenance:** `check-stale`, `check-quotes`, and `pin-lines` assume source files exist on local disk; `--git` requires a git checkout. This doesn't translate to a hosted, source-less deployment.
- **SQLite is the only full-featured backend:** embeddings are documented "SQLite only," so Postgres deployments lack semantic search. SQLite also implies single-writer concurrency; `pubsub.py` exists for change notification, but don't expect multi-process write contention to be safe.
- **Embedding-server distrust is deliberate:** the README documents local servers silently returning altered vectors for batched/concurrent requests, so `embed` sends one text per request by default and `--batch-size`/`--check` verify consistency before trusting batching.
- **Similarity scores are advisory only:** the README explicitly states they are never grounds for merging, retracting, or justifying a belief — a governance constraint, not just documentation.
- **Per-directory database:** no client/server in the base install; multi-project use means running per project. The service story (`mind_service.py`) is opt-in.
- **Platform:** Python ≥ 3.10, MIT-licensed, actively maintained (v0.59.0, `CHANGELOG.md`).

---

## Topics to Explore

- [general] `reasons-vs-reasons-lib-split` — The two packages mirror ~32 module names, but only `reasons/` has `check_quotes.py`, `embeddings.py`, `merkle.py`, and `pubsub.py`, and only `reasons/` is bound to entry points. Read the imports at the top of `reasons/cli.py` or `reasons/storage.py` to settle which package is the implementation and which is the facade.
- [file] `reasons/network.py` — The propagation engine: how IN/OUT is computed for SL/CP justifications, how cascade and restoration avoid rederivation, and where the cache tested by `test_network_cache.py` lives.
- [function] `reasons/cli.py:main` — The dispatch table for every README command; the fastest map from user surface to engine internals.
- [file] `reasons/mcp_server.py` — How the TMS is exposed as MCP tools for agents; compare with `mcp_client.py` and `tests/test_ask_mcp.py` to see the round-trip contract.
- [general] `backtracking-selection-policy` — How a nogood chooses which premise to retract "with minimal disruption" — the algorithmic heart of Doyle's dependency-directed backtracking, likely spread across `contradictions.py` and the `nogood` command path.

## Beliefs

- `base-install-has-zero-runtime-dependencies` — `pyproject.toml` declares `dependencies = []`; the core runs on the Python stdlib (including `sqlite3`), and every heavyweight capability is gated behind an optional extra.
- `console-entry-points-are-reasons-and-reasons-mcp` — The only two console scripts are `reasons` → `reasons.cli:main` and `reasons-mcp` → `reasons.mcp_server:main`.
- `reasons-has-four-modules-absent-from-reasons-lib` — `check_quotes.py`, `embeddings.py`, `merkle.py`, and `pubsub.py` exist in `reasons/` but have no counterpart in `reasons_lib/`.
- `sl-justification-requires-inlist-in-and-outlist-out` — An SL justification is valid only when every inlist node is IN and every outlist node is OUT; a node is IN if any of its justifications is valid.
- `nogood-detection-retracts-a-responsible-premise` — Recording a nogood triggers dependency-directed backtracking that retracts the premise responsible for the contradiction, not an arbitrary node in the set.
