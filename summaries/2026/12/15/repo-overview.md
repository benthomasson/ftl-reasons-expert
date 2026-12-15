---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Repo Overview

# ftl-reasons — Repository Overview

## 1. Purpose

`ftl-reasons` is a **Truth Maintenance System (TMS)** — an implementation of Doyle's 1979 design — packaged as a CLI, a Python library, and an MCP server.

The problem it solves: in any system that accumulates claims (research notebooks, agent memory, analysis pipelines), a belief is rarely standalone — it's *derived* from other beliefs. When a premise turns out to be wrong, you don't want to re-derive everything from scratch, and you don't want to blindly retract dependents. You want a **dependency graph** in which retracting one premise automatically cascades to exactly the dependents that lose their support, and re-asserting it automatically restores them.

The project extends the classical TMS in four directions visible in the tree:

1. **Non-monotonic reasoning** — justifications carry an outlist ("believe X unless Y"), enabling defaults and dialectical argumentation (`challenge`/`defend`).
2. **Contradiction handling** — `nogood` records incompatible sets and runs **dependency-directed backtracking** to retract the *responsible premise* rather than an arbitrary participant.
3. **Evidence grounding** — nodes pin to source files with content hashes and line ranges; `check-stale` and `check-quotes` detect when the world drifts away from the belief.
4. **Agent-facing surfaces** — an MCP server, an LLM query path, and a propose/review write model so that automated agents can contribute beliefs without corrupting the graph.

The domain is genuinely unusual: the repo treats *epistemics* as infrastructure. Most of the module list (`review`, `repair`, `propose_update`, `report_gated`, `verify`, `merkle`) is about governance and integrity of a belief store, not about the propagation algorithm itself.

---

## 2. Architecture

### The core is a graph engine with a persistence seam

```
surface (cli.py / mcp_server.py / api.py)
        │
        ▼
feature modules (check_stale, compact, import_beliefs, derive, cluster, …)
        │
        ▼
api.py  ──  the facade every surface goes through
        │
        ├──▶ network.py      in-memory graph + propagation algorithms
        ├──▶ metadata.py     node metadata, access tags, visibility
        └──▶ merkle.py       hash tree over graph state (reasons only)
                 │
                 ▼
        storage.py  (SQLite, stdlib)     pg.py  (Postgres, optional extra)
```

`network.py` holds the semantic model (nodes, justifications, inlist/outlist, nogood sets) and the propagation routine that recomputes IN/OUT. `storage.py` is the durable representation. `api.py` is the seam between them and is what the CLI, the MCP server, and tests all talk to — this is the single most important boundary in the codebase, because it's what lets the same logic serve a terminal, an LLM tool, and a Python caller.

### `reasons` and `reasons_lib` are parallel copies

`pyproject.toml` installs **both**:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

The trees are near-identical, but `reasons_lib` is missing exactly three files: `check_quotes.py`, `embeddings.py`, and `merkle.py` — i.e. it is a **stale snapshot** taken before the three most recent feature families landed. `reasons` is the live package: it owns the console-script entry points, and it is the superset.

This is the biggest architectural wart in the repo. Because both are top-level packages with identical module names, `reasons.storage` and `reasons_lib.storage` are distinct module objects resolving to distinct `reasons.db`-shaped classes — any accidental cross-import would produce two incompatible in-memory models. Treat `reasons_lib` as a migration artifact to be deleted or regenerated, not as a supported second API.

### Layering is convention-enforced, not tool-enforced

The intended dependency direction is downward-only (surfaces → features → api → network/storage). But `pyproject.toml` contains **no** import-linter, ruff, mypy, or black configuration — only `[tool.pytest.ini_options]`. CI runs tests; nothing checks that `storage.py` hasn't learned to import `cli.py`. The layering is real in practice but has no automated guard.

### Zero mandatory dependencies

```toml
dependencies = []
```

This is the single most consequential decision in the project, and it explains a lot of the module shapes:

- The default store is **stdlib `sqlite3`**. `pg.py` is behind `[pg]` / `[test-pg]` extras; the SQLite path must never import `psycopg`.
- `embeddings.py` speaks **plain HTTP** to an OpenAI-compatible `POST {url}/v1/embeddings` endpoint rather than using an SDK. Semantic search therefore works against a local `llama.cpp` server with no install step.
- `cluster.py` needs `sentence-transformers` + `scikit-learn`, so it's an extra, not a dependency — clustering is opt-in and local.
- `llm.py` / `ask.py` target LangChain providers via `[api]`, `[vertex]`, `[openai]`, `[llm]` extras.

The result is a tool you can `uvx` into a bare environment, which is the whole point of the `uvx ftl-reasons <command>` line in the README.

---

## 3. Key Components

**Engine**
- `network.py` — node/justification graph and the propagation routine (cascade out, restore on re-assert).
- `storage.py` — SQLite schema, migrations, round-trip persistence (exercised by `test_roundtrip.py`, `test_storage.py`).
- `pg.py` — Postgres backend + dispatch (exercised by `test_pg.py`, `test_pg_dispatch.py`).
- `metadata.py` — node metadata, access tags, `--visible-to` filtering (`test_metadata.py`, `test_metadata_extended.py`, `test_access_tags.py`).
- `merkle.py` — hash tree over graph state; lives only in `reasons` (`test_merkle.py`). Likely the mechanism behind `test_sync_agent.py` and `test_dependents_integrity.py` — detecting divergence between replicas or a corrupted store.

**Reasoning layers on top of propagation**
- `contradictions.py` — nogood detection and **defeater classification** (`test_classify_defeaters.py`, `test_defeat_justification.py`, `test_defeat_with_scope.py`).
- `derive.py` — forward derivation with a search **budget** (`test_derive_budget.py`) — bounded inference, so a query can't explode.
- `repair.py` / `repair_premises.py` — reconcile a graph after a premise fails or changes.
- `verify.py` — integrity checks over the stored graph.

**Evidence grounding**
- `check_stale.py` — re-hash source files and compare against stored hashes; line-pinned nodes are stale only if *those lines* changed, otherwise reported `MOVED` (`test_check_stale_issue25.py`, `test_check_stale_pinned_lines.py`).
- `check_quotes.py` — verifies `«…»` / `”…”` quotations in belief text actually appear in the cited source; **only in `reasons`** (`test_check_quotes.py`).
- `hash-sources` / `pin-lines` CLI verbs back these (source hashing lives in `storage.py`/`metadata.py` territory; `test_pin_sources.py`).

**Ingestion & export**
- `import_beliefs.py` — beliefs.md registry import with auto-detected `nogoods.md` (`test_import_beliefs.py`).
- `import_agent.py`, `hf.py` — agent state and HuggingFace hub import/export (`test_import_hf.py`, `test_hf_default_org.py`).
- `export_markdown.py`, `export_card.py`, `build_wiki.py` — human-facing renders (`test_export_markdown.py`, `test_export_card.py`, `test_build_wiki.py`).
- `compact.py` — token-budgeted summary for context injection (the "fit the graph into a prompt" primitive).

**Retrieval**
- `embeddings.py` — vector storage/compute over HTTP; deliberate **one text per request** default because batched requests have produced silently wrong vectors on some local servers, with an opt-in `--batch-size` that first validates batching against sequential results.
- `cluster.py` — semantic clustering (optional deps).
- `search` / `lookup` live in `cli.py`/`storage.py`.

**Agent surfaces**
- `mcp_server.py` — MCP tool surface, second console script (`test_mcp_server.py`, `test_ask_mcp.py`).
- `mcp_client.py` — the client side, so `reasons` can also *consume* other MCP servers.
- `mind_service.py` — a service layer above `api.py` used by the agent-facing paths (`test_mind_service.py`).
- `llm.py`, `ask.py` — retrieval + LLM synthesis over the graph (`test_llm.py`, `test_ask.py`).

**Governance** (the least conventional part)
- `propose_update.py`, `report_belief.py`, `report_gated.py` — staged write paths: an agent proposes/reports, a gate decides.
- `review.py`, `review_justifications.py`, `review_premises.py` — auditing a node's support chain.
- `pubsub.py` — change notification, so external processes can react to retractions.

---

## 4. Data Flow

**Write path.** `reasons add ID "text" --sl a,b --unless y --source path:lines` → `cli.py` parses → `api.py` validates (dedupe, ID collision, cycle) → `network.py` inserts node + justification → `storage.py` persists node, justification rows, and a source-hash row → propagation recomputes affected truth values → any change is appended to the propagation log (`reasons log`).

**Retraction cascade.** `reasons retract P` flips `P` to OUT → `network.py` walks dependents, re-evaluating each justification: valid iff every inlist member is IN **and** every outlist member is OUT → invalidated dependents flip OUT → recurse until the frontier is stable → the full changed-set is returned and printed (`Retracted: a, b, c`). Restoration is the mirror: flipping a node IN re-evaluates dependents and brings back anything whose justification became valid again, *without* rederiving.

**Contradiction path.** `reasons nogood A B` records an incompatibility → `contradictions.py` identifies the justifications that would make A and B simultaneously IN → dependency-directed backtracking walks the justification graph to the responsible *premise* → that premise is retracted, cascading minimally → a `nogood-NNN` node with a stable ID is persisted (`test_nogood_id.py`).

**Dialectics.** `reasons challenge X "reason"` materializes a `challenge-X` node whose presence defeats X's justifications → `X` goes OUT → `reasons defend X challenge-X "reason"` materializes a defense node that defeats the challenge → `X` comes back. Both are *ordinary graph operations* expressed in the TMS formalism, not special-case code — that's the elegance of the design.

**Evidence path.** `--source agents-python:src/graph.py` at add-time stores a content hash. `reasons check-stale` re-reads and re-hashes, reporting `fresh` / `STALE` / `MOVED`. `reasons check-quotes` scans belief text for quoted spans and greps the cited files, exiting 1 on a miss (usable as a CI gate).

**Query path.** `reasons ask "…"` → retrieve a subgraph via search/similar/lookup → `compact.py` trims to a token budget → `llm.py` prompts the configured provider → the answer, optionally, is written back through `report_gated.py` rather than straight into the graph.

**Import path.** `import_beliefs.py` parses a `beliefs.md` registry into nodes, justifications, and nogoods, auto-detectng `nogoods.md` as a sibling file, then replays them through `api.py` so normal propagation applies.

---

## 5. Dependencies

| Extra | Packages | Why |
|---|---|---|
| *(none)* | — | SQLite, CLI, propagation, export, staleness, quotes all run on stdlib |
| `test` | `pytest`, `pytest-cov`, `pyyaml` | ~75 test files; YAML in fixtures |
| `pg` / `test-pg` | `psycopg[binary]>=3.1` | Postgres backend for concurrent/multi-writer deployments |
| `cluster` | `sentence-transformers>=2.2`, `scikit-learn>=1.2` | Local embedding + clustering |
| `mcp` | `mcp>=1.0` | MCP server/client |
| `api` / `vertex` / `openai` / `langfuse` / `llm` | LangChain provider packages, `openai>=1.0`, `langfuse>=2.0` | LLM synthesis, tracing |

Notable absences that are deliberate choices: **no** ORM (raw SQL in `storage.py`/`pg.py`), **no** web framework, **no** async runtime, **no** vector DB (vectors live in SQLite keyed by node+model+text-hash), **no** embedding SDK (HTTP only).

`reasons.db` is checked into the repo root — a convenience/dev database so a fresh clone has something to inspect before running `reasons init`.

---

## 6. Entry Points

```toml
[project.scripts]
reasons     = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

- **`reasons`** — argparse-style CLI, the primary interface. ~40 verbs: `init`, `add`, `retract`, `assert`, `status`, `show`, `explain`, `challenge`, `defend`, `nogood`, `trace`, `hash-sources`, `propagate`, `log`, `search`, `embed`, `similar`, `lookup`, `list`, `import-beliefs`, `export`, `export-markdown`, `check-stale`, `check-quotes`, `pin-lines`, `compact`.
- **`reasons-mcp`** — MCP server, exposing the same operations as tools to LLM agents.
- **Programmatic** — `import reasons.api` and go through the facade; this is what tests do.
- **Zero-install** — `uvx ftl-reasons <command>`.
- **Agent skill** — `.claude/skills/reasons/SKILL.md` plus `CLAUDE.md` ship the repo as a self-describing Claude Code skill.

---

## 7. Configuration

Configuration is almost entirely **environment variables + per-command flags**, with no config file:

- `REASONS_EMBED_URL`, `REASONS_EMBED_MODEL` — the OpenAI-compatible embeddings endpoint (README documents `http://localhost:8080` against `llama.cpp --embeddings`).
- Provider credentials for `llm.py` are whatever LangChain expects for the selected extra (`ANTHROPIC_*`, `GOOGLE_*`, `OPENAI_*`).
- The database path defaults to `reasons.db`; the SQLite-vs-Postgres choice is made per-invocation (see `pg.py`'s dispatch, tested by `test_pg_dispatch.py`).
- Behavioural knobs are flags, not settings: `--budget` (compact), `--top` (similar), `--batch-size` / `--check` (embed), `--status IN` / `--visible-to TAG,TAG` (egress limiting), `--git` / `--upgrade-hashes` (check-stale), `--force` (re-hash).

There is no `.toml`/`.yaml`/`.ini` runtime config and no plugin registry. Extras in `pyproject.toml` are the only "feature switch" mechanism.

---

## 8. Module Boundaries

The intended rule set, inferable from the tree and the README:

1. **`storage.py` and `pg.py` are leaves.** They must not import feature modules. Both are alternative implementations of one persistence contract.
2. **`network.py` is pure semantics.** Graph mutation and propagation, no I/O, no formatting.
3. **`api.py` is the only public seam.** Surfaces (`cli.py`, `mcp_server.py`, `mind_service.py`) and features (`check_stale.py`, `compact.py`, `import_beliefs.py`, …) call it; they should not reach around it into `storage.py`.
4. **Feature modules are siblings, not a hierarchy.** `compact.py` shouldn't import `export_markdown.py`; both are renderers over an `api.py` result.
5. **Optional-backend modules must be lazily imported.** `pg.py`, `llm.py`, `cluster.py`, `embeddings.py`, `mcp_server.py` must be importable-safe when their extras are absent — this is what `dependencies = []` forces and what `test_pg.py` / `test_llm.py` / `test_mcp_server.py` will be checking (skip-if-missing).
6. **`reasons_lib` should be imported by nothing.** It exists in the wheel but appears to be dormant.

Caveat: rules 1–5 are inferable intent, not enforced. With no import-linter in `pyproject.toml`, a `storage.py → cli.py` import would only be caught in review.

---

## 9. Extension Points

| Want to add | Where |
|---|---|
| A new CLI verb | `reasons/cli.py` (subparser) + the logic in a feature module + a method on `reasons/api.py` |
| A new MCP tool | `reasons/mcp_server.py`, delegating to the same `api.py` method as the CLI verb |
| A new storage backend | Implement the `storage.py` contract, add an extra + dispatch branch alongside `pg.py`, add `test_<backend>.py` |
| A new export format | New `export_<format>.py` reading an `api.py` snapshot; model it on `export_markdown.py` / `export_card.py` |
| A new justification type or defeater class | `reasons/network.py` (semantics) + `reasons/contradictions.py` (classification) + a `test_classify_defeaters.py` case |
| A new evidence check | Mirror `check_stale.py` / `check_quotes.py`: a module, a CLI verb, a `test_check_*.py` |
| A new LLM provider | Add an extra to `pyproject.toml` and a branch in `reasons/llm.py` |
| New node metadata / scoping | `reasons/metadata.py` (access tags and `--visible-to` already live here) |

The propose → review → apply pipeline (`propose_update.py` → `review*.py` → `report_gated.py`) is the designated place to intervene if you want to change *who is allowed to write beliefs*.

---

## 10. Known Constraints

- **SQLite default implies single-writer.** Concurrent multi-process writers need the `pg` extra; there is no built-in locking story or migration tool for moving between backends.
- **No async.** Everything is synchronous, including HTTP embedding calls — hence the deliberate sequential one-text-per-request default, which trades throughput for correctness against flaky local servers.
- **Embeddings are SQLite-only** (README states this explicitly): `similar` is unavailable on Postgres.
- **Embedding endpoints must be OpenAI-compatible** (`POST {url}/v1/embeddings`), must be L2-normalisable, and must not change vector dimension under a fixed model name — that last case is a hard error, not a warning.
- **Data egress is a first-class concern.** `reasons embed` sends *all* node text (including OUT and access-tagged nodes) by default; `--status IN` and `--visible-to TAG,TAG` exist specifically to limit what leaves the machine.
- **Python ≥ 3.10**, POSIX-ish assumptions (source paths like `agents-python:src/graph.py`, git-based staleness checks with `--git`). Non-UTF-8 and binary sources are hash-checked whole rather than line-pinned.
- **Line pins are bounded**: `reasons pin-lines` refuses a range past EOF.
- **Semantic similarity is explicitly non-authoritative.** The README states similarity is "a hint for a reader" and "no ground to merge, retract or justify a belief" — retrieval must never mutate the graph.
- **Test suite is large and single-file-per-feature** (2,149 tests, 75 files, `testpaths = ["tests"]`); CI is `.github/workflows/tests.yml` and runs tests only — no lint, type, or import-graph gate.

---

## Topics to Explore

- [file] `reasons/network.py` — The propagation engine: how a retraction cascade terminates, and where inlist/outlist evaluation actually happens. Everything else in the repo is a client of this file.
- [file] `reasons/storage.py` — The persistence contract the two backends share, plus the schema for source hashes, line pins, and (SQLite-only) embedding vectors.
- [file] `reasons/merkle.py` — Hash tree over graph state; the only substantive module in `reasons` with no counterpart in `reasons_lib`. Explains how divergence between replicas is detected.
- [file] `reasons/propose_update.py` — The governance entry point: how an automated agent submits a belief without writing directly, and what `report_gated.py` gates on.
- [general] `reasons-vs-reasons-lib-divergence` — Both packages ship in the wheel; `reasons_lib` lacks `check_quotes.py`, `embeddings.py`, and `merkle.py`. Determine whether it's a supported distribution target or dead weight before touching either tree.

## Beliefs

- `ftl-reasons-has-no-required-runtime-dependencies` — `pyproject.toml` declares `dependencies = []`; every integration (Postgres, MCP, embeddings, LLM, clustering) is an optional extra, so the core CLI runs on stdlib `sqlite3` alone.
- `reasons-package-supersedes-reasons-lib` — `reasons` owns both console-script entry points and contains three modules (`check_quotes.py`, `embeddings.py`, `merkle.py`) that are absent from `reasons_lib`, indicating the latter is a stale snapshot rather than a parallel implementation.
- `justification-validity-requires-inlist-in-and-outlist-out` — A justification holds only when every inlist antecedent is IN *and* every outlist node is OUT; the outlist is what gives the system non-monotonic/default reasoning.
- `nogood-resolution-targets-premises-not-arbitrary-nodes` — Dependency-directed backtracking traces the justification graph to the responsible premise and retracts that, rather than retracting whichever node happens to participate in the contradiction.
- `embedding-search-requires-an-openai-compatible-endpoint` — `reasons embed` and `reasons similar` call `POST {url}/v1/embeddings` over plain HTTP with no SDK, and similarity is documentation-only — it may not be used to merge, retract, or justify a belief.
