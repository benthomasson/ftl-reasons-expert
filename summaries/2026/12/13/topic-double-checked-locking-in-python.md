---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Explore why GIL does not make check-then-act atomic and when `functools.cache` is an acceptable substitute.

## Why the GIL does not make check-then-act atomic

The GIL is a CPython implementation detail that prevents two Python threads from executing Python bytecode at the same instant. It does **not** turn a sequence of statements into a critical section. A thread can be preempted between bytecodes, and blocking I/O such as SQLite or file access can release the GIL so another thread runs. Individual `dict` operations are safe in CPython, but a policy like “look up, decide, then load and store” is not atomic.

This codebase has a concrete check-then-act pattern in `reasons/api.py`:

- `_network_cache` is a plain module-level dict at `reasons/api.py:33`.
- `_with_network` reads the cache at `reasons/api.py:130` with `_network_cache.get(db_path)`.
- It checks mtime and write mode at `reasons/api.py:131`.
- It reuses the cached network at `reasons/api.py:132`.
- It later writes back at `reasons/api.py:164` with `_network_cache[db_path] = (mtime, self.network)`.
- `clear_network_cache` can `clear()` or `pop()` the same dict at `reasons/api.py:179-181`.

A valid interleaving under the GIL is:

1. Thread A calls `_network_cache.get(db_path)` and gets a miss.
2. Thread B also calls `_network_cache.get(db_path)` and gets a miss.
3. Both load the network from SQLite.
4. Both assign `_network_cache[db_path] = ...`.

That produces duplicate loads and potentially different `Network` objects. In the single-threaded tests, `test_cached_read_skips_storage` asserts two reads return the same object (`net1 is net2`), but the shown cache code alone does not guarantee that under concurrency. Similarly, a read can race with `clear_network_cache`: Thread A observes a miss, Thread B clears the cache, then Thread A writes its result back and “resurrects” a cleared entry.

The observations do not show any lock around `_network_cache`. The only explicit lock found is `_cost_lock = threading.Lock()` in `reasons/llm.py:57`. There is also another manual check-then-act cache in `reasons/cluster.py`: `self._cache = {}` at line 41, `if key not in self._cache` at line 59, and `self._cache[key] = ...` at line 68. If a `ClusterCache` instance is shared across threads, the same reasoning applies.

The “atomic” mentions elsewhere in the observations are not protections for this cache:

- `reasons/storage.py:4` describes SQLite ACID transactions. That protects database work, not the in-memory `_network_cache`.
- `reasons/build_wiki.py:394` describes atomic manifest replacement.
- `reasons/api.py:6445` describes applying a proposal atomically after re-validation.

None of those make the `_with_network` get/check/set sequence atomic.

What would actually make the cache safe is explicit synchronization: a `threading.Lock`/`RLock` around the cache read-modify-write sequence, ideally a per-database lock so slow SQLite loads do not serialize all databases. `dict.setdefault` can help for a simple “insert if absent” case, but it does not by itself prevent duplicate expensive loads or handle mtime validation and write-mode bypass. Cross-process file modification also needs more than a Python lock; the mtime check is itself a check-then-act against the filesystem. The observations do not include the full `_with_network` body or call-site locking, so inspecting `reasons/api.py` around lines 110–170 would confirm whether any hidden synchronization exists.

## When `functools.cache` is an acceptable substitute

`functools.cache` is memoization, not mutual exclusion. It is implemented like `lru_cache(maxsize=None)`. In CPython its internal cache bookkeeping is thread-safe, but the wrapped function can still be called more than once if multiple threads miss before the first result is cached. That means `functools.cache` is acceptable when:

- The wrapped function is pure or effectively idempotent.
- Duplicate concurrent computation is harmless.
- Arguments are hashable and fully capture the relevant state.
- Cached values are immutable or never mutated by callers.
- Invalidation is unnecessary, or the cache key includes a version/mtime token.
- Unbounded cache growth is acceptable.

It is **not** a substitute for a lock when the code requires “exactly once” execution, side-effect ordering, write coordination, or protection of mutable shared state.

The search found zero current uses of `functools.cache`, `@cache`, or `lru_cache`, so there is no existing usage to validate. As a drop-in replacement for `_network_cache`, `functools.cache` is a poor fit because the tests encode richer semantics:

- `test_external_modification_invalidates_cache` requires mtime-based invalidation.
- `test_write_loads_fresh` requires `write=True` to bypass/refresh the cached read result.
- `test_write_exception_does_not_poison_cache` requires exception safety around write contexts.
- `test_clear_cache_specific_path` requires clearing one database path without clearing all entries.
- `test_what_if_retract_does_not_corrupt_cache` and `test_what_if_assert_does_not_corrupt_cache` rely on copying before mutation; `reasons/api.py:541` and `reasons/api.py:608` explicitly say they work on a copy to avoid corrupting the cached network.

A memoized helper keyed by `(db_path, mtime, write)` could be acceptable for a pure “load this immutable snapshot” function if duplicate loads are safe, but it still would not make write/mutation coordination atomic. For the current `_with_network` cache, `functools.cache` is not an acceptable substitute for proper locking and cache lifecycle management.

## Topics to Explore

- [file] `reasons/api.py` — Inspect `_with_network` around lines 110–170 and `clear_network_cache` around lines 172–181 to confirm the full cache lifecycle and whether any callers serialize access.
- [function] `reasons/api.py:_with_network` — Determine exactly when write contexts mutate shared `Network` objects versus copies, and where cache updates happen after successful writes.
- [function] `reasons/api.py:clear_network_cache` — Understand per-path invalidation and how it can race with in-flight reads or writes.
- [file] `tests/test_network_cache.py` — The tests define expected behavior for mtime invalidation, write bypass, exception safety, per-path clearing, and copy semantics.
- [general] `functools-cache-thread-safety` — Compare `lru_cache`/`cache` duplicate-computation behavior with explicit single-flight locking patterns.

## Beliefs

- `network-cache-is-module-level-dict` — `_network_cache` is a module-level `dict[str, tuple[float, Network]]` in `reasons/api.py:33`.
- `_with_network-has-check-then-act` — `_with_network` reads `_network_cache` at `reasons/api.py:130` and writes it at `reasons/api.py:164` without a shown lock around that sequence.
- `network-cache-lacks-explicit-lock` — The gathered lock matches show only `_cost_lock = threading.Lock()` in `reasons/llm.py:57`; no explicit lock is associated with `_network_cache`.
- `functools-cache-not-used` — The codebase search found zero matches for `functools.cache`, `@cache`, or `lru_cache`.
- `network-cache-tests-require-mtime-invalidation` — `tests/test_network_cache.py:test_external_modification_invalidates_cache` asserts that external database modification changes the cached mtime and bypasses the old entry.
- `network-cache-tests-require-write-bypass` — `tests/test_network_cache.py:test_write_loads_fresh` asserts that a read context and a write context for the same database do not return the same network object.
