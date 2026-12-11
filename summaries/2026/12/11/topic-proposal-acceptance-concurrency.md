---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Explore the race where multiple acceptors call `add_nogood()` before the `status = 'pending'` guard is evaluated.

## Explanation

### Ground truth first

The word **"acceptor"** does not appear anywhere in the codebase (`find_acceptor_class_or_term` returns 0 matches). So the race the reader is asking about must be translated to what actually exists: *multiple concurrent callers of the "accept a pending nogood proposal" path, each of which invokes `add_nogood()` before the conditional `WHERE id = ? AND status = 'pending'` UPDATE can serialize the transition.*

### Where `add_nogood` lives

- **API entry point:** `reasons/api.py:1831` — `def add_nogood(node_ids, db_path, ...)`.
  - Line 1838 dispatches to Postgres: `_pg_dispatch(pg_conninfo, domain_id, "add_nogood", ...)`.
  - Line 1850 runs the in-memory path: `changed = net.add_nogood(node_ids)`.
- **In-memory engine:** `reasons/network.py:380` — `Network.add_nogood`.
- **Postgres backend:** `reasons/pg.py:2037` — `Postgres.add_nogood`.
- **Callers:** MCP server (`reasons/mcp_server.py:232`), CLI (`reasons/cli.py:814`), and several internal call sites in `reasons/api.py` (5631, 5729, 6583).

### The pending-proposal machinery in `reasons/api.py`

The `status = 'pending'` guards all live in SQL fragments around lines 6000–6700:

| Line | Fragment | Role (inferred) |
|---|---|---|
| 6019 | `"AND status = 'pending'"` | Sweep / expiry query |
| 6460 | `"WHERE id = ? AND status = 'pending'"` | Atomic transition guard |
| 6488 | `"result_json = ? WHERE id = ? AND status = 'pending'"` | Write result under the same guard |
| 6594 | `"result_json = ? WHERE id = ? AND status = 'pending'"` | Another guarded result write |
| 6637 | `"result_json = ? WHERE id = ? AND status = 'pending'"` | Another guarded result write |
| 6680 | `"WHERE id = ? AND status = 'pending'"` | Another guarded transition |

Surrounding this:

- `reasons/api.py:6275` — docstring: "Create a **pending** proposal to record a nogood (contradiction)."
- `reasons/api.py:6306` — `staled = _stale_older_pending(conn, target_id, "nogood", now)` — the proposer stales older pending nogood proposals for the same target, so a proposal id is not a one-shot unique gate.
- `reasons/api.py:6583` — `nogood_result = add_nogood(nogood_node_ids, db_path=db_path)` — the *side-effect* call that lives inside the accept path.

Crucially: **there is no in-process lock or `SELECT ... FOR UPDATE` visible in the observations.** All serialization is done by the `WHERE ... AND status = 'pending'` predicate on the final UPDATE. The observations don't quote the actual `UPDATE` statements, only fragments of them.

### The race, restated for this code

Two callers (e.g., two MCP clients, or two worker threads/processes) enter the accept path for the *same* proposal id. Because the accept handler is a check-then-act sequence like:

1. Read the proposal row and observe `status = 'pending'`.
2. Compute the nogood and call `add_nogood(...)` at line 6583 — **this is a real network mutation with dependents propagation** (see `reasons/network.py:380`).
3. Attempt a conditional UPDATE `... WHERE id = ? AND status = 'pending'` at line 6594 (or 6460/6488/6637/6680 depending on which transition is finalizing).

…the guard in step 3 is the **only** thing preventing double-execution. But the guard fires *after* `add_nogood()` has already run in step 2. Both callers can pass step 1 (both see `pending`) and both can reach step 2 **before either reaches step 3**. The conditional UPDATE then lets exactly one caller win (`rowcount == 1`); the loser gets `rowcount == 0` — but by then the winning side-effect (`add_nogood`) has already been applied **twice**.

Symptoms you would look for:

- Dependents recomputed twice, `changed` list duplicated at the network layer.
- `_stale_older_pending` at line 6306 firing against an in-flight accept (see below).
- If `add_nogood` is *not* idempotent in the PG backend, duplicate nogood rows; if it *is* idempotent (`tests/test_network.py:231–241` suggests a second call after a first is exercised), the duplicate is "wasted work + double dependents pass," not corruption.

### A second, related race

`_stale_older_pending(conn, target_id, "nogood", now)` at `reasons/api.py:6306` and the sweep using `AND status = 'pending'` at line 6019 can independently transition a proposal out of `pending` **while an acceptor is between step 1 and step 3**. In that case, the acceptor's `add_nogood()` has already mutated the network, but the guarded UPDATE at step 3 fails with `rowcount == 0`. Unless the accept handler rolls that mutation back (or refuses to call `add_nogood()` unless it first claimed the row), you get a "phantom" add_nogood whose result is silently discarded.

### What a correct fix looks like (hypothesis)

Three viable patterns:

1. **Claim first, side-effect second.** Make the atomic `UPDATE ... SET status = 'in_progress' WHERE id = ? AND status = 'pending'` run *before* `add_nogood()`, and skip line 6583 if `cursor.rowcount == 0`. This is the smallest change — it preserves the SQL-only serialization guarantee.
2. **`SELECT ... FOR UPDATE`** on the proposal row for the entire accept transaction, so a second acceptor blocks until the first commits. This serializes the whole critical section rather than just the transition.
3. **Compensating rollback.** If `add_nogood()` must run first (e.g., to compute the result that is written at line 6594/6637), then on `rowcount == 0` at the final guard, run the inverse (`retract_nogood`) and treat it as a no-op.

### What the observations do **not** let us see

- The **actual UPDATE statements** at 6460, 6488, 6594, 6637, 6680 — only fragments that embed `WHERE id = ? AND status = 'pending'`. We cannot tell whether the 6460 guard precedes 6583 (in which case the race may be closed for that particular transition) or follows it.
- Whether the accept path is wrapped in an explicit `BEGIN … COMMIT` with row-level locking, or is autocommit-per-statement.
- Whether `add_nogood()` at 6583 is called from inside the same transaction that owns the proposal, or from a separate connection/thread — that matters for whether a rollback is even possible.
- Whether the `_pg_dispatch` path at line 1838 has DB-level advisory locks or unique constraints on the nogood table that would prevent duplicate inserts.
- Whether `Network.add_nogood` (`reasons/network.py:380`) is documented as idempotent — the second-call test at `tests/test_network.py:241` hints at idempotency but doesn't prove it.

In short: **the race as described is a plausible check-then-act bug between line 6583's `add_nogood()` side effect and the `WHERE ... status = 'pending'` guard UPDATE, but confirming it requires reading `reasons/api.py` lines ~6440–6700 in full.**

## Topics to Explore

- [file] `reasons/api.py` — Read lines ~6440–6700 to see the exact ordering of the `status = 'pending'` conditional UPDATEs relative to the `add_nogood()` call at line 6583.
- [function] `reasons/api.py:add_nogood` — The API entry at line 1831; confirm the dispatch split between `_pg_dispatch` (line 1838) and `Network.add_nogood` (line 1850), and whether either path is transactional.
- [function] `reasons/pg.py:add_nogood` — Postgres implementation at line 2037; check whether the INSERT has a unique constraint or `ON CONFLICT` clause that would make concurrent duplicate calls harmless.
- [function] `reasons/network.py:add_nogood` — In-memory engine at line 380; check whether `changed` is empty on a repeat call, confirming idempotency.
- [general] `pending-proposal-accept-race` — Trace one full accept flow from `reasons/mcp_server.py:232` → `reasons/api.py:1831` → `reasons/pg.py:2037` to see where concurrent callers can interleave.

## Beliefs

- `add-nogood-has-three-implementations` — `add_nogood` exists at the API layer (`reasons/api.py:1831`), the Postgres backend (`reasons/pg.py:2037`), and the in-memory network (`reasons/network.py:380`).
- `add-nogood-api-dispatches-to-pg-or-network` — `reasons/api.py:1831` delegates either to `_pg_dispatch` (line 1838) or to `Network.add_nogood` (line 1850), never executing both.
- `pending-transitions-are-sql-conditional` — Proposal transitions are gated by SQL predicates of the form `WHERE id = ? AND status = 'pending'` (lines 6460, 6488, 6594, 6637, 6680) rather than by in-process locks.
- `nogood-proposals-are-created-pending` — Nogood proposals are created in `pending` status and only transition via the guarded UPDATE flow documented at `reasons/api.py:6275`.
- `stale-sweeper-can-supersede-pending` — `_stale_older_pending(conn, target_id, "nogood", now)` at `reasons/api.py:6306` can transition older pending nogood proposals to a stale status concurrently with an active accept path.
