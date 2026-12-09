---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Understand psycopg v3 rollback, close, and autocommit behavior.

# Understanding psycopg v3 rollback, close, and autocommit in this codebase

## The connection is created in non-autocommit mode

`PgApi.__init__` in `reasons/pg.py` (~line 105–110) creates the connection like this:

```python
self.conn = psycopg.connect(conninfo, autocommit=False)
self._owns_conn = True
```

Two important facts about psycopg v3:

1. **`autocommit=False` is the default**, but here it's written explicitly to make the intent clear. With `autocommit=False`, a transaction is **implicitly opened on the first `cursor.execute()`** and stays open until you call `commit()` or `rollback()`.
2. If you pass an already-built connection object instead of a `conninfo` string (the `else` branch), `_owns_conn` becomes `False`, and the API does **not** manage its lifecycle.

## Each public method is its own transaction (explicit commit)

In `add_node`, `add_justification`, `retract_node`, and `init_db` you see the pattern:

```python
with self.conn.cursor() as cur:
    ...
    cur.execute(...)
    ...
self.conn.commit()
```

The key subtlety: **`with self.conn.cursor()` is *not* a transaction context manager.** It only manages the cursor (closing it on exit). psycopg v3's transaction context manager is `with self.conn:` — and that is **not** used here. So the transaction boundary is enforced solely by the trailing `self.conn.commit()` call.

This means:

- If the method succeeds, the transaction commits once at the end (e.g., `reasons/pg.py` line ~430 for `add_node`, line ~460 for `add_justification`, line ~520 for `retract_node`).
- If an exception is raised **inside** the cursor block — for example `_validate_refs` raising `KeyError("ghost")` on a phantom antecedent, as tested in `tests/test_pg.py` (`test_add_node_phantom_antecedent`) — the exception propagates *without* `commit()` and *without* an explicit `rollback()` at the call site. The transaction stays open, in an "aborted" state if the server already rejected a statement.

This is exactly why the test fixture in `tests/conftest.py` (line 63–64) has:

```python
# Clean up test data (rollback any failed transaction first)
api.conn.rollback()
```

Without that rollback, the next operation on the same connection would hit `InFailedSqlTransaction`. With `autocommit=False`, a failed statement doesn't auto-clear; you must `rollback()`.

## Context manager: rollback on exception, close afterward

`PgApi` implements `__enter__` / `__exit__` (`reasons/pg.py` ~line 118–123):

```python
def __exit__(self, exc_type, *exc):
    if exc_type is not None:
        self.conn.rollback()
    self.close()
```

Two behaviors to internalize:

1. **On success (`exc_type is None`) there is no `commit()`.** All commits are expected to have happened inside the individual method calls. If some future method forgets to commit, the context manager will *not* save it — the pending transaction is dropped when the connection closes.
2. **On exception, rollback is unconditional.** Note this happens even if `self._owns_conn` is `False`. So if a caller passes in a *borrowed* connection (say, from a pool or a higher-level transaction), an exception inside the `with PgApi(conn, ...)` block will roll back the caller's transaction, even though `close()` itself is a no-op in that case.

## `close()` and connection ownership

```python
def close(self):
    if self._owns_conn:
        self.conn.close()
```

- When created from a conninfo string (`_owns_conn=True`), `close()` really closes the socket.
- When created from a passed-in connection (`_owns_conn=False`), `close()` is a no-op — the caller is responsible for close and for committing/rolling back.
- In psycopg v3, `Connection.close()` on a connection with an in-progress transaction causes the server to roll that transaction back when the socket drops. So `close()` acts as a **de facto** rollback — but nothing explicit is issued, and this is best treated as a safety net, not the intended contract. The explicit rollback at `__exit__` and at lines 474/519 is what the codebase relies on.

Because `close()` never commits, any pending-but-uncommitted work (from methods that hit an exception before their `commit()`) is silently discarded when the connection is finally closed.

## The explicit rollback sites

`grep` shows three rollbacks in `reasons/pg.py`:

- **Line 123** — the `__exit__` handler described above.
- **Lines 474 and 519** — *not visible* in the 400-line excerpt. These are likely inside `retract_node` or `assert_node` / a transaction that must be restarted, or a defensive try/except around a server-side error such as a serialization failure under concurrent writers. The observations don't show this code, so we can't describe their exact purpose — only that they exist and indicate the module consciously re-issues rollbacks in certain control-flow paths beyond `__exit__`.

## Net behavioral summary

| Scenario | Behavior |
|---|---|
| Normal method success (`add_node`, `retract_node`, …) | Single implicit transaction; committed once at end of method |
| Exception inside a method before `commit()` (e.g., `KeyError` on phantom ref) | Transaction stays open, may be in "aborted" state; caller must `rollback()` |
| Exception escapes a `with PgApi(...)` block | `__exit__` calls `rollback()`, then `close()` |
| Normal exit of `with PgApi(...)` | `__exit__` only calls `close()`; relies on per-method `commit()` |
| `close()` on a self-created conn | Closes socket; server rolls back any open transaction |
| `close()` on a passed-in conn | No-op; caller owns lifecycle |
| `with PgApi(conn, ...)` where `conn` is external and an exception occurs | `rollback()` still fires against the caller's connection |

## What's missing from the observations

- The actual bodies of the rollbacks at `reasons/pg.py:474` and `:519`, and what exception paths they guard (e.g., serialization retries, `assert_node` failure recovery).
- Whether any calling code uses `with PgApi(...)` as opposed to relying on the default close behavior in `reasons/api.py:68, 939, ...` — these are the sites that determine whether `__exit__`'s rollback ever runs in practice.
- The `pg_api` fixture definition in `tests/conftest.py` (only the `rollback()` line is shown) — whether it uses `with` or bare instantiation matters for understanding the cleanup contract.

## Topics to Explore

- [file] `reasons/pg.py` — Read the rollback sites at lines 474 and 519 to see which exception paths (server-side errors, partial writes) they guard and why they bypass the `__exit__` handler.
- [file] `tests/conftest.py` — Understand the `pg_api` fixture: does it use `with PgApi(...)`, and why does it explicitly call `rollback()` at line 64 instead of relying on `close()`?
- [function] `reasons/pg.py:PgApi.__init__` — Compare the `_owns_conn=True` vs `_owns_conn=False` code paths and decide whether the external-conn owner expects `__exit__` to roll back its transaction.
- [general] `psycopg3-transaction-context` — Compare `with conn:` (psycopg 3's transaction context manager, unused here) against the `with conn.cursor(): ... conn.commit()` pattern used in this module, and where the latter loses automatic rollback.
- [file] `reasons/api.py` — Scan for `PgApi(...)` construction sites (e.g., around lines 68, 939, 6091) to see whether the API is used via `with`, and how failures there leave the connection's transaction state.

## Beliefs

- `connection-autocommit-disabled` — `PgApi.__init__` (`reasons/pg.py:107`) creates connections with `autocommit=False`, requiring explicit `commit()` or `rollback()` for every transaction.
- `method-level-commit-required` — Each public mutation (`add_node`, `add_justification`, `retract_node`, `init_db`) is responsible for calling `self.conn.commit()` itself; `__exit__` never commits.
- `cursor-context-is-not-transaction-context` — `with self.conn.cursor()` in `reasons/pg.py` only manages cursor lifetime; it does not open or close transactions, so exceptions between `execute()` and `commit()` leave the transaction open.
- `close-requires-ownership` — `PgApi.close()` only calls `self.conn.close()` when `_owns_conn` is `True`, i.e., when the connection was created from a conninfo string rather than passed in.
- `exception-exit-rolls-back` — `PgApi.__exit__` (`reasons/pg.py:121–123`) calls `self.conn.rollback()` whenever an exception propagates, regardless of connection ownership.
- `failed-write-leaves-open-transaction` — Because there is no automatic rollback inside the `with self.conn.cursor()` block, an exception before `commit()` leaves the transaction open (and possibly aborted), which is why tests explicitly `rollback()` in `tests/conftest.py:64`.
