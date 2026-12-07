---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: The underlying semantics of SL/CP justifications and outlists, which explain why a single justification can flip a node's truth value and cascade to dependents.

## Explanation

A `Justification` is a support rule attached to a node; the node's truth value is derived from whether at least one of its justifications is currently valid. The dataclass is defined at `reasons/__init__.py:7`, with fields:

- `type`: `"SL"` or `"CP"` (`reasons/__init__.py:19`)
- `antecedents`: the inlist, i.e. nodes that must be IN (`reasons/__init__.py:20`)
- `outlist`: nodes that must be OUT (`reasons/__init__.py:21`)

The node also carries a reverse index: `dependents: set[str]` (`reasons/__init__.py:38`). That index is what lets a truth-value change propagate outward.

### SL semantics: conjunction over inlist and outlist

The documented SL rule is:

> node is IN iff ALL antecedents are IN AND ALL outlist nodes are OUT

This is described at `reasons/__init__.py:11-12` and evaluated in the truth-value branch at `reasons/network.py:979-982`.

So an SL justification is valid only when both conditions hold:

1. Every `antecedent` is IN.
2. Every `outlist` node is OUT.

If an `outlist` node is missing from the network, it is treated as OUT, so it does not block the justification. This is covered directly by `tests/test_outlist.py::TestOutlistBasic::test_outlist_node_not_in_network`.

An SL justification with empty antecedents and a non-empty outlist is effectively a default:

> believe X unless Y is believed

That pattern appears in real use in `reasons/import_agent.py:11` and `reasons/import_agent.py:62`, where an imported belief is gated by an `agent:inactive` node in its outlist.

### CP semantics: consistency of assumptions

CP is described as:

> node is IN iff assumptions are consistent

at `reasons/__init__.py:13`. The evaluator handles CP in the same branch as SL at `reasons/network.py:982`, and CP can be added as an alternate justification via the API, as shown by `tests/test_add_justification.py::TestAPIAddJustification::test_add_cp_justification`.

However, the provided observations do not show the detailed CP consistency algorithm. What is clear is that CP is part of the same justification system: a node can be supported by SL and/or CP justifications, and adding a CP justification can restore an OUT node.

### Multiple justifications are OR-ed

A node is IN if at least one of its justifications is valid. This is why a failing justification does not necessarily flip the node OUT.

The test `tests/test_outlist.py::TestOutlistWithMultipleJustifications::test_alternate_justification_survives_outlist` shows this directly:

- `x` has two justifications: one gated by `unless y`, and one supported by `a`.
- When `y` becomes IN, the first justification fails.
- `x` stays IN because the second justification still succeeds.
- When `a` is retracted, both justifications fail and `x` goes OUT.

So "a single justification can flip a node's truth value" really means:

> when a node has only that one valid justification, a change to its antecedents or outlist changes the node's truth value. If alternate justifications exist, the node is OR-protected.

### Why an outlist change flips the justification

The outlist is non-monotonic reasoning. It implements:

> believe X unless Y

A node with:

```python
Justification(type="SL", antecedents=[], outlist=["y"])
```

is IN while `y` is OUT. If `y` is asserted IN, the outlist condition is violated, that justification becomes invalid, and the conclusion can flip OUT. If `y` is retracted back OUT, the outlist condition is satisfied again, and the conclusion can flip back IN.

That behavior is tested across:

- `tests/test_outlist.py::TestOutlistBasic::test_outlist_valid_when_out`
- `tests/test_outlist.py::TestOutlistBasic::test_outlist_invalid_when_in`
- `tests/test_outlist.py::TestOutlistCascading::test_assert_outlist_node_retracts_dependent`
- `tests/test_outlist.py::TestOutlistCascading::test_retract_outlist_node_restores_dependent`

Multiple outlist nodes are conjunctive: every outlist node must be OUT. If any one becomes IN, the justification is invalidated. This is shown in `tests/test_outlist.py::TestOutlistCascading::test_multiple_outlist_nodes`.

### Why the flip cascades to dependents

Outlist nodes are not special-cased at the propagation layer. They are dependency edges, just like antecedents.

`tests/test_add_justification.py::TestNetworkAddJustification::test_add_justification_registers_dependents` shows that when a justification is added, both antecedent nodes and outlist nodes register the target as a dependent:

```python
net.add_justification("b", Justification(type="SL", antecedents=["a"], outlist=["e"]))
assert "b" in net.nodes["a"].dependents
assert "b" in net.nodes["e"].dependents
```

The reverse index is rebuilt by `Network._rebuild_dependents` at `reasons/network.py:27`. When a node changes truth value, the network can walk its `dependents` set and recompute those nodes. If any dependent flips, its dependents are recomputed in turn.

That is why outlist changes cascade exactly like antecedent changes:

- In `tests/test_outlist.py::TestOutlistCascading::test_outlist_cascade_through_chain`, `z` depends on `x`, and `x` is `unless y`. Asserting `y` flips `x` OUT and therefore flips `z` OUT.
- In `tests/test_add_justification.py::TestNetworkAddJustification::test_add_justification_cascades`, restoring `b` with a new justification flips `d` back IN because `d` depends on `b`.

The return values from operations also expose the cascade: tests check that changed node IDs appear in `changed`, e.g. `assert "x" in changed` in `tests/test_outlist.py::TestOutlistCascading::test_assert_outlist_node_retracts_dependent`.

### Summary

SL justifications are conjunctive rules over `antecedents` and `outlist`. CP justifications are consistency-based alternatives. Node truth is the OR of its justifications. Outlist nodes are dependency edges that can invalidate a justification when they become IN. A single surviving justification therefore determines the node's truth when no alternate justification remains, and any resulting truth flip propagates through the `dependents` reverse index.

## Topics to Explore

- [file] `reasons/network.py` — Inspect the full truth-value evaluation and propagation loop around line 979 and `_rebuild_dependents` at line 27.
- [function] `reasons/network.py:add_justification` — Shows how antecedents and outlist nodes are registered as dependency sources and how restoration cascades.
- [file] `reasons/__init__.py` — Defines `Justification`, node fields, and the `dependents` reverse index.
- [file] `tests/test_outlist.py` — Provides executable semantics for defaults, multiple outlist nodes, alternate justifications, and cascades.
- [general] `conditional-proof-consistency` — The exact CP consistency algorithm is not visible in the observations and should be traced in the network/evaluator implementation.

## Beliefs

- `sl-justification-requires-all-antecedents-in` — An SL justification is valid only when every antecedent is IN and every outlist node is OUT.
- `outlist-implements-defeasible-default-reasoning` — An outlist node going IN invalidates that justification, which can flip the conclusion OUT if no other justification remains valid.
- `node-truth-is-or-of-justifications` — A node remains IN if at least one of its justifications is valid, so duplicate or alternate justifications can prevent a single bad justification from flipping the node.
- `outlist-nodes-are-dependency-edges` — Outlist nodes are registered as dependency sources, so changes to them cascade to the justified node and its dependents.
- `missing-outlist-node-is-treated-as-out` — A referenced outlist node absent from the network is treated as OUT and does not block the justification.
