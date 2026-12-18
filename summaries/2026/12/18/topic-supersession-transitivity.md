---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Trace `metadata["supersedes"]` (network.py:456) and `metadata["superseded_by"]` (network.py:477) to see how multi-hop replacement is modelled on top of the single-step outlist flip.

## Trace

`reasons/network.py` separates two concerns in `Network.supersede`:

1. **Truth maintenance**: modify the TMS dependency graph by adding the new node to the old node’s `outlist`.
2. **Metadata/bookkeeping**: record replacement links in `metadata["supersedes"]` and `metadata["superseded_by"]`.

Multi-hop replacement is not a separate TMS primitive. It is the same single-step outlist flip applied to several older nodes, discovered by walking `metadata["supersedes"]`.

### 1. Single-step replacement: the outlist flip

For a normal `supersede(old_id, new_id, transitive=False)`, `targets` is just `[old_id]`.

For that target, the code loops over its justifications and appends `new_id` to each justification’s `outlist`; if the target has no justifications, it creates an `SL` justification with `outlist=[new_id]`. It also registers the target as a dependent of `new_id` via `self.nodes[new_id].dependents.add(target_id)`, so when `new_id` changes truth value, the target is recomputed.

The semantic effect is: the old node now has a negative dependency on the new node. If `new_id` is IN, the old node’s justification can no longer support it, so the old node goes OUT. If `new_id` is later retracted and becomes OUT, the old node can come back IN. This is the reversible “outlist flip” described in the `supersede` docstring.

The truth recomputation and propagation happen immediately afterward in the same target loop: `_compute_truth(target_node)` is called, and if the value changed, `_propagate(target_id)` runs.

### 2. Multi-hop discovery via `metadata["supersedes"]`

When `transitive=True`, `supersede` builds a BFS queue starting at `old_id`:

- `queue = [old_id]`
- `seen = {old_id}`
- while the queue is non-empty, pop `nid`
- read `self.nodes[nid].metadata.get("supersedes", [])` at `reasons/network.py:456`
- for each older node in that list, add it to `targets` and continue BFS.

So `metadata["supersedes"]` is treated as a **backward-linked list**: a node’s `supersedes` list points to the older node(s) it replaced. The BFS follows that chain backward and collects all reachable older versions.

Then the same target loop runs for every collected target. That means the new node is appended to the `outlist` of the immediate old node **and** to the outlist of every older ancestor reachable through `supersedes`. The `seen` set prevents cycles, and the `ancestor in self.nodes` check avoids missing nodes.

This is how multi-hop replacement is modelled on top of single-step outlist flips: older nodes accumulate `outlist` entries for every newer replacement. For example, after `A <- B <- C`, `C` may be in both `B`’s outlist and `A`’s outlist. That keeps `A` OUT while any successor `B` or `C` is IN, rather than letting `A` restore prematurely when only the intermediate `B` goes OUT.

### 3. What the two metadata fields mean

`metadata["superseded_by"]` is assigned at `reasons/network.py:477`:

```python
target_node.metadata["superseded_by"] = new_id
```

This runs inside the target loop, so with `transitive=True` it is written for every collected older target. It is effectively a forward/display pointer from an old node to the replacement. The grep results show it consumed by display/export/import/API code such as `reasons/compact.py`, `reasons/export_markdown.py`, `reasons/api.py`, and `reasons/pg.py`. It is not the TMS mechanism that changes truth values; the outlist append is.

Crucially, because the assignment is unconditional, a transitive supersede overwrites `superseded_by` on all older targets. So after `A <- B <- C` with `transitive=True`, both `A` and `B` can end up with `metadata["superseded_by"] == "C"`, even though `B` was the immediate predecessor.

`metadata["supersedes"]` is written at the end of `supersede`, around `reasons/network.py:489-492`:

```python
supersedes = self.nodes[new_id].metadata.get("supersedes", [])
if old_id not in supersedes:
    supersedes.append(old_id)
self.nodes[new_id].metadata["supersedes"] = supersedes
```

Only `old_id` is appended here, not every transitive target. So `new_id.metadata["supersedes"]` records the **immediate** predecessor, while the BFS can walk that chain to reach older ancestors later. This keeps `supersedes` as an immediate-predecessor linked list, while `superseded_by` may become a direct shortcut to the latest replacement.

### 4. Example chain

Start with `A`.

1. `supersede("A", "B")`
   - `A.justifications[*].outlist` gets `"B"`
   - `A.metadata["superseded_by"] = "B"`
   - `B.metadata["supersedes"] = ["A"]`

2. `supersede("B", "C", transitive=True)`
   - BFS starts at `"B"`, reads `B.metadata["supersedes"] == ["A"]`, collects targets `["B", "A"]`
   - `B.outlist` gets `"C"`
   - `A.outlist` gets `"C"` as well, so `A` stays OUT while `C` is IN
   - `B.metadata["superseded_by"] = "C"`
   - `A.metadata["superseded_by"] = "C"`
   - `C.metadata["supersedes"] = ["B"]`

3. `supersede("C", "D", transitive=True)`
   - BFS follows `C -> B -> A`
   - appends `"D"` to the outlists of `C`, `B`, and `A`
   - sets `superseded_by = "D"` on all three
   - `D.metadata["supersedes"] = ["C"]`

The truth flip is still just “`new_id` is IN, so this target is OUT because `new_id` is in its outlist.” The multi-hop part is the metadata-driven fan-out of that same outlist entry to older versions.

### 5. Important caveat

The transitive BFS only follows `metadata["supersedes"]`; it never follows `metadata["superseded_by"]`. Therefore `superseded_by` alone is not enough to reconstruct the transitive chain for future supersessions. The provided observations also do not show `_compute_truth`, so the exact outlist evaluation logic lives there; the behavior above is supported by the TMS docstring and the comments in `supersede`.

Also, `reasons/pg.py` has parallel metadata writes around `pg.py:1688` and `pg.py:1695-1698`, but the provided grep does not show an equivalent transitive BFS in that backend. That is worth checking if the PostgreSQL path must support multi-hop replacement.

## Topics to Explore

- [function] `reasons/network.py:_compute_truth` — Confirms the exact outlist semantics: when a node in an outlist is IN, how the justification fails, and how restoration works.
- [function] `reasons/network.py:supersede` — The main implementation to test directly, especially `transitive=True` vs `transitive=False` behavior on a chain.
- [file] `reasons/pg.py` — Compare the PostgreSQL-backed supersede path around `pg.py:1688` and `pg.py:1695-1698`; verify whether it supports the same transitive metadata walk.
- [file] `tests/test_deduplication.py` — Contains assertions about `metadata["superseded_by"]`; useful for seeing expected single-step and multi-step outcomes.
- [file] `reasons/import_beliefs.py` — Imports `superseded_by` metadata at `import_beliefs.py:253-254`; check whether `supersedes` links are reconstructed for transitive discovery.

## Beliefs

- `supersede-adds-new-id-to-outlist` — For each target node, `Network.supersede` appends `new_id` to every justification’s `outlist`, or creates an `SL` justification with `outlist=[new_id]` if none exist.
- `transitive-supersede-follows-supersedes-links` — With `transitive=True`, `supersede` BFS-expands from `old_id` using each node’s `metadata["supersedes"]` list at `network.py:456` and applies the outlist flip to every reachable older node.
- `superseded-by-is-display-metadata` — `metadata["superseded_by"]` is assigned at `network.py:477` and consumed by display/export/import/API code, but truth changes are driven by outlist updates, not by that field.
- `supersedes-records-immediate-predecessor-only` — After processing targets, `supersede` appends only `old_id` to `new_id.metadata["supersedes"]` at `network.py:489-492`, preserving an immediate-predecessor linked list.
- `transitive-supersede-overwrites-superseded-by` — For every collected transitive target, `target_node.metadata["superseded_by"] = new_id` overwrites earlier values, so older nodes can point directly to the latest replacement.
