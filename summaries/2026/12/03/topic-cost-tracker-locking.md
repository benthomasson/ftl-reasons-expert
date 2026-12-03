---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Explore whether future changes should use `threading.RLock` or keep strict non-reentrant lock discipline.

# Recommendation

**Keep `threading.Lock` and strict non-reentrant lock discipline for future changes unless a concrete reentrant call path is proven and cannot be refactored.**

The current codebase has no `RLock` usage and only one observed threading lock: `_cost_lock = threading.Lock()` in `reasons/llm.py:57`. That lock is acquired only through `with _cost_lock:` blocks at `reasons/llm.py:71`, `:83`, `:89`, `:105`, and `:323`, with no observed `.acquire()` or `.release()` calls. This is exactly the kind of simple, exception-safe, non-reentrant lock discipline that should normally be preserved.

## What the observations show

- There are **zero `RLock` matches** in the gathered search results.
- There is **one `threading.Lock` match**: `reasons/llm.py:57`.
- All five observed `_cost_lock` usages are context-managed: `with _cost_lock:`.
- There are **no explicit lock acquire/release calls** in the gathered results.
- `reasons/storage.py` does not appear to use a threading lock; it uses SQLite transaction context such as `with self.conn:` in `Storage.save`, and creates its connection with `sqlite3.connect(str(self.db_path))`.
- `reasons_lib/storage.py` is only a wildcard re-export of `reasons.storage`.
- `tests/test_storage.py` covers round-trip persistence but not concurrency or lock contention.

## Why prefer non-reentrant `threading.Lock`

A non-reentrant lock makes accidental nested acquisition fail loudly: if the same thread enters `with _cost_lock:` while already holding `_cost_lock`, it deadlocks. That sounds bad, but it is often useful because it exposes a design problem: a locked function is calling another locked function.

Using `RLock` would let the same thread re-enter the lock. That may be convenient, but it can hide:

- accidental recursive lock acquisition,
- overly broad critical sections,
- locked code calling back into public locked APIs,
- code holding the lock while doing more work than necessary.

`RLock` also does not solve cross-thread deadlocks, lock ordering problems, or SQLite connection thread-affinity issues. In particular, `Storage` creates a SQLite connection with `sqlite3.connect(...)`; Python’s `sqlite3` module has thread-affinity behavior by default, so adding an `RLock` around `Storage` would not automatically make that connection safe to share across threads.

## When `RLock` might be justified

`RLock` becomes defensible only when there is a concrete reentrant call path that is difficult to refactor, for example:

1. A public method acquires `_cost_lock` and then calls another public method that also acquires `_cost_lock`.
2. A callback invoked while holding `_cost_lock` can call back into the same locked API.
3. A naturally recursive algorithm needs to hold the same lock across recursive helper calls.

Even then, the preferred fix is usually to split the code into:

- a public method that acquires the lock once, and
- private unlocked helpers that assume the lock is already held.

For example, future cost-related code should prefer `_record_cost_unlocked(...)` helpers over changing `_cost_lock` to an `RLock`.

## Practical guidance for future changes

- Keep `_cost_lock` as `threading.Lock` unless a real nested acquisition is discovered.
- Do not call another function that uses `with _cost_lock:` from inside one of the existing `with _cost_lock:` blocks at `reasons/llm.py:71`, `:83`, `:89`, `:105`, or `:323`.
- If a future change needs to compose locked operations, extract an unlocked private helper.
- Do not use `RLock` as a workaround for a deadlock without first reproducing and understanding the reentrant path.
- Treat `Storage` separately: it has no observed threading lock, and any concurrency change must account for SQLite transaction semantics and connection thread ownership.

## Missing information

The observations are enough to establish the current lock mechanics, but not enough to prove that every current call path is non-reentrant. To make a final decision, we would need:

- the full bodies of the functions containing `with _cost_lock:` in `reasons/llm.py`,
- the call graph from those locked sections to other locked functions,
- tests or documentation describing whether `reasons/llm.py` is expected to be used from multiple threads,
- any existing concurrency expectations around `Storage`.

## Topics to Explore

- [file] `reasons/llm.py` — Inspect the full bodies around `_cost_lock` at lines 57, 71, 83, 89, 105, and 323 to see whether any locked block calls another locked function.
- [general] `llm-cost-lock-reentrancy` — Build the call graph from each `with _cost_lock:` block; this is the missing evidence for deciding whether `RLock` is ever necessary.
- [function] `reasons/storage.py:Storage.save` — Review how `with self.conn:` transaction scope behaves under concurrent callers and whether `Storage` is intended to be shared across threads.
- [file] `tests/test_storage.py` — Existing tests cover persistence round trips but not concurrency; add or inspect tests if `Storage` will be shared across threads.
- [general] `sqlite-connection-thread-affinity` — Check whether `Storage`’s `sqlite3.connect(...)` connection is ever used outside its creating thread, because an `RLock` would not fix SQLite thread-affinity errors.

## Beliefs

- `single-observed-threading-lock-is-non-reentrant` — The gathered search results show one `threading.Lock` declaration, `_cost_lock` at `reasons/llm.py:57`, and zero `RLock` matches.
- `cost-lock-uses-context-manager-only` — All observed `_cost_lock` acquisitions use `with _cost_lock:` at `reasons/llm.py:71`, `:83`, `:89`, `:105`, and `:323`, with no explicit `.acquire()` or `.release()` matches.
- `storage-does-not-use-threading-lock` — `reasons/storage.py` uses SQLite transaction context such as `with self.conn:` in `Storage.save` but has no observed `threading.Lock` or `RLock` usage.
- `reasons-lib-storage-reexports-reasons-storage` — `reasons_lib/storage.py` is a three-line wildcard re-export from `reasons.storage`.
- `storage-tests-do-not-cover-concurrency` — `tests/test_storage.py` tests save/load round trips and state preservation, not thread safety or lock contention.
