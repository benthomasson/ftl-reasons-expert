---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Understand when PostgreSQL aborts a transaction and how psycopg surfaces `InFailedSqlTransaction`.

## What the Observations Show

If you only look at the observation bundle, the short answer is: **there is no evidence of transaction handling anywhere in the observed code**. All four transaction-related searches came back empty:

| Search | Pattern | Matches |
|---|---|---|
| `find_infailed_sql_transaction` | `InFailedSqlTransaction` | 0 |
| `transaction_controls_in_pg` | `rollback\|savepoint\|commit\|autocommit\|transaction\|BEGIN` | 0 |
| `usages_of_infailed_sql_transaction` | same symbol | 0 |
| `transaction_usage_across_reasons_lib` | `rollback\|savepoint\|commit\|autocommit\|transaction\(` | 0 |

The only two "pg" files visible are stub re-exports:

- `reasons_lib/pg.py` — 3 lines, contents: `from reasons.pg import *  # noqa: F401,F403`
- `reasons_lib/storage.py` — 3 lines, contents: `from reasons.storage import *  # noqa: F401,F403`

So `reasons_lib.*` is a thin compatibility shim; the real logic lives in the **un-observed** `reasons.pg` module. Anything we say about aborts is going to be general psycopg/PostgreSQL behavior + inference from the test file (`tests/test_pg.py`).

## The General Behavior (What Would Normally Happen)

To ground the discussion, here's how PostgreSQL and psycopg surface this failure mode.

**PostgreSQL side.** A connection is always inside a transaction block, even if you never wrote `BEGIN` — the first statement implicitly opens one that lives until commit/rollback (unless autocommit is on). When *any* statement inside an open transaction fails (unique-violation, FK violation, syntax error, etc.), PostgreSQL marks the block as **aborted** and transitions into a state where every subsequent statement is rejected with:

> `ERROR: current transaction is aborted, commands ignored until end of transaction block` (SQLSTATE `25P02`)

The only ways out are:

1. `ROLLBACK` — abandon the whole transaction.
2. `ROLLBACK TO SAVEPOINT <name>` — if a savepoint was taken before the failure, recover and keep going.
3. A `COMMIT` in the aborted state is silently treated as `ROLLBACK`.

**psycopg side.** psycopg maps SQLSTATE `25P02` to a dedicated exception class — `psycopg2.errors.InFailedSqlTransaction` (psycopg2 ≥ 2.8; legacy top-level `psycopg2.InFailedSqlTransaction` before) or `psycopg.errors.InFailedSqlTransaction` in psycopg3. Crucially, this is **not** the error raised by the *failing* statement — the failing statement raises its own error (e.g., `UniqueViolation`), and only the **next** `cursor.execute()` raises `InFailedSqlTransaction`. That second-order failure is what makes it easy to miss in unit tests:

```python
cur.execute("INSERT ...")     # raises UniqueViolation; txn now aborted
cur.execute("SELECT 1")       # raises InFailedSqlTransaction
```

**Common mitigations to look for in `reasons.pg`:**

- `conn.autocommit = True` — every statement is its own transaction, so a failure doesn't poison later statements.
- `try/except: conn.rollback()` around each API call.
- Per-operation `SAVEPOINT` / `ROLLBACK TO SAVEPOINT` so multiple operations can share a connection.
- A `with conn:` context manager (which rolls back on exit but gives you no in-block recovery).

## What the Test Suite Implies

The visible portion of `tests/test_pg.py` (lines 1–500) doesn't directly test transaction state, but it reveals the *expected error surface*:

- `TestAddNode.test_add_duplicate_raises` uses `pytest.raises(Exception)` — so a duplicate insert is expected to raise *something*, but the test never checks that a subsequent query on the same connection succeeds. That means it would still pass if the API left the connection in an aborted state.
- `TestRefIntegrity.test_add_node_phantom_antecedent` expects `KeyError("ghost")`, and `TestShowNode.test_show_access_denied` expects `PermissionError` — these are **domain errors**, not psycopg errors. So `reasons.pg` must contain an error-translation layer that catches psycopg exceptions and re-raises user-facing ones.
- No test in the visible slice asserts `InFailedSqlTransaction` — consistent with the 0-match grep.

So the strongest inference is: the API translates psycopg exceptions into domain exceptions, but we cannot tell from these observations whether it also **clears the aborted transaction** (rollback / savepoint / autocommit) before the next call on a pooled connection.

## What's Missing

To actually answer "when does PostgreSQL abort and how does psycopg surface it *in this codebase*," the following need to be read:

- `reasons/pg.py` — the real implementation. Its `except` blocks, connection factory, and any `conn.rollback()` calls decide whether `InFailedSqlTransaction` can leak.
- The connection setup — is `autocommit` set? Is a pool used? Where does `connect()` live?
- The error-translation layer (the `except psycopg2.errors.*` handlers that produce `KeyError` / `PermissionError`).
- `tests/test_pg.py` lines 500–1335 — the tail of the file may contain fixture teardown or transactional rollback patterns (`pg_api` fixture in `tests/conftest.py`) that hint at how state is reset.

## Topics to Explore

- [file] `reasons/pg.py` — The real implementation currently hidden behind the `reasons_lib/pg.py` re-export; contains the connection factory, error translation, and any transaction control
- [function] `tests/conftest.py:pg_api` — Fixture that wires the `pg_api` used by every test; its setup/teardown reveals whether transactions are per-test or per-call
- [file] `tests/test_pg.py` — Remaining lines 500–1335 to see if any test exercises recovery after a failed statement (`ROLLBACK TO SAVEPOINT` behavior)
- [general] `autocommit-vs-savepoint-strategy` — Determine whether `reasons.pg` uses autocommit (no poisoned state) or a savepoint-per-operation model (recovery without losing the whole block)
- [general] `psycopg-error-translation` — Trace how raw psycopg exceptions (`UniqueViolation`, FK violations, `InFailedSqlTransaction`) are converted to the `KeyError`/`PermissionError` seen in tests

## Beliefs

- `reasons-lib-is-a-reexport-shim` — `reasons_lib/pg.py` and `reasons_lib/storage.py` are each 3-line star-import stubs, confirming the real logic is in the `reasons` package
- `pg-wrapper-contains-no-transaction-control` — The `rollback|savepoint|commit|autocommit|transaction|BEGIN` search over the wrapper returned 0 matches
- `infailed-sql-transaction-is-unreferenced` — `InFailedSqlTransaction` appears 0 times across the observed codebase, so any surfacing of it is implicit (from psycopg) rather than explicit (from user code)
- `add-node-tests-expect-broad-exception-on-duplicate` — `TestAddNode.test_add_duplicate_raises` catches bare `Exception`, so the suite does not distinguish a unique-violation from an `InFailedSqlTransaction`
- `domain-errors-are-translated` — Tests expecting `KeyError` for phantom references and `PermissionError` for access denial require an error-mapping layer in the un-observed `reasons/pg.py`
