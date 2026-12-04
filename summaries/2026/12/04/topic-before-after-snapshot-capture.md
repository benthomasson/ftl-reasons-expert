---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Trace callers and helper functions around `reasons/api.py:155` to find where database snapshots are captured or read.

## Trace around `reasons/api.py:155`

At `reasons/api.py:155`, the code is **not** capturing or reading a database snapshot. It is the argument line inside a `pubsub.compute_changes(...)` call:

```python
events = pubsub.compute_changes(
    self._before, after, db_path
)
```

Within the returned `reasons/api.py` block starting at line 120, line 155 maps to the `self._before, after, db_path` argument. This call compares two **in-memory dictionaries of node truth values**:

- `self._before` is captured in `_Ctx.__enter__` when `write` is true and pubsub has subscribers, around `reasons/api.py:138-142`.
- `after` is computed in `_Ctx.__exit__` after `self.store.save(self.network)`, around `reasons/api.py:150-153`.
- `pubsub.compute_changes(...)` is called at `reasons/api.py:154-156`.
- `pubsub.publish(events, db_path)` follows at `reasons/api.py:157`.

So line 155 is part of **change detection for pubsub**, not database snapshot capture.

## Where database reads/writes actually happen

The relevant database access is in the `_Ctx` helper class inside the context-manager factory:

- `_Ctx.__init__` at `reasons/api.py:123-135`
  - Checks the file mtime with `os.path.getmtime(db_path)` at `reasons/api.py:126`.
  - Looks up `_network_cache` at `reasons/api.py:129`.
  - If cache is valid and `write` is false, reuses `cached[1]` at `reasons/api.py:131`.
  - Otherwise constructs `Storage(db_path)` at `reasons/api.py:133` and reads the network via `self.store.load()` at `reasons/api.py:134`.

- `_Ctx.__exit__` at `reasons/api.py:145-166`
  - On successful write, persists the network with `self.store.save(self.network)` at `reasons/api.py:148`.
  - Closes storage at `reasons/api.py:158-159`.
  - Updates `_network_cache[db_path] = (mtime, self.network)` at `reasons/api.py:163` unless the write failed.

Thus, if “database snapshot” means a full network image loaded from or saved to storage, the closest operations are:

- **Read/load**: `Storage(db_path)` + `self.store.load()` at `reasons/api.py:133-134`.
- **Write/save**: `self.store.save(self.network)` at `reasons/api.py:148`.
- **In-memory cache snapshot**: `_network_cache` keyed by `db_path` and mtime at `reasons/api.py:129-133` and `reasons/api.py:160-164`.

## Callers and helper functions

The observed block returns `_Ctx()` at `reasons/api.py:168`, so this is a context-manager factory. Callers would use it via a `with` statement, but the actual call sites are **not included** in the observations.

Helpers visible in the observations:

- `clear_network_cache(db_path=None)` at `reasons/api.py:171-180`
  - Clears the in-memory `_network_cache`, not a database snapshot.

- `_pg_dispatch(...)` at `reasons/api.py:183-187`
  - Dispatches to `PgApi` for PostgreSQL-backed operations.
  - No snapshot logic is visible in this helper.

- `init_db(...)` starts at `reasons/api.py:190`
  - The returned block only shows the beginning of this function, so its snapshot behavior cannot be determined from the observations.

## Snapshot/backup search results

The provided searches found:

- `find_snapshot_references`: `total_count: 0`
- `find_backup_dump_checkpoint_references`: `total_count: 0`
- `find_snapshot_functions_in_storage`: `total_count: 0`

So within the observed scopes, there are **no explicit functions or references named `snapshot`, `backup`, `dump`, `checkpoint`, or `capture`**.

That means the code may be using `Storage.load()` and `Storage.save()` as the snapshot-like mechanism, or explicit snapshot logic may live outside the observed files/search scopes.

One caveat: the search `find_storage_or_db_usage_in_api` reported zero matches even though the line context clearly contains `Storage(db_path)`, `db_path`, and `os.path.getmtime`. That search result appears inconsistent with the returned context, so it should not be relied on without rerunning the query.

## Missing information

To fully trace snapshot capture/read behavior, these are missing:

- The exact function name and signature above `reasons/api.py:120`.
- Call sites of the context-manager factory returned by `_Ctx()`.
- The implementation of `Storage.load()` and `Storage.save()`.
- The implementation of `pubsub.compute_changes(...)`.
- The PostgreSQL backend `PgApi` implementation.
- A repository-wide search for snapshot/backup terms, not just the observed API/storage scopes.

## Topics to Explore

- [file] `reasons/api.py` — Locate the enclosing context-manager function before line 120 and find its callers.
- [function] `reasons/storage.py:Storage.load` — Confirm whether loading the network is implemented as a full snapshot read or as incremental row reconstruction.
- [function] `reasons/storage.py:Storage.save` — Confirm whether saving writes a full database snapshot or only changed records.
- [file] `reasons/pubsub.py` — Inspect `compute_changes` and `publish` to verify they operate only on in-memory truth-value dictionaries.
- [general] `database-snapshot-search` — Run a repository-wide search for snapshot/backup/dump/checkpoint/capture because the scoped searches returned zero matches.

## Beliefs

- `line-155-is-not-a-database-snapshot` — `reasons/api.py:155` is an argument to `pubsub.compute_changes`, using in-memory `_before` and `after` truth-value dictionaries.
- `network-read-uses-storage-load` — The context manager reads the network from storage via `Storage(db_path)` and `self.store.load()` around `reasons/api.py:133-134`.
- `network-write-uses-storage-save` — Successful write-mode exit persists the network via `self.store.save(self.network)` at `reasons/api.py:148`.
- `network-cache-is-mtime-keyed` — `_network_cache` stores `(mtime, network)` and is reused only when the cached mtime matches and `write` is false.
- `explicit-snapshot-symbols-absent` — The observed searches found no explicit `snapshot`, `backup`, `dump`, `checkpoint`, or `capture` references in the API/storage scopes.
