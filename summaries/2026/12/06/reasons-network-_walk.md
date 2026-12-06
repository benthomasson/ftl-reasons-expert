---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Function: _walk in reasons/network.py

## `_walk` in `reasons/network.py`

This is the nested recursive helper defined inside `Network.trace_access_tags`. A similarly named helper exists in `trace_assumptions`, but the provided snippet is the access-tag traversal.

### Purpose

`_walk` performs a backward depth-first traversal of a node’s justification dependency graph and accumulates every `access_tags` value it finds into the closure variable `all_tags`.

It exists so `trace_access_tags` can compute the union of access tags over the entire reachable dependency subgraph rooted at a node, not just the node’s own tags or its direct antecedents.

### Contract

Preconditions:

- `self.nodes` is a dict-like mapping of node ID to `Node`.
- The outer `trace_access_tags` call has already validated that the root `node_id` exists.
- `visited` and `all_tags` have been initialized in the enclosing scope.
- Node metadata is expected to be a dict-like object.
- `node.justifications` is expected to be an iterable of justification objects.
- `justification.antecedents` is expected to be an iterable of node IDs.

Postconditions after `_walk(root)` completes normally:

- `visited` contains every existing node reachable from `root` by following `justification.antecedents` recursively.
- `all_tags` contains the union of `metadata["access_tags"]` from all visited existing nodes.
- The starting node’s tags are included.
- Missing node IDs are silently skipped.
- Cycles are prevented by `visited`.
- The function itself returns `None`; all results are communicated through closure mutation.

Important invariants:

- `_walk` follows only `antecedents`, not `outlist` and not `dependents`.
- It does not check truth values, retraction status, `_retracted`, or justification validity.
- It includes tags from all justifications, including alternative justifications that may not currently be the supporting justification.

### Parameters

- `nid: str` — the node ID to visit.

Expected values:

- Normally a string key present in `self.nodes`.
- If `nid` is missing from `self.nodes`, `_walk` returns immediately.
- If `nid` is already in `visited`, `_walk` returns immediately.

Edge cases:

- A dangling antecedent ID is passed recursively, then rejected by `nid not in self.nodes`.
- A cyclic graph is handled because each existing node is added to `visited` before traversing its antecedents.
- A repeated reachable node is processed only once.
- A missing node ID is not added to `visited`, so repeated references to the same missing node will each hit the early return.
- No type checking is performed on `nid`; passing an unhashable value would fail when checking `nid in visited`.

### Return Value

`_walk` always returns `None` on normal completion.

The caller does not use a return value. Instead, the outer `trace_access_tags` method reads the mutated closure variables:

- `visited` is used only internally for deduplication/cycle prevention.
- `all_tags` is used to produce the final sorted list.

`trace_access_tags` ultimately returns `sorted(all_tags)`.

### Algorithm

Step by step:

1. Check whether `nid` has already been visited:
   ```python
   if nid in visited or nid not in self.nodes:
       return
   ```

   This is both the cycle guard and the missing-node guard.

2. Mark the node as visited:
   ```python
   visited.add(nid)
   ```

3. Fetch the node:
   ```python
   node = self.nodes[nid]
   ```

4. Add the node’s access tags to the accumulated set:
   ```python
   all_tags.update(node.metadata.get("access_tags", []))
   ```

   If the node has no `access_tags`, the default empty list contributes nothing.

5. Iterate over all justifications on the node:
   ```python
   for j in node.justifications:
   ```

6. For each justification, iterate over its antecedents:
   ```python
   for ant_id in j.antecedents:
   ```

7. Recurse into each antecedent:
   ```python
   _walk(ant_id)
   ```

Because this is depth-first, the first branch is explored fully before sibling antecedents are visited. The `visited` set prevents revisiting nodes reached through multiple paths or cycles.

Conceptually, for each node this implements:

```text
visit node
collect node.access_tags
for each justification:
    for each antecedent:
        visit antecedent
```

It is a backward reachability traversal over the antecedent edges of the justification graph.

### Side Effects

`_walk` mutates only closure-local state:

- Adds existing node IDs to `visited`.
- Adds tag values to `all_tags`.

It does not mutate:

- `self.nodes`
- `Node` objects
- `Node.metadata`
- `Justification` objects
- network logs
- repository files

It performs no I/O and no logging.

The recursion itself consumes Python call stack frames. Very deep dependency chains can raise `RecursionError`.

### Error Handling

`_walk` has no explicit error handling.

Behavior:

- Missing node IDs are silently ignored.
- Dangling antecedent references are silently ignored because the recursive call immediately returns.
- The root node missing case is handled by the outer `trace_access_tags`, which raises `KeyError`.
- If `metadata["access_tags"]` exists but is not iterable, `set.update` may raise `TypeError`.
- If `metadata` is not dict-like, `.get` may raise `AttributeError`.
- If `access_tags` contains unhashable values, `set.update` may raise `TypeError`.
- If `node.justifications` or `justification.antecedents` is not iterable, iteration raises `TypeError`.
- If the graph is extremely deep, recursion can raise `RecursionError`.
- Exceptions are not caught, logged, or converted.

So `_walk` is intentionally permissive about missing graph references but not defensive about malformed metadata or malformed justification structures.

### Usage Patterns

`_walk` is not part of the public API. It is defined once per `trace_access_tags` call and captures:

- `self`
- `visited`
- `all_tags`

It is invoked exactly once by the outer method:

```python
_walk(node_id)
return sorted(all_tags)
```

Callers should use `trace_access_tags(node_id)` rather than trying to access `_walk`, which is not visible outside the method.

The outer method validates the root node and raises `KeyError` if it does not exist:

```python
if node_id not in self.nodes:
    raise KeyError(f"Node '{node_id}' not found")
```

### Dependencies

`_walk` depends on:

- `self.nodes` — mapping from node ID to `Node`.
- `Node.metadata` — expected to support `.get("access_tags", [])`.
- `Node.justifications` — iterable of justifications.
- `Justification.antecedents` — iterable of antecedent node IDs.
- Python’s set membership and recursion machinery.

It does not depend on external modules or I/O.

### Assumptions Not Enforced by Type System

Several important assumptions are runtime assumptions only:

- `metadata.get("access_tags", [])` should return an iterable of hashable strings. If it returns a string, `all_tags.update()` will add individual characters.
- `access_tags` values must be mutually sortable because the outer method returns `sorted(all_tags)`.
- `antecedents` should contain valid string node IDs or at least hashable values.
- `justifications` should never be `None`.
- The traversal intentionally ignores `outlist` edges; callers expecting inhibition/retraction dependencies to be traced would be surprised.
- The traversal intentionally ignores truth values and retraction metadata.
- The traversal includes tags from all justifications, not only the currently valid or supporting justification.
- The function is not thread-safe against concurrent mutation of `self.nodes` during traversal.

## Topics to Explore

- [function] `reasons/network.py:trace_access_tags` — The outer method that validates the root, initializes traversal state, and returns the sorted tag union.
- [function] `reasons/network.py:_inherit_access_tags` — Shows how access tags are propagated forward into derived nodes, contrasting with this backward trace.
- [function] `reasons/network.py:trace_assumptions` — Contains another nested `_walk` that follows antecedent edges but collects premises instead of tags.
- [file] `tests/test_network.py` — Likely exercises access-tag inheritance, tracing, and dependency traversal behavior.
- [general] `access-tags-semantics` — The expected shape, inheritance rules, and intended meaning of `metadata["access_tags"]`.

## Beliefs

- `walk-is-nested-helper` — `_walk` is a local recursive DFS helper inside `Network.trace_access_tags`, not a class method.
- `walk-traverses-antecedents-only` — It follows only `Justification.antecedents`, ignoring `outlist` and `dependents`.
- `walk-collects-tags-from-all-visited-nodes` — It adds `metadata.get("access_tags", [])` from every reachable existing node, including non-premises.
- `walk-uses-visited-to-prevent-cycles` — The `visited` set prevents infinite recursion on cyclic justification graphs and repeated traversal.
- `walk-silently-skips-missing-nodes` — Missing node IDs, including dangling antecedents, cause an immediate return with no exception or warning.
