---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Repo Overview

# Reasons — Repository Overview

## 1. Purpose

`ftl-reasons` (v0.59.0) is a **Truth Maintenance System (TMS)** implementing Doyle's 1979 algorithm. It is a *belief network engine plus a CLI/MCP surface*: it stores beliefs as nodes in a dependency graph, propagates retractions automatically, and backtracks from contradictions to the specific premise responsible.

The problem it solves is **derivational hygiene for knowledge bases and LLM agents**. Rather than storing facts flatly, every derived belief carries an explicit justification chain back to premises. When a premise is challenged, falsified, or found stale (source file changed), the system retracts *exactly* the downstream beliefs that depended on it — and restores them automatically when the premise returns. No manual "go delete the summary paragraph that used this fact" work.

Two secondary purposes are visible in the tree: **source-grounded verification** (`check_stale.py`, `check_quotes.py`, `pin-lines`, source hashes) and **agent operability** (`.claude/skills/reasons/SKILL.md`, `mcp_server.py`, `compact.py` for token-budgeted context injection). This is a library built to be driven by a coding agent.

---

## 2. Architecture

### Two-package layout

The most striking structural fact: **`reasons/` and `reasons_lib/` are near-identical module trees**, both declared as packages in `pyproject.toml`. Their only divergence is that `reasons_lib/` is missing exactly two modules: `check_quotes.py` and `merkle.py`. Everything else — `storage.py`, `network.py`, `cli.py`, `derive.py`, all 30+ modules — exists in both.

This reads as a **vendored/snapshot mirror**: `reasons/` is the canonical, actively developed tree (it has the newest features and its own tests), and `reasons_lib/` is a copy shipped for a consumer that needs a self-contained module namespace (a wheel consumer, a sandbox, or a Hugging Face Space). It is not a façade — there is no import indirection between them. Treat the duplication as a **known liability**, not a design: any change to `reasons/` must be mirrored or the two silently drift. The tests all target `reasons/`.

### Layering

The module names imply a clean four-layer stack:

```
  Adapters        cli.py · mcp_server.py · mcp_client.py · api.py · mind_service.py
                  ask.py · report_belief.py · report_gated.py
        │
  Services        network.py · derive.py · contradictions.py · propose_update.py
                  review*.py · repair*.py · verify.py · compact.py · cluster.py
        │
  Model/Engine    network.py (nodes, justifications, propagation) · merkle.py
                  metadata.py · embeddings.py · pubsub.py
        │
  Persistence     storage.py · pg.py
```

The key architectural invariant implied by `dependencies = []` is that **the core is stdlib-only**. Every third-party library is quarantined behind an extra (`pg`, `mcp`, `cluster`, `llm`, `api`, `vertex`, `openai`, `langfuse`). Concretely: `embeddings.py` talks to an OpenAI-compatible endpoint over plain HTTP rather than using an SDK, and `cluster.py` is the *only* module that needs `sentence-transformers`/`scikit-learn`.

### Design patterns worth naming

- **Everything is a node.** `reasons challenge ID` creates a node literally named `challenge-<ID>`; `reasons defend TARGET CHALLENGE` creates `defense-challenge-<ID>`. Dialectical argumentation is not a separate subsystem — it is expressed as additional nodes with outlist justifications in the same graph. This is the single most important design decision: one propagation engine handles defaults, contradictions, and argumentation.
- **Justifications as first-class records.** Two types: **SL** (support list — valid when all inlist nodes are IN) and **CP** (conditional proof — assumptions must be consistent). Non-monotonicity is the **outlist**: valid when all inlist nodes are IN *and* all outlist nodes are OUT.
- **Audit-trail-first.** `reasons log` exposes propagation history, so every IN/OUT transition is replayable and explainable (`explain.py` behaviour lives in the CLI).
- **Content-addressed staleness.** Nodes carry source paths plus hashes of the file (and optionally of specific line ranges via `pin-lines`). `merkle.py` extends this to tree-level integrity checks used by `test_sync_agent.py`.

---

## 3. Key Components

| Module | Responsibility |
|---|---|
| `reasons/network.py` | Core graph + propagation engine. Retraction cascade, restoration, dependents tracking. |
| `reasons/storage.py` | Default SQLite persistence (`reasons.db`). The abstraction the rest of the code goes through. |
| `reasons/pg.py` | PostgreSQL backend (`psycopg[binary]`), dispatched alongside `storage.py` — see `test_pg_dispatch.py`. |
| `reasons/derive.py` | Derivation / inference over the graph; budget-limited (`test_derive_budget.py`). |
| `reasons/contradictions.py` | Nogood detection and **dependency-directed backtracking** — walks justifications to retract the minimal-disruption premise. |
| `reasons/cli.py` | The `reasons` command. Argparse-style dispatch over ~30 subcommands. |
| `reasons/mcp_server.py` | `reasons-mcp` entry point; exposes the network over Model Context Protocol so an agent can assert/retract/explain. |
| `reasons/mcp_client.py` | Client side, enabling the engine to *consume* other MCP tools. |
| `reasons/api.py` | Programmatic Python API — the surface `mind_service.py` and external callers use. |
| `reasons/mind_service.py` | Higher-level service façade; likely the composition root for agent-facing operations. |
| `reasons/check_stale.py` | Source-file drift detection with line-pin granularity (STALE / MOVED / fresh), git-aware (`--git`, `--upgrade-hashes`). |
| `reasons/check_quotes.py` | Verifies typographic quotations in belief text actually appear in the cited source. **`reasons/` only.** |
| `reasons/merkle.py` | Hash-tree integrity for sync. **`reasons/` only.** |
| `reasons/embeddings.py` | Dependency-free OpenAI-compatible `/v1/embeddings` client; L2-normalises, stores vectors + text hash per node per model. |
| `reasons/cluster.py` | Semantic clustering (optional heavy deps). |
| `reasons/compact.py` | Token-budgeted summary of the network for context injection. |
| `reasons/import_beliefs.py` / `import_agent.py` | Ingest `beliefs.md` registries and agent output; auto-detects sibling `nogoods.md`. |
| `reasons/export_markdown.py` / `export_card.py` / `build_wiki.py` | Round-trip to `beliefs.md`-compatible markdown, cards, wiki pages. |
| `reasons/review*.py`, `repair*.py`, `propose_update.py` | Human/LLM-in-the-loop review and repair workflows. |
| `reasons/llm.py`, `ask.py` | LLM-backed Q&A; `llm.py` is the multi-provider boundary (Anthropic, Vertex, OpenAI, Langfuse). |
| `reasons/report_belief.py` / `report_gated.py` | Access-tag-gated reporting (`--visible-to TAG,TAG`). |
| `reasons/pubsub.py` | Change notification for live consumers. |

---

## 4. Data Flow

**Write path (assert / retract / add):**

```
CLI args or MCP request
  → cli.py dispatch
  → network.py mutates node truth value
  → propagation walk over dependents
      each justification re-evaluated: inlist all IN? outlist all OUT?
      → newly-invalid dependents marked OUT, recursively
      → newly-valid dependents marked IN (restoration without rederivation)
  → storage.py commits node states + log entries to reasons.db
  → pubsub.py notifies subscribers
```

**Contradiction path:**

```
reasons nogood A B ...
  → contradictions.py records the nogood
  → dependency-directed backtracking walks justification graph backwards
      from A and B to find the shared premise whose retraction
      costs the fewest IN nodes
  → that premise flips OUT → normal retraction cascade
  → log records nogood-001 + the cascade
```

**Read/derive path:**

```
reasons explain ID   → walk justifications upward to premises, render tree
reasons trace ID     → collect the transitive premise set a conclusion rests on
reasons check-stale  → for each IN node: read source file (or pinned lines),
                       hash, compare to stored hash → fresh / STALE / MOVED
reasons compact      → rank nodes, truncate to --budget tokens
reasons similar Q    → embed query → cosine vs stored vectors → rank
```

**Import path:** `beliefs.md` → `import_beliefs.py` → premises + SL justifications + nogoods → storage, then the imported graph supports full cascading (this is demonstrated in the README against `physics-pi-meta`).

---

## 5. Dependencies

**Core: none.** `dependencies = []` is a deliberate constraint, not an oversight. The engine, CLI, SQLite storage, markdown export, embeddings HTTP client, and staleness checking are all stdlib.

All optional deps are *profiles*, and each one names a subsystem:

| Extra | Packages | Gates |
|---|---|---|
| `pg` / `test-pg` | `psycopg[binary]>=3.1` | `pg.py` |
| `cluster` | `sentence-transformers>=2.2`, `scikit-learn>=1.2` | `cluster.py` |
| `mcp` | `mcp>=1.0` | `mcp_server.py`, `mcp_client.py` |
| `api` | `langchain-anthropic>=0.3` | Anthropic via LangChain |
| `vertex` | `langchain-google-vertexai>=2.0` | Google Vertex |
| `openai` | `openai>=1.0` | OpenAI SDK |
| `langfuse` | `langfuse>=2.0` | Tracing |
| `llm` | Anthropic + Vertex + Langfuse | `llm.py`, `ask.py`, `review*.py` |
| `test` | `pytest`, `pytest-cov`, `pyyaml` | CI |

Note `pyyaml` is *test-only* — the YAML handling in tests (`.github/workflows/tests.yml`) does not license YAML support in the shipping package.

---

## 6. Entry Points

Two console scripts, both in `pyproject.toml`:

- **`reasons` → `reasons/cli.py:main`** — the primary interface. ~30 subcommands: `init`, `add`, `retract`, `assert`, `status`, `show`, `explain`, `challenge`, `defend`, `nogood`, `trace`, `hash-sources`, `propagate`, `log`, `search`, `lookup`, `embed`, `similar`, `list`, `import-beliefs`, `export`, `export-markdown`, `check-stale`, `check-quotes`, `pin-lines`, `compact`.
- **`reasons-mcp` → `reasons/mcp_server.py:main`** — stdio MCP server, so an agent (Claude, etc.) can call the belief network as tools.

Install and run permutations are all supported: `pip install ftl-reasons`, `uv tool install ftl-reasons`, and `uvx ftl-reasons <command>` (zero-install).

---

## 7. Configuration

| Mechanism | Examples |
|---|---|
| **Environment variables** | `REASONS_EMBED_URL` (e.g. `http://localhost:8080`), `REASONS_EMBED_MODEL` |
| **CLI flags** | `--budget`, `--top`, `--model`, `--url`, `--batch-size`, `--query-prefix`, `--visible-to`, `--show-out`, `--status IN`, `--strict`, `--format json`, `--force`, `--upgrade-hashes`, `--git` |
| **Database file** | Default `reasons.db` in CWD; created by `reasons init` |
| **Extra selection** | `uv run --extra test pytest` — the extras double as feature flags |
| **Source hashes** | Stored per node; `hash-sources` backfills, `--force` re-hashes |
| **Access tags** | Per-node visibility tags, enforced by `--visible-to` on `embed`, `check-quotes`, and reporting |

There is no config file format. Configuration is flags-plus-env, which keeps the tool composable from an agent (`SKILL.md` can spell out exact invocations).

---

## 8. Module Boundaries

These are the rules the layout enforces or strongly implies; violating them is how this codebase would rot:

1. **Core must not import optional-dependency modules eagerly.** `network.py`, `derive.py`, `contradictions.py`, `storage.py` must be importable with zero third-party packages installed. Anything importing `mcp`, `sentence_transformers`, `langchain_*`, `psycopg`, or `openai` must do so lazily inside a function or be confined to the module that owns that extra.
2. **Persistence is only `storage.py` / `pg.py`.** No other module should open a sqlite3 connection. `pg.py` is a *dispatched alternative*, not a wrapper — `test_pg_dispatch.py` exists precisely to assert that both backends honour the same contract.
3. **Adapters sit on top.** `cli.py`, `mcp_server.py`, `api.py` call into services; services never call the CLI. `mind_service.py` is the composition layer above `api.py`.
4. **`reasons/` is canonical, `reasons_lib/` is a mirror.** New code goes in `reasons/`; `reasons_lib/` receives a copy. There is no enforcement — only discipline (and the two-module gap proves drift already exists).
5. **`merkle.py` and `check_quotes.py` are `reasons/`-only.** Do not assume `reasons_lib` can do integration sync or quote verification.

---

## 9. Extension Points

- **New justification type** → extend the evaluator in `network.py` and the parser in `cli.py` (`add --sl`, `--cp`, `--unless` are the current surface). Then add a `tests/test_*` covering cascade behaviour.
- **New storage backend** → add a module beside `pg.py`, wire dispatch, and mirror `test_pg_dispatch.py` to prove contract parity.
- **New CLI subcommand** → `cli.py` plus a thin service function; keep the logic in the service module so MCP can reuse it.
- **New MCP tool** → `mcp_server.py`; it should delegate to `api.py`/`mind_service.py`, not to `network.py` directly.
- **New import/export format** → `import_beliefs.py` and `export_markdown.py` are the templates; `export_card.py` and `build_wiki.py` show how to add a narrow output shape.
- **New LLM provider** → `llm.py` only, plus a new extra in `pyproject.toml`. Follow the `api`/`vertex`/`openai` naming pattern.
- **New integrity/verification check** → `check_stale.py` and `check_quotes.py` are the pattern: a pure function returning a structured result, surfaced by a CLI verb that exits non-zero on failure (important for CI use).

---

## 10. Known Constraints

- **SQLite is the default and structurally privileged.** Embedding vectors are stored *SQLite-only* — `reasons embed` will not work against the Postgres backend as documented.
- **Embedding correctness is fragile against local servers.** The README documents a real observed failure: some llama.cpp builds with >1 slot return altered vectors for batched or concurrent requests *without erroring*, silently corrupting all similarity scores. The default is therefore **one text per request, sequentially**; `--batch-size > 1` first self-verifies by comparing solo-vs-batch vectors and aborts on mismatch. Also: a model changing vector dimension under the same name is a hard error.
- **Similarity is advisory only — never authoritative.** The README explicitly forbids using `similar` to merge, retract, or justify beliefs. Grounding must come from justifications and nogoods. This is a deliberate semantic constraint, likely enforced in review.
- **Concurrency is effectively single-writer.** SQLite serialises writes; there is no documented multi-process coordination. `pubsub.py` provides notification, not transactional safety.
- **Python ≥ 3.10**, setuptools ≥ 68, no build extensions — pure Python, any platform. Binary-file handling in `check-stale` is explicitly "check the whole file" (no UTF-8 assumption).
- **`reasons.db` is present at the repo root.** Since the default DB path is CWD-relative, running any command from the repository root mutates a tracked file. This is dev convenience at best and an accidental-commit hazard at worst.
- **Test suite is the real specification**: ~76 test files, 2,149 tests. `tests/conftest.py` sets up fixtures; naming (`test_check_stale_issue25.py`, `test_check_stale_pinned_lines.py`) shows regressions are pinned as individual files and rarely consolidated.
- **CI** is a single workflow, `.github/workflows/tests.yml` — no matrix evidence for the Postgres extra, so PG coverage may be local-only.

---

## Topics to Explore

- [file] `reasons/network.py` — The propagation engine; retraction cascade and restoration-without-rederivation logic lives here and every other module depends on its semantics.
- [file] `reasons/contradictions.py` — Dependency-directed backtracking: how the system chooses which premise to retract from a nogood, and why that choice is minimal-disruption.
- [file] `reasons/storage.py` — The persistence contract that `pg.py` must mirror; read alongside `tests/test_pg_dispatch.py` to see what the two backends must agree on.
- [general] `reasons-vs-reasons_lib-drift` — Confirm whether `reasons_lib/` is generated, vendored, or abandoned, and what the two missing modules (`check_quotes.py`, `merkle.py`) imply for its consumers.
- [file] `reasons/embeddings.py` — The solo-vs-batch vector self-check that guards against silent corruption from local llama.cpp servers; a good example of defensive design against a non-erroring failure mode.

## Beliefs

- `core-runtime-requires-no-third-party-dependencies` — `pyproject.toml` declares `dependencies = []`; every external library is gated behind an optional extra, so `reasons` imports and runs with only the stdlib.
- `reasons-lib-mirrors-reasons` — `reasons_lib/` duplicates the `reasons/` module tree but omits exactly `check_quotes.py` and `merkle.py`, and both packages are declared in `[tool.setuptools] packages`.
- `challenge-is-a-graph-node` — `reasons challenge <ID>` creates a node named `challenge-<ID>` and `reasons defend` creates `defense-challenge-<ID>`, so dialectical argumentation reuses the same node/justification machinery as ordinary beliefs.
- `justifications-support-non-monotonic-outlist` — An SL justification may carry an outlist (`--unless`), making it valid only when all inlist nodes are IN and all outlist nodes are OUT.
- `sqlite-is-the-only-embedding-store` — The README states embedding vectors are stored per node and model in the database with SQLite only, so `reasons embed`/`similar` are unavailable on the Postgres backend.
