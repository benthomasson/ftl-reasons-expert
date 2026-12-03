---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: The observed search found no tests matching `RLock|Lock|threading|concurrent`; add contention and nested-call regression tests.

## What the observation is telling you

The note is a **test-coverage gap warning**: the search for `RLock|Lock|threading|concurrent|lock` across the test suite came back empty, yet the production code contains several real synchronization primitives. The recommendation is therefore to add two specific kinds of tests:

1. **Contention tests** — run multiple threads against the shared-lock code paths and assert no lost updates / no deadlock.
2. **Nested-call regression tests** — assert that calling a lock-acquiring function *from inside* another lock-acquiring function does not deadlock (regression against accidentally introducing re-entrant calls into a non-reentrant `threading.Lock`).

## Where the real locks live

The production code has three distinct synchronization surfaces:

**`reasons/llm.py`** — imports `threading` at line 18 and defines a single module-level lock at line 57:

```python
_cost_lock = threading.Lock()
```

This is a **plain `threading.Lock`**, i.e. **non-reentrant**. Any code path where a function that already holds `_cost_lock` calls another function that also does `with _cost_lock:` will deadlock (the caller thread blocks on itself). That is exactly what a "nested-call regression test" is meant to catch. We don't have the body of the cost/token accounting functions in the observations, so we cannot tell whether the current code is already safe by accident (e.g. only one public entry point acquires the lock) or is a deadlock waiting to happen once a helper is refactored.

**`reasons/mcp_client.py`** — imports `threading` at line 11, creates a `threading.Event()` at line 45 (`self._ready`), and spawns a `threading.Thread(...)` at line 50. This is the classic "start background thread, block until ready" pattern. It needs a test that:
- Calls `start()` from one thread and `self._ready.wait(timeout=…)` from the caller, asserting the event is set.
- Verifies the worker thread is joined / not leaked on shutdown.

**`concurrent.futures.ThreadPoolExecutor`** appears as the parallel-execution engine in four files:
- `reasons/build_wiki.py:297`
- `reasons/repair_premises.py:10`
- `reasons/review_justifications.py:152`
- `reasons/review_premises.py:171`

Those worker pools call into the same LLM/cost accounting layer that owns `_cost_lock`, so contention on that lock is exercised in real usage — but nothing in `tests/` simulates it.

## Why no existing test covers this

Reading through the visible tests:

- `tests/test_mind_service.py` — pure `@patch("reasons.mind_service.urlopen")` + `MagicMock` + `BytesIO`. No threads, no `Event`, no `Lock`. It tests HTTP semantics only.
- `tests/test_storage.py` — round-trip save/load via SQLite, all single-threaded.
- `tests/conftest.py` — only defines a `pg` marker and a `pg_api` fixture; there is no `threaded_calls` helper, no barrier, no timeout plugin hook.

The only non-docstring test that mentions concurrency is `tests/test_repair_premises.py:374`, whose line text is a **docstring**: `"""Verify parallel=2 processes batches concurrently."""`. That test asserts *batch fan-out*, not *lock contention* or *re-entrancy*. So the search's "0 matches" is defensible even though `find_lock_usage` shows that body string — the two searches must be scoped differently (which file set `find_lock_tests` targeted isn't in the observations — see the caveat below).

## The nuance worth flagging

`find_lock_usage` reports a hit at `tests/test_repair_premises.py:374` for the same alternation `RLock|Lock|threading|concurrent`, yet `find_lock_tests` (same pattern plus `|lock`) reports `total_count: 0`. Those two results are mutually inconsistent unless `find_lock_tests` was scoped to a narrower directory (e.g. only `tests/test_llm.py` and `tests/test_mcp_client.py`). The **exact scope of `find_lock_tests` is not in the observations**, so treat the "no tests" claim as "no *dedicated* lock/threading tests exist anywhere under `tests/`," which is the interpretation the recommendation relies on.

## What's missing to write these tests well

- **`reasons/llm.py` lines ~40–90** — the functions that actually acquire `_cost_lock`. Without them we can't tell whether nesting exists today, or which public API is the right entry point for a contention test.
- **`reasons/mcp_client.py` lines ~40–80** — the `start()` / `stop()` / `call()` methods around the `Thread` and `Event`, to know what a shutdown regression test must join.
- **`pyproject.toml` test extras** — currently `['pytest', 'pytest-cov', 'pyyaml']`. There is **no `pytest-timeout`**, so a deadlock regression test that actually deadlocks will hang CI until the process is killed externally. Any contention test must therefore use explicit `thread.join(timeout=…)` + `assert not thread.is_alive()` (or add `pytest-timeout`).

## Concrete test sketch (based on what's observed)

For `reasons/llm.py` contention:
```python
def test_cost_lock_no_lost_updates():
    threads = [threading.Thread(target=record_cost, args=(1,)) for _ in range(50)]
    for t in threads: t.start()
    for t in threads: t.join(timeout=2); assert not t.is_alive()
    assert total_cost() == 50
```

For `reasons/llm.py` nesting (regression against `threading.Lock` becoming re-entrant):
```python
def test_recording_cost_twice_in_same_thread_does_not_deadlock():
    t = threading.Thread(target=lambda: (record_cost(1), record_cost(1)))
    t.start(); t.join(timeout=2)
    assert not t.is_alive()
```

For `reasons/mcp_client.py:45-50` readiness:
```python
def test_start_sets_ready_event(client):
    client.start()
    assert client._ready.wait(timeout=2)
    client.stop()
    assert not client._thread.is_alive()
```

## Topics to Explore

- [function] `reasons/llm.py:_cost_lock` — Confirm every `with _cost_lock:` site is one acquisition per call path, i.e. no nesting today; this determines whether tests lock in the current contract or trigger a refactor to `RLock`.
- [function] `reasons/mcp_client.py:start` — Understand `Thread`/`Event` lifecycle and shutdown order so a join-with-timeout regression test exercises the right state transitions.
- [file] `reasons/build_wiki.py` — Inspect the `ThreadPoolExecutor` call site at line 297 to see whether workers share the module-level `_cost_lock`, which is where real production contention actually occurs.
- [general] `test-deps` — `pyproject.toml` test extras currently lack `pytest-timeout`; decide whether to add it or standardize on `join(timeout=…)` assertions before landing any deadlock regression test.
- [general] `find_lock_tests-scope` — Recover the file scope used by the `find_lock_tests` search to confirm "no tests" means whole-suite and not just a subset.

## Beliefs

- `llm-py-has-module-level-lock` — `reasons/llm.py` defines exactly one module-level `threading.Lock` named `_cost_lock` at line 57, shared by all callers.
- `llm-lock-is-not-reentrant` — `_cost_lock` is `threading.Lock` (not `RLock`), so any nested acquisition on the same thread deadlocks.
- `mcp-client-uses-thread-plus-event` — `reasons/mcp_client.py` coordinates a background worker via `threading.Thread` (line 50) and `threading.Event` (line 45).
- `parallel-execution-uses-threadpoolexecutor` — Batch parallelism in `build_wiki.py`, `repair_premises.py`, `review_justifications.py`, and `review_premises.py` is implemented via `concurrent.futures.ThreadPoolExecutor` (lines `297`, `10`, `152`, `171` respectively).
- `tests-lack-timeout-plugin` — The `test` extra in `pyproject.toml` lists `pytest`, `pytest-cov`, `pyyaml` only — no timeout plugin — so deadlock regression tests need explicit `join(timeout=…)` guards.
