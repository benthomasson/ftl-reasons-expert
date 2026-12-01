---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Understand close-without-commit behavior in psycopg v3, which is what currently makes "simulation" work for owned connections but fails silently for borrowed `autocommit=True` connections.

# Close-without-commit behavior in psycopg v3 and the "simulation" illusion

## What the code shows

### 1. Owned vs. borrowed connections in `PgApi`

`PgApi.__init__` (`reasons/pg.py`, around lines 103–113) forks on the *type* of `conninfo`:

```python
if isinstance(conninfo, str):
    self.conn = psycopg.connect(conninfo, autocommit=False)   # line 107
    self._owns_conn = True
else:
    self.conn = conninfo
    self._owns_conn = False
```

- **Owned** (`conninfo` is a string): `PgApi` opens the connection itself with `autocommit=False` and records ownership. This is the only place `autocommit` appears in the repo (confirmed by `find_autocommit_usage`: exactly one match, line 107).
- **Borrowed** (`conninfo` is a `psycopg.Connection`): the caller hands over a live connection and `PgApi` takes whatever mode that connection is in. **No `autocommit` setting is forced or checked here** — if the caller passes an `autocommit=True` connection, `PgApi` happily uses it.

### 2. `close()` and `__exit__` manage teardown asymmetrically

```python
def close(self):
    if self._owns_conn:
        self.conn.close()          # borrowed connections are NOT closed

def __exit__(self, exc_type, *exc):
    if exc_type is not None:
        self.conn.rollback()       # rollback only on exception
    self.close()
```

Two facts follow:

- `close()` is a **no-op for borrowed connections**. `PgApi` never closes or rolls back a connection it does not own.
- On a *clean* `with` exit (no exception), `__exit__` calls **only** `close()` — there is no `commit()` and no `rollback()`. For an owned `autocommit=False` connection with uncommitted pending work, closing is what discards that work (see psycopg behavior below).

### 3. `what_if_retract` / `what_if_assert` use explicit rollback

The "simulation" section starts at `reasons/pg.py:437` and `what_if_retract` (≈ line 439) follows this shape:

```python
try:
    with self.conn.cursor() as cur:
        ...
        cur.execute("UPDATE rms_nodes SET truth_value = 'OUT' ...")
        went_out, went_in = self._propagate(cur, node_id)
        ...
        retracted, restored = self._collect_what_if_results(cur, changed, before, node_id)
finally:
    self.conn.rollback()           # discard the simulated mutations
```

The mutation executes, results are read back inside the transaction, then `rollback()` is issued to throw the mutation away. `what_if_assert` mirrors this (truncated in the observation, but the shown prefix confirms the same `try/finally` structure).

## psycopg v3 semantics that make this work — or not

**`autocommit=False` (owned path):**
- Every `execute` runs inside an open transaction; nothing is durable until `commit()`.
- `conn.rollback()` discards the pending transaction → the "simulation" mutation disappears. ✔
- `conn.close()` with a still-open transaction is the **"close-without-commit"** behavior: psycopg closes the session and any uncommitted transaction is rolled back (server-side on disconnect / psycopg issuing rollback). So even if a code path never calls `rollback()` explicitly — e.g. a clean `__exit__` after mutating but not committing — the owned connection's teardown discards the changes. This is the safety net that makes the illusion hold even when the explicit rollback is bypassed.

**`autocommit=True` (borrowed path):**
- Each `execute` commits immediately. There is no open transaction and no "pending work" for `rollback()` to discard — `rollback()` becomes effectively a **no-op**. The `finally: self.conn.rollback()` in the what-if method runs, returns success, and the caller sees a normal result dict — but the mutations are already durable.
- `close()` can't save it either: `_owns_conn` is `False`, so `close()` doesn't touch the connection at all. And even if it did, close-without-commit rolls back a *pending transaction* — with `autocommit=True` there is none.

So the failure mode is:
1. A caller (most plausibly the MCP server/tool plumbing that references simulation at `reasons/mcp_server.py:183`) holds a session connection opened with `autocommit=True` and passes it to `PgApi`.
2. `PgApi` borrows it, `_owns_conn=False`.
3. `what_if_*` runs the mutation, propagates, collects results, then calls `rollback()` — which does nothing.
4. Borrowed connection is never closed by `PgApi`, so no close-time rollback happens.
5. The "simulation" returns plausible results while having actually applied the change. **Silent data corruption disguised as a dry run.**

In short: the *only* reason simulation is currently "safe" for owned connections is that two independent mechanisms both discard uncommitted work — the explicit `self.conn.rollback()` in `finally`, and psycopg's close-without-commit on the owned `autocommit=False` connection. Both mechanisms depend on there being an uncommitted transaction to roll back. `autocommit=True` destroys that precondition, and borrowed connections destroy the close-time fallback.

## What's missing / uncertain from the observations

- There is **no `autocommit=True` construction anywhere in the repo** (the pattern search returns one match, line 107, which is `autocommit=False`). The failing scenario therefore depends on an *external* caller — presumably the MCP server or a CLI session — that opens a shared connection with `autocommit=True` and lends it to `PgApi`. That caller is not shown.
- `what_if_assert` is truncated; only its opening lines are visible. It appears to follow the same pattern but should be verified.
- `_collect_what_if_results`, `_propagate`, and `_compute_truth` are not in the returned slice, so we can't see whether they do anything unusual with transactions (e.g., nested `SAVEPOINT`, implicit commits).
- The MCP server wiring (`reasons/mcp_server.py` around line 183) that exposes simulation is not shown; whether it constructs a fresh `PgApi(str)` or borrows a session connection is the crux of the bug.

## Topics to Explore

- [file] `reasons/pg.py` — Confirm every transaction boundary; check whether any method besides `what_if_*` can leave uncommitted work that only close-without-commit would discard.
- [function] `reasons/pg.py:PgApi.what_if_assert` — Read the full method (truncated here) to confirm the `try/finally: rollback()` pattern and its early-return paths.
- [function] `reasons/pg.py:PgApi._collect_what_if_results` — Understand what is read from the cursor before the rollback, and whether it assumes anything about transaction state.
- [function] `reasons/pg.py:PgApi._propagate` — Verify all mutation paths during simulation stay inside the same transaction (no internal `commit()`).
- [general] `mcp-session-connection-lifecycle` — How the MCP server acquires/passes its connection (and whether `autocommit=True` is set), which is where the borrowed-connection failure originates.

## Beliefs

- `pgapi-forces-autocommit-false-only-on-owned-connections` — `PgApi.__init__` calls `psycopg.connect(conninfo, autocommit=False)` only when `conninfo` is a string; borrowed connections keep the caller's mode untouched.
- `pgapi-close-skips-borrowed-connections` — `PgApi.close()` calls `self.conn.close()` only when `_owns_conn` is `True`; borrowed connections are left open.
- `pgapi-exit-rolls-back-only-on-exception` — `__exit__` issues `rollback()` solely when `exc_type is not None`, then always calls `close()`.
- `what-if-simulation-depends-on-rollback-of-pending-transaction` — `what_if_retract`/`what_if_assert` discard their mutations via `self.conn.rollback()` in a `finally` block, which requires an open uncommitted transaction.
- `autocommit-true-causes-simulated-mutations-to-persist` — Under `autocommit=True`, `rollback()` has no pending transaction to discard and the borrowed connection is never closed, so what-if mutations become durable.
- `close-without-commit-rolls-back-owned-open-transactions` — For owned `autocommit=False` connections, `close()` without a preceding `commit()` discards uncommitted work (the psycopg close-without-commit behavior).
