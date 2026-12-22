---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Repo Overview

# Reasons (`ftl-reasons` v0.59.0) — Repository Overview

## 1. Purpose

Reasons is a working implementation of Doyle's (1979) **Truth Maintenance System** (TMS): a belief base that knows *why* each belief is held. The problem it solves: in any system of dependent beliefs (code analyses, research conclusions, agent memory), retracting a foundational fact should automatically invalidate everything derived from it — and restoring that fact should restore its dependents. Doing this by hand is error-prone, and a plain dependency graph can't resolve contradictions.

Concretely, the tool:

- Stores beliefs as **nodes** with IN/OUT status — either **premises** (believed by default) or **derived** nodes justified by other nodes.
- Supports **SL justifications** (valid when in-list nodes are IN *and* out-list nodes are OUT — non-monotonic defaults via `--unless`) and **CP justifications** (assumptions must be consistent).
- Propagates **retraction cascades** and **restoration without rederivation** when nodes flip.
- Records **nogoods** (contradictions) and applies **dependency-directed backtracking** to retract the *responsible premise* with minimal disruption, not an arbitrary node.
- Ties beliefs to evidence: source files, pinned lines with hashes, verified quotations (`«…»`), and staleness checks against the working tree and git history.
- Adds a dialectical layer (`challenge`/`defend`) and an agent layer (MCP server, LLM-assisted review, embeddings for semantic search).

The README examples (LangGraph topology beliefs, importing `~/git/physics-pi-meta/beliefs.md`) reveal the intended use: a long-lived, auditable belief registry for technical and research work, maintained by humans *and* LLM agents.

## 2. Architecture

The system is layered with a frontend-agnostic core:

- **Frontends**: `reasons/cli.py` (human CLI), `reasons/mcp_server.py` (LLM agents via MCP), `reasons/api.py` and `reasons/mind_service.py` (programmatic/service interfaces). All drive the same engine.
- **Core engine**: `network.py` (the dependency graph and propagation), `derive.py` (status derivation, with budgets per `tests/test_derive_budget.py`), `contradictions.py` (nogoods), `verify.py`, `merkle.py` (content-integrity hashing), `repair.py`/`repair_premises.py`.
- **Persistence**: `storage.py` (SQLite via stdlib `sqlite3`) and `pg.py` (PostgreSQL via optional psycopg), apparently selected through a dispatch layer (`tests/test_pg_dispatch.py`).
- **Eventing**: `pubsub.py` for change notifications, likely consumed by `mind_service.py`.

**The most important structural observation**: `reasons/` and `reasons_lib/` contain near-identical module lists. `reasons/` alone has `check_quotes.py`, `embeddings.py`, and `merkle.py`; everything else exists in both. Those three are the repo's newest features (semantic embeddings, quote verification, integrity hashing), which suggests active development happens in one package while the other is a facade kept in sync — or a migration in progress. Confirm by reading the imports at the top of `reasons/cli.py` vs `reasons_lib/cli.py`; both packages ship in the same distribution (`[tool.setuptools] packages = ["reasons", "reasons_lib"]`).

**The second key decision**: the base install has **zero runtime dependencies**. The TMS core is pure stdlib; everything expensive (Postgres, LangChain, sentence-transformers, the MCP SDK) is an optional extra. This keeps `uvx ftl-reasons <command>` working anywhere Python ≥3.10 exists — a deliberate portability choice for a personal-infrastructure tool.

## 3. Key Components

| Subsystem | Modules | Responsibility |
|---|---|---|
| Core engine | `network.py`, `derive.py`, `contradictions.py`, `verify.py`, `merkle.py`, `repair.py`, `repair_premises.py` | Propagation, cascades, restoration, nogoods/backtracking, integrity |
| Persistence | `storage.py`, `pg.py` | SQLite (default, `reasons.db`) and PostgreSQL backends |
| Frontends | `cli.py`, `mcp_server.py`, `mcp_client.py`, `api.py`, `mind_service.py`, `pubsub.py` | CLI, MCP tool server/client, programmatic API, service integration |
| LLM / semantic | `llm.py`, `ask.py`, `embeddings.py`, `cluster.py` | Provider abstraction, Q&A over the network, embedding vectors, topic clustering |
| Acquisition & curation | `import_beliefs.py`, `import_agent.py`, `hf.py`, `propose_update.py`, `review.py`, `review_premises.py`, `review_justifications.py`, `report_belief.py`, `report_gated.py` | Import registries/agents/HF, propose-and-review update workflows, gated reporting |
| Source integrity | `check_stale.py`, `check_quotes.py` | Detect source-file drift (whole-file and pinned-line hashes, MOVED detection, `--git` mode), verify quotations against sources |
| Distribution | `export_markdown.py`, `export_card.py`, `build_wiki.py`, `compact.py` | Export as beliefs.md, cards, wikis; token-budgeted summaries for context injection |

Note that concepts like defeaters and dialectical challenge/defend (see `tests/test_defeat_justifications.py`, `tests/test_dialectical.py`, `tests/test_classify_defeaters.py`) have no dedicated module — that logic lives inside the core engine modules, most likely `network.py` and `review.py`.

## 4. Data Flow

**Command lifecycle** (the main path):

1. Input arrives via `reasons/cli.py` (argparse), `reasons/mcp_server.py` (MCP tool calls), or `api.py` — e.g., `add`, `retract`, `assert`, `nogood`, `challenge`, `defend`, `import-beliefs`.
2. The operation mutates the network in `network.py` and is persisted through `storage.py` (SQLite) or `pg.py` (Postgres).
3. Propagation recomputes IN/OUT statuses; the cascade/restoration results and an audit trail are written (`reasons log` reads it).
4. Outputs: `status`/`show`/`explain`/`trace` queries, JSON `export`, `export-markdown`, `build_wiki`, `report_belief` — with OUT nodes hidden by default and access tags (`--visible-to`) gating what leaves the store.

**Side flows:**

- **Embedding flow**: `embed` sends node text via plain HTTP `POST {url}/v1/embeddings` → vectors are L2-normalized, stored per node+model with a hash of the text they came from → `similar` ranks by cosine and flags stale/missing vectors.
- **Integrity flow**: `hash-sources` records source hashes → `check-stale` compares current file hashes (pinned-line hashes where pinned; whole-file otherwise), reporting STALE or MOVED; `check-quotes` greps `«…»` quotations in belief text against source files.
- **Agent flow**: `import_agent`/`sync_agent` and `propose_update` bring agent-produced claims in; `review*` modules (LLM-assisted, via `llm.py`) audit them; humans accept/reject, keeping the network authoritative.

## 5. Dependencies

The base install is empty (`dependencies = []`). Optional extras in `pyproject.toml`:

| Extra | Packages | Why |
|---|---|---|
| `pg` / `test-pg` | `psycopg[binary]` | PostgreSQL backend for multi-process/centralized use |
| `cluster` | `sentence-transformers`, `scikit-learn` | Semantic clustering / topic assignment |
| `mcp` | `mcp>=1.0` | MCP server so LLM agents can operate the network |
| `api` / `llm` / `vertex` / `openai` / `langfuse` | `langchain-anthropic`, `langchain-google-vertexai`, `langfuse`, `openai` | LLM providers and observability for ask/review/propose |
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Test suite |

Notably, `embeddings.py` deliberately avoids an SDK — it speaks the OpenAI embeddings HTTP protocol directly so a local llama.cpp server works with no dependencies. The README documents defensive workarounds for buggy local servers (one text per request by default; `--batch-size` verifies batch-vs-single vector equality first; dimension changes under the same model name are errors).

## 6. Entry Points

Two console scripts (from `pyproject.toml`):

- **`reasons`** → `reasons.cli:main` — the primary human interface; ~30 subcommands (`init`, `add`, `retract`, `assert`, `nogood`, `explain`, `trace`, `challenge`, `defend`, `check-stale`, `embed`, `similar`, `compact`, …).
- **`reasons-mcp`** → `reasons.mcp_server:main` — exposes the same operations as MCP tools for LLM agents (`tests/test_mcp_server.py`, `tests/test_ask_mcp.py`).

Run without installing via `uvx ftl-reasons`. Tests: `uv run --extra test pytest tests/ -v` (2,149 tests per README), exercised in CI by `.github/workflows/tests.yml`. The `.claude/skills/reasons/SKILL.md` file plus root `CLAUDE.md` show the repo is documented for AI-agent co-maintenance as well as humans.

## 7. Configuration

- **Packaging-time**: feature selection via extras (`pip install ftl-reasons[llm,pg]`).
- **Environment**: `REASONS_EMBED_URL` and `REASONS_EMBED_MODEL` for the embeddings endpoint; LLM provider keys presumably follow each provider's conventions (`langchain-anthropic` etc.).
- **CLI flags**: per-command behavior (`--show-out`, `--visible-to TAG,TAG`, `--budget N`, `--git`, `--upgrade-hashes`, `--strict`, `--top N`, `--force`).
- **Database**: `reasons.db` (SQLite in the working directory) is the default store, created by `reasons init`; Postgres is opt-in. The `reasons.db` sitting in the repo tree is local dev state.
- **Node-level configuration**: access tags, pinned lines, source references, and outlist members are all data, not config — they live in the store.

## 8. Module Boundaries

Inferred from structure and test names (confirm against imports):

- `storage.py`/`pg.py` are the only modules that touch the database; everything above them works through the storage interface (hence `tests/test_roundtrip.py`, `tests/test_storage.py`, `tests/test_pg_dispatch.py`).
- Frontends (`cli.py`, `mcp_server.py`, `api.py`) sit *above* the core; the core never imports a frontend.
- `llm.py` is the single import point for LangChain providers; `ask.py`, `review*.py`, and `propose_update.py` consume it. Provider-specific packages appear only behind extras.
- Optional-dependency modules degrade gracefully when their extra isn't installed — the CLI works with none of them.
- The `reasons/` ↔ `reasons_lib/` relationship is the one boundary that must be settled by reading code: whichever direction it runs, the rule will be something like "one package may import the other, never both ways."

## 9. Extension Points

- **New CLI commands**: add a subcommand in `cli.py` (plus its lib twin), implement in the core, add a test file in `tests/`.
- **New storage backend**: follow the `pg.py` dispatch pattern behind `storage.py`.
- **New LLM provider**: extend `llm.py` and add a pyproject extra (as `vertex`, `openai`, and `langfuse` extras demonstrate).
- **New importers/exporters**: follow `import_beliefs.py` (with its auto-detected `nogoods.md`) or `export_markdown.py` / `build_wiki.py`.
- **New MCP tools**: extend `mcp_server.py` — agents are a first-class client class.
- **New integrity checks**: follow `check_quotes.py`'s pattern (verify a claim property against sources, `--format json`, exit code semantics).
- **Event consumers**: subscribe via `pubsub.py` (as `mind_service.py` appears to).

## 10. Known Constraints

- **Local-first, single-writer**: the default is a SQLite file; concurrency is essentially single-process. Postgres exists for heavier deployments, but **embedding vectors are SQLite-only** (README states this explicitly) — a real limitation of the PG path.
- **Propagation is on-command**: statuses recompute when you run a mutating command or explicit `propagate`, not continuously.
- **Source integrity needs local files**: `check-stale` and `check-quotes` only work where the cited repositories are present on disk (with optional git-history mode).
- **Embedding privacy**: `embed` sends node text off-machine by default; `--status IN` and `--visible-to` exist specifically to limit that — access tags are the security boundary.
- **Local embedding servers are untrusted**: the one-request-at-a-time protocol and equality checks exist because real llama.cpp builds silently corrupted multi-input vectors.
- **Python ≥3.10**, stdlib core; the 2,149-test suite and CI gate everything through `.github/workflows/tests.yml`.

---

## Topics to Explore

- [general] `reasons-vs-reasons_lib-boundary` — Both packages ship near-identical module lists; determine which holds the implementation and which re-exports by reading the imports at the top of `reasons/cli.py` and `reasons_lib/cli.py`.
- [function] `reasons/cli.py:main` — The command dispatch table and the canonical inventory of every user-facing capability in the system.
- [general] `dependency-directed-backtracking` — How a recorded nogood becomes a minimal, targeted premise retraction; see `contradictions.py` with `tests/test_backtracking.py` and `tests/test_nogood_id.py`.
- [file] `reasons/check_stale.py` — The subtlest logic in the repo: pinned-line hashing, MOVED-vs-STALE distinction, `--git` and `--upgrade-hashes` modes.
- [file] `reasons/embeddings.py` — A defensive client protocol (single-text requests, batch equality checks, dimension-drift errors) designed around observed real-world server bugs.

## Beliefs

- `base-install-has-zero-dependencies` — The pyproject declares `dependencies = []`; the SQLite-backed core runs on the Python standard library alone, with Postgres, clustering, MCP, and LLM support as optional extras.
- `retraction-cascades-to-dependents` — Retracting a node cascades OUT to every dependent whose justifications it invalidates, and re-asserting the node restores those dependents automatically without rederiving them.
- `nogood-causes-directed-premise-retraction` — Recording a nogood triggers dependency-directed backtracking that retracts the responsible premise with minimal disruption, not an arbitrary node in the contradiction.
- `embeddings-require-sqlite` — Embedding vectors are stored per node and per model in SQLite only; the PostgreSQL backend does not persist them.
- `reasons-lib-omits-merkle-embeddings-check-quotes` — `reasons_lib/` mirrors `reasons/` module-for-module except that `merkle.py`, `embeddings.py`, and `check_quotes.py` exist only in `reasons/`.
