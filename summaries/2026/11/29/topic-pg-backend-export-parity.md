---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Check `reasons/pg.py` to understand whether the PG path yields an identically shaped dict (fields, sorts, filtering) — important for cross-backend portability.

# Cross-Backend Dict Shape Audit: `reasons/pg.py`

## Executive summary

The PG backend (`PgApi` in `reasons/pg.py`) is test-verified by `tests/test_pg_dispatch.py` to be called with the same argument names as the SQLite path's public API functions (`hash_sources(force=False, repos=None)`, `lookup(query=..., visible_to=..., include_out=False)`, etc.). That gives a strong *inferred* contract that the input side is aligned. However, the **return shapes cannot be fully verified from these observations alone**, because the SQLite read implementations live in `reasons/api.py` (not shown). What we *can* confirm is:

1. Which dict shapes PG produces (below).
2. Several **within-PG shape/sort inconsistencies** that will matter for parity if the SQLite path is stricter.
3. Two known PG-specific portability risks: FTS ranking (`ts_rank`) and a `LIMIT 20` applied before visibility/`OUT` filtering.

---

## Return shapes emitted by `PgApi` (verifiable from content)

| Method | Return shape | Ordering |
|---|---|---|
| `get_status` | `{"nodes":[{"id","text","truth_value","justification_count"}], "in_count","total"}` | `ORDER BY n.id` (deterministic) |
| `show_node` | `{"id","text","truth_value","source","source_url","source_hash","justifications":[{"type","antecedents","outlist","label"}],"dependents","metadata","created_at","updated_at","reviewed_at","verified_at","retracted_at"}` | `dependents = sorted(...)`; justifications `ORDER BY id` |
| `search(format="dict")` | `{"results":[{"id","text","truth_value","source","metadata"}], "neighbors", "count"}` | `ORDER BY ts_rank(...) DESC LIMIT 20` |
| `search(format="dict")` when no matches | `{"results": [], "count": 0}` — **no `neighbors` key** | n/a |
| `lookup` | markdown string | n/a |
| `list_nodes` | `{"nodes":[{"id","text","truth_value","justification_count"}], "count"}` | `ORDER BY n.id` |
| `list_gated` | `{"blockers": {blocker_id: {"text","gated":[{"id","text"}]}}, "gated_count", "blocker_count"}` | **no explicit `ORDER BY`** |
| `topics` | `{"topics":[{"topic","count"}], "total_nodes"}` | `sorted(..., key=(-count, word))` |
| `export_network` | `{"meta","nodes":{id: {...}}, "nogoods", "repos"}` | `ORDER BY id`; justifications `ORDER BY id`; private `_*` metadata stripped |
| `hash_sources` | `{"hashed":[{"node_id","source","hash","was_empty"}], "count"}` | sorted by node id |
| `check_stale` | `{"stale":[{"node_id","old_hash","new_hash","source","source_path","reason"}], "checked","stale_count","upgraded","sha_bumped":0}` | sorted by node id |
| `list_negative` | `{"negative":[{"id","text"}], "count","candidates","total"}` | `negative.sort(key=id)` |
| `list_repos` | `{"repos": {name: path}}` | n/a |
| `add_node` | `{"node_id","truth_value","type","premise_count"}` | n/a |
| `add_justification` | `{"node_id","old_truth_value","new_truth_value","changed"}` | n/a |
| `retract_node` | `{"changed","went_out","went_in"}` — target is prepended to `went_out` | cascade order from `_propagate` |
| `retract_node` (already OUT) | `{"changed": [], "went_out": [], "went_in": []}` | n/a |
| `assert_node` | `{"changed","went_out","went_in"}` — target is prepended to `went_in` | cascade order |
| `what_if_retract` | `{"node_id","already_out": False, "retracted":[{"id","text","depth","dependents"}], "restored":[...], "total_affected"}` | retracted/restored both `sorted(key=(depth, id))` |
| `what_if_assert` | Same shape with `already_in` flag | same sort |
| `challenge` | `{"challenge_id","target_id","changed"}` | n/a |
| `defend` | `{"defense_id","challenge_id","target_id","changed"}` | n/a |

Test confirmations of shape:
- `tests/test_pg.py::TestSearch::test_search_dict_format` asserts `results[0]["id"]`, `results[0]["truth_value"] == "IN"`, and `len(result["neighbors"]) >= 1`.
- `tests/test_pg.py::TestSearch::test_search_dict_no_results` asserts exact equality to `{"results": [], "count": 0}` — confirming the missing `neighbors` key on the empty path.

---

## Shape inconsistencies / portability risks found in `reasons/pg.py`

These are real risks even before comparing to SQLite:

### 1. `search(format="dict")` shape is unstable on empty
Empty path returns `{"results": [], "count": 0}` (no `neighbors`), while the non-empty path returns `{"results": ..., "neighbors": ..., "count": ...}`. Any caller doing `result["neighbors"]` unconditionally will break *only* on the PG empty case. If the SQLite `api.py` `search` consistently returns `neighbors`, this is a parity bug.

### 2. `search` applies `LIMIT 20` **before** visibility/`OUT` filtering
In `PgApi.search`, `matched_rows = cur.fetchall()` is already capped at 20 by the SQL, and *then* the loop applies `if not include_out and tv == "OUT": continue` and `_is_visible(...)`. Result: up to 20 matches filtered down to fewer, potentially missing visible matches ranked 21+. If SQLite's `search` filters during the query, result counts will diverge.

### 3. `search` ranking is dialect-specific
`ORDER BY ts_rank(to_tsvector('english', text), plainto_tsquery('english', %s)) DESC`. SQLite's equivalent uses FTS5 `bm25()` (see `nodes_fts` in `storage.py`). For multi-match ties, **top-20 selection and order will likely differ across backends** even when underlying rows match.

### 4. `list_gated` lacks a deterministic `ORDER BY`
```python
cur.execute("SELECT n.id, n.text, n.metadata, j.outlist FROM rms_nodes n "
            "JOIN rms_justifications j ... AND j.outlist != '[]'::jsonb", (pid,))
candidates = cur.fetchall()
```
No `ORDER BY`. The `blockers` dict is insertion-ordered, so **`blockers` key order and the order of `gated` entries depend on PG's plan**. If callers (or the SQLite path) rely on sorted output, this diverges.

### 5. `retract_node` vs `assert_node` have asymmetric list membership
- `retract_node` returns `"went_out": [node_id] + went_out` (target in `went_out`).
- `assert_node` returns `"went_in": [node_id] + went_in` (target in `went_in`).

This is *internally* symmetric, but cross-backend parity requires the SQLite `api.py` to make the same choice. The tests in `test_pg.py` only assert `"a" in result["went_out"]` / `"a" in result["went_in"]` — they do **not** verify the target is excluded from the opposite list.

### 6. `what_if_*` uses different keys than `retract_node`/`assert_node`
`what_if_retract`/`what_if_assert` return `retracted` / `restored` lists, while `retract_node`/`assert_node` return `went_out` / `went_in`. This is presumably intentional (dry-run vs. apply), but any code that treats them uniformly would need a shim.

### 7. `get_status` visibility filtering is post-query
`PgApi.get_status(visible_to=...)` runs `SELECT ... FROM rms_nodes WHERE n.domain_id = %s ORDER BY n.id`, then filters via `_is_visible(meta, visible_to)` in Python. `PgApi.list_nodes(visible_to=...)` instead pushes `n.metadata->'access_tags' <@ %s::jsonb` into SQL. So **within PG, the two visibility paths are implemented differently** — same semantics only if `_is_visible` mirrors the JSONB containment check exactly. That's a comparison point for `api.py`'s SQLite implementations, which can't use JSONB.

### 8. `show_node` returns empty string (not `None`) for missing timestamps
`_fmt_ts(val)` returns `""` for `None`. This matches the SQLite default `''` in `storage.py` schema (`created_at TEXT DEFAULT ''`), but if `api.py` returns `None`, that's a mismatch.

---

## What kinds of parity the tests *do* lock down

From `tests/test_pg_dispatch.py`, these are the concrete contracts guaranteed today:

- **Argument-name parity**: `_pg_dispatch` calls the `PgApi` method with the same keyword names used by the public API function — verified for `hash_sources(force, repos)`, `check_stale(repos, upgrade_hashes, git_aware)`, `lookup(query, visible_to, include_out)`, `list_negative(visible_to, model, skip_llm)`, `add_repo(name, path)`, `show_node(node_id)`.
- **Some return-field presence**: from `tests/test_pg.py`, `get_status` → `total`, `in_count`, `nodes`; `show_node` → `id`, `truth_value`, `justifications`, `dependents`, `metadata`; `search(dict)` → `results`, `count`, `neighbors`; `list_nodes` → `nodes`, `count`; `list_gated` → `blockers`, `gated_count`, `blocker_count`; `export_network` → `meta`, `nodes`, `nogoods`, `repos`.

What is **not** locked down: whether SQLite's `api.py` returns the same dict on the empty `search` case (with or without `neighbors`), the same key for `retract_node`/`assert_node`, the same sort rules (especially `list_gated`), or the same ranking for `search`.

---

## What's missing to complete the audit

The observations do **not** include `reasons/api.py`, which contains the SQLite-side `get_status`, `show_node`, `search`, `lookup`, `list_nodes`, `list_gated`, `topics`, `hash_sources`, `check_stale`, `list_negative`, `export_network`, `add_repo`, `list_repos`, plus the transform pipeline that `_pg_dispatch` mirrors. Without it:

- We can confirm PG *produces* a shape, but not that SQLite *produces the same shape*.
- We cannot confirm that sort keys the tests don't exercise (e.g., `list_gated` blocker order) match.
- We cannot confirm that `search`'s dialect-specific ranking is masked by any normalization in `api.py`.

Also not shown: `PgApi._expand_neighbors`, `_format_results`, `_find_dependents`, `_is_visible`, `_challenge_internal`, `get_log`, `compact`, `add_nogood`, `find_culprits`, `explain_node`, `trace_assumptions`, and the tail of `remove_justification` (whose return the test at `tests/test_pg.py::TestRemoveJustification::test_remove_one_of_two` implies is `{"removed", "remaining", "old_truth_value", "new_truth_value", "changed"}`).

## Topics to Explore

- [file] `reasons/api.py` — The SQLite read-side implementations that `_pg_dispatch` mirrors; needed to confirm field names, sort keys, and empty-state shapes match `PgApi`.
- [function] `reasons/pg.py:_is_visible` — Determines whether the Python-side visibility filter in `get_status` matches the SQL `metadata->'access_tags' <@ %s::jsonb` filter in `list_nodes`.
- [function] `reasons/pg.py:PgApi.search` — The `LIMIT 20` before filtering and `ts_rank`-based ordering are the most likely source of cross-backend divergence.
- [function] `reasons/api.py:_pg_dispatch` — The dispatch shim that defines the argument-name contract between the public API and `PgApi`; easy place for a parity regression to hide.
- [general] `search-order-parity` — Compare `ts_rank` vs FTS5 `bm25()` on the same corpus to see whether top-20 selection is stable across backends.

## Beliefs

- `pg-get-status-returns-fixed-shape` — `PgApi.get_status` always returns `{"nodes", "in_count", "total"}` with each node containing exactly `id/text/truth_value/justification_count`, ordered by `id`.
- `pg-search-empty-shape-differs` — `PgApi.search(format="dict")` emits `{"results": [], "count": 0}` on no-match but `{"results", "neighbors", "count"}` on match, so the `neighbors` key is conditional.
- `pg-search-limits-before-filter` — `PgApi.search` caps the SQL query at 20 rows *before* `OUT` and `visible_to` filtering, so the returned `count` can be smaller than the number of qualified matches.
- `pg-retract-and-assert-are-mirrored` — `retract_node` puts the target in `went_out`, and `assert_node` puts it in `went_in`, matching each other and expected to be mirrored by the SQLite path.
- `pg-list-gated-has-no-deterministic-order` — `PgApi.list_gated` issues no `ORDER BY`, so blocker insertion order is plan-dependent and may differ from the SQLite path.
- `dispatch-contract-is-argument-parity-only` — `tests/test_pg_dispatch.py` verifies keyword-name parity between public API and `PgApi` but not return-value shape equality for empty/edge cases.
