---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: _inherit_access_tags in reasons/network.py

# `_inherit_access_tags`

## Purpose

`_inherit_access_tags` is a private `Network` helper that merges a node's current `metadata["access_tags"]` with the `access_tags` of all direct justification antecedents.

It exists so derived nodes can inherit visibility/authorization-style tags from the nodes they depend on. For example, if a derived belief depends on antecedents tagged `["internal", "sensitive"]`, the derived node should also carry those tags.

It is intentionally small and single-purpose. It does **not** recursively walk the graph or propagate changes to dependents — that is handled by `_propagate_access_tags`.

## Contract

### Preconditions

- `node` is expected to be a `Node`-like object with:
  - `node.justifications`: an iterable of `Justification` objects
  - `node.metadata`: a mutable dictionary
- Each `metadata.get("access_tags", [])` is expected to be an iterable of hashable, mutually sortable values, normally strings.
- `self.nodes` is expected to map node IDs to `Node` objects.
- The node does not strictly have to already exist in `self.nodes` for this method to run, but normal callers pass network nodes.

### Postconditions

- If `node.justifications` is empty, the function returns immediately and changes nothing.
- Otherwise it computes:
  - the node's current `access_tags`, plus
  - the `access_tags` of every antecedent of every justification that exists in `self.nodes`.
- If the resulting union is non-empty, it writes:
  ```python
  node.metadata["access_tags"] = sorted(inherited)
  ```
  where `inherited` is a `set`, so duplicate tags are removed and the result is sorted.
- If the resulting union is empty, it does not assign anything. In particular, it does not create an empty `access_tags` key.

### Important invariants and non-guarantees

- **Only direct antecedents are read.** The method does not recurse into the graph.
- **`outlist` nodes are ignored.** Only `j.antecedents` contribute tags.
- **All justifications are considered**, regardless of whether they are currently valid or whether their antecedents are `IN`.
- **Existing node tags are preserved.** This is additive union, not a full recomputation.
- **Stale inherited tags are not removed.** If an antecedent previously contributed a tag and later no longer does, this method will not remove the old tag because the node's current tags seed the union.
- The method does not verify that `node` is already present in `self.nodes`.

## Parameters

### `node: "Node"`

The node whose `access_tags` should be updated.

Expected shape:

```python
node.justifications  # iterable of Justification
node.metadata        # dict
node.metadata.get("access_tags", [])
```

Edge cases:

- If `node.justifications` is empty, the node is treated like a premise and left unchanged.
- If `node.metadata` lacks `"access_tags"`, it starts from an empty set.
- If `node.metadata["access_tags"]` is `None`, iterating it via `set(...)` will raise `TypeError`.
- If an antecedent ID is not in `self.nodes`, it is silently skipped.
- If an antecedent lacks `access_tags`, it contributes nothing.
- If tags are not mutually sortable, `sorted(inherited)` may raise `TypeError`.
- If tags are unhashable, building the `set` may raise `TypeError`.

## Return Value

Returns `None`.

All observable behavior is through mutation of `node.metadata`. Callers should inspect `node.metadata["access_tags"]` after the call if they need the resulting tags.

## Algorithm

1. If `node.justifications` is empty, return immediately.
2. Initialize `inherited` as a `set` containing the node's current access tags:
   ```python
   inherited = set(node.metadata.get("access_tags", []))
   ```
3. Iterate through every justification on the node.
4. For each justification, iterate through every antecedent ID in `j.antecedents`.
5. If that antecedent ID exists in `self.nodes`, read its access tags and union them into `inherited`:
   ```python
   inherited.update(self.nodes[ant_id].metadata.get("access_tags", []))
   ```
6. If `inherited` is non-empty, overwrite `node.metadata["access_tags"]` with a sorted list version of the union.
7. If `inherited` is empty, leave `node.metadata` unchanged.

## Side Effects

- Mutates `node.metadata["access_tags"]` when the computed union is non-empty.
- Does not mutate antecedent nodes.
- Does not update `node.dependents`, truth values, logs, or any other network state.
- Does not call `_log`.
- Does not perform I/O.
- Does not propagate tags to dependents; that is a separate operation.

## Error Handling

The function has no explicit `try`/`except` and does not return error values.

Potential exceptions:

- `AttributeError` if `node` lacks `metadata` or `justifications`.
- `TypeError` if `metadata["access_tags"]` is not iterable, contains unhashable values, or contains mixed types that cannot be sorted.
- `TypeError` if `metadata["access_tags"]` is `None`.

Silently ignored situations:

- Antecedent IDs not present in `self.nodes`.
- Antecedents without `access_tags`.
- Empty resulting tag sets, which leave metadata untouched.

## Usage Patterns

This method is called by `Network` at several points:

1. In `add_node`, after the node has been inserted into `self.nodes` and before initial truth computation.
2. In `add_justification`, after appending a new justification to an existing node, followed by `_propagate_access_tags(node_id)`.
3. In `_propagate_access_tags`, once per dependent node whose tags may need to be recomputed after an upstream tag change.

Typical caller responsibilities:

- Ensure `node.metadata` and `node.justifications` are valid.
- Ensure `access_tags` values are strings or at least hashable/sortable if sorting is desired.
- Call `_propagate_access_tags` if changes must flow to downstream dependents.
- Do not rely on this method to remove tags when justifications or antecedent tags change, because it only unions with the node's current tags.

## Dependencies

Internal dependencies:

- `Node` — indirectly through `node.justifications`, `node.metadata`, and `self.nodes`.
- `Justification` — indirectly through `j.antecedents`.
- `self.nodes` — the network's node registry.

No external modules are used.

## Topics to Explore

- [function] `reasons/network.py:_propagate_access_tags` — Shows how access-tag changes are propagated forward through dependents via BFS.
- [function] `reasons/network.py:trace_access_tags` — Traces the full backward dependency subgraph for tags, unlike the direct-antecedent behavior of `_inherit_access_tags`.
- [function] `reasons/network.py:add_justification` — Demonstrates the intended call order of `_inherit_access_tags` and `_propagate_access_tags`.
- [general] `access-tag-staleness` — Explores what happens when justifications are removed or converted to premises, since `_inherit_access_tags` does not remove stale inherited tags.
- [file] `tests/test_network.py` — Likely contains coverage for access-tag inheritance and propagation behavior.

## Beliefs

- `access-tags-inherit-only-direct-antecedents` — The function reads tags only from `j.antecedents`; it does not recurse or inspect `j.outlist`.
- `access-tag-inheritance-is-additive` — Existing node tags are unioned with antecedent tags, so previously inherited tags are not removed by this function.
- `access-tag-inheritance-ignores-truth-values` — Tags are collected from every antecedent of every justification regardless of whether the antecedent is `IN` or `OUT`.
- `access-tag-key-created-only-when-union-nonempty` — `node.metadata["access_tags"]` is assigned only when the computed union is non-empty.
- `access-tag-propagation-requires-explicit-bfs` — `_inherit_access_tags` updates only the supplied node; forwarding changes to dependents is handled separately by `_propagate_access_tags`.
