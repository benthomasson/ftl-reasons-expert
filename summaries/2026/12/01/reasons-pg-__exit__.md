---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: __exit__ in reasons/pg.py

## Purpose

`PgApi.__exit__` implements the context-manager cleanup path for `PgApi`. It exists so callers can write:

```python
with PgApi(conninfo, domain_id) as api:
    ...
```

and get two guarantees:

1. If the `with` body raises, the current PostgreSQL transaction is rolled back.
2. Connections owned by `PgApi` are closed when leaving the block.

It deliberately does **not** commit on a clean exit. Most `PgApi` methods commit their own work internally; the context manager is cleanup, not a whole-block transaction manager.

## Contract

Preconditions:

- `self.conn` is a usable psycopg-compatible connection with `rollback()` and `close()`.
- `self._owns_conn` has been set by `__init__`.
- The object is being used as a context manager, normally via `with PgApi(...) as api:`.

Postconditions:

- If `exc_type is not None`:
  - `self.conn.rollback()` is called.
  - `self.close()` is called.
  - The exception is **not** suppressed.
- If `exc_type is None`:
  - No rollback is performed.
  - `self.close()` is called.
  - No commit is performed.
- `self.close()` only closes the connection when `_owns_conn` is true.
- If the connection was borrowed, it remains open, but it is still rolled back on exception.

Invariants:

- `__enter__` returns `self`.
- `_owns_conn` distinguishes connections created from a connection string from borrowed connections.
- `close()` respects `_owns_conn`; `__exit__` does not.
- The `with` block is not a single atomic transaction. API methods commit individually, so an exception only rolls back work since the last successful commit.

Assumptions not enforced by the type system:

- The caller will not already have closed `self.conn` before `__exit__` runs.
- A borrowed connection is allowed to be rolled back by `PgApi` on exception.
- A borrowed connection should not be closed by `PgApi`.
- Callers using raw `self.conn` inside the block must commit manually if they want changes persisted.
- `rollback()` and `close()` do not raise, or if they do, the caller accepts that cleanup may fail partway through.

## Parameters

### `self`

The `PgApi` instance. It must have:

- `self.conn`: the psycopg connection.
- `self._owns_conn`: boolean ownership flag set in `__init__`.

### `exc_type`

The exception class raised inside the `with` block, or `None` on clean exit.

Any non-`None` value triggers rollback. This includes `Exception` subclasses and `BaseException` subclasses such as `KeyboardInterrupt` or `SystemExit`.

### `*exc`

A catch-all for the remaining standard `__exit__` arguments: exception value and traceback. They are ignored.

This signature is compatible with the context manager protocol:

```python
def __exit__(self, exc_type, exc_val, exc_tb):
```

but written more loosely.

## Return Value

Returns `None`.

Because `None` is falsey, Python does **not** suppress the exception. If an exception occurred in the `with` body, it propagates after `rollback()` and `close()` complete.

## Algorithm

Step by step:

1. Python calls `__exit__` when leaving the `with` block.
2. If `exc_type is not None`, call `self.conn.rollback()`.
   - This discards the current uncommitted transaction.
   - Work already committed by earlier API calls is not undone.
3. Always call `self.close()`.
   - `close()` checks `_owns_conn`.
   - If `PgApi` created the connection from a connection string, it closes it.
   - If the connection was supplied externally, `close()` is a no-op.
4. Return `None`, allowing any original exception to propagate.

## Side Effects

- On exception:
  - Database transaction rollback.
  - Possible connection close if owned.
- On clean exit:
  - Possible connection close if owned.
  - No explicit commit.
- Borrowed connection behavior:
  - On exception, the borrowed connection is rolled back but not closed.
  - On clean exit, the borrowed connection is not rolled back and not closed.
- No logging, metrics, or state flag changes.
- No exception suppression.
- If `rollback()` raises, `close()` is not called because there is no `try/finally`.
- If `close()` raises, that exception may replace the original `with` body exception.

## Error Handling

`__exit__` itself does not catch or translate exceptions.

Possible failure modes:

- `self.conn.rollback()` raises.
  - `self.close()` is skipped.
  - The rollback exception propagates.
- `self.close()` raises.
  - That exception propagates.
  - It may mask the original exception from the `with` body.
- `self.conn` is already closed or broken.
  - `rollback()` or `close()` may raise depending on psycopg’s behavior.
- A non-database exception occurs, such as `ValueError`.
  - It still triggers `rollback()` because the check is only `exc_type is not None`.

There is no special handling for `KeyboardInterrupt`, `SystemExit`, or psycopg-specific errors.

## Usage Patterns

Typical owned-connection usage:

```python
with PgApi(conninfo, domain_id) as api:
    api.add_node("foo", "Foo exists")
```

If `add_node` commits successfully, that write remains committed. If an exception occurs before the method’s internal commit, `__exit__` rolls it back and closes the connection.

Borrowed-connection usage:

```python
with PgApi(existing_conn, domain_id) as api:
    api.add_node("foo", "Foo exists")
```

On clean exit, `existing_conn` remains open. On exception, `existing_conn` is rolled back but remains open.

Caller obligations:

- Do not rely on `__exit__` to commit.
- Do not treat the whole `with` block as one atomic transaction.
- If using a borrowed connection, understand that `PgApi` will roll it back on exception.
- If using raw `self.conn` operations inside the block, commit manually.

## Dependencies

- `self.conn.rollback()`: provided by psycopg v3 connection.
- `self.close()`: method on `PgApi`.
- `self._owns_conn`: set in `PgApi.__init__`.
- `psycopg` connection lifecycle semantics.

No other imports or external modules are used inside `__exit__`.

## Topics to Explore

- [file] `reasons/pg.py` — Review the full `PgApi` transaction lifecycle and where methods call `commit()`.
- [function] `reasons/pg.py:PgApi.close` — See how connection ownership controls actual closing.
- [function] `reasons/pg.py:PgApi.__enter__` — Confirm the companion context-manager behavior.
- [file] `tests/test_pg.py` — Check how `PgApi` context-manager and rollback behavior are tested.
- [general] `psycopg-transaction-semantics` — Understand psycopg v3 rollback, close, and autocommit behavior.

## Beliefs

- `exit-rolls-back-on-any-exception` — `__exit__` calls `self.conn.rollback()` whenever `exc_type` is non-`None`, regardless of exception class.
- `exit-does-not-commit-on-clean-exit` — On a successful `with` exit, `__exit__` performs no commit and only invokes `close()`.
- `exit-does-not-suppress-exceptions` — Because `__exit__` returns `None`, any exception from the `with` body propagates after cleanup.
- `exit-rolls-back-borrowed-connections` — A borrowed connection with `_owns_conn == False` is still rolled back on exception.
- `exit-close-is-ownership-gated` — `self.close()` closes the connection only when `_owns_conn` is true.
