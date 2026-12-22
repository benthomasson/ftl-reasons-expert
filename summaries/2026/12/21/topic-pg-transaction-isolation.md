---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: PostgreSQL's MVCC already gives the freshness guarantee that the mtime check supplies for SQLite.

# Why the PG path has no mtime check

**Short version:** The mtime check in `reasons/api.py` is a *client-side cache-invalidation heuristic* that exists because the SQLite backend materializes a full `Network` object in memory — outside any transaction — from a file that anyone can rewrite. PostgreSQL's MVCC makes every query a fresh, consistent snapshot of committed data *at the server*, and the PG dispatch layer opens a fresh `PgApi` session per call. So the stale-cache window that the mtime poll exists to close never opens on the PostgreSQL side. The guarantee is structural, not engineered.

## What the mtime check buys on SQLite

Reconstructing from the grep fragments (the full function body wasn't returned, so this is the inferred shape):

```python
# reasons/api.py:119 — "Caches the Network object keyed by (db_path, mtime). Read-only calls..."
mtime = os.path.getmtime(db_path)          # line 127
# ... except OSError: mtime = None        # line 129

if cached and mtime is not None and cached[0] == mtime and not write:   # line 131
    # reuse cached Network
else:
    # rebuild from the db file
    mtime = os.path.getmtime(db_path)                          # line 163
    _network_cache[db_path] = (mtime, self.network)            # line 164
```

The cache exists for performance: a `Network` is an expensive in-memory graph, and read-only calls shouldn't re-parse the whole file. The problem is that the db file is **shared mutable state**. Another process — a second CLI invocation, an editor, anything — can rewrite it between two calls, and SQLite's transactional guarantees say nothing about a Python object cached *across* transactions. `os.path.getmtime` is the bridge: a cheap proxy for "has the underlying data changed since I built this object?"

`tests/test_network_cache.py:83-99` pins this contract explicitly: modify the db externally, assert `_network_cache[db][0] != cached_mtime` (line 99) — external write → mtime changes → cache bypassed.

Note the `not write` clause at line 131: even *self*-writes bypass the cache, because the app can't cheaply reason about its own invalidations — it just rebuilds and re-stamps (lines 163-164).

So the SQLite freshness story is: **poll file metadata before every read; rebuild on mismatch.** It's a heuristic, and it only works because the database *is* a file the application owns.

## Why PostgreSQL gets the same guarantee for free

Three structural differences, visible in the observations:

1. **There's no file to stat.** `_backend_kwargs` (`tests/test_pg_dispatch.py`) shows the two backends are addressed differently: SQLite by `{"db_path": ...}`, PG by `{"pg_conninfo": ..., "domain_id": ...}`. PG's data lives in the server's data directory; recent commits may exist only in shared buffers/WAL, and checkpoints/VACUUM touch files without logical change. An mtime poll against a conninfo string is meaningless — the SQLite heuristic has no PG translation. And with `domain_id` scoping rows inside shared tables, there's no single artifact whose mtime could represent "this network changed" anyway.

2. **MVCC makes every read fresh by construction.** Each statement runs in a transaction against a snapshot of committed data — under the default READ COMMITTED, as of the statement's start. Writers create new row versions rather than overwriting in place, so readers never see partial state and never need to poll for changes. This is exactly the property the mtime check *approximates* — except it's exact and race-free. Notably, `locate_isolation_level_usage` shows no isolation overrides (the one match is an unrelated test string about firewalls), so the default per-statement snapshot semantics apply.

3. **There's no cross-call cache to invalidate.** Per `test_dispatch_calls_pgapi_method` and `test_dispatch_passes_kwargs`, `_pg_dispatch(conninfo, domain_id, method, **kwargs)` builds a `PgApi` context manager per call — enter, run one targeted query (`show_node` returns a single node; `get_status` returns counts), exit. Nothing persists between dispatches; there's no PG counterpart of `_network_cache`, and zero mtime/MVCC matches outside the SQLite cache code.

## The mapping

| Freshness concern | SQLite (`reasons/api.py`) | PostgreSQL (`reasons/pg.py` via `_pg_dispatch`) |
|---|---|---|
| Data location | file at `db_path`, opened directly | server; client holds a connection + `domain_id` |
| Cross-call state | `_network_cache[db_path] = (mtime, network)` | none — `PgApi` per dispatch |
| Change detection | `os.path.getmtime` poll (127, 131) | MVCC snapshot per statement |
| Self-write handling | `not write` bypass + re-stamp (131, 163-164) | next dispatch's snapshot includes the commit |
| External-write safety | mtime mismatch → rebuild (test line 99) | external commits are simply commits the next snapshot sees |

## What the observations don't establish

- **The claim is "MVCC + per-call sessions," not MVCC alone.** MVCC guarantees freshness *per snapshot*, not per application cache. If someone later ported `_network_cache` to the PG backend, MVCC would *not* invalidate it — you'd need LISTEN/NOTIFY, advisory locks, or re-reads. The per-call session design is load-bearing.
- **We can't see `reasons/pg.py`.** `reasons_lib/pg.py`, `reasons_lib/storage.py`, and `reasons_lib/network.py` are all three-line shims re-exporting from `reasons.*`. The connection/transaction lifecycle above is inferred from the dispatch tests' `__enter__`/`__exit__` mocking.
- **Treat zero-match searches cautiously.** `locate_stale_logic` ("stale") returned 0 matches, yet `tests/test_pg_dispatch.py` imports `check_stale` from `reasons.api` — the search scope evidently missed content. `check_stale` is likely a *different* staleness concept (source-document freshness, cf. `hash_sources`), not network-cache staleness.
- The codebase never mentions MVCC (`locate_mvcc_mentions` = 0) — the freshness argument lives in the architecture, not in comments, which is precisely why it needs this explanation.

## Topics to Explore

- [file] `reasons/pg.py` — The real `PgApi` implementation hides behind the `reasons_lib/pg.py` shim; read it to confirm connection lifecycle, transaction boundaries, and that no cross-call caching exists.
- [function] `reasons/api.py:_pg_dispatch` — Verify it constructs a fresh `PgApi` context manager per call — the load-bearing half of the "MVCC is enough" claim.
- [file] `reasons/api.py` — The full network-cache function spanning lines ~119-164; grep fragments show the check/store points but not the rebuild path or where `_network_cache` is declared.
- [function] `reasons/api.py:check_stale` — A separate staleness concept imported by the tests; determine what it compares (likely source hashes vs. db state) and keep it distinct from network-cache staleness.
- [general] `pg-isolation-level-snapshots` — How READ COMMITTED vs. REPEATABLE READ fix snapshot age; explains why per-call sessions plus default isolation yields per-statement freshness.

## Beliefs

- `sqlite-cache-hit-requires-mtime-equality` — A cache hit in `reasons/api.py` requires an existing entry, a readable mtime (`mtime is not None`), `cached[0] == mtime`, and a read-only call (line 131); anything else forces a Network rebuild.
- `network-rebuild-refreshes-cached-mtime` — After rebuilding the Network, `reasons/api.py:163-164` re-reads the file's mtime and stores it as part of the `(mtime, network)` tuple in `_network_cache`.
- `external-sqlite-write-causes-cache-bypass` — `tests/test_network_cache.py:83-99` asserts that external modification of the db file changes the stored mtime, so the next call bypasses the cached Network.
- `pg-dispatch-creates-pgapi-per-call` — `_pg_dispatch` enters and exits a `PgApi` context manager on every invocation (per `tests/test_pg_dispatch.py`), so no Network, connection, or cache state persists across PG dispatches.
- `pg-backend-addresses-domains-not-files` — `_backend_kwargs` returns `{"pg_conninfo": ..., "domain_id": ...}` for PG and `{"db_path": ...}` for SQLite, so the PG backend has no file whose mtime could key or invalidate a cache.
