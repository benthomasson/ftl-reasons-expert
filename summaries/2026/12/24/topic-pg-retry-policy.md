---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Decide what should be retried: serialization failures require retrying the whole transaction, while connection drops require reconnect plus transaction replay.

# What should be retried in the PG backend — and what this codebase actually does about it

## Two failure classes, two different recoveries

Both failure classes arrive in Python as exceptions, but they mean opposite things:

**Serialization failure (SQLSTATE `40001`, plus its cousin deadlock `40P01`).** The server *deliberately* aborted the transaction to preserve consistency under concurrent access. The connection is still alive and healthy. Every effect of the transaction is rolled back — the database looks exactly as if the operation never ran. Recovery: **new transaction, same connection, replay every statement from the start — including the reads.** The first attempt's snapshot is gone and the data may have changed (that conflict is *why* it was aborted), so re-running only the failed statement against stale assumptions breaks correctness. Bounded retry with backoff+jitter is normal operation, not error handling.

**Connection drop (`psycopg.OperationalError`/`InterfaceError`; network-level failures carry no `sqlstate`, admin shutdown is `57P01`).** The transport died — network blip, failover, restart, idle timeout. The psycopg3 `Connection` object is dead and cannot be resurrected; the in-flight transaction is gone. Recovery is two-stage: **(a) reconnect — possibly to a different host — and re-establish session state, then (b) replay the whole transaction**, same as the serialization case.

So the *retry unit* is identical in both cases — the whole transaction — but the *prelude* differs (same connection vs. new connection) and so does the *detection* (exception class / `e.sqlstate`).

A third category must **never** be retried: deterministic application failures. `test_add_duplicate_raises` (`tests/test_pg.py:~45`) and the phantom-reference `KeyError("ghost")` tests (`TestRefIntegrity`, lines ~65–87) establish that integrity violations are supposed to surface as errors. Retrying a `UniqueViolation` is a livelock.

## How the architecture shapes the decision

The `reasons/pg.py` docstring (lines 1–7) states the contract: *"Each operation is a SQL transaction — no full-network load/save. Enables concurrent writers and multi-tenant deployment."* Two consequences:

1. **Transaction boundary = API-call boundary.** "Retry the whole transaction" translates directly into "re-invoke the API method." See `TestRetractNode.test_retract_cascade` (`tests/test_pg.py:~116`): one `retract_node("a")` call flips a→b→c OUT — a BFS cascade of many statements over `rms_nodes`/`rms_justifications`, in one transaction. A `40001` on the last statement rolls back all of it; there is no statement-level resume point. Replay starts at method entry.

2. **Concurrency is a design goal, so `40001`/`40P01` are *expected* events.** "Enables concurrent writers" means overlapping mutations will conflict. (Under `SERIALIZABLE`, SSI predicate locks can even produce spurious cross-tenant conflicts despite the `domain_id` partitioning — retries must tolerate false positives.)

One replay subtlety: `rms_justifications.id SERIAL PRIMARY KEY` (`reasons/pg.py:~42`). Postgres sequences are non-transactional, so a rolled-back transaction still burns IDs — replayed transactions leave visible gaps in justification IDs. Harmless, but it's the fingerprint of a retry.

## Replay safety differs per operation — this matters only for connection drops

Connection-drop replay has a hazard the serialization case doesn't: **the commit may have succeeded** before the connection died (ambiguous outcome), so replay hits an already-applied operation. The tests tell us how each operation behaves on replay:

- `retract_node` / `assert_node` are naturally idempotent: `test_retract_already_out` (~line 110) and `test_assert_already_in` return `changed: []` without raising. Replay-safe.
- `add_node` is **not**: `test_add_duplicate_raises` shows a replayed add raises. A naive reconnect-and-replay loop can convert a *successful* commit into a spurious duplicate error. Any retry design must treat "duplicate on retry" as success.

## What the code actually implements: apparently nothing

The pattern searches came back empty: `retry|Retry` → 0 matches; `40001|serializ|SQLSTATE` → 0 matches; `reconnect|OperationalError|…|psycopg|asyncpg` → 0 matches. At face value: **no serialization retry and no reconnect logic exist in the searched scope** — every exception propagates to the caller.

But don't trust that yet. The third pattern includes the literal `psycopg`, and `reasons/pg.py:16` demonstrably contains `import psycopg`. A search returning zero matches for a string we can see missed at least one file. "No retry logic exists" is a hypothesis to verify, not a conclusion.

## What's missing from the observations

- **3,678 of 3,738 lines of `reasons/pg.py` are unread.** Transaction begin/commit, connection creation, and any error classification would live in the unread 98%.
- **The isolation level.** Under `READ COMMITTED` (PostgreSQL's default), `40001` never fires — only deadlocks (`40P01`), making retry loops optional hardening. Under `SERIALIZABLE`/`REPEATABLE READ`, `40001` *is* the concurrency-control mechanism and retry is mandatory for forward progress. The docstring doesn't say which regime we're in.
- **The connection model** (per-op connect vs. long-lived vs. pool) — determines reconnect cost and what session state must be rebuilt.
- **`tests/conftest.py`** — defines `pg_api` and `skip_no_pg` (imported at `tests/test_pg.py:7`, applied via `pytestmark` at line 9) — was never read; it would show the DSN/setup.
- **No concurrency or failure-injection tests** appear in the observed 300 lines of `tests/test_pg.py` (1,035 lines unobserved).

(Also: `reasons_lib/pg.py` is a 3-line shim whose only statement is `from reasons.pg import *` — there's exactly one implementation to reason about.)

## The decision rule, concretely

| Failure | Detection (psycopg3) | Connection | Replay scope |
|---|---|---|---|
| `40001` / `40P01` | `psycopg.errors.TransactionRollback` subclasses; check `e.sqlstate` | keep | whole API method, reads included |
| Connection drop | `OperationalError`/`InterfaceError`; `sqlstate` `None` or `57P01` | reconnect first, then replay | whole API method; tolerate "duplicate on retry" |
| Integrity violation | `UniqueViolation`, app-level `KeyError` | keep | none — surface to caller |

Sketch of the wrapper this architecture invites:

```python
def _execute(self, op, *args, **kwargs):
    for attempt in range(MAX_RETRIES):
        try:
            with self._connection() as conn, conn.transaction():
                return op(conn, *args, **kwargs)
        except psycopg.errors.TransactionRollback:   # 40001, 40P01 — conn is fine
            time.sleep(backoff(attempt))             # replay the whole operation
        except psycopg.OperationalError:             # conn is dead
            self._invalidate_connection()            # reconnect, then replay
    raise RetryExhausted(...)
```

Both retryable classes are safe to replay *because* each operation is one transaction: total rollback guarantees no partial state survives.

## Topics to Explore

- [file] `reasons/pg.py` — 3,678 of 3,738 lines are unread; locate transaction boundaries, connection creation, and any error handling the pattern searches may have missed.
- [file] `tests/conftest.py` — Defines the `pg_api` fixture and `skip_no_pg` guard; reveals DSN/connection setup and whether the harness could support failure-injection tests.
- [general] `psycopg3-error-taxonomy` — psycopg3's `errors` module maps SQLSTATE to classes (`SerializationFailure` 40001, `DeadlockDetected` 40P01, `AdminShutdown` 57P01); this hierarchy is how "retryable" becomes a type check.
- [general] `isolation-level-choice` — Whether the backend runs SERIALIZABLE or READ COMMITTED decides whether 40001 retry loops are correctness-critical or merely defensive.
- [file] `tests/test_pg.py` — 1,035 lines unobserved; check whether later test classes cover concurrent writers, transaction aborts, or reconnect behavior.

## Beliefs

- `pg-backend-defines-per-operation-transactions` — Each public operation in `reasons/pg.py` runs as a single SQL transaction (module docstring, lines 1–7), so the retry unit is the whole API call, never an individual statement.
- `retract-cascade-requires-whole-transaction-replay` — `retract_node` cascades across dependents inside one transaction (`test_retract_cascade` flips a→b→c OUT in a single call), so a mid-cascade serialization failure must be recovered by replaying the entire cascade from method entry.
- `add-node-replay-raises-duplicate` — `add_node` raises on duplicate (`test_add_duplicate_raises`) while `retract_node`/`assert_node` are idempotent (`test_retract_already_out`, `test_assert_already_in`), making connection-drop replay unsafe for adds after an ambiguous commit.
- `concurrent-writers-enable-serialization-failures` — The backend's stated goal of supporting concurrent writers and multi-tenant deployment makes SQLSTATE 40001/40P01 an expected failure mode rather than an exceptional error.
- `pattern-search-misses-reasons-pg` — The connection-error search reported zero matches for the literal `psycopg` even though `reasons/pg.py:16` imports it, so the "no retry logic exists anywhere" conclusion is unverified — the search demonstrably missed at least one file.
