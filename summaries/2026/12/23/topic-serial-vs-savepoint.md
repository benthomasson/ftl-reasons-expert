---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Compare "mutate + bare rollback" against "savepoint rollback" (`SAVEPOINT` / `ROLLBACK TO SAVEPOINT`) or `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ` for the what-if simulation, which would fix both sequence gaps and outer-transaction aborts.

# Comparing rollback strategies for the what-if simulation

## Where this lives in the code

The what-if simulation is implemented in the Postgres backend: `reasons/pg.py:437` marks the section (`# ── What-if simulation ──...`), and the section contains **two bare `self.conn.rollback()` calls** at `reasons/pg.py:474` and `reasons/pg.py:519` — almost certainly the happy-path undo ("discard the simulated mutation after reporting") and an error-path undo. A third bare rollback exists at `reasons/pg.py:123` (context not captured — likely a general error handler). The simulation is exposed through three surfaces: the CLI `simulate` subcommand (`reasons/cli.py:3506-3507`, actions `retract`/`assert`/`supersede`), an MCP tool (`reasons/mcp_server.py:183`), and the pg backend itself.

Notably, the grep for `savepoint` returned **zero matches** and the grep for `isolation` returned only an unrelated hit (`tests/test_derive.py:402`, about firewalls). So the codebase today has *neither* mechanism — this is a green-field comparison, not a migration.

The current pattern is therefore: **mutate the DB inside a transaction → run the cascade propagation → collect results → `conn.rollback()` to throw the writes away.** Two failure modes fall out of that.

## Failure mode 1: Sequence gaps

Postgres sequences (`SERIAL` / `GENERATED ... AS IDENTITY`, which wrap `nextval`) are **deliberately non-transactional**. `nextval` never gives a value back — not on `ROLLBACK`, not on `ROLLBACK TO SAVEPOINT`, not on a crash. This is a concurrency design decision (making sequence allocation transactional would serialize all inserts on the sequence lock). Consequence: every what-if simulation that INSERTs during its cascade permanently burns ID values, and users see gaps in whatever is sequence-numbered — most plausibly internal PKs or propagation-log rows surfaced by `reasons log`.

Worth noting: the grep for `nextval` returned nothing, but that's not evidence sequences are absent — `SERIAL`/`IDENTITY` DDL doesn't contain the literal `nextval`. The schema DDL simply wasn't captured in the observations (see insufficiencies below). What we *can* say is that user-facing node IDs are caller-chosen strings (`uv run reasons add NODE "text"` per CLAUDE.md), so gaps would land on internal row IDs, not node names.

## Failure mode 2: Outer-transaction aborts

`self.conn.rollback()` at `pg.py:474`/`:519` is **connection-global**. If anything else has an open transaction on that connection — a batch import, an embedded api.py caller (CLAUDE.md notes api.py serves CLI + LangGraph), or a long-lived MCP session — the simulation's rollback silently discards *their* uncommitted work and then auto-begins a fresh transaction on the next statement. No exception is raised; the caller's state just evaporates.

The companion problem: after any SQL error mid-simulation, Postgres poisons the whole transaction ("current transaction is aborted, commands ignored until end of transaction block"). Without savepoints, recovery requires a full rollback. The test harness already fights this exact state — `tests/conftest.py:63-64` comments *"Clean up test data (rollback any failed transaction first)"* before calling `api.conn.rollback()`.

## Option A: `SAVEPOINT` / `ROLLBACK TO SAVEPOINT`

```python
cur.execute("SAVEPOINT whatif")
try:
    # mutate + propagate + collect (the pg.py:437–519 region)
    ...
finally:
    cur.execute("ROLLBACK TO SAVEPOINT whatif")
```

Or, with psycopg3, `with self.conn.transaction():` — which **automatically emits a savepoint when a transaction is already active** and a `BEGIN` when it isn't, rolling back to the savepoint on exception. That dual behavior is the elegant part: it's a drop-in wrapper that fixes the nesting case and degrades gracefully at top level.

**What it fixes:**
- **Outer-transaction aborts, completely.** The caller's pending work survives; the undo is scoped to the savepoint region.
- **Error containment.** `ROLLBACK TO SAVEPOINT` clears the aborted-subtransaction state, so the outer transaction remains usable after a mid-simulation SQL error — directly eliminating the pattern `conftest.py:63-64` papers over.
- **Composability.** Savepoints nest, so a simulation can run inside another transaction (or inside another simulation). Bare rollback makes this impossible on one connection.
- **A semantic bonus:** because it runs *inside* the caller's transaction, the simulation sees the caller's uncommitted in-flight state — "what if I retract X given my pending import?" A separate-transaction approach cannot answer that.

**What it does not fix:** sequence gaps. `nextval` allocations escape the savepoint rollback exactly as they escape a full rollback. (Even `setval` to "restore" the counter escapes rollback — but restoring a sequence backwards is only safe single-user; concurrent transactions may already hold higher values.)

**Cost:** the outer transaction stays open longer (locks, snapshot age → vacuum pressure). Negligible for a short CLI run; relevant for a long-lived MCP connection — which is precisely the caller that needs this fix.

## Option B: `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ`

This one is a category error for this problem, and it's worth being explicit about why. Isolation levels govern **what a transaction sees across concurrent transactions** (snapshot) and **how it conflicts with concurrent writers**. They say nothing about undoing work *within* a single transaction, and nothing about sequences.

- It **doesn't fix outer-transaction aborts**: it's still one transaction on one connection. Discarding the simulation's writes still requires a rollback, which still destroys the caller's work. (You can't have two concurrent transactions on one psycopg connection, so "give the simulation its own REPEATABLE READ transaction" on the same connection is impossible; on a *second connection* it works, but then plain READ COMMITTED would too — RR adds only read-snapshot consistency.)
- It **doesn't fix sequence gaps**: sequences live outside MVCC entirely.
- It **adds a new abort source**: under RR, a concurrent commit touching the same rows yields "could not serialize access," which aborts the *whole* transaction — the opposite of containment.
- It **can't even be scoped**: `SET TRANSACTION ISOLATION LEVEL` must be issued before the transaction's first query. You cannot apply it to just the simulation inside a caller's already-started transaction, nor inside a savepoint.

The one legitimate use: if the simulation were read-only, RR would give consistent multi-statement reads. But this simulation is inherently write-based — cascades recompute truth values (CLAUDE.md's design decision: the DB exists "for ACID transactions during propagation cascades") — so snapshot reads can't replace mutate-then-undo.

## Scorecard

| Requirement | bare `rollback()` (today) | savepoints | REPEATABLE READ |
|---|---|---|---|
| Undo the simulation's writes | ✅ | ✅ | ✅ (still needs a rollback) |
| Preserve caller's open transaction | ❌ destroys it | ✅ | ❌ |
| Recover from mid-simulation SQL error | ❌ whole txn poisoned | ✅ | ❌ adds new abort source |
| Nest / run inside caller's txn | ❌ | ✅ | ❌ |
| Avoid sequence gaps | ❌ | ❌ | ❌ |

## The uncomfortable truth about sequence gaps

**Nothing transactional fixes sequence gaps** — not savepoints, not isolation levels. The only real fixes:

1. **Don't write at all**: hydrate the graph into `reasons/network.py`'s in-memory Network (which already does propagation), mutate + propagate in memory, report, discard. Zero writes → zero gaps → no rollback needed at all. This is architecturally available and arguably the right home for *hypothetical* cascades — the DB exists for durable mutations, not hypothetical ones.
2. **Write somewhere else**: a scratch/cloned database. Note the subtlety — a *second connection to the same database* does **not** help; it shares the same sequences and still burns them.
3. **Accept the gaps**: sequences guarantee uniqueness and monotonic order, never contiguity. If the gapped IDs are internal PKs invisible to users, gaps are benign noise.

## Recommendation

Savepoints are the cheap, correct fix for the outer-transaction abort: wrap the `pg.py:437-519` region in a savepoint pair (or psycopg3's `with conn.transaction():`) and reserve bare `self.conn.rollback()` for genuinely top-level boundaries. They also fix error containment and enable nesting. Sequence gaps require a different decision — in-memory simulation if the gaps matter, acceptance if they don't. REPEATABLE READ should be taken off the table for this feature.

## What the observations don't tell us

- The function bodies spanning `pg.py:437-519` weren't retrieved, so we can't confirm which of `:474`/`:519` is happy-path vs error-path, or exactly which statements mutate.
- No schema/DDL was captured — sequence usage is inferred from the question's premise, not proven from code.
- The psycopg version (2 vs 3) is unknown; it determines whether the fix is a context manager or manual `SAVEPOINT` statements.
- Connection lifecycle for the MCP server (`mcp_server.py:183`) is unknown — whether it holds a long-lived connection is what makes the outer-abort risk real or theoretical there.
- The context of the rollback at `pg.py:123` is unknown.

---

## Topics to Explore

- [file] `reasons/pg.py` — Read the full what-if section (lines 437–525) to see which statements run between the mutations and the two `self.conn.rollback()` calls, and where ID allocation happens
- [file] `reasons/storage.py` — The SQLite twin of this logic; comparing it reveals which rollback behaviors are Postgres-specific (SQLite rolls back rowid/autoincrement counters and has no aborted-transaction poison state, so both failure modes are artifacts of the PG port)
- [file] `reasons/mcp_server.py` — The MCP tool at line 183 is the riskiest caller for a connection-global rollback if the server holds a long-lived connection; verify the connection lifecycle
- [general] `psycopg-version-savepoint-api` — psycopg3's `Connection.transaction()` emits SAVEPOINT automatically when nested; psycopg2 requires manual SAVEPOINT/ROLLBACK TO SAVEPOINT statements — this determines migration cost
- [general] `sequence-gap-severity` — Whether internal PKs or propagation-log rows use SERIAL/IDENTITY, and whether gaps surface anywhere user-visible (e.g., `reasons log`), decides whether gaps are worth fixing or safe to accept

## Beliefs

- `bare-rollback-aborts-enclosing-transaction` — `self.conn.rollback()` at reasons/pg.py:474 and :519 terminates the entire transaction on the connection, so a what-if run discards any caller's uncommitted work and silently auto-begins a new transaction.
- `savepoint-rollback-contains-simulation-undo` — Wrapping the simulation region in `SAVEPOINT` / `ROLLBACK TO SAVEPOINT` undoes only the simulation's writes, preserves the enclosing transaction, clears mid-simulation error-abort states, and enables nesting.
- `sequences-are-non-transactional` — Postgres sequence values consumed during a rolled-back simulation (including savepoint rollback) are never returned, so neither savepoints nor REPEATABLE READ fix sequence gaps; gaps are only avoided by not inserting on the primary's sequences.
- `repeatable-read-changes-visibility-not-undo` — `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ` only affects cross-transaction read snapshots and conflict detection, must precede a transaction's first query, and leaves rollback and error-abort semantics untouched.
- `simulation-failure-modes-are-pg-port-specific` — Both failure modes (sequence gaps, whole-transaction aborts on statement error) are absent from the SQLite backend in reasons/storage.py, whose rollback restores ID counters and which lacks the aborted-transaction poison state.
