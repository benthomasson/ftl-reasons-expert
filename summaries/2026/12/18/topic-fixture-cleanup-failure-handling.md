---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Explore patterns for ensuring connection close runs even if rollback/delete/commit cleanup fails.

## Current close/cleanup patterns

The codebase uses three visible patterns:

### 1. Explicit `try/finally` with `conn.close()`

This is the dominant pattern for one-shot API operations:

- `reasons/api.py:67-68` closes `conn` in a `finally`.
- The same pair repeats throughout `reasons/api.py`, e.g. `938-939`, `1004-1005`, `1030-1031`, `1057-1058`, `1075-1076`, `1100-1101`, `1913-1914`, `2362-2363`, `2878-2879`, `3652-3653`, and many later blocks such as `6090-6091` through `6694-6695`.
- `reasons/ask.py:247-248` does `finally: conn.close()`.
- `reasons/embeddings.py:281-282` does the same.
- `reasons/cli.py:1576-1578` closes a `bridge` in `finally`.

This pattern correctly ensures that if the body raises, close is attempted. It does **not** guarantee that close itself succeeds, and a close failure can mask the original exception unless callers suppress/log it.

### 2. `PgApi` context manager with sequential rollback then close

`reasons/pg.py` defines:

- `PgApi.__enter__` at `reasons/pg.py:118`
- `PgApi.__exit__` at `reasons/pg.py:121`
- `rollback` at `reasons/pg.py:123`
- `close` is defined immediately before `__enter__`, around `reasons/pg.py:113-116`, and only closes if `_owns_conn` is true.

The current shape is effectively:

```python
def __exit__(self, exc_type, *exc):
    if exc_type is not None:
        self.conn.rollback()
    self.close()
```

This is the key risk area for the question. If `rollback()` raises, `close()` is never reached. The cleanup is sequential rather than nested in `try/finally`.

The ownership guard in `PgApi.close` is good: it avoids closing a caller-owned connection. But it does not protect against `rollback()` failure skipping close.

### 3. Other resource context managers / close methods

- `reasons/mcp_client.py:116` defines `close`, `:123` closes the loop, and `:130-131` has `__exit__` calling `self.close()`.
- `reasons/api.py:138` and `:146` define another `__enter__`/`__exit__`, but the observed snippet does not include the `__exit__` body, so its close guarantee cannot be evaluated.
- `reasons/api.py:160` and `:212` call `self.store.close()` / `store.close()`, but the full `Storage.close` implementation is not in the observed `reasons/storage.py` slice.

### 4. Test cleanup

`tests/conftest.py:63-64` performs a rollback before test-data cleanup. That is transaction cleanup, not connection-close cleanup, so it does not address the close-guarantee question directly.

## Pattern to use for robust close

The reliable shape is to put close in a `finally` that surrounds **all** cleanup operations:

```python
def __exit__(self, exc_type, *exc):
    try:
        if exc_type is not None:
            self.conn.rollback()
    finally:
        self.close()
```

That ensures `close()` runs even if `rollback()` fails. If preserving the original exception matters, close failures should be suppressed or chained:

```python
def __exit__(self, exc_type, *exc):
    rollback_exc = None
    try:
        if exc_type is not None:
            self.conn.rollback()
    except Exception as e:
        rollback_exc = e
    finally:
        try:
            self.close()
        except Exception:
            if exc_type is None and rollback_exc is None:
                raise
    if rollback_exc is not None and exc_type is None:
        raise rollback_exc
```

Other useful patterns:

- Use `contextlib.ExitStack` when multiple resources need cleanup.
- Make `close()` idempotent, e.g. track `_closed`.
- Keep ownership checks like `_owns_conn` in `PgApi.close`.
- Consider `weakref.finalize` or `__del__` only as a last-resort safety net, not as the primary cleanup mechanism.
- For database pools, use the pool’s context manager rather than manually rolling back and closing.

## What is missing from the observations

The observations do not show:

- Full `Storage.close` implementation in `reasons/storage.py`.
- The bodies around `reasons/pg.py:474` and `reasons/pg.py:519`, where other rollbacks occur.
- Any `commit` or `delete` cleanup paths, so commit/delete-specific failure behavior cannot be verified.
- The `reasons/api.py:138-146` context manager body.

Those are the next places to inspect to determine whether the same sequential-cleanup problem exists elsewhere.

## Topics to Explore

- [function] `reasons/pg.py:PgApi.__exit__` — Check whether rollback is wrapped in `try/finally` so close runs even if rollback raises.
- [file] `reasons/api.py` — Review the many explicit `finally: conn.close()` blocks and whether any cleanup sequence can skip close.
- [function] `reasons/storage.py:Storage.close` — Confirm whether `Storage.close` is idempotent and how it handles close failures.
- [general] `cleanup-failure-injection` — Write tests that make rollback/commit/delete/close raise and assert connection close is still attempted.
- [file] `tests/conftest.py` — Understand test teardown ordering and whether fixture cleanup itself can mask close failures.

## Beliefs

- `pgapi-close-is-owned-connection-only` — `PgApi.close` closes `self.conn` only when `_owns_conn` is true.
- `pgapi-exit-rollback-failure-prevents-close` — `PgApi.__exit__` calls `rollback()` and then `close()` without a `try/finally`, so a rollback exception skips close.
- `api-finally-blocks-attempt-connection-close` — `reasons/api.py` uses repeated `finally: conn.close()` patterns, e.g. `938-939` and `1004-1005`.
- `ask-finally-closes-connection` — `reasons/ask.py:247-248` closes `conn` in a `finally` block.
- `storage-close-is-called-from-api` — `reasons/api.py:160` and `:212` call `store.close()`, but the observed storage slice does not show the close implementation.
