---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Read methods in `PgApi` don't commit/rollback; understand how this interacts with psycopg's autobegin when called in the same session as mutators.

# How Read Methods and Mutators Interact with psycopg Autobegin in `PgApi`

## The short version

`PgApi` opens the connection with `autocommit=False` (`reasons/pg.py:107`). Under psycopg 3, that means **every** SQL statement — including the `SELECT`s inside read methods like `show_node`, `get_status`, `list_nodes`, and `search` — implicitly begins a transaction (`BEGIN`). Because those read methods never call `commit()` or `rollback()`, they leave a read-only transaction open on the connection. If that same `PgApi` instance is then used to run a mutator, the mutator's `self.conn.commit()` at the end of its method **ends that transaction** (committing it), so the mutator "absorbs" the read's open transaction. If only reads are run, the transaction is implicitly rolled back when the connection is closed (`reasons/pg.py:130-132`) — or, in `_pg_dispatch` (`reasons/api.py:186-188`), when the `with PgApi(...)` block exits.

## Autobegin: what `autocommit=False` implies

`PgApi.__init__` (line 107) explicitly creates the connection with autocommit disabled:

```python
self.conn = psycopg.connect(conninfo, autocommit=False)
```

Under psycopg 3, `autocommit=False` triggers **autobegin**: before any statement is executed, the driver starts a transaction internally. Consequently every read method, despite only issuing `SELECT`s, is really running inside an open transaction after it returns. The `grep_transaction_terms_repo` result shows unmatched commits at only the mutator sites:

- `init_db` — line 162
- `add_node` — line 282
- `add_justification` — line 349
- `retract_node` (`old_value == "OUT"` branch) — line 385
- `retract_node` (main branch) — line 398
- `assert_node` — line 433

and rollbacks at:

- `__exit__` — line 123 (only on exception)
- `what_if_retract` — line 474 (finally)
- `what_if_assert` — line 519 (finally)

No matches appear for the read methods (they live further down the file). So the claim that reads "don't commit/rollback" is corroborated — after a read, the connection is left "idle in transaction" from Postgres's perspective.

> ⚠️ Note: the observation `grep_transaction_terms_in_pg_modules` reports `total_count: 0`, which directly contradicts the actual commits at lines 162, 282, 349, 385, 398, 433, 474, 519 shown in the previous grep. That first grep is unreliable / mis-scoped; rely on the second one plus the visible source.

## Interaction in a single session (same `PgApi` instance)

The fixture `tests/conftest.py:48-70` keeps one `PgApi` per test and yields it — this is exactly the "same session as mutators" scenario. Consider the typical test from `tests/test_pg.py`:

```python
pg_api.add_node("a", "Alpha premise")     # commit → transaction closed
pg_api.add_node("b", "Beta derived", sl="a")  # commit → transaction closed
result = pg_api.show_node("b")            # SELECT → autobegin → transaction left open
```

After `show_node` returns, the connection has an open read-only transaction. The next call in the same session has two possible outcomes:

1. **Next call is a mutator** (e.g., `add_justification` at line 349, or another `add_node` at line 282). The mutator runs its writes inside the already-open transaction and then calls `self.conn.commit()`. That commit ends the transaction that the read started. Net effect: correct, but the commit commits more than just the mutator's own writes (though the reads produced no writes, so nothing extra is persisted).
2. **Next call is also a read**. It just continues inside the same transaction. Fine semantically, but the transaction is held open longer — an "idle in transaction" state that can pin resources and block `VACUUM` if a caller keeps the connection alive between reads.
3. **No further call, and `pg.close()` is called** (line 130-132). psycopg rolls back the open transaction implicitly on `close()`, so read-only state is discarded safely.

The important consequence is that the mutators are the **de facto transaction boundary** for reads too — the read's autobegun transaction is not its own; it belongs to whichever subsequent call commits or rolls back first.

## Interaction through `_pg_dispatch` (the `api.py` façade)

`reasons/api.py:186-188`:

```python
def _pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs):
    from .pg import PgApi
    with PgApi(pg_conninfo, domain_id) as pg:
        return getattr(pg, method_name)(**kwargs)
```

Every public API call (`init_db`, `add_node`, `list_namespaces`, etc.) creates a **fresh** `PgApi`, calls one method, and exits. Because `PgApi.__exit__` only rolls back on exception and always calls `close()`:

```python
def __exit__(self, exc_type, *exc):
    if exc_type is not None:
        self.conn.rollback()
    self.close()
```

the read-only transaction from a single read-only API call is implicitly rolled back by `close()`. So the read-only-leaves-a-transaction pattern only matters when a caller **reuses** a `PgApi` instance directly — as the test fixture does, or as any long-lived session that calls `PgApi` mutations/reads back-to-back without reinstantiating.

## The `assert_node` early-return gap

Worth calling out specifically: `assert_node`'s early-return path for an already-`IN` node returns from inside the `with self.conn.cursor() as cur:` block **before** reaching the commit at line 433:

```python
if old_value == "IN":
    return {"changed": [], "went_out": [], "went_in": []}
```

This is a mutator whose already-IN path behaves like a read — the `SELECT` at the top of the method already autobegan a transaction, no commit or rollback follows, so the transaction remains open. If a caller then does something that fails with a SQL error, the connection enters `InFailedSqlTransaction` state, and only a subsequent rollback (e.g. via the fixture at `tests/conftest.py:62-63`) will recover it.

By contrast, `retract_node`'s already-`OUT` branch does an `UPDATE` of metadata and calls `commit()` at line 385, so it does close the transaction.

## What happens when a read raises

`show_node` raises `KeyError` / `PermissionError` (see `tests/test_pg.py:TestShowNode`). Those are Python-level errors after a successful `SELECT`, so the underlying Postgres transaction is not aborted — but it is also never committed or rolled back by the read method. If the caller catches the exception and keeps using the connection, the transaction is still open. If it propagates to `PgApi.__exit__`, the rollback at line 123 cleans it up. In the test fixture, the comment on `tests/conftest.py:61-62` (`# Clean up test data (rollback any failed transaction first)`) exists precisely because a failed or aborted transaction can be left behind.

## Why `what_if_*` is the deliberate exception

`what_if_retract` (line 474) and `what_if_assert` (line 519) call `self.conn.rollback()` in a `finally`. They perform real DML inside the transaction to simulate a retract/assert, then roll it all back. That same rollback also cancels any pre-existing autobegun read transaction, so these methods are self-consistent and do not leak state — but they are read-modelled methods that **do** manage the transaction, unlike the ordinary read methods.

## Summary of the contract

- **Mutators are the transaction owner**: `add_node`, `add_justification`, `retract_node`, `assert_node`, and `init_db` call `commit()`; `what_if_*` call `rollback()`. Once they run, the transaction boundary is closed.
- **Reads are passive participants**: they rely on `autocommit=False` + autobegin, and they never end the transaction themselves.
- **Fresh-instance callers are safe by accident**: `_pg_dispatch` (`reasons/api.py:186-188`) + `close()` gives an implicit rollback for read-only calls.
- **Reused-instance callers must care**: reads left open are closed by the next mutator's commit, by `what_if_*`'s rollback, or by `PgApi.close()`. If neither happens, the session stays in "idle in transaction" — and after a SQL error, in "aborted in transaction" — until a rollback occurs.
- **The biggest soft spot** is the already-IN `assert_node` early return (line ~417 area of `reasons/pg.py`), which skips the commit and thereby leaves the autobegun transaction open.

## Topics to Explore

- [file] `reasons/pg.py` — Read the full body of `show_node`, `get_status`, `list_nodes`, and `search` to verify no commit/rollback or other transaction-management calls exist there.
- [function] `reasons/pg.py:assert_node` — Confirm the already-`IN` early return happens before the commit at line 433 and decide whether that is intentional or a leak.
- [function] `reasons/pg.py:what_if_retract` — Study the `try/finally self.conn.rollback()` pattern as the one deliberately transaction-managing "read-like" method.
- [function] `reasons/api.py:_pg_dispatch` — Verify that every public API entry point goes through a fresh `PgApi` so `close()` implicitly rolls back read-only transactions.
- [general] `psycopg-autobegin` — Understand psycopg 3's `autocommit=False` autobegin semantics, which underlie the entire interaction.

## Beliefs

- `pgapi-connections-use-autocommit-false` — `PgApi.__init__` calls `psycopg.connect(conninfo, autocommit=False)` (`reasons/pg.py:107`), so psycopg autobegins a transaction before every statement.
- `pgapi-read-methods-leave-autobegun-transaction-open` — Read methods (`show_node`, `get_status`, `list_nodes`, `search`) execute `SELECT`s but issue no `commit()`/`rollback()`, so a read-only transaction stays open after they return.
- `pgapi-mutators-commit-and-clear-open-transactions` — `init_db`, `add_node`, `add_justification`, `retract_node`, and `assert_node` end with `self.conn.commit()` (`reasons/pg.py:162, 282, 349, 385, 398, 433`), which also commits any read transaction already in flight on the same session.
- `pgapi-assert-node-already-in-skips-commit` — The `assert_node` early return when `old_value == "IN"` bypasses the commit at `reasons/pg.py:433`, leaving the autobegun transaction open.
- `pgapi-what-if-methods-rollback-in-finally` — `what_if_retract` (`reasons/pg.py:474`) and `what_if_assert` (`reasons/pg.py:519`) call `self.conn.rollback()` in a `finally`, so their simulated mutations never persist and any open transaction is cleared.
- `api-dispatch-isolates-reads-via-connection-close` — `_pg_dispatch` (`reasons/api.py:186-188`) creates a new `PgApi` per call and `PgApi.close()` (`reasons/pg.py:130-132`) implicitly rolls back the read transaction, so reads invoked via `api.py` do not leak transactions across calls.
