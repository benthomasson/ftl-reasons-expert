---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Function: explain_node in reasons/pg.py

# `PgApi.explain_node` — Explanation

## Purpose

`explain_node` is a thin, read-only façade over `_explain_recursive`. It answers the question: *"Given the current truth state of the belief network, why does `node_id` have the truth value it does?"*

It does this by producing a **flattened, pre-order DFS walk** of the node's justification graph, starting from `node_id`. Each visited node contributes one step dict describing the local reason for its truth value (a premise, a valid justification, or one of the invalid justifications).

This is the PostgreSQL backend counterpart to whatever `explain_node` exists on the in-memory `Network` — the returned shape (`{"steps": [...]}`) is the API contract that CLI/API clients consume, independent of the backend.

## Contract

**Preconditions**
- `self.conn` is an open psycopg v3 connection with the RMS schema installed (`rms_nodes`, `rms_justifications`).
- `self.domain_id` is set to the tenant UUID string.
- The caller is OK with an *autobegin* read transaction being left open (this method does not commit or rollback).

**Postconditions**
- Returns a `dict` with a single key `"steps"` whose value is a `list[dict]`.
- No database rows are written.
- No commit/rollback is issued (contrast with every mutating method in this class, which calls `self.conn.commit()`).
- The connection's TxnStatus / snapshot state is **unchanged from the caller's perspective except that a read transaction may now be open**.

**Invariants preserved**
- Domain isolation: every SELECT filters on `domain_id = pid`.
- Cycle safety: the recursive walker uses a `visited` set that is shared down the recursion.
- Access-control: nodes whose `access_tags` are not all in `visible_to` are elided (along with their subtree).

## Parameters

| Param | Type | Meaning | Edge cases |
|---|---|---|---|
| `node_id` | `str` | The belief node to explain | If the ID does not exist in this domain, no exception is raised — `{"steps": []}` is returned (see Error Handling). |
| `visible_to` | `Iterable[str] | None` | If not `None`, nodes whose `metadata.access_tags` is not a subset of this iterable are skipped. `None` disables filtering. | Passing `[]` (empty list) hides **any** node that has access tags (visible only for unrestricted nodes). `_is_visible` returns `True` only when `all(t in visible_to for t in tags)`. |

Note: `pid = self.domain_id` is assigned in the body but **never read** in `explain_node`. It is vestigial (most sibling methods use `pid` in their own body; here it was likely copied in during refactoring). Harmless, but a maintenance smell.

## Return Value

Always returns:

```python
{"steps": [ <step>, <step>, ... ]}
```

`steps` is a list of dicts. Shape depends on what was reached:

- **Premise** (`justs` is empty):
  ```python
  {"node": id, "truth_value": "IN"|"OUT", "reason": "premise" | "retracted premise"}
  ```
- **IN derived node** (first valid justification found):
  ```python
  {
    "node": id,
    "truth_value": "IN",
    "reason": "<SL|CP> justification valid",
    "antecedents": [...],
    "label": "...",
    "outlist": [...]   # only present if the justification has a non-empty outlist
  }
  ```
- **OUT node** — one step **per justification** (all are evaluated, since none are valid):
  ```python
  {
    "node": id,
    "truth_value": "OUT",
    "reason": "<SL|CP> justification invalid",
    "failed_antecedents": [...],         # antecedents currently OUT
    "label": "...",
    "violated_outlist": [...]            # only present if any outlist member is IN
  }
  ```

**Ordering** is pre-order traversal order from the root: the step for `node_id` comes first, then the steps for each antecedent of the first valid justification (or, for OUT nodes, no antecedents are recursed into — see Algorithm).

**Silent-miss cases** (caller must handle): the list may be empty if
- `node_id` does not exist in `self.domain_id`,
- `node_id` is not visible to `visible_to`,
- `node_id` was already in `visited` (only relevant for recursive self-reference — impossible from the root because the set is fresh).

The caller is expected to interpret an empty `steps` as "nothing to explain / not found / not visible", **not** as an error signal — `explain_node` does not distinguish these cases.

## Algorithm

1. Grab `pid` (unused) and acquire a cursor via `with self.conn.cursor() as cur:`.
2. Call `self._explain_recursive(cur, node_id, visible_to, set())` with a fresh `visited` set.
3. Return `{"steps": steps}`.

`_explain_recursive` does the real work:

1. **Cycle guard** — if `node_id in visited`, return `[]`; else add it to `visited`. (Prevents infinite recursion on belief graphs with cycles.)
2. **Fetch node** — `SELECT truth_value, metadata FROM rms_nodes WHERE id AND domain_id`. If missing, return `[]` (no `KeyError`).
3. **Visibility gate** — if `_is_visible(meta, visible_to)` fails, return `[]`. That prunes the entire subtree.
4. **Fetch justifications** — `SELECT type, antecedents, outlist, label ... ORDER BY id`.
5. **Premise fast path** — if there are no justifications, emit a single `{"reason": "premise" | "retracted premise"}` step and return.
6. **IN branch** — iterate justifications in `id` order. First one where `_justification_valid_cached(ants, outs)` returns `True` wins:
   - Emit an "IN / justification valid" step.
   - Recursively `_explain_recursive` for **each antecedent** of that one justification, extending `steps`.
   - `break` — subsequent justifications (even if also valid) are **not** expanded. This is a deliberate minimality choice, but means the explanation is not exhaustive when multiple justifications are independently valid.
7. **OUT branch** — iterate **all** justifications. For each:
   - Batch-fetch current truth values of `antecedents ∪ outlist`.
   - `failed_antecedents` = antecedents whose truth value is `OUT`.
   - `violated_outlist` = outlist members whose truth value is `IN`.
   - Emit one OUT "justification invalid" step. Note the recursion does **not** descend into antecedents here — this contains the walk to one level for OUT nodes (though antecedents are referenced by ID in the step, not expanded).

## Side Effects

- **DB reads only** — four kinds of `SELECT`:
  - node metadata,
  - justification rows for the current node,
  - truth values for the antecedents/outlist of the current node (inside `_justification_valid_cached` for the IN path, and inline for the OUT path).
- **No writes.** No `INSERT`, `UPDATE`, `DELETE`.
- **Transaction state:** no `commit()`/`rollback()`. Because psycopg's default is `autocommit=False` (see `__init__`), a `SELECT` **starts** a transaction. The transaction stays open until the caller or a later method commits/rolls back. In practice this is fine for reads, but it's worth remembering if you call `explain_node` in a long-lived loop before a write.
- **Cursor lifecycle:** an ephemeral cursor is opened and closed by the `with` block; safe even if `_explain_recursive` raises — the cursor is closed, but the transaction is left as-is.

## Error Handling

- **Missing node**: `_explain_recursive` returns `[]` — no `KeyError`. This differs from `show_node`, `retract_node`, etc., which raise `KeyError("Node '...' not found")`. Callers expecting "explain raises on unknown IDs" will be surprised.
- **Hidden node**: same as missing — empty steps are returned; `explain_node` **does not** raise `PermissionError` (unlike `show_node`). Visibility is used purely as a filter, not an authorization gate. If you need to distinguish "hidden" from "doesn't exist", this API won't tell you.
- **DB errors** (`psycopg.Error`, `psycopg.OperationalError`) propagate. Nothing is caught.
- **JSON decode errors** on `metadata`/`antecedents`/`outlist` would propagate as `json.JSONDecodeError` — but the code defensively handles `str` vs. already-decoded values, so this only occurs with genuinely corrupt data.
- **No domain mismatch check** beyond the SQL predicate — if `node_id` exists in a different domain, the `WHERE domain_id = %s` filter makes it invisible and you get empty steps.

## Usage Patterns

Typical call:

```python
api = PgApi(conninfo, domain_id)
result = api.explain_node("claim-42")
for step in result["steps"]:
    print(f"{step['node']}: {step['reason']}")
```

Or with multi-tenant visibility:

```python
result = api.explain_node("claim-42", visible_to=["team-a", "public"])
```

**Caller obligations / gotchas:**
- Do not interpret `{"steps": []}` as a healthy empty explanation; check separately whether the node exists (e.g. `show_node`) if you care.
- Don't assume the returned list is exhaustive across *all* valid justifications — only the first is expanded for IN nodes.
- Because this is called via the same `PgApi` connection object shared with mutating methods, transaction boundaries are the caller's responsibility (this is true across the whole class — every mutation calls `commit()`, but this read does not).
- If you need guaranteed-permission behavior, check access tags yourself first (`trace_access_tags`) rather than expecting `explain_node` to raise.

## Dependencies

| Dependency | Purpose |
|---|---|
| `self.conn` (psycopg v3 connection) | Runs all statements inside a cursor context manager. |
| `self.domain_id` (str UUID) | Tenant scoping on every SELECT. |
| `PgApi._explain_recursive` | The recursive walker that builds the `steps` list. |
| `PgApi._justification_valid_cached` | Called from the IN branch to select which justification to expand. |
| `PgApi._is_visible` | Applies `access_tags` filtering. |
| `json` (`json.loads`) | Decoding `antecedents`, `outlist`, `metadata` returned as strings by psycopg's text-mode JSONB in some configurations. |

## Assumptions Not Enforced by Types

- Assumes the `visited` set is always fresh at the entry point — it is, only because `explain_node` passes `set()`. Calling `_explain_recursive` directly without a fresh set will silently prune valid subtrees.
- Assumes exactly one "winning" justification is an adequate explanation of an `IN` node. Multiple valid justifications are not enumerated; a caller wanting "all reasons" will need a different traversal.
- Assumes `psycopg` returns `JSONB` columns either as `str` or as already-parsed Python objects — the `if isinstance(ants, str)` dance covers both, but a future psycopg version returning `bytes` would break the check.
- Assumes `visible_to` is stable/consistent across a call — mixing visibility per subcall is not supported.
- The existence of `pid = self.domain_id` at the top of `explain_node` implies someone once needed it here; its absence from the body confirms the SQL is domain-scoped only inside `_explain_recursive`.

## Topics to Explore

- [function] `reasons/pg.py:_explain_recursive` — The real recursion; how IN-minimality vs. OUT-exhaustiveness shapes the explanation.
- [function] `reasons/pg.py:_justification_valid_cached` — Defines "valid" for a single SL/CP justification (antecedents IN, outlist OUT).
- [function] `reasons/api.py` — The non-Postgres in-memory `explain_node`; compare step schema to confirm the CLI/API contract is identical across backends.
- [file] `tests/test_access_tags.py` — Demonstrates the `visible_to` filtering contract (empty list vs. `None`, subset semantics).
- [general] `transaction-boundary-policy` — Read methods in `PgApi` don't commit/rollback; understand how this interacts with psycopg's autobegin when called in the same session as mutators.

## Beliefs

- `explain-node-returns-steps-list` — `explain_node` always returns `{"steps": [...]}`; the `steps` list may be empty for missing or invisible nodes and never raises `KeyError`.
- `explain-node-is-read-only` — `explain_node` performs only SELECTs and does not call `commit()` or `rollback()`, leaving any open transaction to the caller.
- `explain-node-in-branch-is-minimal` — For an `IN` node, only the first valid justification (by ascending `rms_justifications.id`) is expanded; other valid justifications are not walked.
- `explain-node-out-branch-is-exhaustive-per-justification` — For an `OUT` node, every justification produces a step dict with `failed_antecedents` / optional `violated_outlist`, but neither antecedents nor outlist members are recursed into.
- `explain-node-visibility-is-filter-not-auth` — `visible_to` silently prunes hidden nodes and returns empty `steps` instead of raising `PermissionError` (contrast `show_node`).
- `explain-node-requires-PgApi-domain_id` — Every underlying SELECT filters on `rms_nodes.domain_id = self.domain_id`; passing a `node_id` from another tenant yields empty `steps`.
