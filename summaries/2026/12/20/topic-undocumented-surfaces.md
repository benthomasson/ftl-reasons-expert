---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: `mcp_server.py`, `ask.py`, `pg.py`, and `pubsub.py` have tests but no README coverage; determine whether the README or the code is behind.

# The README is behind — the code is ahead

The question is really asking about direction of drift: "code behind" would mean the README describes features that don't exist in the codebase. "README behind" means the code contains shipped features the docs never mention. Every signal in these observations points one way: **the code is ahead, and it's not close.** All four modules are wired into packaging, integrated with the core, and (per the premise) tested. The README — and the CHANGELOG and CLAUDE.md — simply stopped keeping up.

## The four modules, at a glance

| Module | Size | What it is | How we know it's shipped, not experimental |
|---|---|---|---|
| `reasons/mcp_server.py` | 600 lines | MCP server exposing belief tools over stdio | Registered as console script `reasons-mcp` in pyproject.toml (lines 25–27); has its own `mcp` extra (line 18); docstring contains end-user onboarding |
| `reasons/ask.py` | 566 lines | Natural-language Q&A over the network (FTS5 retrieval + LLM tool loop) | Depends on `reasons/llm.py` (line 14, `from .llm import invoke_model`), backed by the `llm`/`api`/`vertex`/`openai` extras |
| `reasons/pg.py` | 3,738 lines — largest file observed | PostgreSQL-native storage backend, per-operation transactions, multi-tenant | Has dedicated `pg` and `test-pg` extras (pyproject lines 15–16); complete schema, constraints, indexes |
| `reasons/pubsub.py` | 124 lines | In-process pub/sub for truth-value change events | Integrated into the core write path — `publish()` is "Called by `_with_network.__exit__` after save completes" (per its docstring, lines 2–4) |

## Evidence 1: Packaging treats them as shipped product

pyproject.toml line 27 registers `reasons-mcp = "reasons.mcp_server:main"`. A user who follows the README's Install section (≈lines 16–32: `pip install ftl-reasons`, `uv tool install`, `uvx`) gets a `reasons-mcp` binary on their PATH that no documentation mentions. Its only onboarding lives in the module's own docstring (lines 6–8: "Add to Claude Code: `claude mcp add reasons -- reasons-mcp`").

The extras matrix (pyproject lines 13–23) is the install guide for exactly these undocumented features — `pg`, `test-pg`, `mcp`, `cluster`, `api`, `vertex`, `langfuse`, `openai`, `llm`. The README's Install section shows no extras at all. The existence of a dedicated `test-pg` extra means the project maintains a separate test environment for a backend the README doesn't admit exists.

Note the compensating behavior: `mcp_server.py` raises an ImportError carrying its own install instructions ("Install with: pip install 'ftl-reasons[mcp]'", lines 17–20), and pg.py's docstring does the same ("Requires psycopg v3: pip install 'psycopg[binary]>=3.1'", line 5). When the code carries its own documentation, the docs have already fallen behind.

## Evidence 2: The modules are mature and integrated, not prototypes

- **`mcp_server.py`** wraps the `reasons.api` layer into a tiered tool surface ("--- Tier 1: Core ---", ≈line 53). The `search` tool (≈line 57) mirrors the CLI's parameters (format, depth, include_out, limit, offset), and `_find_db` (≈line 29) replicates the CLI's database-discovery walk so behavior stays consistent.
- **`ask.py`** is a designed UX, not a sketch: three prompt variants (`ASK_PROMPT` ≈line 20, `FINAL_ASK_PROMPT` ≈line 48, `SIMPLE_ASK_PROMPT` ≈line 72), a tool loop letting the model request more searches, a hard refusal contract ("I don't have enough beliefs in the network to answer this question"), and citation rules.
- **`pg.py`** defines five tables in its `SCHEMA` (line 21 onward: `rms_nodes`, `rms_justifications`, `rms_nogoods`, `rms_propagation_log`, `rms_network_meta`) with CHECK constraints, FKs with ON DELETE CASCADE, JSONB columns, and a `domain_id UUID` in every primary key (e.g. `rms_nodes`, lines 22–37) — multi-tenancy and concurrent writers, per the docstring. Meanwhile the README is SQLite end-to-end: `reasons init` creates reasons.db, and the semantic-search section flatly states "SQLite only."
- **`pubsub.py`** is a library-level extension point — frozen `ChangeEvent` (≈lines 18–29), `subscribe`/`unsubscribe`/`publish`, per-db-path or global subscriptions, with careful semantics (batched post-commit events only, no intermediate cascade states, subscriber exceptions logged rather than propagated). The README has no Python-API section at all, so this surface is invisible to its readers.

## Evidence 3: Version arithmetic dates the drift

- pyproject.toml line 6: `version = "0.59.0"`.
- CHANGELOG.md line 6: newest entry `## [0.18.0] - 2026-04-25`.
- **That's 41 minor releases with no changelog entries** — and none of the four modules appears anywhere in the changelog, so they landed either inside that gap or were never changelogged at all.
- The README hasn't been frozen at 0.18.0 either — it has *diverged*. It documents things the changelog doesn't (`--visible-to` on `embed` and `check-quotes` in the Commands table; the changelog's 0.18.0 `--visible-to` list covers only show/list/search/lookup/status/explain/trace/export/export-markdown/compact). And it omits things the changelog does document (`derive` 0.7.0, `what-if` 0.5–0.6, `supersede` 0.4.0, `deduplicate` 0.12.0, `accept` 0.10.0, `sync-agent` and `add-justification` 0.17.0, `trace-access-tags` 0.18.0).
- CLAUDE.md is the stalest layer: it claims "211 tests covering all features" (vs. the README's 2,149) and its Project Structure list ends at `compact.py` — no `mcp_server.py`, `ask.py`, `pg.py`, `pubsub.py`, or `llm.py`.
- The README's Tests section (≈lines 230–240) enumerates what its 2,149 tests cover — "propagation, retraction cascades, ... search, and list" — with no MCP, ask, PG, or pubsub. Since the premise says those tests exist, the README misdescribes its own test suite. That's staleness, not curation.

## The counter-hypothesis, and why it fails

You could argue the README is a deliberately curated "core product" tour excluding optional integrations. But even granting that: the Install section is actively misleading for these features — `pip install ftl-reasons` alone cannot run the MCP server or the PG backend; the required extras exist only in pyproject.toml and runtime error messages. A changelog frozen 41 versions back and a 10× test-count disagreement between README and CLAUDE.md are not curatorial choices. And critically, nothing observed shows the reverse direction — no README-documented feature is missing from the code. Every discrepancy points the same way.

## What these observations can't settle

- **"Have tests" is taken on faith** — no test files were observed. Names, counts, and skip conditions are unknown. The `test-pg` extra implies pg tests need psycopg (and likely a running Postgres); mcp/ask tests likely guard on their extras. If everything is skip-guarded, "tested" is conditional.
- **`cli.py` wasn't observed** — whether `ask` is a CLI subcommand and how the PG backend is selected (env var? flag?) is unknown. That determines whether the README gap hides user-facing commands or library-only surface. (Curiously, `ask.py` imports `subprocess` at line 10 — an unexplained invocation path.)
- **520 of `mcp_server.py`'s 600 lines are unseen** — the full tool inventory and tier structure are unknown.
- **`storage.py` wasn't observed** — the `_with_network` → `pubsub.publish` wiring is asserted only by pubsub.py's docstring, and the SQLite/PostgreSQL dispatch that pg.py assumes is unverified.
- **Whether "2,149" includes the four modules' tests.** If it does, someone updated the count without updating the prose — incremental half-updating, which is itself more drift evidence. If not, the count is stale too.
- **No git history** — the 0.18.0-vs-0.59.0 dating is inference from version numbers and feature flags, not commit dates.

## Topics to Explore

- [file] `tests/` — Verify the premise: locate the test files for mcp_server, ask, pg, and pubsub, count them against the README's "2,149 tests" claim, and check for importorskip/skipif guards that make them conditional on the `mcp`, `pg`, or `llm` extras.
- [file] `reasons/cli.py` — Determine whether `ask` is a user-facing subcommand and how the PostgreSQL backend is selected (flag vs. env var), which decides whether the README's omission hides CLI commands or library-only surface.
- [file] `reasons/mcp_server.py` — Read the ~520 unseen lines to inventory the full tool surface beyond "Tier 1: Core" (`search`, `show`); any README section would need this list.
- [file] `reasons/storage.py` — Find `_with_network` to confirm the pubsub `publish()` wiring and the SQLite/PostgreSQL dispatch that pg.py assumes; this is the integration point two undocumented modules hang off.
- [general] `docs-drift-timeline` — Use git tags and log history to date when the four modules landed relative to the last README/CHANGELOG updates, testing the 41-release-gap inference.

## Beliefs

- `changelog-lags-pyproject-version` — CHANGELOG.md's newest entry is 0.18.0 (line 6) while pyproject.toml declares version 0.59.0 (line 6), leaving 41 minor releases undocumented.
- `mcp-server-ships-as-console-script` — pyproject.toml lines 25–27 register `reasons-mcp = "reasons.mcp_server:main"`, so installing the package puts an MCP server binary on the user's PATH that the README never mentions.
- `pg-schema-keys-tables-by-domain-id` — Every table in pg.py's SCHEMA (line 21 onward) includes `domain_id UUID` in its primary key, making the PostgreSQL backend multi-tenant while the README presents SQLite as the only storage.
- `pubsub-emits-final-state-only` — pubsub.py's `publish()` (≈line 67) runs from `_with_network.__exit__` after save, so subscribers see only post-commit stable states and subscriber exceptions are logged, never propagated.
- `ask-depends-on-reasons-llm` — ask.py line 14 imports `invoke_model` from `reasons/llm.py`, a module absent from CLAUDE.md's Project Structure listing, so the ask feature requires an LLM dependency the README never discloses.
