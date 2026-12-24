---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Compare `with conn:` (psycopg 3's transaction context manager, unused here) against the `with conn.cursor(): ... conn.commit()` pattern used in this module, and where the latter loses automatic rollback.

# `with conn:` vs. `with conn.cursor(): … conn.commit()` in `reasons/pg.py`

*(Line numbers below are 1-based approximations from the returned excerpt of `reasons/pg.py`, which covers ~lines 1–200 of 3,738.)*

## The short version

In psycopg 3, those two `with` statements manage **different resources**. `with conn:` manages the **transaction**: commit on clean exit, rollback if an exception escapes. `with conn.cursor():` manages only the **cursor**: it closes the cursor and does nothing else — it never commits or rolls back. This module uses the second pattern plus a trailing `self.conn.commit()` (visible in `init_db`, `reasons/pg.py:130–162`), which hand-rolls the *commit* half of a transaction block and silently drops the *rollback* half. The only rollback in the visible code is `PgApi.__exit__` (`reasons/pg.py:121–124`), which fires only when the whole `PgApi` object is used as a context manager and an exception escapes — a much coarser, caller-dependent safety net than psycopg's per-block rollback.

## What each context manager actually does

**`with conn:` — transaction scope (unused in this module)**
- Exit without exception → `conn.commit()`.
- Exit with an exception → `conn.rollback()`, the exception propagates, and the connection is immediately clean and reusable.
- The connection is **not** closed at block exit; only the transaction's fate is decided. Since `PgApi.__init__` connects with `autocommit=False` (`reasons/pg.py:107`), the `BEGIN` is sent implicitly before the first statement, so `with conn:` is purely a "guarantee the ending matches the outcome" construct.
- psycopg 3 also offers `conn.transaction()` for the same job, with savepoint support for nesting.

**`with self.conn.cursor() as cur:` — cursor scope only (this module's pattern)**
- `__exit__` closes the cursor. Full stop. No commit, no rollback (true in psycopg 3, and it was true in psycopg 2 as well).
- The transaction opened implicitly by the first `cur.execute(...)` remains open after the block. `self.conn.commit()` at `reasons/pg.py:162` — note it sits **outside** the cursor block — is the only thing that ends it, and only on the success path.

So the class docstring's promise — *"Each method executes as a SQL transaction"* (`reasons/pg.py:101`) — is implemented manually: implicit `BEGIN` + explicit `COMMIT`, with no `COMMIT`/`ROLLBACK` pairing for the failure path. The excerpt confirms this shape for `init_db`; `_add_node_raw`'s docstring — *"Does NOT commit … Caller is responsible for transaction management"* (`reasons/pg.py:172–173`) — tells you the same contract is pushed onto every caller in the rest of the 3,738 lines.

## Exactly where automatic rollback is lost

Take `init_db` (`reasons/pg.py:128–163`) as the template:

```python
with self.conn.cursor() as cur:   # :130  ← cursor scope only
    cur.execute(SCHEMA)           # :131
    cur.execute(INDEXES)          # :132
    ... migrations, meta inserts ...
self.conn.commit()                # :162  ← reached only if nothing raised
```

1. **SQL error mid-block.** Say an `ALTER TABLE` at `:139`/`:147` fails, or a mutator hits a duplicate PK (cf. `test_add_duplicate_raises` in `tests/test_pg.py`). PostgreSQL aborts the transaction, psycopg raises, the cursor closes, and line `:162` is never reached. No rollback runs. The connection is left in "aborted" state: every subsequent `execute` raises `psycopg.errors.InFailedSqlTransaction` until someone calls `rollback()`.

2. **Python-level error mid-block.** E.g., a `KeyError("ghost")` from reference validation (the `TestRefIntegrity` tests, `tests/test_pg.py:~59–100`). The transaction stays open and healthy, with everything the method already ran still pending. A *later* successful method's `conn.commit()` would publish that abandoned partial work. Whether `add_node` validates before or after the INSERT isn't visible in the excerpt — this hazard depends on that ordering.

3. **The only rollback is object-scoped and conditional.** `PgApi.__exit__` (`reasons/pg.py:121–124`) runs `if exc_type is not None: self.conn.rollback()` — but only when the caller wrote `with PgApi(...) as api:` **and** the exception escapes the entire block (which also closes the connection when owned, `:114–116`). Consequences:
   - Bare usage — `api = PgApi(...); api.add_node(...)` — gets **no rollback at all** when a method raises.
   - Callers that catch-and-continue (`try: api.add_node(...) except Exception: log()`) get no rollback either; `__exit__` never runs.
   - Even in the good case, rollback is all-or-nothing at session scope and paired with connection teardown, so you can't recover and keep working on the same connection — which `with conn:` would let you do.

4. **Injected connections leak the damage.** `__init__` accepts an existing connection (`reasons/pg.py:109–111`), and `close()` only closes connections the object created. An aborted transaction on an injected/shared connection outlives the `PgApi` that caused it.

With `with conn:`, all four collapse to "the block rolls back, the connection is clean, execution continues":

```python
def init_db(self, project_name: str = ""):
    from .metadata import SCHEMA_VERSION
    with self.conn:                    # commit on success, rollback on any exception
        with self.conn.cursor() as cur:  # cursor lifecycle only
            cur.execute(SCHEMA)
            ...
```

`PgApi.__exit__`'s rollback then becomes harmless belt-and-suspenders (rollback on an idle connection is effectively a no-op in psycopg 3) instead of the sole line of defense.

## Confidence and gaps in the observations

- The four regex searches (`find_with_conn_usage`, `find_explicit_commits`, `find_explicit_rollbacks`, `find_cursor_context_usage`) all reported **0 matches**, yet the excerpt visibly contains `autocommit=False` (`:107`), `self.conn.commit()` (`:162`), `self.conn.rollback()` (`:123`), and `with self.conn.cursor()` (`:130`). Those searches are broken (likely line-anchored matching or wrong scope) and should be disregarded. They happen to agree that `with conn:` is unused, but only the excerpt actually proves that — and only for the first ~200 lines.
- The public mutators (`add_node`, `retract_node`, `add_justification`, …) and `tests/conftest.py` (the `pg_api` fixture) were not read. "No method-level rollback" is *verified* for `init_db` and *inferred* for the rest. A fresh-connection-per-test fixture would mask exactly the connection-poisoning failure mode this pattern invites, and the visible tests never reuse a fixture after an expected failure.

## Topics to Explore

- [function] `reasons/pg.py:add_node` — Read the full body (beyond line 200) to see whether ref validation runs before or after `_add_node_raw`'s INSERTs, and whether any `try/except → rollback` exists; this determines whether a failed add can leave a partial write that a later method's commit publishes.
- [function] `reasons/pg.py:retract_node` — The most multi-statement mutation (cascade propagation); verify whether its node updates, nogoods, and log entries share one commit and what a mid-cascade failure leaves behind.
- [file] `tests/conftest.py` — The `pg_api` fixture: session- vs. function-scoped, fresh connection per test, and whether anything exercises post-failure reuse of the same connection.
- [repo] `rollback-sites-in-pg-module` — Re-grep the full 3,738-line `reasons/pg.py` for `.rollback(` and `except` (the provided searches returned false zeros) to confirm whether any recovery exists outside `PgApi.__exit__`.
- [general] `psycopg3-transaction-management` — psycopg 3's `with conn:` vs. `Connection.transaction()` (savepoints, `force_rollback`), implicit `BEGIN` under `autocommit=False`, and commit/rollback no-op semantics on idle connections.

## Beliefs

- `pg-connect-disables-autocommit` — `PgApi.__init__` connects with `autocommit=False` (`reasons/pg.py:107`), so every statement runs inside an implicit transaction that only an explicit `commit()`/`rollback()` ends.
- `rollback-lives-only-in-pgapi-exit` — The only rollback visible in `reasons/pg.py` is in `PgApi.__exit__` (`:121–124`), and it runs only when an exception escapes a `with PgApi(...)` block; a raising method invoked outside that block leaves the transaction open or aborted.
- `init-db-commit-outside-cursor-block` — In `init_db`, `self.conn.commit()` (`:162`) sits outside the `with self.conn.cursor()` block, so any mid-block failure skips it and strands partial DDL/migration work in the open transaction.
- `cursor-cm-lacks-transaction-semantics` — psycopg 3's `with conn.cursor():` only closes the cursor; it never commits or rolls back, so it cannot provide the per-operation rollback that `with conn:` would.
- `add-node-raw-defers-transaction-ownership` — `_add_node_raw` executes node and justification INSERTs without committing, and its docstring (`:167–173`) assigns transaction management to callers, making transaction-boundary correctness a per-call-site obligation rather than a module invariant.
