---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Function: hash_sources in reasons/pg.py

## Purpose

`hash_sources` backfills or recomputes `rms_nodes.source_hash` for nodes that have a source path. It exists so source hashes can be populated lazily, after import or node creation, without loading the whole network into memory. The resulting hashes are later used by staleness checks such as `check_stale`.

By default it only processes nodes whose `source_hash` is empty or `NULL`. With `force=True` it processes every node that has a non-empty source path and overwrites existing hashes when the source file can be resolved and hashed.

Notably, it is not restricted to `IN` nodes; it can hash `OUT` or retracted nodes as long as they have a source.

## Contract

### Preconditions

- `PgApi` must have an open psycopg connection and a valid `self.domain_id`.
- The schema must contain `rms_nodes` with `id`, `domain_id`, `source`, `source_hash`, and `metadata`.
- If `repos` is not supplied, stored repos are loaded from `rms_network_meta` via `_load_repos()`.
- If `repos` is supplied, it must be a truthy mapping of repo name to a path-like value.
- `metadata` is expected to behave like a JSON object/dict when present; the code calls `meta.get("agent")` when `meta` is truthy.
- Source paths must be resolvable by `resolve_source_path` for a node to be hashed.
- Resolved files must be readable by `hash_file`.

### Postconditions

- For each selected node whose source path resolves and whose file can be hashed, `source_hash` is updated to the new hash.
- Nodes whose source path cannot be resolved are silently skipped and omitted from the result.
- No other node fields are changed: `source`, `metadata`, `updated_at`, `truth_value`, etc. remain untouched.
- Only nodes matching `domain_id = self.domain_id` and `source != '' AND source IS NOT NULL` are considered.
- With `force=False`, only nodes whose `source_hash` is `''` or `NULL` are considered.
- With `force=True`, all source-bearing nodes are considered.
- If at least one node is hashed, `self.conn.commit()` is called.
- If no nodes are hashed, no commit is called.

### Invariants

- The operation is domain-scoped.
- `was_empty` reflects the pre-update truthiness of `source_hash`, not whether the update changed the value.
- `count` equals `len(results)`, i.e. number of nodes that were resolved and hashed, not necessarily the number of rows actually modified if concurrent deletes occur.
- The code does not lock selected rows, so node rows can change or disappear between the initial `SELECT` and the subsequent `UPDATE`.
- The same file may be hashed multiple times if multiple nodes reference it; there is no deduplication cache.
- There is no truth-value filter, so retracted/out nodes may be hashed too.

## Parameters

### `force: bool = False`

Controls whether existing hashes are overwritten.

- `False`: select only nodes with `source_hash = '' OR source_hash IS NULL`.
- `True`: select all nodes with a non-empty, non-null `source`.
- Any truthy value behaves like `True`.

Edge case: `force=True` does not clear hashes for unresolved/missing source paths. Those nodes remain unchanged because the code skips them when `resolve_source_path` returns `None`.

### `repos: mapping[str, path-like] | None = None`

Optional repo-root mapping used by `resolve_source_path`.

- If truthy, converted with `{k: Path(v) for k, v in repos.items()}`.
- If `None` or falsey, the method calls `self._load_repos()` to load registered repos from the DB.
- Passing `{}` does not mean “use no repos”; because it is falsey, it falls back to `_load_repos()`.
- Invalid non-mapping values, or path values for which `Path(v)` fails, will raise exceptions.

### Implicit: `self.domain_id`

All SQL is scoped by `domain_id = self.domain_id`. The value is stored as a string in `PgApi.__init__`, but the database column is `UUID`; invalid UUID-like values may cause database errors.

## Return Value

Returns:

```python
{
    "hashed": results,
    "count": len(results),
}
```

Each item in `results` is:

```python
{
    "node_id": nid,
    "source": source,
    "hash": new_hash,
    "was_empty": was_empty,
}
```

- `results` contains only nodes that were successfully resolved and hashed.
- Unresolved source paths are omitted entirely.
- `hash_file` exceptions are not swallowed, so a node that fails during hashing does not appear in the result because the function raises.
- `was_empty` is `True` when the old `source_hash` was falsy, typically `''` or `None`.
- Results are ordered by node ID because rows are sorted with `sorted(rows, key=lambda r: r[0])`.
- `count` is the number of entries in `hashed`, not an independently queried or verified row count.

Callers must handle:

- An empty `hashed` list when nothing was updated.
- Silent omission of unresolvable paths.
- Possible open transaction state if `count == 0`, because the method does not commit or rollback in that case.
- Exceptions from file-system or database failures.

## Algorithm

1. Import `Path`, `hash_file`, and `resolve_source_path` locally.
2. Read `pid = self.domain_id`.
3. Build `repo_paths`:
   - If `repos` is truthy, convert each value to `Path`.
   - Otherwise call `self._load_repos()`.
4. Execute a SQL `SELECT` against `rms_nodes`, scoped by `domain_id`, requiring a non-empty, non-null `source`.
   - If `force=True`, select all such nodes.
   - Otherwise additionally require `source_hash = '' OR source_hash IS NULL`.
5. Fetch all rows.
6. Sort rows by node ID.
7. For each row:
   - Parse `metadata` if it came back as a JSON string.
   - Extract `agent = meta.get("agent")` if metadata is truthy.
   - Call `resolve_source_path(source, repo_paths, agent=agent)`.
   - If the resolver returns `None`, skip the node.
   - Otherwise compute `new_hash = hash_file(path)`.
   - Record `was_empty = not source_hash`.
   - Append a result dict.
8. If any results were produced:
   - Open a new cursor.
   - For each result, execute an individual `UPDATE rms_nodes SET source_hash = %s WHERE id = %s AND domain_id = %s`.
   - Commit the connection.
9. Return the summary dict.

## Side Effects

- Executes a read query against `rms_nodes`.
- May execute another read query via `_load_repos()` / `list_repos()` if `repos` is not supplied.
- Reads and hashes files from the filesystem.
- Updates `rms_nodes.source_hash` row by row.
- Calls `self.conn.commit()` when at least one node is hashed.
- Because `PgApi` uses `autocommit=False`, the `commit()` commits the whole active connection transaction, including any prior uncommitted work on the same connection.
- Does not write a propagation log entry.
- Does not update `updated_at`.
- Does not rollback on exception.
- If no results are produced, it does not commit or rollback. With the default non-autocommit connection, the initial `SELECT` can leave a transaction open until the caller commits or rolls back.

## Error Handling

The method is intentionally thin and does not catch exceptions. Possible exceptions include:

- `ImportError` from `.check_stale` if that module cannot be imported.
- Database errors from `_load_repos()`, the initial `SELECT`, `UPDATE`, or `commit()`.
- `TypeError` or `AttributeError` if `repos` is not a mapping, `Path(v)` fails, or metadata has an unexpected shape.
- `json.JSONDecodeError` if `metadata` is a string that is not valid JSON. In normal `JSONB` operation this should not happen, but it is not type-enforced.
- `AttributeError` if parsed metadata is a truthy non-dict object without `.get()`.
- Exceptions from `resolve_source_path`, such as invalid path configuration.
- File-system exceptions from `hash_file`, such as `FileNotFoundError`, `PermissionError`, or other `OSError`s.

There is one notable “handled” case: if `resolve_source_path` returns `None`, the node is skipped without raising and without being reported in the result.

The code also does not inspect `cur.rowcount` after each `UPDATE`. If a row is deleted concurrently between the `SELECT` and `UPDATE`, the update may affect zero rows while still contributing to `results` and `count`.

## Usage Patterns

Typical usage:

- After importing nodes with source paths, call `api.hash_sources()` to populate missing hashes.
- After changing repo registrations or checking out different source files, call `api.hash_sources(force=True)` to recompute all resolvable hashes.
- Use `api.add_repo(...)` first if sources are relative and the caller does not pass an explicit `repos` mapping.
- Use `check_stale()` rather than `hash_sources()` to detect files whose contents changed after they were hashed.

Caller obligations:

- Ensure repo roots are registered or pass a truthy `repos` mapping.
- Treat omitted nodes as “not resolvable or not present at call time,” not necessarily as errors.
- Handle exceptions and transaction state. If using `PgApi` as a context manager, `__exit__` rolls back on exceptions. Otherwise, the caller may need to call `rollback()` after a failure.
- Avoid calling it on a connection with unrelated uncommitted writes unless committing them is acceptable.

## Dependencies

- `pathlib.Path`
- `reasons.check_stale.hash_file`
- `reasons.check_stale.resolve_source_path`
- `self._load_repos()` when `repos` is falsey
- `self._load_repos()` depends on `list_repos()` and the `rms_network_meta` table
- psycopg connection and cursor behavior, specifically non-autocommit transaction semantics
- Database schema table `rms_nodes`

## Topics to Explore

- [file] `reasons/check_stale.py` — Defines `hash_file` and `resolve_source_path`, which determine how source paths are resolved and what the stored hashes represent.
- [function] `reasons/check_stale.py:resolve_source_path` — Explains repo-root lookup, agent-specific resolution, and why some nodes are silently skipped.
- [function] `reasons/pg.py:_load_repos` — Shows how stored repo registrations are loaded when `repos` is not supplied.
- [function] `reasons/pg.py:check_stale` — Contrasts backfilling hashes with detecting changed source files and upgrading truncated hashes.
- [general] `transaction-boundaries` — Important for understanding why `hash_sources` commits globally and why zero-result calls may leave a read transaction open.

## Beliefs

- `hash-sources-is-domain-scoped` — `hash_sources` selects and updates only rows where `domain_id = self.domain_id`.
- `hash-sources-defaults-to-empty-hashes-only` — With `force=False`, only nodes whose `source_hash` is `''` or `NULL` are selected.
- `hash-sources-force-overwrites-existing-hashes` — With `force=True`, all nodes with non-empty, non-null `source` are considered and resolved hashes overwrite existing `source_hash` values.
- `hash-sources-skips-unresolvable-paths` — If `resolve_source_path` returns `None`, the node is omitted from the result and no `source_hash` update is attempted.
- `hash-sources-commits-only-when-results-exist` — `self.conn.commit()` is called only when at least one node is successfully resolved and hashed.
