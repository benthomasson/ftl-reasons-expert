---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Whether `reasons/pg.py` storage needs the same generation/schema token if the API cache supports PostgreSQL

## Answer

**Short answer: No — `reasons/pg.py` does not need a generation/schema token for the API cache, because the API cache is a SQLite-only optimization and every PostgreSQL call bypasses it.**

### Why the API cache exists (and what it keys on)

In `reasons/api.py`, the JSON cache is declared as:

```python
_network_cache: dict[str, tuple[float, Network]] = {}
```

and consumed by `_with_network` (near the top of the file). The invalidation check is a file mtime comparison:

```python
mtime = os.path.getmtime(db_path)
cached = _network_cache.get(db_path)
if cached and mtime is not None and cached[0] == mtime and not write:
    self.network = cached[1]
else:
    self.store = Storage(db_path)
    self.network = self.store.load()
```

This works because `Storage.save()` in `reasons/storage.py` **drops and rewrites the entire SQLite file** (`DELETE FROM nodes`, `DROP TABLE nodes_fts`, etc.), so any writer bumps `mtime`. That mtime is the "generation token" the cache uses — it's implicit, not a stored counter.

### Why PostgreSQL never touches that cache

Every PG-capable API entry point short-circuits at its very top. For example in `reasons/api.py`:

- `init_db` → `return _pg_dispatch(pg_conninfo, domain_id, "init_db", …)`
- `ensure_namespace` → `return _pg_dispatch(..., "ensure_namespace", …)`
- `add_node` → `return _pg_dispatch(..., "add_node", …)`
- `add_justification` → `return _pg_dispatch(..., "add_justification", …)`
- `retract_node` → `return _pg_dispatch(..., "retract_node", …)`

And `_pg_dispatch` is:

```python
def _pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs):
    from .pg import PgApi
    with PgApi(pg_conninfo, domain_id) as pg:
        return getattr(pg, method_name)(**kwargs)
```

A fresh `PgApi` context is opened per call — no `Network` object is ever cached or reused. `tests/test_pg_dispatch.py` (`TestPgDispatch`) confirms this dispatch contract.

### Why `PgApi` does not need a generation token

From `reasons/pg.py`:

- `PgApi.__init__` stores only `self.conn` and `self.domain_id`.
- The class docstring states: *"Each method executes as a SQL transaction. No in-memory Network object."*
- `init_db` writes `schema_version` into `rms_network_meta` alongside `project_name`, `created_at`, `updated_at` — but this is **data / migration metadata**, not a cache token.
- Mutations (`add_node`, `retract_node`, `add_justification`, `what_if_*`, etc.) operate directly on SQL inside a transaction and `commit()` / `rollback()`. There is no whole-network load→mutate→save round trip to short-circuit.

In effect PostgreSQL's own MVCC/transaction isolation already provides the "is the store current?" guarantee that `mtime` supplies for SQLite. A fresh `PgApi` connection always sees committed state at connection start, so there is nothing for a generation/schema token to invalidate.

### When a token *would* be needed

Only if someone extends `_network_cache` to also cache a `Network` object for the PostgreSQL backend. Because there is no file to `stat`, you would need a different generation source — e.g. a monotonic counter row in `rms_network_meta` bumped on every commit, or Postgres transaction/time info. Today no such caching exists, so no token is required and adding one would be dead code.

### Caveat about the observations

`find_generation_schema_token_in_pg` and `find_generation_schema_token_in_api` both reported `total_count: 0`, yet the raw file dumps clearly contain tokens like `psycopg`, `SCHEMA`, `schema_version`, and `_network_cache`. Those search counts are almost certainly false negatives (pattern or root mismatch), so they should not be treated as evidence either way. The positive evidence is in the function bodies themselves and in `tests/test_pg_dispatch.py`.

Also note that only the first 500 of 3,738 lines of `reasons/pg.py` were returned. Nothing in that slice suggests a cache, and the `PgApi` design (no in-memory `Network`) precludes one, but a full-file read would be needed to be 100% certain.

## Topics to Explore

- [file] `reasons/api.py` — Contains `_network_cache` and `_with_network`; the SQLite cache-invalidation contract lives here.
- [function] `reasons/api.py:_pg_dispatch` — Shows that every PG-enabled API call opens a fresh `PgApi` and bypasses `_network_cache`.
- [file] `reasons/storage.py` — `Storage.save` rewrites the whole DB file, which is why `mtime` works as the SQLite "generation token".
- [function] `reasons/pg.py:PgApi.init_db` — Writes `schema_version` into `rms_network_meta`; a natural place to add a PG generation counter if the cache were ever extended to PG.
- [general] `pg-transaction-isolation` — PostgreSQL's MVCC already gives the freshness guarantee that the mtime check supplies for SQLite.

## Beliefs

- `api-cache-is-sqlite-only` — `_network_cache` is only consulted by `_with_network`, which is never reached when `pg_conninfo` is passed.
- `pg-dispatch-bypasses-network-cache` — Every PG-enabled API function returns `_pg_dispatch(...)` before touching `_with_network`, so no cached `Network` is used on the Postgres path.
- `pgapi-has-no-in-memory-network` — `PgApi` stores only a connection and `domain_id`; all state lives in PostgreSQL tables and is read/written per SQL transaction.
- `mtime-is-the-sqlite-generation-token` — SQLite cache invalidation uses `os.path.getmtime(db_path)` because `Storage.save` rewrites the entire database file on every write.
- `pg-schema-version-is-metadata-not-a-cache-token` — `PgApi.init_db` writes `schema_version` to `rms_network_meta` for migration/metadata purposes; nothing in `reasons/pg.py` reads it to invalidate a cache.
