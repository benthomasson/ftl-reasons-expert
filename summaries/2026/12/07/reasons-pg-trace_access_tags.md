---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: trace_access_tags in reasons/pg.py

# `trace_access_tags` in `reasons/pg.py`

## Purpose

`PgApi.trace_access_tags()` computes the union of `access_tags` metadata over a node and its transitive dependency chain. It exists to let callers audit what access tags a belief structurally depends on, without loading the whole network into memory.

The traversal is structural: it follows `antecedents` recorded in `rms_justifications`, not the current truth-value proof or `outlist` blockers.

## Contract

### Preconditions

- `self` is a `PgApi` instance with a live PostgreSQL connection and a valid `domain_id`.
- The database schema has `rms_nodes` and `rms_justifications`.
- `node_id` identifies a node in `self.domain_id`.
- `visible_to` is either `None` or an iterable/container of tag strings.
- Node metadata is expected to be a JSON object, and `metadata.access_tags`, when present, is expected to be a list of strings.

### Postconditions

- Returns:
  ```python
  {"node_id": node_id, "access_tags": sorted(all_tags)}
  ```
- `access_tags` contains the unique tags found on the root node and every reachable antecedent via all justifications of each visited node.
- The result is lexicographically sorted.
- No persistent state is modified.

### Invariants

- Each reachable node is visited at most once, via the `visited` set.
- The search stays within `self.domain_id`.
- Only `antecedents` are followed; `outlist` nodes are not traversed.
- Recursive traversal does not re-check `visible_to`; only the root node is visibility-checked.

## Parameters

### `node_id`

The root node ID to trace. It is expected to exist in `rms_nodes` for `self.domain_id`.

If it does not exist, the method raises `KeyError`.

### `visible_to=None`

Optional access-tag context for the root node.

- If `None`, no visibility check is performed.
- If provided, `_is_visible(meta, visible_to)` is called on the root node’s metadata.
- `_is_visible` uses all-tags semantics: every tag in the node’s `access_tags` must be present in `visible_to`.
- A node with no `access_tags` is always visible.

Edge cases:

- `visible_to=set()` denies any root node that has at least one access tag.
- Passing a plain string is technically iterable, but `_is_visible` would test characters rather than whole tags. Callers should pass a set/list/tuple of tag strings.
- `visible_to` is not enforced on recursively discovered antecedents.

## Return Value

Returns a dictionary:

```python
{
    "node_id": node_id,
    "access_tags": sorted(all_tags),
}
```

`access_tags` is a sorted list of unique tag strings. If no tags are found anywhere in the traced chain, it is an empty list.

The caller must handle exceptions such as `KeyError`, `PermissionError`, JSON decoding errors, and database errors.

## Algorithm

1. Read `pid = self.domain_id`.
2. Open a cursor from `self.conn`.
3. Select `metadata` from `rms_nodes` for `(node_id, pid)`.
4. If no row is found, raise:
   ```python
   KeyError(f"Node '{node_id}' not found")
   ```
5. If metadata is a string, deserialize it with `json.loads`.
6. If `visible_to` is not `None`, call `_is_visible(meta, visible_to)`.
   - If not visible, raise `PermissionError`.
7. Initialize:
   - `all_tags = set()`
   - `visited = set()`
8. Call `_trace_access_tags_recursive(cur, node_id, all_tags, visited)`.
9. Return the sorted `all_tags`.

### Recursive helper behavior

`_trace_access_tags_recursive(cur, node_id, all_tags, visited)`:

1. If `node_id` is already in `visited`, return immediately.
2. Add `node_id` to `visited`.
3. Fetch the node’s metadata from `rms_nodes` for the current domain.
4. If the node row is missing, silently return.
5. Deserialize metadata if needed.
6. Union the node’s `metadata.get("access_tags", [])` into `all_tags`.
7. Fetch all `antecedents` from `rms_justifications` for this node.
8. For every antecedent ID in every justification row, recursively call itself.

Important consequences:

- All justifications for a node are traversed, regardless of type (`SL` or `CP`).
- Truth values are ignored. Tags on `OUT` or retracted antecedents are still included.
- `outlist` references are ignored.
- Missing antecedent rows are skipped silently.
- Cycles are handled by `visited`.

## Side Effects

- Performs only `SELECT` queries.
- Opens and closes a cursor via `with self.conn.cursor()`.
- Does not call `commit()` or `rollback()`.
- Does not write logs or mutate metadata.
- In a `psycopg` connection with `autocommit=False`, these queries participate in the caller’s transaction and may leave a transaction open for the caller to commit or roll back.
- Recursive traversal issues one metadata query and one justification query per visited node, plus the initial root metadata query.

## Error Handling

### Raised explicitly

- `KeyError` if the root node does not exist in the domain.
- `PermissionError` if the root node is not visible under `visible_to`.

### Propagated from underlying operations

- `json.JSONDecodeError` if metadata is a string containing invalid JSON.
- `AttributeError` or `TypeError` if metadata is not a dict, or `access_tags` is not a compatible iterable.
- PostgreSQL / `psycopg` exceptions for connection or SQL failures.

### Swallowed

- In `_trace_access_tags_recursive`, if a referenced antecedent node is missing, the helper returns silently. This means dangling references are not reported by this method.

### Type-system gaps

The code assumes, but does not enforce:

- `metadata` is a JSON object.
- `metadata["access_tags"]` is a list of strings when present.
- `visible_to` is a collection of complete tag strings.
- All referenced antecedents exist.
- Recursive depth is safe for Python’s recursion limit.
- Access tags on hidden dependencies are safe to expose to the caller as tag names.

## Usage Patterns

Typical use is an audit/inspection call:

```python
result = api.trace_access_tags("claim:123", visible_to={"public", "internal"})
print(result["access_tags"])
```

Caller obligations:

- Handle `KeyError` for missing nodes.
- Handle `PermissionError` when the root is not visible.
- Treat the returned tag union as structural, not as a guarantee that every dependency is currently `IN`.
- If access control must apply to every dependency, do not rely on this method alone; it only checks the root node’s visibility.
- Manage transaction boundaries if the connection is not autocommit.

## Dependencies

- `json` for metadata deserialization.
- PostgreSQL tables `rms_nodes` and `rms_justifications`.
- `self.domain_id`.
- `self._is_visible()` for root-node visibility.
- `self._trace_access_tags_recursive()` for recursive traversal.
- `psycopg` cursor behavior.

## Topics to Explore

- [function] `reasons/pg.py:_trace_access_tags_recursive` — Implements the antecedent-only tag traversal and silently skips missing nodes.
- [function] `reasons/pg.py:_inherit_access_tags` — Shows why access-tag propagation follows antecedents rather than outlist nodes.
- [function] `reasons/pg.py:_is_visible` — Defines the all-tags subset visibility semantics used only on the root node here.
- [file] `tests/test_access_tags.py` — Exercises expected access-tag behavior and likely edge cases.
- [general] `access-tag-visibility-semantics` — Worth understanding whether dependency tag leakage is intentional and how callers enforce full-chain visibility.

## Beliefs

- `trace-access-tags-ignores-outlist` — The traversal follows only `antecedents` from `rms_justifications`; `outlist` references are never traversed.
- `trace-access-tags-checks-root-visibility-only` — `visible_to` is enforced only against the requested root node, not against recursively visited antecedents.
- `trace-access-tags-is-read-only` — The method performs only `SELECT` queries and does not mutate persistent state or call `commit()`.
- `trace-access-tags-returns-sorted-unique-tags` — The returned `access_tags` is a lexicographically sorted list of unique tags from the root and all reachable antecedents.
- `trace-access-tags-skips-missing-antecedents` — If a recursively referenced antecedent row is missing, `_trace_access_tags_recursive` returns silently instead of raising.
