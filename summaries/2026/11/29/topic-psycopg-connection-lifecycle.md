---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Confirm psycopg v3 behavior for connection close, GC finalization, and aborted transactions after failed statements.

# psycopg v3: Connection Close, GC Finalization, and Aborted Transactions

Based solely on the code in this repo (psycopg's own source isn't in the observations), here's what the code actually depends on and where it becomes fragile.

## Connection creation and ownership

`PgApi.__init__` at `reasons/pg.py:104-113` creates connections with `autocommit=False`:

```python
self.conn = psycopg.connect(conninfo, autocommit=False)
self._owns_conn = True
```

This puts the connection into **explicit transaction mode**: the first `execute()` starts a transaction, and it stays open until `commit()` or `rollback()`. The `_owns_conn` flag distinguishes "we created it" from "we were handed an existing connection." `close()` at `reasons/pg.py:114-116` only closes owned connections; injected connections are the caller's responsibility.

## Explicit close vs. GC finalization

The `connection_lifecycle_and_transaction_terms` scan returns **zero** matches for `__del__` or `finalize`. There is no custom destructor on `PgApi`. So:

- **Explicit close** happens via `close()` (`reasons/pg.py:114-116`) and `__exit__` (`reasons/pg.py:118-124`), which call `self.conn.close()`. In psycopg v3, `close()` sends a `Terminate` to the server, so any in-flight transaction is discarded server-side (rolled back), regardless of whether it was clean or aborted.
- **GC finalization** is only a fallback. `PgApi` has no `__del__`; the underlying psycopg `Connection` closes on its own deallocation. So if a caller forgets `close()`, the connection is cleaned up only when GC collects it (deterministic in CPython by refcount, not in PyPy). The codebase never relies on this and never warns when it happens.

Notable gap: `close()` does **not** call `rollback()` before closing. This is fine because the server discards the transaction, but it means there is no client-side error if `close()` is called on an aborted connection — the failure is silent.

## Aborted-transaction semantics

PostgreSQL aborts a transaction on the first failed statement; every subsequent statement in the same transaction raises `InFailedSqlTransaction` until `ROLLBACK` (or connection close). psycopg v3 does **not** auto-rollback on statement error. The repo's behavior confirms this:

### Where the code handles it correctly

- **`what_if_retract` / `what_if_assert`** (`reasons/pg.py:440-520` region) use `try: ... finally: self.conn.rollback()`. This is deliberate — the whole method is a throwaway simulation, and the rollback is the only state cleanup.
- **`__exit__`** at `reasons/pg.py:118-124` rolls back on exception and closes. This is the only place a generic exception is guaranteed to clean up the connection — and only when `PgApi` is used as a context manager (`with PgApi(...) as api:`), not per-method.
- **The `pg_api` fixture** in `tests/conftest.py` explicitly does `api.conn.rollback()` before cleanup, with the comment *"rollback any failed transaction first."* This fixture is the strongest direct evidence in the repo that failed statements left transactions in various bad states.

### Where it's fragile

The write methods (`add_node` ~line 220, `add_justification` ~line 300, `retract_node` ~line 360, `assert_node` ~line 400) all follow the same shape:

```python
with self.conn.cursor() as cur:
    cur.execute("SELECT ...")
    if cur.fetchone():
        raise ValueError(...)         # Python error — NOT a SQL error
    ...
    self._validate_refs(cur, ...)     # may raise KeyError
    ...
self.conn.commit()
```

Three distinct outcomes matter here:

1. **Python exception** raised mid-transaction (duplicate check, `_validate_refs` KeyError, `not row` KeyError in `assert_node`/`retract_node`/`add_justification`): the transaction is **not** aborted server-side — it stays open ("idle in transaction") with only reads. Subsequent method calls continue in the same transaction. `tests/test_pg.py` tests like `test_add_node_phantom_antecedent` and `test_add_duplicate_raises` rely on the fixture's `rollback()` to close this.

2. **Real SQL error** (unique-constraint race between the `SELECT` and `INSERT` in `add_node`; any syntax error in a migration path): the transaction enters the **aborted** state. Because there is no `try/except: self.conn.rollback()` around the write block, the exception propagates, and any subsequent call on the same `PgApi.conn` raises `InFailedSqlTransaction`. The caller has no helper on `PgApi` and must reach into `api.conn.rollback()` manually.

3. **Early return without commit**: `assert_node` at `reasons/pg.py` has `if old_value == "IN": return {...}` *inside* the cursor block (`reasons/pg.py:~400-415`). This leaves the transaction open with a read. Not a correctness bug, but it holds a snapshot until the next `commit()`/`rollback()`/`close()`.

### Consequences for callers

- `PgApi` as a long-lived object is **not** self-healing: if a method raises, the caller must either wrap in `with PgApi(...) as api:` (which rolls back on `__exit__`) or explicitly call `api.conn.rollback()` before reusing the instance.
- `close()` works even after abort, but silently — no way to distinguish "clean close" from "aborted close."
- There is **no test** in the visible test set that exercises "recover from an aborted transaction and keep using the same `PgApi`" — the fixture sidesteps it with an unconditional `rollback()`.

## What the observations cannot confirm

The observations do not include:
- The installed `psycopg` version (only the pin `>=3.1` in `pyproject.toml`).
- psycopg's source/docs, so the behavior statements above describe the documented contract rather than lines of psycopg itself.
- Lines 500+ of `reasons/pg.py`, which may contain other try/except patterns (e.g., `add_nogood`, `find_culprits`) with different transaction handling.
- Whether `_validate_refs` or `_propagate` themselves catch and roll back on failure.

Those gaps matter if you want a definitive "is `PgApi` safe to reuse after any exception?" answer.

## Topics to Explore

- [function] `reasons/pg.py:_validate_refs` — Inside the write methods' open transaction; check whether it wraps its own rollback.
- [function] `reasons/pg.py:add_node` — Primary write path; confirm there is no `try/except: rollback()` around the SELECT-then-INSERT sequence.
- [file] `reasons/pg.py` — Lines 500+ for `add_nogood`, `_propagate`, and any other methods with their own transaction semantics.
- [general] `psycopg3-transaction-semantics` — psycopg v3 documentation on `close()`, `__del__`, and interaction with the server-side aborted-transaction state.
- [general] `connection-reuse-after-failure` — Consider a test that catches a `KeyError`/`ValueError` and immediately calls another method on the same `PgApi`, to see whether `InFailedSqlTransaction` surfaces.

## Beliefs

- `pgapi-owns-connection-flag` — `PgApi.close()` only closes connections where `_owns_conn` is `True`; injected connections are left open by design (`reasons/pg.py:104-116`).
- `pgapi-autocommit-false` — Every `PgApi`-created connection uses `autocommit=False`, so each method's first statement opens a transaction that must be explicitly committed or rolled back (`reasons/pg.py:107`).
- `pgapi-no-rollback-on-exception` — `add_node`, `add_justification`, `retract_node`, and `assert_node` do not roll back on exception; a raised `KeyError` or `ValueError` leaves the transaction open (idle in transaction), and a real SQL error leaves it aborted.
- `pgapi-context-manager-rolls-back` — `PgApi.__exit__` rolls back and closes on exception, but only when `PgApi` is used as a context manager (`reasons/pg.py:118-124`).
- `test-fixture-rollback-is-evidence` — The `pg_api` fixture calls `api.conn.rollback()` before cleanup specifically to recover from aborted or dangling transactions produced by failed tests (`tests/conftest.py`).
- `what-if-methods-roll-back-always` — The `what_if_retract` and `what_if_assert` methods unconditionally roll back in `finally` to discard simulated mutations (`reasons/pg.py:474`, `reasons/pg.py:519`).
