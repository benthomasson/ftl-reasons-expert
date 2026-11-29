---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: _find_culprits_internal in reasons/pg.py

# `_find_culprits_internal`

## Purpose

This is the core "dependency-directed backtracking" heuristic for the PostgreSQL backend. Given the set of node IDs that make up a newly-discovered **nogood** (contradiction), it identifies which *premises* (assumption leaves) were responsible for putting those nodes `IN` and ranks them in the order a solver should retract them.

It is the read-only planning half of `add_nogood`: `add_nogood` calls it, picks `culprits[0]["premise"]` as the victim to retract, then retracts and propagates. The public `find_culprits` API exposes the same list to users for inspection.

## Contract

- **Precondition**: `cur` is a live psycopg cursor bound to an open transaction. `nogood_node_ids` is an iterable of node IDs scoped to `self.domain_id`. The function assumes the caller has *already* verified (or doesn't care) that the nogood is active.
- **Postcondition**: Returns a `list[dict]` where each entry describes one candidate premise with `premise`, `would_resolve`, `dependent_count`, and `entrenchment`. The list is sorted by `entrenchment` ascending.
- **Invariants**:
  - Read-only: only `SELECT`s are issued; no writes, no `commit`/`rollback`. Transaction lifecycle belongs to the caller.
  - Only nodes with `truth_value = 'IN'` contribute assumption traces. Nodes not found in `rms_nodes`, or found `OUT`, are silently skipped.
  - Every candidate in the returned list is a genuine premise node (leaf in the justification graph) — this is enforced indirectly by `_trace_assumptions_recursive`, which only records nodes with zero rows in `rms_justifications`.
- **Implicit assumptions not enforced by types**:
  - `truth_value` is exactly `"IN"`/`"OUT"` (enforced only by the DB `CHECK` constraint, not by Python).
  - The justification graph is acyclic *or* any cycles have at least one premise leaf, otherwise a cycle-only subgraph yields zero premises for that root and silently contributes nothing.
  - Entrenchment semantics: **higher = more entrenched**, so the caller retracts the *first* (lowest) candidate. This is inverted from the intuition "retract the highest score."

## Parameters

| Name | Type | Meaning | Edge cases |
|---|---|---|---|
| `cur` | psycopg cursor | Cursor for the current transaction. | Must be open; the function will not reopen or commit. |
| `nogood_node_ids` | iterable of `str` | The node IDs participating in the contradictory set. | Empty iterable → empty result. IDs may not exist in DB → treated as non-`IN`. Duplicates are harmless (the DB query uses `= ANY`). |

## Return Value

```python
[
    {
        "premise": "<node id>",
        "would_resolve": ["<nogood node id>", ...],
        "dependent_count": <int>,
        "entrenchment": <int>,
    },
    ...
]
```

- The **first** element is the recommended victim (lowest entrenchment).
- `would_resolve` lists the nogood nodes whose assumption chains pass through this premise — i.e., nodes that would change if the premise is retracted.
- Returns `[]` when: `nogood_node_ids` is empty, none of the IDs are `IN`, or every IN node's assumption chain is empty (no premise leaves, e.g., an invalid cycle).
- Callers **must handle the empty list**. `add_nogood` does by falling back to a "retract the node with fewest dependents" heuristic; `find_culprits` returns `{"culprits": []}` to the user.

## Algorithm

1. **Fetch truth values.** One `SELECT id, truth_value ... WHERE id = ANY(...)` builds `node_tvs: dict[str, str]`. Nodes absent from the DB silently become `None` and are treated as non-`IN`.

2. **Trace assumptions per IN node.** For each nogood node whose truth value is `"IN"`:
   - Call `_trace_assumptions_recursive(cur, nid, premises, visited)` with a *fresh* `visited` set.
   - That method walks justifications (`rms_justifications`) through antecedents; when it reaches a node with **no justifications**, it appends it to `premises`. It breaks cycles with `visited`.
   - Store `assumptions_by_node[nid] = premises` and `all_premises |= set(premises)`.

   The important consequence: a nogood node that is itself a bare premise appears in its own `would_resolve`.

3. **Score each premise.** For each `premise_id` in `all_premises`:
   - `would_resolve = [nid for nid, assumptions in assumptions_by_node.items() if premise_id in assumptions]`.
   - `if would_resolve:` — **dead guard** in normal operation: every premise in `all_premises` was added *from* one of those `assumptions` lists, so this is always truthy. It would only skip a premise if the earlier code let premises into `all_premises` without a corresponding `assumptions_by_node` entry (it doesn't).
   - `entrenchment = self._entrenchment(cur, premise_id)` — an additive score: `+100` for being a premise (always true here), `+50` if `source` set, `+25` if `source_hash` set, `+10 * len(dependents)`, plus a `beliefs_type` bucket (`AXIOM`/`WARNING` 90, `OBSERVATION` 80, `DERIVED` 40, `PREDICTED` 30, `NOTE` 10, default 20).
   - `deps = self._find_dependents(cur, [premise_id])` — **not used for sorting**, only stored for reporting. Note this duplicates the dependents lookup `_entrenchment` already performed.
   - Append a candidate dict.

4. **Sort.** `candidates.sort(key=lambda c: c["entrenchment"])` — ascending, so the least entrenched premise is first.

5. **Return.** No caching, no deduplication, no filtering beyond the `would_resolve` guard.

## Side Effects

- **None on persisted state.** Read-only `SELECT`s; no `INSERT`/`UPDATE`/`DELETE`, no `_log` calls, no commit/rollback.
- **Performance**: O(N·P) DDL calls where N = number of IN nogood nodes and P = number of premises. Each `nid` triggers a recursive DFS (unbounded depth), and each premise triggers `_entrenchment` (which calls another `_find_dependents`) plus a second `_find_dependents`. On deeply nested DAGs with a large premise frontier this becomes a lot of round-trips.

## Error Handling

- **No explicit try/except.** psycopg exceptions (`OperationalError`, `ProgrammingError`, `UndefinedTable`, etc.) propagate to the caller and will abort the surrounding transaction unless the caller has its own savepoint.
- **Missing nodes are silently tolerated** (not found in `node_tvs` → skipped).
- **Cyclic justifications are silently tolerated** by `_trace_assumptions_recursive`'s `visited` set, but a pure cycle contributes no premises (no leaf is appended) — such a root effectively disappears from `all_premises`.
- **A `KeyError` is not raised** for non-existent nogood node IDs, unlike some sibling methods (e.g., `add_nogood` checks existence *before* calling this function).

## Usage Patterns

**Primary caller — `add_nogood`:**

```python
culprits = self._find_culprits_internal(cur, node_ids)
if culprits:
    victim_id = culprits[0]["premise"]   # least entrenched
    ...
else:
    # fallback: retract the node with the fewest dependents
```

The caller treats an empty list as "no premise to blame" and switches to a structural heuristic. Because `add_nogood` calls this *inside* the same transaction as its `INSERT INTO rms_nogoods`, the candidate list reflects exactly the state that is about to become contradictory.

**Public caller — `find_culprits`:**

```python
def find_culprits(self, node_ids):
    with self.conn.cursor() as cur:
        culprits = self._find_culprits_internal(cur, node_ids)
    return {"culprits": culprits}
```

This is a pure introspection API: it returns the full ranked list (including `would_resolve`, `dependent_count`) rather than just the first victim, so a user can reason about the choice.

**Caller obligations:**
1. Provide a transaction-scoped cursor (the function will not open one).
2. Handle an empty list.
3. Treat index `0` as "the recommendation" — but do not mutate state based on other entries without re-checking freshness, since the underlying DB may be concurrently updated between `add_nogood`'s insert and other writers' transactions.

## Dependencies

- `self._trace_assumptions_recursive` — recursive DFS over `rms_justifications` to enumerate premise leaves (cycle-safe via per-call `visited`).
- `self._entrenchment` — additive retraction-resistance score; internally calls `self._find_dependents`.
- `self._find_dependents` — JSONB containment queries (`antecedents @> '["id"]' OR outlist @> '["id"]'`) against `rms_justifications`.
- `self.domain_id` — every query is scoped by it.
- Table `rms_nodes` (`id`, `truth_value`, `source`, `source_hash`, `metadata`) and `rms_justifications` (`node_id`, `antecedents`, `outlist`, `domain_id`).
- Standard library: `json` (used by callees); no direct use here beyond what callees do.

## Topics to Explore

- [function] `reasons/pg.py:_trace_assumptions_recursive` — The recursive walker that defines what a "premise" is; its cycle handling directly shapes the candidate set.
- [function] `reasons/pg.py:_entrenchment` — Defines the score that drives the retraction ordering; the `+100` "is-a-premise" bonus dominates unless source/hash metadata differ.
- [function] `reasons/pg.py:add_nogood` — The consumer that turns `culprits[0]` into a retraction and falls back when `culprits == []`.
- [function] `reasons/pg.py:_find_dependents` — Called (twice) per candidate; understanding its JSONB containment semantics matters for entrenchment accuracy and performance.
- [general] `dependency-directed-backtracking` — The TMS pattern this implements; useful for understanding why entrenchment (not `would_resolve` size) is the current sort key.

## Beliefs

- `_find-culprits-internal-is-read-only` — The function issues only `SELECT` statements and never commits or rolls back, delegating transaction control to the caller.
- `_find-culprits-internal-skips-non-in-nodes` — Only nogood nodes whose `truth_value = 'IN'` contribute assumption traces; `OUT` or missing nodes are silently ignored.
- `_find-culprits-internal-ranks-by-ascending-entrenchment` — Candidates are sorted by `entrenchment` ascending, so `culprits[0]` is the least entrenched premise (the preferred retraction target).
- `_find-culprits-internal-requires-trace-assumptions-recursive` — Candidate premises come exclusively from `_trace_assumptions_recursive`; nodes with any justification are never reported as premises.
- `_find-culprits-empty-list-enables-fallback` — `add_nogood` uses an empty result as the trigger for its "fewest dependents" fallback heuristic.
