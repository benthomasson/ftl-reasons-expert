---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Function: __exit__ in reasons/api.py

# `_with_network._Ctx.__exit__` — `reasons/api.py`

## Purpose

Implements the teardown half of the `_with_network` context manager. It is responsible for the load → operate → save → notify → close → cache-invalidate lifecycle that every public API function in `reasons/api.py` relies on. Concretely, it:

1. Persists the mutated `Network` back to the `Storage` (only on successful write blocks).
2. Computes and publishes pub/sub events describing which nodes changed truth value.
3. Closes the `Storage` handle.
4. Refreshes the process-wide `_network_cache` so subsequent read-only calls can skip disk I/O.

## Contract

**Preconditions (enforced by `_Ctx.__init__`)**
- `self.store` is set whenever `write=True`; on `write=False` it may be `None` if the network was served from cache.
- `self.network` is a live `Network` object; for a cache hit it is the shared object in `_network_cache`, **not a copy**.
- `self._before` is either a `dict[str, str]` snapshot of `{node_id: truth_value}` or `None`. It is populated only in `__enter__` when `write and pubsub.has_subscribers(db_path)`.

**Postconditions**
- On `write=True` and no exception from the `with` block: `Storage.save()` has been called, pub/sub events (if `_before` is not `None`) have been published, `Storage.close()` has been called, and `_network_cache[db_path]` is set to `(fresh_mtime, self.network)`.
- On `write=True` and the block raised: **nothing is saved** to disk; the store is still closed (assuming `save` was skipped); the cache is **not** updated; the in-memory mutation is discarded.
- On `write=False`: nothing is saved; the store is closed if it exists; the cache is updated (regardless of whether the block raised).

**Invariants**
- `return False` — exceptions from the `with` block are never suppressed.
- Cache entries are keyed by `db_path` and validated by file mtime; on write, the mtime is refreshed *after* `save()` so the next read hits the cache.

## Parameters

The Python context-manager protocol supplies these; no caller passes them directly.

- `exc_type: type[BaseException] | None` — Exception class raised in the `with` body, or `None` on clean exit. Used as the "wrote successfully?" signal.
- `exc_val: BaseException | None` — Exception instance.
- `exc_tb: TracebackType | None` — Traceback.

Implicit state read from `self`: `write`, `store`, `network`, `_before`, and the bound `db_path` from the enclosing closure.

## Return Value

Always `False`. It deliberately does **not** return `True` (which would swallow the exception), and it does **not** return `None` (which would have the same effect as `False`, but `False` is explicit).

## Algorithm

Step-by-step:

1. **Save gate** — `if write and exc_type is None:` Only enter the save branch when this was a write context *and* the user code did not raise. A raised exception acts as a rollback: nothing is persisted.

2. **Persist** — `if self.store: self.store.save(self.network)`. The `self.store` guard is defensive; by construction it is always true when `write=True` (the cache branch in `__init__` is only taken when `not write`). The whole network (nodes, justifications, truth values, metadata) is serialized to the SQLite file.

3. **Publish delta** — `if self._before is not None:` Recompute the `{node_id: truth_value}` mapping from the now-saved network, call `pubsub.compute_changes(self._before, after, db_path)` to produce change events, then `pubsub.publish(events, db_path)`. `_before` will be `None` when there were no subscribers at `__enter__` time, so most write calls pay only the cost of re-reading truth values (essentially free).

4. **Always close the store** — `if self.store: self.store.close()`. Runs on both clean and exceptional exits, but see *Error Handling* — this is **not** in a `try/finally`, so a raise from `save()` or `publish()` will skip it.

5. **Cache refresh gate** — `if not (write and exc_type is not None):`. Equivalent to *"update the cache unless this was a failed write."* It means:
   - `write=False` → always update cache (even if the block raised).
   - `write=True, exc_type=None` → update cache.
   - `write=True, exc_type!=None` → skip; the write was rolled back, so the cache would otherwise hold a diverged network.

6. **Stat and store in cache** — `mtime = os.path.getmtime(db_path)`; then `_network_cache[db_path] = (mtime, self.network)`. After a successful write this stales the previous cache entry by mtime mismatch, so the next read misses and reloads. Or, more typically, it refreshes the cache so the *next* read hits.

7. Return `False`.

## Side Effects

- **Disk I/O** — `Storage.save()` writes the SQLite database; `os.path.getmtime()` reads file metadata.
- **Resource release** — `Storage.close()` closes the connection.
- **Messaging** — `pubsub.publish(events, db_path)` invokes subscribers synchronously; the payload may include newly-added nodes, retracted nodes, and truth-value flips.
- **Process-wide state mutation** — `_network_cache[db_path]` is updated; on cache-hit reads this replaces the entry with a freshly-stat'd tuple pointing to the *same* `Network` object.
- **In-memory mutation of the shared network** — because read-only cache hits share the cached `Network`, any write-back to `_network_cache[db_path]` preserves that sharing.

## Error Handling

- **No try/finally around save → close**. If `Storage.save()`, `pubsub.compute_changes()`, or `pubsub.publish()` raises, execution jumps out of `__exit__` before `self.store.close()`, **leaking the store handle**. Callers therefore must not assume `close()` runs.
- **`os.path.getmtime` failure is swallowed** with `except OSError: pass`. Practical meaning: if the file vanished or became unreadable between `save()` and the stat, the cache simply is not updated; the next read will reload from disk (potentially creating a fresh empty store if the file is gone — see *Assumptions*).
- **Exceptions propagate unchanged** because the method returns `False`.
- **No exception is swallowed** from `save`, `compute_changes`, or `publish`; a failure there masks any exception the block had already raised (Python prioritizes the new exception).

## Usage Patterns

This is never called directly. It is always reached via:

```python
with _with_network(db_path, write=True) as net:
    net.add_node(...)
# __exit__ runs here: saves + publishes + closes + refreshes cache
```

Caller obligations:

- **Don't retain `net`** after the `with` block: on a successful write it will be the object in the cache (`_network_cache[db_path][1]`) and may be reused by future context managers. If the caller mutated it, they've implicitly changed the cached copy.
- **Read-only functions must not mutate `net` in place**, because the cache-update gate is `not (write and exc_type is not None)`, which means read-only `with` blocks always update the cache. The convention in this file is to `copy.deepcopy(net)` first (see `what_if_retract`, `what_if_assert`, `what_if_supersede`). Nothing in the type system enforces this.
- **Writing is a rollback-on-exception semantic**: to save partial changes, do multiple `_with_network` blocks.
- **Pub/sub is best-effort and single-shot per write block.** Events are computed once at exit; there is no per-operation event stream.

## Dependencies

- `os` — `getmtime` for cache-key validation.
- `reasons.pubsub` — `has_subscribers`, `compute_changes`, `publish`.
- `reasons.storage.Storage` — `save`, `close` (and `load` in `__init__`).
- Module-level `_network_cache: dict[str, tuple[float, Network]]` in `reasons/api.py`.

## Assumptions Not Enforced by Types

1. **`write=True` implies `self.store is not None`.** True today because `__init__`'s cache-hit branch is gated on `not write`, but nothing asserts it.
2. **Read-only callers do not mutate `self.network`.** The cache is refreshed even on read exceptions, so a mutating read-only caller silently corrupts the cache.
3. **`save()` is atomic enough that `getmtime(db_path)` immediately after reflects the save.** If `Storage.save` writes to a temp file and atomically renames, this holds; otherwise a stale mtime would let stale reads hit the cache.
4. **Subscribers added during a write block are not notified.** `_before` is captured in `__enter__`; if `has_subscribers` returned `False` then, late subscribers miss the events.
5. **`pubsub.compute_changes` tolerates node additions/removals** across `_before`/`after` (they are not symmetric dicts after write operations that add or delete nodes).
6. **`save`, `compute_changes`, and `publish` do not raise** — otherwise `store.close()` leaks.

---

## Topics to Explore

- [function] `reasons/api.py:_with_network` — The `__init__` / `__enter__` halves; the cache-hit branch and `_before` snapshot are critical to understanding `__exit__`'s gates.
- [file] `reasons/pubsub.py` — `has_subscribers`, `compute_changes`, and `publish` — the event semantics that `__exit__` relies on.
- [file] `reasons/storage.py` — `Storage.save` and `Storage.close`; whether save is atomic, and how a crash mid-save is handled.
- [function] `reasons/api.py:what_if_retract` — The canonical example of a read-only caller that must `deepcopy` because the cached `Network` is shared.
- [general] `cache-coherency` — How `_network_cache`, mtime, and cross-process writes interact; `clear_network_cache` is the escape hatch.

## Beliefs

- `pubsub-events-computed-once-per-write-exit` — Delta events are computed a single time in `__exit__` from the `_before` snapshot vs. the current network, not streamed per mutation.
- `write-exception-rolls-back-save` — If the `with` block raises, `Storage.save` is never called, so the on-disk database is left untouched.
- `store-close-is-not-finally-guarded` — `self.store.close()` is not in a `finally`; a raise from `save`, `compute_changes`, or `publish` leaks the store handle.
- `cache-updated-on-read-even-after-exception` — The cache-update gate is `not (write and exc_type is not None)`, so failed read-only blocks still overwrite the cache entry.
- `read-only-cache-hits-share-Network-object` — On a cache hit, `self.network` is the same object stored in `_network_cache`, so callers must not mutate it in place.
