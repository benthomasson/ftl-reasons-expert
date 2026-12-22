---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Standard pattern for using `PRAGMA data_version` to invalidate derived caches across connections.

## First, a correction to the premise

`PRAGMA data_version` appears **nowhere** in this codebase — the searches for `data_version` in both code and documentation returned zero matches. What the repo *does* have is exactly the problem `data_version` is meant to solve: a derived, in-memory cache of the SQLite database (the `Network` cache behind `_with_network` in `reasons/api.py`) that must be invalidated when *other connections* write to the same file. It currently solves this with **file mtime comparison**, which is fragile — especially since the repo runs in WAL mode (`reasons/storage.py:154`).

So the useful answer is: here is the standard `data_version` pattern, here is what the repo does instead, and here is exactly where the pattern would drop in.

## The standard pattern, in general

`PRAGMA data_version` returns a per-connection integer with these semantics:

- Two reads **on the same connection** differ if and only if some **other connection** committed to the database in between. "Other connection" means any other SQLite connection — same process or different process.
- Commits made **through the reading connection do not change its own value**. The connection already knows about its own writes.
- The absolute value is meaningless; only deltas observed on the same connection matter.
- It's a header/shared-memory read — O(1), no table scan — and it works correctly under WAL, where commits append to the `-wal` file and never touch the main database file.

The canonical pattern:

```python
def _data_version(conn: sqlite3.Connection) -> int:
    # Autocommit read: picks up the latest committed counter even in WAL
    # mode, as long as no read transaction is held open on this connection.
    return conn.execute("PRAGMA data_version").fetchone()[0]

@contextmanager
def cached_view(db):
    entry = cache.get(db)
    if entry and _data_version(entry.sensor) == entry.version:
        yield entry.view            # hit: no other connection committed
        return
    sensor = entry.sensor if entry else open_long_lived_connection(db)
    version = _data_version(sensor)  # capture BEFORE loading (see below)
    view = load_view(db)
    cache[db] = Entry(version, view, sensor)
    yield view
```

Three rules that make it correct:

1. **Keep a long-lived "sensor" connection** per cached database and always compare values read from *that* connection.
2. **Capture the version *before* (or inside the same read transaction as) the load.** If you capture it after, a commit that races the load gets absorbed into the recorded version while being absent from the snapshot — a permanently stale cache. Capturing before costs at worst one spurious reload.
3. **Refresh the cache explicitly on your own writes**, because your own commits never bump your own `data_version`. The write path must replace the cache entry itself.

## What this repo does instead

From `tests/test_network_cache.py` (the `reasons/api.py` internals weren't captured), the cache is:

- `_network_cache: dict[db_path, (mtime, Network)]` — index 0 is the file's mtime, index 1 is the loaded `Network` (confirmed by `test_read_populates_cache` asserting on `_network_cache[db][1].nodes` and by `test_external_modification_invalidates_cache` at `tests/test_network_cache.py:82` asserting `_network_cache[db][0]` changed).
- `_with_network(db)` re-stats the file per read; matching mtime → serve the cached `Network` (`test_cached_read_skips_storage` asserts the *same object* is returned); mismatched → fresh load via `Storage`.
- `_with_network(db, write=True)` always loads fresh and replaces the cache entry on success (`test_write_loads_fresh`, `test_write_updates_cache`), and a raised exception keeps the dirty network out of the cache (`test_write_exception_does_not_poison_cache`).
- `clear_network_cache(db)` / `clear_network_cache()` evict one or all entries.

Crucially, `test_external_modification_invalidates_cache` at `tests/test_network_cache.py:82` doesn't perform a real external write — it calls `time.sleep(0.05)` and then `os.utime(db, None)` to *forge* an mtime change. The test validates the comparison mechanism, not the real-world scenario it's meant to defend against.

## Why mtime is the weak link in this codebase

- **WAL defeats mtime.** `Storage.__init__` sets `journal_mode=WAL` (`reasons/storage.py:154`, and again for the separate proposals connection at `reasons/api.py:5994`). Under WAL, a commit appends frames to `db-wal` and updates `db-shm`; the main `.db` file's mtime only moves when a **checkpoint** runs. Checkpoint-on-last-close only fires when the closing connection is the *last* connection overall — and this repo demonstrably has concurrent connections (the proposals API opens its own at `reasons/api.py:5994-5997`). So whether the mtime check ever sees an external write depends on connection lifetimes the cache doesn't control. `PRAGMA data_version` is immune to this because it tracks commits, not file writes.
- **Timestamp granularity.** The `time.sleep(0.05)` in the test is a tell that the authors already worry about filesystem mtime resolution; two writes within one timestamp tick compare equal.
- **The signal is gameable and indirect** — `os.utime` proves it.

There's a nice architectural fit, too: `Storage.save` is a *full database rewrite* ("Clear and rewrite (simple strategy for small networks)" — it deletes and re-inserts everything in `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, and rebuilds `nodes_fts`). The cached `Network` is therefore a whole-database snapshot, so `data_version`'s coarse "someone committed *something*" signal is exactly the right granularity — no need to know *what* changed. (An app-level alternative would be a counter row in `network_meta` or `MAX(rowid)` from `propagation_log`, but those only catch writers that remember to log, and cost a real query; `data_version` catches every SQLite commit for a header read.)

## The drop-in for this codebase

```python
# reasons/api.py (sketch)
@dataclass
class _CacheEntry:
    version: int                  # PRAGMA data_version captured at load time
    network: Network
    sensor: sqlite3.Connection    # long-lived; idle in autocommit, so it
                                  # holds no locks and blocks no WAL writer

def _with_network(db, write=False):
    entry = _network_cache.get(db)
    if entry and not write:
        if _data_version(entry.sensor) == entry.version:
            yield entry.network
            return
    sensor = entry.sensor if entry else _open_sensor(db)
    version = _data_version(sensor)      # capture BEFORE the load
    net = _fresh_load(db)                # existing Storage-backed path
    _network_cache[db] = _CacheEntry(version, net, sensor)
    yield net
```

The existing write-path semantics already satisfy rule 3 — `_with_network(db, write=True)` replacing the cache entry itself is precisely the "own commits don't bump own `data_version`" compensation. `clear_network_cache` would additionally need to close sensor connections. The `os.utime` test would be replaced by one that opens a second `sqlite3` connection, commits a real row, and asserts the cache reloads — a test the current design would likely *fail* under WAL with a held-open reader.

## What the observations don't show

- The actual implementation of `_with_network`, `_network_cache`, and `clear_network_cache` in `reasons/api.py` — only their behavior via tests and the PRAGMA cluster at lines 5994-5997. The exact mtime comparison code (e.g., whether it ever stats `db-wal`) is unverified.
- `reasons/storage.py` beyond ~line 300 of 516: the load path that hydrates a `Network`, and whether `Storage` instances (and therefore `Storage.conn`) persist alongside cached `Network`s — which determines whether `Storage.conn` can double as the sensor connection or a dedicated one is needed.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — The cache-hit/miss decision point where the mtime comparison lives; the single place a `PRAGMA data_version` check would replace it, and where you can measure the cost of a miss (full reload via Storage).
- [function] `reasons/api.py:clear_network_cache` — Cache lifecycle management; a data_version design adds per-db sensor connections that this function must close, changing its contract from "drop a tuple" to "drop a tuple and a connection."
- [file] `reasons/storage.py` — The uncaptured lines ~300-516 should contain the Network hydration path and reveal whether `Storage.conn` is long-lived, deciding where the sensor connection can live.
- [general] `wal-checkpointing-and-mtime` — When WAL checkpoints actually run (including checkpoint-on-last-close), which determines exactly when the current mtime check happens to work versus silently misses external commits.
- [general] `multi-connection-writers` — Inventory every connection opened against a cached db: the proposals connection at `reasons/api.py:5994`, each `Storage` instance, and separate CLI invocations — these are the "other connections" whose commits a data_version sensor must catch.

## Beliefs

- `network-cache-entries-contain-mtime-and-network` — Each `_network_cache[db]` entry is a tuple whose index 0 is the db file's mtime and index 1 is the loaded `Network`, as asserted by `test_read_populates_cache` and `test_external_modification_invalidates_cache` (tests/test_network_cache.py:82).
- `data-version-has-zero-usages` — A search for `data_version` across the codebase returns zero matches in both code and documentation; all existing PRAGMA usage is limited to `journal_mode=WAL`, `foreign_keys`, and `table_info` migrations (reasons/storage.py:154-166, reasons/api.py:5994-5997).
- `wal-mode-prevents-reliable-mtime-invalidation` — Because `Storage` enables WAL (reasons/storage.py:154), commits by other connections append to the `-wal` file and the main db file's mtime changes only at checkpoint time, making mtime-based cache invalidation dependent on connection lifetimes the cache does not control.
- `data-version-requires-write-path-refresh` — `PRAGMA data_version` ignores commits made on the same connection, so any data_version-based cache must refresh itself on its own write path — a requirement `_with_network(db, write=True)` already satisfies by loading fresh and replacing the cache entry.
- `storage-save-rewrites-whole-database` — `Storage.save` deletes and re-inserts every row of nodes, justifications, nogoods, repos, propagation_log, and network_meta (and rebuilds nodes_fts), so the cached `Network` is a whole-database snapshot and any external commit — exactly the signal `data_version` provides — is a true invalidation.
