---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Repo Overview

# Reasons — Repository Overview

## 1. Purpose

**Reasons** (`ftl-reasons`, v0.59.0) is a working implementation of Doyle's 1979 Truth Maintenance System (TMS) for AI epistemology. It solves a specific problem: **when a belief you hold turns out to be wrong, everything that was derived from it should be retracted too — and when the belief is restored, those derivations should come back without re-deriving them.**

Concretely, it maintains a database of *beliefs* (nodes, IN or OUT) connected by *justifications* (an SL justification holds when its inlist antecedents are all IN and its outlist antecedents are all OUT). The system provides:

- **Retraction cascades** — retracting a premise propagates OUT to all dependents
- **Automatic restoration** — reasserting the premise brings dependents back
- **Nogoods + dependency-directed backtracking** — on contradiction, retract the *responsible premise*, not an arbitrary node
- **Non-monotonic defaults** — "believe X unless Y" via outlists
- **Dialectical argumentation** — `challenge`/`defend` as first-class operations
- **Source integrity** — beliefs are pinned to files, lines, and quotes; staleness is detected by hashing

The intended workflow is epistemic hygiene for humans *and* LLM agents: the MCP server, Claude skill (`.claude/skills/reasons/SKILL.md`), and token-budgeted `compact` command all point at agents as first-class operators of the belief network.

## 2. Architecture

The design is **layered with an aggressively thin core**:

1. **Domain engine** — `network.py` implements TMS semantics (propagation, cascades, restoration, nogoods). `contradictions.py` handles detection; backtracking logic lives with nogood handling.
2. **Persistence** — `storage.py` is the SQLite boundary; `pg.py` dispatches to PostgreSQL (psycopg 3) as an alternative backend — `tests/test_pg_dispatch.py` confirms a dispatch layer rather than parallel implementations.
3. **Acquisition & maintenance** — `import_beliefs.py` (beliefs.md registries), `hf.py` (Hugging Face import), and the LLM-assisted workflows: `derive.py`, `review*.py`, `repair*.py`, `propose_update.py`, `ask.py`.
4. **Evidence integrity** — `check_stale.py` (file/line hash comparison), `check_quotes.py` (quotation verification), `merkle.py` (content-addressed hashing).
5. **Retrieval** — lexical `search`/`lookup`, vector `embeddings.py` + `similar`, and `cluster.py` (sentence-transformers + sklearn, optional).
6. **Delivery surfaces** — `cli.py` (humans), `mcp_server.py`/`mcp_client.py` (LLM agents), `mind_service.py` + `pubsub.py` (event-driven service access), `export_markdown.py`/`export_card.py`/`build_wiki.py`/`compact.py` (context artifacts).

**The most unusual structural decision** is the dual package: `reasons/` and `reasons_lib/` share 33 identically-named modules. `reasons_lib` is exactly `reasons` minus `check_quotes.py`, `embeddings.py`, and `merkle.py`. The most plausible reading (worth verifying — see Topics to Explore): `reasons_lib` is the stable core library and `reasons/` is the public application layer that re-exports and extends it, with those three modules implemented wholly in `reasons/`. Both entry points resolve into `reasons/`, never `reasons_lib/`.

**Zero-dependency core** is a deliberate architectural stance: `dependencies = []` in `pyproject.toml`. The base package runs on stdlib only (sqlite3, urllib for embeddings against any OpenAI-compatible endpoint). Every heavyweight capability — Postgres, MCP, LangChain providers, Langfuse, clustering — is opt-in via extras. This is why `uvx ftl-reasons` works anywhere.

## 3. Key Components

| Module | Responsibility |
|---|---|
| `reasons/network.py` | The TMS engine: node states, justification validity, cascade/restoration |
| `reasons/storage.py` | SQLite schema and persistence; round-trip tested in `tests/test_roundtrip.py` |
| `reasons/pg.py` | Backend dispatch to PostgreSQL (the `pg` extra) |
| `reasons/cli.py` | Command surface — ~30 commands per the README |
| `reasons/mcp_server.py` | MCP tool server for LLM agents (separate `reasons-mcp` entry point) |
| `reasons/check_stale.py` | Staleness detection with line-level pinning, `--git` and `--upgrade-hashes` modes |
| `reasons/check_quotes.py` | Verifies `«…»` quotations exist in source files; exits 1 on miss |
| `reasons/embeddings.py` | Vector embedding against OpenAI-compatible endpoints; L2-normalized, stored per-model with text hashes |
| `reasons/import_beliefs.py` | beliefs.md/nogoods.md ingestion with deduplication |
| `reasons/derive.py`, `review*.py`, `repair*.py`, `propose_update.py` | LLM-driven belief lifecycle workflows (token-budgeted, per `test_derive_budget.py`) |
| `reasons/metadata.py` | Node metadata incl. access tags (`--visible-to`), which gate `embed`, `check-quotes`, and reports |
| `reasons/mind_service.py` + `reasons/pubsub.py` | Long-running service exposure with event distribution |
| `reasons/llm.py` / `reasons/api.py` | Provider abstraction; the `api` extra maps to `langchain-anthropic`, `llm` adds Vertex/Langfuse/OpenAI |
| `reasons/compact.py` | Token-budgeted summaries for context injection |

## 4. Data Flow

**Assertion lifecycle:** `reasons add ID "text" --sl a,b --unless y` → `cli.py` parses → `network.py` creates the node + justification → propagation evaluates validity (inlist all IN, outlist all OUT) → `storage.py` persists to `reasons.db` → `retract` flips a node OUT and cascades through dependents; `assert` reverses it. Every propagation is audit-logged (`reasons log`).

**Dialectical flow:** `challenge ID "reason"` creates a challenge node that defeats the target (target goes OUT, cascade follows). `defend TARGET CHALLENGE "reason"` creates a defeater-of-the-defeater, restoring the target. `tests/test_defeat_*` and `test_migrate_defeaters.py` cover this layer.

**Evidence integrity flow:** nodes carry `--source file:line` references. `hash-sources` records hashes; `pin-lines` pins line-level text hashes (stale only if *those lines* changed; MOVED if the text relocated). `check-stale` re-reads files and compares; `check-quotes` greps quoted spans against sources.

**Ingestion flow:** `import-beliefs FILE` parses a beliefs.md registry (auto-detecting nogoods.md), deduplicates, and rebuilds the dependency graph so cascades work immediately on imported content. `hf.py` does the same for Hugging Face sources.

**Semantic retrieval flow:** `embed` POSTs node text one-request-at-a-time to `REASONS_EMBED_URL`, L2-normalizes, stores vector + text-hash + model name; `similar` ranks by cosine and flags stale/missing vectors.

## 5. Dependencies

Notable for what's *absent*: the base install has **zero runtime dependencies** — a deliberate choice enabling `uvx`-style zero-install usage. Optional extras act as feature flags:

- `pg` → psycopg 3 (Postgres backend)
- `mcp` → MCP server/client
- `llm` / `api` / `vertex` / `langfuse` / `openai` → LangChain provider adapters and observability
- `cluster` → sentence-transformers + scikit-learn for embedding-based clustering

Embeddings deliberately need *no* dependency — plain HTTP against any OpenAI-compatible endpoint (e.g., local llama.cpp).

## 6. Entry Points

Two console scripts, both resolving into `reasons/`:

- `reasons` → `reasons.cli:main` — the human CLI
- `reasons-mcp` → `reasons.mcp_server:main` — MCP server for LLM agents

Plus `pytest tests/` via `uv run --extra test` (or `--extra test-pg` for Postgres-dispatch tests), exercised in `.github/workflows/tests.yml`. The committed `reasons.db` at the repo root suggests the tool is dogfooded on this very repository.

## 7. Configuration

- **Install-time feature gates** — extras in `pyproject.toml` decide which modules can actually run
- **Environment variables** — `REASONS_EMBED_URL`, `REASONS_EMBED_MODEL` (documented); provider API keys presumably follow the same pattern
- **Per-command flags** — e.g., `compact --budget N`, `embed --visible-to TAG`, `search --show-out`, `check-stale --git`
- **Database location** — `reasons init` creates `reasons.db` in the working directory (per-repo instances)
- **Agent configuration** — `.claude/skills/reasons/SKILL.md` and `CLAUDE.md` configure Claude Code as an operator

## 8. Module Boundaries

Inferred rules that hold consistently:

- **`reasons/` is the public surface** — both entry points live there; `reasons_lib/` exposes no scripts.
- **`storage.py` is the sole persistence boundary** — nothing else should touch the schema directly; `pg.py` sits behind the same interface (per `test_pg_dispatch.py`).
- **Stdlib-only core** — modules in the default install path (`network.py`, `storage.py`, `cli.py`) cannot import optional dependencies; extra-dependent modules must degrade gracefully when extras are missing.
- **Access tags are cross-cutting** — `metadata.py` owns them; `embed`, `check-quotes`, search/lookup hiding, and `report_gated.py` all respect them.
- **Automated signals are advisory, never operative** — the README is explicit that similarity scores can't merge/retract/justify beliefs; only justifications and nogoods change truth values. This is an epistemological boundary encoded in the architecture.

## 9. Extension Points

- **New CLI commands** — add to `cli.py` (and the corresponding `reasons_lib` module, if the split is a facade pattern)
- **New storage backend** — follow `pg.py`'s dispatch pattern and extend `test_pg_dispatch.py`
- **New LLM provider** — `llm.py` plus a `pyproject.toml` extra (see `vertex`, `openai` extras)
- **New import/export format** — mirror `import_beliefs.py` / `export_markdown.py` / `export_card.py`
- **New MCP tools** — `mcp_server.py` is the agent-facing tool registry
- **New report types** — the `report_*.py` family (`report_belief`, `report_gated`) shows the pattern

## 10. Known Constraints

- **Python ≥ 3.10**; CLI is single-shot process-per-command (no daemon in default mode)
- **SQLite is single-writer** — fine for personal/per-repo use; the `pg` backend exists for concurrent access, but **embeddings are SQLite-only** (README is explicit)
- **Embedding endpoint fragility** — some llama.cpp builds return altered vectors for batched/concurrent requests, so `embed` sends one text per request by default; larger `--batch-size` requires a self-consistency check. Dimension changes under the same model name are a hard error.
- **Source integrity requires local context** — `check-stale` and `check-quotes` need the source files present (and git history for `--git`); binary/non-UTF-8 files are checked whole
- **Similarity ≠ truth** — two similar-looking beliefs may contradict; the system deliberately refuses to act on vector similarity alone

---

## Topics to Explore

- [general] `reasons-vs-reasons-lib-split` — Why two near-identical packages exist, which one is authoritative, and why `check_quotes`, `embeddings`, and `merkle` appear only in `reasons/`
- [file] `reasons/network.py` — The TMS engine: propagation, retraction cascades, restoration, and where dependency-directed backtracking actually happens
- [file] `reasons/storage.py` — The SQLite schema and persistence boundary; compare against `reasons/pg.py` to understand backend dispatch
- [function] `reasons/cli.py:main` — Command dispatch — the fastest way to see how CLI verbs map onto engine operations
- [file] `reasons/mcp_server.py` — The MCP tool surface that makes the belief network operable by LLM agents

## Beliefs

- `base-install-has-zero-runtime-dependencies` — `pyproject.toml` declares `dependencies = []`; every non-stdlib capability (Postgres, MCP, LLM providers, clustering) is gated behind an optional extra.
- `challenge-causes-target-out` — `reasons challenge ID "reason"` retracts the target node with a cascade, and `reasons defend TARGET CHALLENGE "reason"` restores it.
- `embeddings-storage-is-sqlite-only` — Embedding vectors (stored per node and model, with the hash of the text they were computed from) are persisted in SQLite only; the PostgreSQL backend does not cover them.
- `check-quotes-exits-one-on-missing-quote` — `reasons check-quotes` exits with status 1 when a quotation from belief text is missing from its source file.
- `merkle-embeddings-check-quotes-live-only-in-reasons` — `merkle.py`, `embeddings.py`, and `check_quotes.py` exist in the `reasons` package but have no counterpart in `reasons_lib`.
