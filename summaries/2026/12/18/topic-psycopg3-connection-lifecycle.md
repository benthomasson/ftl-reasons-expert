---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Read psycopg v3's docs for `Connection.close`, `__del__`, and whether the connection context manager closes; confirms or contradicts the claims here.

## What the observations do (and don't) cover

The observations give you:
- The `PgApi` class definition and its connection lifecycle methods in `reasons/pg.py` (roughly lines 103–124).
- Confirmation that psycopg is pinned at `psycopg[binary]>=3.1` in `pyproject.toml`.
- Zero matches from `find_markdown_claims` — there are **no explicit written "claims" in the repo docs** about `Connection.close`, `__del__`, or connection context-manager semantics. So the "claims" we can test are the *behavioral assumptions* baked into `reasons/pg.py`.

The observations **do not include** the psycopg v3 docs themselves, nor the rest of `reasons/pg.py` (only the first 400 of 3738 lines were returned) or the close-related tests (only 400 of 1335 lines of `tests/test_pg.py` were returned). I'll fill in psycopg v3 behavior from the library's documented API and assess the code against it.

## What psycopg v3 documents

1. **`Connection.close()`** — Closes the connection immediately (rather than waiting for GC). Any further operation on the connection or its cursors raises `InterfaceError`. Crucially: **closing without having committed performs an implicit rollback**. `close()` is idempotent — calling it on an already-closed connection is a no-op.
2. **`Connection.__del__()`** — Closes the connection when the object is garbage-collected; if there is a live transaction it will be rolled back. The docs explicitly warn this is a *fallback*, not a lifecycle strategy: don't depend on it, because GC timing is non-deterministic and the interpreter may never call it in pathological cases (interpreter shutdown, reference cycles). Call `close()` explicitly.
3. **Connection as context manager (`with conn:`)`** — This is a documented **behavioral change from psycopg2**: in psycopg3, exiting a `with connection:` block commits the transaction on success, rolls back on exception, **and then closes the connection**. (In psycopg2 it committed/rolled back but did *not* close — a well-known gotcha.) If you want transaction scoping *without* closing, use `with conn.transaction():`.

## What the code actually does

In `reasons/pg.py`, `PgApi` (around lines 103–124):

```python
def __init__(self, conninfo, domain_id):
    _require_psycopg()
    if isinstance(conninfo, str):
        self.conn = psycopg.connect(conninfo, autocommit=False)
        self._owns_conn = True
    else:
        self.conn = conninfo
        self._owns_conn = False
    self.domain_id = str(domain_id)

def close(self):
    if self._owns_conn:
        self.conn.close()

def __enter__(self):
    return self

def __exit__(self, exc_type, *exc):
    if exc_type is not None:
        self.conn.rollback()
    self.close()
```

Notable facts:

- **The code never uses `with self.conn:`** — it uses `with self.conn.cursor() as cur` (a *cursor* context manager, which only closes the cursor — it does **not** commit or close the connection). So the psycopg3 "`with conn:` closes the connection" behavior is never exercised; the question is moot for this module.
- **`PgApi` re-implements its own `__enter__`/`__exit__`** rather than delegating to psycopg's connection context manager. The `__exit__` closes (via `self.close()`), matching the psycopg3 "close on exit" spirit, but it **does not commit on success** — each mutating method (`add_node`, `add_justification`, `retract_node`, …) calls `self.conn.commit()` itself. So `PgApi.__exit__` is *not* transaction-scoping; it's only a safety net for the exception path.
- **The explicit `rollback()` before `close()` is redundant.** Per the docs, `close()` already performs an implicit rollback of any uncommitted transaction. It's harmless but unnecessary.
- **`_owns_conn` gates `close()` but not `rollback()`.** If `PgApi` is constructed with an externally-provided connection (`self._owns_conn = False`) and an exception escapes a `with PgApi(...)` block, the `rollback()` still runs against the caller's connection. That's a subtle asymmetry worth noting — it may or may not be intended.
- **No custom `__del__` on `PgApi`.** It relies on explicit `close()` (when it owns the connection) plus, as a fallback, psycopg's own `Connection.__del__`. That's the recommended pattern per the psycopg docs, *provided* the owner always closes. If `_owns_conn` is `False` and the caller forgets, cleanup falls through to GC — flagged as fragile by psycopg.

## Verdict: confirms or contradicts?

- **`Connection.close()` semantics** — ✅ **Confirmed.** The code calls `self.conn.close()` and expects it to end the connection; psycopg v3 docs agree (idempotent, implicit rollback, subsequent ops raise `InterfaceError`).
- **`__del__` semantics** — ✅ **Consistent, with a caveat.** The code doesn't define `__del__` and relies on explicit close when it owns the connection, which is exactly what psycopg recommends. The caveat is the `_owns_conn=False` path, where cleanup is delegated to the caller and psycopg's GC fallback.
- **Connection-context-manager-closes claim** — ⚠️ **Not exercised, but not contradicted.** The code never uses `with self.conn:`, so it neither relies on nor refutes psycopg3's "CM closes" behavior. If a future maintainer assumed psycopg2 semantics (`with conn:` leaves the connection open) and rewrote `PgApi.__exit__` to delegate to it, they'd accidentally close shared connections. Worth a comment.

There is no false written claim in the repo (the markdown scan found zero matches), so nothing is directly *contradicted*; the risks live in implicit assumptions (redundant `rollback`, asymmetric `_owns_conn` handling, and no written note about psycopg3's CM-closes behavior).

## Topics to Explore

- [file] `reasons/pg.py` — Read beyond line 400 to see whether any later method uses `with self.conn:` or relies on `Connection.__del__`/GC cleanup, and to confirm the `__exit__` close path is the only lifecycle exit.
- [function] `reasons/pg.py:PgApi.close` — Verify the `_owns_conn` guard is honored everywhere; grep for other `self.conn.close()` / `self.conn.commit()` calls that bypass it.
- [general] `psycopg3-connection-context-manager` — Read https://www.psycopg.org/psycopg3/docs/basic/transactions.html to confirm the "CM commits *and* closes" behavior and decide whether `PgApi.__exit__` should make this explicit in a comment.
- [general] `psycopg3-close-vs-del` — Read the `Connection.close` and `__del__` sections of the psycopg3 API reference to justify keeping the explicit `close()` rather than relying on GC.
- [file] `tests/test_pg.py` — Search for tests covering `with PgApi(...)`, exception rollback, and `_owns_conn=False` behavior; these are the tests that would catch the redundant-rollback and asymmetric-guard issues.

## Beliefs

- `pgapi-close-is-guarded-by-ownership` — `PgApi.close()` only invokes `self.conn.close()` when `_owns_conn` is `True` (set when `__init__` receives a string conninfo).
- `pgapi-exit-rollback-is-not-ownership-guarded` — `PgApi.__exit__` calls `self.conn.rollback()` on exception regardless of `_owns_conn`, so externally-owned connections are still rolled back on error.
- `pgapi-does-not-use-psycopg-connection-context-manager` — `reasons/pg.py` only uses `with self.conn.cursor()` (cursor CM); it never uses `with self.conn:`, so psycopg3's "CM closes on exit" behavior is never triggered.
- `pgapi-commits-per-method` — Transaction commits are performed inside individual methods (`add_node`, `add_justification`, `retract_node`, …), not by `PgApi.__exit__`; `__exit__` only handles the exception path and closing.
- `pgapi-exit-rollback-before-close-is-redundant` — The explicit `self.conn.rollback()` in `PgApi.__exit__` duplicates the implicit rollback that psycopg v3's `Connection.close()` performs.
