---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Line 54 in reasons/api.py

# `reasons/api.py:54` — `placeholders = ",".join("?" * len(node_ids))`

## Purpose

Line 54 is the interpolation point that builds the placeholder fragment of a parameterized SQL `IN (...)` clause. It exists so the surrounding function `_get_node_tags` can query the `node_tags` table for an arbitrary, caller-supplied number of node IDs **without concatenating those IDs into SQL text**. The `?` tokens are SQLite positional parameters; the actual ID values are bound separately in the `node_ids` argument on line 57.

It's a one-liner idiom that happens to work because `"?"` is a single character: `"?" * 3` → `"???"`, and `",".join("???")` iterates the three characters → `"?,?,?"`. It is a safe placeholder *builder*; it does **not** sanitize values, it just avoids putting values into the string at all.

## Contract

- **Precondition**: `node_ids` is not `None` and has `len(node_ids) > 0` (enforced by the `if` on line 53). `db_path` points to a live SQLite database that has a `node_tags(node_id, tag)` table.
- **Postcondition**: `placeholders` is a string of `N` comma-separated `?` characters, where `N == len(node_ids)`, suitable for use inside `IN (…)`.
- **Invariants maintained by caller context**: `node_ids` is a `list[str]` of IDs to include; the result of the SQL query binds `node_ids` in the same order (order is irrelevant for `IN`, but 1:1 binding is required for SQLite to accept the statement).
- **Invariants maintained by the containing function**: There is at least one `?`; an empty list was already short-circuited at the `elif node_ids is not None: return {}` branch below.

## Parameters

`node_ids: list[str] | None` — although line 54 only receives the list from the outer `if`, the containing function means:
- `None` → skip this branch, fetch all tags.
- `[]` → skip this branch (line 59 returns `{}`).
- Non-empty list → line 54 constructs the placeholder string; line 55–58 runs `SELECT … WHERE node_id IN (…)`.

`db_path: str` — passed to `sqlite3.connect`. Must be a valid path to an existing SQLite database with the `node_tags` table.

## Return Value

Line 54 itself returns a `str`. The enclosing `_get_node_tags` returns `dict[str, list[str]]` — `{node_id: [tag, ...]}`, built by `setdefault(nid, []).append(tag)` on lines 63–65. Nodes with no tags in the table are **absent** from the result (not present with `[]`). Ordering of tags per node follows the row order returned by SQLite, which the query does not pin down.

## Algorithm (full context of the line)

1. Open a SQLite connection.
2. If `node_ids` is non-empty:
   - **Line 54:** build `"?,?,?…"` of length `len(node_ids)`.
   - Execute `SELECT node_id, tag FROM node_tags WHERE node_id IN (<placeholders>)`, passing `node_ids` as bind parameters.
3. Else if `node_ids` is `[]`: return `{}` early (no query).
4. Else (`None`): `SELECT node_id, tag FROM node_tags` — load everything.
5. Fold rows into `{node_id: [tags]}`.
6. Return the dict; `finally` closes the connection.

## Side Effects

- Opens and closes a new SQLite connection per call. No writes, no transactions, no PRAGMAs — reads only.
- Connection is guaranteed closed by the `finally` block even if the query raises.

## Error Handling

- `sqlite3.DatabaseError` / `sqlite3.OperationalError` propagate if the DB is missing, corrupt, or lacks a `node_tags` table. Nothing is swallowed.
- **Untyped assumption**: SQLite enforces `SQLITE_MAX_VARIABLE_NUMBER` (default 999 in older builds, 32766 in newer). If `len(node_ids)` exceeds that limit, SQLite raises "too many SQL variables" and it propagates. Nothing in the code guards against this.
- **Injection safety**: Values are bound, not interpolated. Even if `node_ids` contained `"1 OR 1=1"`, the query would treat it as a literal string. The f-string on line 56 only interpolates the placeholder string (built entirely from `?` characters), not caller input.

## Usage Patterns

- Called wherever a specific set of node IDs must have their tags loaded without a full table scan: notably `_filter_by_tags` (tag filtering), and other code paths that operate on a candidate list.
- Callers should pass `node_ids=[]` to mean "definitively no nodes" (short-circuit) versus `node_ids=None` to mean "all nodes". The function distinguishes these two cases.

## Dependencies

- `sqlite3` (stdlib).
- Implicit schema dependency: `node_tags` table produced by `reasons/storage.py` (`PROPOSALS_SCHEMA` / Storage initialization).
- Read by `_filter_by_tags` and exposed via `get_tags` / `add_tags` / `remove_tags`.

## Topics to Explore

- [function] `reasons/api.py:_get_node_tags` — Full function including the two non-IN code paths (empty-list short-circuit and full-table scan)
- [function] `reasons/api.py:_filter_by_tags` — The principal caller that combines `node_id IN (…)` filtering with per-filter-group boolean logic
- [file] `reasons/storage.py` — Where the `node_tags` schema originates; check whether it's always created and whether it's indexed on `node_id`
- [general] sqlite-variable-limit — Understand `SQLITE_MAX_VARIABLE_NUMBER` and how `IN` clauses fail when the caller passes thousands of IDs
- [function] `reasons/api.py:add_tags` — The write path that populates the rows this function reads

## Beliefs

- `_get-node-tags-uses-parameterized-in-clause` — Node IDs are bound as SQLite parameters, not interpolated into the query text, so the function is injection-safe even with attacker-controlled `node_ids`.
- `empty-node-ids-list-short-circuits-to-empty-dict` — Passing `node_ids=[]` returns `{}` directly without executing any query, distinct from `node_ids=None` which loads all tags.
- `untagged-nodes-omitted-from-result` — The returned dict does not include entries for node IDs that have no rows in `node_tags`; callers must use `.get(nid, [])`.
- `sqlite-connection-closed-in-finally` — The SQLite connection is always closed via a `finally` block, even if the query raises.
- `sqlite-variable-limit-propagates-unchecked` — If `len(node_ids)` exceeds SQLite's variable limit, the underlying "too many SQL variables" error propagates to the caller with no guard in this function.
