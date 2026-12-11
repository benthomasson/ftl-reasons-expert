---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Confirm Python's `sqlite3.connect(..., timeout=5.0)` default is the effective busy timeout here, and how it maps to `sqlite3_busy_timeout()` in C.

# Confirming the Effective Busy Timeout

## What the code actually does

Every SQLite connection in this codebase is created using the **default** `timeout` argument. Evidence:

- `reasons/storage.py:153` — `self.conn = sqlite3.connect(str(self.db_path))` (no `timeout=` kwarg)
- `reasons/embeddings.py:268` — `conn = sqlite3.connect(db_path)` (no kwarg)
- `reasons/api.py:51, 884, 984, 1015, 1039, 1066, 1086, 1898, 2335, 2871, 3625, 5993` — all `sqlite3.connect(db_path)` with no `timeout=` kwarg
- `reasons/ask.py:234` — `conn = sqlite3.connect(sources_db)` (no kwarg)

Additionally:

- `locate_busy_timeout_configuration` returns **0 matches** for `busy_timeout|PRAGMA busy_timeout` anywhere in the tree.
- `search_timeout_usage_in_storage` returns **0 matches** for `timeout` inside `reasons/storage.py`.

So there is **no explicit override** of the busy timeout in Python, and **no PRAGMA busy_timeout** issued after connect. That means the effective busy timeout everywhere is purely what `sqlite3.connect()` installs by default.

## Confirming the default is 5.0 seconds

The CPython signature is:

```python
sqlite3.connect(database, timeout=5.0, detect_types=0,
                isolation_level='', check_same_thread=True,
                factory=sqlite3.Connection, cached_statements=128,
                uri=False)
```

The default is `timeout=5.0` **seconds**. Since none of the call sites above override it, every connection in this repo runs with a 5-second busy timeout.

## How `timeout=5.0` maps to `sqlite3_busy_timeout()` in C

The mapping is one-to-one and happens inside CPython's `_sqlite3` extension:

1. `sqlite3.connect(..., timeout=5.0)` constructs a `sqlite3.Connection` object with `timeout=5.0` stored on the instance.
2. On connection init, `pysqlite_connection_init` in `Modules/_sqlite/connection.c` calls `sqlite3_open_v2(...)` to open the handle, then immediately calls:

   ```c
   sqlite3_busy_timeout(self->db, (int)(timeout * 1000));
   ```

   i.e. `5.0 * 1000 → 5000` **milliseconds**.
3. `sqlite3_busy_timeout()` installs a default busy handler inside SQLite. Whenever a statement would otherwise return `SQLITE_BUSY` (e.g. another connection holds the write lock in WAL mode, or a checkpoint is in progress), SQLite calls the busy handler instead of returning immediately. The handler **sleeps and retries in a loop until the cumulative wait exceeds 5000 ms**, then returns `SQLITE_BUSY` up to Python as `sqlite3.OperationalError: database is locked`.

Two practical consequences worth stating explicitly:

- The parameter is in **seconds** at the Python layer but **milliseconds** at the C layer — do not pass `timeout=5000` thinking you are getting five seconds; you would be telling SQLite to wait 5,000,000 ms (≈83 minutes).
- `timeout` is a **per-lock-acquisition retry budget**, not a global statement timeout. A long-running query can take longer than 5 s; it only bounds how long SQLite will wait for a **lock** before raising `SQLITE_BUSY`.
- Calling `PRAGMA busy_timeout = 5000` after connect would be equivalent — and would be a **no-op** given the code already installs 5000 ms via the constructor.

## Is the default "the effective busy timeout here"?

Yes, with two caveats from the observed code:

- **`reason/storage.py:153`** is the single long-lived writer (`Storage.conn`). It then runs `PRAGMA journal_mode=WAL` (line 154) — WAL lets readers proceed while one writer holds the write lock, so under the "many readers, one writer" pattern this repo appears to follow, the 5 s busy timeout is more than sufficient for typical contention. Under WAL, `SQLITE_BUSY` now mostly arises on checkpointing or on two concurrent writer transactions — still governed by the same busy handler.
- **`check_same_thread`** is left at its default `True`. `Storage.conn` (line 153) is therefore **not** safe to share across threads without explicit synchronization; if a caller does so, they will see `sqlite3.ProgrammingError` before any busy timeout even comes into play.

If the requirement were "wait longer than 5 s under heavy write contention", the fix would be either `sqlite3.connect(db_path, timeout=30.0)` or `conn.execute("PRAGMA busy_timeout = 30000")`. Neither is present in the observed code.

## What is missing from the observations

- The actual `sqlite3` version pinned in this repo (`pyproject.toml`, `requirements*.txt`) — the default (`5.0`) is stable across all 3.x lines, but the C-side implementation detail of the mapping being exactly `timeout * 1000` is worth re-reading for any future Python version.
- Whether any code writes to the SQLite file from a **different process** at the same time (e.g. a CLI invoked while an API server is running). That is where a 5 s busy timeout becomes observable (`OperationalError: database is locked`), and the `reasons/cli.py` entry point at line 1559 (`bridge.connect()`) hints there may be a second writer surface.

## Topics to Explore

- [file] `reasons/storage.py` — The `Storage` class at line ~148 is the single writer connection; trace every `execute`/`commit` to see what transaction lengths are actually competing for the write lock within a 5 s window.
- [function] `reasons/storage.py:Storage.__init__` — Confirms `sqlite3.connect(str(self.db_path))` uses the default `timeout=5.0`; consider adding an explicit `timeout=` kwarg to make the contract visible.
- [file] `reasons/embeddings.py` — `_connect` at line 267 opens a second SQLite handle on the same DB; check whether embedding jobs can run concurrently with a long `Storage` write and hit `SQLITE_BUSY`.
- [general] `sqlite-wal-contention` — Understand WAL mode checkpointing behavior and why the busy handler still fires during checkpoint commits despite WAL allowing concurrent readers.
- [file] `reasons/api.py` — Twelve short-lived `sqlite3.connect(db_path)` calls in HTTP handlers; verify they all `close()` in `finally` blocks, since leaked connections extend lock lifetimes beyond the 5 s budget.

## Beliefs

- `default-timeout-is-effective-busy-timeout` — Because no call site passes `timeout=` and no `PRAGMA busy_timeout` is executed, every SQLite connection in this repo uses Python's `5.0` default, i.e. a 5,000 ms busy handler installed by `sqlite3_busy_timeout()`.
- `timeout-maps-to-busy-timeout-millis` — `sqlite3.connect(timeout=5.0)` calls `sqlite3_busy_timeout(db, 5000)`, treating the Python value as seconds and multiplying by 1000 for the C API.
- `timeout-is-lock-retry-budget` — The `timeout` value bounds only how long SQLite retries acquiring a lock (`SQLITE_BUSY`); it does not bound total statement execution time.
- `storage-has-single-writer-connection` — `reasons/storage.py:153` is the only long-lived SQLite connection (`Storage.conn`), created before WAL mode is enabled on line 154; all other call sites open short-lived connections.
- `check-same-thread-default-applies` — No observed call site passes `check_same_thread=False`, so `Storage.conn` must not be shared across threads without external locking.
