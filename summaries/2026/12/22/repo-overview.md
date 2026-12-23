---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Repo Overview

# `ftl-reasons` — Repository Overview

**TL;DR:** A zero-dependency Python implementation of Doyle's (1979) Truth Maintenance System. It maintains a database of beliefs wired together by justifications, and automatically propagates retraction and restoration through the dependency graph. It's aimed at a specific modern problem: giving LLM agents (and humans) an auditable belief store that stays honest when source code or upstream assumptions change.

---

## 1. Purpose

Reasons tracks **nodes** (beliefs with truth values IN/OUT) connected by **justifications** (reasons a node is believed). The core value propositions:

- **Automatic retraction cascades**: retract a premise, and every derived belief that depends on it goes OUT.
- **Restoration without rederivation**: re-assert the premise, and dependents come back automatically.
- **Nogoods + dependency-directed backtracking**: when a contradiction is recorded, the system traces backward through the justification graph and retracts the *responsible premise* with minimal disruption — not an arbitrary node.
- **Non-monotonic reasoning**: outlists ("believe X unless Y") enable default assumptions, plus dialectical `challenge`/`defend` for formal argumentation.
- **Source grounding**: beliefs can cite source files, pin to line ranges, and record hashes — so staleness and falsified quotes are detectable (`check-stale`, `check-quotes`).

This is a tool for the "beliefs about a codebase" workflow: the README imports from a sibling `beliefs.md` registry, the repo ships its own `reasons.db`, and there's a Claude skill (`.claude/skills/reasons/SKILL.md`) — the project is dogfooded through AI-assisted development and is designed for human *and* agent co-use.

## 2. Architecture

Layered, stdlib-first, CLI-centric:

```
Interfaces:      cli.py  ·  mcp_server.py / mcp_client.py  ·  mind_service.py
Services:        check_stale · check_quotes · merkle · verify · repair* · review*
                 derive · ask · propose_update · compact · cluster · embeddings
                 report_belief · report_gated · build_wiki · export_card
Import/Export:   import_beliefs · import_agent · export_markdown · hf
Domain core:     network.py · metadata.py · contradictions.py
LLM plumbing:    llm.py · api.py (behind optional extras)
Persistence:     storage.py (SQLite) · pg.py (PostgreSQL, optional)
```

Key architectural decisions:

- **Zero required dependencies.** Persistence uses stdlib `sqlite3`; embeddings use plain HTTP against any OpenAI-compatible `/v1/embeddings` endpoint. Heavy features (Postgres, langchain, sentence-transformers, MCP) are opt-in extras.
- **In-memory domain, round-tripped to disk.** `network.py` holds the live graph; `storage.py` round-trips it to `reasons.db` (there's a dedicated `test_roundtrip.py`).
- **The two-package split — the biggest open question in the tree.** `reasons/` (36 modules) and `reasons_lib/` (33 modules) share identical file names, except that `reasons/` additionally contains `check_quotes.py`, `embeddings.py`, and `merkle.py`. Either `reasons` re-exports/wraps `reasons_lib` plus three extras, or the two are mirrored copies kept in sync by some process. **Verify which is authoritative before editing either.**
- **File-per-command-family**: the module list in `reasons/` maps almost 1:1 onto the README command table — a deliberate, flat layout rather than deep packages.

## 3. Key Components

- **`reasons/network.py`** — the heart. IN/OUT propagation, SL and CP justification handling, outlist semantics, nogoods, dependency-directed backtracking, explain/trace support. Test names reveal the edge cases it handles: diamond dependencies (`test_diamond` via dependency tests), multiple justifications, deduplication, dangling dependents.
- **`reasons/storage.py` + `reasons/pg.py`** — SQLite round-trip and an optional PostgreSQL backend; `test_pg_dispatch.py` implies a backend-dispatch mechanism. Embedding vectors are stored per node+model alongside a hash of the text they were computed from — but SQLite only, per the README.
- **`reasons/cli.py`** — ~30 subcommands (`init`, `add`, `retract`, `assert`, `nogood`, `challenge`, `defend`, `trace`, `embed`, `similar`, `check-stale`, `pin-lines`, `compact`, …). The composition root.
- **`reasons/mcp_server.py`** — second entry point (`reasons-mcp`); exposes the TMS as MCP tools so agents can query and update beliefs. `ask` is available over MCP (`test_ask_mcp.py`).
- **`reasons/check_stale.py`** — the densest grounding logic: whole-file hashes vs. line-pin hashes, MOVED detection (pinned text found at different lines), `--git` and `--upgrade-hashes` modes, whole-file fallback for binary/non-UTF-8.
- **`reasons/check_quotes.py`, `merkle.py`** — quote verification (`«…»`) and source-hash backfill (`hash-sources`). Note: these two plus `embeddings.py` exist *only* in `reasons/`, not `reasons_lib/`.
- **`reasons/llm.py` + `reasons/api.py`** — LLM provider abstraction behind the `llm`/`api`/`vertex`/`openai`/`langfuse` extras. Despite its name, `api.py` is almost certainly LLM-provider plumbing (the `api` extra installs `langchain-anthropic`), not a REST server — no web framework appears anywhere in the dependency set.
- **`reasons/embeddings.py`** — notably defensive: sends one text per request by default because some local llama.cpp builds silently corrupt batched/concurrent vectors; `--batch-size` verifies batched == solo vectors before proceeding.
- **LLM-assisted reasoning family**: `ask.py` (QA over the network), `derive.py` (proposes new derived nodes, token-budgeted per `test_derive_budget.py`), `review.py`/`review_justifications.py`/`review_premises.py`, `propose_update.py`, `contradictions.py`, `repair.py`/`repair_premises.py`.
- **`reasons/pubsub.py` + `mind_service.py`** — event bus plus a service component; `test_sync_agent.py` and `import_agent.py` suggest keeping an external agent's belief state synchronized with the database.
- **Interchange**: `import_beliefs.py` (beliefs.md + auto-detected nogoods.md), `export_markdown.py` (inverse), JSON `export`, `build_wiki.py`, `export_card.py`, `hf.py` (Hugging Face import/sync with a default-org convention).

## 4. Data Flow

1. **Mutation flow**: `reasons add/retract/assert/nogood` → `cli.py` → `network.py` propagates IN/OUT in memory → `storage.py` persists state + propagation audit log (surfaced by `reasons log`) → pubsub events for subscribers (`mind_service`).
2. **Grounding flow**: node carries a source ref (+ optional line pin + hash) → `check_stale.py` re-hashes and compares → FRESH/STALE/MOVED; `check_quotes.py` verifies quoted text against sources; `hash-sources` backfills.
3. **Interchange flow**: `beliefs.md` + `nogoods.md` → `import_beliefs.py` → graph in db (cascades then work on imported data) → reverse via `export-markdown`; JSON round-trip via `export`.
4. **Retrieval flow**: `search` (lexical) / `lookup` (ID-aware ranking) / `similar` (cosine over stored vectors; nodes with missing or stale vectors are reported and deprioritized until `embed` runs).
5. **Agent loop**: MCP client → `mcp_server.py` → core operations → `ask` answers questions; `compact --budget N` produces a token-budgeted summary for injecting the belief state back into an LLM context.

## 5. Dependencies

Runtime: **none** (`dependencies = []`). Everything is an optional extra, each mapping to one integration:

| Extra | Purpose |
|---|---|
| `pg` / `test-pg` | `psycopg` 3 for the PostgreSQL backend |
| `cluster` | `sentence-transformers` + `scikit-learn` for semantic clustering |
| `mcp` | `mcp>=1.0` for the agent server |
| `api` / `vertex` / `langfuse` / `openai` / `llm` | langchain-based LLM providers + observability |
| `test` | pytest, pytest-cov, pyyaml |

The rationale is auditable, install-anywhere core tooling; embeddings deliberately avoid any SDK (plain HTTP), which is also why the README documents defensive behavior around flaky local embedding servers.

## 6. Entry Points

- `reasons = "reasons.cli:main"` — the primary human interface; every feature is a subcommand.
- `reasons-mcp = "reasons.mcp_server:main"` — MCP server for agents.
- Distribution: `pip install ftl-reasons`, `uv tool install ftl-reasons`, or fully ephemeral via `uvx ftl-reasons <command>`.
- Tests: `uv run --extra test pytest tests/ -v` — 2,149 tests across 60+ files, with shared fixtures in `tests/conftest.py` and CI in `.github/workflows/tests.yml`. PG tests presumably require the `test-pg` extra.

## 7. Configuration

- **Feature availability via extras** — installing without extras yields a fully functional core; LLM/PG/cluster features are gated.
- **Environment variables**: `REASONS_EMBED_URL` and `REASONS_EMBED_MODEL` configure the embedding endpoint; expect standard provider API keys for the `llm` extras.
- **Per-project database**: `reasons init` creates `reasons.db` in the working directory — configuration is local to each project, not global. (The repo's own root contains a `reasons.db`.)
- **Per-node configuration**: source refs, line pins, labels, access tags (visibility via `--visible-to`, `--status IN`), outlists.
- **Agent guidance**: `CLAUDE.md` and `.claude/skills/reasons/SKILL.md` configure how Claude Code drives the CLI.

## 8. Module Boundaries

Inferred from the tree and packaging (verify in source):

1. **`storage.py`/`pg.py` own all database access.** Everything else operates on in-memory `network.py` graphs that round-trip.
2. **Interfaces sit at the top**: `cli.py` and `mcp_server.py` are the only composition roots (both are declared entry points); domain modules should never import them.
3. **LLM provider code is quarantined** in `llm.py`/`api.py` behind optional extras — no domain module should import langchain/openai directly.
4. **Visibility is a reporting concern, not a deletion concern**: OUT nodes stay in the database and are hidden from `search`/`lookup` by default (`--show-out` reveals them); access tags filter what's reported or sent to external endpoints.
5. **The `reasons`/`reasons_lib` mirror is itself a boundary question** — if they're duplicated copies, an edit to one silently diverges from the other. Resolve this before contributing.

## 9. Extension Points

- **New CLI subcommands** in `cli.py` (+ README command table, CHANGELOG, and a test file — the established pattern).
- **New justification semantics** in `network.py` (currently SL and CP).
- **New storage backends** following the `pg.py` dispatch pattern.
- **New LLM providers** via `llm.py` plus a new extra in `pyproject.toml`.
- **New interchange formats**: importers alongside `import_beliefs.py`/`hf.py`; exporters alongside `export_markdown.py`/`export_card.py`/`build_wiki.py`.
- **New verification checks** in the `check_stale.py`/`check_quotes.py`/`merkle.py` family.
- **New MCP tools** in `mcp_server.py`.
- **New agent harnesses** via `.claude/skills/reasons/SKILL.md`.

## 10. Known Constraints

- **Python ≥3.10**; core must stay stdlib-only, which constrains implementation choices throughout.
- **SQLite is the default and is single-writer**; embedding vectors are SQLite-only, so the PG backend has a reduced feature surface.
- **Batch propagation semantics**: `reasons propagate` recomputes all truth values — a synchronous, whole-network model rather than live concurrent updates.
- **Embedding throughput is deliberately slow** (one text per request) to defend against servers that silently corrupt batched vectors; this is a correctness-over-speed tradeoff.
- **Grounding assumes text files**: binary/non-UTF-8 sources are checked whole-file; `pin-lines` refuses ranges past EOF; MOVED detection is heuristic.
- **LLM features require extras + credentials**; the core commands must degrade gracefully without them.
- **No HTTP/REST API** — the CLI and the MCP server are the only interfaces.
- Actively developed (v0.59.0, maintained CHANGELOG), so expect the mirror-sync question in §8 to keep mattering.

---

## Topics to Explore

- [function] `reasons/cli.py:main` — Declared entry point and composition root; reading it maps every subcommand to its implementing module, the fastest way to learn this codebase.
- [file] `reasons/network.py` — The TMS engine: IN/OUT propagation, retraction cascades, restoration, nogoods, and dependency-directed backtracking; every other module is a client of it.
- [general] `reasons-vs-reasons-lib-duplication` — The two packages share 33 module names; determine whether `reasons` re-exports `reasons_lib` or they're mirrored copies, and find the sync mechanism before editing either.
- [file] `reasons/check_stale.py` — The densest grounding logic: line-pin hashes, MOVED detection, `--git` and `--upgrade-hashes` modes; a model for how this project handles incremental verification.
- [file] `reasons/mcp_server.py` — How the TMS is exposed as MCP tools for agents; pair with `tests/test_ask_mcp.py` to trace the question-answering path end to end.

## Beliefs

- `sl-justification-requires-inlist-in-and-outlist-out` — An SL justification is valid exactly when every inlist node is IN and every outlist node is OUT; a node is IN if any of its justifications is valid.
- `retraction-cascades-through-dependents` — Retracting a node marks every dependent whose justifications break as OUT, and re-asserting it restores them automatically without rederivation.
- `nogood-detection-triggers-premise-targeted-backtracking` — Recording a nogood makes the system trace backward through the justification graph and retract a responsible premise, not an arbitrary node.
- `core-has-zero-required-runtime-dependencies` — `pyproject.toml` declares `dependencies = []`; storage defaults to stdlib sqlite3 (`reasons.db`), and every external integration (psycopg, langchain, mcp, sentence-transformers) ships as an optional extra.
- `reasons-has-three-modules-absent-from-reasons-lib` — `check_quotes.py`, `embeddings.py`, and `merkle.py` exist only under `reasons/`; the other 33 module names are mirrored across both packages.
