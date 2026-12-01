---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: import_agent in reasons/pg.py

## `import_agent` — `PgApi.import_agent` (reasons/pg.py)

### 1. Purpose

`import_agent` bulk-imports another agent's (or external source's) belief set into the current `PgApi` domain under a **namespaced prefix**, while wiring up a **kill switch** so that the entire imported belief set can be deactivated atomically by retracting a single node. It is the "cold import" counterpart to `sync_agent` (which supports update/remove of an already-imported agent) and to `import_json` / `import_beliefs` (which import without a native namespacing/kill-switch mechanism).

The namespacing + kill-switch design lets a host network treat an external agent's claims as conditional: an imported claim is only `IN` when both (a) its own justifications are satisfied within the prefix and (b) the agent is marked active.

### 2. Contract

**Preconditions (not enforced by type system — the caller normalizes first):**

- `agent_name` is a string usable as a node-ID prefix and does not collide with an existing namespace prefix used for other purposes. `ensure_namespace` will create `{agent_name}:active` even if the agent already had a differently-shaped namespace.
- Each item of `claims` is a dict with at least:
  - `id: str` — unprefixed claim ID
  - `text: str`
  - `raw_justifications: list[dict]` — each with `type` (`'SL'`/`'CP'`), `antecedents: list[str]`, `outlist: list[str]`, optional `label`
  - `is_out: bool`
  - optional `metadata`, `source`, `source_url`, `source_hash`, `date`
- Each item of `nogoods` is a dict with `id`, `nodes: list[str]` (unprefixed), optional `discovered`, `resolution`.
- Claim `id`s are unique within `claims` (topo sort assumes this).

**Postconditions:**

- Namespace `{agent_name}:active` exists as a premise (created by `ensure_namespace`).
- `{agent_name}:inactive` exists as a derived node whose truth is `IN` iff `{agent_name}:active` is `OUT`.
- Every claim that did not already exist is present as `{agent_name}:{claim_id}` with prefixed justifications; `{agent_name}:inactive` is appended to every outlist.
- Truth values have been propagated to a fixpoint (twice if any premise needed post-propagation retraction).
- Nogoods have been imported with prefixed node IDs.

**Invariants:**

- Idempotent w.r.t. existing node IDs: a claim whose prefixed node ID already exists is **skipped, not updated**. (Contrast `sync_agent`, which updates in place.)
- Retracting `{agent_name}:active` retracts the entire imported belief set (see algorithm).
- `claims_propagated` in the return value is meaningless — always `0` (hardcoded).

### 3. Parameters

| Param | Meaning | Edge cases |
|---|---|---|
| `agent_name` | Namespace prefix / namespace identity | Must be non-empty; used verbatim as prefix (`f"{agent_name}:"`). No validation or sanitization. |
| `claims` | Pre-normalized claim dicts (see contract) | Must be topo-sortable; if empty, `_topo_sort_claims` returns `[]` and `imported=0`. |
| `nogoods` | Pre-normalized nogood dicts | Filtered by `_import_agent_nogoods`: requires ≥2 valid prefixed nodes or is silently dropped. |
| `source_path` | String recorded in `metadata["imported_from"]` and passed as `source` for the kill-switch node. | Not interpreted as a filesystem path here. |

### 4. Return Value

A dict:

```
{
  "agent": agent_name,
  "prefix": f"{agent_name}:",
  "active_node": f"{agent_name}:active",
  "created_premise": bool,        # True iff {agent}:inactive was created in THIS call
  "claims_imported": int,
  "claims_skipped": int,          # claim node IDs already present
  "claims_retracted": int,        # premises retracted after propagation
  "claims_propagated": 0,         # hardcoded
  "nogoods_imported": int,        # from _import_agent_nogoods
}
```

Note the name `created_premise` refers to the **kill-switch node** (`{agent}:inactive`), not the `active` premise, even though the `active` premise is the one that behaves like a premise. It is `True` only when the `inactive` node did not previously exist.

Caller must treat `created_premise == False` as "kill switch already wired up"; combining with `claims_imported == 0 && claims_skipped > 0` indicates a fully redundant re-import.

### 5. Algorithm

1. **Lazy import** `_topo_sort_claims` from `.import_agent` (avoids a circular-import at module load).
2. Compute `prefix = f"{agent_name}:"`, `active_id`, `inactive_id`.
3. **`self.ensure_namespace(agent_name)`** — creates `{agent_name}:active` as a premise (truth `IN`, `metadata.role = "agent_premise"`) if missing, and commits.
4. **Kill-switch creation (guarded by existence check).** If `{agent_name}:inactive` is missing, insert it via `_add_node_raw` with a single SL justification:
   `{"antecedents": [], "outlist": [active_id]}`.
   Because `_compute_truth` requires *all* outlist nodes to be `OUT` and *all* antecedents (empty list = vacuously) to be `IN`, this node is:
   - `OUT` when `active_id` is `IN` (agent active → kill switch off),
   - `IN` when `active_id` is `OUT` (agent inactive → kill switch on).
   `created_premise` reflects whether we inserted it.
5. `commit()`.
6. **Topo sort** claims so antecedents are added first (`_topo_sort_claims`).
7. Fetch the existing set of node IDs for this domain (one query, into memory).
8. For each claim in topo order:
   - Compute `node_id = prefix + claim["id"]`.
   - If `node_id` in `existing`: `skipped += 1`, continue (no update).
   - Build `justs` by prefixing each antecedent and outlist entry, **and prepending `inactive_id` to every outlist.** This is the gating mechanism: a claim can only be `IN` when the kill switch is `OUT` (i.e., agent is active).
   - If `claim["raw_justifications"]` is empty, synthesize one SL justification with `antecedents=[]` and `outlist=[inactive_id]`, making the claim act like a gated premise.
   - Merge metadata with `agent`, `original_id`, `imported_from`.
   - `_add_node_raw(...)` — inserts node + justifications, computes initial truth, logs `add`.
   - Add `node_id` to `existing` (in-memory, no re-query).
   - Handle `is_out`:
     - **Premise + OUT** → defer: append to `retract_after` (must wait until after propagation because a retracted premise with no justifications would not be recomputed by `propagate()`; deferring also lets the derived network settle first and then cascade the correct value).
     - **Derived + OUT** → mark `truth_value='OUT'` and merge `metadata['_retracted']=true` **immediately**. Safe because `propagate()` skips nodes with `_retracted` in metadata.
9. `commit()`, then `self.propagate()` — recomputes all derived nodes to a fixpoint (missing antecedent/outlist references are treated as `OUT`).
10. For each node in `retract_after`: set `truth_value='OUT'`, merge `_retracted`, log `retract`, count. `commit()`, `propagate()` again to cascade.
11. `_import_agent_nogoods(prefix, nogoods)` — filters nogoods to ≥2 existing prefixed nodes, prefixes the ID, inserts if absent, commits internally.
12. Return the summary dict.

### 6. Side Effects

- Multiple DB mutations across several transactions: node insert, justification insert, propagation log entries (`add`, `retract`, `propagate`, `recompute`), `truth_value` updates, metadata updates.
- Multiple `commit()` calls and two `propagate()` calls (each of which commits internally).
- `_import_agent_nogoods` performs its own commit and inserts rows into `rms_nogoods`.
- If a claim references an antecedent/outlist node that will never exist, the reference is stored in `rms_justifications` JSONB without FK enforcement (schema has no FK on JSONB contents); `_compute_truth` will treat it as `OUT`.

### 7. Error Handling

No `try/except`. Failures propagate:

- `psycopg` errors from any `cur.execute` (FK violation on `rms_justifications` only fires for `node_id`, not for antecedents; `_add_node_raw` also runs `SELECT`/`UPDATE`).
- `KeyError` if a claim is missing `id`, `text`, `raw_justifications`, or `is_out`, or if a raw justification lacks `type`/`antecedents`/`outlist`.
- `ValueError`/`TypeError` if `claims` is not iterable of dicts, or `agent_name` is unhashable.
- Errors from `_topo_sort_claims` (e.g. cyclic dependencies).
- `ImportError` from the lazy import if `.import_agent` is broken.

There is **no rollback handler** — if a call fails mid-import, prior commits remain. Caller must clean up or re-run after fixing input. The function does not raise on dangling antecedent references; it silently stores them and relies on the `outlist`/antecedent semantics to make truth `OUT`.

### 8. Usage Patterns

Typical call:

```python
api.import_agent(
    agent_name="claude",
    claims=parsed_claims,        # from import_agent._normalize_* helpers
    nogoods=parsed_nogoods,
    source_path=".claude/beliefs.md",
)
```

Caller obligations:
- **Normalize first.** Do not pass raw markdown/JSON — this function assumes `claims`/`nogoods` already have the keys above.
- **Do not call to update** — use `sync_agent` for that. `import_agent` skips existing nodes.
- **Kill switch control** is done by `retract_node(active_id)` / `assert_node(active_id)`; callers should not manually toggle `inactive_id`. Retracting `{agent}:active` makes the whole imported set `OUT` via propagation.
- **Rebuild** requires deleting the namespace first (`{agent}:*`), otherwise a re-import is a no-op.
- Idempotency is at the *node ID* level only — if the source text changed but the ID did not, nothing is updated.

### 9. Dependencies

Internal:
- `PgApi.ensure_namespace` — creates `{agent}:active`.
- `PgApi._add_node_raw` — low-level node + justification insert with truth computation.
- `PgApi._log` — propagation log.
- `PgApi.propagate` / `PgApi._propagate` / `PgApi._compute_truth` — truth fixpoint.
- `PgApi._import_agent_nogoods` — nogood insertion.
- `reasons.import_agent._topo_sort_claims` — topological ordering of claims (lazy import).

External:
- `psycopg` v3 — DB driver.
- `json` — for metadata updates.
- `datetime` (indirectly via `_add_node_raw`, `_log`).

### Assumptions Not Enforced by Types

- `claim["raw_justifications"]` is **always present** (not `.get()`), so a claim dict without it raises `KeyError`.
- `claim["is_out"]` is always present.
- Claim IDs are safe to embed in a node ID string; no escaping is applied beyond `f"{prefix}{claim['id']}"`.
- `agent_name` cannot contain `:` — it becomes part of the node-ID namespace and collides with the delimiter.
- Referenced antecedent/outlist claim IDs refer to claims **within** `claims` (same namespace). Cross-agent references are silently enabled if the caller pre-prefixes, but `import_agent` will double-prefix them.
- Nogoods reference claims in `claims` (unprefixed IDs); those not present post-import are silently dropped (`len(valid_nodes) >= 2` guard).

## Topics to Explore

- [function] `reasons/import_agent.py:_topo_sort_claims` — How claim dependencies are ordered and how cycles are handled; determines whether out-of-order incompleteness is possible.
- [function] `reasons/pg.py:sync_agent` — Contrast with `import_agent`: updates-in-place, removes stale nodes, and re-asserts previously retracted ones.
- [function] `reasons/pg.py:ensure_namespace` — Where `{agent}:active` is born and what metadata/role it carries; determines kill-switch toggling semantics.
- [function] `reasons/pg.py:_import_agent_nogoods` — Prefixed nogood filtering, deduplication, and per-domain insertion.
- [function] `reasons/pg.py:propagate` — The fixpoint recompute that actually makes the kill switch cascade from `active` → `inactive` → all imported claims.

## Beliefs

- `import-agent-prefixes-claim-ids` — Imported claims are stored with node IDs of the form `{agent_name}:{claim_id}`; the original ID is preserved only in `metadata["original_id"]`.
- `import-agent-gates-claims-on-kill-switch` — Every imported claim's justifications include `{agent_name}:inactive` in the outlist, so retracting `{agent_name}:active` (which makes `inactive` IN) retracts the entire imported set via propagation.
- `import-agent-skips-existing-claims` — Re-importing an agent skips claims whose prefixed node ID already exists; unlike `sync_agent`, it never updates text, source, or justifications of existing nodes.
- `import-agent-defers-premise-retraction` — Premises with `is_out=True` are retracted *after* the first `propagate()` pass, while derived `is_out` claims are marked `OUT` with `_retracted` metadata during insertion.
- `import-agent-returns-zero-propagation-count` — The `claims_propagated` field in the return value is hardcoded to `0` and does not reflect actual propagation.
