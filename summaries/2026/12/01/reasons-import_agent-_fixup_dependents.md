---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: _fixup_dependents in reasons/import_agent.py

## `_fixup_dependents`

### Purpose
`_fixup_dependents` is an internal repair helper used after bulk import/sync operations. It forces the `Network` to rebuild its reverse dependency registrations from the current node and justification state.

It exists because nodes can be created before some nodes they reference are available. In particular, the import code can add a node whose justification has an `outlist` entry pointing at a node that has not yet been added. `Network.add_node()` therefore cannot register that dependent relationship at creation time. Once all imported nodes exist, `_fixup_dependents()` asks the network to rebuild the dependency cache/index.

The important detail is that `_fixup_dependents()` does **not** implement the rebuild itself. It is a thin wrapper around:

```python
network._rebuild_dependents()
```

The wrapper gives the operation a named local entry point and documents why the rebuild is needed.

---

### Contract

#### Preconditions
- `network` is expected to be a `Network`-like object.
- It must expose the private method `_rebuild_dependents()`.
- The network should already contain the nodes and justifications that need to be reflected in the dependency registry.
- Any referenced nodes that need to be registered should already have been added; the helper does not add missing nodes.

#### Postconditions
- The network’s dependents registry has been rebuilt from its current nodes and justifications.
- The helper itself returns `None`.
- The helper does not recompute truth values, assert nodes, retract nodes, or propagate truth.

#### Invariants
- Dependency registration is treated as derived state that can be rebuilt from `network.nodes` and each node’s justifications.
- Calling the helper repeatedly should be safe if `Network._rebuild_dependents()` is idempotent, which is the expected behavior for a rebuild operation.
- The helper assumes `_rebuild_dependents()` correctly scans all node justifications, including both antecedents and outlists, and repopulates reverse dependency links.

---

### Parameters

- `network`
  - Expected type: `reasons.network.Network` or a compatible object.
  - Must provide `_rebuild_dependents()`.
  - Edge cases:
    - `None` or the wrong type will fail with `AttributeError` when `_rebuild_dependents` is accessed.
    - A mock/test double must implement `_rebuild_dependents()`.
    - An empty network should be safe to pass if `_rebuild_dependents()` handles zero nodes.

There is no type annotation on `network`, so the method requirement is enforced only at runtime.

---

### Return Value

`_fixup_dependents` returns `None`.

It does not return whether anything changed, how many dependencies were rebuilt, or whether any referenced nodes were missing. The caller must continue with the appropriate propagation step separately, usually `network.recompute_all()`.

---

### Algorithm

The function body is a single delegation:

1. Receive the `network` object.
2. Call `network._rebuild_dependents()`.
3. Return implicitly `None`.

All actual dependency reconstruction happens inside `Network._rebuild_dependents()`. The helper does not iterate over nodes, inspect justifications, or mutate node fields directly.

Conceptually, the intended rebuild is:

- Clear any existing reverse dependency registry.
- For each node in `network.nodes`, inspect its justifications.
- For each antecedent and outlist reference, register the current node as dependent on the referenced node.
- Ensure references to nodes that were added after the referring node are now captured.

---

### Side Effects

- Mutates the network’s internal dependent-registration state by calling `_rebuild_dependents()`.
- May allocate or replace internal dependency maps/lists.
- Does not perform I/O.
- Does not intentionally change node truth values.
- Does not intentionally change node text, metadata, or justification lists.
- May be relatively expensive because it rebuilds global dependency state rather than incrementally patching one node.

Because the function is called after nodes have already been added or updated, an exception from `_rebuild_dependents()` would leave the network in a partially mutated state.

---

### Error Handling

There is no error handling inside `_fixup_dependents`.

Possible failures:
- `AttributeError` if `network` does not provide `_rebuild_dependents()`.
- Any exception raised by `Network._rebuild_dependents()` propagates to the caller.
- No validation is performed on node IDs, justification structure, or dangling references.

The helper does not return an error result and does not log failures.

---

### Usage Patterns

`_fixup_dependents` is internal to `reasons/import_agent.py`.

It is called:
- In `_import_claims` after imported claim nodes have been added and before `network.recompute_all()`.
- In `_sync_claims` after add/update/remove operations and before asserting/retracting affected nodes and running `network.recompute_all()`.

It is particularly needed because `_topo_sort_claims()` orders claims only by antecedent dependencies, not by outlist dependencies. That means an outlist target can be added after the node that references it.

A related helper, `_update_node_justifications`, directly calls `network._rebuild_dependents()` when replacing a node’s justification list. So callers that mutate justifications directly should ensure dependency registration is rebuilt, either through that helper or explicitly through `network._rebuild_dependents()` / `_fixup_dependents()`.

---

### Dependencies

- `reasons.network.Network`
  - Specifically, the private method `Network._rebuild_dependents()`.
- No external libraries or module-level imports are used directly by this helper.

The function is tightly coupled to a private method on `Network`, which is acceptable here because it is also an internal helper in the import/sync subsystem.

---

### Assumptions Not Enforced by Types

- `network` is not typed, so nothing statically guarantees it is a real `Network`.
- Nothing guarantees `network._rebuild_dependents()` exists until the call is made.
- The helper assumes `_rebuild_dependents()` can rebuild all dependent links from current state.
- It assumes referenced nodes that should be registered are already present.
- It assumes `_rebuild_dependents()` is safe and meaningful when there are dangling references or partially imported state.
- It assumes dependency registration is derived state and does not need to be preserved incrementally.

---

## Topics to Explore

- [function] `reasons/network.py:Network._rebuild_dependents` — The actual implementation that rebuilds reverse dependency registration from node justifications.
- [function] `reasons/network.py:Network.add_node` — Shows when and why dependencies may fail to register if referenced nodes do not exist yet.
- [function] `reasons/network.py:Network.recompute_all` — Explains how rebuilt dependents are used during truth propagation.
- [function] `reasons/import_agent.py:_topo_sort_claims` — Orders claims only by antecedents, which allows outlist targets to be added later.
- [file] `tests/test_import_agent.py` — Contains tests around import/sync behavior and dependent registration.

## Beliefs

- `_fixup-dependents-delegates-to-rebuild-dependents` — The helper’s entire implementation is a call to `network._rebuild_dependents()`.
- `_fixup-dependents-requires-network-private-method` — It assumes the passed network exposes the private `_rebuild_dependents` method.
- `_fixup-dependents-returns-none` — It has no explicit return statement and therefore returns `None`.
- `_fixup-dependents-precedes-recompute-all` — Import and sync callers invoke it before `network.recompute_all()`.
- `outlist-targets-can-be-added-after-referrers` — The import topological sort ignores outlist edges, so outlist nodes may be added after nodes that reference them.
