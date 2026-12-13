---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Important for understanding why `hash_sources` commits globally and why zero-result calls may leave a read transaction open.

## Explanation

The observations are enough to establish the **transaction model**, but not enough to prove the exact `hash_sources` implementation without reading its body. The key reason `hash_sources` appears to “commit globally” is that the PostgreSQL backend uses a single non-autocommit connection and explicit commits.

### 1. `hash_sources` has two layers

- `reasons/api.py:2922` defines the public `hash_sources(...)` API.
- If a PostgreSQL connection is supplied, `reasons/api.py:2933` dispatches through `_pg_dispatch(...)`.
- Otherwise, `reasons/api.py:2936` imports and uses `reasons.check_stale.hash_sources` as `_hash`.
- The CLI command `cmd_hash_sources` in `reasons/cli.py:1112` calls `api.hash_sources(force=args.force, **_backend_kwargs(args))` at `reasons/cli.py:1113`.

So the transaction behavior depends on which backend is active. For the PostgreSQL path, the relevant implementation is `reasons/pg.py:798`.

### 2. Why a PostgreSQL `hash_sources` commit is “global”

`reasons/pg.py:107` opens the connection with:

```python
self.conn = psycopg.connect(conninfo, autocommit=False)
```

That means the backend is not in autocommit mode. SQL statements run inside a transaction on the shared `self.conn` connection until an explicit `commit()` or `rollback()` is issued.

`reasons/pg.py` contains many explicit transaction-ending calls, for example:

- `self.conn.commit()` at `reasons/pg.py:162`, `282`, `349`, `385`, `398`, `433`
- `self.conn.rollback()` at `reasons/pg.py:123`, `474`, `519`

Because these calls are on the connection object, a `commit()` inside `hash_sources` is **connection-wide**, not scoped to only the hash operation. There is no observed savepoint or nested transaction helper. So if `hash_sources` calls `self.conn.commit()` at the end of its work, that commit finalizes any pending work on that connection, including any outer read transaction that happened to be open.

That is the “global commit” behavior: it commits the shared PostgreSQL connection, not just a local `hash_sources` unit of work.

### 3. Why zero-result calls may leave a read transaction open

With `autocommit=False`, even a read query such as a `SELECT` starts a transaction. That transaction remains open until `commit()` or `rollback()` is called.

The observations include general zero-result handling patterns, e.g. `reasons/ask.py:257` has `if not rows:`, but they do **not** show the body of `reasons/pg.py:798` `hash_sources` or `reasons/api.py:2922` `hash_sources`. So we cannot confirm the exact early-return line.

However, the failure mode is clear:

1. `reasons/pg.py:107` disables autocommit.
2. `hash_sources` likely performs a read/query to find sources or existing hashes.
3. If zero rows are found, the implementation may return a zero-result dict early, e.g. something like `{"hashed": [], "count": 0}`.
4. If that early return happens before `commit()` or `rollback()`, the read transaction remains open on `self.conn`.

The dispatch tests around `tests/test_pg_dispatch.py:369-374` mock:

```python
mock_pg.hash_sources.return_value = {"hashed": [], "count": 0}
```

and verify the dispatch call, but they do not verify whether a transaction was committed or rolled back. So the test suite shown here does not prove the transaction state after a zero-result call.

### What is missing

The exact code inside:

- `reasons/api.py:2922` `hash_sources`
- `reasons/api.py:2933` `_pg_dispatch`
- `reasons/pg.py:798` `hash_sources`

would confirm where the commit or early return happens. The observations identify the relevant symbols and transaction infrastructure, but not the body of the `reasons/pg.py:798` implementation.

## Topics to Explore

- [function] `reasons/pg.py:hash_sources` — Inspect the exact commit and zero-result early-return paths at `reasons/pg.py:798`.
- [function] `reasons/api.py:_pg_dispatch` — Understand how `pg_conninfo` and `domain_id` map to backend calls and whether connection lifetime is per call or shared.
- [file] `reasons/pg.py` — Review the full transaction lifecycle: `autocommit=False` at line 107, rollback sites, commit sites, and whether savepoints or context managers exist.
- [file] `tests/test_pg_dispatch.py` — See how `hash_sources` zero-result dispatch is tested and whether transaction state is asserted anywhere.
- [general] `psycopg-transaction-lifecycle` — Confirm how psycopg behaves when a `SELECT` runs under `autocommit=False` and no commit/rollback follows.

## Beliefs

- `pg-backend-disables-autocommit` — `reasons/pg.py:107` connects with `autocommit=False`, so statements require explicit `commit()` or `rollback()` to close the transaction.
- `api-hash-sources-dispatches-to-pg` — `reasons/api.py:2933` dispatches `hash_sources` through `_pg_dispatch` when a PostgreSQL connection is supplied.
- `pg-has-explicit-commit-and-rollback-sites` — `reasons/pg.py` contains explicit `commit()` calls at lines such as 162, 282, 349, 385, 398, and 433, plus `rollback()` calls at lines such as 123, 474, and 519.
- `hash-sources-pg-body-is-not-fully-observed` — The observation list identifies `reasons/pg.py:798` `hash_sources`, but does not include its body, so exact commit/early-return ordering is not directly verified.
- `zero-result-dispatch-tests-do-not-assert-transaction-state` — `tests/test_pg_dispatch.py:369-374` mocks a zero-result `hash_sources` call and checks dispatch arguments, not whether a transaction was committed or rolled back.
