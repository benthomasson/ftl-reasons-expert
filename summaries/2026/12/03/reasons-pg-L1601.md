---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Line 1601 in reasons/pg.py

# `max_iterations = cur.fetchone()[0] + 1` (line 1601, inside `PgApi.propagate`)

## Purpose

This single statement computes the **upper bound on the number of fixpoint passes** the enclosing `propagate()` method will perform when recomputing truth values for every derived node in the domain.

`propagate()` is a batch re-evaluation routine: it repeatedly scans all nodes that have justifications (i.e. derived nodes), recomputes each one's truth value from the current values of its antecedents/outlist, and stops when a full pass produces no changes. This line bounds that loop with `N + 1`, where `N` is the number of nodes in the domain. The `+1` is a defensive over-estimate: in the worst case (a linear dependency chain of length `N−1`), a single-pass-over-everything loop needs `N−1` passes to fully propagate; `N+1` guarantees termination even if the graph contains cycles (which the schema permits) or the fixed point is never actually reached.

## Contract

- **Precondition**: `self.domain_id` is a valid domain identifier present in `rms_nodes` (or at least the table exists), and `cur` is an open `psycopg` cursor.
- **Precondition (implicit)**: The immediately preceding `cur.execute(...)` on lines 1597–1600 has successfully executed `SELECT COUNT(*) FROM rms_nodes WHERE domain_id = %s`. Line 1601 relies on the cursor being positioned on that result set.
- **Postcondition**: `max_iterations` is an integer `>= 1` (`COUNT(*)` is guaranteed to return a single non-null row, so `[0]` is never `None`; `+1` makes it strictly positive).
- **Invariant**: `max_iterations - 1 == number of nodes in the domain`. This supports the loop's worst-case correctness — no dependency chain can be longer than the node count.

## Parameters

Line 1601 has no explicit parameters. It consumes two implicit inputs:

| Source | Meaning |
|---|---|
| `cur.fetchone()` | A 1-tuple `(count,)` from the preceding `COUNT(*)` query |
| `+ 1` | A hard-coded safety margin over the node count |
| `self.domain_id` (used by the query two lines above) | Scopes the count to a single tenant/domain |

## Return Value

The **expression's result** is assigned to a local variable `max_iterations` of type `int`. The enclosing method `propagate()` eventually returns `{"changed": list(all_changed)}`, which is unrelated to this line.

## Algorithm

1. On lines 1597–1600, execute `SELECT COUNT(*) FROM rms_nodes WHERE domain_id = %s`.
   - This counts **every** node — premises and derived, `IN` and `OUT`. It intentionally over-counts, since premises can never change and derived nodes are the only ones the loop inspects.
2. Line 1601 pulls the single scalar row and adds `1`, yielding `max_iterations = N + 1`.
3. Lines 1603–1631 run the fixpoint loop `for _ in range(max_iterations):`
   - Fetch all derived nodes (`INNER JOIN rms_justifications`).
   - For each, skip retracted ones; recompute truth via `_compute_truth`; `UPDATE` if it changed.
   - Break as soon as a full pass makes no changes (`if not changed_this_pass: break`).
4. Because of the early break, `max_iterations` is normally **never reached** — it is a liveness backstop, not an expected iteration count.

## Side Effects

- **Executes no SQL itself** (the cursor was already queried on line 1597).
- **Consumes one result row** from the cursor via `fetchone()`. Callers must not expect that row to remain available.
- **Mutates a local variable only** — no DB or object state touched.
- The *containing* function commits once, after the loop (line 1632), not per iteration.

## Error Handling

- `COUNT(*)` is an aggregate and always returns exactly one row (never empty), so `cur.fetchone()[0]` cannot `raise TypeError` or `IndexError` under normal DB semantics.
- `psycopg` exceptions propagate uncaught: network failures, closed cursor, `domain_id` UUID-format errors, or a missing `rms_nodes` table will raise `psycopg.Error` subtypes from the `cur.execute` on line 1597 — *before* line 1601 runs.
- No explicit validation of `self.domain_id` occurs in this method (`str(domain_id)` is coerced in `__init__`).

## Usage Patterns

`propagate()` (and therefore this line) is invoked from:

- `import_json`, `import_beliefs`, `import_agent`, `sync_agent` — after bulk inserts, to restore the global fixpoint.
- It is **not** called by `retract_node`, `assert_node`, `add_justification`, etc. — those use the incremental BFS helper `_propagate` (without leading underscore vs. with, note the distinction) to walk only affected subgraphs.

Callers do not pass iteration limits; the `N+1` bound is intrinsic and non-configurable. If you need a tighter or looser bound, you must modify this line.

## Dependencies

- **`psycopg` / `psycopg[c]`** — cursor protocol (`execute`, `fetchone`).
- **`rms_nodes` table** — must exist with a `domain_id` column (created by `init_db`).
- **`self.domain_id`** — set in `__init__` as `str(domain_id)`.

## Assumptions Not Enforced by the Type System

1. **`fetchone()` returns a row with at least one column** — true for `COUNT(*)` but not for arbitrary queries; this line is coupled to the specific query two lines above.
2. **`self.domain_id` matches the `UUID NOT NULL` column type** — a non-UUID string will raise at the database, not at Python.
3. **The `count` is taken before the loop and never refreshed** — concurrent writers could theoretically change the node count mid-loop; the `N+1` bound would still terminate, but it might stop before all changes settle for other sessions. There is no isolation-level guard on this code (relies on the caller's transaction).
4. **The graph is assumed acyclic in the common case**, so `N+1` is generous. If cycles exist, the loop silently truncates at `max_iterations` and returns an under-propagated result — no error is raised.
5. **`+1` is not analytically required** — the `if not changed_this_pass: break` already handles the "no changes" exit; the `+1` is a defensive off-by-one guard rather than part of the algorithm's correctness proof.

---

## Topics to Explore

- [function] `reasons/pg.py:propagate` — The full batch-fixpoint method; line 1601 is just its termination bound.
- [function] `reasons/pg.py:_propagate` — The incremental BFS variant (note the leading underscore); compare its batch/queue design against the global scan loop.
- [function] `reasons/pg.py:_compute_truth` — The per-node truth evaluator called on every pass; the fixpoint's semantics are defined here.
- [general] `fixpoint-iteration` — Why `N+1` is sufficient for a DAG and what happens under cycles; ties into the REASONER's monotonicity assumptions.
- [file] `reasons/pg.py` — The enclosing PostgreSQL backend; specifically lines 1592–1633 to see the loop this bound governs.

## Beliefs

- `propagate-max-iterations-equals-node-count-plus-one` — Line 1601 sets `max_iterations` to `COUNT(rms_nodes in domain) + 1`.
- `propagate-uses-early-break-not-full-bound` — The enclosing loop exits as soon as a pass produces zero changes, so `max_iterations` is a liveness backstop, not an expected pass count.
- `propagate-requires-single-row-from-count` — The `cur.fetchone()[0]` idiom relies on `COUNT(*)` always returning exactly one row.
- `max-iterations-bound-prevents-infinite-loop-on-cyclic-justifications` — Since the schema does not prohibit cycles in `rms_justifications`, the `N+1` cap is what guarantees termination.
- `propagate-handles-premises-implicitly-via-join` — The loop's `JOIN rms_justifications` would exclude premises, so `N` intentionally over-counts (a premise can never change, making the bound conservative).
- `propagate-commits-outside-loop` — The transaction is committed once in the enclosing `propagate()` (line 1632), not per iteration; concurrent visibility is limited to the caller's commit boundary.
