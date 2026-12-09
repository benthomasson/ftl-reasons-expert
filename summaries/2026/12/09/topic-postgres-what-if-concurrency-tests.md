---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: No tests currently cover locking, snapshot isolation, or caller-transaction rollback for the what-if path; a targeted test suite would catch the sequence-gap and outer-transaction-abort bugs.

## What the what-if path actually does

The what-if entry points fan out from three surfaces:

- CLI: `reasons/cli.py:415` `cmd_what_if`, dispatching at 419–437
- MCP: `reasons/mcp_server.py:176` `what_if`, dispatching at 190–197
- Python API: `reasons/api.py:512`, `:580`, `:647`

All of these ultimately hit the PostgreSQL backend through `_pg_dispatch` (`reasons/api.py:260`), which does:

```python
def _pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs):
    from .pg import PgApi
    with PgApi(pg_conninfo, domain_id) as pg:
        return getattr(pg, method_name)(**kwargs)
```

The actual simulation lives in `reasons/pg.py`:

```python
def what_if_retract(self, node_id):          # pg.py:439
    ...
    try:
        with self.conn.cursor() as cur:
            ...                              # read truth_value
            cur.execute("SELECT id, truth_value FROM rms_nodes ...")
            before = {r[0]: r[1] for r in cur.fetchall()}
            cur.execute("UPDATE rms_nodes SET truth_value = 'OUT' ...")
            went_out, went_in = self._propagate(cur, node_id)
            retracted, restored = self._collect_what_if_results(...)
    finally:
        self.conn.rollback()                  # pg.py:474
```

and `what_if_assert` is the same shape ending at `self.conn.rollback()` on `pg.py:519`. The simulation is deliberately implemented as "mutate then roll back" — no savepoint, no read-only snapshot, no advisory lock.

That implementation choice is the root of the three uncovered failure modes below.

---

## Three concerns no test currently exercises

### 1. Caller-transaction abort (the "outer-transaction-abort" bug)

`PgApi.__init__` (`reasons/pg.py:106–112`) accepts **either** a conninfo string **or** a live connection:

```python
if isinstance(conninfo, str):
    self.conn = psycopg.connect(conninfo, autocommit=False)
    self._owns_conn = True
else:
    self.conn = conninfo
    self._owns_conn = False
```

The comment at `reasons/pg.py:173` ("Caller is responsible for transaction management") documents that this path is intentional. But every what-if method ends with a **bare** `self.conn.rollback()` (`pg.py:474`, `pg.py:519`). That means:

- If a caller passes an external connection, begins a transaction, does any work (e.g., an `INSERT` or `UPDATE` on `rms_nodes`), then calls `what_if_retract(...)` as part of an outer flow, the what-if's `finally` block discards **the caller's uncommitted work**, not just the simulation.
- The early-return paths make this worse: `what_if_retract` returns `{"already_out": True}` (lines ~447–452) from *inside* the `try`, and `what_if_assert` returns `{"already_in": True}`. Even when no mutation is performed, the `finally` still runs `self.conn.rollback()`. So a read-only what-if against an already-OUT node aborts a surrounding transaction.

`PgApi.__exit__` (`pg.py:117–122`) also does `self.conn.rollback()` on exception, but the what-if path does it on the *happy* path too, so this is easy to miss in review.

`_pg_dispatch` masks this in normal CLI/MCP/API usage because it instantiates a fresh `PgApi` per call from a conninfo string (`api.py:263`), so nothing is usually pending. But the API accepts an external connection by design, so it is a real contract bug for embedders and needs a test that exercises it directly at the `PgApi` layer.

### 2. Sequence gaps (the "sequence-gap" bug)

The schema declares two `SERIAL` columns (`reasons/pg.py:42`, `reasons/pg.py:62`):

```sql
id SERIAL PRIMARY KEY,   -- rms_justifications
id SERIAL PRIMARY KEY,   -- rms_propagation_log
```

`nextval()` is non-transactional: rolling back does not decrement the sequence. The what-if path calls `_propagate` (`pg.py:470`, `pg.py:515`), which internally calls `self._log(...)` (used the same way from `_add_node_raw` at `pg.py:206`). So a what-if simulation consumes `rms_propagation_log.id` values that survive the `finally: self.conn.rollback()` — leaving permanent gaps in the log sequence and in any sequence touched during the simulated cascade.

There is no test verifying that `last_value` on `rms_propagation_log_id_seq` is unchanged after a what-if. If anything downstream (audit tooling, replay, a "next id" assumption) is sensitive to contiguous IDs, the rollback-based simulation silently breaks it.

### 3. Locking and snapshot isolation

The what-if body is a plain `UPDATE ... ` followed by `_propagate` (which itself updates rows) and `_collect_what_if_results` (which re-reads nodes). Under PostgreSQL's default **READ COMMITTED** isolation:

- The `before` snapshot (`pg.py:461–467`) is just a point-in-time `SELECT`; it is not `FOR UPDATE` and is not taken under `REPEATABLE READ`. A concurrent writer committing between the `before` read and the `_propagate` reads can produce a what-if result that reflects a blend of two snapshots.
- Conversely, the simulated `UPDATE` **acquires row locks** that persist until the `finally: self.conn.rollback()`. A slow `_propagate` on a large cascade therefore blocks real writers on the same domain for the duration of the simulation. There is no `LOCK ... NOWAIT`, no statement timeout, no advisory lock — and no test asserting lock behavior.

Neither the CLI (`cli.py:415`), MCP (`mcp_server.py:176`), nor API (`api.py:512/580/647`) path pins an isolation level or documents that the what-if result is only as consistent as the ambient transaction.

---

## Why the existing suite doesn't catch any of this

- `tests/test_propose_update.py` covers only `reasons/propose_update.py` — the LLM proposal formatter. Not one assertion touches `PgApi`, `_pg_dispatch`, or `WhatIf`.
- `tests/conftest.py:55–70` supplies a `pg_api` fixture that opens one `PgApi` per test, uses a unique `domain_id`, and deletes the domain's rows at teardown (with a defensive `api.conn.rollback()` at `conftest.py:64`). It never opens a second connection, never wraps a caller-controlled transaction, and never inspects sequences.
- `_pg_dispatch` (api.py:260) always opens a fresh connection from a conninfo string, so even exercising the what-if path through `api.what_if_*` cannot expose the outer-transaction bug — only a test that instantiates `PgApi(conn, domain_id)` with an external connection can.

A targeted suite would need three shapes of test:

1. **Outer-transaction abort** — `PgApi(conn, domain_id)` with `conn.autocommit = False`; `conn.cursor().execute("UPDATE rms_nodes ...")`, then `what_if_retract(...)`, then `conn.commit()`, then assert the pre-what-if write is visible.
2. **Sequence gap** — read `SELECT last_value FROM rms_propagation_log_id_seq`, run `what_if_retract` on a node with dependents, read `last_value` again, and assert it is unchanged (or, more leniently, that the next real insert does not skip).
3. **Locking/isolation** — two connections (`what_if` on connection A, a real `retract_node` on connection B) with A's transaction left open; assert either that B blocks (documented behavior) or that A returns results consistent with a single snapshot (requires `REPEATABLE READ` or `FOR UPDATE`).

## What the observations don't show

- `what_if_supersede`'s body is above the 500-line cutoff of `reasons/pg.py`, so we cannot confirm whether it uses the same bare-rollback pattern — but api.py:647–659 dispatches to it identically, and its upstream is the same `PgApi`.
- `_collect_what_if_results`, `_propagate`, and `_log` internals aren't shown; whether `_propagate` writes to `rms_propagation_log` during a simulation is inferred from `_log` being called in `_add_node_raw` (pg.py:206) and `_propagate` being invoked in the same cursor scope.
- The actual isolation level of the connection is not pinned anywhere in the observations; `psycopg.connect(conninfo, autocommit=False)` defaults to the server's configured isolation level (typically READ COMMITTED), which is the reason point 3 above matters.

## Topics to Explore

- [file] `reasons/pg.py` — Read `what_if_supersede` and `_collect_what_if_results` in full; confirm the `finally: self.conn.rollback()` pattern and whether the "already_in/out" early returns are inside the `try`.
- [file] `tests/conftest.py` — Extend the `pg_api` fixture with a `pg_api_with_connection` variant that passes a live psycopg connection (`PgApi(conn, domain_id)`) so caller-transaction tests are possible.
- [function] `reasons/api.py:_pg_dispatch` — Confirm that no code path reuses a caller's connection; this determines whether the outer-transaction bug is reachable through the public API or only at the `PgApi` layer.
- [general] `what-if-test-matrix` — Design the three test shapes (outer-transaction, sequence-gap, snapshot-isolation) and mark them `@skip_no_pg` so they run only when `DATABASE_URL` is set.
- [general] `serial-vs-savepoint` — Compare "mutate + bare rollback" against "savepoint rollback" (`SAVEPOINT` / `ROLLBACK TO SAVEPOINT`) or `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ` for the what-if simulation, which would fix both sequence gaps and outer-transaction aborts.

## Beliefs

- `what-if-does-unconditional-rollback` — `PgApi.what_if_retract` and `what_if_assert` execute `self.conn.rollback()` in a `finally` block on both the mutation path and the `already_out`/`already_in` early-return paths (`reasons/pg.py:474`, `reasons/pg.py:519`).
- `what-if-consumes-sequence-values` — Simulated propagation writes to `rms_propagation_log` (via `_log`) and consumes `SERIAL` values that the finally-block rollback cannot restore, leaving permanent ID gaps (`reasons/pg.py:42`, `reasons/pg.py:62`).
- `pg-dispatch-opens-fresh-connection` — `_pg_dispatch` constructs a new `PgApi` from the conninfo string on every call (`reasons/api.py:260`), so what-if invoked via CLI/MCP/API never runs inside a caller-amended transaction.
- `pg-api-accepts-external-connection` — `PgApi.__init__` accepts a live psycopg connection and marks ownership via `_owns_conn = False` (`reasons/pg.py:106–112`), making the caller-transaction contract real and observable only at the `PgApi` layer.
- `what-if-has-no-test-coverage` — No test file under `tests/` exercises `PgApi.what_if_*`; `tests/test_propose_update.py` covers only `reasons/propose_update.py`, and the `pg_api` fixture in `tests/conftest.py` opens a single connection with no concurrency or sequence assertions.
