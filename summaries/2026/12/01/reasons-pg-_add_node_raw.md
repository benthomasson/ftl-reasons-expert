---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: _add_node_raw in reasons/pg.py

# `_add_node_raw` — Low-level node insertion helper

## Purpose

`_add_node_raw` is a **private, in-transaction primitive** for inserting a node and its justifications into the PostgreSQL-backed belief network. It exists as a shared implementation detail between three very different callers:

- `add_node` — the public "add a belief" API, which does full validation, ref-checking, and access-tag inheritance *around* this call.
- `import_json` / `import_beliefs` — bulk importers that walk inputs in topological order, then hand off every node to this helper.
- `import_agent` / `sync_agent` — agent-mirroring code that creates prefixed nodes and infrastructure pseudo-nodes (`agent:inactive`) using the same insert path.

It is deliberately **raw**: it does not commit, does not validate references, and does not inherit access tags. Those concerns are pushed onto the caller. This keeps the primitive small and lets each caller choose its own trade-offs (e.g. bulk imports rely on topological ordering in lieu of `_validate_refs`, and skip inheritance).

## Contract

**Preconditions (caller obligations):**
- `cur` is an open `psycopg` cursor inside an active, uncommitted transaction owned by the caller.
- `node_id` is unique within `self.domain_id` (composite PK `(id, domain_id)`).
- All `antecedents` / `outlist` IDs referenced by `justifications` either already exist in `rms_nodes` **or** the caller accepts that they will evaluate as `OUT` inside `_compute_truth` (see closed-world note below).
- Each justification dict's `type` is `"SL"` or `"CP"` (enforced by DB `CHECK`, not by Python).
- `metadata` (if provided) is `json.dumps`-serializable.
- If access-tag inheritance is desired, the caller must call `_inherit_access_tags` afterwards (as `add_node` does).

**Postconditions:**
- One row exists in `rms_nodes` for `(node_id, domain_id)` with `truth_value` set to either `"IN"` (no justifications) or the value returned by `_compute_truth`.
- Zero or more `rms_justifications` rows exist for `node_id`.
- One `rms_propagation_log` row exists with action `"add"`.
- A `truth` string (`"IN"` or `"OUT"`) is returned.

**Invariants the helper does *not* establish:**
- Reference validity of antecedent/outlist contents — JSONB arrays have no FK constraint.
- Access-tag consistency — the caller must propagate tags from antecedents.
- Absence of duplicate `node_id` — duplicate insert raises an `IntegrityError`.

## Parameters

| Name | Type | Notes |
|------|------|-------|
| `cur` | `psycopg.Cursor` | Caller-owned. No context manager is entered. |
| `node_id` | `str` | Composite primary-key component. |
| `text` | `str` | Required (`NOT NULL`). |
| `justifications` | `list[dict] \| None` | Each dict must contain `"type"` (`"SL"`/`"CP"`); `"antecedents"`, `"outlist"`, `"label"` are optional and default to `[]`, `[]`, `""`. An empty list is treated identically to `None` — both meaning "premise". |
| `source` | `str` | Default `""`. |
| `source_url` | `str` | Default `""`. |
| `source_hash` | `str` | Default `""`. |
| `date` | `str` | Falsy value (incl. `""` or `None`) is **silently replaced** by the current UTC timestamp. This means **empty dates cannot be persisted** through this helper. |
| `metadata` | `dict \| None` | `None` becomes `{}`. Serialized with `json.dumps`. |
| `created_at` | `str` | Falsy → current UTC ISO timestamp. |
| `updated_at` | `str` | Falsy → equals `ts_created`. |

**Un-typed assumptions the type system does not enforce:**
- `justifications[i]["type"]` is one of `"SL"` / `"CP"`.
- `justifications[i]["antecedents"]` and `["outlist"]` are iterables of strings (listable).
- `metadata` is a JSON-compatible dict (not a pre-serialized JSON string — otherwise you get double-encoding).
- Antecedents that don't exist yet will be evaluated as `"OUT"` by `_compute_truth`.

## Return Value

Returns `truth` as a string:

- `"IN"` — if no justifications were supplied (node is a **premise**, unconditionally asserted).
- `"OUT"` — if `_compute_truth` found no valid justification (i.e. every SL is missing an IN antecedent or has a non-OUT outlist blocker).
- `"IN"` — if `_compute_truth` found at least one justification fully satisfied.

The caller typically forwards this to its own return dict (see `add_node`) or discards it (importers call `propagate()` later to reconcile).

**Exception path:** no rollback is performed. If any `cur.execute` raises (duplicate key, missing FK, CHECK violation, JSON serialization, etc.), the cursor is left in the aborted state and **the caller must rollback** before reusing the connection.

## Algorithm

1. **Cache context** — `pid = self.domain_id`, capture `now_ts` exactly once for all timestamp defaults.
2. **Resolve default columns**:
   - `now = date or now_ts.isoformat(...)` — if `date` is empty/None, uses current UTC. Note the same value is *not* used for `created_at`.
   - `meta = metadata or {}`.
   - `ts_created = created_at or now_ts.isoformat(...)`.
   - `ts_updated = updated_at or ts_created`.
3. **Insert node row** — INSERT into `rms_nodes` with the schema default `truth_value = 'IN'`. The truth value is intentionally *not* set here; it will be patched in step 5.
4. **Insert justifications (if any)** — for each dict, `j["type"]` is read directly (a missing key raises `KeyError`); `antecedents`/`outlist`/`label` use `.get()` with sensible defaults.
5. **Compute truth** — if `justifications` is truthy, `_compute_truth(cur, node_id)` reads back the justifications and their referenced nodes' current truth values. Otherwise truth is hard-coded `"IN"`.
6. **Patch truth_value** — single `UPDATE … SET truth_value = %s WHERE id = %s AND domain_id = %s`.
7. **Log** — `self._log(cur, "add", node_id, truth)` inserts a row into `rms_propagation_log`.
8. **Return truth.**

Note: because of step 3 + step 6, the row exists momentarily with `truth_value='IN'` even for nodes that will end up `OUT`. This is invisible outside the transaction.

## Side Effects

- **DB writes** (all on caller's transaction):
  - `rms_nodes` — one INSERT, one UPDATE.
  - `rms_justifications` — zero or more INSERTs.
  - `rms_propagation_log` — one INSERT.
- **No external I/O** beyond the SQL connection.
- **No in-memory state change** on `self`.
- **No access-tag inheritance** — `_inherit_access_tags` must be called separately.

## Error Handling

This function *propagates* all DB errors; it does not catch or translate them.

- `psycopg.errors.UniqueViolation` — duplicate `(node_id, domain_id)`.
- `psycopg.errors.ForeignKeyViolation` — a justification row references a `node_id` that doesn't exist (only about the justifications *owner*, not antecedent contents).
- `psycopg.errors.CheckViolation` — `type` not in `('SL','CP')`.
- `KeyError` — `justifications[i]` missing `"type"`.
- `TypeError` — `metadata` not JSON-serializable, or `json.dumps` called on non-serializable antecedent elements.
- `psycopg.errors.NullValueViolation` — `text` is `None` (DB `NOT NULL`).

After any of these, the caller must `rollback()` the surrounding transaction — but note that `add_node` wraps this in `with self.conn.cursor()` blocks and only commits on success, so the abort propagates naturally. `import_json` the same.

## Usage Patterns

**Pattern A — `add_node` (validated single insert):**
```python
# caller already: checked existence, called _parse_justifications,
#                 applied namespace prefixing, called _validate_refs
truth = self._add_node_raw(cur, node_id, text, justifications=…, …)
self._inherit_access_tags(cur, node_id, justifications)
```

**Pattern B — `import_json` / `import_beliefs` (topologically ordered bulk):**
```python
# Nodes visit callees only after their imported deps are already in the DB.
self._add_node_raw(cur, nid, text, justifications=justs, …)
# No _validate_refs, no _inherit_access_tags; caller runs propagate() later.
```

**Pattern C — agent mirroring (`import_agent`/`sync_agent`):**
```python
# used for infra pseudo-nodes like "agent:inactive" and for prefixed claims
self._add_node_raw(cur, node_id, text, justifications=justs, …)
```

**Caller contract summary:** if you call `_add_node_raw` you own:
1. the transaction boundary (`commit`/`rollback`),
2. reference validation (either via `_validate_refs` or topological invariant),
3. access-tag inheritance (via `_inherit_access_tags`),
4. any duplicate-ID friendly error messaging.

## Dependencies

- `json` — `json.dumps` for metadata / antecedents / outlist.
- `datetime.datetime`, `datetime.timezone` — UTC default timestamps.
- `psycopg` (via a caller-supplied cursor).
- `self.domain_id` — set in `__init__` as a string form of the UUID.
- `self._compute_truth` — reads justifications back from `rms_justifications` and reference truth values from `rms_nodes`; uses closed-world default `"OUT"` for unknown antecedent IDs (so a missing antecedent fails the SL, while a missing outlist entry *passes* the outlist check).
- `self._log` — writes the `"add"` propagation-log row.

---

## Topics to Explore

- [function] `reasons/pg.py:_compute_truth` — Read after `_add_node_raw` to understand why missing antecedent IDs fail SL justifications while missing outlist IDs pass them.
- [function] `reasons/pg.py:add_node` — Canonical caller showing validation + inheritance wrapped around `_add_node_raw`.
- [function] `reasons/pg.py:_inherit_access_tags` — The step `_add_node_raw` explicitly skips; explore how tags propagate upward from antecedents.
- [function] `reasons/pg.py:_validate_refs` — The check `_add_node_raw` omits, and which only the public mutation method performs.
- [file] `reasons/pg.py` — The `SCHEMA` constant defines the CHECK/FK/PK constraints that actually enforce what `_add_node_raw` doesn't.

## Beliefs

- `add-node-raw-does-not-commit` — `_add_node_raw` never commits or rolls back; the caller owns the transaction boundary.
- `add-node-raw-skips-ref-validation` — The helper inserts justification rows without verifying that antecedent/outlist IDs exist; callers must use `_validate_refs` or topological ordering.
- `premise-nodes-are-IN-at-creation` — Nodes with an empty/`None` justification list skip `_compute_truth` and are assigned `"IN"` directly.
- `empty-date-is-replaced-by-timestamp` — A falsy `date` argument (including the default `""`) is silently replaced with the current UTC ISO timestamp, so empty dates cannot be persisted through this helper.
- `raw-insert-then-update-truth` — Rows are inserted with the schema-default `truth_value='IN'` and then updated to the computed value by a second statement within the same transaction.
- `missing-antecedent-evaluates-as-OUT` — Inside `_compute_truth`, referenced IDs absent from `rms_nodes` are treated as `"OUT"`, causing SL justifications to fail.
