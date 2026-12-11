---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Function: convert_to_premise in reasons/api.py

# `convert_to_premise` — API Wrapper

## 1. Purpose

`convert_to_premise` is a public entry point in the functional API layer (`reasons/api.py`) that turns a **derived belief** into a **premise** by removing all of its justifications from the Truth Maintenance System (TMS). In a TMS, a node without justifications is treated as an axiom, so stripping justifications effectively promotes the node from "derived/computed" status to "assumed true" status.

It exists so CLI commands, LangGraph tools, and scripts can perform this operation without managing `Storage` lifecycle themselves — the wrapper handles DB open/load/save/close (or caching) for the caller and dispatches transparently to a PostgreSQL backend when configured.

## 2. Contract

**Preconditions**
- `node_id` should refer to an existing node in the network. Not enforced by types; the underlying `Network.convert_to_premise` is expected to raise `KeyError` if absent.
- `db_path` (SQLite path) must be an accessible database file if `pg_conninfo` is falsy. `_with_network` calls `os.path.getmtime` and instantiates `Storage(db_path)` which will create/open the file.
- If `pg_conninfo` is used, `domain_id` should identify the correct domain in the PG backend (not validated here).

**Postconditions**
- On success (SQLite path): the node's `justifications` list is empty, its `truth_value` is recomputed (typically `IN` because a premise has no blockers), and the mutated network is persisted back to the DB (write=True triggers save in `__exit__`).
- Pubsub change events are published if any truth values differ between before/after snapshots (only when subscribers exist).
- In-memory `_network_cache[db_path]` is refreshed with the new mtime/network.
- Returned dict matches the docstring: `{"node_id": str, "old_justifications": int, "truth_value": str, "changed": list[str]}` — but that shape is produced by the *backend* (`Network.convert_to_premise` / `PgApi.convert_to_premise`), not this function. If the backend changes shape, this wrapper silently passes it through unchanged.

**Invariants**
- Exactly one backend is used per call based on truthiness of `pg_conninfo`.
- The SQLite branch always takes a write lock and persists; there is no dry-run mode.

## 3. Parameters

| Name | Type | Notes |
|---|---|---|
| `node_id` | `str` | Identifier of the node to promote to premise. Should already exist. Edge case: if it doesn't, expect `KeyError` from the backend. |
| `db_path` | `str` (default `DEFAULT_DB` = `"reasons.db"`) | Path to the SQLite DB. Ignored if `pg_conninfo` is truthy. Cannot be `None` — the wrapper passes it straight to `_with_network`, which calls `os.path.getmtime(db_path)` inside a try/except `OSError`, and then `Storage(db_path)` to load. |
| `pg_conninfo` | anything truthy / falsy (typically `str` conninfo or `None`) | If truthy, dispatches to PostgreSQL backend. **Not type-checked** — an empty string `""` or empty dict `{}` will fall through to the SQLite path. |
| `domain_id` | optional (typically `str`/`int`) | Only meaningful for the PG backend; passed verbatim to `_pg_dispatch`. Ignored in SQLite branch. |

## 4. Return Value

The dict returned by `Network.convert_to_premise` (SQLite) or `PgApi.convert_to_premise` (PG) is passed through **unmodified**. Per the docstring, callers should expect:

```python
{
    "node_id": str,            # the id that was converted
    "old_justifications": int, # how many justifications were stripped
    "truth_value": str,        # resulting truth value (usually "IN")
    "changed": list[str],      # ids of nodes whose truth value changed in cascade
}
```

Callers must handle:
- `KeyError` if `node_id` does not exist.
- The backend may omit or rename keys if its contract diverges — the wrapper does not validate.

## 5. Algorithm

1. **Branch on backend**: `if pg_conninfo:` → call `_pg_dispatch(pg_conninfo, domain_id, "convert_to_premise", node_id=node_id)`. `_pg_dispatch` opens a `PgApi` context manager and calls `getattr(pg, "convert_to_premise")(node_id=node_id)`, returning the result directly (short-circuits the rest).
2. **SQLite path**:
   - Enter `_with_network(db_path, write=True)`. In `_Ctx.__init__`:
     - If `write=True`, the read cache is bypassed (cache check requires `not write`), so it always loads fresh via `Storage(db_path).load()`.
     - No access-tag filtering is done here — the API layer passes the raw network.
   - `__enter__` snapshots `truth_value` for all nodes **if** there are pubsub subscribers on `db_path` (used later for change events).
   - Call `net.convert_to_premise(node_id)`, return the dict.
   - `__exit__`:
     - If `write=True` and no exception: `self.store.save(self.network)`.
     - If `_before` was captured: compute diffs via `pubsub.compute_changes(self._before, after, db_path)` and `pubsub.publish(events, db_path)`.
     - `self.store.close()`.
     - Refresh `_network_cache[db_path] = (mtime, network)` (unless an exception occurred during write).
     - Return `False` so any in-flight exception propagates.

## 6. Side Effects

- **Disk I/O**: reads `db_path` mtime; loads full network from SQLite; writes the whole network back on success.
- **In-memory state**:
  - `_network_cache[db_path]` is updated with the new `(mtime, Network)` snapshot.
  - Any *other* live reference to the previously cached `Network` (from read-only callers) is **not** invalidated — but its reference was displaced. This is a known design tension in the caching layer.
- **Pubsub**: if subscribers exist and truth values changed, publishes events computed from a before/after diff.
- **Truth-value propagation**: the underlying `Network.convert_to_premise` may cascade (its result includes `"changed"`), so downstream nodes that depended on this node's derived status can flip.
- **PG backend**: instead of the above, opens a PostgreSQL connection and mutates through `PgApi`.

## 7. Error Handling

- **No `try/except` in this function.** All exceptions bubble up:
  - `KeyError` if `node_id` missing (from `Network.convert_to_premise`).
  - `sqlite3.OperationalError` / `sqlite3.DatabaseError` if the DB can't be opened or is corrupted.
  - `OSError` from `getmtime` is swallowed inside `_with_network` (sets `mtime=None`), so a non-existent file path causes a fresh `Storage(db_path)` to be instantiated — which generally initializes a new DB.
  - Exceptions from `self.store.save` in `__exit__` propagate (write path).
  - PG backend errors (e.g., `psycopg` connection failures) propagate from `_pg_dispatch`.
- If an exception occurs during the body, `__exit__` skips save (checks `exc_type is None`) and skips cache update, returning `False` so the exception propagates.

## 8. Usage Patterns

- **CLI**: `reasons convert-to-premise NODE_ID [--db PATH]`.
- **LangGraph tools**: bound as a callable; the dict result is JSON-serialized.
- **Programmatic**:
  ```python
  from reasons.api import convert_to_premise
  try:
      result = convert_to_premise("belief-42")
  except KeyError:
      # node didn't exist
      ...
  ```
- **Caller obligations**:
  - Handle `KeyError` for missing nodes.
  - Do not pass a falsy-but-meaningful `pg_conninfo` (e.g., `""`) — use `None` to select SQLite.
  - Accept that the write is atomic-per-call but not transactional across multiple API calls: each call opens/writes/saves its own network snapshot. Concurrent writers can clobber each other (last-write-wins based on mtime).
  - Don't hold a reference to a `Network` obtained from a previous read-only call and assume it reflects this mutation.

## 9. Dependencies

- `_with_network`, `_network_cache`, `DEFAULT_DB` (same module).
- `reasons.network.Network` — provides `.convert_to_premise(node_id)` returning the result dict.
- `reasons.storage.Storage` — `.load()` / `.save()` / `.close()`.
- `reasons.pubsub` — `has_subscribers`, `compute_changes`, `publish`.
- `reasons.pg.PgApi` (lazily imported inside `_pg_dispatch`) — for the PG backend path.

---

## Assumptions not enforced by the type system

- **`pg_conninfo` truthiness** selects the backend; an empty string/dict/`0` silently selects SQLite even if the caller "meant" PG.
- **`node_id` existence** is not checked here; it's delegated to the backend. A missing node produces `KeyError` from `Network.convert_to_premise`, but the exact error type is a backend contract.
- **Result-dict shape** is contract-only (docstring); no runtime validation occurs, so a backend contract change silently propagates.
- **`db_path` writability** is assumed; `_with_network(..., write=True)` will fail on save if the file is read-only, but no preflight check happens.
- **`domain_id`** is meaningless for the SQLite branch but silently accepted.
- **Cache coherence**: concurrent callers that loaded via the read-cache may retain a stale `Network` object after this write invalidates the cache entry (the entry is overwritten, not deep-copied).

## Topics to Explore

- [function] `reasons/network.py:Network.convert_to_premise` — the real logic that strips justifications and propagates truth values
- [function] `reasons/api.py:_with_network` — the caching / write / pubsub lifecycle that this function depends on
- [function] `reasons/pg.py:PgApi.convert_to_premise` — the PostgreSQL counterpart; verify contract parity with the SQLite path
- [file] `reasons/pubsub.py` — how before/after truth-value diffs are computed and published on writes
- [general] `network-cache-coherence` — whether read-cache consumers can observe stale `Network` objects after a write from this function

## Beliefs

- `convert-to-premise-is-backend-dispatch` — `convert_to_premise` delegates to `PgApi.convert_to_premise` when `pg_conninfo` is truthy, and to `Network.convert_to_premise` otherwise.
- `convert-to-premise-uses-write-mode` — The SQLite branch always enters `_with_network(db_path, write=True)`, which bypasses the read cache and persists on success.
- `convert-to-premise-produces-changed-list` — The returned dict includes a `"changed"` list of node IDs whose truth value changed during cascade.
- `convert-to-premise-passes-result-through` — The wrapper returns the backend's dict unchanged; the docstring's key names are a backend contract, not a runtime guarantee.
- `convert-to-premise-triggers-pubsub-on-change` — If pubsub subscribers exist and truth values change, `_with_network.__exit__` publishes computed change events after the save.
- `convert-to-premise-has-no-dry-run` — There is no dry-run or preview mode; every successful call mutates and persists the network.
