---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: _log in reasons/pg.py

# `_log` — Append-Only Audit Trail Writer

```python
def _log(self, cur, action, target, value):
    cur.execute(
        "INSERT INTO rms_propagation_log (domain_id, timestamp, action, target, value) "
        "VALUES (%s, %s, %s, %s, %s)",
        (self.domain_id, datetime.now().isoformat(timespec="seconds"),
         action, target, value),
    )
```

## 1. Purpose

`_log` is the single funnel through which every belief-state mutation in the PostgreSQL backend records an audit entry into the `rms_propagation_log` table. It exists to answer "what happened to this network, and when?" without reconstructing history from node state. The read side is `get_log()`, which returns the entries in insertion order (optionally the last N).

Because `PgApi` is a multi-tenant, transaction-per-operation backend (per the module docstring), the log is the only durable record of *how* the network evolved — node tables only hold current state.

## 2. Contract

**Preconditions:**
- `cur` is a live psycopg cursor on `self.conn`, inside an open transaction (typically inside a `with self.conn.cursor() as cur:` block).
- The `rms_propagation_log` table exists — i.e., `init_db()` has been run (the table is defined in the `SCHEMA` constant).
- `action`, `target`, `value` are strings (or coercible to PostgreSQL `TEXT`).

**Postconditions:**
- One row is pending in `rms_propagation_log` within the current transaction.

**Invariants (implicit, not enforced):**
- **`_log` never commits.** Persistence is entirely the caller's responsibility (`self.conn.commit()` at the end of the public method). This is intentional: log rows are transactional with the mutation they describe — an aborted transaction leaves no audit residue.
- **No `CHECK` constraint on `action`.** The action vocabulary (`"add"`, `"retract"`, `"assert"`, `"propagate"`, `"recompute"`, `"nogood"`, `"backtrack"`, `"supersede"`, `"challenge"`, `"add-justification"`, `"remove-justification"`, `"convert-to-premise"`) is pure convention. Any string is accepted.

## 3. Parameters

| Parameter | Meaning | Notes / edge cases |
|---|---|---|
| `cur` | Active psycopg cursor | Must belong to the same connection as `self.conn`. Not validated. |
| `action` | What kind of event occurred | Free-form string; see the convention list above. |
| `target` | What the event applies to | Usually a node ID, but not always — for `"nogood"` events it's the nogood ID, so this column is **not** a reliable foreign key to `rms_nodes`. |
| `value` | Outcome or detail of the event | Usually the resulting truth value (`"IN"`/`"OUT"`), but also freeform text: `"culprit for nogood-X"`, `"superseded by Y"`, `"unchanged (IN)"`, or `str(node_ids)` (note `add_nogood` explicitly stringifies a list before passing it — a hint that non-strings are not handled). |

The timestamp is generated internally: `datetime.now().isoformat(timespec="seconds")` — **naive local time, second precision**. This is a real inconsistency: `init_db`, `retract_node`, `assert_node`, and `set_metadata` all use `datetime.now(timezone.utc)`, while `_log` (and `add_nogood`'s `discovered`, `summarize`, `ensure_namespace`) use naive local time. If the server's TZ isn't UTC, log timestamps will disagree with node timestamps stored elsewhere.

## 4. Return Value

`None` (implicit). Callers never consume a return value — the log row *is* the effect. There is no success/failure signal; failures surface as exceptions.

## 5. Algorithm

A single step:

1. Execute a **parameterized** `INSERT` (five `%s` placeholders, values passed as a tuple — no string interpolation, so `action`/`target`/`value` cannot inject SQL) into `rms_propagation_log`.

The table's `id SERIAL PRIMARY KEY` is assigned by the database sequence, which is what `get_log()` later uses for ordering — deliberately, since timestamps have only second granularity and would tie heavily within a single operation.

## 6. Side Effects

- **DB write**: one row inserted in the current, uncommitted transaction.
- **Sequence consumption**: PostgreSQL sequences are non-transactional — a rolled-back insert still burns an `id`, so gaps in the log's `id` column are expected after rollbacks or concurrent aborts.
- **Clock read**: system local time.
- **No commit, no cache invalidation, no external I/O.**

## 7. Error Handling

Nothing is caught or suppressed. Anything from psycopg propagates to the caller:

- `UndefinedTable` if the schema was never initialized.
- Invalid-text-representation errors if `self.domain_id` isn't castable to `UUID`.
- Datatype errors if `value` is a non-string Python object that psycopg adapts to a non-text type (in practice every caller passes strings, and `add_nogood` defensively calls `str(node_ids)`).

A raised error inside the caller's `with` block leaves the transaction dirty; `PgApi.__exit__` rolls back on exception, so no partial log rows survive a failed operation.

## 8. Usage Patterns

`_log` is always called mid-transaction by mutation methods, never given its own cursor or transaction:

- **Effective-change logging** — `_propagate` logs `"propagate"` only when a node's truth value actually flipped; `propagate()` logs `"recompute"` similarly.
- **Attempted-operation logging** — `add_justification` and `remove_justification` log even when the truth value didn't change. So semantics vary by call site: some entries mean "state changed," others mean "operation performed."
- **Transactional discard** — the what-if simulations (`what_if_retract`/`what_if_assert`) call `_propagate` (which calls `_log`) and then `self.conn.rollback()` in a `finally` block. Simulation log rows are *intentionally* thrown away; the log only reflects committed reality.
- **Not a full CDC stream** — pure metadata edits (`set_metadata`) and hash backfills (`hash_sources`) never log. The log tracks belief-state propagation, not all writes.

Caller obligations: commit when appropriate; pass string arguments; don't call `_log` after the enclosing operation has decided to roll back.

## 9. Dependencies

- **stdlib**: `datetime` (imported at module top).
- **psycopg**: the cursor's `.execute(sql, params)` protocol.
- **Schema**: the `rms_propagation_log` table and `idx_rms_log_domain` index (used by `get_log`'s `WHERE domain_id = %s` filter) from the `SCHEMA`/`INDEXES` constants.
- **Instance state**: `self.domain_id` (set in `__init__` as `str(domain_id)`), which provides multi-tenant partitioning — every log row is scoped to one domain.

## Topics to Explore

- [function] `reasons/pg.py:get_log` — The read side of this audit trail; shows how entries are ordered by serial ID and returned to callers.
- [function] `reasons/pg.py:_propagate` — The highest-volume caller of `_log`, emitting one `"propagate"` entry per truth-value flip during BFS cascade.
- [function] `reasons/pg.py:what_if_retract` — Demonstrates the transactional nature of `_log`: its `finally: rollback()` discards all log rows written during simulation.
- [file] `reasons/api.py` — The dispatch layer fronting `PgApi` (see `tests/test_pg_dispatch.py`); shows how log output surfaces to CLI users.
- [general] `log-retention-and-growth` — `rms_propagation_log` has no pruning, TTL, or compaction in this file; worth investigating how it grows unboundedly per domain.

## Beliefs

- `_log-requires-caller-commit` — `_log` never calls `conn.commit()`; log rows persist only if the caller commits the enclosing transaction.
- `_log-uses-naive-local-time` — Log timestamps use `datetime.now()` (naive local time, second precision), unlike the `timezone.utc` timestamps used by `init_db`, `retract_node`, and `set_metadata` in the same file.
- `_log-rows-are-domain-scoped` — Every log row carries `self.domain_id` for multi-tenant partitioning, and `get_log` filters on it via the `idx_rms_log_domain` index.
- `what-if-rollback-discards-log-entries` — `what_if_retract`/`what_if_assert` roll back their transactions, so `_log` entries written during simulation never appear in `get_log` output.
- `_log-uses-parameterized-insert` — All column values pass through `%s` placeholders, so `action`, `target`, and `value` cannot introduce SQL injection even though they are free-form caller-supplied strings.
