---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Whether any PG operation retries serialization failures or connection drops today; the search returned 0 matches, so this likely needs a manual read of `reasons/pg.py`.

**Short answer:** Based on the supplied observations, **no PostgreSQL operation retries serialization failures or connection drops today**. The PG code uses single-shot transactions with explicit `commit()` calls and no visible retry/reconnect loop. Exceptions propagate to the caller.

### Evidence

- In `reasons/pg.py` (returned slice: lines 1–600), `PgApi.__init__` creates one connection with:
  - `psycopg.connect(conninfo, autocommit=False)`
  - no retry loop, no reconnect wrapper, no connection pool logic.
- `PgApi.__exit__` only handles exceptions by calling `self.conn.rollback()` and then `self.close()`:
  - it does **not** retry the failed operation or reconnect.
- Mutating methods such as:
  - `PgApi.add_node`
  - `PgApi.add_justification`
  - `PgApi.retract_node`
  - `PgApi.assert_node`
  - `PgApi.challenge`
  
  all execute SQL inside a cursor block and then call `self.conn.commit()` once. There is no `try/except psycopg.errors.SerializationFailure`, no `DeadlockDetected` handling, no `OperationalError`/`InterfaceError` handling, and no retry loop around `commit()`.
- `what_if_retract` and `what_if_assert` use `try/finally` with `self.conn.rollback()`, but that is simulation rollback, **not retry**.
- The repo-wide grep for retry-related patterns found **no matches in `reasons/pg.py`**. The matches were elsewhere:
  - `reasons/ask.py:255` — `sqlite3.OperationalError`
  - `reasons/api.py:2876` — `sqlite3.OperationalError`
  - `reasons/api.py:3654` — `sqlite3.OperationalError`
  - `tests/test_search_sources.py:104` — SQLite exception test
  - `tests/test_ask_mcp.py:204` — `RuntimeError("connection lost")`, unrelated to PG retry
- `tests/test_pg.py` and `tests/test_pg_dispatch.py` exercise PG methods and dispatch, but the provided test slices do not show retry tests or failure-injection tests for serialization/connection drops.

### Caveat

`reasons/pg.py` has 3,738 lines, but only lines 1–600 were returned. The supplied grep strongly suggests there is no PG retry behavior, but to be absolutely certain for the entire file, the remaining `reasons/pg.py:601–3738` should still be read, especially for any wrapper/helper that might not use the searched terms.

## Topics to Explore

- [file] `reasons/pg.py` — Finish reading lines 601–3738 to confirm no custom retry/reconnect helper exists outside the returned slice.
- [function] `reasons/pg.py:PgApi.__init__` — Single connection creation and ownership semantics; this is where reconnect/pooling behavior would likely start.
- [function] `reasons/pg.py:PgApi.add_node` — Representative mutation path showing one `commit()` with no retry around serialization or connection exceptions.
- [general] `pg-retry-policy` — Decide what should be retried: serialization failures require retrying the whole transaction, while connection drops require reconnect plus transaction replay.
- [function] `reasons/api.py:_pg_dispatch` — Higher-level PG dispatch boundary; it constructs `PgApi` via context manager in tests, but no automatic operation retry is shown.

## Beliefs

- `pg-operations-use-autocommit-false` — `PgApi.__init__` connects with `autocommit=False`, so each mutating method must explicitly call `commit()`.
- `pg-mutations-commit-once-without-retry` — Observed PG mutations such as `add_node`, `add_justification`, `retract_node`, `assert_node`, and `challenge` call `self.conn.commit()` once and contain no retry loop.
- `pg-exception-path-rolls-back-no-reconnect` — `PgApi.__exit__` rolls back on exceptions and closes owned connections, but does not reconnect or retry.
- `pg-what-if-rollback-is-not-retry` — `what_if_retract` and `what_if_assert` use rollback for simulation isolation, not for retrying failed transactions.
- `pg-retry-grep-has-no-pg-matches` — The supplied retry/backoff/failure grep found no matches in `reasons/pg.py`; matches were SQLite-related or an MCP connection-lost test.
