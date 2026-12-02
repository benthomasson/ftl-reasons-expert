---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Function: _import_agent_nogoods in reasons/pg.py

## `_import_agent_nogoods` — Explanation

### 1. Purpose

`_import_agent_nogoods` is a private helper on `PgApi` that bulk-imports **nogoods** (documented contradiction constraints that should never be simultaneously IN) belonging to another agent into the local `rms_nogoods` table. It is the final step of the two agent-import flows (`import_agent` and `sync_agent`) — after the agent's belief nodes have been inserted with a `{agent_name}:` prefix, this method rewrites each nogood's ID and node references into the same prefixed namespace so a foreign agent's nogoods become first-class local records.

It exists because nogoods reference **node IDs**, not nodes themselves, so when an agent's beliefs are re-imported under a new namespace, the nogood's `nodes` array must be re-targeted and its ID must be unique across the domain. It also defensively drops nogoods whose referenced nodes were not actually imported (dangling refs, duplicates skipped, or claims rejected), and discards trivially weak nogoods (fewer than 2 remaining nodes).

### 2. Contract

**Preconditions**
- `self.domain_id` is set (guaranteed by `__init__`).
- `self.conn` is an open psycopg connection.
- `prefix` is a non-empty string, conventionally `f"{agent_name}:"` — *the code does not verify this*, it just concatenates.
- `nogoods` is an iterable of mappings, each providing at minimum `id` (str) and `nodes` (iterable of str). Optional keys: `discovered`, `resolution`.
- Before this call, the referenced (prefixed) nodes should already be present in `rms_nodes`; otherwise, they will simply be filtered out.

**Postconditions**
- Any nogood with `≥2` valid prefixed nodes and an unseen prefixed ID will be inserted into `rms_nogoods`.
- The transaction is committed.
- The count of *inserted* rows is returned.

**Invariants**
- Stored `nodes` arrays contain only IDs that currently exist in `rms_nodes` for this domain.
- Stored `nodes` arrays have at least 2 elements.
- IDs are prefixed, so no cross-agent ID collision is possible (unless the caller passes an already-prefixed name that composes ambiguously).
- Duplicates within the same `nogoods` list are suppressed via the in-memory `existing_nogoods` set.

**Not enforced**
- No uniqueness on the `(domain_id, nodes)` tuple — two distinct nogood IDs may reference the same node set.
- No validation that `prefix` ends with `:`.
- No call to `_log` — unlike every other mutation method. This is a silent import operation.

### 3. Parameters

| Name | Type | Meaning | Edge cases |
|---|---|---|---|
| `prefix` | `str` | Namespace prefix to apply to both nogood IDs and their node IDs, e.g. `"acme-agent:"`. | If it doesn't end with `:`, the concatenation still works but produces surprises like `"achenode1"`. If empty, nogoods share the same ID space as the local ones — dangerous. |
| `nogoods` | iterable of `dict` | Foreign nogood records from the other agent's export. Each is expected to have `id: str`, `nodes: list[str]`, optionally `discovered: str`, `resolution: str`. | `ng["nodes"]` containing 0 or 1 valid prefixed IDs → silently skipped. `ng["nodes"]` containing IDs that don't exist locally → silently dropped from the array. Duplicate foreign IDs → first one wins. |

`self` (the `PgApi` instance) provides `domain_id` and `conn`.

### 4. Return Value

An `int` — the number of rows actually `INSERT`ed. Returns `0` if:
- `nogoods` is empty,
- every nogood is filtered out by the `len(valid_nodes) >= 2` check,
- every prefixed ID already exists in `rms_nogoods`.

The caller (`import_agent` / `sync_agent`) stores this directly as `nogoods_imported` in the return dict, so a **no-op** call is indistinguishable from "everything was already present" — callers must inspect `existing_nogoods` themselves if they need the distinction.

### 5. Algorithm

```
1. pid = self.domain_id
2. Open cursor (context manager ensures close).
3. Query all node IDs in this domain → build `all_nodes` set.
4. Query all existing nogood IDs in this domain → build `existing_nogoods` set.
5. For each nogood ng in the input:
     a. Prefixed node list   = [prefix + n for n in ng["nodes"]]
     b. Valid node list      = subsets of (a) that exist in `all_nodes`
     c. Prefixed nogood ID   = prefix + ng["id"]          (no delimiter added)
     d. Guard: insert only if
           len(valid_nodes) >= 2  AND  prefixed_id not in existing_nogoods
     e. INSERT with `nodes` JSON-encoded, plus optional `discovered`/`resolution`
        (defaults to "" when missing via `.get`).
     f. Add the new ID to `existing_nogoods` (prevents same-batch dupes).
     g. count += 1
6. commit the transaction.
7. return count.
```

Key structural choices:

- **Whole-domain scan instead of per-nogood lookup.** Both `all_nodes` and `existing_nogoods` are materialized once, which minimizes round trips at the cost of memory proportional to the domain size. This is fine because the caller immediately preceded with a large import — the connection is already "warm."
- **Filtering happens after prefixing.** If a foreign nogood references `"claim-17"` but that claim was rejected during import (e.g., duplicate node ID), `"agent:claim-17"` won't be in `all_nodes`, so the reference is silently dropped. A nogood that started with 3 nodes may become a 2-node nogood, or be discarded if more than one dependency was dropped.
- **Batch-level idempotence.** `existing_nogoods` is *mutated in memory* after each insert, so a duplicated `ng["id"]` in the same call is skipped. This matters because nogood lists from poorly-maintained exports may contain duplicates.
- **No `_log` call.** Every other write path (`add_nogood`, `import_json`, `import_beliefs`) writes a propagation log entry. This helper does not — the reasoning reason is presumably that bulk imports shouldn't flood the log, but a reader may reasonably expect symmetry.

### 6. Side Effects

- **Database writes**: `INSERT INTO rms_nogoods (id, domain_id, nodes, discovered, resolution)`.
- **Transaction commit** on `self.conn` — *any* pending work on the connection is also committed. The callers (`import_agent`, `sync_agent`) already committed before invoking this helper, so the risk is theoretical, but this helper is not safe to call mid-transaction.
- **In-memory mutation**: the local `existing_nogoods` set is grown so later iterations short-circuit.
- **No log entries, no propagation, no retractions, no `_retracted` metadata**, contrary to `add_nogood`, which *does* invoke dependency-directed backtracking when the referenced nodes are all currently IN. This is by design: importing another agent's nogoods is intended to record observed contradictions without immediately backtracking the *local* network.

### 7. Error Handling

- **DB-level errors propagate**: `psycopg` exceptions (network failure, unique violation, etc.) are not caught. The caller's `commit()` runs inside this function, so a failure rolls back the `INSERT`s of this batch, but any earlier expectations of atomicity across `import_agent` are handled by the caller's own commits.
- **`KeyError` will propagate** if a nogood dict lacks `"id"` or `"nodes"`. The code uses `ng["nodes"]` and `ng["id"]` with bracket access, while optional fields use `ng.get(...)`.
- **`TypeError`** if `ng["nodes"]` is not iterable, or if `ng["nodes"]` items aren't strings (the f-string would stringify them, but the resulting IDs must match `rms_nodes`).
- **Silently swallowed**:
  - Missing referenced nodes (dropped from the array).
  - Nogoods that end up with fewer than 2 valid nodes (dropped entirely).
  - Nogoods whose prefixed ID already exists (skipped).
- No `try/except` — the caller must be prepared for exceptions that leave the connection in an uncertain state (psycopg usually handles this via the transaction, but usage patterns should assume failure aborts the whole import).

### 8. Usage Patterns

Invoked from `import_agent` (line ~) and `sync_agent` (line ~), both times at the end, after:

1. `ensure_namespace(agent_name)` — creates `{agent}:active`.
2. Inserting `{agent}:inactive` (kill-switch premise).
3. Topologically sorting and inserting all claim nodes under the prefix.
4. `propagate()` — recomputes truth to a fixpoint.

Then:
```python
nogoods_imported = self._import_agent_nogoods(prefix=prefix, nogoods=nogoods)
```

**Caller obligations**:
- Ensure referenced prefixed nodes exist (they will be filtered otherwise, but silently).
- Ensure `prefix` ends in `:` so both IDs and node refs stay in the same namespace.
- Do not rely on this function to trigger backtracking — the caller may want to explicitly call `add_nogood`'s backtracking logic or `propagate()` if imported nogoods reveal local contradictions.

### 9. Dependencies

- **`json`** — module-level import; used to serialize `valid_nodes` into JSONB.
- **`self.conn`** — psycopg v3 connection with `autocommit=False`; the `cursor()` context manager auto-closes the cursor.
- **`self.domain_id`** — multi-tenant scoping; all SQL is `WHERE domain_id = %s`.
- **External schemas**: `rms_nogoods` (id, domain_id, nodes JSONB, discovered TEXT, resolution TEXT) and `rms_nodes` (for existence check only).
- **No imports from `.import_agent` or `.api`** — this is a leaf of the import pipeline, which is why `import_agent` and `sync_agent` can call it uniformly even though their body logic differs substantially.

---

## Topics to Explore

- [function] `reasons/pg.py:add_nogood` — Contrast with this helper: `add_nogood` performs dependency-directed backtracking when the nogood's nodes are all IN, whereas `_import_agent_nogoods` only records. Understanding the distinction clarifies *why* bulk imports deliberately skip backtracking.
- [function] `reasons/pg.py:sync_agent` — The sibling of `import_agent`; contrast the pre- and post-processing around the same call to `_import_agent_nogoods`, especially how duplicate handling and remote-wins semantics interact with the filtering here.
- [file] `tests/test_import_agent.py` — The direct behavioural contract for this helper, including whether singleton nogoods and dangling references are exercised.
- [function] `reasons/import_agent.py:_normalize_nogoods` — The upstream producer of the `nogoods` dicts. Its output shape determines whether keys like `discovered`/`resolution` are actually populated, and whether node IDs are already prefixed (they must not be, or this helper will double-prefix).
- [general] `nogoods-as-constraints` — The mental model for what a "nogood with ≥2 nodes" means in this RETE-like dependency network, and why 0- and 1-node nogoods are rejected here but not in `add_nogood`.

---

## Beliefs

- `_import-agent-nogoods-drops-dangling-refs` — When any referenced node fails to resolve after prefixing, it is silently removed from `valid_nodes`; the nogood is only discarded if fewer than 2 remain.
- `_import-agent-nogoods-requires-two-valid-nodes` — Nogoods whose prefixed nodes list has length < 2 are dropped without error, even though `add_nogood` accepts single-node inputs.
- `_import-agent-nogoods-commits-transaction` — The helper calls `self.conn.commit()` itself, so it is unsafe to invoke mid-transaction with uncommitted caller work.
- `_import-agent-nogoods-does-not-log` — Unlike `add_nogood`, `import_json`, and `import_beliefs`, this helper never calls `self._log`, so bulk imports do not appear in `rms_propagation_log`.
- `_import-agent-nogoods-prefix-has-no-delimiter-enforcement` — The code concatenates `prefix + ng["id"]` and `prefix + n` directly; a prefix without a trailing `:` still works but produces IDs inconsistent with how `import_agent` prefixed node IDs.
- `_import-agent-nogoods-is-idempotent-per-batch` — The in-memory `existing_nogoods` set is extended after each insert, so duplicate foreign IDs within a single call are inserted at most once.
