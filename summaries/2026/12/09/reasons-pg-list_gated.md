---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Function: list_gated in reasons/pg.py

# `list_gated` — Explanation

## Purpose

`list_gated` is a read-only reporting method on the PostgreSQL backend for a Reason Maintenance System (TMS). It answers the question:

> **Which OUT (retracted/blocked) beliefs are being blocked by an IN belief via the justification `outlist` mechanism?**

In this TMS model, a derived node is `IN` only if at least one of its justifications has **all antecedents IN and all outlist nodes OUT**. An `outlist` member that is currently `IN` acts as a kind of veto ("unless this belief is IN, the derivation is blocked"). `list_gated` enumerates those veto relationships and groups them by the blocking (outlist) node.

It exists so callers (CLI, MCP, dashboards) can explain *why* a set of beliefs is currently OUT — specifically when the reason is an active blocker, not a failed antecedent.

---

## Contract

**Preconditions**
- `self.conn` is an open psycopg connection; `self.domain_id` is a valid UUID string.
- The `rms_nodes` and `rms_justifications` tables exist and are populated (see `SCHEMA`).
- `visible_to` is `None` (no filtering) or a collection of access-tag strings.

**Postconditions**
- Returns a dict with three keys: `blockers`, `gated_count`, `blocker_count`.
- No database writes, no transaction commit, no rollback.
- Keys of `blockers` are node IDs whose `truth_value == 'IN'`; each `gated` entry is unique per blocker.

**Invariants implied (not enforced by types)**
- Every key in `blockers` corresponds to a row in `rms_nodes` with `truth_value = 'IN'`.
- Every entry in a `gated` list corresponds to a node with `truth_value = 'OUT'` (guaranteed by the candidate SQL filter).
- `gated_count == sum(len(b["gated"]) for b in blockers.values())` (a *pair* count, not a distinct-node count).

---

## Parameters

| Param | Type | Meaning |
|---|---|---|
| `visible_to` | `None` or `Iterable[str]` | Access-tags the caller is allowed to see. If `None`, no visibility filtering. Otherwise, `_is_visible(meta, visible_to)` must be true — i.e., *all* of the metadata's `access_tags` must be in `visible_to`. |

Edge cases:
- `visible_to=None` → all gated nodes are reported regardless of `access_tags`.
- `visible_to=[]` → only nodes with no `access_tags` (or empty tags) pass the filter.
- Note: `visible_to` filters **candidates** but **not blockers** (see "Assumptions" below).

---

## Return Value

```python
{
  "blockers": {
      "<outlist_node_id>": {
          "text": "<blocker node text>",
          "gated": [
              {"id": "<out node id>", "text": "<out node text>"},
              ...
          ]
      },
      ...
  },
  "gated_count": <int>,   # sum of all len(gated) — counted per (blocker, gated) pair
  "blocker_count": <int>, # len(blockers) — distinct IN nodes acting as blockers
}
```

Early-exit branch returns `{"blockers": {}, "gated_count": 0, "blocker_count": 0}` when no OUT node has any non-empty outlist. This happens *before* running the second fetch, so callers see identical shape in all cases.

The caller must handle:
- An empty `blockers` dict (no gated nodes found).
- The same OUT node appearing under **multiple** blockers (if it has justifications whose outlists contain multiple IN nodes).
- `gated_count` may exceed the number of distinct OUT nodes.

---

## Algorithm (step-by-step)

1. **Candidate fetch** — single SQL:
   ```sql
   SELECT n.id, n.text, n.metadata, j.outlist
   FROM rms_nodes n
   JOIN rms_justifications j ON j.node_id = n.id AND j.domain_id = n.domain_id
   WHERE n.domain_id = %s AND n.truth_value = 'OUT'
     AND j.outlist != '[]'::jsonb
   ```
   Returns one row **per (OUT node, justification-with-non-empty-outlist)**. So a node with two such justifications returns two rows.
   - Empty result → return empty payload immediately.

2. **Collect outlist IDs** — iterate rows, json-parse `outlist` if it came back as a string (defensive; psycopg usually returns Python objects for JSONB), update a `set` of all referenced IDs.

3. **Bulk fetch outlist node info** — single SQL:
   ```sql
   SELECT id, text, truth_value, metadata FROM rms_nodes
   WHERE domain_id = %s AND id = ANY(%s)
   ```
   Populates `outlist_info = {node_id: {text, truth_value, metadata}}`. Note: `metadata` is fetched but **never used** in the output — it is dead for shaping the result, consumed only to make parsing uniform.

4. **Filter + group (Python-side)** — for each candidate row:
   - Json-parse `meta` and `outlist` if string.
   - `continue` if `meta.get("superseded_by")` — the OUT node has been superseded and shouldn't be presented as "gated."
   - `continue` if `visible_to is not None` and `not self._is_visible(meta, visible_to)`.
   - For each `outlist_id` in the row's outlist:
     - Skip if the referenced node isn't in `outlist_info` (dangling ID) or if its `truth_value != 'IN'`. Only IN outlist nodes gate.
     - Lazily create `blockers[outlist_id] = {"text": ..., "gated": []}`.
     - Append `{"id": nid, "text": text}` **unless** that `nid` is already in that blocker's `gated` list — dedupe per (blocker, gated) pair.

5. **Compute counts**:
   - `gated_count = sum(len(b["gated"]) for b in blockers.values())` — counts pairs, not distinct nodes.
   - `blocker_count = len(blockers)`.

6. **Return** the dict.

### Why the shape works

The `blockers[outlist_id]["gated"]` structure is the "inverted index" of *"who is this IN belief currently blocking?"* It groups by the blocker, which is the natural explanation-mode view ("`blocker_X` is currently gating `out_A`, `out_B`, `out_C`"). The dedupe-per-blocker is necessary because a node's node-row can appear multiple times (one per matching justification), and the same (blocker, gated) pair could re-occur.

---

## Side Effects

- **None on the database.** Only `SELECT`s are issued. No `commit()` or `rollback()`.
- **One SQL transaction** (implicit, closed when the `with self.conn.cursor()` block exits). No explicit `self.conn.commit()` is needed because no writers ran.
- **Read-only state:** the connection is left in the same transaction state the caller had.

---

## Error Handling

The method itself has **no try/except**. Possible raises propagated to caller:

- `psycopg.Error` subclasses — connection failures, SQL syntax, timeouts.
- `json.JSONDecodeError` (subclass of `ValueError`) — if a `metadata` or `outlist` column contains malformed JSON. The schema declares both as `JSONB`, so this is only possible if data was inserted out-of-band.
- `TypeError` — if a caller passes a non-iterable `visible_to`; `_is_visible` will raise when computing `t in visible_to`.
- `AttributeError` — if any `metadata` row parses to a non-dict (e.g., a JSON array), then `meta.get(...)` will raise. The schema/default doesn't forbid non-object JSONB.

**Swallowed / ignored**:
- Missing outlist nodes (deleted later despite not being cleaned up) are silently skipped (`if not info or ...`).
- Superseded OUT nodes are silently dropped.
- Invisible (to `visible_to`) gated nodes are silently dropped.

So the returned structure is *may-be-partial* — callers cannot distinguish "everything was blocked and visible" from "some were hidden" without additional information.

---

## Usage Patterns

- Called from CLI/MCP command handlers that report "blocked beliefs."
- Callers **must** treat `gated_count` as a pair count, not a distinct-node count. If the UI needs unique gated nodes, it should set-union across `blockers[*]["gated"]`.
- Callers **must** not assume that a "gated" node is OUT *only* because of the reported blocker. An OUT node may fail its justification because a *required* antecedent is OUT even if it *also* has an IN outlist node. The method reports any IN outlist member in *any* of the OUT node's justifications — it is a **heuristic explanation**, not a rigorous root-cause analysis.
- Callers needing visibility consistency between gated and blocker nodes would need to post-filter `blockers[*]["text"]` themselves (see assumptions).

---

## Assumptions Not Enforced by the Type System

1. **`outlist` column contains valid node-ID strings.** There is **no foreign key** on JSONB array elements, so an outlist can reference a node that no longer exists. The method silently ignores such references.
2. **`metadata` is a JSON object.** `meta.get(...)` is used directly. A JSON array or scalar stored in `metadata` would raise.
3. **`metadata.get("superseded_by")` is the supersession signal.** If a different mechanism someday records supersession elsewhere, this method won't skip those nodes.
4. **`visible_to` is a set-like container of strings.** `_is_visible` uses `all(t in visible_to for t in tags)`.
5. **Candidates may include multiple rows for a single node** (per its matching justifications). Nothing in the code asserts `nid` uniqueness in `candidates`; only the `blockers[...]["gated"]` dedupe preserves output uniqueness.
6. **`truth_value` values are `'IN'` or `'OUT'`.** The check `info["truth_value"] != "IN"` implicitly treats anything non-`'IN'` (including stale values) as non-blocking.
7. **Visibility filter applies to gated nodes only.** `outlist_info` blockers are not visibility-checked — a blocker node that the caller could not normally see may be reported as a `blockers` key, its `text` exposed. This is arguably a UX concern (no metadata leaks, but the text is exposed).

---

## Dependencies

- `json` — parsing of `metadata` and `outlist` when psycopg returns strings.
- `psycopg` (via `self.conn`) — cursor context manager, JSONB parameter binding.
- `self.domain_id` — multi-tenant scoping.
- `self._is_visible(metadata, visible_to)` — visibility predicate defined in the same class.
- Schema tables `rms_nodes`, `rms_justifications` (see `SCHEMA` at module top).

---

## Topics to Explore

- [function] `reasons/pg.py:_compute_truth` — Understand exactly when a node becomes OUT, since `list_gated`'s semantics depend on that.
- [function] `reasons/pg.py:_is_visible` — The visibility contract that `list_gated` and other read methods use for filtering.
- [general] `outlist-gating-semantics` — Explore how outlist members block justifications vs. how failed antecedents do, and why `list_gated` conflates both cases.
- [file] `tests/test_pg.py` — Test coverage should clarify expected/superseded/dedup behavior of `list_gated`.
- [function] `reasons/pg.py:supersede` — Shows why `superseded_by` filtering in `list_gated` is important: supersession both adds an outlist entry and writes this metadata key.

---

## Beliefs

- `list-gated-is-read-only` — `list_gated` performs only `SELECT` queries and never writes or commits.
- `list-gated-filters-superseded` — Any candidate node whose metadata contains a truthy `superseded_by` is skipped before being reported as gated.
- `blocker-requires-in-truth-value` — An outlist node appears as a key in `blockers` only if its current `truth_value` is `'IN'`.
- `gated-count-counts-pairs` — `gated_count` sums per-blocker `gated` lengths, so a single OUT node gated by two IN outlist members is counted twice.
- `visibility-filter-excludes-blockers` — The `visible_to` filter is applied only to gated OUT nodes, not to the blocker (IN outlist) nodes that key the `blockers` dict.
