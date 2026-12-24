---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Trace active blockers, retracted premises, dependent counts, and IN/OUT counts to either a portable `api.*` function or a `PgApi` method.

# Tracing Blockers, Retractions, Dependents, and IN/OUT Counts Through the Two-Tier API

## Summary

The observations let us trace the **consumers and data shapes** for all four concepts with confidence, and they fully document the dispatch architecture that any backend trace must follow. However, the two queries that would have answered the question definitively — `inventory_portable_api_functions` and `inventory_pgapi_methods` — both returned **zero matches**, which contradicts known facts (the test file imports 12+ functions from `reasons.api` and exercises `PgApi.get_status`, `show_node`, `import_json`, `import_beliefs`, and `import_agent`). Those inventories failed, so the *producer* of the blocker/gated statistics cannot be named from these observations alone.

| Concept | Portable side | Pg side | Status |
|---|---|---|---|
| Active blockers | Result dict `{blockers, blocker_count, gated_count}` consumed by CLI/MCP/report | No gated-related `PgApi` method observed | **Producer unconfirmed** |
| Retracted premises | `Network.retract()` (portable operation), `retracted_at` field | `PgApi.import_agent` returns `claims_retracted` | **Confirmed on both** |
| Dependent counts | Computed at render time from justification edges | None needed (graph fetched via export) | **Confirmed derived** |
| IN/OUT counts | Derived from per-node `truth_value` at render time | `PgApi.get_status` aggregate dict | **Partially confirmed** |

## 1. The dispatch architecture (how anything reaches `PgApi`)

`reasons/api.py` is the portable layer: it imports `Network`, `Storage`, `PROPOSALS_SCHEMA`, `build_meta`, and `sqlite3` (per the layering snapshot) — and notably does **not** import `reasons.pg` at module level, so the Postgres dependency is almost certainly lazy, inside `_pg_dispatch`.

The contract, proven by `tests/test_pg_dispatch.py`:

- **Backend selection happens in the CLI** via `_backend_kwargs` (cli.py): it returns either `{"db_path": ...}` (SQLite default) or `{"pg_conninfo": ..., "domain_id": ...}` (from `--pg`/`--domain-id` flags or `REASONS_PG_CONNINFO`/`REASONS_PROJECT_ID` env vars). The Pg path **requires a domain_id** — `test_pg_missing_domain_id_exits` shows it exits otherwise.
- **Portable functions accept both kwargs.** With `pg_conninfo` set, the call is funneled through `_pg_dispatch(conninfo, domain_id, method_name, **kwargs)`, which opens `reasons.pg.PgApi` as a **context manager** (`__enter__`/`__exit__` are mocked in every test) and forwards the method call with kwargs intact (`test_dispatch_passes_kwargs` proves `show_node` receives `node_id="a"` verbatim).
- **Not everything is dual-backend**: `_require_sqlite(args, "hash-sources")` exits when Pg is configured, so `hash_sources` is SQLite-only.
- **Dispatch can nest**: `export_markdown(pg_conninfo=...)` internally calls `export_network(...)` (the tests patch `reasons.api.export_network`), which is the function that actually dispatches. The renderer stays portable; only data fetching is backend-specific.

## 2. Active blockers

**Semantics**: a blocker is an IN node sitting in an OUT belief's justification **outlist**. This is proven by the test fixture in `TestExportMarkdownPgPath`: `gated-c` is `OUT` with `{"type": "SL", "antecedents": ["premise-a"], "outlist": ["blocker"], "label": "gated"}` while `blocker` is `IN`. `mcp_server.py:560` states the inverse view: these are "beliefs that would come IN if their blocker was retracted."

**Data shape**: `result["blockers"]` maps `blocker_id → {text, gated: [...]}` plus scalars `blocker_count` and `gated_count` (report_gated.py:49, 54).

**Consumers** (all confirmed):
- `reasons/cli.py:2316-2328` — the `list-gated` command (named at report_gated.py:103): guards on empty `result["blockers"]`, then prints blocker ids / `[id] text` pairs.
- `reasons/cli.py:527` — a stats block prints `Blockers: {result['blocker_count']}`.
- `reasons/mcp_server.py:568-569` — an MCP tool iterates `sorted(result["blockers"].items())`.
- `reasons/report_gated.py:73-80, 134-141` — sorts blockers by descending `len(info["gated"])` (the dependent count) and enriches each with `blocker_details.get(bid, {})`.

**Producer**: unknown. `report_gated(gated_data, retracted_premises, blocker_details, ...)` at report_gated.py:161 is a **pure renderer** — it receives pre-assembled dicts, exactly like `report_belief` in `report_belief.py`, which takes `node_detail`, `explain_steps`, `premises_data`, `source_chunks` and never touches storage. The function that assembles `gated_data` — and whether it's an `api.list_gated()`-style function with a matching `PgApi` method, or CLI-side computation over `export_network` output — is not in the observations.

## 3. Retracted premises

This is the one concept traced to **both** backends with confidence:

- **Data model**: `retracted_at: str = ""` on a dataclass in `reasons/__init__.py:49` (the same package root that defines `Justification`, imported by api.py — the portable data model lives here). Renderers also read `retract_reason` / `stale_reason` metadata (compact.py:100-102, export_markdown.py:102-105), treating them interchangeably.
- **Operation**: `network.retract(node_id)` — a portable `Network` method. `import_agent.py:277-321` shows the full flow: collect `retract_after`, set `metadata["_retracted"] = True` (line 311), call `network.retract(node_id)` per node (line 320), and count `claims_retracted` (line 330). Line 402's comment mentions `_propagate()` handling the flag.
- **Semantics**: retraction cascades — derive.py:37: "When a base premise is retracted, all derived conclusions that depend on it cascade OUT."
- **Pg parity**: `TestImportAgentDispatch` proves `PgApi.import_agent` exists and returns the same `claims_retracted` key in its result dict. So retraction is implemented twice (portable `Network.retract` vs. server-side in `PgApi.import_agent`) under a shared result contract.
- **In the gated report**, retracted premises are "fixed defects" (report_gated.py:3) — the historical counterpart to active blockers: premises that *used* to gate beliefs but are now OUT.

## 4. Dependent counts

Dependents are **never persisted**. The export format (the `EXPORT_DATA` fixture) stores only forward justification edges; `test_dependents_reconstructed` proves export_markdown rebuilds the reverse relation at render time ("premise-a is an antecedent of derived-b and gated-c, so it should show dependents"). In the gated domain, a blocker's dependent count is `len(kv[1]["gated"])`, used as the sort key at report_gated.py:78 and :139. Conclusion: dependent counts are computed by portable rendering/aggregation code from the justification graph in both backends; the backend only needs to fetch the graph (e.g., via `export_network`).

## 5. IN/OUT counts

Treat the zero-match `in_count|out_count|n_in|n_out` result with suspicion: `export_card.py:63` contains the literal `out_count` (`out_count / total * 100`), so the search was either scoped to api.py/pg.py only or the index is incomplete. What the evidence does support:

- **No persisted count fields.** What's persisted is per-node `truth_value` (IN/OUT); tallies are computed at render time — export_card.py:63 derives a retraction percentage, and compact.py:95-101 renders an "## OUT (retracted)" section over `out_nodes`.
- **The Pg aggregate surface is `PgApi.get_status`**, mocked as returning `{"total": 5}` in `test_dispatch_calls_pgapi_method`. The CLI stats block at cli.py:527 reads `result['blocker_count']` from what is presumably the same status-style dict, so IN/OUT totals likely live there under key names the regex didn't guess.

## What the observations can't tell us

1. **Both inventories returned 0 matches** despite contradicting the test file — these are the exact queries that would name the `api.*` function and `PgApi` methods for gated/blocked stats.
2. **`reasons/pg.py` source is entirely absent** — we can't tell whether counts are SQL aggregates or Python-side computation over fetched rows.
3. **cli.py context around lines 527 and 2316-2328** — which api call produces `result` is not shown.
4. **mcp_server.py around line 560** — which tool wraps the blockers result is not shown.
5. **tests/test_pg_dispatch.py was truncated** (300 of 573 lines) — later dispatch tests may cover a gated/status function.

## Topics to Explore

- [function] `reasons/api.py:_pg_dispatch` — The single funnel through which every pg-capable call reaches `PgApi`; reading it reveals the method-name/kwargs convention and the lazy `reasons.pg` import.
- [file] `reasons/pg.py` — The `PgApi` class; determine whether gated/blocked stats and IN/OUT counts are SQL aggregates or Python-side computation, and whether a `list_gated`-style method exists.
- [file] `reasons/cli.py` — The unread regions around line 527 (stats block reading `result['blocker_count']`) and lines 2316-2328 (`list-gated` output loop) reveal which api function assembles the blockers result.
- [function] `reasons/report_gated.py:report_gated` — A pure renderer over `gated_data`, `retracted_premises`, and `blocker_details`; tracing its caller shows where those dicts originate and which backend call feeds them.
- [general] `tms-gating-and-retraction-semantics` — SL justifications with antecedents/outlists (derive.py docstrings, the `EXPORT_DATA` fixture, nogoods) explain why an IN outlist member is a "blocker" and why retraction cascades OUT.

## Beliefs

- `pg-conninfo-triggers-pgapi-dispatch` — Portable functions in `reasons/api.py` accept optional `pg_conninfo`/`domain_id` kwargs; when `pg_conninfo` is set the call is forwarded to a `PgApi` method via `_pg_dispatch` inside a context manager, otherwise it runs against the SQLite-backed `Network`/`Storage`.
- `in-outlist-member-causes-gated-out` — A belief is gated OUT exactly when an IN node appears in its justification outlist; `list-gated` reports those IN nodes as blockers along with the beliefs they gate.
- `network-retract-cascades-dependents-out` — Retraction is a portable `Network.retract()` operation that cascades dependent conclusions to OUT and records `retracted_at` plus a `retract_reason`/`stale_reason` in node metadata.
- `claims-retracted-shared-result-key` — Both backends report retraction counts under the same `claims_retracted` key: the SQLite path via the `network.retract` loop in import_agent.py, the Pg path via `PgApi.import_agent`.
- `export-format-contains-justifications-only` — The export/import JSON schema stores forward justification edges (antecedents/outlists) and per-node `truth_value` only; dependent lists, gated counts, and IN/OUT tallies are recomputed at render time rather than persisted.
