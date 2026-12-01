---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Trace the truth-value evaluation for `SL` justifications to confirm exactly how antecedents and outlists determine `IN`/`OUT`.

## SL truth-value evaluation

### 1. Data model

`Justification` is defined in `reasons/__init__.py:7`. For an `SL` justification:

- `antecedents` is the inlist: every node ID listed here must be `IN` (`reasons/__init__.py:20`).
- `outlist` is the negative/defeater list: every node ID listed here must be `OUT` (`reasons/__init__.py:21`).
- The module docstring states the rule directly: `SL` means a node is `IN` iff **ALL** antecedents are `IN` **AND ALL** outlist nodes are `OUT` (`reasons/__init__.py:11-12`).
- `truth_value` is stored as `"IN"` or `"OUT"` (`reasons/__init__.py:35`).

### 2. Per-justification predicate

The core check is summarized in `reasons/network.py:979`:

> `SL: all antecedents (inlist) must be IN AND all outlist must be OUT.`

The evaluation branch begins at `reasons/network.py:982` with:

```python
if j.type in ("SL", "CP"):
```

So for an `SL` justification `j`, the effective predicate is:

```text
valid_SL(j) =
    all(network.nodes[a].truth_value == "IN" for a in j.antecedents)
    AND
    all(network.nodes[o].truth_value == "OUT" for o in j.outlist)
```

This has two important consequences:

1. **Antecedents are conjunctive.** If even one antecedent is `OUT`, the justification fails.
2. **Outlists are also conjunctive.** If even one outlist node is `IN`, the justification fails. This is the non-monotonic “believe X unless Y is believed” behavior described in `reasons/__init__.py:15-17`.

An empty list imposes no constraint, so an empty `antecedents` list imposes no `IN` requirement, and an empty `outlist` imposes no `OUT` requirement.

### 3. Node-level aggregation

A node’s final truth value is not determined by a single justification alone. The rule in `reasons/__init__.py:30-31` is:

- A node is `IN` if **ANY** of its justifications is valid.
- A premise with no justifications is `IN` by default.

So for a node that has justifications:

```text
node_IN = any(valid_SL(j) for j in node.justifications)
```

If at least one justification is valid, the node stays or becomes `IN`. If all justifications fail, the node is `OUT`.

This is confirmed by `tests/test_outlist.py` in `TestOutlistWithMultipleJustifications.test_alternate_justification_survives_outlist`: `x` has two SL justifications, one blocked by outlist `y`, but remains `IN` because the alternate SL justification via antecedent `a` is still valid. When `a` is retracted, both justifications fail and `x` goes `OUT`.

### 4. Outlist behavior in practice

The tests in `tests/test_outlist.py` confirm the semantics:

- `test_outlist_valid_when_out`: `x` has `SL(antecedents=[], outlist=["y"])`. If `y` is `OUT`, `x` is `IN`.
- `test_outlist_invalid_when_in`: if `y` is `IN`, `x` is `OUT`.
- `test_outlist_with_inlist`: `x` requires `a` to be `IN` and `y` to be `OUT`.
- `test_outlist_with_inlist_both_fail`: if `a` is `OUT`, `x` is `OUT` regardless of `y`.
- `test_outlist_node_not_in_network`: a missing outlist node is treated as `OUT`, i.e. absent means “not believed.”
- `test_multiple_outlist_nodes`: all outlist nodes must be `OUT`; asserting even one outlist node makes `x` go `OUT`.

### 5. Cascading and explanation

Outlist changes propagate. In `TestOutlistCascading`:

- `test_assert_outlist_node_retracts_dependent`: asserting `y` causes dependent `x` to go `OUT`.
- `test_retract_outlist_node_restores_dependent`: retracting `y` restores `x` to `IN`.
- `test_outlist_cascade_through_chain`: asserting `y` makes `x` go `OUT`; then `z`, which depends on `x` via `SL(antecedents=["x"])`, also goes `OUT`.

`Network.explain` surfaces the same information. In `tests/test_outlist.py`, `test_explain_shows_outlist_on_valid` checks `steps[0]["outlist"] == ["y"]`, and `test_explain_shows_violated_outlist` checks `steps[0]["violated_outlist"] == ["y"]` when the outlist blocks the justification.

### 6. What the observations do not fully show

The exact evaluation loop beyond `reasons/network.py:982` is not included in the observations. In particular, the observations do not show:

- Whether a missing **antecedent** is treated as `OUT`, as an error, or as false-by-default.
- The exact iteration/fixpoint algorithm used when cascading through cycles.
- The full internal implementation of `Network.assert_node`, `Network.retract`, or `Network.explain`.

The documented rule and the outlist tests are consistent, but the missing-antecedent case should be checked in `reasons/network.py` directly.

## Topics to Explore

- [file] `reasons/network.py` — Inspect the full evaluation loop around lines 979-982 to confirm exact handling of missing antecedents, cycles, and repeated propagation.
- [function] `reasons/network.py:assert_node` — Trace how asserting an outlist node causes dependent justifications to be re-evaluated and cascaded.
- [function] `reasons/network.py:retract` — Confirm how retracting or restoring an outlist node makes dependent nodes flip back to `IN`.
- [function] `reasons/network.py:explain` — See how `outlist` and `violated_outlist` are populated for explanation traces.
- [file] `tests/test_outlist.py` — Use the outlist tests as executable specifications for `SL` inlist/outlist behavior.

## Beliefs

- `sl-justification-validity-requires-in-antecedents-and-out-outlist` — An `SL` justification is valid only when every antecedent is `IN` and every outlist node is `OUT`.
- `node-is-in-when-any-justification-valid` — A node with justifications is `IN` if any one of its justifications is valid; it is `OUT` only when none are valid.
- `premise-defaults-to-in` — A premise with no justifications is `IN` by default.
- `missing-outlist-node-is-treated-as-out` — A referenced outlist node absent from the network does not block an `SL` justification; it is treated as `OUT`.
- `outlist-change-cascades-to-dependent-truth-values` — Asserting an outlist node can retract dependent nodes, and retracting it can restore them.
