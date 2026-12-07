---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Consider a test that catches a `KeyError`/`ValueError` and immediately calls another method on the same `PgApi`, to see whether `InFailedSqlTransaction` surfaces.

The hypothetical test is really asking: **does a caught `KeyError`/`ValueError` leave the psycopg connection in PostgreSQL’s “failed transaction” state?** For the validation errors shown in this codebase, the answer is generally **no**. `InFailedSqlTransaction` should only surface if the caught exception was preceded by an actual PostgreSQL error that aborted the transaction.

### What the observations show

- `PgApi` is defined at `reasons/pg.py:98`.
- `PgApi.__init__` connects with `autocommit=False`, so each method runs inside an explicit transaction.
- Public mutation methods such as `add_node`, `add_justification`, `retract_node`, and `assert_node` call `self.conn.commit()` only on the successful path.
- `KeyError`/`ValueError` in the shown paths are raised by Python validation after a successful SQL statement:
  - `add_node` checks for an existing node and raises `ValueError` before inserting.
  - `retract_node`, `assert_node`, and `add_justification` execute a `SELECT`; if no row is returned, they raise `KeyError`.
  - `add_justification` raises `ValueError` if no justification is specified, after the node lookup.
  - Phantom-reference tests in `tests/test_pg.py` under `TestRefIntegrity` expect `KeyError`, which is almost certainly raised by `_validate_refs` before writes.
- A `SELECT` that returns zero rows is not a PostgreSQL error, so it does **not** abort the transaction.
- There are no observed references to `InFailedSqlTransaction` (`find_failed_transaction_references` returned zero matches), so the codebase does not explicitly handle it.
- Existing tests use `pytest.raises(...)` for these errors, but they do not catch the error and then call another `PgApi` method in the same test.

### What would happen in the hypothetical test

If the test does something like:

```python
with pytest.raises(KeyError):
    pg_api.add_node("b", "Derived B", sl="ghost")

# same PgApi / same connection
pg_api.add_node("a", "Alpha")
```

then for the phantom-reference `KeyError`, the transaction should still be usable. The first call executed a successful `SELECT`/validation query and raised Python-level `KeyError`; no SQL error aborted the transaction. The second method can execute and commit normally.

The same is true for:

- duplicate-node `ValueError` in `add_node`
- missing-node `KeyError` in `retract_node` / `assert_node`
- missing-node or no-justification errors in `add_justification`

However, if the caught `KeyError`/`ValueError` was caused by a real PostgreSQL failure, or if a method performed a failing SQL statement before raising the Python exception, then the transaction would be aborted. The next `cur.execute(...)` would raise `psycopg.errors.InFailedSqlTransaction` until `self.conn.rollback()` is called.

The fixture in `tests/conftest.py` calls `api.conn.rollback()` during cleanup, which is appropriate because a failed test can leave an aborted transaction. But that rollback happens after the test, not after each caught exception.

### Important caveat

The observation only includes the first 600 lines of `reasons/pg.py` out of 3,736 lines. The implementations of `_validate_refs`, `_inherit_access_tags`, `_parse_justifications`, and many later methods are not visible. To be certain for every method, inspect whether any method can raise `KeyError`/`ValueError` **after** a failing SQL statement or after uncommitted writes. If it raises after uncommitted writes but without a SQL error, a later successful method’s `commit()` could commit those partial writes unless the test rolls back.

## Topics to Explore

- [function] `reasons/pg.py:_validate_refs` — Confirm whether phantom-reference `KeyError` comes from a successful `SELECT` or from a failed SQL statement.
- [function] `reasons/pg.py:_inherit_access_tags` — Check whether this can raise after nodes/justifications have already been inserted, leaving uncommitted writes.
- [file] `reasons/pg.py` — Search all `except`, `commit`, and `rollback` paths to see which methods clean up aborted transactions.
- [general] `psycopg-failed-transaction-behavior` — Understand when PostgreSQL aborts a transaction and how psycopg surfaces `InFailedSqlTransaction`.
- [file] `tests/conftest.py` — Review the `pg_api` fixture rollback/cleanup behavior and how it masks or exposes failed transactions.

## Beliefs

- `pgapi-uses-manual-commit` — `PgApi.__init__` opens psycopg with `autocommit=False`, and public mutation methods call `self.conn.commit()` only on success.
- `validation-keyerrors-are-python-level` — `retract_node`, `assert_node`, and `add_justification` raise `KeyError` after a successful `SELECT` returns no row, not from a SQL error.
- `duplicate-node-raises-valueerror-before-write` — `add_node` checks for an existing node and raises `ValueError` before any insert, so that path does not abort the transaction.
- `no-infailedsqltransaction-handling` — The observed codebase contains no references to `InFailedSqlTransaction`.
- `existing-tests-do-not-continue-after-keyerror` — Existing `KeyError`/`ValueError` tests use `pytest.raises` and end the test without calling another `PgApi` method.
