---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Search for `BEGIN IMMEDIATE`, `with self.conn`, `commit`, and `rollback` around multi-table mutations.

## Summary

The observed searches show **no explicit `BEGIN IMMEDIATE` anywhere**. The only real transaction boundary around a multi-table rewrite is in `reasons/storage.py:Storage.save`, which uses `with self.conn:`. The `with self.conn` matches in `reasons/pg.py` are not transaction context managers — they are all `with self.conn.cursor() as cur:` cursor scopes.

### What the searches show

- `BEGIN IMMEDIATE`: **0 matches**. There is no explicit immediate transaction/locking in the observed results.
- `with self.conn`: matches in `reasons/pg.py` at lines `130`, `230`, `297`, `360`, `405`, `442`, `487`, `577`, `585`, `651`, `680`, `739`, `790`, `810`, `844`, `867`, `923`, `952`, `1051`, `1064`, `1089`, `1222`, `1261`, `1326`, `1344`, `1425`, `1442`, `1514`, `1535`, `1584`. Every listed match is `with self.conn.cursor() as cur:` or `cur2:`. These close cursors; they do **not** commit/rollback a transaction.
- Explicit `commit()` / `rollback()` calls exist in `reasons/api.py` and `reasons/pg.py`. Examples:
  - `reasons/pg.py:123` `self.conn.rollback()`
  - `reasons/pg.py:162` `self.conn.commit()`
  - `reasons/pg.py:282` `self.conn.commit()`
  - `reasons/pg.py:474` `self.conn.rollback()`
  - `reasons/pg.py:519` `self.conn.rollback()`
  - `reasons/api.py:1025`, `1052`, `1098`, `2361`, `6000`, etc. `conn.commit()`
- The actual multi-table rewrite in `reasons/storage.py:Storage.save` uses `with self.conn:` around clearing and rewriting `node_tags`, `node_sources`, `justifications`, `nodes_fts`, `nodes`, `nogoods`, `repos`, `propagation_log`, and `network_meta`, then reinserting nodes, FTS rows, justifications, tags, sources, nogoods, metadata, repos, and log entries.

## Multi-table mutation behavior

### `reasons/storage.py:Storage.save`

`Storage.save` is the clearest multi-table mutation path in the observed code. It:

1. Snapshots externally-added rows from `node_tags` and `node_sources`.
2. Deletes all rows from related tables.
3. Rebuilds `nodes_fts`.
4. Reinserts nodes, FTS rows, justifications, tags, sources, nogoods, metadata, repos, and propagation log entries.

All of this is inside:

```python
with self.conn:
    ...
```

For `sqlite3`, that connection context manager commits on successful exit and rolls back on exception. So `Storage.save` is transactionally protected as one unit, but it uses SQLite’s default deferred transaction behavior. There is no `BEGIN IMMEDIATE`, so the write lock is acquired on the first write rather than at transaction start.

### `reasons/storage.py:Storage._init_schema`

`_init_schema` is different. It uses direct `self.conn.execute(...)` and `self.conn.executescript(...)` calls, plus explicit `self.conn.commit()` calls after migrations such as FTS rebuilds and `node_tags` / `node_sources` backfills. It is not wrapped in a single `with self.conn:` block. Also, `sqlite3.Connection.executescript(...)` can implicitly commit a pending transaction before running the script, so schema/migration multi-table work should not be assumed to be one atomic unit.

### `reasons/pg.py`

`reasons/pg.py` has explicit `commit()` and `rollback()` calls, but the `with self.conn.cursor()` matches only manage cursor lifetime. To know whether those commits/rollbacks correctly bound multi-table mutations, you need the surrounding method bodies around lines such as `123`, `162`, `282`, `474`, and `519`. The observation does not include that context.

### Search-result caveat

Some search results are inconsistent with the raw file read:

- `find_multi_table_sql_mutations` returned `0` matches, but the `reasons/storage.py` content clearly contains many `INSERT INTO` and `DELETE FROM` statements.
- `find_storage_transaction_helpers` returned `0`, but `reasons/storage.py` contains `self.conn.commit()` and `with self.conn:`.
- `find_with_self_conn` reports `total_count: 60` but lists 30 matches.
- `find_commit_rollback_calls` reports `total_count: 69` but lists 30 matches.

So the zero-count mutation/helper searches should not be treated as proof of absence. The full match list or correct search scope is missing.

## Topics to Explore

- [file] `reasons/storage.py` — Inspect exact line numbers for `Storage.save`, `_init_schema`, and the `with self.conn:` boundary; verify which multi-table operations are atomic.
- [function] `reasons/storage.py:Storage.save` — Confirms the main multi-table rewrite is protected by the SQLite connection context manager and relies on implicit commit/rollback.
- [file] `reasons/pg.py` — Review methods around rollback lines `123`, `474`, `519` and commit lines `162`, `282`, `349`, `385`, `398`, `433` to see which mutations they protect.
- [file] `reasons/api.py` — Inspect commit calls at lines `1025`, `1052`, `1098`, `2361`, `6000`, etc. to determine whether they wrap multi-table API-level mutations.
- [general] `transaction-test-coverage` — The observed transaction test search returned no matches; check whether commit/rollback paths around multi-table mutations are tested elsewhere.

## Beliefs

- `no-begin-immediate` — No `BEGIN IMMEDIATE` appears in the observed search results.
- `storage-save-uses-connection-context-manager` — `Storage.save` wraps its multi-table rewrite in `with self.conn:` in `reasons/storage.py`.
- `pg-with-self-conn-is-cursor-context` — The `with self.conn` matches in `reasons/pg.py` are `with self.conn.cursor()` cursor scopes, not transaction context managers.
- `storage-init-schema-commits-directly` — `Storage._init_schema` uses direct `execute`/`executescript` calls and explicit `self.conn.commit()` calls rather than one `with self.conn:` transaction.
- `mutation-search-results-are-unreliable` — The mutation/helper searches returned zero matches despite the `reasons/storage.py` read showing many `INSERT INTO`, `DELETE FROM`, and `commit()` calls, so those zero counts are not reliable evidence of absence.
