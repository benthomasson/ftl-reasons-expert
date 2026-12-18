---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Look up PostgreSQL's `idle in transaction` state and `idle_in_transaction_session_timeout` to quantify the operational cost of a missed `close()`.

## What PostgreSQL is reporting

PostgreSQL exposes backend state in `pg_stat_activity.state`:

- `idle` — connected, no open transaction, waiting for the client.
- `idle in transaction` — a transaction is open, but the backend is waiting for the client to send the next command.
- `idle in transaction (aborted)` — the transaction hit an error and must be rolled back before it can be reused.

The important distinction for a missed `close()` is:

- If `close()` is missed after a successful `COMMIT`, the session is usually just `idle`: it still consumes a connection/backend slot, but it is not holding a transaction snapshot or transaction-scoped locks.
- If `close()` is missed after an exception or after SQL ran without a commit/rollback, the session can remain `idle in transaction` or `idle in transaction (aborted)`. That session can hold locks and an old snapshot, and it cannot be reused by the application.

`idle_in_transaction_session_timeout` is the PostgreSQL GUC that terminates a session which has been idle inside an open transaction longer than the configured duration. Its default is `0`, meaning disabled. When it fires, PostgreSQL terminates the backend, which rolls back the transaction, releases locks, and frees the connection slot.

## Where this code can create that state

In `reasons/pg.py`:

- `PgApi.__init__` opens owned connections with `autocommit=False` at `reasons/pg.py:106`. That means psycopg starts transactions explicitly and the code must commit or roll back.
- `PgApi.close()` at `reasons/pg.py:113-115` only closes the connection when `_owns_conn` is true. If a caller passes in an existing connection, `reasons/pg.py:109-110` sets `_owns_conn = False`, and `close()` is a no-op.
- `__enter__` / `__exit__` at `reasons/pg.py:117-123` provide the safe lifecycle: on exception, `__exit__` calls `rollback()` and then `close()`.
- Methods commit at the end of successful operations, e.g. `init_db()` commits at `reasons/pg.py:161`, and `add_node()` commits at `reasons/pg.py:281`.

The dangerous path is an exception before the commit. For example, `add_node()` enters a cursor at `reasons/pg.py:229`, can raise `ValueError` for a duplicate node at `reasons/pg.py:235`, and does not reach the commit at `reasons/pg.py:281`. If the caller did not use `with PgApi(...) as pg:`, and did not call `close()` in a `finally`, that open transaction can remain on the server.

The observation search for timeout configuration returned zero matches:

- `find_timeout_configuration` found no `idle_in_transaction_session_timeout`, `statement_timeout`, `lock_timeout`, or similar configuration.

So from the observed code, there is no application-side setting that bounds this state. The actual server setting still needs to be checked with `SHOW idle_in_transaction_session_timeout;`.

Also note the search inconsistency: `find_transaction_lifecycle_calls` returned zero matches even though `reasons/pg.py` visibly contains `close()`, `__enter__`, `__exit__`, `commit()`, and `autocommit=False`. Treat that search result as unreliable and rely on the read file content.

## Operational cost of a missed `close()`

The cost depends on whether the leaked session is `idle` or `idle in transaction`.

### 1. Connection/backend slot exhaustion

Every open PostgreSQL session consumes:

- one entry toward `max_connections`,
- one server backend process,
- backend memory and file descriptors.

If `N` `PgApi` instances leak, the application can eventually hit:

```text
FATAL: sorry, too many clients already
```

This is the cost even for a plain `idle` leaked connection after a successful commit. `idle_in_transaction_session_timeout` will not clean up plain `idle` sessions; PostgreSQL 14+ has `idle_session_timeout` for that separate case.

### 2. Held locks

An `idle in transaction` session can hold row locks, table locks, advisory locks, etc., acquired before it went idle. Those locks remain until the session ends or the transaction is rolled back. Other sessions can block on those locks for as long as the leak survives.

With `idle_in_transaction_session_timeout = 0`, that duration is unbounded. With a timeout such as `30s`, the maximum hold time is roughly the timeout plus PostgreSQL’s reaping interval.

### 3. Old snapshots and vacuum inhibition

An open transaction has an `xmin` / snapshot. While it is open, PostgreSQL cannot vacuum away certain dead tuples that might still be visible to that transaction. Under write/update/delete load, this can cause table and index bloat.

A rough operational bound is:

```text
retained_dead_data ≈ workload_dead_byte_rate × age_of_oldest_idle_in_transaction_snapshot
```

If the timeout is disabled, `age_of_oldest_idle_in_transaction_snapshot` is unbounded. If the timeout is `30s`, the blast radius is bounded much more tightly.

### 4. Blocked DDL and maintenance

Long-lived snapshots and locks can block:

- `ALTER TABLE`,
- `VACUUM`,
- `CREATE INDEX`,
- autovacuum cleanup,
- other DML waiting on locks.

This is often more operationally painful than the raw connection count.

## How to quantify it in the target environment

Check the setting:

```sql
SHOW idle_in_transaction_session_timeout;
```

Find offenders:

```sql
SELECT
    pid,
    state,
    xact_start,
    now() - xact_start AS transaction_age,
    query
FROM pg_stat_activity
WHERE state LIKE 'idle in transaction%'
ORDER BY xact_start;
```

Count and age them:

```sql
SELECT
    state,
    count(*) AS sessions,
    max(now() - xact_start) AS oldest_transaction
FROM pg_stat_activity
WHERE state LIKE 'idle in transaction%'
GROUP BY state;
```

Check connection pressure:

```sql
SELECT count(*), current_setting('max_connections')::int AS max_connections
FROM pg_stat_activity;
```

Then combine that with the application’s write/dead-tuple rate to estimate bloat growth while the oldest snapshot remains open.

## What the observations do not prove

The observations are not enough to conclude the full production impact:

- Only the first 300 lines of `reasons/pg.py` were returned, but the file is 3,738 lines. Other methods may have stronger rollback/exception handling.
- `tests/test_pg.py` uses the `pg_api` fixture, but the fixture implementation in `tests/conftest.py` was not provided, so we cannot tell whether tests always close or roll back connections.
- The actual PostgreSQL server configuration is unknown.
- No `pg_stat_activity`, `pg_locks`, or `pg_stat_database` snapshots were provided.
- The search results conflict with the visible code, so search-based absence of `close()` or timeout configuration should not be treated as conclusive.

## Topics to Explore

- [file] `tests/conftest.py` — Defines the `pg_api` fixture; check whether it closes, rolls back, or reuses connections across tests.
- [function] `reasons/pg.py:PgApi.__exit__` — Confirms that rollback/close only happens when the caller uses `PgApi` as a context manager.
- [function] `reasons/pg.py:PgApi.add_node` — Example of a method that can raise after starting a transaction but before the commit at `reasons/pg.py:281`.
- [general] `postgres-runtime-settings` — Check `SHOW idle_in_transaction_session_timeout`, `SHOW max_connections`, and `pg_stat_activity` in the real environment.
- [general] `connection-leak-load-test` — Measure connection exhaustion, lock waits, and snapshot age under repeated exceptions with and without `PgApi.close()`.

## Beliefs

- `PgApi-uses-autocommit-false` — `PgApi.__init__` opens owned connections with `autocommit=False` at `reasons/pg.py:106`, so commits are explicit.
- `PgApi-close-is-noop-for-external-connections` — `close()` only calls `conn.close()` when `_owns_conn` is true at `reasons/pg.py:113-115`.
- `PgApi-exceptions-before-commit-leave-transaction-unless-context-manager` — `add_node()` can raise at `reasons/pg.py:235` before its commit at `reasons/pg.py:281`, and only `__exit__` performs rollback.
- `timeout-configuration-not-found-in-code` — The provided search returned zero matches for `idle_in_transaction_session_timeout`, `statement_timeout`, and `lock_timeout`.
- `visible-pg-tests-delegate-connection-lifecycle` — The visible `tests/test_pg.py` tests call methods through the `pg_api` fixture and do not themselves call `close()`.
