---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Repo Overview

# ftl-reasons: Repository Overview

**ftl-reasons** (v0.59.0, MIT) is a Python implementation of Doyle's (1979) Truth Maintenance System: a database of beliefs that keeps itself consistent. You record beliefs ("nodes") and justifications linking them, and the system maintains IN/OUT truth values automatically — retracting a premise cascades to everything derived from it; re-asserting restores the whole chain without rederivation. It's designed for curating belief registries (its own `beliefs.md` format) and for giving AI agents an auditable, provenance-tracked belief store they can query and update via MCP.

---

## 1. Purpose

The problem: when you have hundreds of interdependent claims, changing one foundational assumption should invalidate everything built on it — and re-establish it when the assumption returns. Humans don't track this; even careful documents go stale.

`reasons` solves this with a dependency graph over beliefs plus an engine that:

- **Propagates retraction**: `reasons retract source-uses-langgraph` takes out every dependent in one command.
- **Restores without rederivation**: re-asserting the premise brings dependents back.
- **Handles contradictions via nogoods**: recording `nogood A B` triggers *dependency-directed backtracking* — it traces through the justification graph and retracts the *responsible premise* with minimal disruption, not an arbitrary node.
- **Supports non-monotonic reasoning**: outlists (`--unless`) encode "believe X unless Y", enabling defaults.
- **Supports dialectic**: `challenge` / `defend` formally attack and restore beliefs (internally modeled as "defeaters" — see `test_defeat_justifications`-style tests).
- **Tracks provenance**: beliefs cite source files, with hash-based staleness checks, line-pinned references, and quote verification.

## 2. Architecture

Layered, local-first, zero-required-dependency design:

```
┌──────────────────── Interfaces ─────────────────────┐
│ cli.py   mcp_server.py   api.py   mind_service.py   │
└────────────────────────┬────────────────────────────┘
┌───────────────────── Engine ────────────────────────┐
│ network.py   contradictions.py   verify.py          │
│ repair.py    repair_premises.py  derive.py          │
└────────────────────────┬────────────────────────────┘
┌──────────────────── Persistence ────────────────────┐
│ storage.py (SQLite, default)   pg.py (Postgres)     │
└─────────────────────────────────────────────────────┘
  Side rails: import/export (import_*, export_*, build_wiki)
              provenance (check_stale, check_quotes, merkle)
              AI (llm, ask, compact, cluster, embeddings)
              governance (metadata, propose_update, review*, report*)
```

### ⚠️ The `reasons/` vs `reasons_lib/` question

The most unusual structural decision is **two nearly-mirror packages**, both shipped (`packages = ["reasons", "reasons_lib"]`). Comparing the trees:

- `reasons/` is a **superset**: it additionally contains `check_quotes.py`, `embeddings.py`, and `merkle.py`.
- Entry points bind to `reasons.cli:main` and `reasons.mcp_server:main` — never `reasons_lib`.
- The README never mentions `reasons_lib`.

The two plausible readings: (a) `reasons_lib` is the implementation core and `reasons` is a public facade that also hosts newer features (embeddings/Merkle/quote-checking postdate the split), or (b) this is transitional duplication from a package rename. **Read `reasons/__init__.py` and `reasons_lib/__init__.py` before touching anything shared** — if one re-exports from the other, it's a facade; if both define logic, treat `reasons/` as authoritative and expect drift. This is the first thing I'd verify in this codebase.

Note also that several test files (`test_research.py`, `test_summarize.py`, `test_topics.py`, `test_outlist.py`, `test_dialectical.py`, the `test_defeat_*` / `test_classify_defeaters` family) have **no same-named module** — those behaviors live inside existing modules, which tells you where the dialectical and research logic actually hides.

## 3. Key Components

| Group | Modules | Responsibility |
|---|---|---|
| Core engine | `network.py` | The belief graph; IN/OUT propagation, retraction cascades, restoration; a dependents index (`test_dependents_integrity`, `test_dangling_dependents` protect it) and a cache (`test_network_cache`) |
| Contradiction handling | `contradictions.py` | Nogood recording, dependency-directed backtracking, defeater classification and scoping |
| Integrity | `verify.py`, `repair.py`, `repair_premises.py` | Consistency checks and repairs of nodes/premises |
| Persistence | `storage.py`, `pg.py`, `merkle.py` | SQLite default (`reasons.db`); `test_pg_dispatch` shows a backend-dispatch seam for optional Postgres; `merkle.py` content-hashes for integrity/sync |
| Interfaces | `cli.py`, `mcp_server.py`, `mcp_client.py`, `api.py`, `mind_service.py`, `pubsub.py` | CLI (~30 subcommands), MCP server *and* client (the system can consume tools during `ask` — `test_ask_mcp`), a service surface with pub/sub change events (`test_sync_agent` suggests live agent sync) |
| Import/export | `import_beliefs.py`, `import_agent.py`, `hf.py`, `export_markdown.py`, `export_card.py`, `build_wiki.py` | beliefs.md + nogoods.md import (auto-detected sibling file), agent-session import, HuggingFace registries (`test_hf_default_org` implies a default org), markdown/card/wiki output; JSON round-trip covered by `test_roundtrip` |
| Provenance | `check_stale.py`, `check_quotes.py` | Hash-based staleness with line-pinned granularity (a pinned node is stale only if *those lines* changed; text found elsewhere is MOVED); verification that `«…»` quotes exist in sources |
| AI layer | `llm.py`, `derive.py`, `ask.py`, `compact.py`, `cluster.py`, `embeddings.py` | Provider-agnostic LLM access (langchain behind extras), budgeted derivation (`test_derive_budget`), Q&A/research over the network, token-budgeted context summaries, semantic clustering, embedding vectors for `similar` |
| Governance | `metadata.py`, `propose_update.py`, `review.py`, `review_premises.py`, `review_justifications.py`, `report_belief.py`, `report_gated.py` | Access tags, a propose→review→report pipeline, and gated reports that respect visibility tags |

## 4. Data Flow

1. **Ingest**: `reasons add` (premise or SL/CP-justified node), `import-beliefs` (beliefs.md), `import-agent`, HF import, LLM-assisted `derive`. All write nodes + justifications through `storage.py`/`pg.py`.
2. **Propagate**: `network.py` recomputes IN/OUT (valid = all inlist IN *and* all outlist OUT; a node is IN if *any* of its justifications is valid — the "any mode" in `test_any_mode`). Every change is appended to the audit log (`reasons log`).
3. **Provenance maintenance**: `hash-sources` backfills file hashes; `pin-lines` pins a node to lines with their own hash; `check-stale` flags IN nodes whose sources drifted; `check-quotes` verifies quotations; `check-quotes`/`check-stale` exit non-zero on problems (CI-friendly).
4. **Query/explain**: `status`, `show`, `explain` (why is this IN/OUT), `trace` (which premises does this rest on), `search`/`lookup` (keyword; OUT nodes hidden by default), `similar` (cosine over stored embedding vectors), `ask` (LLM over the network, optionally using MCP tools).
5. **Dialectic & repair**: `challenge` → target goes OUT (recorded as a defeater); `defend` restores it; `nogood` triggers backtracking that retracts a responsible premise.
6. **Consume/export**: JSON, `export-markdown` (round-trips with import), single belief "cards", a generated wiki, gated reports — or live consumption by agents through `mcp_server.py` / `mind_service.py` with `pubsub.py` change events.
7. **Compact for LLM context**: `reasons compact --budget N` produces a token-budgeted summary for injection into prompts.

## 5. Dependencies

**The core installs with zero third-party dependencies** (`dependencies = []`) — SQLite via stdlib `sqlite3`, CLI via `argparse`. Every capability beyond the core is an opt-in extra in `pyproject.toml`:

- `pg` → `psycopg` (Postgres backend)
- `cluster` → `sentence-transformers`, `scikit-learn` (semantic clustering)
- `mcp` → `mcp` SDK (server/client)
- `llm` / `api` / `vertex` / `openai` → langchain-anthropic, langchain-google-vertexai, openai
- `langfuse` → LLM observability/tracing
- `test` / `test-pg` → pytest, pytest-cov, pyyaml (pyyaml presumably parses beliefs.md)

This is a deliberate deployment decision: `uvx ftl-reasons <cmd>` works anywhere with Python ≥3.10, and heavyweight ML stacks never leak into a lightweight install.

## 6. Entry Points

Two console scripts (declared in `pyproject.toml`):

- **`reasons`** → `reasons.cli:main` — the ~30-command CLI (`init`, `add`, `retract`/`assert`, `status`, `explain`, `trace`, `challenge`/`defend`, `nogood`, `search`/`similar`/`lookup`/`embed`, `check-stale`/`check-quotes`, `compact`, import/export family).
- **`reasons-mcp`** → `reasons.mcp_server:main` — exposes the belief store as an MCP server so agents (Claude, etc.) can query, challenge, and update beliefs.

Tests run via `uv run --extra test pytest tests/` (CI in `.github/workflows/tests.yml`; the `test-pg` extra hints at a Postgres job). The presence of `CLAUDE.md` and `.claude/skills/reasons/SKILL.md` shows the repo is developed agent-assisted and teaches assistants the CLI — keep these in sync when adding commands.

## 7. Configuration

There's no config file; configuration is **environment variables + CLI flags + extras**:

- `REASONS_EMBED_URL` / `REASONS_EMBED_MODEL` — the OpenAI-compatible embeddings endpoint (e.g., local llama.cpp).
- Install-time feature selection via extras (see §5).
- Per-command flags: budgets, filters (`--status`, `--premises`, `--challenged`, `--visible-to`), output formats, staleness-check modes (`--git`, `--upgrade-hashes`).
- Database location: `reasons init` creates `reasons.db` in the working directory (one sits at the repo root — the repo is dogfooded locally; check whether it's gitignored).

## 8. Module Boundaries

Inferred rules (verify against imports before relying on them):

- **Interfaces → engine → persistence**: `cli.py`, `mcp_server.py`, `api.py`, `mind_service.py` may use `network.py` and `storage.py`/`pg.py`; the engine never imports interfaces.
- **Import/export are leaves**: `import_*` / `export_*` / `build_wiki` sit at the edges; nothing depends on them.
- **Provenance is a side rail**: `check_stale`, `check_quotes`, `merkle` read the store and sources; they don't participate in propagation.
- **Embeddings bypass the pg dispatch**: README states vectors are "SQLite only," so `embeddings.py` does not route through `pg.py` — a real exception to the backend abstraction.
- **The `reasons`/`reasons_lib` split is the open boundary question** (see §2). Until settled: make feature changes in `reasons/`, and diff against the `reasons_lib` mirror if a module exists in both.

## 9. Extension Points

1. **New CLI subcommand** in `cli.py` — the established pattern is one module per command family; add the module, wire it into `main`, mirror to `reasons_lib` if applicable, update `CLAUDE.md` / the Claude skill.
2. **New importer/exporter** — follow `import_beliefs.py` (with auto-detection of sibling files) or `export_card.py`; `test_roundtrip` shows JSON export/import is expected to round-trip, so preserve that contract.
3. **New storage backend** — extend the dispatch in `pg.py` (the seam proven by `test_pg_dispatch`).
4. **New MCP tool** in `mcp_server.py` — anything expressible as a CLI command can be exposed to agents.
5. **New LLM capability** — `llm.py` + a new pyproject extra (the extra-per-capability pattern keeps the core at zero deps).
6. **New metadata/gating semantics** — `metadata.py` plus enforcement points in search/report (`report_gated.py`), following the access-tag pattern.

## 10. Known Constraints

- **Local-first, single-database**: SQLite default; the Postgres path is optional. No evidence of a multi-writer concurrency model — assume single-process or SQLite-locking semantics until `mind_service.py`/`pubsub.py` prove otherwise.
- **Embedding endpoint paranoia is by design**: observed llama.cpp builds returned altered vectors for batched/concurrent requests, so `embed` sends one text per request by default and verifies batch equality before using larger batches; a model that changes dimension under the same name is an error, not a warning. Vectors are L2-normalized on storage.
- **Embeddings are SQLite-only** — the one backend feature that doesn't survive a Postgres deployment.
- **Data-leak awareness**: `embed` sends node text to external endpoints by default; `--status IN` and `--visible-to` exist as mitigations. Similarly, search/lookup hide OUT nodes unless `--show-out` — a deliberate default for sharing outputs.
- **Propagation appears recompute-based** (`reasons propagate` exists as a manual recompute) — per-command propagation is fine at registry scale (hundreds of nodes per the README examples), but nobody has claimed large-graph performance.
- **Python ≥3.10**, stdlib-only core, extras gated at install time — compatibility burden is intentionally minimal.
- **Similarity scores are explicitly advisory** — the README states they're never grounds for merging/retracting beliefs; changes to belief status must flow through justifications, nogoods, or human challenge/defend.

---

## Topics to Explore

- [general] `reasons-vs-reasons-lib` — Settle the two-package question: read `reasons/__init__.py` and `reasons_lib/__init__.py` to determine facade vs. duplicated logic before editing any module present in both.
- [file] `reasons/contradictions.py` — The dependency-directed backtracking algorithm: how a nogood is recorded and how the system chooses *which* premise to retract. The most algorithmically interesting code in the repo.
- [function] `reasons/cli.py:main` — The declared entry point; its command dispatch is the fastest map of the entire system surface (~30 subcommands).
- [file] `reasons/pg.py` — The backend-dispatch seam between SQLite and Postgres; defines the contract a new storage backend must satisfy.
- [file] `tests/conftest.py` — Shared fixtures reveal canonical database setup/teardown, which package the tests actually import, and the de facto API conventions.

## Beliefs

- `core-runtime-has-zero-required-dependencies` — The installed package requires no third-party libraries; persistence and CLI come from the standard library, and every capability beyond the core ships as an optional pyproject extra.
- `entry-points-bind-to-reasons-package` — Both console scripts (`reasons`, `reasons-mcp`) resolve to callables in the `reasons` package, even though `reasons_lib` is also installed and shipped.
- `reasons-contains-modules-reasons-lib-lacks` — `check_quotes.py`, `embeddings.py`, and `merkle.py` exist in `reasons/` with no counterpart in `reasons_lib/`, making `reasons` a strict superset at the module level.
- `embeddings-are-sqlite-only` — Embedding vectors are stored per node and per model in SQLite only; the Postgres backend does not support them, making embeddings an exception to the storage dispatch layer.
- `retract-cascades-to-dependents` — Retracting an IN node marks every transitive dependent whose justifications break as OUT, and re-asserting the node restores those dependents without rederiving them.
