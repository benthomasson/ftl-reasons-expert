---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Function: get_tags in reasons/api.py

## `get_tags` — Per-Node Tag Read API

### Purpose

`get_tags` is the read counterpart to `add_tags`/`remove_tags` in the functional API layer. It answers the narrow question: *"for a given node ID, what tags are currently attached?"* It exists so CLI commands, LangGraph tools, and scripts can look up tags by node ID without opening a `Storage`, building a `Network`, or touching SQLite directly. Because tags live in their own `node_tags` table (not in the serialized network blob), reading them requires a targeted SQL query — the `_with_network` cache wouldn't help here anyway.

### Contract

- **Precondition:** `db_path` points at an initialized RMS SQLite database (i.e., `init_db` has run and the `nodes` / `node_tags` tables exist). `pg_conninfo` is `None`/falsy.
- **Precondition:** `node_id` is already fully resolved — **no namespace prefixing is applied** inside this function. Callers that operate in namespaced mode must pass e.g. `"alice:my-node"`, not `"my-node"`.
- **Postcondition:** returns `{"node_id": <the same string>, "tags": [<sorted tag strings>]}`. The list is empty if the node exists but has no tags.
- **Invariant:** the connection is always closed (via `finally`), even when `KeyError` is raised.
- **Invariant:** `node_id` in the response is exactly what was passed in, not normalized or re-derived.

### Parameters

| Name | Type | Meaning | Edge cases |
|---|---|---|---|
| `node_id` | `str` | Exact node identifier to look up. | Must be pre-resolved; no namespace logic runs here. Passed by parameter binding (safe against SQL injection). |
| `db_path` | `str` | Filesystem path to the SQLite DB. Defaults to `DEFAULT_DB` (`"reasons.db"`). | If the file does not exist, `sqlite3.connect` **creates an empty file**, then the `SELECT` fails with `OperationalError: no such table: nodes`. |
| `pg_conninfo` | `None \| str` | PostgreSQL connection info. | Any truthy value raises `NotImplementedError`. Ignores `domain_id` entirely. |
| `domain_id` | `None \| str` | PG domain scoping. | Silently ignored on the SQLite path; only relevant when `pg_conninfo` is set (where it will still hit the `NotImplementedError`). |

### Return Value

```python
{"node_id": str, "tags": list[str]}
```

- Always returns a dict — never `None`.
- `tags` is alphabetically sorted because the query uses `ORDER BY tag`; ordering is deterministic for all callers.
- Duplicate tags cannot appear even if the table somehow has them, because `add_tags` uses `INSERT OR IGNORE` on `(node_id, tag)`. This function does not dedupe defensively — it trusts the table's uniqueness constraint.

Caller obligations: must catch `KeyError` for missing nodes and `sqlite3.Error` for corrupt/missing DBs.

### Algorithm

1. **Guard:** If `pg_conninfo` is truthy, raise `NotImplementedError` immediately. This preserves the pattern used by `add_tags`, `remove_tags`, `add_source` — SQLite-only features whose Postgres implementation hasn't landed yet.
2. **Open connection:** `sqlite3.connect(db_path)`. Implicitly read-write; no `PRAGMA`s, no timeouts configured (default busy timeout = 5 s).
3. **Existence check:** `SELECT id FROM nodes WHERE id = ?`. This is a distinct query that exists purely to differentiate "node not found" (`KeyError`) from "node exists with zero tags" (`tags: []`). A single JOIN would work, but this two-step approach yields a cleaner error contract.
4. **Raise if missing:** `if not row: raise KeyError(...)`.
5. **Fetch tags:** `SELECT tag FROM node_tags WHERE node_id = ? ORDER BY tag`. Extract column-0 from each row into `all_tags`.
6. **Return** the result dict.
7. **`finally`:** `conn.close()`. Also runs on the `KeyError` path.

### Side Effects

- **Filesystem:** `sqlite3.connect` may create an empty DB file if `db_path` doesn't exist. This is a subtle gotcha — a typo'd path produces a new empty file rather than an error until the first query runs.
- **No mutations:** the function is logically read-only (no `INSERT`/`UPDATE`/`COMMIT`).
- **No cache interaction:** it does **not** use `_with_network`, so `_network_cache` and its mtime invalidation are irrelevant to this call. The tags it reads are always fresh from disk.
- **No logging, no pub/sub:** no `logger.*` calls and no `pubsub.publish`.

### Error Handling

| Exception | Trigger |
|---|---|
| `NotImplementedError` | `pg_conninfo` is truthy. |
| `KeyError` | `node_id` not present in `nodes`. |
| `sqlite3.OperationalError` | DB file missing schema, locked, or path is a directory. |
| `sqlite3.DatabaseError` | Corrupt file. |

Errors are **not** returned as `{"error": ...}` dicts — the function raises. This is different from some higher-level API functions that return structured errors; callers must use try/except.

### Usage Patterns

Typical CLI shape:

```python
try:
    result = get_tags("belief-xyz")
except KeyError:
    # node doesn't exist — show a user message
except NotImplementedError:
    # PG mode was requested — fall back or warn
```

Notes for callers:
- In namespaced deployments, resolve the ID *first* (`_resolve_namespace(...)` or pass the fully qualified string). `add_node`, `add_tags`, etc. accept a `namespace=` kwarg; `get_tags` does not.
- For reading many nodes' tags in a loop, prefer the internal `_get_node_tags(db_path, node_ids)` helper, which does one batched `WHERE node_id IN (...)` query and skips the per-node existence check (the caller is expected to know the nodes exist).
- To filter a node list by tags, use `_filter_by_tags(...)`, which composes `_get_node_tags` internally rather than calling `get_tags` per node.

### Dependencies

- `sqlite3` (stdlib).
- `DEFAULT_DB` constant from the same module.
- Implicitly, the DB schema produced by `Storage`/`PROPOSALS_SCHEMA` (specifically the `nodes` and `node_tags` tables).
- No dependency on `_with_network`, `Storage`, `Network`, `pubsub`, or any LLM helpers.

### Unenforced Assumptions (type system won't catch these)

1. **Caller supplies a resolved ID.** Namespacing is a convention, not encoded in the type; a caller passing `"my-node"` in a namespaced deployment will get a `KeyError` for a node that exists as `"alice:my-node"`.
2. **`db_path` points at an initialized RMS DB.** A typo silently creates an empty file; the caller must interpret `OperationalError` correctly.
3. **Single-writer assumption.** No `busy_timeout` beyond the default 5 s; long-held write locks from another process cause `OperationalError: database is locked`. Not surfaced in the docstring.
4. **`pg_conninfo` being `None` is the only supported mode**, but the parameter is typed as untyped/`None` — nothing prevents someone from passing an empty string (falsy → silently treated as SQLite).

---

## Topics to Explore

- [file] `reasons/storage.py` — Defines the `nodes` and `node_tags` schemas that `get_tags` queries; the uniqueness constraint on `(node_id, tag)` is key to understanding duplicates being impossible.
- [function] `reasons/api.py:add_tags` — The write counterpart; validates existence the same way and returns the same sorted list, so callers can treat the return shapes symmetrically.
- [function] `reasons/api.py:_get_node_tags` — Batched, existence-check-free variant used internally; worth comparing to see why `get_tags` isn't built on top of it.
- [function] `reasons/api.py:_filter_by_tags` — Composes tag loading with search/listing filters; the main consumer of the batch helper.
- [general] `postgresql-backend-parity` — Audit of which `reasons/api.py` functions still raise `NotImplementedError` under `pg_conninfo` (tags, sources) versus which have a `_pg_dispatch` path.

## Beliefs

- `get-tags-rejects-postgres` — `get_tags` raises `NotImplementedError` when `pg_conninfo` is truthy, unlike the general read API that dispatches to `PgApi`.
- `get-tags-bypasses-network-cache` — `get_tags` queries SQLite directly instead of using `_with_network`, so tags are always read fresh from disk regardless of `_network_cache` state.
- `get-tags-requires-pre-resolved-node-id` — No namespace prefixing is applied inside `get_tags`; callers in namespaced deployments must pass a fully qualified node ID.
- `get-tags-raises-keyerror-for-missing-node` — A missing node ID raises `KeyError`, not a structured `{"error": ...}` dict as some other API functions do.
- `get-tags-produces-sorted-tags` — Returned tags are alphabetically sorted because the SQL query uses `ORDER BY tag`.
