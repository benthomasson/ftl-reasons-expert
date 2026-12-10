---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: ensure_namespace in reasons/pg.py

# `ensure_namespace`

## Purpose

Ensures that a single **premise node** named `{namespace}:active` exists in the current domain. This node acts as a "trust anchor" for an imported agent's beliefs: it is a premise (`IN`, no justifications) whose role is to guard the rest of the namespace. Downstream, every non-premise node in that namespace is given an SL justification that includes `{namespace}:active` as an antecedent (see `add_node`, `import_agent`, `sync_agent`), so retracting or challenging the `:active` node cascades through the whole namespace.

The method is intentionally idempotent: it is safe to call every time a namespaced node is inserted.

## Contract

- **Precondition**: `self.conn` is an open psycopg3 connection; `self.domain_id` is set; `namespace` is a bare identifier (no trailing `:active`, non-empty, no delimiters that would collide with other ids). None of these are type-enforced.
- **Postcondition (success)**:
  - A row exists in `rms_nodes` with `id = f"{namespace}:active"`, `domain_id = self.domain_id`, `truth_value = 'IN'`, `metadata = {"agent": namespace, "role": "agent_premise"}`.
  - The row has **no** `rms_justifications` rows, which `_compute_truth` treats as a premise (returns `"IN"`).
  - If the row was inserted on this call, an `rms_propagation_log` entry `("add", active_id, "IN")` is also written.
- **Idempotency**: Repeated calls return `created=False` and make no writes.
- **Atomicity**: On the insert path, the node + log entry are committed together at the end. On the already-exists path, the method **does not call `self.conn.commit()`** (see *Error Handling & Caveats*).

## Parameters

| Parameter | Type | Meaning | Edge cases |
|---|---|---|---|
| `self` | `PgApi` | The database-backed API instance | `self._owns_conn` irrelevant here — commit is always on `self.conn` |
| `namespace` | `str` | Bare agent name, used as a prefix for the id and embedded in the node text | Empty string → id `":active"`; containing `:` → creates ambiguous namespacing; not validated. `:active` suffix is appended unconditionally |

The function trusts `namespace` verbatim—it does **not** escape, trim, or reject unusual values.

## Return Value

A dict `{"namespace": str, "active_node": str, "created": bool}`:

- `namespace` — echoed back.
- `active_node` — the fully-qualified id `f"{namespace}:active"`.
- `created` — `True` iff an INSERT actually occurred.

Callers in the current codebase (`add_node`, `import_agent`, `sync_agent`) **ignore the return value**; the boolean exists for external callers who want to know whether they "jump-started" the namespace.

## Algorithm

1. Compute `active_id = f"{namespace}:active"`; take `now = datetime.now().isoformat(timespec="seconds")`.
2. Open a cursor and `SELECT 1 FROM rms_nodes WHERE id = %s AND domain_id = %s` on `(active_id, self.domain_id)`.
3. **If a row exists** → return `{created: False}` immediately from inside the `with`-cursor block. The cursor closes; **`commit()` is skipped**.
4. **Otherwise**:
   - Build `metadata = {"agent": namespace, "role": "agent_premise"}`.
   - `INSERT INTO rms_nodes (id, domain_id, text, source, date, metadata, truth_value) VALUES (..., '', <now>, <json>, 'IN')` with text `"Agent '{namespace}' beliefs are trusted"`.
   - Call `self._log(cur, "add", active_id, "IN")`.
5. Leave the `with` block (cursor closed) and `self.conn.commit()`.
6. Return `{created: True}`.

## Side Effects

- **Insert** into `rms_nodes` (only when missing).
- **Insert** into `rms_propagation_log` via `_log` (only when inserting).
- **Explicit `COMMIT`** on `self.conn` — only on the insert path.
- **No in-memory state** is kept: truth is not recomputed and no propagation is triggered because inserting a premise cannot flip any existing node.

## Error Handling

- **No try/except**. Any `psycopg` exception propagates to the caller (e.g. `OperationalError` on connection failure).
- **Race condition**: Two concurrent calls with the same namespace can both pass the `SELECT` and race on `INSERT`. The `rms_nodes` primary key is `(id, domain_id)`, and there is **no `ON CONFLICT DO NOTHING`** clause here, so the loser raises `psycopg.errors.UniqueViolation`. This method is not safe without external serialization.
- **Early-return path leaves the transaction open.** Because psycopg3 defaults to `autocommit=False`, the `SELECT` starts a transaction and the early `return` skips `commit()`. In the current callers this is masked by their own later `self.conn.commit()`; a standalone call on an otherwise idle connection leaves an idle-in-transaction session. This is a subtle inconsistency with the rest of the class, which either commits or rolls back on every path.
- **Naive local time.** `now` uses `datetime.now().isoformat()`, not `datetime.now(timezone.utc)` as in `init_db`, `_add_node_raw`, `set_metadata`, etc. The `date` column therefore stores local time for namespace premise nodes, unlike nearly every other write in the file.
- **`namespace` not validated.** Empty string creates `id = ":active"`; a value containing `:` breaks `list_namespaces`'s `id LIKE '%:active'` heuristics.

## Usage Patterns

- **`add_node(..., namespace=...)`**: If the caller passes a namespace, `add_node` prefixes the node id (if not already prefixed), calls `ensure_namespace(namespace)` to guarantee the trust anchor exists, and then injects `{namespace}:active` into the antecedents of each SL justification. This makes `ensure_namespace` a **precondition dependency** for namespaced adds.
- **`import_agent` / `sync_agent`**: Called at the very top before any claim is inserted, so that downstream `_validate_refs` and `_compute_truth` find a target for the `{namespace}:active` antecedent.
- **Caller obligations**:
  - Pass a bare namespace (no `:active` suffix).
  - Do not rely on the method to be concurrency-safe; if multiple writers may touch the same namespace, wrap the whole namespaced import in an advisory lock, or insert with `ON CONFLICT DO NOTHING` at the call site.
  - Do not assume that a missing `commit` on the `created=False` path is a bug you can fix without considering the outer transaction (they intentionally pack everything into one commit).

## Dependencies

- `self.domain_id` — resolved tenant/primary key component.
- `self.conn.cursor()` — psycopg3 cursor context manager (closes cursor, does **not** commit).
- `self._log` — writes to `rms_propagation_log`; requires the enclosing transaction to eventually commit.
- `datetime.now().isoformat(timespec="seconds")` — used for the `date` field.
- `json.dumps` — for the metadata column (JSONB).
- Schema objects from `SCHEMA` in the same module: `rms_nodes`, `rms_propagation_log`, plus the column `metadata JSONB` and `truth_value` CHECK constraint that permits only `'IN'`/`'OUT'` (so `'IN'` here is safe).

## Topics to Explore

- [function] `reasons/pg.py:add_node` — The primary caller; shows how `ensure_namespace` is used as an antecedent in namespaced justifications and how ids are prefixed.
- [function] `reasons/pg.py:_log` — The downstream audit trail that `ensure_namespace` writes to; useful for understanding propagation/audit semantics.
- [function] `reasons/pg.py:list_namespaces` — Read-side counterpart that reverses the `:active` suffix and quantifies per-namespace belief counts.
- [general] `namespace-trust-revocation` — How a caller can turn a namespace off (`retract_node(namespace:active)` or the `:inactive` switch in `import_agent`) and what cascade it triggers.
- [file] `tests/test_pg.py` — Existing tests; check whether the idempotency and the missing-commit-on-exists-path behaviors are actually covered.

## Beliefs

- `ensure-namespace-is-idempotent` — Calling `ensure_namespace` twice with the same namespace produces exactly one `rms_nodes` row; the second call returns `{"created": False}`.
- `namespace-node-has-role-agent-premise` — The inserted node carries `metadata = {"agent": <namespace>, "role": "agent_premise"}` and `truth_value = 'IN'`.
- `namespace-premise-has-no-justifications` — The created node has no `rms_justifications` rows, so `_compute_truth` returns `"IN"` (premise default).
- `ensure-namespace-has-no-concurrency-guard` — Because there is no `ON CONFLICT` clause and the primary key is `(id, domain_id)`, two concurrent inserts of the same namespace can raise `psycopg.errors.UniqueViolation`.
- `already-exists-path-skips-commit` — The early return path (`created=False`) does not call `self.conn.commit()`, leaving the read transaction open for psycopg3's default `autocommit=False` connections.
- `ensure-namespace-uses-naive-local-time` — The `date` column for the `:active` node is written with `datetime.now().isoformat()` (naive local time), unlike most other writes in `PgApi` which use `datetime.now(timezone.utc)`.
