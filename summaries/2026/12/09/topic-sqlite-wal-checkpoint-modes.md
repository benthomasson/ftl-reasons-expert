---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Compare `PASSIVE`, `RESTART`, and `TRUNCATE` behavior under concurrent readers before adopting one.

# Comparing `PASSIVE`, `RESTART`, and `TRUNCATE` checkpoints under concurrent readers

## TL;DR

**This codebase never invokes any checkpoint mode.** The searches for `PASSIVE|RESTART|TRUNCATE` and for `wal_checkpoint` both returned zero matches, so the only checkpointing happening today is SQLite's *implicit* autocheckpoint on the writer's connection, which behaves like `PASSIVE` with a 1000-page threshold. So the question "which one should we adopt?" is really "what would we be adding, and is it safe given how `Storage.save()` and `Storage.load()` are written?"

Answer in one line: **`PASSIVE` is the only mode that never stalls a reader and never turns into `SQLITE_BUSY`; `RESTART` and `TRUNCATE` both wait for every reader snapshot to retire, so they are maintenance tools, not steady-state defaults.** But the more urgent finding is that this code has a *reader-consistency* problem (`load()` uses no explicit transaction) that makes checkpoint tuning a second-order concern.

---

## What the code actually does today

### WAL is enabled at connection construction, in two places

- `reasons/storage.py:154` — inside `Storage.__init__`:
  ```python
  self.conn.execute("PRAGMA journal_mode=WAL")
  self.conn.execute("PRAGMA foreign_keys=ON")
  ```
- `reasons/api.py:5994` — the API layer also runs `conn.execute("PRAGMA journal_mode=WAL")`.

`journal_mode=WAL` is a *persistent property of the database file* (unlike most PRAGMAs, which are per-connection). Once either of these runs, every subsequent connection to that file opens in WAL mode, whether or not it re-issues the PRAGMA. So WAL is the operating mode for any reader of `reasons.db`.

### There is exactly one connection per `Storage`

`Storage.__init__` creates `self.conn = sqlite3.connect(str(self.db_path))` with the default `check_same_thread=True`. That means a single `Storage` instance cannot serve two threads — concurrent readers must be **separate `Storage` objects / separate connections**, each with its own WAL read snapshot.

### `save()` is one giant write transaction, and it is WAL-heavy

In `reasons/storage.py:save()`, the entire clear-and-rewrite is wrapped in `with self.conn:`. Inside that transaction it issues, among others:

```python
self.conn.execute("DELETE FROM node_tags")
self.conn.execute("DELETE FROM node_sources")
self.conn.execute("DELETE FROM justifications")
self.conn.execute("DROP TABLE IF EXISTS nodes_fts")
self.conn.execute(FTS_CREATE)
self.conn.execute("DELETE FROM nodes")
self.conn.execute("DELETE FROM nogoods")
self.conn.execute("DELETE FROM repos")
self.conn.execute("DELETE FROM propagation_log")
self.conn.execute("DELETE FROM network_meta")
```

then re-inserts every node into both `nodes` **and** `nodes_fts`. For a network of *N* nodes, one `save()` writes roughly the entire database twice into the `-wal` file before the single commit at the end of the `with` block. `tests/test_storage.py::TestRoundTrip::test_save_overwrites` confirms the semantics: save is full replacement, not incremental.

That commit is exactly the event at which SQLite's autocheckpoint fires today.

### `load()` issues many independent SELECTs

`Storage.load()` reads `PRAGMA table_info(nodes)`, then `SELECT id, text, truth_value, ... FROM nodes`, then justifications, nogoods, meta, repos, log, etc. There is **no `BEGIN`** anywhere in the observed code, and Python's `sqlite3` in legacy transaction mode opens implicit transactions only before DML — not before `SELECT`. Each `SELECT` therefore runs in autocommit and takes its **own** WAL snapshot.

### There are no concurrency tests

`find_concurrency_related_tests` returned zero matches for `concurrent|reader|readers|checkpoint|PASSIVE|RESTART|TRUNCATE`. `tests/test_storage.py` only contains `TestRoundTrip` (154 total lines, 153 returned) — single-threaded, one `Storage` per test, `store.close()` at the end. Nothing in the suite would catch a checkpoint-induced reader stall or a torn `load()`.

---

## How the three modes differ

All three are values of the `sqlite3_wal_checkpoint_v2` mode (reachable from Python as `PRAGMA wal_checkpoint(PASSIVE|RESTART|TRUNCATE)`). The invariant they share: **a checkpoint can only copy frames from the `-wal` file back into the main DB up to the oldest frame still needed by any reader's snapshot.** None of them can "yank" the WAL out from under an active reader — the difference is entirely in *what they do when they can't finish*.

| | Waits for readers to finish? | Effect on new writers | WAL file | Failure mode |
|---|---|---|---|---|
| **`PASSIVE`** (default / autocheckpoint) | **No** | Holds the checkpoint lock briefly; writer may proceed after | Not reset while other connections are open; grows without bound if readers never release | **Never returns `SQLITE_BUSY`**; reports `busy=1` and how many frames it did copy |
| **`RESTART`** | **Yes** — waits until no reader has a snapshot older than the start of the WAL | Writer blocks until checkpoint completes | Frames are checkpointed and the WAL is *reset* so the next writer starts at frame 1 (file size unchanged) | Invokes the busy handler; can return `SQLITE_BUSY` on timeout. Long/continuous readers can starve it indefinitely |
| **`TRUNCATE`** | **Yes** — same wait as `RESTART` | Writer blocks until checkpoint completes | Same reset as `RESTART`, **plus** the `-wal` file is truncated to 0 bytes on disk (frees disk space) | Same `SQLITE_BUSY` semantics as `RESTART`, plus OS-level caveats: on some platforms (notably Windows) truncation fails if another connection has the `-wal` file open, even with no conflicting locks |

Concretely, for a reader workload:

- **`PASSIVE`** is transparent to readers. A reader keeps its snapshot; the checkpoint copies whatever prefix is safe; anything still referenced by the reader stays in the WAL. Under sustained read load, `PASSIVE` may copy **zero** frames and the WAL just grows. The reader never sees an error or a stall.
- **`RESTART`** does not block *new* readers from starting, but each new reader resets the "oldest snapshot" clock, so with steady reader traffic `RESTART` can livelock — it keeps waiting for a moment when no reader exists, which never comes. When it finally succeeds, the WAL is logically back to frame 1, but the file on disk is still full size.
- **`TRUNCATE`** has the same waiting discipline and additionally needs exclusive access to the `-wal` file to `ftruncate` it. It's the most aggressive and the most likely to fail or stall under concurrent readers; it's the right choice only for a quiesce/shutdown/maintenance path where you know no reader is active.

In short: **`PASSIVE` trades WAL size for zero reader impact; `RESTART` and `TRUNCATE` trade reader latency (and potential writer starvation) for WAL reclamation.**

---

## Why this matters specifically for this codebase

1. **The writer is chunky.** `save()` rebuilds the FTS index (`DROP TABLE IF EXISTS nodes_fts` → `FTS_CREATE` → re-insert every node's text) inside the same transaction as the `nodes` rewrite. A single save produces a large WAL span, and WAL growth between autocheckpoints is correspondingly large.

2. **The reader is long and non-atomic.** `load()` runs many `SELECT`s without `BEGIN`. Under `PASSIVE`, each `SELECT` sees a coherent snapshot, but *different* `SELECT`s may see *different* snapshots if a `save()` commits in between. You could get `nodes` from generation N and `justifications` from generation N+1. That is a correctness bug that no checkpoint mode fixes — in fact, `RESTART`/`TRUNCATE` would only make it *less likely* by coincidence, at the cost of stalling readers.

3. **There is no busy timeout in `Storage.__init__`.** The observed constructor sets only `journal_mode` and `foreign_keys`. The default `busy_timeout` is 0, so any `SQLITE_BUSY` from a `RESTART`/`TRUNCATE` (or even a writer contention on `save()`) surfaces immediately as an exception to the caller. If you ever introduce `RESTART`/`TRUNCATE` on the same connection that serves short-lived readers, you'd want `PRAGMA busy_timeout` first.

4. **There is no WAL-size safety valve.** Nothing calls `wal_checkpoint` and nothing sets `PRAGMA wal_autocheckpoint`. If a long-lived reader (e.g. a process that opened a `Storage` and holds a read snapshot across many operations) coexists with repeated `save()` calls, the `-wal` file will grow without any code noticing.

---

## Recommendation

- **Default / steady state: `PASSIVE`.** It is already what you have implicitly via autocheckpoint, and it is the only mode whose behavior is invisible to readers (`busy=1` is informational, never an error). If WAL growth is a concern, the low-risk move is an explicit `PRAGMA wal_checkpoint(PASSIVE)` immediately after `save()`'s commit and/or lowering `PRAGMA wal_autocheckpoint`, not switching modes.
- **`RESTART`:** use only where you can tolerate blocking writers and cannot tolerate a large WAL on disk but still expect readers — it gives you the "WAL starts at frame 1" property without the OS-level truncation hazard. Accept the starvation risk under read-heavy load.
- **`TRUNCATE`:** use only on a quiesce path — process shutdown, a maintenance command, or immediately after a bulk import before serving traffic. Never on a path that shares a connection with active readers.
- **Before adopting anything:** fix `load()`'s snapshot problem by wrapping its reads in an explicit `BEGIN`/`COMMIT` (or a dedicated read connection with `PRAGMA read_uncommitted=0` and a single transaction), and add a concurrency test. Otherwise you're tuning checkpoint behavior around a reader that can't correctly consume the result anyway.

---

## What's missing to make a final decision

The observations are **insufficient** for a full adoption decision. Specifically absent:

- **Where connections are created outside `Storage`.** We see `reasons/api.py:5994` sets WAL, but not whether the API opens one connection per request, a pool, or reuses a single connection. That determines whether readers are long-lived (which makes `RESTART`/`TRUNCATE` pathological) or short-lived.
- **Any `PRAGMA busy_timeout` or `PRAGMA wal_autocheckpoint` calls.** Neither appears in the 400 observed lines; confirm they don't exist elsewhere.
- **Multi-process usage.** The CLI (`reasons embed`, `reasons` commands) and an API server may open the same DB file simultaneously; `TRUNCATE` behaves differently across processes, especially on Windows.
- **A `close()` implementation.** Tests call `store.close()`, but `Storage.close` is not in the observed excerpt; whether it checkpoints before closing determines whether the last WAL contents ever get merged.
- **Reader concurrency tests.** None exist (`tests/test_storage.py` is 100% sequential round-trip tests).

---

## Topics to Explore

- [function] `reasons/storage.py:save` — Confirm the transaction boundary and the FTS drop/recreate; this is the sole WAL-producing path and the place a post-commit `PASSIVE` checkpoint would live.
- [function] `reasons/storage.py:load` — Verify the absence of an explicit `BEGIN`; this is the reader that would be affected by (and, without a transaction, silently corrupted by) concurrent `save()` calls.
- [file] `reasons/api.py` — Inspect around line 5994 to see how connections are created and scoped (per request? global? pooled?), which determines whether readers are long-lived enough for `RESTART`/`TRUNCATE` starvation to matter.
- [file] `tests/test_storage.py` — The only storage test file; it has no concurrency coverage, so any checkpoint change is currently untested.
- [general] `wal-checkpoint-under-readers` — The upstream SQLite semantics (`sqlite3_wal_checkpoint_v2`) for `PASSIVE`/`RESTART`/`TRUNCATE`, especially the "oldest reader snapshot" rule and the `busy`/`log`/`checkpointed` return triple.

## Beliefs

- `wal-mode-is-enabled-at-connection-construction` — `Storage.__init__` (`reasons/storage.py:154`) and `reasons/api.py:5994` both execute `PRAGMA journal_mode=WAL`; because `journal_mode` is persistent in the DB file, every subsequent connection opens the database in WAL mode regardless of whether it re-issues the PRAGMA.
- `no-explicit-checkpointing-exists` — The codebase contains zero references to `wal_checkpoint`, `PASSIVE`, `RESTART`, or `TRUNCATE`, so WAL reclamation is entirely delegated to SQLite's default autocheckpoint at commit time.
- `storage-save-is-a-single-write-transaction` — All of `Storage.save()`'s `DELETE`, `DROP TABLE`, and `INSERT` work runs inside `with self.conn:`, so one commit publishes the whole network and that commit is the autocheckpoint trigger.
- `storage-load-requires-an-explicit-snapshot` — `Storage.load()` issues multiple independent `SELECT`s with no `BEGIN`, so under Python's legacy transaction handling each statement takes its own WAL snapshot and a concurrent `save()` can yield a `Network` mixing two generations.
- `storage-has-a-single-nonshared-connection` — `Storage` holds exactly one `sqlite3.Connection` created with the default `check_same_thread=True`, so concurrent readers must be separate `Storage` instances rather than threads sharing one object.
- `save-produces-wal-volume` — `Storage.save()` drops and recreates `nodes_fts` and re-inserts every node's text in the same transaction as the `nodes` rewrite, writing roughly two full copies of the node corpus to the WAL per save.
