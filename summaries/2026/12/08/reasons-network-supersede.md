---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Function: supersede in reasons/network.py

## `Network.supersede`

### Purpose

`supersede(old_id, new_id, transitive=False)` is the high-level API for expressing **version replacement** in the TMS network. It encodes the rule *"believe `old_id` unless `new_id` is believed"* using the justifications' **outlist** mechanism (non-monotonic "unless" semantics — see `_justification_valid`). The design is reversible: if `new_id` later goes `OUT`, the outlist constraint is satisfied again and `old_id` is automatically restored to `IN` without re-derivation.

It also keeps two pieces of **metadata for display/export**: `old_id → superseded_by = new_id` and `new_id → supersedes = [old_id]`. The `supersedes` list is what enables `transitive=True` to chase the chain.

### Contract

**Preconditions**
- `old_id` and `new_id` must both exist in `self.nodes`.
- Caller is responsible for `old_id != new_id` (not enforced).
- Caller is responsible for not creating cycles in the supersession chain (not enforced; only `seen`-set termination is guaranteed).

**Postconditions (per target node)**
- `new_id` is present in the **outlist of every justification** of the target node. If the target was a pure premise (`justifications == []`), a new `Justification(type="SL", antecedents=[], outlist=[new_id])` is appended, converting the premise into an "IN unless `new_id` is IN" derived node.
- `new_id.dependents` contains the target id (so retracting `new_id` will propagate to it).
- `target.metadata["superseded_by"] == new_id`.
- `target.truth_value` is recomputed; if it changed, `_propagate(target)` is invoked.
- For `new_id`: `new_id.metadata["supersedes"]` contains `old_id` (only the direct `old_id`, not transitively discovered ancestors — those are reachable via their own `supersedes` links).

**Invariants maintained (assuming the network was consistent beforehand)**
- `dependents` remains consistent with justifications: because the outlist mutation is mirrored by `new_id.dependents.add(target_id)`, a later `_rebuild_dependents()` would regenerate the same edge.
- Truth values are consistent with `_compute_truth` for every affected node (directly or via propagation).

### Parameters

| Param | Type | Meaning |
|---|---|---|
| `old_id` | `str` | Node to be marked superseded. Must exist. |
| `new_id` | `str` | Node that supersedes `old_id`. Must exist. |
| `transitive` | `bool` (default `False`) | If `True`, also applies the outlist rule to every node reachable backward through `metadata["supersedes"]`. |

Edge cases the code tolerates but does not specially handle:
- Re-superseding the same pair is idempotent for outlists/dependents/metadata; only re-computation and logging repeat.
- `old_id == new_id`: the node gets itself in its own outlist, so it would go `OUT` under self-reference. Nothing prevents this.
- A node already superseded (has `superseded_by`) can be superseded again; metadata is overwritten with the new `new_id`.

### Return Value

```python
{"old_id": str, "new_id": str, "changed": list[str]}
```

`changed` is the union of:
- Every `target_id` whose `truth_value` flipped during this call.
- Every dependent returned by `_propagate(target_id)` (transitively changed nodes).

Callers must handle:
- `changed` may be empty (e.g., target already `OUT`).
- The list is order-dependent (each `target_id` appended before its propagated downstream sets). It is not deduplicated but dedup would be redundant because propagation only appends nodes that actually flipped.
- `changed` may contain ancestors processed earlier in the same call (in transitive mode) if an earlier propagation already flipped them; in that case they will appear once more from the propagation path — practically, most duplicate warnings are avoided because `old_value == new_value` short-circuits.

### Algorithm (step by step)

1. **Validate existence.** Both ids must be in `self.nodes`, else `KeyError`.

2. **Build `targets`.**
   - Default: `[old_id]`.
   - If `transitive`: BFS over `node.metadata.get("supersedes", [])`, guarded by a `seen` set. Nodes missing from `self.nodes` are skipped (defensive against stale metadata). This walks *backward* in time (from `old_id` to older versions).
   - Implementation detail: `queue.pop(0)` on a list is O(n); a `deque` would be customary but changes nothing semantically.

3. **For each `target_id` in `targets`:**
   - **Inject outlist constraint.**
     - If target has justifications: append `new_id` to each justification's `outlist` (deduped).
     - Else (`justifications == []`, i.e. premise): append a new SL justification that has empty antecedents and `outlist=[new_id]`. This is exactly the same pattern used in `challenge` for converting premises.
   - **Register reverse dependency.** `self.nodes[new_id].dependents.add(target_id)`. This is required for later retraction of `new_id` to trigger recomputation.
   - **Record metadata.** `target_node.metadata["superseded_by"] = new_id`.
   - **Recompute truth.** `new_value = self._compute_truth(target_node)`.
     - If `new_value != old_value`: update `truth_value`, append to `changed`, log `"supersede ..."`, then `changed.extend(self._propagate(target_id))`.
     - Else: log `"supersede ... (unchanged)"`.

4. **Record forward supersession on `new_id`.** Append `old_id` to `new_id.metadata["supersedes"]` (deduped). Note this records only the *direct* `old_id`, not the transitive ancestors — those are reachable via their own `supersedes` chains (e.g., `new_id → old_id → ancestor`).

5. Return the dict.

### Side Effects

- **Mutates `Justification.outlist` in place** on every target node. This invalidates any precomputed `content_hash` for those justifications (`content_hash` is computed in `add_node`/`add_justification`, but *not* recomputed here). This is an important divergence from `add_justification` — a subsequent Merkle verify pass could see stale hashes.
- **Appends new `Justification` objects** to premises. These are constructed with `type="SL"` and no `label` / `content_hash`, also diverging from `add_justification`'s normal construction path.
- **Mutates `dependents` sets** (`new_id.dependents`).
- **Mutates `metadata`** on every target and on `new_id`.
- **May mutate `truth_value`** on targets and, transitively, on their dependents.
- **Logs** one or more `"supersede"` entries to `self.log` (including "(unchanged)" entries).
- **Does not** call `_inherit_access_tags`/`_propagate_access_tags`. Containers of derived access tags may become stale — contrast with `add_justification`, which does propagate tags.

### Error Handling

- `KeyError` for missing `old_id` or `new_id`.
- Silent skipping of dangling `supersedes` metadata during the transitive BFS (`if ancestor in self.nodes`).
- No validation of cycles, self-supersession, or type of `metadata["supersedes"]` (assumed to be `list[str]` — a corrupted/string value would iterate characters).
- No exception is raised for idempotent re-supersession; it just logs `(unchanged)`.

### Usage Patterns

Typical calls:

```python
# Version A replaced by version B
net.supersede("belief-42-v1", "belief-42-v2")

# When inserting v3, back-chain so v1 and v2 both yield to v3
net.supersede("belief-42-v2", "belief-42-v3", transitive=True)
```

Caller obligations:
- Do not call with ids that will be deleted; nodes must remain in the network for restoration to work.
- If you rely on Merkle hashes, recompute `content_hash` for the mutated justifications yourself (or call a function that does).
- If access-tag inheritance matters, call `_propagate_access_tags`/`_inherit_access_tags` or `_rebuild_dependents` after supersession.
- Ensure `metadata["supersedes"]` chains are populated before calling `transitive=True`, or the BFS will be a no-op.

### Dependencies

- **Internal models**: `Justification`, `Node` (from `reasons/__init__.py`).
- **Internal methods**: `_compute_truth` (via `_justification_valid`), `_propagate`, `_log`.
- **Metadata contract**: `metadata["supersedes"]` (list of older ids), `metadata["superseded_by"]` (single newer id).
- No external libraries beyond stdlib; no I/O.

### Assumptions not enforced by the type system

1. `metadata["supersedes"]` is a `list[str]` of ids — a malformed value (e.g., a plain string) silently iterates characters.
2. `metadata["superseded_by"]` is a single string; overwriting a previous value hides the earlier direct predecessor even though the outlist may still contain both ids.
3. `old_id != new_id` and no supersession cycles — non-enforcement means `old_id` can be its own outlist member.
4. Justifications' `content_hash` and `label` are *not* refreshed after outlist mutation — any hash-based integrity check downstream will be out of sync.
5. `new_id.dependents` is manually maintained; if some middle-layer code later calls `_rebuild_dependents`, the manual and derived states must agree for correctness — they do, because `_rebuild_dependents` also walks `j.outlist`.

## Topics to Explore

- [function] `reasons/network.py:_justification_valid` — The SL/CP outlist semantics that make supersession reversible; verifying `OUT` restoration depends on it.
- [function] `reasons/network.py:challenge` — Sibling operation that also mutates outlist for defeat; comparing it to `supersede` reveals a shared "convert premise to justified node" pattern.
- [function] `reasons/network.py:_rebuild_dependents` — Canonical dependents index; use it to verify `supersede` keeps the reverse index consistent.
- [file] `tests/test_network.py` — Likely contains the authoritative unit tests for the transitive and restoration behavior of `supersede`.
- [general] `supersedes-chain-integrity` — Investigate whether `metadata["supersedes"]` and `metadata["superseded_by"]` are checked for consistency anywhere (this function trusts them but never validates them).

## Beliefs

- `supersede-uses-outlist-mechanism` — Supersession is implemented by appending `new_id` to each target justification's `outlist`, so SL/CP outlist semantics are what drive the `OUT` outcome.
- `supersede-is-reversible` — Retracting `new_id` restores `old_id` to `IN` as long as `old_id`'s antecedents stay `IN` and no other outlist blocker is present.
- `supersede-mutates-all-justifications` — There is no per-justification granularity: every existing justification of the target receives `new_id` in its outlist.
- `supersede-requires-dependents-registration` — Correct propagation of a later retraction of `new_id` depends on the manual `self.nodes[new_id].dependents.add(target_id)` mutation.
- `supersede-transitive-uses-metadata` — `transitive=True` walks `metadata["supersedes"]`, so completeness of the back-chain depends entirely on that metadata having been populated by prior calls.
