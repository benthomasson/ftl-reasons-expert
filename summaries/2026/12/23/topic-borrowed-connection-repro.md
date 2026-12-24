---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Reproduce borrowing one `psycopg` connection across two `PgApi` instances to observe the open-transaction failure mode.

# Reproducing the Shared‑Connection Failure Mode Across Two `PgApi` Instances

## What the failure mode is

A `psycopg` connection maps 1:1 to a PostgreSQL session, and a session can have **at most one open transaction**. `PgApi` (defined at `reasons/pg.py:98`) assumes it *exclusively owns* its connection — the `pg_api` fixture in `tests/conftest.py:48–70` freely calls `api.conn.rollback()`, `api.conn.cursor()`, and `api.conn.commit()` on it as if no one else could be touching that session.

If you "borrow" one connection across two `PgApi` instances, the two instances interleave statements on a single server-side transaction, and you get one of these observable failures:

1. **`psycopg.errors.InFailedSqlTransaction` (SQLSTATE 25P02)** — "current transaction is aborted, commands ignored until end of transaction block." Any statement that errors on the shared connection aborts the *shared* transaction; every subsequent command from *either* instance fails until someone calls `rollback()`.
2. **`psycopg.errors.ActiveSqlTransaction` (SQLSTATE 25001)** — "there is already a transaction in progress." One instance tries to begin its transaction while the other's is open.
3. The **silent variants** — instance B's `commit()` publishes instance A's half-finished work; A's `rollback()` discards B's writes. No exception, just corrupted semantics. The loud errors are only the visible tip.

Notably, the codebase has **zero** references to this: the grep for `borrow|open transaction|ActiveSqlTransaction|InFailedSqlTransaction|already in progress` returned 0 matches. So this mode is neither handled nor documented anywhere — it must be constructed by hand.

## Why the codebase never hits it

Two design choices keep production and tests away from this mode:

- **`_pg_dispatch` opens a fresh `PgApi` per command.** The mocked dispatch tests (`tests/test_pg_dispatch.py:20–27`, `test_dispatch_calls_pgapi_method`) stub `MockPgApi.return_value.__enter__`/`__exit__`, proving `reasons/api.py:_pg_dispatch` uses `PgApi` as a context manager per invocation — one connection per command, never shared.
- **The fixture opens one instance per test** (`tests/conftest.py:58`) with a unique UUID `domain_id`, so tests never overlap on a connection either. The fixture's cleanup even anticipates the poisoned-session state: the comment at `tests/conftest.py:63` — *"rollback any failed transaction first"* — followed by `api.conn.rollback()` at line 64 is precisely the mitigation for `InFailedSqlTransaction`.

## The reproduction recipe

Prerequisite: `DATABASE_URL` must point at a scratch database (all PG tests gate on it via `skip_no_pg`, `tests/conftest.py:44–45`).

```python
import os, uuid
import psycopg                      # v3
from reasons.pg import PgApi        # same object the shim reasons_lib/pg.py re-exports

conninfo = os.environ["DATABASE_URL"]

# Two instances, two disjoint domains — no logical data overlap,
# so any failure you see is purely transactional.
a = PgApi(conninfo, str(uuid.uuid4())); a.init_db()
b = PgApi(conninfo, str(uuid.uuid4())); b.init_db()

native_b = b.conn          # keep for teardown; `conn` is public (conftest.py:64 proves it)

# ---- The borrow: one psycopg connection, two PgApi instances ----
b.conn = a.conn

# Variant A (realistic): poison the shared session via a failing operation.
try:
    a.add_node("x", "Bad", sl="ghost")   # phantom antecedent -> KeyError
                                          # (see TestRefIntegrity in tests/test_pg.py)
except KeyError:
    pass

b.get_status()
# -> psycopg.errors.InFailedSqlTransaction:
#    "current transaction is aborted, commands ignored until end of transaction block"

# Recovery is per-connection, not per-instance:
a.conn.rollback()      # same object as b.conn — now b works again
b.get_status()

# Variant B (deterministic): two owners fighting over BEGIN.
a.conn.execute("BEGIN")            # owner 1 opens a transaction
b.conn.execute("BEGIN")            # -> psycopg.errors.ActiveSqlTransaction

# Teardown — mirror the conftest.py:63–70 discipline:
b.conn = native_b
a.conn.rollback()
a.close(); b.close()
```

The key demonstration points: `b` did nothing wrong yet fails; and the recovery (`rollback()`) must be issued on the connection, not through either instance's API — the instances have lost their independence.

## What the observations don't tell us

Three gaps matter for the repro, and you should verify them in `reasons/pg.py`:

1. **The `PgApi.__init__` signature is unknown** — only the `class PgApi:` line (`reasons/pg.py:98`) was captured. If the constructor accepts an injected connection, "borrowing" is a constructor argument; otherwise use the `conn` attribute swap shown above (guaranteed to work because the fixture manipulates `api.conn` directly).
2. **Autocommit mode and commit discipline are unknown.** If `PgApi` opens its connection with `autocommit=True` and commits per statement, Variant A won't fire and you must rely on Variant B. Whether `add_node` leaves a transaction open determines which face of the failure you observe first.
3. **The `PgApi(` construction-site search returned 0 matches even though `tests/conftest.py:58` contains `PgApi(conninfo, domain_id)`** — the search tooling demonstrably missed occurrences, so its "0 matches" results should be treated as incomplete. There may be other construction sites (e.g., inside `reasons/api.py:_pg_dispatch`, whose body was never read).

## Topics to Explore

- [file] `reasons/pg.py` — The real `PgApi` implementation starting at line 98: constructor signature, connection opening, autocommit setting, commit/rollback points, and `__enter__`/`__exit__` — all of which determine which error variant the reproduction fires.
- [function] `reasons/api.py:_pg_dispatch` — The per-command context-manager pattern (inferred from `tests/test_pg_dispatch.py:20–27`) that keeps production dispatch paths from ever sharing a connection.
- [file] `tests/conftest.py` — The `pg_api` fixture (lines 48–70) whose rollback-first cleanup is itself a working mitigation of the aborted-transaction state.
- [general] `psycopg3-transaction-model` — psycopg 3's connection/transaction semantics: implicit transactions with autocommit off, `conn.transaction()` blocks, and SQLSTATEs 25001 (`ActiveSqlTransaction`) vs 25P02 (`InFailedSqlTransaction`).
- [file] `tests/test_pg_dispatch.py` — The mocked dispatch tests that pin down `PgApi`'s context-manager contract without touching a real database.

## Beliefs

- `pgapi-exposes-conn-attribute` — A `PgApi` instance exposes its live psycopg connection as the public attribute `conn` (manipulated directly in `tests/conftest.py:64–69`), which makes connection borrowing possible via a simple attribute swap.
- `shared-conn-causes-infailedsqltransaction` — Once any statement on a borrowed connection fails, every subsequent command on any `PgApi` sharing that connection raises `psycopg.errors.InFailedSqlTransaction` until `conn.rollback()` is called.
- `pg-dispatch-prevents-connection-sharing` — `reasons/api.py:_pg_dispatch` enters a fresh `PgApi` context manager per command, so production dispatch paths never share one psycopg connection across instances.
- `conftest-rollback-guards-cleanup` — The `pg_api` fixture calls `api.conn.rollback()` before its `DELETE` cleanup (`tests/conftest.py:63–64`) specifically to clear an aborted transaction left by a failing test, mirroring the recovery step of the shared-connection failure mode.
- `borrow-failure-mode-undocumented` — The codebase contains zero references to `borrow`, `ActiveSqlTransaction`, `InFailedSqlTransaction`, or "already in progress", so the open-transaction failure mode is neither documented nor handled anywhere and must be reproduced manually.
