---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: trace_assumptions in reasons/pg.py

# `trace_assumptions(self, node_id, visible_to=None)`

## 1. Purpose

Given any node in the dependency network, return the **set of leaf "premise" nodes** (nodes with no justifications) that the target ultimately rests on. This is the assumption-tracing / assumption-set computation of an ATMS-style justification network: a derived node only exists because some finite set of base assumptions supports it. The function exists so callers can ask *"if I unplug X, which derived beliefs fall over?"* — and is used directly by `_find_culprits_internal` during nogood/backtracking, where the premises of a contradicting node are exactly the candidates whose retraction could resolve the conflict.

## 2. Contract

- **Precondition (assumed, not enforced):** `node_id` is a string that *should* exist in `rms_nodes` for the same `domain_id` as `self`. Not actually validated.
- **Postcondition:** Returns `{"node_id": <input>, "premises": [pid_1, pid_2, ...]}` where every ID in `premises` is a node in the same domain that either (a) has no rows in `rms_justifications`, or (b) doesn't exist at all.
- **Invariants:**
  - `node_id` appears in `premises` iff it has no justifications (or is missing from the DB entirely).
  - `premises` is deduplicated — each ID appears at most once.
  - Only `antecedents` are followed, **never `outlist`**. Outlist nodes are "unless" gates, not positive support, so they are deliberately excluded from the assumption set.
  - The list is in DFS order (pre-order of first-encounter). Callers that need deterministic order must sort.
- **Does NOT enforce:** visibility/access control, existence of `node_id`, or cycle-freedom of the underlying graph (though it tolerates cycles).

## 3. Parameters

| Param | Type | Meaning |
|---|---|---|
| `node_id` | `str` | Any node ID. **May be non-existent** — the code treats "no justifications found" identically for "premise" and "missing node", and silently returns the input itself in the premises list. |
| `visible_to` | `Iterable[str] \| None` | **Dead parameter.** Declared for consistency with other read APIs, but never passed to `_trace_assumptions_recursive` and never consulted. No access filtering is performed, so callers must filter premises themselves. |
| `self.domain_id` | captured as `pid` | Read into a local but also unused in the outer method — the real `pid` usage is in the recursive helper. |

## 4. Return Value

```python
{"node_id": <original input>, "premises": [<str>, ...]}
```

- For a premise node: `premises == [node_id]` (single self-reference).
- For a derived node: all transitive leaves via antecedent edges.
- For a missing node: `premises == [node_id]` — **identical to a real premise**. There is no way for the caller to distinguish an absent node from a genuine root assumption using this return value alone.
- The caller must handle ordering and visibility; neither is normalized.

## 5. Algorithm (with helper walkthrough)

The outer method is pure orchestration:

1. Capture `self.domain_id` (unused locally).
2. Allocate `premises = []` (output accumulator) and `visited = set()` (cycle guard, **shared across the entire DFS** so the same node is never re-expanded).
3. Open a cursor with `with self.conn.cursor() as cur:` — psycopg v3's context manager closes the cursor at exit, but **does not commit anything**.
4. Delegate to `_trace_assumptions_recursive(cur, node_id, premises, visited)`.
5. Return the `{node_id, premises}` dict.

The recursive helper does the actual work, depth-first:

1. **Cycle guard**: `if node_id in visited: return` — then always `visited.add(node_id)`. This `add` happens *before* the DB query, so even a node that throws later still counts as visited (though no code here throws).
2. **Fetch justifications**: `SELECT type, antecedents FROM rms_justifications WHERE node_id = %s AND domain_id = %s`. `type` is fetched but **never used** (both SL and CP branches are treated identically for assumption tracing — only the antecedent edges matter). `outlist` is not even selected.
3. **Base case**: if `justs` is empty (either a real premise or a missing node), append `node_id` to `premises` (guarded against duplicates) and return.
4. **Recurse**: for every row, if `ants` is a `str`, decode it with `json.loads` (defensive — psycopg normally returns JSONB already-parsed). For each `ant_id` in the antecedent list, recurse into `_trace_assumptions_recursive`.

Depth-first, antecedent-list-order traversal means the result order mirrors the graph traversal from the query's row order (`SELECT ...` with no `ORDER BY`) — not formalised and therefore not stable across schema/index changes.

## 6. Side Effects

- **Read-only.** No `INSERT`/`UPDATE`/`DELETE`, no `self.conn.commit()`. Because `autocommit=False` on the connection (see `__init__`), the read occurs inside whatever transaction is active and relies on peers to commit; there is no explicit per-call transaction.
- Opens and closes a cursor via the `with` block.
- Mutates only the caller-provided `premises` list and `visited` set (which are local to `trace_assumptions` but shared intra-call with the recursion).
- No logging, no external I/O beyond Postgres.

## 7. Error Handling

- **No exceptions on missing `node_id`** — the missing-node case is silently folded into the "premise" case (see §3, §4). Unlike `show_node`, `trace_access_tags`, and `_trace_access_tags_recursive` (which raises `KeyError` on missing rows), this function does not.
- **No `PermissionError`** even if `visible_to` is supplied and the node would be hidden from the caller — `visible_to` is ignored entirely. This is an asymmetry with `show_node`, `get_status`, `trace_access_tags`, etc.
- **Cycles** in antecedents are silently tolerated via `visited`; no error is raised, but the returned set will be a finite subset of leaves reachable before the cycle closes.
- **Malformed JSON** in `antecedents` would raise `json.JSONDecodeError` from `json.loads` — not caught here. (In practice JSONB round-trips through psycopg as `list`, so the `isinstance(ants, str)` branch normally never fires.)
- **Missing resolved refs**: `truth_cache.get(a, "OUT")` elsewhere treats missing antecedents as OUT; here, `_trace_assumptions_recursive` on a missing ref would treat it as a premise. So a dangling antecedent target silently becomes a "phantom premise" in the result.

## 8. Usage Patterns

- **Internal use:** `_find_culprits_internal` calls `self._trace_assumptions_recursive(cur, nid, premises, visited)` directly, bypassing the wrapper. The wrapper exists for external/CLI/API callers (inferred from the sibling `explain_node` which is the public equivalent for explain output).
- **Pattern:** typically called once per derived node when you want to ask *"which base premises support this belief?"* — then filtered against specific candidate premises to compute the blast radius of a retraction.
- **Caller obligations:**
  - Do **not** rely on `premises` ordering.
  - Do **not** rely on `visible_to` having filtered anything.
  - Check node existence yourself first if you need to distinguish "no assumptions" from "node not found" — otherwise the two are indistinguishable.
  - Because the helper is offset by one edge, `trace_assumptions(X)` includes `X` itself in `premises` when `X` is a premise. Strip `node_id` from the list before treating elements as "implicit assumptions of X" when `X` is itself a root.

## 9. Dependencies

- **`psycopg` (v3)** — connection/cursor and default `dict_row` per connection setup; this function only uses positional tuple rows.
- **`json`** — module-level import; used defensively here for `antecedents` decoding.
- **Schema tables** — `rms_justifications(node_id, domain_id, antecedents JSONB)`. The `antecedents` column is scanned via `@> %s::jsonb` in the sibling `_find_dependents`, but here it's read raw and iterated in Python — no GIN index helps this query shape.
- **Recursive helper** `self._trace_assumptions_recursive` — always present on the same class; if a subclass overrides the recursion but leaves `trace_assumptions` unchanged, the override is picked up.
- **`self.domain_id`** and **`self.conn`** — established in `__init__`.

---

## Topics to Explore

- [function] `reasons/pg.py:_find_culprits_internal` — The primary consumer of this tracing; shows how the premise set is scored by entrenchment to pick a retraction victim
- [function] `reasons/pg.py:_trace_access_tags_recursive` — A parallel recursive traversal over the same antecedents that *does* honor metadata; useful to contrast with the `visible_to`-ignoring behavior here
- [function] `reasons/pg.py:explain_node` — The complementary "explain" operation that returns justification steps instead of the collapsed leaf set
- [file] `tests/test_backtracking.py` — Behavioural tests pinning down what counts as a premise when backtracking, which is where this function's assumptions matter operationally
- [general] `assumption-set-vs-outlist-semantics` — Why `outlist` edges are excluded from the trace and how that affects what "support" means for a belief with exceptions

---

## Beliefs

- `trace-assumptions-traverses-antecedents-only` — The DFS follows only the `antecedents` field of `rms_justifications`; `outlist` is never selected or traversed, so exception gates are excluded from the returned premise set.
- `trace-assumptions-ignores-visible-to` — `visible_to` is accepted but never forwarded to `_trace_assumptions_recursive`, so hidden nodes' premise chains are included in the result.
- `trace-assumptions-treats-missing-nodes-as-premises` — A `node_id` absent from `rms_nodes` returns `{"node_id": node_id, "premises": [node_id]}`, indistinguishable from a real premise node.
- `trace-assumptions-uses-shared-visited-set-for-cycle-safety` — The `visited` set is allocated once per public call and shared across all recursive branches, preventing re-expansion of nodes reached by multiple paths.
- `trace-assumptions-is-read-only` — The function performs no `INSERT`/`UPDATE`/`DELETE` and never calls `self.conn.commit()`, so it cannot mutate network state.
