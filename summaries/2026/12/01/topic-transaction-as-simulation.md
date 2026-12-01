---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Pattern of using uncommitted DB transactions + rollback for what-if analysis and its concurrency implications (locking, snapshot isolation, interaction with caller transactions)

## The uncommitted-transaction-and-rollback what-if pattern

### Pattern overview

In `reasons/pg.py`, PostgreSQL-backed "what-if" queries are implemented by **actually performing the mutation inside an open transaction and then unconditionally calling `rollback()`**, never `commit()`. The database's own reasoning engine (truth-value computation, cascade propagation, nogood checking) is reused as-is; the only difference between a real write and a what-if is whether `commit()` or `rollback()` is the last statement on the connection.

Every real mutation method (`add_node`, `add_justification`, `retract_node`, `assert_node`) ends with `self.conn.commit()` (e.g., `reasons/pg.py:220`, `:317`, `:333`, `:360`). The what-if methods wrap their body in `try: ... finally: self.conn.rollback()` and never commit:

- `what_if_retract` — `reasons/pg.py:439`, `rollback()` at `:474`
- `what_if_assert` — `reasons/pg.py:484`, `rollback()` at `:519`
- Shared diff collection — `_collect_what_if_results` at `reasons/pg.py:529`
- `what_if_supersede` is exposed in `reasons/api.py:647`/`:659` and `reasons/mcp_server.py:176`/`:194`

The caller-facing API (`reasons/api.py:512` → `_pg_dispatch`) and the MCP tool (`reasons/mcp_server.py:190–197`) hide the rollback from the user.

The `_pg_dispatch` helper is what decides whether the what-if runs on a fresh connection or on the caller's. That function isn't in the observations, so **it's the first thing to verify** (see *Insufficient observations* below).

### Locking implications

Because the what-if path executes a real `UPDATE rms_nodes SET truth_value = 'OUT' ...` (`reasons/pg.py:~453`) and a real `_propagate(cur, node_id)` cascade, PostgreSQL acquires **row-level locks (`FOR UPDATE`-equivalent) on the target row and every row the propagation cascade rewrites**. Those locks are held until the `finally: self.conn.rollback()` at `reasons/pg.py:474` / `:519`.

Consequences:

- **Write/write contention**: two concurrent `what_if_retract("a")` calls both want a row lock on `a`; the second blocks until the first rolls back. For a large cascade the lock window is proportional to propagation time, not to the speed of a pure read.
- **Write/real-write contention**: a real `retract_node` (which also locks `a`) can block behind an in-flight what-if (or vice-versa), and *does not release* until commit. There is no `FOR UPDATE NOWAIT`, no `SET LOCAL lock_timeout`, and **no `SAVEPOINT`** (the `find_savepoint_usage` scan is empty — `0` matches) to bound the rollback scope.
- **Deadlock potential**: if two what-if calls cascade into each other's rows (A depends on B, B depends on C, C gates A, etc.), their row updates can be acquired in different orders, and PostgreSQL will pick one as a deadlock victim. Nothing in the code retries.

The cost model is therefore: *what-if ≈ real-write in locking terms, minus durability*. If you need cheaper simulations on large cascades, this pattern is not free.

### Snapshot isolation implications

The connection is opened with `psycopg.connect(conninfo, autocommit=False)` (`reasons/pg.py:~120`), which defaults to PostgreSQL's `READ COMMITTED` isolation. That has two subtle effects on this pattern:

1. **Non-repeatable reads inside a single what-if**: `what_if_retract` does `SELECT truth_value ...` (`:443`), then `SELECT id, truth_value FROM rms_nodes WHERE domain_id = %s` to build the `before` dict (`:457`), then `UPDATE ...` and `_propagate`. Each statement sees a **fresh snapshot**. A concurrent writer that commits between the `before` snapshot and the `UPDATE` will make `_collect_what_if_results` report a diff computed against stale pre-state.
2. **No repeatable-read backing**: the simulation is not isolated from concurrent commits during the simulation itself. If `visible_to` / access-tag logic or nogood checks depend on consistent cross-row state, they can observe a torn view mid-cascade.
3. If someone runs a what-if *inside* a caller-set `REPEATABLE READ` or `SERIALIZABLE` transaction, the rollback still ends the caller's snapshot — see next section.

### Interaction with caller transactions (the sharp edge)

`PgApi.__init__` (`reasons/pg.py:105–122`) accepts either a **conninfo string** (opens its own connection, `_owns_conn=True`) or a **caller-supplied connection object** (`_owns_conn=False`). The `_add_node_raw` docstring at `reasons/pg.py:173` explicitly states *"Caller is responsible for transaction management."*

**But `what_if_retract` / `what_if_assert` violate that contract**: PostgreSQL's `conn.rollback()` rolls back the *whole transaction*, not just statements issued since the method began. Unlike most SQL dialects there is no implicit savepoint. So:

- If `PgApi` is constructed over a caller connection that is mid-transaction, `what_if_*` **discards the caller's prior work**.
- This includes the early-return path for `already_out` (`reasons/pg.py:~449`) and `already_in` (`reasons/pg.py:~494`): the `finally` still fires, so a "no-op" what-if still aborts the caller's transaction.
- If the caller is in `SERIALIZABLE` and this rollback occurs, all prior work is lost and any `Savepoint` the caller *did* set is gone (the outer transaction ends entirely; saved points cease to exist).

This is the highest-impact issue: the pattern is only safe **because `_pg_dispatch` likely creates a fresh `PgApi` per call**. The internal `PgApi` contract, however, does not enforce it — any code that hands a long-lived connection to `PgApi(...)` and then calls a what-if will silently lose its transaction.

### Side effects that escape rollback

Two things won't come back even after `ROLLBACK`:

- **Sequence consumption**: `rms_propagation_log.id` is `SERIAL` (`reasons/pg.py:SCHEMA`). `_log` writes to it, and PostgreSQL sequences are non-transactional. **If `_propagate` calls `_log` for each propagated node, log IDs will advance with every what-if** even though the rows never persist. The rollback removes the rows but cannot rewind `rms_propagation_log_id_seq`. (The `_propagate` body isn't in the observations, so verify whether it logs.)
- **WAL / xmin pressure**: a what-if runs a real write transaction, which writes WAL and bumps `pg_stat_database.xact_rollback`. High-frequency what-if polling increases WAL traffic, autovacuum debt, and can push xmin forward — bad for long-running reports against the same database.

`reasons/pubsub.py:4` states events are emitted *"after save"* (i.e., after commit), so the pubsub path is likely safe — but confirm that `_propagate` doesn't call a pub/sub `listeners()` callback before the rollback.

### Test coverage gap

`find_rollback_tests` returned **0** matches for `rollback|savepoint|isolation|transaction|what-if|dry-run` inside `tests/`. The only rollback in the test suite is `tests/conftest.py:32–33`, a cleanup helper. That means the concurrency/locking/interaction behavior described above is **not exercised by any automated test** — the risk is unverified by CI.

### Insufficient observations

The observations do not include:

- The body of `_pg_dispatch` (does it use a caller connection or a fresh one? does it `BEGIN`/`COMMIT` around it?).
- The body of `_propagate` (does it call `_log`? does it iterate `FOR UPDATE` in a stable order?).
- `what_if_supersede`'s body in `reasons/pg.py:647` (does it call `what_if_retract`/`what_if_assert` internally?).
- The SQLite flavor of what-if — `reasons/storage.py` uses `with self.conn:` (commit-on-exit) and `load()`/`save(network)` patterns, so it has a different concurrency model and probably implements what-if purely in memory. It's not clear whether `reasons/repair.py`'s `dry_run=True` path (lines 301, 344, 507) uses the same DB-rollback trick or just skips writes.

## Topics to Explore

- [function] `reasons/api.py:_pg_dispatch` — Determines whether what-if uses a caller-supplied connection (dangerous) or a fresh one (safe); the entire caller-transaction safety story hinges on this.
- [function] `reasons/pg.py:_propagate` — Confirms whether the propagation cascade writes to `rms_propagation_log` (SERIAL IDs leak past rollback) and whether row locks are taken in a deterministic order.
- [function] `reasons/pg.py:what_if_supersede` — Likely composes `what_if_retract` + `what_if_assert`; check whether nesting produces double `rollback()` calls or extra lock windows.
- [file] `reasons/repair.py` — Shows the alternative `dry_run` implementation (skip writes entirely), let you compare with the rollback approach and see when each is appropriate.
- [general] `postgres-what-if-concurrency-tests` — No tests currently cover locking, snapshot isolation, or caller-transaction rollback for the what-if path; a targeted test suite would catch the sequence-gap and outer-transaction-abort bugs.

## Beliefs

- `what-if-requires-uncommitted-transaction` — The what-if implementation depends on executing real `UPDATE` statements inside an open transaction because the same `_propagate` code path must run for both real and simulated writes.
- `what-if-rollback-discards-caller-tx` — `what_if_retract` and `what_if_assert` call `conn.rollback()` in a `finally` block, which aborts any transaction already open on the same connection, including work done by the caller.
- `no-savepoint-isolation-in-what-if` — The rollback scan returned zero savepoint usages; the what-if pattern uses full `ROLLBACK`, not `ROLLBACK TO SAVEPOINT`, so it cannot preserve an outer transaction.
- `what-if-holds-row-locks-until-rollback` — A what-if acquires row-level locks on the mutated node and its entire propagated cascade for the duration of the simulation, blocking concurrent writers.
- `what-if-runs-at-read-committed` — `PgApi.__init__` opens the connection with `autocommit=False` and no isolation level, so PostgreSQL defaults to `READ COMMITTED`, giving each statement inside a what-if a fresh snapshot.
- `what-if-what-if-side-effects-escape-rollback` — Any `SERIAL` sequence advanced by an inserted row (e.g., `rms_propagation_log.id`) is not rolled back, so log IDs can have gaps after what-if operations that propagate.
