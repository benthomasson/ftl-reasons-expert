---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: The `_subscribers` registry is module-global; check whether callers rely on thread safety, cleanup, or test isolation.

## Summary

`_subscribers` is a process-wide mutable registry defined at `reasons/pubsub.py:35`:

```python
_subscribers: dict[str | None, list[Subscriber]] = {}
```

`None` is the global subscription key; other keys are `db_path` scopes. `reasons_lib/pubsub.py` simply does `from reasons.pubsub import *`, so library consumers share the same module-global dictionary.

## Thread safety

There is **no thread-safety mechanism** in `reasons/pubsub.py`: no `threading` import, no `Lock`/`RLock`, and no synchronization around registry reads or writes.

- `subscribe()` mutates via `_subscribers.setdefault(db_path, []).append(callback)` at `reasons/pubsub.py:47`.
- `unsubscribe()` reads, mutates, and conditionally pops at `reasons/pubsub.py:52-58`.
- `clear()` calls `_subscribers.clear()` at `reasons/pubsub.py:123`.
- `publish()` snapshots target lists before dispatch at `reasons/pubsub.py:79-80`:

```python
targets = list(_subscribers.get(None, []))
targets.extend(_subscribers.get(db_path, []))
```

That snapshot means a subscriber that unsubscribes itself during a callback will not affect the current dispatch. It does **not** make concurrent `subscribe`/`unsubscribe`/`clear`/`publish` safe: the copy and the registry mutation are still unsynchronized.

The observed production caller in `reasons/api.py:139` only calls:

```python
if write and pubsub.has_subscribers(db_path):
```

So the supplied observations do not show production callers of `subscribe`/`unsubscribe` relying on thread safety. Other parts of the repo use `ThreadPoolExecutor` and `threading`, e.g. `reasons/build_wiki.py`, `reasons/llm.py`, and `reasons/mcp_client.py`, but the observations do not connect those paths to pubsub. The safe conclusion is: **the pubsub registry should be treated as single-threaded unless external synchronization is added.**

## Cleanup

`clear()` at `reasons/pubsub.py:121-123` is the bulk cleanup mechanism and is explicitly documented as “Intended for test teardown.” Selective cleanup is available through `unsubscribe()`.

However, there is no automatic cleanup:

- no `atexit` hook,
- no cleanup when a database is removed,
- no weak references,
- no per-test global reset in `tests/conftest.py`.

`tests/test_pubsub.py` defines a local autouse fixture at lines 17-19:

```python
@pytest.fixture(autouse=True)
def cleanup_subscribers():
    yield
    clear()
```

That clears the registry after each test **in that module**. It is teardown-only, so the first test in the module still depends on the registry being clean when it starts. `tests/conftest.py` has no pubsub reset fixture.

## Test isolation

The pubsub tests do rely on test isolation. For example, `tests/test_pubsub.py:78-81` explicitly asserts:

```python
assert not has_subscribers()
subscribe(lambda events: None)
assert has_subscribers()
```

The local `cleanup_subscribers` fixture protects subsequent tests in `tests/test_pubsub.py`, but there is no project-wide autouse cleanup in `tests/conftest.py`. If another test module subscribes globally and does not call `clear()` or `unsubscribe()`, that subscriber can leak into later tests in the same pytest process.

DB-scoped subscribers are less likely to leak across tests because they are keyed by `db_path`, but global subscribers (`db_path=None`) affect every database.

One important caveat: the supplied `find_pubsub_callers_in_tests` result shows zero matches, but `tests/test_pubsub.py` clearly imports and calls `subscribe`, `unsubscribe`, and `clear`. That search result is unreliable. A complete caller audit is still missing, especially for production `subscribe`/`unsubscribe` call sites and the `_with_network` publish path.

## Topics to Explore

- [file] `reasons/pubsub.py` — Full registry implementation, dispatch semantics, and lack of synchronization.
- [function] `reasons/pubsub.py:publish` — Understand snapshot behavior, callback ordering, duplicate subscriptions, and exception handling.
- [file] `tests/conftest.py` — Confirm there is no global pubsub reset fixture and decide whether one is needed for cross-module isolation.
- [general] `pubsub-caller-audit` — Search the full repo for `subscribe`, `unsubscribe`, and `publish` to determine whether any multi-threaded code relies on registry safety.
- [file] `reasons_lib/pubsub.py` — Confirm the compatibility re-export shares the same module-global registry.

## Beliefs

- `_subscribers-is-module-global` — `_subscribers` is defined once at `reasons/pubsub.py:35` and shared by all imports of `reasons.pubsub` and `reasons_lib.pubsub`.
- `pubsub-registry-lacks-synchronization` — `reasons/pubsub.py` has no locks or threading primitives around `_subscribers`, so concurrent registry mutation is not thread-safe by contract.
- `publish-snapshots-subscriber-lists` — `publish` copies global and db-scoped subscriber lists with `list(...)` at `reasons/pubsub.py:79-80` before invoking callbacks.
- `clear-is-test-teardown-only` — `clear()` at `reasons/pubsub.py:121-123` is the only bulk reset and is used by the local autouse fixture in `tests/test_pubsub.py:17-19`, not by `tests/conftest.py`.
- `api-write-path-checks-has-subscribers` — `reasons/api.py:139` gates write-related pubsub behavior on `pubsub.has_subscribers(db_path)`.
