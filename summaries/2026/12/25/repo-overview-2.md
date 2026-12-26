---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Repo Overview

# ftl-reasons — Repository Overview

**One-liner:** A Python implementation of Doyle's (1979) Truth Maintenance System — beliefs tracked as nodes in a dependency network with automatic retraction cascades, restoration, and dependency-directed backtracking — grown into a full belief-management platform for both humans (CLI) and AI agents (MCP/HTTP), grounded in source files.

---

## 1. Purpose

The project solves **belief revision under dependency**: when a premise is retracted, everything derived from it must go OUT; when it returns, dependents must be restored *without rederivation*; when a contradiction appears, the system must find and retract the *responsible premise*, not an arbitrary node. That's Doyle's TMS, faithfully implemented (`reasons/network.py`, `contradictions.py`).

But the module list shows ambition beyond the classic TMS. It's a **beliefs registry for real projects**: claims are pinned to source files (`--source "agents-python:src/graph.py"`), hashed, line-pinned, and quote-verified; they can be challenged and defended dialectically; the whole network can be compacted into a token budget for LLM context injection; and it's servable to AI agents over MCP so an agent's beliefs are auditable and revisable rather than frozen into a prompt.

## 2. Architecture

Layered, with a deliberately anemic core and rich edges:

1. **Persistence** — `storage.py` (SQLite default), `pg.py` (optional PostgreSQL backend), `metadata.py` (schema/migration info).
2. **Epistemic core** — `network.py` (propagation, cascades, restoration), `contradictions.py` (nogoods + backtracking), `derive.py` (derivation machinery — likely CP-justification solving; see `tests/test_derive_budget.py`).
3. **Source grounding** — `check_stale.py` (file/line hash drift, MOVED detection, `--git` reconciliation), `check_quotes.py` (verify `«…»` quotes exist in sources).
4. **Semantic retrieval** — `embeddings.py` (vectors via any OpenAI-compatible HTTP endpoint), `cluster.py` (sentence-transformers + sklearn), `compact.py` (token budgets).
5. **LLM-assisted maintenance** — `llm.py` plus consumers: `ask.py`, `review*.py`, `repair*.py`, `propose_update.py`, `verify.py`.
6. **Interchange** — `import_beliefs.py` (beliefs.md/nogoods.md), `import_agent.py`, `hf.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`.
7. **Interfaces & serving** — `cli.py`, `mcp_server.py`, `mcp_client.py`, `api.py`, `mind_service.py`, `pubsub.py`, `merkle.py`.

Three architectural decisions stand out:

- **Zero runtime dependencies** (`dependencies = []`). The TMS core is stdlib-only (`sqlite3`). Every heavy dependency sits behind an optional extra. `pip install ftl-reasons` works everywhere; features light up as extras are added.
- **One operation set, multiple front ends.** The same core operations surface as CLI subcommands, MCP tools, and (via `api.py`) HTTP. No per-interface logic duplication — `tests/test_mcp_server.py` and `tests/test_ask_mcp.py` pin the MCP surface to core behavior.
- **The `reasons/` vs `reasons_lib/` duplication.** Two packages ship in one distribution with near-identical module lists. `reasons_lib/` is `reasons/` minus exactly three modules: `check_quotes.py`, `embeddings.py`, `merkle.py`. Entry points bind only to `reasons.*`. This is either a facade pattern (`reasons` re-exports `reasons_lib` plus the three extras) or a maintained mirror for embedding in other systems. **Read both `__init__.py` files before touching anything** — this is the single most important thing to verify in this repo.

Note also that the repo is developed *with* AI agents in mind: `.claude/skills/reasons/SKILL.md` teaches Claude Code the CLI, `CLAUDE.md` carries repo instructions, and `reasons.db` at the root is a live database.

## 3. Key Components

| Area | Modules | Responsibility |
|---|---|---|
| TMS engine | `network.py`, `contradictions.py`, `derive.py` | IN/OUT propagation, retraction cascades, restoration, nogoods, backtracking |
| Storage | `storage.py`, `pg.py`, `metadata.py` | SQLite default; PG backend behind a dispatch (`tests/test_pg_dispatch.py`) |
| CLI | `cli.py` | ~30 subcommands; the composition root |
| Grounding | `check_stale.py`, `check_quotes.py`, `verify.py` | Hash/line/quote verification against source files; CI-friendly exit codes |
| Retrieval | `embeddings.py`, `cluster.py`, `compact.py` | Semantic search vectors, clustering, token-budgeted summaries |
| LLM ops | `llm.py`, `ask.py`, `review*.py`, `repair*.py`, `propose_update.py` | LLM-assisted review, repair, and Q&A over the belief graph |
| Interchange | `import_beliefs.py`, `import_agent.py`, `hf.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py` | beliefs.md round-trip, agent transcripts, HF datasets, wiki/card output |
| Serving/sync | `mcp_server.py`, `mcp_client.py`, `api.py`, `mind_service.py`, `pubsub.py`, `merkle.py` | MCP tools, HTTP API, long-running service, change broadcast, Merkle-tree comparison for replica sync |

## 4. Data Flow

1. **Ingest** — `reasons add`, `import-beliefs` (auto-detects `nogoods.md`), `import_agent`, or HF import → `storage.py` writes nodes, justifications, nogoods to `reasons.db`.
2. **Ground** — nodes reference sources; `hash-sources` backfills file hashes; `pin-lines` stores per-line text hashes; `check_stale` later detects drift (line-pinned nodes go stale only if *those lines* changed; text found elsewhere is MOVED).
3. **Propagate** — `network.py` computes IN/OUT. `retract`/`assert` trigger transitive cascades; `nogood` triggers backtracking to a responsible premise; `log` records the audit trail.
4. **Verify** — `check_stale` / `check_quotes` compare stored state against current files; `check_quotes` exits 1 on a missing quote, so it can gate CI.
5. **Retrieve/expose** — `status`/`explain`/`trace` for humans; `embed` + `similar` for semantic search; `compact` for LLM context; `export`/`export-markdown`/`export_card`/`build_wiki` for interchange; MCP/HTTP for agents.
6. **Sync** — `merkle.py` (tree comparison), `pubsub.py` (change broadcast), and `mind_service.py`/`tests/test_sync_agent.py` suggest multi-replica reconciliation.

Access tags run through this: OUT nodes are hidden from `search`/`lookup` by default, and `--visible-to` limits what text leaves the machine via embedding endpoints.

## 5. Dependencies

The core installs with **nothing**. Everything else is opt-in via extras:

| Extra | Provides |
|---|---|
| `pg` | `psycopg[binary]` — PostgreSQL backend (`pg.py`) |
| `cluster` | `sentence-transformers` + `scikit-learn` — semantic clustering |
| `mcp` | `mcp>=1.0` — MCP server/client |
| `api` / `vertex` / `langfuse` / `openai` / `llm` | LangChain-based LLM providers + observability; `llm` bundles anthropic+vertex+langfuse |
| `test` / `test-pg` | pytest, pytest-cov, pyyaml |

Notably, `embeddings.py` needs **no** SDK — it speaks plain HTTP to any OpenAI-compatible `/v1/embeddings` endpoint (e.g., local llama.cpp), preserving the zero-dep promise and explaining why the README warns about llama.cpp batch/concurrency nondeterminism (hence one-text-per-request by default and the `--batch-size` consistency check).

## 6. Entry Points

- **`reasons`** → `reasons.cli:main` — the primary CLI (`reasons init`, `add`, `retract`, `assert`, `nogood`, `explain`, `trace`, `check-stale`, …).
- **`reasons-mcp`** → `reasons.mcp_server:main` — exposes the belief base as MCP tools for AI agents.
- `uvx ftl-reasons <cmd>` for install-free use; `uv run --extra test pytest tests/` for the ~70-file / 2,149-test suite; `.github/workflows/tests.yml` runs it in CI.

## 7. Configuration

- **Database**: `reasons.db` in the working directory (created by `reasons init`); PG backend via the `pg` extra.
- **Environment**: `REASONS_EMBED_URL`, `REASONS_EMBED_MODEL` (embedding endpoint + model name; vectors are keyed per model, and dimension changes under the same name are an error).
- **Feature gating**: installed extras act as feature flags — MCP serving, PG storage, clustering, and LLM features each require their extra.
- **CLI flags**: per-command (`--budget`, `--top`, `--show-out`, `--visible-to`, `--git`, `--strict`, `--format json`, …).
- **Visibility policy**: access tags + OUT-hiding control what appears in outputs and what gets sent to external endpoints.

## 8. Module Boundaries

Rules that are evident or strongly implied:

- Entry points bind **only** to `reasons.*`; `reasons_lib` is never referenced by `pyproject` scripts.
- The epistemic core (`network.py`, `storage.py`, `metadata.py`, `contradictions.py`) must remain stdlib-only — enforced by `dependencies = []`.
- Modules needing heavy libraries (`pg.py`, `cluster.py`, `mcp_*.py`, `llm.py` consumers) must import them lazily/optionally so the base install never breaks.
- `embeddings.py` deliberately avoids SDKs — HTTP only.
- Front ends (`cli.py`, `mcp_server.py`, `api.py`) are thin surfaces over shared operations; they don't reimplement semantics.
- Test discipline: every module gets a `test_<module>.py` plus behavioral suites (`test_backtracking.py`, `test_dialectical.py`, `test_roundtrip.py`, …).
- The `reasons/`↔`reasons_lib/` relationship implies a sync rule (re-export or copy discipline) — check `CHANGELOG.md` and the `__init__.py` files; I couldn't determine the direction from the tree alone.

## 9. Extension Points

- **New CLI subcommand** → add to `cli.py`, mirror as an MCP tool in `mcp_server.py`, add a test.
- **New storage backend** → implement the interface `storage.py` dispatches to; `pg.py` + `tests/test_pg_dispatch.py` are the reference contract.
- **New LLM provider** → `llm.py` plus a `pyproject.toml` extra (follow the `api`/`vertex` pattern).
- **New import/export format** → follow `import_beliefs.py`/`export_markdown.py` and add a round-trip test (`tests/test_roundtrip.py` is the template).
- **New verification check** → follow the `check_stale.py` pattern: machine-readable `--format json`, nonzero exit for CI.

## 10. Known Constraints

- **Concurrency**: default SQLite is single-writer, local-file; use the `pg` extra for server/concurrent deployments. Embedding vectors are stored **SQLite only**, even though other data can live in PG.
- **Privacy**: `embed` sends node text (including OUT and access-tagged nodes, by default) to the embedding endpoint — `--status IN` / `--visible-to` are the mitigations.
- **Embedding determinism**: multi-input or concurrent requests to some local servers silently corrupt similarity; the default one-per-request behavior and `--batch-size` verification exist for this reason.
- **Propagation cost**: truth maintenance is a network-wide recompute (there's a `propagate` command and a network cache per `tests/test_network_cache.py`); expect cost to scale with graph size.
- **Platform**: Python ≥3.10; source grounding assumes UTF-8 text files (binary/non-UTF-8 checked whole-file); `--git` reconciliation requires a git checkout.
- **Semantics caveats**: similarity scores are explicitly documented as hints, never grounds for merge/retract/justify — only justifications and nogoods change belief status.

---

## Topics to Explore

- [repo] `reasons-vs-reasons_lib` — Two near-identical packages ship in one distribution; determine which is the implementation and which is the facade/mirror by reading both `__init__.py` files and `CHANGELOG.md` — this governs where every change must land.
- [file] `reasons/network.py` — The TMS heart: propagation, retraction cascades, restoration without rederivation, and dependency-directed backtracking; everything else is scaffolding around it.
- [function] `reasons/cli.py:main` — The composition root dispatching ~30 subcommands; the fastest map of the system's full capability surface.
- [file] `reasons/pg.py` — Reference implementation of the alternate storage backend; read alongside `tests/test_pg_dispatch.py` to learn the storage interface contract you'd implement for a new backend.
- [general] `agent-serving-stack` — How `mcp_server.py`, `api.py`, `mind_service.py`, `pubsub.py`, and `merkle.py` combine to expose a belief base to AI agents and reconcile replicas — the least-documented, most speculative part of the architecture.

## Beliefs

- `core-has-zero-runtime-dependencies` — `pyproject.toml` declares `dependencies = []`; the TMS core runs on the Python stdlib alone, and every third-party library (psycopg, sentence-transformers, mcp, langchain-*, openai) is gated behind an optional extra.
- `reasons-lib-omits-three-modules` — `reasons_lib/` mirrors `reasons/` exactly except for `check_quotes.py`, `embeddings.py`, and `merkle.py`, which exist only in `reasons/`.
- `entry-points-bind-only-to-reasons` — Both console scripts resolve into the `reasons` package (`reasons.cli:main` and `reasons.mcp_server:main`); nothing in `pyproject.toml` binds to `reasons_lib`.
- `nogood-retraction-targets-responsible-premise` — Recording a nogood triggers dependency-directed backtracking that traces through the justification graph and retracts the responsible premise with minimal disruption, never an arbitrary node.
- `outlist-assertion-invalidates-justification` — A justification with an outlist is valid only while every outlist node is OUT, so asserting an outlist node automatically retracts the dependent node, and retracting that node restores it without rederivation.
