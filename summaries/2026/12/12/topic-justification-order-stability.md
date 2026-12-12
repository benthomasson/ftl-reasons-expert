---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Whether any code path removes or reorders `node.justifications` (as opposed to appending) is the single factor that turns the integer index from stable to stale.

## Explanation

Short answer: **At the list-semantics level, yes: non-append mutations are what can make an existing integer index stale. But the observations do not prove it is the “single factor” in the system, because an index is only stale if no compensating remap happens, and the full mutation/remap paths are not shown.**

The stored index is explicitly positional:

- `reasons/__init__.py:37` documents `supporting_justification: int | None = None  # index into justifications list`.

Appending to a Python list preserves all existing indices. Removing an element before or at a referenced index, reordering the list, or replacing the list with a differently ordered list can make a stored index point to another justification or become out of range.

The observations show at least two non-append mutation paths:

1. **Removal by index**
   - `reasons/network.py:704` defines `remove_justification(self, node_id: str, index: int)`.
   - `reasons/network.py:714` validates the index.
   - `reasons/network.py:727` does `removed = node.justifications.pop(index)`.
   - `tests/test_remove_justification.py::TestNetworkRemoveJustification::test_remove_one_of_two` confirms the shift: after removing index `0`, the former second justification becomes `justifications[0]` with label `"second"`.
   - `reasons/api.py:1201` exposes `remove_justification`, and `reasons/api.py:1210` delegates to `net.remove_justification(node_id, index)`.

2. **Whole-list replacement**
   - `reasons/import_agent.py:83` assigns:
     ```python
     network.nodes[node_id].justifications = new_justifications
     ```
     This is not an append. Depending on how `new_justifications` was built, it can remove, reorder, or replace entries. The observations do not show the full function around line 83, but the assignment itself is a non-append mutation.

Consumers that depend on positional stability include:

- `reasons/merkle.py:31`: `j = node.justifications[node.supporting_justification]`
- `reasons/merkle.py:95`: `j = node.justifications[j_index]`
- `reasons/merkle.py:103`: emits `"justification_index": j_index`
- `reasons/merkle.py:125`: `elif not node.justifications[ji].content_hash:`
- `reasons/derive.py:128`: `justifications = [all_justifications[si]]`
- `reasons/export_card.py:18-19`: validates and indexes `node.justifications[si]`
- `reasons/network.py:855`: `candidate = node.justifications[si]`
- `reasons/network.py:970`: iterates `node.justifications[i]` by index.

So removal/reordering/replacement is the **mechanism** that can invalidate the integer index. Appending alone should not invalidate existing indices. However, the observations are insufficient to claim this is the absolute single factor because:

- The full `remove_justification` body is not shown beyond the `pop`; it is not visible whether it remaps stored indices such as `supporting_justification`.
- A list assignment can reorder/replace even without an explicit `pop`.
- Any persistence/load/import/merge path that reconstructs `justifications` in a different order would have the same effect.
- Not every removal stales every index: removal after the referenced index leaves that index stable; removal at or before it can stale it.
- If code that owns the index updates it consistently after mutation, removal alone would not leave a stale index.

Therefore, the precise claim is: **the dangerous factor is any non-append change to `node.justifications` that changes the position of the referenced justification without a corresponding index update. The observed code contains such mutations, notably `Network.remove_justification` at `reasons/network.py:727` and the list replacement at `reasons/import_agent.py:83`, but the observations do not establish that this is the only possible source of stale indices.**

## Topics to Explore

- [function] `reasons/network.py:remove_justification` — Inspect the full method to verify whether it remaps `supporting_justification` or any other stored justification index after `node.justifications.pop(index)`.
- [file] `reasons/import_agent.py` — Examine the code around line 83 and lines 396–452 to see when `new_justifications` can reorder or replace an existing list.
- [file] `reasons/merkle.py` — Trace how `supporting_justification` and emitted `justification_index` values are consumed, and whether out-of-range or shifted indices are detected.
- [general] `justification-index-remapping` — Search for all assignments to `supporting_justification` or other stored justification indices after removals, imports, or merges.
- [file] `reasons/network.py` — Check serialization/deserialization and load paths to confirm whether `justifications` order is always preserved across persistence boundaries.

## Beliefs

- `supporting-justification-is-positional-index` — `Node.supporting_justification` is documented as an index into the `justifications` list at `reasons/__init__.py:37`.
- `remove-justification-pops-by-index` — `Network.remove_justification` calls `node.justifications.pop(index)` at `reasons/network.py:727`, shifting later justifications to lower indices.
- `append-preserves-existing-indices` — Appending to `node.justifications` does not change the positions of existing elements, so existing integer indices remain valid.
- `import-agent-replaces-justifications-list` — `reasons/import_agent.py:83` assigns a new list to `network.nodes[node_id].justifications`, which can alter order/content beyond appending.
- `remove-justification-test-confirms-index-shift` — `tests/test_remove_justification.py::TestNetworkRemoveJustification::test_remove_one_of_two` verifies that removing index `0` makes the former second justification the new index `0`.
