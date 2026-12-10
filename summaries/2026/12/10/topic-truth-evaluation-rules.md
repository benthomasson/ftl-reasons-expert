---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Locate the actual evaluator that decides whether SL/CP/outlist justifications make a node `IN` or `OUT`.

The actual evaluator is **`Network._compute_truth` in `reasons/network.py`**, not any function named `evaluate`. The visible core rule is at `reasons/network.py:979-982`:

- `reasons/network.py:979` documents: `SL: all antecedents (inlist) must be IN AND all outlist must be OUT.`
- `reasons/network.py:982` branches on `if j.type in ("SL", "CP"):`

This is the function that decides whether a node’s `Justification` objects make the node `IN` or `OUT`. The data model is defined in `reasons/__init__.py:11-21`: `SL` means support-list, `CP` means conditional proof, and `outlist` means “must be OUT.”

The evaluator is invoked when a node is added with justifications. In `Network.add_node`, after the node is constructed, the code calls:

```python
node.truth_value = self._compute_truth(node)
```

If a node has no justifications, it is treated as a premise and defaults to `IN`. If it has justifications, `_compute_truth` checks whether any justification is valid. For `SL`/`CP`, a justification is valid when all antecedents are `IN` and all outlist nodes are `OUT`. The node becomes `IN` if at least one justification is valid; otherwise it becomes `OUT`. This matches the tests in `tests/test_outlist.py`, especially `TestOutlistBasic` and `TestOutlistWithMultipleJustifications`.

Outlist nodes that do not exist are treated as `OUT`, so they do not block the justification. That behavior is covered by `tests/test_outlist.py:test_outlist_node_not_in_network`.

When nodes are retracted or asserted, `_propagate` walks dependents and recomputes their truth values using the same evaluator. The provided excerpt does not show the full `_compute_truth` and `_propagate` bodies, but the relevant evaluator location and core condition are visible at `reasons/network.py:979-982`.

## Topics to Explore

- [function] `reasons/network.py:_compute_truth` — Read the full evaluator body, including how multiple justifications are ORed and how `CP` is handled.
- [function] `reasons/network.py:_propagate` — Understand how retractions and assertions cascade through dependents and re-run truth evaluation.
- [file] `reasons/__init__.py` — Review `Node` and `Justification` definitions and the documented SL/CP/outlist semantics.
- [file] `tests/test_outlist.py` — Behavioral examples for `unless`, outlist cascades, absent outlist nodes, and multiple justifications.
- [general] `justification-validity-semantics` — Compare Doyle TMS SL/CP/outlist rules against the implementation’s actual branching.

## Beliefs

- `compute-truth-is-the-evaluator` — `Network._compute_truth` in `reasons/network.py` decides node truth values from justifications.
- `sl-cp-require-antecedents-in` — For `SL` and `CP` justifications, all antecedents must be `IN` for the justification to be valid.
- `outlist-requires-out` — For `SL` and `CP` justifications, every outlist node must be `OUT` for the justification to be valid.
- `node-in-if-any-justification-valid` — A node with justifications is `IN` when at least one justification is valid, otherwise it is `OUT`.
- `premises-default-in` — Nodes with no justifications are premises and default to `IN`.
