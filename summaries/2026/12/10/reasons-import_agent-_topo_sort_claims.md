---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: _topo_sort_claims in reasons/import_agent.py

## Purpose

`_topo_sort_claims` is a small, best-effort topological sorter for normalized imported/synced claim dictionaries. It orders claims so that claims referenced as antecedents in the same batch are processed before the claims that depend on them. This matters because `_import_claims` and `_sync_claims` create/update namespaced network nodes in this order, and antecedent references are easier to handle once the referenced nodes have been added or are already present.

It is not a strict general-purpose topological sort. It tolerates cycles and unsatisfiable dependencies by falling back to the current remaining order rather than raising an error.

## Contract

### Preconditions

- `claims` must be a re-iterable collection, typically a `list`.
  - It is iterated once in `{c["id"] for c in claims}` and again in `remaining = list(claims)`.
  - Passing a generator/iterator will consume it on the first pass, causing `remaining` to be empty.
- Each claim must be a mapping with at least:
  - `"id"`: expected to be a hashable string-like ID.
  - `"raw_justifications"`: an iterable of justification mappings.
- Each justification must contain `"antecedents"`, an iterable of claim IDs.
- Claim IDs are assumed to be unique within `claims`, though the function does not enforce this.
- Antecedent IDs are expected to be unprefixed IDs, matching the normalized claim schema produced by `_normalize_markdown` / `_normalize_json`.

### Postconditions

- Returns a new list containing the same claim objects from the input, in an attempted dependency-aware order.
- If the dependency graph is acyclic and all blockers resolve, every in-batch antecedent appears before its dependent claim.
- If a pass cannot schedule any remaining claim, all remaining claims are appended in their current order and the function returns.
  - This means cycles, self-dependencies, and any claims blocked by those cycles may violate strict topological order.
- Does not mutate the input claim dictionaries or the input list.
- Does not report cycles, duplicate IDs, missing keys, or invalid antecedent types.

### Invariants

- `claim_ids` is the set of all input claim IDs.
- `added` contains IDs of claims already appended to `ordered`.
- `remaining` contains claims not yet appended in the current pass.
- A claim is appended only when every antecedent ID from its raw justifications that is present in `claim_ids` is already in `added`.
- If `len(next_remaining) == len(remaining)`, no claim was appended during the pass; the function appends all remaining claims and stops.

### Assumptions Not Enforced by the Type System

- `claims` is re-iterable.
- Claim IDs are unique.
- IDs are hashable.
- `raw_justifications` and `antecedents` are actually iterable, not `None`.
- All antecedents across all justifications are treated as required for ordering. In the underlying belief network, a claim with multiple justifications might be supportable by any one justification, but this sorter waits for the union of all in-batch antecedents. That is conservative and can create false cycles.
- Only `antecedents` affect ordering; `outlist` does not.
- The function is intentionally best-effort. For graphs containing cycles, it does not attempt to isolate just the cyclic component.

## Parameters

### `claims`

A sequence/list of normalized claim dictionaries.

Expected shape:

```python
{
    "id": "claim-id",
    "raw_justifications": [
        {
            "antecedents": ["other-claim-id"],
            ...
        }
    ],
    ...
}
```

Only `"id"` and `"raw_justifications"` are read. Other fields such as `"text"`, `"is_out"`, `"metadata"`, `"source"`, etc., are ignored.

Edge cases:

- Empty list returns `[]`.
- Claims with no raw justifications have no dependencies and are emitted immediately.
- Antecedents not present in `claim_ids` are ignored for sorting.
- Duplicate IDs are not detected and can confuse the `added` set.
- A generator input returns `[]` because it is exhausted while building `claim_ids`.

## Return Value

Returns `ordered`, a `list` of claim dictionaries.

- The list contains references to the original claim objects, not deep copies.
- In the usual acyclic case, dependencies from the same batch appear before dependents.
- In cyclic/blocked cases, the tail of the returned list may not be topologically ordered.
- The caller must not assume the function detected or resolved cycles.

## Algorithm

1. Build `claim_ids` from all input claims:
   ```python
   claim_ids = {c["id"] for c in claims}
   ```
   This is the set of claims eligible to participate in ordering.

2. Initialize:
   - `ordered = []`
   - `added = set()`
   - `remaining = list(claims)`
   - `max_passes = len(remaining) + 1`

3. Loop up to `max_passes` times:
   - If `remaining` is empty, stop.
   - Create `next_remaining = []`.
   - For each claim `c` in `remaining`, in current order:
     - Build `deps` as the union of all antecedent IDs from all raw justifications that are also present in `claim_ids`.
     - If every dependency in `deps` is already in `added`:
       - Append `c` to `ordered`.
       - Add `c["id"]` to `added`.
     - Otherwise:
       - Append `c` to `next_remaining`.
   - If no claim was appended during this pass:
     - Append all `next_remaining` to `ordered`.
     - Break.
   - Otherwise, set `remaining = next_remaining` and continue.

4. Return `ordered`.

The `max_passes` bound is enough because each successful pass removes at least one claim. A pass with no progress breaks immediately.

## Side Effects

None beyond allocation and iteration.

- Does not mutate `claims`, the claim dictionaries, or their justification lists.
- Does not touch the network.
- Does not perform I/O.
- Appends the original claim objects to a new list.

## Error Handling

No explicit validation or exception handling is present.

Possible exceptions:

- `KeyError` if a claim lacks `"id"` or `"raw_justifications"`, or a justification lacks `"antecedents"`.
- `TypeError` if:
  - `claims` is not iterable.
  - `"antecedents"` is not iterable, e.g. `None`.
  - A claim ID is unhashable.
- `AttributeError` / `TypeError` may surface if `raw_justifications` is malformed in other ways.

Cycles do not raise errors. They are handled silently by appending all unresolved remaining claims.

## Usage Patterns

This helper is called from:

- `_import_claims`
- `_sync_claims`

Both call it after format normalization and before creating/updating network nodes:

```python
ordered = _topo_sort_claims(claims)
for claim in ordered:
    ...
```

Caller obligations:

- Pass a re-iterable list/tuple of normalized claims.
- Ensure claim IDs are unique if ordering behavior matters.
- Do not depend on strict topological ordering when the claim graph contains cycles.
- Remember that dependencies outside the current batch are ignored for ordering.
- Remember that `outlist` relationships are not considered by this sorter.

## Dependencies

Only Python built-ins are used directly: `set`, `list`, iteration, and membership checks.

It relies on the normalized claim schema produced by other helpers in `reasons/import_agent.py`, especially:

- `_normalize_markdown`
- `_normalize_json`

It is consumed by:

- `_import_claims`
- `_sync_claims`

## Topics to Explore

- [file] `reasons/import_agent.py` — Full import/sync flow, normalization rules, and agent kill-switch handling.
- [function] `reasons/import_agent.py:_import_claims` — Shows how the sorted claims are consumed and when claims are skipped or retracted.
- [function] `reasons/network.py:Network.add_node` — Understand how antecedents/outlists are registered and why insertion order matters.
- [general] `cycle-handling-in-import` — How cyclic belief references are tolerated by fallback ordering and later dependency rebuilds.
- [file] `tests/test_import_agent.py` — Test coverage for import ordering, namespacing, retraction, and edge cases.

## Beliefs

- `topo-sort-claims-ignores-outside-batch-antecedents` — `_topo_sort_claims` filters dependency edges to antecedent IDs present in `claim_ids`, so references to nodes outside the current batch do not affect ordering.
- `topo-sort-claims-is-best-effort-not-strict` — If a pass cannot schedule any remaining claim, `_topo_sort_claims` appends all remaining claims in their current order and returns without raising an error.
- `topo-sort-claims-requires-reiterable-input` — Because `claims` is iterated once for `claim_ids` and again for `remaining = list(claims)`, a single-use iterator/generator input causes the returned list to be empty.
- `topo-sort-claims-unions-antecedents-across-justifications` — For each claim, `_topo_sort_claims` waits until every antecedent from every raw justification is already in `added`, not just one justification’s antecedents.
- `topo-sort-claims-does-not-mutate-claims` — The function appends the original claim dictionaries to a new `ordered` list and does not modify the input claim dictionaries or input list.
