---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Function: search in reasons/pg.py

# `PgApi.search` — PostgreSQL full-text search over belief nodes

## Purpose

`search` is the read-side entry point for looking up belief nodes (RMS nodes) in PostgreSQL from free-text queries. It performs three jobs in one pass:

1. Run a **PostgreSQL full-text search** (or an ID substring fallback for empty queries).
2. **Filter results** by access-tag visibility and (optionally) OUT status.
3. **Expand to 1-hop neighbors** and render the combined result in one of several formats.

It exists so the CLI/MCP/API surface can search without loading the entire network into memory — every lookup is a couple of `SELECT`s against `rms_nodes` / `rms_justifications`.

## Contract

**Preconditions (implicit, not enforced):**
- `self.domain_id` is a UUID-shaped string matching `rms_nodes.domain_id`.
- `query` is a `str` (the function calls `query.strip()` unconditionally, so anything non-str raises `AttributeError`).
- If provided, `visible_to` must be an iterable supporting `in` (typically a set/list of tag strings). `_is_visible` does `all(t in visible_to for t in tags)`.
- `format` is a string; only `"dict"`, `"json"`, `"minimal"`, `"compact"`, `"markdown"` are recognized (`"markdown"` is the fallback).

**Postconditions:**
- If `format == "dict"`: returns a `dict` with `results` (list of match dicts) and `count`; on success also `neighbors` (list of neighbor dicts). On no match it returns `{"results": [], "count": 0}` — **without** a `neighbors` key.
- Otherwise returns a `str`: either a formatted result, or the literal string `"No results found."` if either the raw SQL or the post-filter match list is empty.

**Invariants that hold:**
- All matches satisfy `domain_id == self.domain_id` (enforced in SQL).
- Every entry in `matched` has already passed the OUT and visibility filters.
- `count == len(matched)` (neighbors are *not* counted).

**Invariants that do *not* hold (assumptions):**
- **`LIMIT 20` applies before filtering.** The SQL caps at 20 rows, then Python drops OUT/invisible rows. If the top 20 hits are all filtered out, you get `"No results found."` even though more matches exist deeper in the ranking.
- **`_expand_neighbors` ignores `include_out`.** Neighbors are always returned (subject only to `visible_to` filtering), so `include_out=False` does not prevent OUT nodes from appearing under `neighbors`.
- **Empty/whitespace query has no ordering.** The else-branch has no `ORDER BY`, so the 20 returned rows are in arbitrary PostgreSQL order.
- **LIKE wildcards are not escaped.** `f"%{query}%"` is passed as a bind param (SQL-injection-safe), but user-supplied `%` and `_` still act as wildcards in `ILIKE`.

## Parameters

| Name | Type | Meaning / Edge cases |
|---|---|---|
| `query` | `str` | Free-text. If `query.strip()` is truthy, FTS + ID substring match run. If empty/whitespace, only `id ILIKE '%<query>%'` runs (which for an empty query becomes `'%%'` → up to 20 arbitrary IDs). |
| `visible_to` | set/list of tags, or `None` | Passed to `_is_visible`. `None` = no filtering. If a node's `metadata.access_tags` contains a tag not in `visible_to`, that node is dropped. Nodes with no tags are always visible. |
| `format` | `str` | One of `"dict"`, `"json"`, `"minimal"`, `"compact"`, `"markdown"`. Unknown values fall through to markdown in `_format_results`. |
| `include_out` | `bool` | If `False` (default), rows with `truth_value == 'OUT'` are removed (from `matched` only; not from neighbors). |

## Return Value

- **`format="dict"`**
  - No match (raw or post-filter): `{"results": [], "count": 0}` — **no `neighbors` key** (callers doing `result["neighbors"]` will `KeyError` on the empty path).
  - Success: `{"results": matched, "neighbors": neighbors, "count": len(matched)}`.
- **`format="json"`** → JSON string from `_format_json`. A flat list where each entry is either a matched row (`match: True`) or a neighbor (`match: False, relation: "neighbor"`). `count` is **not** included in the JSON payload.
- **`format="minimal"`** → newline-joined text of matches followed by blank line + neighbor texts. No IDs, no statuses, no "No results" sentinel.
- **`format="compact"`** → `"[TV] id — text"` per match and per neighbor. Note: `_format_compact` falls back to `"No results found."` if its line list is empty, but by call time `matched` is non-empty so this path is unreachable.
- **`format="markdown"`** → per-match H3 with **Status** and **Source**, then a `---` section listing related nodes when neighbors exist.
- **Any format, no matches** → `"No results found."` (string, regardless of format).

The caller must handle: (a) the empty return shape difference between dict and string, (b) `count` excludes neighbors, (c) OUT neighbors may appear even when `include_out=False`.

## Algorithm

1. **Match query** (one cursor, one round-trip):
   - **Non-empty query:**
     ```sql
     SELECT id, text, truth_value, source, metadata
     FROM rms_nodes
     WHERE domain_id = %s
       AND (to_tsvector('english', text) @@ plainto_tsquery('english', %s)
            OR id ILIKE %s)
     ORDER BY ts_rank(to_tsvector('english', text),
                      plainto_tsquery('english', %s)) DESC
     LIMIT 20
     ```
     Params: `(pid, query, f"%{query}%", query)`. `plainto_tsquery` is safe for arbitrary input (no operator parsing).
   - **Empty query:** `SELECT ... FROM rms_nodes WHERE domain_id = %s AND id ILIKE %s LIMIT 20` with param `f"%{query}%"` (`'%%'`). No ordering.
   - `matched_rows = cur.fetchall()`. Cursor closes.
2. **Early exit** if `matched_rows` is empty.
3. **Apply filters** in Python:
   - Deserialize `meta` from JSON string if necessary (`json.loads`).
   - Drop OUT rows unless `include_out=True`.
   - Drop rows where `_is_visible(meta, visible_to)` is false.
   - Append dicts `{id, text, truth_value, source, metadata}` to `matched`.
4. **Second early exit** if `matched` is empty.
5. **Collect IDs**, then open a **second cursor** and call `self._expand_neighbors(cur, matched_ids, visible_to)`:
   - Fetch antecedents of matched nodes from `rms_justifications`.
   - Fetch dependents via `_find_dependents` (JSONB containment scan against `antecedents` and `outlist`).
   - Remove matched IDs from the neighbor set.
   - Re-fetch neighbor rows, apply `visible_to` filter (but **not** OUT filter), return list of node dicts.
6. **Render**: `format == "dict"` → dict; otherwise `_format_results` dispatches to `_format_json` / `_format_minimal` / `_format_compact` / `_format_markdown`.

## Side Effects

- **Read-only SQL only.** Two `SELECT` calls. No `INSERT`/`UPDATE`/`DELETE`. No `commit()` or `rollback()`.
- **Two cursors** are opened (one for matches, one for neighbors) — bracketed `with self.conn.cursor()`.
- Under `autocommit=False` (the default in `PgApi.__init__`), the first `SELECT` begins/stays in an **implicit read transaction** on the connection; `search` never commits it. This is consistent with the rest of the module's deferred-commit design but means a search leaves the transaction open until the next write.
- No file I/O, no network I/O beyond the DB connection.
- `json.loads` may be called on metadata rows (defensive against string-typed JSON, though `JSONB` normally deserializes to dict).

## Error Handling

No `try/except` anywhere — errors propagate:

- `psycopg.OperationalError` / `ProgrammingError` if the connection is dead or the schema is missing.
- `AttributeError` if `query` is not a `str` (`.strip()` fail) or `metadata` is a non-dict without `.get`.
- `TypeError` from `_is_visible` if `visible_to` is non-iterable and tags are present (`t in None` or similar).
- `json.JSONDecodeError` if `metadata` came back as a malformed string.
- `KeyError` on the caller side if they read `result["neighbors"]` on the empty-dict return.

Silent behaviors (not errors):
- OUT/invisible rows are silently dropped — no signal that they were filtered.
- If post-filter `matched` is smaller than 20, there is no indication that more matches existed beyond the SQL `LIMIT`.

## Usage Patterns

Typical callers wrap this in CLI/API and pick a format:

```python
api.search("python training")                          # markdown string
api.search("7.1", format="dict")                       # dict with results/neighbors/count
api.search("", include_out=True)                       # "list first 20" hack (arbitrary order!)
api.search("sensitive", visible_to={"team-a"}, format="json")
```

Caller obligations:
- Treat the return type as **polymorphic in the failure case**: check both `isinstance(result, str)` and the presence of `neighbors`.
- Don't assume `count == 20` even for empty queries; the SQL cap is on pre-filter rows.
- Don't rely on `include_out=False` to keep OUT nodes off the "related nodes" list — only `matched` is filtered.

## Dependencies

Internal (same class):
- `self.domain_id`
- `self._is_visible(metadata, visible_to)` — access-tag predicate.
- `self._expand_neighbors(cur, matched_ids, visible_to)` — 1-hop closure using `_find_dependents`.
- `self._find_dependents(cur, ids)` — JSONB `@>` scans on `rms_justifications`.
- `self._format_results(...)` → `_format_json` / `_format_minimal` / `_format_compact` / `_format_markdown`.

External:
- `psycopg` (v3) — `self.conn.cursor()`, parameterized execution.
- `json` — only if `metadata` is a string.
- PostgreSQL itself for `to_tsvector`, `plainto_tsquery`, `ts_rank`, `ILIKE`, and the GIN index `idx_rms_nodes_fts`.

## Topics to Explore

- [function] `reasons/pg.py:_expand_neighbors` — How the 1-hop neighborhood is computed and why it does not honor `include_out`.
- [function] `reasons/pg.py:_is_visible` — Access-tag semantics, especially how multiple tags combine (`all(...)` vs `any(...)`).
- [function] `reasons/pg.py:_format_results` — Full dispatch of the four output formats and the exact shape of `format="json"` output.
- [file] `tests/test_hide_out.py` — Confirms expected `include_out` behavior and whether the neighbor-filtering asymmetry is intentional.
- [general] `postgresql-fts-ranking` — How `ts_rank` with `plainto_tsquery('english', …)` treats stop-words and ties, since the ordering is the only determinism in the non-empty branch.

## Beliefs

- `search-limits-before-filtering` — SQL `LIMIT 20` is applied before OUT/visibility filtering, so post-filter `matched` can be shorter than 20 even when more matches exist beyond the limit.
- `search-empty-query-lacks-ordering` — The whitespace/empty-query branch has no `ORDER BY` and matches `id ILIKE '%%'`, returning up to 20 arbitrary rows.
- `search-neighbors-ignore-include-out` — `_expand_neighbors` filters by `visible_to` but not by `truth_value`, so OUT nodes can appear under `neighbors` when `include_out=False`.
- `search-dict-empty-shape-differs` — The `format="dict"` empty path returns `{"results": [], "count": 0}` without a `neighbors` key, while the success path always includes `neighbors`.
- `search-uses-plainto-tsquery-for-safety` — Non-empty queries use `plainto_tsquery('english', %s)` (not `to_tsquery`), which ignores user-supplied operators and avoids syntax errors from arbitrary input.
