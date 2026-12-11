---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Repo Overview

# ftl-reasons — Repository Overview

## 1. Purpose

`ftl-reasons` (v0.59.0) is an implementation of **Doyle's (1979) Truth Maintenance System (TMS)**. Its job is to maintain a set of beliefs (nodes) whose truth values (**IN** / **OUT**) are derived from *justifications* over other beliefs, so that retracting one premise automatically cascades to the dependents that relied on it, and restoring the premise restores them without re-derivation. It additionally supports:

- **Non-monotonic reasoning** — "believe X unless Y is believed" via outlist justifications (`--unless Y`).
- **Contradictions as nogoods** — recording that a set of beliefs cannot all be IN triggers **dependency-directed backtracking**, which retracts the *premise* responsible with minimal disruption.
- **Dialectical argumentation** — `challenge` / `defend` commands produce adversarial nodes that flip target truth values, giving a "belief, unless attacked" semantics.
- **Provenance** — nodes can point at source files (`--source`), with line pins (`pin-lines`), hash staleness (`check-stale`), and quote verification (`check-quotes`).
- **Agent integration** — an MCP server (`reasons-mcp`) exposes operations to LLM agents, plus LLM-driven `ask`, `derive`, `propose_update`, `review*`, `report_*` modules.

It is what you invoke when you want a *formally justified* belief base whose retractions are explainable (`reasons explain …`), traceable (`reasons trace …`), and durable (SQLite or Postgres).

## 2. Architecture

The codebase is layered from a pure TMS core outward to LLM-driven and networked shells. In rough dependency order:

**Layer 1 — TMS core**
`storage.py` (SQLite persistence), `pg.py` (Postgres mirror), `network.py` (graph algorithms), `metadata.py` (tags/access), `api.py` (operations: add/retract/assert/nogood/trace/explain), `contradictions.py` (conflict handling), `merkle.py` + `verify.py` (integrity).

**Layer 2 — Source-of-truth for evidence**
`check_stale.py` (file hashing, pin `MOVED` vs `STALE`), `check_quotes.py` (verify `«…»` and `”…”` quotations exist in the source), `hash-sources` (backfill).

**Layer 3 — Serialization / interop**
`import_beliefs.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py`, `hf.py` (Hugging Face hub), `compact.py` (token-budgeted summaries for context injection).

**Layer 4 — Semantic search**
`embeddings.py` (OpenAI-compatible `/v1/embeddings` client) and `cluster.py` (clustering over stored vectors). No vendored embeddings SDK.

**Layer 5 — LLM/agent layer**
`llm.py` (LangChain wrapper for Anthropic / Vertex), `ask.py`, `derive.py`, `propose_update.py`, `report_belief.py`, `report_gated.py`, `import_agent.py`, `review.py`, `review_justifications.py`, `review_premises.py`, `repair.py`, `repair_premises.py`.

**Layer 6 — Interfaces**
`cli.py` (`reasons` command), `api.py` (programmatic), `mcp_server.py` (`reasons-mcp`), `mcp_client.py`, `mind_service.py`, `pubsub.py`.

**Cross-cutting**
Every feature module imports from `storage.py` / `api.py` / `network.py`, and *not* from `cli.py` or `mcp_server.py`. `cli.py` is the aggregator that dispatches to feature modules.

### The two-package layout

The wheel ships **two top-level packages**:

- `reasons/` — canonical, has every file.
- `reasons_lib/` — an almost-identical mirror, missing four files: `check_quotes.py`, `embeddings.py`, `merkle.py`, `verify.py`.

`[project.scripts]` and README both target `reasons.*`. There is nothing in the tests that imports `reasons_lib`. So `reasons_lib/` is best understood as a **kept-in-sync mirror** (likely a compat shim for a downstream consumer); any change to shared logic must be duplicated there manually. This is the single most important "gotcha" a new contributor needs to know.

## 3. Key Components

- **`storage.py`** — SQLite schema and CRUD; nodes table (id, text, truth, premise flag, source, pin lines, source hash, access tags), justifications table (SL/CP with inlist/outlist), nogoods table, and the propagation log. All mutations that affect truth values ultimately pass through here.
- **`pg.py`** — parallel implementation for Postgres. Uses `psycopg[binary]>=3.1` from the `pg` extra.
- **`network.py`** — pure graph traversal over the justification graph (dependents, backtracking, cascades). No SQL inside, so it stays testable.
- **`api.py`** — the stable external API used by `cli.py`, `mcp_server.py`, and tests. Functions like add, retract, assert, nogood, trace, explain, search, similar.
- **`cli.py:main`** — `argparse`-based dispatcher for all 25+ `reasons …` commands. Reproduces the command table in `README.md`.
- **`contradictions.py`** — nogood resolution and the recursive "retract the premise at the boundary" search.
- **`explain`** (inside `api.py`/`cli.py`) — walks the graph and prints the justification chain per node.
- **`check_stale.py`** — compares source-file line-range hashes against stored hashes; distinguishes `STALE` (text changed) from `MOVED` (text found at other lines). Line pins from before "line hashes" existed are compared against the whole file until upgraded. Binary/non-UTF-8 files are checked whole.
- **`check_quotes.py`** — verifies `«…»` and `”…”` quoted content appears in the node's source file.
- **`pin-lines`, `hash-sources`** — CLI subcommands backed by `check_stale.py`.
- **`merkle.py` / `verify.py`** — content-hashing for integrity proofs and a `verify` command.
- **`embeddings.py` / `cluster.py`** — `embeddings.py` sends L2-normalised vectors to `{url}/v1/embeddings`; `cluster.py` groups similar nodes.
- **`mcp_server.py:main`** — exposes `api.py` operations as MCP tools for agents.
- **`mind_service.py`** — long-running service wrapper (likely multiplexing MCP and/or pubsub).
- **`llm.py`** — lazy-imports LangChain; unused unless an `api`/`vertex`/`llm` extra is installed.
- **`import_beliefs.py` / `export_markdown.py`** — the round-trippable beliefs.md format (auto-detects sibling `nogoods.md`).
- **`compact.py`** — produces a token-budgeted summary for injection into agent context.

## 4. Data Flow (primary paths)

**Mutation path (write):**
`reasons <cmd> …` → `cli.py:main` → argument parser → `api.py` → `storage.py` (SQLite/pg) → `network.py` computes the affected subgraph → all reachable dependents are recomputed bottom-up → propagation log row appended.

**Contradiction path:**
`reasons nogood A B` → `contradictions.py` decides which premise to retract so the fewest IN nodes go OUT → `storage.py` mutates → cascade runs → log.

**Challenge/defend path:**
`challenge T "reason"` creates `challenge-T` as a premise and adds an outlist justification of `T` on `challenge-T` (so T's SL justifications are poisoned until defended). `defend` creates `defense-challenge-T` — itself a premise that blocks the challenge via another SL/outlist. Both paths rely only on existing SL/outlist mechanics.

**Read path (`explain`, `trace`, `status`):**
`api.py` → `storage.py` read → recursive walk of justifications → presentation in `cli.py`.

**Semantic path:**
`reasons embed` reads node text → `embeddings.py` (one text per request by default; `--batch-size` first self-checks that batched vectors equal singleton vectors) → store `{model, text_hash, l2_normalised_vector}`. `reasons similar "…"` embeds query → cosine vs stored → rank (reports stale/missing vectors unless `--embed-missing`).

**Import path:**
`import-beliefs FILE` → `import_beliefs.py` parses markdown headings and bullets → builds premise + SL nodes → if `nogoods.md` exists alongside (or `--nogoods` is passed), imports nogoods → runs cascade once at the end.

**Export path:**
`export` → JSON; `export-markdown` → beliefs.md; `export_card` → single-node card; `build_wiki` → static wiki HTML.

**MCP path:**
`reasons-mcp` starts `mcp_server.py:main` → registers tools → each tool call delegates to `api.py` with a fresh `storage.py` connection.

## 5. Dependencies

`[project].dependencies = []` — the core TMS requires **only the Python standard library** (argparse for CLI, sqlite3 for storage, urllib for HTTP in `embeddings.py`). This is deliberate: the package installs cleanly on a bare Python 3.10+.

Optional extras:

| Extra | Packages | Purpose |
|---|---|---|
| `pg` | `psycopg[binary]` | Postgres backend (`pg.py`) |
| `mcp` | `mcp>=1.0` | `mcp_server.py`, `mcp_client.py` |
| `cluster` | `sentence-transformers`, `scikit-learn` | Local clustering (`cluster.py`) |
| `api` | `langchain-anthropic` | Anthropic LLM driver (`llm.py`) |
| `vertex` | `langchain-google-vertexai` | Vertex driver |
| `langfuse` | `langfuse` | Tracing |
| `openai` | `openai` | OpenAI driver |
| `llm` | the three above | Convenience meta-extra |
| `test` | `pytest`, `pytest-cov`, `pyyaml` | Test suite (pyyaml used for fixture parsing) |
| `test-pg` | psycopg + pytest | Postgres tests |

## 6. Entry Points

- `reasons = reasons.cli:main` — the user-facing CLI.
- `reasons-mcp = reasons.mcp_server:main` — an MCP server exposing the belief graph to agents.

Both invoke `main()` with no arguments and rely on `sys.argv`. The `--db` flag (or equivalent env) picks the SQLite file; default is `./reasons.db` (the empty file at the repo root is a placeholder — real DBs are gitignored).

## 7. Configuration

- **DB path** — `--db` or env. Default `reasons.db`.
- **Embedding endpoint** — `REASONS_EMBED_URL`, `REASONS_EMBED_MODEL` (documented in README).
- **Extras** — install-time via `pip install ftl-reasons[pg]`, `[mcp]`, `[cluster]`, `[llm]`, etc.
- **Per-command flags** — `--sl`, `--cp`, `--unless`, `--source`, `--label`, `--status IN|OUT`, `--visible-to TAG,TAG`, `--budget N`, `--batch-size N`, `--format json`, `--strict`, `--git`.
- **Claude tooling** — `.claude/skills/reasons/SKILL.md` documents the skill for Claude Code; `CLAUDE.md` holds repo instructions; `.github/workflows/tests.yml` is CI.

## 8. Module Boundaries (implicit contract)

- `storage.py` / `pg.py` — **leaf**: only stdlib. No imports from any other package module.
- `network.py`, `metadata.py`, `merkle.py` — **pure**: may import stdlib only, no SQL, no CLI.
- `api.py` — may import `storage.py`, `network.py`, `metadata.py`, `contradictions.py`. This is the sanctioned core API.
- Feature modules (`check_stale`, `import_beliefs`, `embeddings`, `llm`, `report_*`, `review_*`, `repair_*`, `ask`, `derive`, `propose_update`, `import_agent`, `hf`, `build_wiki`, `export_*`, `compact`) — may import `api.py`, `storage.py`, `network.py`. They should **not** import from `cli.py` or `mcp_server.py`.
- `cli.py`, `mcp_server.py`, `mind_service.py` — **aggregators**: may import feature modules and `api.py`. Nothing should import back from them.
- `llm.py` is lazy — importable even without LangChain installed (must not raise at import time).

Enforcing that discipline is what keeps the CLI/MCP-agnostic core testable.

## 9. Extension Points

- **New CLI command** — add a subparser in `cli.py:main` and a corresponding `api.py` function. Feature logic goes in a dedicated module (see `compact.py` for the small pattern).
- **New justification type** — extend `storage.py` schema and `network.py` propagation, then surface in `api.py`.
- **New storage backend** — mirror `pg.py`: implement the `storage.py` interface against the new backend, wire it in `storage.py`'s connection factory.
- **New persistence-based export format** — follow `export_markdown.py` / `export_card.py`, add a CLI subcommand.
- **New LLM agent task** — put the prompt/pipeline in a new `llm_*`-style module, invoke `llm.py`, call `api.py` for graph mutations. `report_gated.py` and `review_justifications.py` are the reference examples of *LLM proposes, graph disposes*.
- **New MCP tool** — add a `@server.tool`-style handler in `mcp_server.py` that calls an existing `api.py` function.
- **New integrity invariant** — add to `verify.py` and a test to `tests/test_verify.py`; hash with `merkle.py`.
- **New embedding provider** — no code change needed if it speaks the OpenAI `/v1/embeddings` shape; otherwise extend `embeddings.py`.

## 10. Known Constraints

- **Python ≥ 3.10**, `setuptools>=68`, `packages = ["reasons", "reasons_lib"]` — both packages are shipped in the wheel, so any shared-code change must be duplicated in both.
- **SQLite concurrency** — the default single-file DB is safe under the assumed single-writer usage. Concurrent multi-process writes are not safe unless you move to `pg.py`.
- **Semantic search is SQLite-only** (explicitly stated in README). `similar` scores are advisory — the README warns scores are hints, not grounds to merge/retract.
- **`embed` batches must be self-verified** — `--batch-size > 1` first checks that a batched vector equals the singleton vector, guarding against flaky local llama.cpp builds.
- **Embedding endpoints see node text** — including OUT and access-tagged nodes by default; `--status IN` and `--visible-to TAG,TAG` are the escape hatches.
- **File checking is UTF-8-aware** — binary/non-UTF-8 source files bypass line-pinning and are checked whole.
- **Tests** — 2,149 tests in `tests/`; `pytest` configured with `testpaths = ["tests"]`. Optional-dependency tests (`test_pg.py`, `test_mcp_server.py`, `test_llm.py`, `test_embeddings.py`, `test_cluster.py`) skip when the corresponding extra isn't installed, so a clean install runs the majority of the suite.
- **Versioned DB migrations** — presence of `CHANGELOG.md` and files like `tests/test_migrate_defeaters.py` implies schema evolution is expected; check `CHANGELOG.md` before assuming the schema is stable.

---

## Topics to Explore

- [file] `reasons/storage.py` — The persistence + cascade engine; every truth-value change ultimately funnels through here, so this is where `retract`/`assert` semantics are realised.
- [file] `reasons/contradictions.py` — The dependency-directed backtracking implementation; the "retract the boundary premise" search that distinguishes Doyle-style TMS from naive constraint propagation.
- [file] `reasons/merkle.py` — How content hashing over the graph is structured; ties into `verify.py` and the `verify` CLI subcommand.
- [file] `reasons/mcp_server.py` — The full MCP tool surface exposed to agents — useful for shaping a new `reasons` command so it's also reachable from LLM agents.
- [general] `reasons-lib-drift` — Why two near-identical packages ship in the wheel and what the four-file delta (`check_quotes`, `embeddings`, `merkle`, `verify`) tells us about which modules are considered "stable" versus "recent".

## Beliefs

- `reasons-lib-is-a-mirror-of-reasons` — Both `reasons/` and `reasons_lib/` are declared in `[tool.setuptools].packages`, but only `reasons` is referenced by `[project.scripts]`; `reasons_lib` is missing `check_quotes.py`, `embeddings.py`, `merkle.py`, and `verify.py`.
- `core-has-zero-runtime-dependencies` — `[project].dependencies = []`; every non-stdlib package (`psycopg`, `mcp`, `sentence-transformers`, `langchain-anthropic`, etc.) is an optional extra.
- `propagation-cascades-on-retract-and-assert` — `reasons retract ID` marks the node OUT and recursively marks all dependents OUT whose justifications become invalid; `reasons assert ID` restores them automatically without re-derivation.
- `outlist-enables-non-monotonic-justifications` — An SL justification with `--unless Y` is valid only when all inlist nodes are IN *and* Y is OUT, giving "believe X unless Y" default logic.
- `nogood-triggers-dependency-directed-backtracking` — Recording `reasons nogood A B …` retracts the boundary *premise* selected to minimise disruption, rather than retracting an arbitrary conflicting node.
- `check-stale-distinguishes-stale-from-moved` — For a line-pinned node, `check-stale` reports `STALE` only when the pinned lines' text changed; finding the same text at other lines is reported as `MOVED`.
- `embeddings-are-stored-per-node-per-model-with-text-hash` — Vectors are L2-normalised, tagged with the model name and the hash of the source text, so `similar` can detect stale or missing vectors and requires `reasons embed` (or `--embed-missing`) before ranking.
