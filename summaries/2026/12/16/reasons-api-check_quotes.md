---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Function: check_quotes in reasons/api.py

## Purpose

`check_quotes` is the public API-layer entry point for verifying that quoted text inside belief nodes actually appears in the source material associated with those nodes. It is a literal, non-LLM check: quotation extraction and source matching are delegated to `reasons.check_quotes.check_quotes`.

This function exists to:

- hide `Storage`/`Network` lifecycle details from callers,
- resolve node selection and access-control visibility,
- load extra `node_sources` records for source snippets,
- resolve repository paths,
- and return the checker helper's JSON-serializable result.

It is nominally read-only: it does not save network changes or publish events.

---

## Contract

### Preconditions

- If `pg_conninfo` is truthy, the function is not supported and raises `NotImplementedError`.
- If `node_id` is provided, that exact node ID must exist in the loaded network.
  - Namespace resolution is not performed here; the caller must pass the exact stored ID, including any namespace prefix.
- If `node_id` is provided and `visible_to` is provided, the node's `metadata["access_tags"]` must all be contained in `visible_to`.
- `db_path` is expected to point to a SQLite database usable by `_with_network`.
- `repos`, if provided, is expected to map repo names to path-like values.
- The `node_sources` SQLite table is optional from this function's perspective; a missing table is swallowed as "no extra sources."

### Postconditions

- Returns the dictionary produced by `reasons.check_quotes.check_quotes`.
- Does not save the network.
- May populate or update the global `_network_cache` through `_with_network`.
- Reads `node_sources` directly from SQLite.
- Converts repo paths to `pathlib.Path` objects before passing them to the helper.
- Does not reshape or validate the helper's return value.

### Invariants

- Explicit `node_id` selection bypasses truth-value filtering: an OUT node is checked even when `include_out` is false. This matches the docstring: “check only this node (whatever its truth value).”
- Visibility is enforced only for an explicit `node_id` by raising `PermissionError`. In bulk mode, invisible nodes are filtered out silently.
- Visibility uses `node.metadata["access_tags"]`, not the `node_tags` table.
- The API does not perform quote parsing itself; that behavior lives in `reasons.check_quotes`.

### Assumptions not enforced by the type system

- `node_sources.source_ref` and `node_sources.pinned_lines` may be `None`; the API normalizes those to `""`.
- `repos` values are assumed to be acceptable to `Path(...)`.
- `net.repos`, when used as fallback, is assumed to be a mapping of strings to path-like values.
- The delegated helper is assumed not to mutate `net`; if it did, the read-only cache could be polluted because `_with_network` returns a shared/cached `Network`.
- The delegated helper is assumed to respect `include_out` when `node_ids is None`.
- The `node_sources` table schema is assumed to contain at least `node_id`, `source_ref`, and `pinned_lines`. Other errors, including some `sqlite3.OperationalError`s such as a locked database, are also swallowed by the broad catch around the query.
- `min_length` is not validated here; invalid values are passed through to the helper.

---

## Parameters

- `node_id: str | None = None`
  - If provided, check only this node.
  - Must be the exact stored node ID.
  - Existence is checked; unknown ID raises `KeyError`.
  - Visibility is checked only if `visible_to` is also provided.
  - The node is checked regardless of truth value; `include_out` does not filter an explicit node in this API layer.

- `include_out: bool = False`
  - Controls whether OUT nodes are included when the API performs bulk node selection via `visible_to`.
  - Also forwarded to the helper; when `visible_to` is not provided and `node_id` is not provided, the API passes `node_ids=None` and relies on the helper to apply `include_out`.
  - For an explicit `node_id`, OUT nodes are still checked.

- `min_length: int = 12`
  - Shortest quotation or ellipsis piece the helper should check.
  - Not validated by this function; passed directly to the checker.

- `visible_to: list[str] | None = None`
  - Access-control tag list.
  - A node is visible if every tag in its `metadata["access_tags"]` appears in `visible_to`. Nodes without access tags are visible.
  - With an explicit `node_id`, denial raises `PermissionError`.
  - In bulk mode, denial simply excludes the node from `node_ids`; no exception is raised.

- `repos: dict[str, str] | None = None`
  - Repo-name-to-path mapping used by the checker to resolve `source` references.
  - If omitted or `None`, the function falls back to `net.repos` when `net.repos` is truthy.
  - Values are converted via `Path(v)`.
  - Passing an empty dict does not trigger fallback to registered repos; an empty dict remains an empty dict.

- `db_path: str = DEFAULT_DB`
  - SQLite database path passed to `_with_network`.
  - `db_dir = Path(db_path).resolve().parent` is passed to the checker for resolving relative source paths.

- `pg_conninfo=None`
  - If truthy, immediately raises `NotImplementedError("check_quotes is not supported with PostgreSQL")`.
  - PostgreSQL is not supported for this function.

- `domain_id=None`
  - Unused for SQLite. Only relevant conceptually to PostgreSQL dispatch, but this function does not dispatch to PostgreSQL at all.

---

## Return Value

Returns whatever `reasons.check_quotes.check_quotes(...)` returns. Per the docstring, the result is:

```python
{
    "nodes": list[dict],
    "counts": dict[str, int],
    "nodes_checked": int,
    "min_length": int,
}
```

The API does not alter, normalize, or validate that result. The exact structure of each node record and the keys inside `counts` are defined by the delegated helper.

Callers must be prepared for:

- quote-missing or source-missing states represented inside the returned data,
- explicit `node_id` errors (`KeyError`, `PermissionError`),
- helper-level exceptions propagating unchanged.

---

## Algorithm

1. If `pg_conninfo` is truthy, raise `NotImplementedError` immediately.
2. Lazily import the checker:
   ```python
   from .check_quotes import check_quotes as _check
   ```
3. Compute `db_dir` as the resolved parent directory of `db_path`.
4. Enter `_with_network(db_path)` in read-only mode and obtain the loaded or cached `Network`.
5. Select `node_ids`:
   - If `node_id` is provided:
     - verify it exists, otherwise raise `KeyError`;
     - set `node_ids = [node_id]`;
     - if `visible_to` is provided and the node is not visible, raise `PermissionError`.
   - Else if `visible_to` is provided:
     - iterate all nodes sorted by ID;
     - include a node when `include_out` is true or its truth value is `IN`;
     - include only nodes visible under `visible_to`.
   - Else:
     - set `node_ids = None`, leaving all-node selection and truth-value filtering to the helper.
6. Open a separate SQLite connection to `db_path` and query:
   ```sql
   SELECT node_id, source_ref, pinned_lines
   FROM node_sources
   ORDER BY rowid
   ```
   - If that query raises `sqlite3.OperationalError`, silently treat it as no rows.
   - This catches more than a missing `node_sources` table; any `OperationalError` from this query is swallowed.
   - The connection is closed in `finally`.
7. Build `sources`, mapping each node ID to a list of `(source_ref, pinned_lines)` tuples. `None` values become `""`. Multiple rows for one node are appended.
8. Resolve `repo_paths`:
   - start with the caller-supplied `repos`;
   - if it is `None` and `net.repos` is truthy, use `net.repos`;
   - if the resulting mapping is truthy, convert every value to `Path`.
9. Call `_check(...)` with:
   - `net`,
   - the full `sources` map,
   - `repo_paths`,
   - `db_dir`,
   - `node_ids`,
   - `include_out`,
   - `min_length`.
10. Return the helper's result.
11. On exit from `_with_network`, close storage if opened and update the in-memory network cache. No save occurs because `write=False`.

A subtle consequence: when `node_id` is not provided and `visible_to` is `None`, this API does not prefilter by `include_out`; it passes `node_ids=None` and depends on the helper to decide which truth values to check. When `visible_to` is provided, the API prefilters `node_ids` itself and still forwards `include_out`.

---

## Side Effects

- Reads the SQLite database directly.
- Opens and closes a SQLite connection for `node_sources`.
- May use or populate the module-level `_network_cache`.
- May open `Storage` through `_with_network` if the network is not cached or the file mtime changed.
- Does not save network state.
- Does not publish pub/sub events.
- Does not mutate the caller's `repos` dict; a new dict is built when path conversion is needed.
- Loads all `node_sources` rows regardless of which nodes were selected. This can be wasteful for a one-node check.
- If the database path does not exist, behavior is determined largely by `Storage` inside `_with_network`; the direct `sqlite3.connect` can also create/open an empty SQLite file. This is not a strict security or failure boundary.

---

## Error Handling

- `pg_conninfo` truthy:
  - raises `NotImplementedError`.
- Unknown explicit `node_id`:
  - raises `KeyError("Node '...' not found")`.
- Explicit `node_id` not visible under `visible_to`:
  - raises `PermissionError(...)`.
- Bulk `visible_to` filtering:
  - invisible nodes are silently excluded; no `PermissionError`.
- `node_sources` query raises `sqlite3.OperationalError`:
  - swallowed, treated as no extra sources.
  - This includes a missing `node_sources` table and potentially other operational errors such as locks.
- Other SQLite errors from that query are not caught.
- Errors from `_with_network`, `Storage.load()`, `Path(...)`, or the delegated `_check` propagate.
- The helper's own exceptions are not wrapped or translated.

---

## Usage Patterns

Typical use cases:

- Check a single belief:
  ```python
  check_quotes(node_id="claim-123", db_path="reasons.db")
  ```
  This checks that node regardless of IN/OUT status, subject to visibility if provided.

- Check all visible IN beliefs:
  ```python
  check_quotes(visible_to=["public"], db_path="reasons.db")
  ```

- Check visible IN and OUT beliefs:
  ```python
  check_quotes(visible_to=["public"], include_out=True, db_path="reasons.db")
  ```

- Provide ad-hoc repo mappings instead of registered repos:
  ```python
  check_quotes(repos={"myrepo": "/path/to/repo"}, db_path="reasons.db")
  ```

Caller obligations:

- Use exact stored node IDs, including namespaces.
- Ensure `visible_to` contains the exact access tags expected.
- Pass repo paths that exist and are meaningful to the helper if source paths are relative.
- Handle `KeyError`, `PermissionError`, `NotImplementedError`, and any helper exceptions.

---

## Dependencies

- Standard library:
  - `pathlib.Path`
  - `sqlite3`

- Internal API module:
  - `_with_network` for load/cache/read-only lifecycle
  - `_is_visible` for `metadata["access_tags"]` visibility checks
  - `DEFAULT_DB`

- Delegated checker:
  - `reasons.check_quotes.check_quotes`
  - responsible for quote extraction, source resolution, whitespace collapsing, pinned-line search, counting, and result formatting.

- Database:
  - `node_sources` table with columns at least `node_id`, `source_ref`, `pinned_lines`.

- Network model:
  - `net.nodes`
  - `node.metadata["access_tags"]`
  - `net.repos`

---

## Topics to Explore

- [function] `reasons/check_quotes.py:check_quotes` — The real quotation parsing, source lookup, pinned-line handling, and `counts` semantics live here.
- [file] `reasons/check_quotes.py` — Understand how source paths are resolved, how quotations between «…», “…” and straight quotes are extracted, and how ellipsis pieces are handled.
- [function] `reasons/api.py:_with_network` — Explains the read-only/cached network lifecycle and why `check_quotes` may reuse a cached `Network`.
- [function] `reasons/api.py:_is_visible` — Defines the access-tag subset rule used for both explicit and bulk visibility filtering.
- [file] `tests/test_check_quotes.py` — Concrete examples of quotation edge cases, pinned-line behavior, missing sources, and visibility expectations.

---

## Beliefs

- `check-quotes-pg-backend-raises-notimplementederror` — When `pg_conninfo` is truthy, `check_quotes` raises `NotImplementedError` before loading storage or reading sources.
- `check-quotes-read-only-uses-with-network-no-write` — The API calls `_with_network(db_path)` without `write=True`, so it does not persist network changes and only updates the in-memory cache.
- `explicit-node-id-bypasses-truth-value-filter` — Passing `node_id` checks that node regardless of `include_out` and truth value; only `visible_to` can cause a `PermissionError`.
- `visible-to-bulk-check-filters-silently` — With `node_id` unset and `visible_to` set, invisible nodes are excluded from `node_ids` rather than raising `PermissionError`.
- `missing-node-sources-table-is-treated-as-empty-source-list` — A `sqlite3.OperationalError` while querying `node_sources` is swallowed and results in no extra sources being passed to the checker.
