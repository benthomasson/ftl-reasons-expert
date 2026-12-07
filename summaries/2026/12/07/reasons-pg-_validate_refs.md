---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: _validate_refs in reasons/pg.py

## `PgApi._validate_refs(cur, justifications)`

### Purpose

Enforces **referential integrity for justification references at write time**. Justifications store `antecedents` and `outlist` as JSONB arrays, not as foreign keys, so the database itself will happily accept a justification that references nodes that do not exist in the tenant's domain. `_validate_refs` is the application-level guard that prevents dangling references from entering the network via `add_node` and `add_justification`.

It exists because the only real FK in the schema is `rms_justifications.(node_id, domain_id) → rms_nodes.(id, domain_id)`. The *values inside* `antecedents`/`outlist` are opaque to Postgres, so nothing else catches typos, namespace mistakes, or cross-domain leaks.

### Contract

**Preconditions**
- `self.domain_id` is set to a stringified UUID (matches the `domain_id` column type in practice; Postgres will cast the string).
- `cur` is an *open* psycopg v3 cursor on the same connection/transaction the caller intends to commit. The function issues a `SELECT`, so the cursor must not be in a failed state.
- Each element of `justifications` is a mapping with **both** keys `"antecedents"` and `"outlist"` and both values are iterables of strings (typically `list[str]`).
- The `rms_nodes` table exists (i.e., `init_db` was run or the schema already exists) with the composite PK `(id, domain_id)`.

**Postconditions (success)**
- No state change to the database.
- Returns `None`.
- Every ID referenced by the supplied justifications exists as a row in `rms_nodes` for `self.domain_id`.

**Postconditions (failure)**
- Raises `KeyError` naming the missing IDs. No writes happened (this method itself performs none, and its callers place it before any INSERT/UPDATE of the affected rows), so the surrounding transaction can still be safely rolled back or abandoned.

**Invariant established**
After `add_node`/`add_justification` returns successfully, every antecedent/outlist reference in that write points to an existing node in the same domain.

### Parameters

| Name | Type | Meaning |
|------|------|---------|
| `cur` | psycopg cursor | Open cursor used to run the existence `SELECT`. Must be the same cursor whose transaction will commit the subsequent inserts. |
| `justifications` | `list[dict]` | One dict per justification clause. Each dict is expected to contain `"antecedents"` and `"outlist"` (both are `list[str]` consumed via `.update()`). The `"type"` and `"label"` keys are ignored. |

Edge cases:
- Empty list, or all dicts have empty antecedents **and** empty outlist → `all_ids` is empty → early return, no query.
- Duplicate IDs across clauses → deduped by the set.
- IDs are matched by **exact string equality**. `"ns:foo"` and `"foo"` are different references; namespace handling happens *before* this call (in `add_node`/`add_justification`) via prefix rewriting.
- **Not enforced by types**: the caller's `justifications` dicts may be missing a key (→ `KeyError` on `j["antecedents"]`) or have `antecedents=None` (→ `TypeError` in `set.update`).

### Return value

Returns `None` implicitly. It is a pure validator — the only observable outcome is a raise vs. a no-op.

### Algorithm

1. Build `all_ids = set()`.
2. For every justification dict `j`:
   - `all_ids.update(j["antecedents"])`
   - `all_ids.update(j["outlist"])`
3. If `all_ids` is empty, return immediately (avoids a pointless round trip).
4. Execute a single batched existence query:
   ```sql
   SELECT id FROM rms_nodes WHERE domain_id = %s AND id = ANY(%s)
   ```
   with `(self.domain_id, list(all_ids))`. `ANY(%s)` with a Python list is psycopg's array-bind — one round trip for the entire set.
5. Materialize `found = {row[0] for row in cur.fetchall()}`.
6. `missing = all_ids - found`.
7. If `missing` is non-empty, raise `KeyError("Referenced nodes do not exist: " + ", ".join(sorted(missing)))`.

Note the query does **not** filter on `truth_value`, `metadata`, or access tags — "existence" means "row present in this domain," full stop. A retracted (`OUT`) node is a valid antecedent reference; a node with `_retracted` metadata is valid too.

### Side effects

- **One SELECT** on the supplied cursor. No `INSERT`, `UPDATE`, `DELETE`, `COMMIT`, or `ROLLBACK`.
- No mutation of `justifications` or `self`.
- Because it runs inside the caller's transaction and only reads, a raise here does *not* poison the Postgres transaction (the statement succeeded; the exception is raised after `fetchall()`), so callers may catch the `KeyError` and continue using the connection without a rollback. In practice, though, `add_node`/`add_justification` let it propagate, so the caller-facing behavior is "raise and abort the operation."

### Error handling

- **`KeyError`** — raised explicitly when any referenced ID is missing. The message lists IDs sorted for deterministic output (assumes all IDs are comparable strings; mixed types would raise `TypeError` inside `sorted`).
- **`KeyError`** — also possible from `j["antecedents"]`/`j["outlist"]` if the caller hands in malformed dicts; the error would be indistinguishable from the "missing refs" `KeyError` at the type level.
- **DB errors** (connection lost, permission, undefined table) propagate from `cur.execute`/`fetchall` unchanged.
- This function does **not** swallow any errors and does **not** guarantee rollback — that's the caller's/context-manager's job.

### Usage patterns

Two in-file call sites:

- `add_node` — after namespace rewriting and after injecting the implicit `namespace:active` antecedent, but **before** `_add_node_raw`. Note this means the node being added does not yet exist; a justification that references the node's own ID would fail validation.
- `add_justification` — before inserting the new justification rows.

Deliberately *not* called from:
- `_add_node_raw` (the docstring explicitly says the caller is responsible for reference validation).
- `import_json`, `import_beliefs`, `import_agent`, `sync_agent` — these bypass `_validate_refs` through `_add_node_raw`, so imported data is not checked for dangling antecedents/outlist entries at import time. If those callers want the invariant, they must call `_validate_refs` themselves or accept dangling refs (which are handled tolerantly: `_compute_truth` treats a missing reference as `OUT`, so the effect is the justification never fires rather than a crash).
- `summarize` — performs an ad-hoc existence check on `over` inline instead of reusing this helper.

Caller obligations:
1. Only call with a cursor whose transaction you intend to commit as part of the same operation.
2. Handle the `KeyError` (e.g., surface as a domain error) or let the enclosing `PgApi` context manager roll back.
3. Do not rely on this to validate the *current* node's existence — only its outbound references.

### Dependencies

- `self.domain_id` (set in `__init__`), expected to be a UUID-parsable string.
- `rms_nodes` table and its composite PK `(id, domain_id)` from `SCHEMA`.
- psycopg v3 cursor semantics: `%s` placeholder with `ANY(list)` array binding, default tuple-row output (`row[0]`).
- **Assumption not enforced by type system**: the cursor must be configured with default tuple rows. If someone constructs `PgApi` with a connection whose `row_factory` is `dict_row` (imported at the top of the file), `row[0]` would raise `KeyError` instead of a missing-node error, silently misreporting the failure mode.

## Topics to Explore

- [function] `reasons/pg.py:PgApi._add_node_raw` — The insertion helper that deliberately **skips** reference validation; understanding its contract clarifies why import paths can create dangling references.
- [function] `reasons/pg.py:PgApi._compute_truth` — Shows how references that *do* turn out to be missing are treated (`truth_cache.get(a, "OUT")`), i.e., the tolerant fallback that makes dangling refs non-fatal downstream.
- [file] `reasons/pg.py` — Explore the `SCHEMA` block: the only true foreign key is `rms_justifications.(node_id, domain_id)`, explaining why JSONB reference validation must live in Python.
- [general] `pg-import-validation-gap` — Trace whether `import_json`, `import_beliefs`, `import_agent`, and `sync_agent` intentionally bypass `_validate_refs`; determine whether dangling refs in imported networks are a supported scenario or a latent bug.
- [general] `psycopg-transaction-semantics` — Understand why a Python-level `KeyError` raised *after* a successful `SELECT` leaves the transaction usable (no rollback needed) but a database-level error would not.

## Beliefs

- `validation-omitted-from-import-paths` — `_validate_refs` is called only by `add_node` and `add_justification`; all `_add_node_raw`-based import paths (`import_json`, `import_beliefs`, `import_agent`, `sync_agent`) skip reference validation entirely.
- `validate-refs-requires-domain-scoped-lookup` — The existence check is scoped to `self.domain_id`, so a reference to a node that exists only in another domain is treated as missing.
- `validate-refs-does-not-check-self` — Because it runs before the new node is inserted, a justification that references the node being created will fail validation in `add_node`.
- `validate-refs-ignores-truth-value` — The existence query filters only on `id` and `domain_id`; `OUT`/retracted nodes are considered valid reference targets.
- `validate-refs-raises-keyerror-not-domain-error` — On failure it raises Python's built-in `KeyError` with a comma-joined, sorted list of missing IDs; no custom exception type is defined.
- `validate-refs-assumes-tuple-rows` — The code indexes rows as `row[0]` and will misbehave if the cursor is configured with `dict_row` (which the file imports but does not apply by default).
