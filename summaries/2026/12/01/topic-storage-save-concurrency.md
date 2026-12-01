---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Explore `Storage.save`/`Storage.load` transaction and locking behavior to understand cross-process writer safety.

## Summary

`Storage` is a SQLite-backed persistence layer at `reasons/storage.py:123`. It uses SQLite file locking and WAL mode, but it does **not** implement application-level cross-process writer coordination such as `fcntl.flock`, `portalocker`, or atomic temp-file replacement. The search results show those helpers are absent from `reasons/storage.py`; the only explicit lock found is unrelated: `_cost_lock` in `reasons/llm.py:57`, and `reasons/pg.py:3` describes the separate PostgreSQL transaction model.

So the important distinction is:

- **SQLite protects against database corruption and concurrent write conflicts** by serializing write transactions.
- **`Storage.save` does not protect against logical lost updates** when multiple processes load, mutate, and save their own full in-memory `Network`.

## `Storage.save` transaction behavior

`Storage.save` is a full-network rewrite. It opens a connection context with:

```python
with self.conn:
```

and inside that block deletes and rewrites `node_tags`, `node_sources`, `justifications`, `nodes`, `nogoods`, `repos`, `propagation_log`, and `network_meta`.

The `with self.conn:` context manager commits on normal exit and rolls back on exception. Because the first write is a `DELETE FROM node_tags`, SQLite acquires a write lock at that point and holds it until commit. This means a crash or exception during `save` should roll back the whole rewrite rather than leave a partially rewritten database.

However, `Storage.save` does **not** use `BEGIN IMMEDIATE` or any explicit pessimistic lock. That matters because it first reads existing `node_tags` and `node_sources` to preserve “externally-added” rows before clearing the tables. Those reads happen before the first write lock is acquired. A concurrent process could add a tag/source after the snapshot read and before the `DELETE`, and `save` would delete the new row without restoring it.

## `Storage.load` transaction behavior

The visible portion of `Storage.load` performs multiple independent queries against `self.conn`: schema inspection, node SELECTs, justification SELECTs, and so on. It does not wrap the load in `with self.conn:` or an explicit `BEGIN` in the observed code.

That means `load` does not establish a single read snapshot across the whole network. In WAL mode, readers do not block writers, but each statement can see a different committed state. If another process commits a `save` between the node query and the justification query, `load` can mix pre-commit and post-commit rows. The save itself is atomic, but the load is not one consistent read transaction.

The observations only include the first 400 of 482 lines of `reasons/storage.py`, so the tail of `load` is not visible. Based on the observed portion, there is no read transaction wrapper, but the remainder should be checked to confirm.

## Cross-process writer safety

The SQLite connection is created with:

```python
self.conn = sqlite3.connect(str(self.db_path))
self.conn.execute("PRAGMA journal_mode=WAL")
self.conn.execute("PRAGMA foreign_keys=ON")
```

inside `Storage.__init__` under `reasons/storage.py:123`.

Implications:

- SQLite WAL allows multiple readers and one write transaction at a time.
- Writer transactions are serialized by SQLite’s database locking.
- No explicit `busy_timeout` customization or retry loop is provided. `sqlite3.connect` is called without `timeout=`, so the default lock-wait timeout applies, typically 5 seconds. A long save can block another writer and produce `sqlite3.OperationalError: database is locked`.
- There is no version check, compare-and-swap, or expected-`updated_at` precondition in `save`. `network_meta.updated_at` is rewritten, but it is not used to reject stale writers.
- Therefore concurrent writers can produce **last-writer-wins lost updates**: process A and process B both load the same network, mutate different nodes, and save. SQLite serializes the saves, but the second save replaces the first save’s entire network state.
- The tests in `tests/test_storage.py` cover round-trip and `test_save_overwrites`, but they do not cover concurrent writers or lock contention.

Overall: `Storage.save` is transactionally atomic from SQLite’s perspective, but it is not logically safe for multiple independent writer processes without external coordination or optimistic concurrency control.

## Topics to Explore

- [file] `reasons/storage.py` — Read the remaining lines of `load` and `close` to confirm whether the full load path ever opens an explicit read transaction.
- [function] `reasons/storage.py:Storage.save` — Inspect the `with self.conn` block and the ext tag/source preservation race before the first write lock.
- [function] `reasons/storage.py:Storage.load` — Verify whether the complete method uses one snapshot or multiple independent SELECTs.
- [general] `sqlite-wal-concurrency` — Understand SQLite’s one-writer/multi-reader semantics, busy timeout behavior, and `BEGIN IMMEDIATE`.
- [general] `optimistic-concurrency-control` — Evaluate version checks or compare-and-swap to prevent last-writer-wins lost updates.

## Beliefs

- `storage-uses-sqlite-wal` — `Storage.__init__` enables WAL journal mode and foreign keys on its SQLite connection.
- `storage-save-wraps-write-block-in-connection-context` — `Storage.save` uses `with self.conn:` so normal exit commits and exceptions roll back the delete/rewrite sequence.
- `storage-save-has-no-optimistic-concurrency-check` — `save` overwrites the full network without checking a version or `updated_at`, so concurrent writers can produce last-writer-wins lost updates.
- `storage-has-no-application-level-file-lock` — `reasons/storage.py` does not use `fcntl`, `portalocker`, `os.replace`, or a temp-file lock; writer serialization is delegated to SQLite.
- `storage-load-mixes-statement-snapshots` — The visible `Storage.load` issues multiple SELECTs without `with self.conn`/`BEGIN`, so a concurrent commit between statements can produce a mixed snapshot.
