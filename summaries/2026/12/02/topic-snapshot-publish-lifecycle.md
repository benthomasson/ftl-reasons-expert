---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Search `reasons/api.py` for `snapshot`, `publish`, `before`, `after`, and `finally` to trace the full context-manager lifecycle.

# Tracing the Context-Manager Lifecycle in `reasons/api.py`

## ⚠️ First, a data discrepancy to resolve

The two automated grep results in the observations report **zero matches** for `snapshot|publish|before|after|finally` and for `contextmanager|__enter__|__exit__|yield` in `reasons/api.py`. **That is wrong.** The raw file read of lines 1–500 of the same file clearly shows all of those tokens:

- `self._before` ("before" snapshot) — inside `_Ctx.__enter__`
- `after = { nid: n.truth_value ... }` ("after" snapshot) — inside `_Ctx.__exit__`
- `pubsub.publish(events, db_path)` ("publish") — inside `_Ctx.__exit__`
- `__enter__` / `__exit__` — the class-based context manager protocol
- `finally:` — inside `_get_node_tags`

So either the grep was run against a stale copy of the file, or the grep tool output is buggy. **Treat the `read_reasons_api_beginning` payload as authoritative**, and disregard the two `total_count: 0` grep results.

---

## The actual lifecycle: `_with_network`

`_with_network` is **not** a `@contextmanager` generator. It is a **factory returning an instance of a nested `_Ctx` class** that implements `__enter__` / `__exit__`. It lives in the first 500 lines of `reasons/api.py`, between `_resolve_namespace` and `clear_network_cache`. Docstring:

> "Caches the Network object keyed by `(db_path, mtime)`. Read-only calls reuse the cached network when the file hasn't changed. Write calls always load fresh, save, then update the cache."

### Phase 1 — Construction (`_with_network(db_path, write) → _Ctx()`)

Inside `_Ctx.__init__`:

1. `mtime = os.path.getmtime(db_path)` in a `try/except OSError` — `mtime = None` if the DB doesn't exist yet.
2. Look up `_network_cache[db_path]` (module-level `dict[str, tuple[float, Network]]`).
3. **Cache hit branch** — `if cached and mtime is not None and cached[0] == mtime and not write:` → reuse `cached[1]` as `self.network`, and **leave `self.store = None`** (no SQLite handle opened).
4. **Miss branch** — otherwise, `self.store = Storage(db_path)` and `self.network = self.store.load()`.
5. `self._before = None` (snapshot slot pre-allocated).

Note the invariant this bakes in: **writes never hit the cache** (`not write` is required), so every write context starts from a fresh DB read. Reads hit only when the on-disk mtime still matches.

### Phase 2 — Snapshot (`_Ctx.__enter__`)

```python
def __enter__(self):
    if write and pubsub.has_subscribers(db_path):
        self._before = {
            nid: n.truth_value
            for nid, n in self.network.nodes.items()
        }
    return self.network
```

Two conditions gate the "before" snapshot:
- `write` is `True` (read-only contexts never snapshot), **and**
- `pubsub.has_subscribers(db_path)` is truthy (no point computing a diff nobody is listening to).

If both hold, `self._before` becomes `{node_id: truth_value}` for every node in the freshly loaded network. This is the "before" side of the diff. If either fails, `_before` stays `None` and the exit path will skip publishing entirely.

The return value is the *network object*, which is what `with _with_network(...) as net:` binds to — every caller in this file (`add_node`, `add_justification`, `retract_node`, `ensure_namespace`, `list_namespaces`, …) then mutates `net` directly.

### Phase 3 — Body execution

Callers mutate `net` (e.g., `net.add_node(...)`, `net.retract(...)`). This is where `retract_node` *also* takes its own local before-snapshot (`before = {nid: n.truth_value for ...}`) for computing restoration hints — separate from `_with_network`'s internal `_before`.

### Phase 4 — Finalize (`_Ctx.__exit__`)

```python
def __exit__(self, exc_type, exc_val, exc_tb):
    if write and exc_type is None:
        if self.store:
            self.store.save(self.network)
            if self._before is not None:
                after = {nid: n.truth_value for nid, n in self.network.nodes.items()}
                events = pubsub.compute_changes(self._before, after, db_path)
                pubsub.publish(events, db_path)
    if self.store:
        self.store.close()
    if not (write and exc_type is not None):
        try:
            mtime = os.path.getmtime(db_path)
            _network_cache[db_path] = (mtime, self.network)
        except OSError:
            pass
    return False
```

Four branches, in order:

1. **Happy-path write** (`write and exc_type is None`): persist with `self.store.save(self.network)`. If a `_before` snapshot was taken, build the `after` dict from the (now-mutated) network, compute changes with `pubsub.compute_changes(before, after, db_path)`, and fire them via `pubsub.publish(events, db_path)` — implemented at **`reasons/pubsub.py:70`** as `def publish(events: list[ChangeEvent], db_path: str) -> None:`.
2. **Read path** (`write=False`): skip save and skip publish.
3. **Write-with-exception** (`write and exc_type is not None`): skip save, skip publish — the in-memory mutations are abandoned.
4. **Always-close**: `if self.store: self.store.close()` — releases the SQLite handle on every path where one was opened. Cache-hit reads have `self.store = None`, so this is a no-op there.

The **cache update** is guarded by `not (write and exc_type is not None)`. That is intentionally equivalent to "update on read, update on successful write, do *not* update on a write that raised." This prevents the cache from being poisoned with unpersisted mutations and stale mtime. On the exception path the DB file is unchanged and the cached `Network` stays whatever it was previously, so the next read re-opens `Storage` and re-loads.

`return False` means exceptions are **not** suppressed — they propagate to the caller, but only after the handle close and cache-skip logic has run.

### Summary trace

| Step | Where | Write-only? | What happens |
|---|---|---|---|
| Load strategy | `_Ctx.__init__` | No (behavior differs) | Read hits `_network_cache` if mtime matches; write always opens `Storage` and `load()`s |
| Snapshot ("before") | `_Ctx.__enter__` | Yes, plus `pubsub.has_subscribers` | `self._before = {node_id: truth_value}` |
| Mutate | caller body | — | Caller edits `net` (`add_node`, `retract`, …) |
| Diff ("after") + publish | `_Ctx.__exit__`, `write and exc_type is None` | Yes | `store.save(network)` → `pubsub.compute_changes(before, after, db_path)` → `pubsub.publish(events, pubsub.py:70)` |
| Close | `_Ctx.__exit__` | No | `self.store.close()` if a `Storage` was opened |
| Cache update | `_Ctx.__exit__` | No, but skipped on write+exception | Re-read `mtime`, store `(mtime, network)` in `_network_cache` |

### Where the literal `finally` actually lives

Not in `_with_network` (the exit paths are plain sequential `if` statements). It's in `_get_node_tags`, whose body wraps the `SELECT` in `try:` and closes the connection in `finally: conn.close()` — a best-effort guard against leaks if the query raises. That's the only literal `finally` keyword in the first 500 lines.

### Race-condition caveats worth flagging to your colleague

- **`_before` capture race**: subscribers are checked in `__enter__` but changes are published in `__exit__`. A subscriber that attaches *between* enter and exit will miss the event; a subscriber that detaches will still get the diff. Not catastrophic, but not atomic.
- **No cache invalidation across processes**: `_network_cache` is a module-level dict. Another process writing to the same `db_path` also bumps the mtime, so the *next* read here will re-load (mtime mismatch). But an already-open read context will not see it. Writes never touch the cache for read paths, so cross-process conflicts surface only as "your read-only view is stale for the duration of the `with` block."
- **Cache-poisoning guard**: the `not (write and exc_type is not None)` condition is the single most important invariant — removing it would let a rolled-back write leak into the cache.

### External dependency to note

`pubsub.publish` is defined at `reasons/pubsub.py:70`. Everything else in the lifecycle — `pubsub.has_subscribers` and `pubsub.compute_changes` — is imported via `from . import pubsub` and called from `api.py`.

---

## Topics to Explore

- [file] `reasons/pubsub.py` — Defines `has_subscribers`, `compute_changes`, and `publish` (line 70); the rest of the context-manager's diff/publish half lives here
- [function] `reasons/api.py:retract_node` — Caller of `_with_network` that also takes its own `before` snapshot for restoration hints, separate from `_before`
- [function] `reasons/api.py:_get_node_tags` — The only literal `finally:` block in the first 500 lines; guards `conn.close()` on the SELECT path
- [file] `reasons/storage.py` — `Storage.load()` and `Storage.save()` are the external state boundary the context manager wraps
- [general] `network-cache-invalidation` — How `_network_cache`, mtime comparison, and cross-process writes interact; worth stress-testing concurrent reads vs writes

## Beliefs

- `network-context-manager-is-class-based` — `_with_network` returns an instance of nested class `_Ctx` implementing `__enter__`/`__exit__`; it is not a `@contextmanager` generator.
- `write-contexts-snapshot-before-truth-values` — `_Ctx.__enter__` populates `self._before = {node_id: truth_value}` only when `write=True` **and** `pubsub.has_subscribers(db_path)` is truthy.
- `write-contexts-publish-change-events` — On a successful write, `_Ctx.__exit__` runs `store.save(network)` → `pubsub.compute_changes(before, after, db_path)` → `pubsub.publish(events, db_path)` (the latter at `reasons/pubsub.py:70`).
- `write-exceptions-skip-save-and-publish` — When `__exit__` receives `exc_type is not None` during a write, the network is not saved, `pubsub.publish` is not called, and `_network_cache` is not updated; the DB handle is still closed.
- `read-contexts-reuse-network-cache` — Read-only contexts whose `db_path`/mtime pair matches `_network_cache` skip `Storage(db_path)` entirely (`self.store` stays `None`), avoiding a DB handle open.
