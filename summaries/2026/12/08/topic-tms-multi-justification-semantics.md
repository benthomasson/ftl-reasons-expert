---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Whether a derived node with multiple justifications survives when only one support is retracted (hinted at by `supporting_justification`, untested in the observations).

## Answer

**Short version:** A derived node with multiple justifications should survive when only one support is retracted, as long as at least one other justification remains valid. The observed tests support OR-of-justifications semantics: a node is `IN` if any justification is valid. However, the exact case of “retract one antecedent from one justification and confirm the node stays `IN` because another justification remains valid” is **not directly tested** in the provided observations.

### What the observations show

The clearest evidence is in `tests/test_defeat_justification.py::test_defeat_multiple_justifications`:

- A node `b` has two justifications: one from `p1`, one from `p2`.
- Defeating justification `0` leaves `b` `IN`.
- Defeating justification `1` then makes `b` `OUT`.

That is direct evidence that one invalidated support does not retract a node when another valid justification exists.

Similarly, `tests/test_remove_justification.py::test_remove_causes_out` shows the inverse:

- `c` has justifications `[a]` and `[b]`, with `b` already retracted.
- `c` is still `IN` because `[a]` is valid.
- Removing the valid `[a]` justification changes `c` from `IN` to `OUT`, because the only remaining justification depends on retracted `b`.

`test_remove_one_of_two` also confirms that `remove_justification("c", 0)` can remove one of two justifications and leave one remaining, though it does not assert `truth_value`.

### Role of `supporting_justification`

`supporting_justification` is an index into `node.justifications`, not a “single point of failure” flag. In `reasons/__init__.py:37` it is documented as:

```python
supporting_justification: int | None = None  # index into justifications list
```

Observed usages:

- `reasons/derive.py:126-132` uses `supporting_justification` to select **one** justification when computing depth. If set, `_get_depth` narrows `justifications` to just that selected entry. This affects depth calculation, not truth maintenance.
- `reasons/merkle.py:28-31` reads the selected justification for hashing.
- `reasons/network.py:971-973` sets or clears `supporting_justification` during propagation.

So `supporting_justification` appears to be a selected/current support pointer used for display, hashing, or depth calculation. It should **not** be interpreted as “only this justification counts.” A node with multiple justifications can still be `IN` because another justification is valid.

### Caveat

The observations do not include the actual propagation code in `reasons/network.py` that handles retracting an antecedent and recomputing `truth_value`. The tests cover:

- removing a justification (`tests/test_remove_justification.py`)
- defeating a justification via an outlist defeater (`tests/test_defeat_justification.py`)

They do **not** directly cover:

> Add node `c` with justifications `[a]` and `[b]`, both `a` and `b` `IN`; retract `a`; assert `c` remains `IN` because `[b]` is still valid.

So the expected behavior is yes, it survives, but the precise retraction-cascade behavior is inferred from the justification/defeat tests and the `supporting_justification` semantics, not proven by the provided observations.

## Topics to Explore

- [function] `reasons/api.py:remove_justification` — Inspect how removing a justification updates `truth_value` and dependent nodes.
- [function] `reasons/api.py:defeat_justification` — See how invalidating one justification via an outlist defeater preserves other valid justifications.
- [file] `reasons/network.py` — Review propagation and `supporting_justification` assignment around lines 685, 853, and 971–973.
- [file] `tests/test_remove_justification.py` — Contains near-miss tests, but no direct antecedent-retraction-with-two-justifications test.
- [function] `reasons/derive.py:_get_depth` — Uses only `supporting_justification` when set, which can undercount depth for multi-justification nodes.

## Beliefs

- `supporting-justification-is-index-into-justifications` — `Node.supporting_justification` is typed `int | None` and documented as an index into the justifications list (`reasons/__init__.py:37`).
- `defeating-one-of-two-justifications-leaves-node-in` — In `tests/test_defeat_justification.py::test_defeat_multiple_justifications`, defeating one of two justifications leaves the node `IN`; defeating the second moves it `OUT`.
- `removing-only-valid-justification-causes-out` — In `tests/test_remove_justification.py::test_remove_causes_out`, removing the valid justification leaves only one backed by a retracted antecedent and changes the node from `IN` to `OUT`.
- `derive-depth-reads-only-supporting-justification` — `_get_depth` narrows to `node_data["supporting_justification"]` when set, otherwise uses all justifications (`reasons/derive.py:126-132`).
- `storage-persists-supporting-justification` — Storage schema includes `supporting_justification INTEGER DEFAULT NULL` and save/load round-trips it (`reasons/storage.py:29`, `269-277`, `451`).
