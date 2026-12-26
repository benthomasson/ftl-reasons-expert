---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Repo Overview

# Reasons — Repository Overview

## 1. Purpose

**Reasons** (`ftl-reasons`, v0.59.0) is a modern implementation of Doyle's 1979 Truth Maintenance System (TMS). It solves a problem that's become newly relevant in the LLM era: **keeping a body of beliefs consistent as their foundations change**.

Instead of storing beliefs as a flat list, Reasons stores them as a dependency network. Each belief is a node with a truth value (IN/OUT). Derived beliefs cite justifications — other nodes that must hold for them to hold. When you retract a premise, everything resting on it retracts automatically; when you restore it, dependents come back without rederivation. Contradictions are recorded as **nogoods**, and **dependency-directed backtracking** retracts the *responsible premise* rather than an arbitrary node.

Beyond the classic TMS core, the project adds:

- **Source fidelity** — beliefs cite source files (`--source`), with hash backfilling (`hash-sources`), line pinning (`pin-lines`), staleness detection (`check-stale`), and quote verification (`check-quotes`).
- **Non-monotonic reasoning** — outlists ("believe X unless Y") enable default reasoning.
- **Dialectical argumentation** — `challenge`/`defend` formalize attacks on and defenses of beliefs.
- **LLM integration** — Q&A over the network (`ask`), semantic search (`embed`/`similar`), clustering (`cluster`), token-budgeted summaries for context injection (`compact`), and an MCP server so AI agents can operate the system.

## 2. Architecture

The system is layered, with a deliberately dependency-free core:

```
┌─────────────────────────────────────────────────────────┐
│ Surfaces:   cli.py, mcp_server.py, api.py, mind_service │
├─────────────────────────────────────────────────────────┤
│ Content:    check_stale, check_quotes, import_beliefs,  │
│             export_markdown, build_wiki, compact,       │
│             cluster, embeddings, hf, llm, ask           │
├─────────────────────────────────────────────────────────┤
│ Domain:     network.py, derive.py, contradictions.py,   │
│             verify.py, repair*.py, review*.py, pubsub   │
├─────────────────────────────────────────────────────────┤
│ Storage:    storage.py (SQLite), pg.py (PostgreSQL)     │
└─────────────────────────────────────────────────────────┘
```

Two architectural decisions stand out:

**Zero-dependency core.** `dependencies = []` in `pyproject.toml`. The TMS engine and CLI run on the stdlib alone (`sqlite3` is built in). Every integration — PostgreSQL, LLM providers, MCP, embeddings — is an optional extra that gates its feature. This keeps the install surface minimal and makes the core testable in isolation.

**Twin packages.** The most unusual structural choice: `reasons/` and `reasons_lib/` are near-identical module sets. Every module in `reasons_lib/` has a counterpart in `reasons/`, which adds exactly three: `embeddings.py`, `merkle.py`, and `check_quotes.py`. Both ship together (`packages = ["reasons", "reasons_lib"]`), but only `reasons` provides console entry points. The naming and the presence of `mind_service.py` in both suggest `reasons_lib` is the importable library variant consumed by a host application (a "mind" service), while `reasons` is the full user-facing tool. **Verify this before adding modules** — a feature in the wrong package won't reach the other surface.

Other patterns: storage backend dispatch (SQLite vs. PostgreSQL, evidenced by `tests/test_pg_dispatch.py`), pub/sub for propagation events (`pubsub.py`, `tests/test_pubsub.py`), and Merkle hashing for content integrity/sync (`merkle.py`, `tests/test_merkle.py`).

## 3. Key Components

**Domain core:**
- `network.py` — the TMS engine: nodes, justifications (SL with inlist/outlist, CP), IN/OUT propagation, cascades, restoration. Everything else builds on this.
- `derive.py` — computes truth values; budgeted (see `tests/test_derive_budget.py`).
- `contradictions.py` — nogood detection and dependency-directed backtracking.
- `verify.py`, `repair.py`, `repair_premises.py` — justification verification and graph repair (dangling dependents, integrity; see `tests/test_dangling_dependents.py`, `tests/test_dependents_integrity.py`).
- `storage.py` / `pg.py` — SQLite persistence and PostgreSQL dispatch. Embeddings and metadata live in the same database.
- `metadata.py` — node metadata, including **access tags** (`--visible-to`; see `tests/test_access_tags.py`, `tests/test_hide_out.py`).

**Source fidelity pipeline:**
- `check_stale.py` — compares stored source hashes against current files; handles line-pinned nodes (stale only if the pinned lines' text changed; MOVED if text relocated), `--git` resolution against pinned commits.
- `check_quotes.py` — verifies `«…»` quotations in belief text exist in cited sources (only in `reasons/`, not `reasons_lib/`).

**AI/LLM layer** (all extra-gated):
- `llm.py`, `api.py` — LLM provider abstraction; the `api` extra installs `langchain-anthropic`, so `api.py` is presumably the Claude/Anthropic path behind `ask`.
- `ask.py` — Q&A grounded in the belief network; also exposed over MCP (`tests/test_ask_mcp.py`).
- `embeddings.py` — embedding computation against any OpenAI-compatible endpoint; vectors L2-normalized and stored per node+model with text hashes (reasons/-only).
- `cluster.py` — semantic clustering (`sentence-transformers` + `scikit-learn`).
- `propose_update.py`, `review.py`, `review_premises.py`, `review_justifications.py` — propose/review workflows, likely LLM-in-the-loop.

**Import/export:**
- `import_beliefs.py` — imports `beliefs.md` registries (auto-detects `nogoods.md`); `export_markdown.py` is the inverse, enabling round-trips (`tests/test_roundtrip.py`).
- `import_agent.py`, `hf.py` — import from agents and Hugging Face (`tests/test_sync_agent.py`, `tests/test_hf_default_org.py`).
- `export_card.py`, `build_wiki.py`, `compact.py` — output formats, including token-budgeted summaries for LLM context injection.

**Surfaces:**
- `cli.py` — ~30 subcommands; `mcp_server.py` — exposes operations as MCP tools for AI clients; `mcp_client.py` — MCP client side; `mind_service.py` — service embedding for a host application.

## 4. Data Flow

**Retract/assert cascade (the core loop):**
1. `reasons retract ID` → CLI parses → node loaded from storage.
2. Node marked OUT; `derive.py`/propagation walks dependents; any dependent whose every justification is now invalid goes OUT (cascade).
3. Pub/sub events fire (`pubsub.py`); results persisted; audit trail written (`reasons log`).
4. `reasons assert ID` reverses it — dependents recompute from existing justifications, **no rederivation**.

**Nogood flow:** `reasons nogood A B` → `contradictions.py` records the incompatible set → backtracking walks the justification graph backward → retracts the responsible *premise* with minimal disruption → dependents cascade.

**Source-fidelity loop:** `add ... --source repo:path` → `hash-sources` backfills file hashes → `pin-lines` records line ranges + text hashes → later, `check-stale` re-hashes files (or pinned lines, or `--git` commits) and reports FRESH/STALE/MOVED; `check-quotes` validates quoted text against sources.

**AI-assisted loop:** `embed` computes vectors for new/changed node texts → `similar` ranks by cosine similarity (reporting missing/stale vectors); `compact` produces token-budgeted summaries for context injection; `ask` answers questions over the network; `propose_update`/`review*` support agent-proposed edits with review.

**Visibility rule throughout:** OUT nodes and access-tagged nodes are hidden from `search`/`list`/`similar` unless flags like `--show-out`/`--visible-to` say otherwise.

## 5. Dependencies

None required. All optional, each gating a feature:

| Extra | Packages | Unlocks |
|---|---|---|
| `pg` / `test-pg` | `psycopg[binary]` | PostgreSQL backend (`pg.py`) |
| `mcp` | `mcp>=1.0` | `reasons-mcp` server |
| `llm` (or `api`/`vertex`/`openai`/`langfuse` individually) | langchain-anthropic, langchain-google-vertexai, langfuse, openai | LLM features (`llm.py`, `api.py`, `ask`) |
| `cluster` | sentence-transformers, scikit-learn | semantic clustering |
| `test` | pytest, pytest-cov, pyyaml | the 2,149-test suite |

Rationale: the TMS core is pure algorithm + `sqlite3`, so it ships with zero install friction; heavyweight integrations are opt-in. Semantic search via `embed`/`similar` deliberately needs **no** extra — it talks to any OpenAI-compatible HTTP endpoint directly.

## 6. Entry Points

Two console scripts (both in `reasons/`, not `reasons_lib/`):

- `reasons = "reasons.cli:main"` — the primary CLI (~30 subcommands: `init`, `add`, `retract`, `assert`, `status`, `explain`, `nogood`, `challenge`, `defend`, `check-stale`, `embed`, …).
- `reasons-mcp = "reasons.mcp_server:main"` — MCP server for AI-agent clients (requires the `mcp` extra).

Programmatically, `reasons_lib` is presumably the import surface for host applications via `mind_service.py`. `reasons init` creates the default SQLite database (`reasons.db` — note one is present at the repo root).

## 7. Configuration

- **Environment variables:** `REASONS_EMBED_URL` and `REASONS_EMBED_MODEL` point `embed`/`similar` at an OpenAI-compatible embeddings endpoint (e.g., local llama.cpp). LLM provider keys are presumably also environment-driven — check `llm.py`/`api.py`.
- **CLI flags:** most behavior is per-invocation (`--budget`, `--top`, `--show-out`, `--visible-to`, `--git`, `--format`).
- **Database selection:** SQLite by default; PostgreSQL via the `pg` extra (see `pg.py` for connection config).
- **Pytest:** `testpaths = ["tests"]`; `uv run --extra test pytest tests/ -v`.
- **Repo meta:** `CLAUDE.md` + `.claude/skills/reasons/SKILL.md` configure agentic development with Claude Code — the repo is set up for AI-assisted contribution.

## 8. Module Boundaries

Verifiable from configuration:
- Only `reasons/` exposes console entry points; `reasons_lib/` is import-only.
- Both packages ship in one distribution.

Strongly implied by structure and tests:
- `storage.py`/`pg.py` own all persistence; domain modules receive a store, they don't open databases.
- `cli.py` and `mcp_server.py` are thin surfaces — test files map roughly 1:1 to feature modules, and behavior tests (`tests/test_retract...` etc.) target domain semantics, not CLI plumbing.
- LLM provider specifics are quarantined in `llm.py`/`api.py` behind extras.
- `pubsub.py` decouples propagation events from consumers.

**The open question is the `reasons`/`reasons_lib` split.** Since shared modules are duplicated rather than imported across, changes likely must be applied to both — confirm the convention (maybe in `CLAUDE.md` or `CONTRIBUTING.md`) before your first cross-cutting change.

## 9. Extension Points

- **New CLI subcommand:** add to `reasons/cli.py` (and `reasons_lib/cli.py` if the lib surface needs it), with a `tests/test_*.py` following the existing 1:1 pattern.
- **New storage backend:** implement alongside `storage.py`/`pg.py` behind the dispatch tested in `tests/test_pg_dispatch.py`.
- **New export/import format:** follow the `export_markdown.py` / `import_beliefs.py` pair; round-trip tests (`tests/test_roundtrip.py`) show the expected contract.
- **New MCP tool:** extend `mcp_server.py`; see `tests/test_mcp_server.py`.
- **New LLM provider:** add to `llm.py` plus a pyproject extra (the `vertex`/`openai`/`langfuse` extras show the pattern).
- **Reacting to propagation:** subscribe via `pubsub.py` rather than hooking the engine.
- **New review workflow:** the `review*.py` / `propose_update.py` family is the template.

## 10. Known Constraints

- **Python ≥ 3.10**; core is stdlib-only — don't add required dependencies casually.
- **SQLite is the default and is single-writer.** This is fundamentally a single-user CLI tool; PostgreSQL exists for heavier use, but embedding vectors are **SQLite-only** (`similar` can't rank against PG-stored nodes).
- **Source checks need local files.** `check-stale --git` requires the pinned commit to be available; `check-quotes` needs the cited files on disk.
- **Embedding endpoint paranoia is deliberate:** `embed` sends one text per request by default because some llama.cpp builds silently corrupt batched/concurrent vectors; larger `--batch-size` verifies batch-vs-solo consistency first. A model that changes dimension under the same name is a hard error.
- **OUT-node hiding is a footfall for scripting:** `search`/`lookup`/`list` omit OUT nodes unless `--show-out`, and match counts go to **stderr** — pipe accordingly.
- **Similarity is advisory by design:** the README is explicit that scores never justify merging or retracting — only justifications and nogoods change belief status.
- **`reasons.db` lives in the repo root** — the default database is CWD-relative, so run `reasons` from your project directory.

---

## Topics to Explore

- [file] `reasons/network.py` — The TMS heart: node/justification model, IN/OUT propagation, cascade and restoration semantics that every other module builds on.
- [general] `reasons-vs-reasons-lib` — Why the repo ships two near-identical packages, what `reasons_lib/` omits (`embeddings.py`, `merkle.py`, `check_quotes.py`), and which package a new feature belongs in.
- [file] `reasons/mcp_server.py` — How belief-network operations are exposed as MCP tools for AI clients; pair with `reasons/mcp_client.py` and `tests/test_ask_mcp.py`.
- [file] `reasons/storage.py` — Persistence model and the SQLite/PostgreSQL dispatch (`reasons/pg.py`, `tests/test_pg_dispatch.py`); also where embeddings, metadata, and access tags live.
- [general] `source-fidelity-pipeline` — How `check_stale.py`, `check_quotes.py`, `hash-sources`, and `pin-lines` keep beliefs anchored to the exact files, lines, and quotes they cite.

## Beliefs

- `core-requires-zero-dependencies` — `pyproject.toml` declares `dependencies = []`, so the full TMS engine and CLI run on the Python stdlib alone (`sqlite3` included); every integration is an optional extra.
- `reasons-supersets-reasons-lib` — Every module in `reasons_lib/` has a counterpart in `reasons/`, which additionally ships `check_quotes.py`, `embeddings.py`, and `merkle.py`; both packages are distributed together but only `reasons` provides console entry points.
- `retract-causes-cascade` — Retracting a node marks every dependent whose justifications break as OUT, and re-asserting it restores those dependents without rederiving them.
- `nogood-causes-premise-retraction` — Recording a nogood triggers dependency-directed backtracking that retracts a responsible premise with minimal disruption, never an arbitrary node.
- `embeddings-are-sqlite-only` — Embedding vectors are stored exclusively in the SQLite database, so `reasons similar` cannot rank nodes persisted to PostgreSQL.
