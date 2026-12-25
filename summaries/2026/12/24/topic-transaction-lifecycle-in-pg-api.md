---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Investigate how read methods on `PgApi` omit `commit()` and who rolls back / closes the transaction at end of a request.

# Who Rolls Back? What the Evidence Actually Shows

## TL;DR

**This observation set cannot answer the question — and the reason why is itself the most important finding.** Every read and grep in the evidence landed on backwards-compatibility shims under `reasons_lib/`, while the real code lives under `reasons/`. We know `PgApi` sits at `reasons/pg.py:98`, but not a single line of its body was read. The greps intended to find `commit()`/`rollback()` sites all returned zero matches — a result fully explained by them having run against the 3-line shim files. No conclusion about transaction lifecycle is possible until `reasons/pg.py` and `reasons/api.py` are read directly.

## 1. The package moved: `reasons_lib` → `reasons`

Both legacy modules are pure re-export stubs:

- **`reasons_lib/pg.py`** — 3 lines: `"""Backwards-compatibility shim — use ``from reasons.pg`` instead."""` plus `from reasons.pg import *  # noqa: F401,F403`
- **`reasons_lib/api.py`** — 3 lines: same pattern, re-exporting `from reasons.api import *`

Neither file contains any logic — no connection handling, no commit, no routes. The symbol search confirms where the real class lives: `class PgApi:` at **`reasons/pg.py:98`**, the only definition in the codebase (`count: 1`).

## 2. Why every grep returned zero matches

- `grep_commit_rollback_sites` — pattern `commit|rollback|autocommit` → **0 matches**
- `grep_transaction_usage` — pattern `transaction` → **0 matches**
- `grep_api_request_lifecycle` — pattern `Depends|middleware|yield|lifespan|finally` → **0 matches**
- `grep_pg_transaction_tests` — pattern `commit|rollback|close` → **0 matches**

Crucially, **none of these observations records which files were searched.** Two readings:

1. **Scoped to the shims (most likely).** The two file reads targeted `reasons_lib/pg.py` and `reasons_lib/api.py`, so the greps almost certainly did too — and none of those patterns can match a docstring plus a star-import. Zero matches are guaranteed and carry zero information about the real code.
2. **Genuinely repo-wide (unlikely).** That would mean no `commit`, `rollback`, `Depends`, `yield`, or `finally` exists anywhere — which contradicts the question's own premise that *read* methods omit `commit()` (implying *write* methods have it somewhere).

Either way, the action is identical: **re-run every search against `reasons/pg.py` and `reasons/api.py`.**

## 3. What the answer will look like — three mechanisms to check

We haven't seen the code, but the pattern the question describes (reads skip `commit()`, someone else cleans up) has standard implementations. `commit()` is a *write* concern — it persists changes since the last commit — so read methods omit it by design. The open question is **who ends the transaction per request**:

1. **FastAPI dependency teardown (most common).** `reasons/api.py` likely has a provider shaped like:

   ```python
   def get_pg_api() -> Iterator[PgApi]:
       api = PgApi(...)      # opens connection / begins transaction
       try:
           yield api
       finally:
           api.close()       # rollback + close; runs even on exceptions
   ```

   FastAPI runs the `finally` after the response completes. Read methods only issue `SELECT`s; the teardown's close discards the (write-empty) transaction.

2. **Connection-pool release.** If `PgApi` borrows from a pool, `putconn()`/`release()` (psycopg/psycopg2/asyncpg) rolls back any in-transaction connection before returning it to the pool. The pool is the "who," and read methods never touch transaction state.

3. **Autocommit.** If the connection is opened with `autocommit=True`, each statement is its own transaction; there is no per-request transaction, and "end-of-request cleanup" reduces to returning/closing the connection.

(A fourth variant — per-method `with conn:` context managers, which commit on exit in psycopg — would also explain the omission, but it's method-scoped, not request-scoped, so it wouldn't match the question's "end of a request" framing.)

The invariant that makes all of these safe: **closing or pool-releasing a PostgreSQL connection with an open transaction rolls it back** — pool release logic does it explicitly, otherwise the server does it on disconnect. For a read-only transaction, rollback loses nothing: the rows were already fetched. So read methods can omit `commit()` safely *provided* some per-request owner closes or resets the connection. Identifying that owner is the real question, and it can only be settled by reading `reasons/api.py` and `PgApi`'s constructor.

Two review flags to raise once the real code is read: (a) if reads and writes share one request-scoped transaction, the teardown must be exception-safe (`finally` / dependency teardown) or connections leak on error paths; (b) if nothing rolls back explicitly, idle-in-transaction connections hold snapshots and locks longer than necessary.

## 4. What's missing

- **The body of `reasons/pg.py` from line 98 onward.** We don't even know the read methods' names, whether write methods call `self.<conn>.commit()`, how the connection is acquired (constructor arg, lazy `connect()`, pool checkout), or whether `PgApi` exposes `close()`/`dispose()`.
- **`reasons/api.py` in full.** The dependency providers, middleware, or route-level `try/finally` that owns end-of-request cleanup.
- **The connection factory and `autocommit` setting** — this distinguishes hypothesis 3 from 1–2.
- **The grep scopes.** The observations omit them, which is why the zero-match results are uninterpretable.
- **Tests.** `grep_pg_transaction_tests` found nothing for `commit|rollback|close` — either the transaction lifecycle is untested (a genuine review finding) or, consistent with everything above, the test search also hit the shim path.

## Topics to Explore

- [file] `reasons/pg.py` — The real home of `PgApi` (line 98); reading its read/write methods, connection field, and any `close()`/`commit()` helpers is the single highest-value next step.
- [file] `reasons/api.py` — The module behind the `reasons_lib/api.py` shim; the request lifecycle that opens and tears down the connection (a `Depends(...)` provider with `yield`, middleware, or route-level `try/finally`) almost certainly lives here.
- [function] `reasons/pg.py:PgApi` — The constructor and instance state will show whether `PgApi` owns its connection or receives one per request, which determines who is responsible for rollback and close.
- [general] `transaction-ownership` — Which of the three cleanup owners this service uses: FastAPI dependency teardown, connection-pool release semantics (`putconn`/`release` roll back in-transaction connections), or driver-level autocommit.
- [general] `reasons-lib-shim-migration` — The `reasons_lib` → `reasons` package migration: which other modules are 3-line shims, and how to keep search tooling from landing on stubs instead of real code.

## Beliefs

- `pgapi-has-single-definition-in-reasons-pg` — The codebase contains exactly one `PgApi` definition, at `reasons/pg.py:98`; `reasons_lib/pg.py` defines no classes and only re-exports via `from reasons.pg import *`.
- `reasons-lib-contains-re-export-shims` — Both `reasons_lib/pg.py` and `reasons_lib/api.py` are 3-line files whose entire content is a "Backwards-compatibility shim" docstring plus a star-import from `reasons.pg` / `reasons.api`.
- `grep-observations-omit-search-scope` — The four grep results record pattern and empty match lists but no target file or scope, so their zero matches cannot be attributed to `reasons/pg.py` or `reasons/api.py`.
- `evidence-excludes-pgapi-method-bodies` — No line from inside `PgApi` (methods, connection fields, commit calls) appears in the gathered evidence; whether its read methods call `commit()` is unverified in either direction.
- `connection-close-causes-rollback` — Closing or pool-releasing a PostgreSQL connection with an open transaction causes that transaction to roll back, so a read-only request is safe without `commit()` as long as some per-request owner closes or resets the connection.
