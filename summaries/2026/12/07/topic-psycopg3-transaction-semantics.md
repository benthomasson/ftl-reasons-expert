---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: psycopg v3 documentation on `close()`, `__del__`, and interaction with the server-side aborted-transaction state.

# psycopg v3 `close()`, `__del__`, and server-side aborted transactions

## Scope and caveat

The observation bundle contains **this project's usage of psycopg** (`reasons/pg.py`, `pyproject.toml`, `tests/test_pg.py`) but **does not contain psycopg v3's own documentation or source**. Everything below about psycopg's API semantics is stated from the psycopg v3 contract; everything about the repo is anchored to line numbers in the bundle. The last section lists what the bundle can't verify.

## `Connection.close()` (psycopg v3)

- Sends a Terminate message to the server and marks the connection as closed.
- Idempotent — calling it twice is a no-op.
- **It does not commit.** If a transaction is open, terminating the session causes the server to roll back; psycopg relies on that implicit rollback rather than sending an explicit `ROLLBACK`.
- After `close()`, `conn.closed` is `True` and any further use raises `psycopg.OperationalError`.
- It's a terminal operation — you cannot reuse the connection. To recover from a bad state but keep the connection, use `rollback()`, not `close()`.

## `Connection.__del__` (psycopg v3)

- psycopg v3 installs a `__del__` on `Connection` that **best-effort** closes the connection if the user forgot.
- It is **not deterministic**: reference cycles, exceptions raised during finalization, and interpreter shutdown can delay or skip it entirely. CPython's refcount usually reclaims the connection promptly when the last reference drops, but that is an implementation detail, not a contract.
- The docs recommend explicit `close()` (or `contextlib.closing`) over relying on `__del__`.
- The practical consequence: until `__del__` runs, the server-side session remains open, and if a transaction was in flight, PostgreSQL sees an `idle in transaction` backend holding locks and snapshot.
- The connection context manager (`with psycopg.connect() as conn:`) commits/rolls back at block exit but **does not close the connection** — you still need `close()`/`closing()`.

## Server-side aborted-transaction state

- With `autocommit=False`, psycopg begins a transaction implicitly before the first statement. `Connection` stays "in transaction" until `commit()`, `rollback()`, or the session terminates.
- A failed statement puts the server-side transaction into the aborted state. Subsequent statements fail with `psycopg.errors.InFailedSqlTransaction` (SQLSTATE `25P02`) until the transaction ends.
- `rollback()` is the correct recovery: it ends the aborted transaction and leaves the connection usable.
- `close()` is also a valid recovery path — ending the session rolls back server-side — but the connection is gone afterwards.
- If you rely on `__del__` for cleanup, the aborted transaction can sit as `idle in transaction` until GC or process exit, which can trip `idle_in_transaction_session_timeout` on the server.

## How `reasons/pg.py` maps onto these rules

- **`reasons/pg.py:107`** — `psycopg.connect(conninfo, autocommit=False)`. This is psycopg v3's default, but it's explicit here, which is important: every `PgApi` method body runs inside an implicit transaction until a commit/rollback/close. The module docstrings at **lines 3 and 101** ("Each operation is a SQL transaction") confirm that the design assumes short-lived transactions per method call.
- **`reasons/pg.py:105–112` (`__init__`)** — `_owns_conn` is `True` when `PgApi` created the connection, `False` when the caller supplied one. This flag is what makes `close()` conditionally a no-op (see next).
- **`reasons/pg.py:114–116` (`close()`)** — Only calls `self.conn.close()` when `_owns_conn` is truthy. So:
  - If `PgApi` created the connection, `close()` is the point where any still-open transaction gets implicitly rolled back server-side.
  - If the caller injected a connection, `close()` does nothing — the lifecycle belongs to the caller (possibly psycopg's `__del__` at process exit).
- **`reasons/pg.py:118–121` (`__exit__`)** — The only exception path that both recovers *and* releases. It calls `rollback()` **before** `close()`, which is the right order: `close()` on an aborted connection works, but `rollback()` is what keeps the connection usable and surfaces a clean end of transaction. Two footguns to note:
  1. **Normal exit does not commit.** On success it just calls `close()`, which (per above) rolls back anything uncommitted. That is only safe because methods are expected to commit themselves — e.g. `init_db` calls `self.conn.commit()` around line 156.
  2. **`rollback()` is unguarded.** If `self.conn.rollback()` itself raises (e.g. connection already broken), the subsequent `self.close()` is skipped, so a hard failure in `rollback()` leaves the socket open.
- **`reasons/pg.py:173` (`_add_node_raw` docstring)** — "Caller is responsible for transaction management." This is the method-level analogue of the above: helpers deliberately do not commit, so if a caller uses them inside a `with PgApi(...)` block and exits normally without committing, `__exit__`'s `close()` will silently discard the work.
- **`reasons/pg.py:474` and `:519`** — Two explicit `self.conn.rollback()` calls in methods that presumably catch a failure and want to clear the aborted state before re-raising. Not visible in the read slice, but their existence means the codebase explicitly anticipates the `25P02` state.
- **No `__del__` on `PgApi`** — The repo-wide search surfaced no `__del__` in `reasons/pg.py`. Therefore, for a `PgApi` that is never `close()`d and never used as a context manager, cleanup falls through to **`psycopg.Connection.__del__`**. That is exactly the non-deterministic path described above — a leaked `idle in transaction` backend is possible between method exit and GC.
- **`pyproject.toml:16–17`** — Floor is `psycopg[binary]>=3.1`. The semantics above are stable across 3.x, but exact wording of `__del__` warnings and context-manager behavior has been refined in patches.

## What the observations do *not* establish

- The actual psycopg v3 docs text for `close()` / `__del__` (not in the repo; no vendored copy).
- The full bodies of `reasons/pg.py` — only 200 of 3,736 lines were read, so the two rollback sites (474, 519) and any other transaction handling are unverified.
- How the `pg_api` fixture in `tests/conftest.py` creates and tears down connections — i.e. whether tests rely on `PgApi.close()` at all.
- Whether any callers outside `reasons/pg.py` invoke `PgApi.close()`; the grep results show `close()` calls in `reasons/api.py` and `reasons/storage.py` but nothing tying them to `PgApi` specifically.

## Topics to Explore

- [file] `reasons/pg.py` — Read lines around 474 and 519 to see which methods recover from aborted transactions and whether every public method commits.
- [function] `reasons/pg.py:PgApi.__exit__` — Verify the rollback-before-close ordering and check whether any caller relies on `__exit__` **not** committing on success.
- [file] `tests/conftest.py` — Inspect the `pg_api` fixture's teardown; it determines whether tests exercise `close()` or fall back to GC.
- [general] `psycopg3-connection-lifecycle` — Read psycopg v3's docs for `Connection.close`, `__del__`, and whether the connection context manager closes; confirms or contradicts the claims here.
- [general] `idle-in-transaction` — Look up PostgreSQL's `idle in transaction` state and `idle_in_transaction_session_timeout` to quantify the operational cost of a missed `close()`.

## Beliefs

- `pgapi-close-only-closes-owned-connections` — `PgApi.close()` is a no-op whenever `PgApi` was constructed with a caller-supplied connection (`_owns_conn == False`).
- `pgapi-exit-rolls-back-before-close` — `PgApi.__exit__` calls `self.conn.rollback()` before `self.close()` whenever the block raised.
- `pgapi-exit-does-not-commit-on-success` — Normal exit of a `with PgApi(...)` block only calls `close()`; committing is the responsibility of each method (e.g. `init_db`) or the caller of `_add_node_raw`.
- `pgapi-has-no-__del__` — No `__del__` exists on `PgApi`, so an unclosed instance falls through to `psycopg.Connection.__del__` for cleanup.
- `pgapi-requires-explicit-commits` — `_add_node_raw` explicitly documents that it does not commit, and the module assumes caller-managed transactions.
