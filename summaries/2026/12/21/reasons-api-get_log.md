---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Function: get_log in reasons/api.py

# `get_log` — `reasons/api.py`

## 1. Purpose

`get_log` retrieves the **propagation history** of the belief network: the append-only log of truth-maintenance events that the `Network` object records as truth values cascade IN/OUT during operations like `propagate`, `retract_node`, and `assert_node`. It is the read-side counterpart to those write operations and exists as part of this module's charter — standalone, JSON-serializable functions callable from the CLI, LangGraph tools, or scripts without managing `Storage` lifecycle.

It is a deliberately thin accessor: the interesting logic lives in `Network.log` (the data) and `_with_network` (the loading/caching machinery).

## 2. Contract

**Preconditions**
- `db_path` points to a loadable RMS SQLite database, **or** `pg_conninfo` points to a reachable PostgreSQL backend with the schema initialized. Behavior for a *missing* SQLite file is delegated to `Storage` — whether it raises or silently creates an empty DB is not visible in this file and should be verified in `reasons/storage.py`.
- The PG backend (`.pg.PgApi`) must implement `get_log(last=...)` returning `{"entries": [...]}`. Notably, `get_log` has **no** `NotImplementedError` guard for PG (unlike `add_tags`, `check_quotes`, `embed_nodes`), so PG support is assumed to exist.
- `net.log` is assumed to be a list of JSON-serializable dicts ordered **oldest-first** (the `[-last:]` slice depends on it).

**Postconditions**
- The database is never modified. No pubsub events fire (pubsub publishing is write-mode-only inside `_with_network`).
- Returns `{"entries": [...]}`, oldest→newest, truncated to the most recent `last` entries if requested.

**Invariants**
- Read-only: `_with_network(db_path)` is called *without* `write=True`, so `store.save()` is never invoked.
- Uniform return shape across both backends: a single-key dict with `"entries"`.

## 3. Parameters

| Parameter | Type | Meaning / edge cases |
|---|---|---|
| `last` | `int \| None` | Max number of most-recent entries. `None` → all. **`0` is falsy → returns ALL entries** (footgun). Negative values hit Python slice semantics (`entries[-last:]` == `entries[abs(last):]`), dropping entries from the *front* — never validated. `last > len(entries)` → whole list (slices are forgiving). |
| `db_path` | `str` | SQLite file path; default `DEFAULT_DB = "reasons.db"`, resolved relative to CWD. **Ignored entirely when `pg_conninfo` is set.** |
| `pg_conninfo` | untyped | PG connection string; its *truthiness* selects the backend. |
| `domain_id` | untyped | PG-side domain/tenant key; ignored on the SQLite path. |

## 4. Return Value

`{"entries": list[dict]}` — per the docstring and module-level invariant that all returns are JSON-serializable. The per-entry dict schema is owned by `Network` in `.network`, not this module; from `api.py`'s perspective the entries are opaque propagation-event records.

**Aliasing hazard (important):** when `last` is falsy, `"entries"` is the *same list object* as `net.log`. If that network came from the process-wide `_network_cache`, the same list (and the dicts inside it) is handed to every subsequent read call in the process. A caller who mutates the result corrupts the cache. When `last` is truthy, slicing produces a new list, but the entry dicts are still shared.

The function either returns a dict or raises — it never embeds errors in the return value.

## 5. Algorithm

1. **Backend selection:** if `pg_conninfo` is truthy → `_pg_dispatch(pg_conninfo, domain_id, "get_log", last=last)`, which lazily imports `PgApi`, opens a connection context, calls `pg.get_log(last=last)`, and returns its result. Only `last` is forwarded — `db_path` is not.
2. **SQLite path:** enter `_with_network(db_path)` in read mode:
   - **Cache check:** if a cached `(mtime, network)` tuple exists, the file exists, and the file's current mtime matches the cached mtime → reuse the cached `Network`; no `Storage` is opened at all.
   - **Cache miss:** open `Storage(db_path)`, call `load()` to reconstruct the network (including its log).
3. Read `entries = net.log`.
4. If `last` is truthy, slice to the newest N: `entries = entries[-last:]`.
5. Return `{"entries": entries}`. On context exit, any opened `Storage` is closed and `_network_cache[db_path]` is refreshed with `(current_mtime, network)` — so even a *read* rewrites module state.

## 6. Side Effects

- **No database writes**, no pubsub publication.
- **In-process state mutation:** `_network_cache` is (re)written on exit even for read-only calls.
- **I/O:** two `os.path.getmtime` calls plus a SQLite load on cache miss; a PG query/network round-trip on the PG path.
- **Possible:** depending on `Storage`'s constructor, a cache-miss call on a nonexistent `db_path` may create the file/schema (compare `init_db`, which uses the same constructor to create a DB). Verify before relying on it.

## 7. Error Handling

Nothing is caught here; exceptions propagate to the caller:

- **PG path:** connection/query failures from `PgApi`; a missing PG `get_log` method would surface as `AttributeError` (no `NotImplementedError` guard).
- **SQLite path:** whatever `Storage`/`load()` raises for missing or corrupt databases (e.g., `sqlite3.DatabaseError`).
- `OSError` from the internal `getmtime` calls is swallowed inside `_with_network` (both `__init__` and `__exit__`).
- No validation of `last` — garbage in, garbage slices out, no `ValueError`.
- **Cross-backend divergence risk:** `last=0` returns everything on SQLite (falsy guard) but a PG backend that maps it to `LIMIT 0` would return nothing. `last=None` must be handled by the PG backend as "all".

## 8. Usage Patterns

- CLI: a `log --last N` command that JSON-serializes the result to stdout.
- Agents/tools: `get_log(last=20)` as a cheap "recent activity" tail; `get_log()` for full audit history.
- The `pg_conninfo`/`domain_id` pair is the module-wide convention for switching backends with one signature.
- **Caller obligations:** treat the result as read-only (aliasing above); pass a positive `int` or `None` for `last`; don't pass `db_path` expecting it to matter under PG.

## 9. Dependencies

- `_pg_dispatch` (same module) → lazy import of `.pg.PgApi`.
- `_with_network` (same module) → `.storage.Storage`, `.network.Network`; `.pubsub` is imported but only exercised in write mode.
- `DEFAULT_DB` module constant.
- `Network.log` — the actual data source and schema owner.

**Assumptions not enforced by the type system:** (1) `net.log` is a sliceable list of JSON-serializable dicts in chronological order; (2) `last` is a positive int or `None`; (3) the PG backend's `last` semantics match the SQLite slicing path; (4) mtime granularity is sufficient for cache invalidation (sub-mtime-tick external writes are missed); (5) `pg_conninfo` truthiness reliably selects the intended backend.

---

## Topics to Explore

- [file] `reasons/network.py` — Owns `Network.log`: where propagation events are appended during retract/assert/recompute, and what fields each entry carries
- [function] `reasons/api.py:_with_network` — The load/operate/save context manager whose mtime-keyed cache every read API (including `get_log`) flows through
- [file] `reasons/pg.py` — The PostgreSQL backend; compare its `get_log(last=...)` semantics against the SQLite slicing path, especially `last=0` and `last=None`
- [file] `tests/test_api.py` — Tests pinning `get_log` behavior, truncation edge cases, and the PG dispatch contract
- [function] `reasons/api.py:propagate` — The write-side counterpart whose cascades generate the log entries `get_log` serves

## Beliefs

- `get-log-is-read-only` — `get_log` opens the network via `_with_network` without `write=True`, so it never saves the database or publishes pubsub events.
- `get-log-dispatches-to-pg-ignoring-db-path` — When `pg_conninfo` is truthy, only `last` is forwarded to the PG backend's `get_log`; `db_path` is unused on that path.
- `get-log-last-zero-returns-all-entries` — Truncation is guarded by `if last:` (truthiness), so `last=0` returns the entire log on the SQLite path rather than an empty list.
- `get-log-returns-shared-log-reference` — With a falsy `last`, the returned `"entries"` list is the Network's internal log object, shared with the process-wide `_network_cache`; mutating it corrupts subsequent reads.
- `pg-backend-requires-get-log` — Unlike `add_tags` or `check_quotes`, `get_log` has no `NotImplementedError` guard for PostgreSQL, so `PgApi` must implement `get_log(last=...)` returning `{"entries": [...]}`.
