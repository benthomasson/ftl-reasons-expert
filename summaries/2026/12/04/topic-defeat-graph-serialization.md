---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Trace which JSON fields represent scope, defeater association, and defeat edges so the new test can assert the right source-of-truth values.

## Trace of JSON fields

The observations are test-level only. They show the public JSON returned by `api.defeat_with_scope`, `api.show_node`, and `api.export_network`, but they do **not** include the storage/ORM implementation. The grep results for `defeat`, `scope`, `defeater`, and `defeats` in storage/reason modules all returned `0` matches, so exact raw storage fields are not traceable from this data.

Also note: `tests/test_defeat_with_scope.py` is truncated at 200 returned lines, so `test_scope_ids_are_unique` is incomplete. Do not assume scope ID generation format unless you inspect the implementation.

### 1. `defeat_with_scope` result JSON

From `tests/test_defeat_with_scope.py`:

| Field | Meaning | Evidence |
|---|---|---|
| `result["node_id"]` | Target node that was defeated | `test_defeat_with_scope_basic`, content lines 32-35 |
| `result["justification_index"]` | Index of the target justification being defeated | content line 33 |
| `result["scope_belief_ids"]` | IDs of created scope-belief nodes | content lines 34, 58, 90, 116, 143 |
| `result["defeater_id"]` | ID of the created defeater node | content lines 63, 85, 120, 145, 147 |
| `result["changed"]` | Collection containing the target node ID | content line 35 |

For a new test, use `result["scope_belief_ids"]` and `result["defeater_id"]` as the source-of-truth IDs. Do not hardcode scope IDs unless you first confirm the ID-generation implementation.

### 2. Scope-belief node JSON

From `test_scope_beliefs_are_premises` in `tests/test_defeat_with_scope.py`, a scope node returned by `api.show_node(scope_id)` has:

| Field | Meaning | Evidence |
|---|---|---|
| `scope["truth_value"]` | Scope belief is an `IN` premise | content line 60 |
| `scope["justifications"]` | Empty list, confirming it is a premise node | content line 61 |
| `scope["metadata"]["scope_of"]` | The antecedent node the scope statement is about | content line 62 |
| `scope["metadata"]["for_defeater"]` | Reverse association to the defeater node ID | content line 63 |
| `scope["text"]` | Human-readable scope statement containing `establishes X` and `does not establish Y` | content lines 64-65 |

Important: the observed structured metadata for scope nodes is `scope_of` and `for_defeater`. The `establishes` and `does_not_establish` values from the input `scope_findings` are asserted only as substrings in `scope["text"]`. There is no observed structured metadata field for `establishes` or `does_not_establish`. If a new test needs those as exact values, inspect `reasons/api.py:defeat_with_scope` or the storage implementation.

### 3. Defeater node JSON and defeat edges

From `test_defeater_is_derived` in `tests/test_defeat_with_scope.py`, the defeater node returned by `api.show_node(result["defeater_id"])` has:

| Field | Meaning | Evidence |
|---|---|---|
| `defeater["truth_value"]` | Defeater is `IN` after creation | content line 86 |
| `defeater["justifications"]` | Exactly one justification | content line 87 |
| `defeater["justifications"][0]["type"]` | `"SL"` justification | content line 89 |
| `defeater["justifications"][0]["antecedents"]` | Equals `result["scope_belief_ids"]` | content line 90 |
| `defeater["metadata"]["defeats_node"]` | Target node ID being defeated | content line 91 |
| `defeater["metadata"]["defeats_justification"]` | Target justification index being defeated | content line 92 |

This is the closest observed representation of a “defeat edge”:

- Forward defeat association: `defeater["metadata"]["defeats_node"]` + `defeater["metadata"]["defeats_justification"]`
- Reverse scope association: `scope["metadata"]["for_defeater"]`
- Logical support edge: `defeater["justifications"][0]["antecedents"] == result["scope_belief_ids"]`

There is **no observed top-level `defeat_edges` JSON field**. The defeat relation is encoded in defeater-node metadata and in truth-value propagation.

The propagation behavior is confirmed by `test_challenge_scope_restores_target`:

- Retracting a scope node makes the scope node `OUT` and the defeater `OUT`
- The defeated target then returns to `IN`

See content lines 116-122.

### 4. Export/import JSON

From `test_defeat_with_scope_in_export`:

`api.export_network()` returns a top-level `nodes` mapping keyed by node ID:

| Field | Meaning | Evidence |
|---|---|---|
| `export["nodes"]` | Mapping from node ID to node JSON | content lines 142-149 |
| `scope_id in export["nodes"]` | Scope nodes are exported | content line 144 |
| `result["defeater_id"] in export["nodes"]` | Defeater nodes are exported | content line 145 |
| `export["nodes"][defeater_id]["justifications"]` | Defeater justification list survives export | content line 148 |
| `export["nodes"][defeater_id]["justifications"][0]["antecedents"]` | Equals `[scope_id]` in the observed case | content line 149 |

The export test explicitly asserts the defeater-to-scope support link via `justifications[0]["antecedents"]`. It does not explicitly assert `metadata["defeats_node"]` in the export, although `show_node` exposes that field.

### 5. Migration and classification fields

From `tests/test_migrate_defeaters.py`:

- `migrate_retract_to_defeaters` returns a `migrated` list containing `id` and `defeater_id`.
- In `test_basic_migration`, the migrated defeater ID is `"migrated-retraction-derived-j0"` and the defeater node has:
  - `metadata["defeater_type"] == "migrated-retraction"`
  - `metadata["defeats_node"] == "derived"`

See `tests/test_migrate_defeaters.py` content lines 20-30.

The migration test does not assert `metadata["defeats_justification"]`, but `defeat_with_scope` tests show that the field exists for scope-based defeaters. If a new test needs the exact migrated justification index, inspect the implementation before assuming it.

From `tests/test_classify_defeaters.py`:

- `api.classify_defeat_reason_types` writes `metadata["defeat_reason_type"]` onto defeater nodes.
- It filters by `defeater_type` metadata.
- It skips non-defeater nodes.

This means `metadata["defeater_type"]` is used as the discriminator for defeater nodes, and `metadata["defeat_reason_type"]` is the classification result.

### 6. What a new test should assert

For a new test using `defeat_with_scope`, assert against these source-of-truth values:

```python
assert result["node_id"] == target_id
assert result["justification_index"] == index
scope_ids = result["scope_belief_ids"]
defeater_id = result["defeater_id"]

scope = api.show_node(scope_ids[0], db_path=db)
assert scope["truth_value"] == "IN"
assert scope["justifications"] == []
assert scope["metadata"]["scope_of"] == expected_antecedent
assert scope["metadata"]["for_defeater"] == defeater_id

defeater = api.show_node(defeater_id, db_path=db)
assert defeater["truth_value"] == "IN"
assert defeater["justifications"][0]["type"] == "SL"
assert defeater["justifications"][0]["antecedents"] == scope_ids
assert defeater["metadata"]["defeats_node"] == target_id
assert defeater["metadata"]["defeats_justification"] == index
```

For export assertions:

```python
export = api.export_network(db_path=db)
assert defeater_id in export["nodes"]
assert export["nodes"][defeater_id]["justifications"][0]["antecedents"] == scope_ids
```

Do not assert a separate `defeat_edges` array unless you first inspect the implementation. The observed “edge” is metadata on the defeater node.

## Missing observations

The following are not available in the provided observations:

- `reasons/api.py:defeat_with_scope` implementation
- `reasons/api.py:show_node` implementation
- `reasons/api.py:export_network` and `import_json` implementation
- storage schema or ORM fields for scope and defeat edges
- structured persistence of `establishes` / `does_not_establish` beyond scope node text
- full `test_scope_ids_are_unique` test because `tests/test_defeat_with_scope.py` is truncated at 200 lines

If the new test needs raw storage column names or an explicit `defeat_edges` JSON structure, the observations are insufficient.

## Topics to Explore

- [file] `reasons/api.py` — Implements `defeat_with_scope`, `defeat_justification`, `show_node`, `export_network`, and `import_json`, which define the observed JSON fields.
- [function] `reasons/api.py:defeat_with_scope` — Source of `scope_belief_ids`, `defeater_id`, `metadata.for_defeater`, `metadata.defeats_node`, and `metadata.defeats_justification`.
- [function] `reasons/api.py:export_network` — Confirms exactly which metadata and justification fields are serialized into `export["nodes"]`.
- [file] `reasons/review.py` — Defines `classify_defeat_reason` and `DEFEAT_REASON_TYPES`; used by `classify_defeat_reason_types` to write `metadata["defeat_reason_type"]`.
- [general] `storage-defeat-schema` — The grep observations returned zero matches, so locate the actual storage/ORM representation for scope, defeater association, and defeat edges.

## Beliefs

- `defeat-with-scope-returns-scope-ids-and-defeater-id` — `api.defeat_with_scope` returns `scope_belief_ids` and `defeater_id` in its result JSON.
- `scope-node-for-defeater-is-metadata-link` — Each scope-belief node links back to its defeater through `metadata["for_defeater"]`.
- `defeater-target-edge-is-metadata` — The observed defeat edge is represented by `metadata["defeats_node"]` and `metadata["defeats_justification"]` on the defeater node, not by a separate `defeat_edges` field.
- `defeater-support-antecedents-equal-scope-belief-ids` — The defeater’s `justifications[0]["antecedents"]` equals `result["scope_belief_ids"]` and is preserved in export.
- `scope-nodes-are-premises` — Scope-belief nodes have `truth_value == "IN"` and an empty `justifications` list.
