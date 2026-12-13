---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Determine whether the active justification is deterministic (a stable index) or merely "whichever one validated last," since this affects reproducibility of `explain` traces and `derive` depth calculations.

## Direct answer

The persisted model treats the “active justification” as a **deterministic integer index**, not as a timestamp-based “last validated” choice.

The field is `nodes.supporting_justification` in `reasons/storage.py`:

- `supporting_justification INTEGER DEFAULT NULL` on the `nodes` table.
- `justifications.rowid INTEGER PRIMARY KEY AUTOINCREMENT` on the justification table.
- There is **no** `validated_at`, `last_validated`, or similar column on `justifications`.

`Storage.save` writes `node.supporting_justification` directly, then re-inserts each node’s `justifications` list in list order. `Storage.load` reads `supporting_justification` back and loads justifications with:

```sql
SELECT ... FROM justifications ORDER BY rowid
```

and appends them per node. So the active justification is a position in the per-node justification list. The list order is insertion order.

`reasons/derive.py:_get_depth` lines 114–138 then uses that index directly:

```python
si = node_data.get("supporting_justification")
if si is not None and 0 <= si < len(all_justifications):
    justifications = [all_justifications[si]]
else:
    justifications = all_justifications
```

So depth calculation is based on the stored supporting-justification index when it is valid. If the index is missing or out of range, `_get_depth` falls back to considering **all** justifications and taking the maximum depth. It does not select “the last one” from that fallback.

## Important caveat

The observations do **not** include the code that assigns or updates `supporting_justification` during propagation/validation. That is the missing piece for fully answering whether the system is “whichever one validated last.”

What we can say from the supplied code:

- The data model and `derive` depth logic are index-based.
- There is no timestamp-based validation ordering.
- If propagation code overwrites `supporting_justification` whenever a justification becomes valid, then the stored value would still be an integer index, but the selection rule could effectively be “the last one that validated” in a multi-justification node.
- If propagation sets the index deterministically based on justification order or a stable rule, then `explain` and `derive` depth are reproducible.

So: **storage/derive treat it as a stable index, but the setter semantics are not visible.**

## Reproducibility impact

- `reasons/derive.py:_get_depth` uses `supporting_justification` if valid. Therefore derive depth is reproducible only if that index points at the same justification and the justification list order is stable.
- `Storage.save` deletes and re-inserts all justifications. Absolute `rowid` values are therefore not stable across saves. However, per-node list order is preserved as long as `node.justifications` order is stable, and `supporting_justification` is a list index, not a rowid.
- `reasons/derive.py:_build_derived_section` lines 356–367 has a separate inconsistency: it displays antecedents/unless from `justs[0]`, not from `justs[supporting_justification]`. So prompt display can disagree with `_get_depth` for nodes with multiple justifications.
- `reasons/api.py:explain_node` line 1104 delegates to the explain implementation, and `reasons/network.py:Network.explain` line 817 is likely where trace behavior is defined, but its body is not in the observations. We cannot confirm whether `explain` respects `supporting_justification` or iterates all justifications.

## What is missing

To fully determine “stable index vs. last validated,” inspect:

- `Network.explain` in `reasons/network.py` around line 817.
- The propagation/validation code that sets `supporting_justification` on `Node`.
- `api.export_network` to confirm `supporting_justification` is exported unchanged.
- Any add/retract/supersede path that appends or mutates `node.justifications`.

## Topics to Explore

- [function] `reasons/network.py:Network.explain` — Confirm whether explain traces use `supporting_justification` or iterate every justification.
- [general] `supporting-justification-assignment` — Find where propagation/validation writes `supporting_justification`; this determines whether multiple valid justifications are resolved deterministically.
- [function] `reasons/storage.py:Storage.load` — Verify that justification list order is always `ORDER BY rowid` and that no caller re-sorts justifications after load.
- [function] `reasons/derive.py:_get_depth` — Check how depth changes for multi-justification nodes when `supporting_justification` is valid vs. missing.
- [file] `reasons/derive.py` — Inspect `_build_derived_section`, which currently uses `justs[0]` for display while `_get_depth` may use a different justification.

## Beliefs

- `supporting-justification-is-persisted-integer-index` — `nodes.supporting_justification` stores a nullable integer index into a node’s justification list, not a timestamp or rowid.
- `justification-load-order-is-rowid-insertion-order` — `Storage.load` selects justifications with `ORDER BY rowid` and appends them per node, preserving insertion order.
- `storage-save-reassigns-justification-rowids` — `Storage.save` deletes all justifications and re-inserts them, so absolute `rowid` values are not stable across saves.
- `derive-depth-uses-supporting-justification` — `_get_depth` uses only `justifications[supporting_justification]` when the index is valid, otherwise it takes the maximum depth across all justifications.
- `justifications-have-no-validation-timestamp` — The justifications schema has no `validated_at` or `last_validated` column, so ordering is not timestamp-based.
