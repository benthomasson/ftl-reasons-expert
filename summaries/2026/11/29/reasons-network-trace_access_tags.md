---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: trace_access_tags in reasons/network.py

### 1. Purpose

`trace_access_tags` computes the union of all `access_tags` found in the backward dependency subgraph rooted at `node_id`. It walks from the requested node through every `Justification.antecedents` edge recursively, collecting `metadata["access_tags"]` from every visited node, including the starting node and including derived nodes as well as premises.

It exists to answer questions like: “What access tags are involved anywhere in the support/justification ancestry of this node?” This is useful for auditing, provenance display, or access-control inspection.

It does **not** inspect truth values, justification validity, retraction state, or `outlist` edges. It only follows positive antecedent links.

---

### 2. Contract

**Preconditions**

- `node_id` should be a key in `self.nodes`.
- Each visited `node.metadata` should be a mapping/dict-like object.
- If `"access_tags"` exists on a node, it should be an iterable of hashable values, normally strings.
- Each visited node’s `justifications` should be a list of `Justification`-like objects with `.antecedents`.
- The dependency graph should be finite.

**Postconditions**

- Returns a new `list[str]` containing the deduplicated union of tags.
- The result is sorted lexicographically.
- No network state is mutated.
- Every node reachable from `node_id` by following `justification.antecedents` is visited at most once.
- The starting node’s own `access_tags` are included.
- Missing antecedent node IDs are silently skipped.

**Invariants**

- `visited` prevents infinite recursion on cyclic or repeated paths.
- `all_tags` is a set, so duplicate tags across nodes or paths appear once.
- The traversal order does not affect the returned content, only intermediate collection order.

**Important non-guarantees**

- It does not guarantee that visited nodes are currently `IN`.
- It does not restrict traversal to the currently valid/supporting justification.
- It does not follow `outlist` dependencies.
- It does not recompute inherited tags; it reads whatever is already stored in each node’s `metadata`.

---

### 3. Parameters

**`node_id: str`**

The ID of the node whose backward access-tag subgraph should be traced.

Expected behavior:

- If `node_id` exists, traversal starts there.
- If the node has no tags and no antecedents, returns `[]`.
- If the node is a premise, returns its own tags plus any reachable antecedent tags if malformed premise justifications exist.
- If `node_id` does not exist, raises `KeyError`.
- If `node_id` is not actually a string but is hashable, Python may still use it for dict lookup; the type hint is not enforced.

Edge cases:

- Cycles and self-references are handled by `visited`.
- Duplicate tags are deduplicated.
- Missing antecedent nodes are skipped silently.
- Empty tag lists are harmless.
- A malformed `access_tags` value such as `None`, a non-iterable, or unhashable elements can raise `TypeError`.

---

### 4. Return Value

Returns `list[str]`:

- A sorted list of unique access tags.
- Empty list if no reachable node has any `access_tags`.
- The list is newly constructed by `sorted(all_tags)`; mutating it does not affect node metadata.

The caller must handle:

- `KeyError` when the requested node does not exist.
- Potential `TypeError` if metadata is malformed.
- Potential `RecursionError` on extremely deep dependency chains.
- The fact that the result reflects stored metadata, not a fresh recomputation of inherited tags.

---

### 5. Algorithm

Step-by-step:

1. Check whether `node_id` exists in `self.nodes`.
   - If not, raise:
     ```python
     KeyError(f"Node '{node_id}' not found")
     ```

2. Initialize:
   - `all_tags = set()`
   - `visited = set()`

3. Define nested `_walk(nid)`:

   a. If `nid` is already visited, return.

   b. If `nid` is not in `self.nodes`, return silently.

   c. Mark `nid` visited.

   d. Fetch `node = self.nodes[nid]`.

   e. Add all tags from:
      ```python
      node.metadata.get("access_tags", [])
      ```
      into `all_tags`.

   f. For every justification on the node:
      - For every antecedent ID in `justification.antecedents`:
        - Recursively call `_walk(ant_id)`.

4. Call `_walk(node_id)`.

5. Return:
   ```python
   sorted(all_tags)
   ```

Conceptually, this is a depth-first search over the reverse justification graph using only antecedent edges.

Complexity is approximately:

- Time: `O(V + E + T log T)`, where `V` is reachable nodes, `E` is reachable antecedent edges, and `T` is the number of unique tags.
- Space: `O(V + T)` plus recursion stack depth.

---

### 6. Side Effects

None externally visible.

Internal local state only:

- Creates local `all_tags` and `visited` sets.
- Uses recursion via `_walk`.
- Reads from `self.nodes`, `node.metadata`, and `node.justifications`.

It does **not**:

- mutate metadata,
- recompute truth values,
- call `_inherit_access_tags`,
- call `_propagate_access_tags`,
- write logs,
- modify `dependents`.

---

### 7. Error Handling

Explicit:

- Raises `KeyError` if the root `node_id` is not present in `self.nodes`.

Implicit / propagated:

- Missing antecedent nodes are swallowed by `_walk`:
  ```python
  if nid in visited or nid not in self.nodes:
      return
  ```
  This silently skips dangling antecedent references.
- If `node.metadata.get("access_tags", [])` returns `None` or a non-iterable, `set.update(...)` raises `TypeError`.
- If tags contain unhashable values, `set.update(...)` raises `TypeError`.
- Very deep chains can raise `RecursionError`.
- If the graph is mutated concurrently during traversal, behavior is not protected; this code assumes single-threaded use.

The function does not catch or convert any of these errors.

---

### 8. Usage Patterns

Typical usage:

```python
tags = network.trace_access_tags("claim-123")
```

Common patterns:

- Calling after confirming the node exists.
- Wrapping in `try/except KeyError` when `node_id` comes from user input.
- Using the returned sorted list for display, audit, filtering, or access checks.
- Comparing with `trace_assumptions` when the caller needs only premise IDs.
- Using `explain` when the caller needs the current truth-support explanation rather than a raw tag union.

Caller obligations:

- Do not assume the result contains only currently `IN` nodes.
- Do not assume `outlist`-based dependencies contribute tags.
- Do not assume the result is recomputed from scratch; it reads stored metadata.
- Handle the missing-root `KeyError`.

Related semantics:

- `trace_access_tags` follows the same antecedent direction used by `_inherit_access_tags`.
- It ignores `outlist` even though `outlist` nodes can affect truth values.

---

### 9. Dependencies

Internal:

- `Network.nodes` — node lookup.
- `Node.metadata` — source of `"access_tags"`.
- `Node.justifications` — traversal edges.
- `Justification.antecedents` — recursive backward links.

External:

- Python built-ins only: `set`, `sorted`, recursion.
- No imported modules are directly used by this function.

---

## Topics to Explore

- [file] `reasons/network.py` — Shows how tagging, truth propagation, retraction, and justification semantics fit together.
- [function] `reasons/network.py:_inherit_access_tags` — Explains how access tags are merged into node metadata and why `trace_access_tags` may see cached inherited tags.
- [function] `reasons/network.py:trace_assumptions` — Similar backward traversal, but stops at premises and returns node IDs instead of tags.
- [file] `tests/test_access_tags.py` — Test coverage for tag inheritance, propagation, tracing, cyclic graphs, and edge cases.
- [general] `access-tag-semantics` — Clarify whether access tags are provenance/security labels and whether `outlist` dependencies should ever contribute tags.

## Beliefs

- `trace-access-tags-follows-antecedents-only` — The traversal recurses over `Justification.antecedents` and never over `Justification.outlist` or `Node.dependents`.
- `trace-access-tags-includes-start-node` — The starting node’s own `metadata["access_tags"]` are collected before its antecedents are visited.
- `trace-access-tags-deduplicates-and-sorts` — Tags are stored in a `set` and returned with `sorted()`, so output has no duplicates and is lexicographically ordered.
- `trace-access-tags-raises-keyerror-for-missing-root` — If the requested `node_id` is absent from `self.nodes`, it raises `KeyError` with `Node '<id>' not found`.
- `trace-access-tags-silently-skips-missing-antecedents` — Antecedent IDs not present in `self.nodes` are ignored by `_walk` rather than raising.
