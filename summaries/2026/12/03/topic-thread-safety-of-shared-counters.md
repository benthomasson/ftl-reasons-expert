---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Why a single `threading.Lock` around a mutable module dict is used here, and what invariants that protects.

# The Lock Around the Mutable Module Dict

## Short answer: the premise doesn't match the observations

The evidence you gathered does **not** contain a `threading.Lock`, nor a `with … lock` block, nor any `acquire()`/`release()` call:

- `find_threading_locks` → `total_count: 0`
- `find_lock_usage` → `total_count: 0`
- `find_module_level_dicts` → `total_count: 0`

So there is no lock site in the observations to point at. Two things are worth calling out before answering the underlying design question:

1. **The grep patterns appear to be false negatives.** `reasons/pubsub.py` clearly defines a module-level annotated dict at module scope:
   ```python
   _subscribers: dict[str | None, list[Subscriber]] = {}
   ```
   That should match `find_module_level_dicts` unless the `^` anchor was used without `re.MULTILINE`, or the pattern rejected the annotated form. Similarly, `_network_cache` is imported and mutated in `tests/test_network_cache.py`, so a module-level mutable dict definitely exists in `reasons/api.py` — it just isn't in the observations.
2. **The lock, if it exists, lives in `reasons/api.py`** (the only file not shown that plausibly owns `_network_cache` and `_with_network`). The observations are insufficient to confirm its presence, line number, or exact scope.

## What a single lock around a mutable module dict *would* protect here

There are two real module-level mutable dicts in this codebase that a lock would need to defend. The invariants are different, and it's worth separating them because a single lock is the right answer only if the protected region is read-mostly or the contention is acceptable.

### 1. `reasons/pubsub.py` — `_subscribers`

`_subscribers` is `dict[db_path | None, list[Subscriber]]`. The functions that touch it are `subscribe`, `unsubscribe`, `has_subscribers`, `publish`, and `clear`. A lock around this dict would protect:

- **Structural integrity of the dict during iteration.** `publish` does `list(_subscribers.get(None, []))` then `targets.extend(_subscribers.get(db_path, []))` before iterating. The `list(...)` snapshot is what makes delivery safe against a callback that re-enters `subscribe` or `unsubscribe`, but the two `get` calls themselves are still two separate reads; a concurrent `clear()` between them is benign because `.get` returns `None`/`[]`, but a concurrent `unsubscribe` that pops the key mid-`publish` is fine only because `setdefault`/`pop` on the outer dict are atomic under the GIL. A lock here is that the *snapshot* is taken atomically with respect to writers.
- **Empty-key invariant.** `unsubscribe` calls `_subscribers.pop(db_path, None)` when a list empties. The invariant is "no key maps to an empty list." Without a lock, two `unsubscribe` calls can both observe `len == 1`, both call `subs.remove(callback)`, and race to `pop` — the second `pop` is a no-op so it's benign today, but the invariant is what a lock would formalize.
- **Re-entrancy.** Any callback passed to `publish` may itself call `subscribe`/`unsubscribe`. A lock must be released before invoking subscribers, or subscribers must never call back into the registry. `publish` already iterates a snapshot, so the lock can be held only during snapshot construction — this is the invariant a lock is *for*: **the lock is held only over `_subscribers` accesses, never over subscriber execution.**

### 2. `reasons/api.py` — `_network_cache` (inferred)

The tests in `tests/test_network_cache.py` establish the shape: `_network_cache[db_path]` is a tuple indexed `[0]` = mtime, `[1]` = `Network` (see `test_external_modification_invalidates_cache` and `test_write_exception_does_not_poison_cache`). A lock around this dict protects a more valuable set of invariants:

- **Check-then-load atomicity.** `_with_network(db, write=False)` must check the cached mtime against `os.stat(db).st_mtime` and load from storage if stale, without another thread inserting a newer entry in between (`test_external_modification_invalidates_cache`).
- **Pristine-cache invariant on write failure.** `test_write_exception_does_not_poison_cache` asserts that a raise inside the `with _with_network(db, write=True)` block leaves `_network_cache[db][1]` pointing at the **pre-write** Network. The write transaction must mutate a *fresh* Network, and only on successful `__exit__` (after save) may the cache be replaced. A lock is what prevents a reader from grabbing the in-flight, partially-mutated Network while the writer's `__exit__` is still deciding whether to commit.
- **Cascade-final-state invariant.** The `reasons/pubsub.py` module docstring says events are emitted "after save" and "only the final stable state is visible." That guarantee is a *serialization* guarantee: readers must never observe a mid-cascade `Network` (where, e.g., `dependents` disagrees with `justifications`). `Network._rebuild_dependents` in `reasons/network.py` establishes that index as a derived structure; if a reader sees a partially-rebuilt network, `verify_dependents` will report extras/missing. The lock is the thing that keeps the cache and the mid-write network disjoint.
- **`clear_network_cache(db_path)` during an in-flight write.** `clear_network_cache` pops keys; a concurrent writer's commit step must not resurrect a key that was just cleared (or, more simply, the two must be ordered).

## What this means for "a single lock"

A single lock around `_network_cache` is a defensible choice **because the invariant is "a reader never sees a Network that has been mutated by a writer."** That invariant is cheap to enforce with one mutex if the critical section is short: readers take a snapshot (the tuple `(mtime, Network)` is immutable once published — writers replace the tuple wholesale rather than mutating it in place), and writers hold the lock only during the load-then-swap in `__exit__`. The expensive part — applying the cascade — happens on a private Network outside the lock.

The same shape applies to `_subscribers`: hold the lock only to build the snapshot list, release, then dispatch. That's why one lock per dict is enough even for concurrent readers and writers.

## What is missing from the observations

To confirm this and cite line numbers, you need:

- `reasons/api.py` in full — specifically `_network_cache`, `_with_network`, `clear_network_cache`, and any `threading.Lock`/`RLock`.
- Confirmation that the grep patterns actually matched (the `find_module_level_dicts` → 0 result against the obviously-present `_subscribers` suggests the extraction itself is unreliable).
- The push sites for `publish` (`_with_network.__exit__`) to verify that the pubsub snapshot is taken before the cache is swapped, not after.

## Topics to Explore

- [file] `reasons/api.py` — Owner of `_network_cache` and `_with_network`; the probable home of the actual lock and the place where "load → swap → publish" is sequenced.
- [function] `reasons/pubsub.py:publish` — Takes a snapshot of `_subscribers` before delivery; the model for lock-scope discipline (lock over registry access, not over callbacks).
- [function] `reasons/network.py:_rebuild_dependents` — The `dependents` reverse index is the derived structure whose consistency a writer lock must hide from readers until save completes.
- [general] `thread-safety-audit` — The provided grep patterns returned zero for both `Lock(` and `with … lock`, which contradicts the question; re-run with `re.MULTILINE` and an annotation-tolerant pattern to find the actual site.
- [general] `mtime-based-cache-invalidation` — `test_external_modification_invalidates_cache` shows the cache is keyed on `os.stat` mtime; explore whether a lock is needed around the stat-then-load sequence or whether the tuple swap is already atomic enough.

## Beliefs

- `no-threading-lock-in-observations` — The `find_threading_locks` and `find_lock_usage` patterns returned zero matches across the observed files, so no lock site is visible in the evidence.
- `module-level-dict-detection-is-a-false-negative` — `find_module_level_dicts` returned zero despite `_subscribers: dict[str | None, list[Subscriber]] = {}` being present in `reasons/pubsub.py`, indicating the anchor/annotation handling in the pattern failed.
- `subscribers-dict-is-module-level` — `reasons/pubsub.py` defines `_subscribers: dict[str | None, list[Subscriber]] = {}` at module scope with no lock, mutation, or synchronization primitive around it.
- `publish-snapshots-registry-before-dispatch` — `publish` copies subscriber lists via `list(...)` before iterating, which is what makes it safe for callbacks to re-enter `subscribe`/`unsubscribe`.
- `write-failure-preserves-cached-network` — `test_write_exception_does_not_poison_cache` asserts that a raise inside `_with_network(db, write=True)` leaves `_network_cache[db][1]` pointing at the pre-write Network, requiring the write to mutate a fresh network and swap only on successful `__exit__`.
