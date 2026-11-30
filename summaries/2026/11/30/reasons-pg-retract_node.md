---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Function: retract_node in reasons/pg.py

## `retract_node` — PostgreSQL backend

### 1. Purpose

`PgApi.retract_node` is the PostgreSQL-native implementation of the "removal of a belief" operation in the Reason Maintenance System (RMS/TMS). A node that is *retracted* is forced to `truth_value = 'OUT'` (not believed), flagged in metadata, and timestamped, then the change is **propagated** through the dependency graph so any node whose justifications depended on it may also flip OUT (and nodes that were previously blocked by it via an outlist may flip back IN).

It exists to make retraction an atomic, SQL-transaction operation on a shared PostgreSQL store (no in-memory `Network` object), mirroring the file/JSON backend's retraction semantics so the CLI, API, and server layers can be backend-agnostic.

### 2. Contract

- **Precondition**: an open psycopg connection (`self.conn`) exists; `node_id` identifies a row in `rms_nodes` for `self.domain_id`.
- **Postcondition (success)**:
  - The node row has `truth_value = 'OUT'` (unless it already was), `metadata['_retracted'] = True`, optionally `metadata['retract_reason']`, and `retracted_at` / `updated_at` set to *now* (UTC).
  - A `retract` entry is appended to `rms_propagation_log` (only when it wasn't already OUT).
  - `_propagate` has run to fixpoint; downstream nodes' `truth_value` reflects the removal.
  - The transaction is committed.
- **Idempotency invariant**: Re-retracting a node that is already `OUT` **does not** invoke propagation and does **not** appear in the returned `changed`/`went_out` lists. It still refreshes `retracted_at`/`updated_at` and re-applies the metadata flags (subtle — see Error Handling/Assumptions).
- **Invariant**: `_retracted=True` in metadata is what prevents `_propagate`, `propagate()`, and `_compute_truth` paths from re-deriving the node back to IN. This flag is the "hard override" the TMS respects.
- **Authorization invariant**: the function does **not** check `access_tags` / `visible_to`. `retract_node` has no `visible_to` parameter, unlike `show_node` and friends.

### 3. Parameters

- `node_id: str` — primary key portion of the node (composite PK `(id, domain_id)`). If not present in this domain, raises `KeyError`.
- `reason: str = ""` — free-form string stored in `metadata['retract_reason']` and written to the propagation log as the value column (`reason or "OUT"`). Empty string means "no reason recorded"; it is *not* stored in metadata at all when empty (guard: `if reason:`).

No namespace resolution is performed here, unlike `add_node`/`add_justification`; `node_id` must already be fully qualified.

### 4. Return Value

Always returns a dict:

```python
{
  "changed":  [node_id] + went_out + went_in,   # or [] on no-op
  "went_out": [node_id] + went_out,             # or [] on no-op
  "went_in":  went_in,                          # or []
}
```

- **No-op (node already OUT)**: all three lists empty, even though metadata/timestamps were touched. Callers cannot distinguish "already retracted" from "nothing changed" from this dict.
- **Real retraction**: `node_id` is included in *both* `changed` and `went_out` because the node itself transitioned IN→OUT. Cascaded nodes land in `went_out` (IN→OUT) or `went_in` (OUT→IN).

Callers must tolerate that `changed` is not deduplicated at this layer (though `_propagate` should not list the node again) and that a no-op retraction reports zero changes.

### 5. Algorithm

1. Read `(truth_value, metadata)` for `(node_id, domain_id)`. `metadata` is `JSONB`, so psycopg may return it as `dict` or `str`; the code defends with `if isinstance(metadata, str): json.loads(...)`.
2. Mutate the in-memory metadata: set `_retracted=True`, add `retract_reason` if provided.
3. Compute `now` as `datetime.now(timezone.utc).isoformat(timespec="seconds")` (a `YYYY-MM-DDTHH:MM:SS+00:00` string — valid input for a `TIMESTAMPTZ` column).
4. **Early-out branch**: if `old_value == "OUT"`, UPDATE only `metadata`, `retracted_at`, `updated_at`, `commit()`, and return the all-empty result. No log entry, no propagation.
5. **Normal branch**: UPDATE to `truth_value='OUT'` plus metadata, `retracted_at`, `updated_at`; write `_log(cur, "retract", node_id, reason or "OUT")`.
6. Call `self._propagate(cur, node_id)`, which does a batched BFS over `_find_dependents`, recomputes truth for each dependent, and returns `(went_out, went_in)`. Any dependent whose metadata already has `_retracted=True` is skipped.
7. Close the cursor (exits `with`), commit, assemble and return the response.

The `_propagate` step is what makes the operation cascade: a derived node needs *some* valid justification (inlist IN and outlist all OUT); removing a prerequisite invalidates that justification, forcing it OUT, which in turn unblocks it from its own dependents' outlists, and so on.

### 6. Side Effects

- **Row update** on `rms_nodes`: `truth_value` (in the non-no-op path only), `metadata`, `retracted_at`, `updated_at`.
- **Insert** into `rms_propagation_log` via `_log` (only in the non-no-op path).
- **Cascaded updates** to dependent rows inside `_propagate`, plus additional `propagate` log rows for each flip.
- **Transaction commit** via `self.conn.commit()`. On the OUT branch, commit happens *inside* the cursor `with` block — legal in psycopg but a stylistic inconsistency worth noting; the transaction is still committed atomically.
- No network I/O, no files touched, no LLM calls.

### 7. Error Handling

- `KeyError(f"Node '{node_id}' not found")` — only structured error explicitly raised.
- `psycopg` exceptions (e.g. connection loss, constraint violations), `json.JSONDecodeError` if metadata is malformed, and any exception from `_propagate`/`_log` **propagate to the caller**. There is no `try/except` around the transaction, so a mid-flight failure leaves the transaction open; the caller is responsible for rolling back (the `__exit__` on `PgApi` rolls back only when leaving the class context manager with an exception).
- **Not raised but semantic**: the code assumes an OUT→OUT retraction should silently update timestamps but not log or propagate. It never validates that `metadata` is a dict after parsing. It assumes the node has no `_retracted` conflict — a node retracted elsewhere will still be overwritten (metadata coerced to dict, `_retracted` re-set to `True`).
- **Unenforced assumption**: no access-control check, so any caller with domain credentials can retract any node.

### 8. Usage Patterns

Typical flow (from higher-level API/CLI):

```python
api = PgApi(conninfo, domain_id)
try:
    result = api.retract_node("problem:foo", reason="superseded by bar")
    # result["changed"] contains node + cascaded nodes; result["went_out"] and
    # result["went_in"] give the split for UI/logging.
finally:
    api.close()
```

Caller obligations:
- Wrap in `try/finally` (or use `with PgApi(...)`) to rollback on propagation failure — `retract_node` itself only commits on the success path.
- Do not expect `retract_node` to be blocked by `access_tags`; enforce it at the API layer if needed.
- Treat an all-empty result as "no-op" (already OUT) rather than "your node was deleted".
- To reverse a retraction, call `assert_node`, which clears `_retracted` and sets `truth_value='IN'`.

`what_if_retract` uses the same propagation logic but always rolls back inside a `try/finally` — the pattern you'd normally imitate if you need transactional preview.

### 9. Dependencies

- `psycopg` (v3) via `self.conn.cursor()` — the whole method is psycopg-specific.
- `json` — serializing metadata into `JSONB`.
- `datetime` + `timezone` — UTC timestamps.
- Internal: `self._log` (writes to `rms_propagation_log`), `self._propagate` (BFS cascade; uses `_find_dependents`, `_compute_truth` in spirit, and honors `_retracted` metadata).
- Schema: relies on `rms_nodes.metadata JSONB`, `retracted_at TIMESTAMPTZ`, `updated_at TIMESTAMPTZ` (see `SCHEMA` and the migration loop in `init_db` that adds `retracted_at` if missing).

---

## Topics to Explore

- [function] `reasons/pg.py:_propagate` — The BFS cascade that turns one retraction into a graph-wide truth-value revision; the correctness of retract_node's returned `went_out`/`went_in` lives here.
- [function] `reasons/pg.py:assert_node` — The inverse operation; shows how `_retracted` metadata is treated as an explicit override and how to restore a belief.
- [function] `reasons/pg.py:what_if_retract` — Same cascade, but fully rolled back; useful reference for how `retract_node` could be made non-committing.
- [function] `reasons/pg.py:_compute_truth` — Determines what "IN via valid justification" actually means (inlist all IN AND outlist all OUT), which is what propagation invalidates.
- [file] `tests/test_pg.py` — Existing coverage of the PostgreSQL backend, including which idempotency/return-shape behaviors are actually asserted.

## Beliefs

- `retract-node-is-idempotent-for-out-nodes` — Calling `retract_node` on a node already in `OUT` returns empty `changed`/`went_out`/`went_in` and does not log or propagate.
- `retract-node-sets-retracted-metadata-flag` — `retract_node` sets `metadata["_retracted"] = True`, which `_propagate` and `propagate` honor as a hard skip so the node is not re-derived.
- `retract-node-propagates-through-justifications` — The `_propagate` call cascades truth-value changes; dependents of the retracted node in an ANTECEDENT list will go OUT, and dependents listing the retracted node as OUTLIST may flip back IN.
- `retract-node-updates-retracted-at-timestamp` — Both branches of `retract_node` set `retracted_at` and `updated_at` to a fresh UTC ISO-8601 string (seconds precision).
- `retract-node-bypasses-access-tag-checks` — Unlike `show_node`, `retract_node` takes no `visible_to` argument and performs no `access_tags` filtering; authorization must be enforced by callers.
- `retract-node-includes-self-in-went-out-and-changed` — On an actual retraction, the retracted node is placed in both the `went_out` and `changed` lists (but is absent from `went_in`).
