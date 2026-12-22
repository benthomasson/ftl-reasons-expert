---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Function: _update_node_justifications in reasons/import_agent.py

# `_update_node_justifications`

A two-line mutation primitive that hot-swaps a node's justification list **and** repairs the network's reverse-dependency index, which would otherwise go stale. The function body is trivial; everything interesting is *why* the second line exists and what the caller must do around it.

## 1. Purpose

An RMS `Network` maintains a dependents registry — a reverse index mapping each node to the nodes whose justifications reference it (via `antecedents` and `outlist`). That index is what drives truth-value propagation: when a node flips IN/OUT, its *dependents* are what get recomputed.

`add_node` populates this registry at creation time, but that registration is best-effort (forward references to not-yet-created nodes get missed — that's the whole reason `_fixup_dependents` exists). During **sync** (`_sync_claims`, "remote wins"), existing nodes need their justifications *replaced in place*. You can't go through `add_node` (the node exists), and you can't just assign `node.justifications = [...]`, because:

- new antecedent/outlist references would never be registered → **missed propagation** (a belief could stay IN after its support is retracted), and
- removed references would leave stale entries → **wasted or incorrect propagation**.

This helper packages the two steps that must always go together: swap the list, rebuild the registry. It exists so no caller can mutate justifications while forgetting the fixup.

## 2. Contract

**Preconditions**
- `node_id` is an existing key in `network.nodes` (otherwise `KeyError`).
- `network` is a `Network` exposing a callable `_rebuild_dependents()` — a *private* method reached into from outside the class.
- `new_justifications` is a list of `Justification` objects whose antecedent/outlist IDs are fully namespaced (e.g., `aap-expert:bel-17`) and resolvable in the network. **Not validated here** — dangling references are accepted silently and only surface later during `recompute_all()`.

**Postconditions**
- `network.nodes[node_id].justifications is new_justifications` — the list is stored **by reference**, not copied.
- The dependents registry is globally consistent with every node's current justifications.

**Invariants / non-goals**
- Truth values are **not** recomputed. The node keeps its old `truth_value` and `metadata` (including `_retracted`), which may now be stale relative to its new support. This is deliberate: `_sync_claims` batches all mutations, then runs `assert_node` for resurrected nodes and `recompute_all()` at the end.

**Assumptions not enforced by the type system**
- Duck-typed access to `network._rebuild_dependents` — passing anything Network-shaped-but-not-Network fails only at runtime with `AttributeError`.
- Node objects are mutable attribute holders accepting `justifications` assignment.
- The caller will not reuse or mutate the passed list afterward (it's now the node's list).
- Single-threaded execution; no locking.
- Nothing prevents a caller from rewriting the `agent:active`/`agent:inactive` kill-switch nodes' justifications — the function doesn't protect infrastructure nodes.

## 3. Parameters

| Parameter | Type | Meaning / edge cases |
|---|---|---|
| `network` | `Network` | The RMS network. Needs `nodes` (id → node dict) and `_rebuild_dependents`. |
| `node_id` | `str` | Fully-namespaced key (e.g., `"rhel-expert:BEL-17"`). Must match an existing key; no existence check. |
| `new_justifications` | `list[Justification]` | The **complete replacement set** — not a merge/patch. In the sync flow it always has ≥1 element because `_build_justifications` falls back to a bare `SL` justification with `agent:inactive` in the outlist. An empty list would be accepted here but would strip all support from the node. |

## 4. Return Value

`None`. Purely side-effecting. Consequently, the helper cannot tell the caller "anything changed" — that's why every call site compares old vs. new with `_justifications_match` *before* invoking it, and tracks the `changed` flag itself (which feeds the `beliefs_updated` vs. `beliefs_unchanged` sync statistics).

## 5. Algorithm

1. `network.nodes[node_id]` — dict lookup; raises `KeyError` if absent.
2. Assign the new list to the node's `justifications` attribute — wholesale replacement, by reference.
3. `network._rebuild_dependents()` — global rescan of *all* nodes' justifications to reconstruct the reverse-dependency index.

That's it. Note what's absent: no truth-value recomputation, no `_retracted`/metadata touching, no deduplication, no validation of referenced IDs.

## 6. Side Effects

- Mutates the target node's `justifications` (the old list is dropped, not merged).
- Mutates network-internal state: the dependents registry is fully rebuilt.
- **Performance note:** the rebuild is global, not incremental. `_sync_claims` can invoke this once per changed claim, *and* still calls `_fixup_dependents(network)` (another full rebuild) after the loop. So a sync with *k* changed justifications does O(k × total nodes) rebuild work. This is redundant for that one caller — but it makes the helper safe as a standalone primitive that always leaves the registry consistent. Batch-then-rebuild-once would be faster at the cost of an unsafe window.

## 7. Error Handling

No `try`/`except` anywhere — this is a low-level primitive that trusts its inputs, and failures are loud:

- `KeyError` if `node_id` is missing — propagates uncaught. All three current call sites are inside an `if node_id in network.nodes:` branch, so it can't fire in practice.
- `AttributeError` if `network` lacks `_rebuild_dependents` or the node rejects attribute assignment.
- Dangling references to nonexistent node IDs in `new_justifications` are **swallowed** here — they'll only manifest as mispropagation during a later recompute, which is the nastiest failure mode this function can indirectly cause. The topo-sorted import order in `_sync_claims` and the prefixing in `_build_justifications` are what prevent this, not the function itself.

## 8. Usage Patterns

Exactly **three call sites, all in `_sync_claims`'s existing-node branch**, all following this shape:

```python
new_justs = _build_justifications(claim, prefix, inactive_id, agent_name)
if not _justifications_match(node.justifications, new_justs):
    _update_node_justifications(network, node_id, new_justs)
    changed = True
```

The three branches differ in what happens *around* the call:

1. **OUT, no raw justifications** (bare-premise retraction): replace with the fallback kill-switch justification, then queue in `retract_after`.
2. **OUT, with justifications** (locked OUT): replace, set `metadata["_retracted"]`, force `truth_value = "OUT"` — the node stays OUT but keeps its support so the remote can resurrect it later.
3. **IN**: replace, clear `_retracted`, and queue in `assert_after` if the node is currently OUT.

Caller obligations after using this helper: run `_fixup_dependents`, process `assert_after` via `network.assert_node`, call `network.recompute_all()`, then process `retract_after` via `network.retract`. Without that tail, truth values stay stale.

Note that `_import_claims` never calls it — plain import *skips* existing node IDs rather than updating them. Only sync does in-place replacement.

## 9. Dependencies

- `.network.Network` — used via duck typing only: `nodes` dict + private `_rebuild_dependents()`. This is an encapsulation trade-off the codebase accepts (its sibling `_fixup_dependents` does the same reach-in).
- `Justification` (package root) — the element type of the list; never inspected here, just forwarded to the rebuild.
- Upstream producers of its inputs: `_build_justifications` (ID prefixing + `agent:inactive` outlist injection) and `_justifications_match` (the change-detection gate — note it's order-sensitive via `zip`, so a reordered justification list counts as a change and triggers a rebuild).

---

## Topics to Explore

- [function] `reasons/network.py:_rebuild_dependents` — The private method doing all the real work here; what the dependents registry actually contains and how `recompute_all` consumes it during propagation.
- [function] `reasons/import_agent.py:_sync_claims` — The sole caller; shows how justification replacement interacts with `_retracted`, `assert_after`, `retract_after`, and the final `recompute_all()` ordering.
- [function] `reasons/import_agent.py:_build_justifications` — Constructs the replacement lists, including the kill-switch outlist injection and the empty-fallback justification that guarantees non-empty input.
- [function] `reasons/import_agent.py:_justifications_match` — The equivalence gate that decides whether this helper runs at all; worth checking its order-sensitivity and what it ignores.
- [file] `tests/test_import_agent.py` — Sync update/retract/resurrection scenarios that exercise this helper end-to-end.

## Beliefs

- `update-node-justifications-requires-existing-node` — Raises `KeyError` when `node_id` is absent from `network.nodes`; all three call sites are guarded by a `node_id in network.nodes` check.
- `update-node-justifications-causes-global-dependents-rebuild` — Every invocation rescans the entire network's justifications via `network._rebuild_dependents()`, not just the target node's registrations.
- `update-node-justifications-preserves-stale-truth-values` — Never modifies `truth_value` or `metadata`; propagation is deferred to the caller's `recompute_all()`/`assert_node()` calls.
- `update-node-justifications-stores-list-by-reference` — Assigns the caller's list object directly to `node.justifications` without copying, so later caller-side mutation would silently alter the node.
- `justifications-match-prevents-needless-rebuilds` — `_sync_claims` invokes this helper only when `_justifications_match` reports a difference, so unchanged beliefs skip the global rebuild and are counted as `beliefs_unchanged`.
