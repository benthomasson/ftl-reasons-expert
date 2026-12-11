---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Explains why a retraction can produce both OUT and IN flips via `unless`/outlist dependencies.

## Explanation

The observed tests define the behavior of `unless`/outlist dependencies, even though the actual propagation implementation is not in the observation set.

`tests/test_outlist.py:1-250` states Doyle’s SL rule: a justification has an **inlist** (`antecedents`) that must be **IN** and an **outlist** that must be **OUT**. So for:

```python
Justification(type="SL", antecedents=["a"], outlist=["y"])
```

the justification is valid only when `a` is IN and `y` is OUT. A node is IN if any of its justifications is valid; otherwise it is OUT. The tests exercise this directly in `TestOutlistBasic.test_outlist_valid_when_out`, `test_outlist_invalid_when_in`, and `test_outlist_with_inlist`.

A retraction sets the target node to OUT. That can cause two opposite effects:

1. **IN → OUT flips via positive/inlist dependencies**  
   If the retracted node was an antecedent, dependent justifications become invalid. With no alternate justification, the dependent flips OUT.  
   `tests/test_backtracking.py:1-309`, `TestBacktrackingInNogood.test_shared_premise_resolves_both`, shows `A -> B` and `A -> C`; retracting `A` makes both `B` and `C` OUT. `tests/test_outlist.py` also shows an OUT antecedent invalidates an `SL` justification in `test_outlist_with_inlist_both_fail`.

2. **OUT → IN flips via negative/outlist dependencies**  
   If the retracted node was in an outlist, the condition “that node must be OUT” becomes satisfied. A default justification can then become valid, flipping the dependent from OUT to IN.  
   `tests/test_outlist.py`, `TestOutlistCascading.test_retract_outlist_node_restores_dependent`, shows `X unless Y`: while `Y` is IN, `X` is OUT; after `retract("y")`, `X` becomes IN. `test_multiple_outlist_nodes` and `TestOutlistAPI.test_add_with_unless` show the same pattern.

Both directions can occur in one retraction when the retracted node is used in both roles. For example, if `z` has antecedent `y` and `x` has outlist `y`, then retracting `y` can invalidate `z`’s justification while validating `x`’s default. The tests establish both directions separately; the combined case follows from the same validity rule.

Cascades then require recomputation to a fixpoint: a new OUT can invalidate further positive dependents, while a new IN can satisfy other positive dependents or invalidate other `unless` defaults. The tests also show that flips are not unconditional: `TestOutlistWithMultipleJustifications.test_alternate_justification_survives_outlist` keeps `X` IN because a backup justification remains valid.

What is missing: the actual retraction/recompute algorithm. `reasons_lib/network.py:1-2` and `reasons_lib/derive.py:1-2` only re-export from `reasons.network` and `reasons.derive`, so the implementation of `retract`, queueing, cycle handling, and fixpoint logic is not shown. Also, the grep observations report zero matches for `outlist|unless` and `retract|flip`, which conflicts with the test contents; those grep results are likely scoped away from the relevant tests/implementation.

## Topics to Explore

- [file] `reasons/network.py` — The real network implementation behind `reasons_lib/network.py:1-2`; inspect how `retract` propagates truth-value changes.
- [function] `reasons/network.py:Network.retract` — Entry point for retraction; check whether it uses a queue, global recompute, or dependency-indexed invalidation.
- [file] `reasons/derive.py` — Likely contains the derivation/truth-value recomputation logic hidden behind `reasons_lib/derive.py:1-2`.
- [file] `tests/test_outlist.py` — Behavioral spec for OUT→IN restoration, IN→OUT invalidation, multiple justifications, and API-level `unless`.
- [general] `dependency-fixpoint-and-cycles` — Investigate how mixed positive and negative dependencies are resolved to a stable IN/OUT assignment, especially with cycles or alternate justifications.

## Beliefs

- `outlist-requires-out` — An SL justification with `outlist=["y"]` is valid only when `y` is OUT or absent, as tested in `TestOutlistBasic`.
- `antecedents-require-in` — An SL justification with `antecedents=["a"]` is invalid when `a` is OUT, as tested in `test_outlist_with_inlist_both_fail` and the backtracking tests.
- `retraction-restores-unless-defaults` — Retracting an outlist node can flip a dependent from OUT to IN when no other justification is invalid, as in `TestOutlistCascading.test_retract_outlist_node_restores_dependent`.
- `retraction-invalidates-positive-dependents` — Retracting a shared antecedent can flip multiple dependent nodes from IN to OUT when no alternate justification remains, as in `TestBacktrackingInNogood.test_shared_premise_resolves_both`.
- `alternate-justification-prevents-out-flip` — A node remains IN if at least one alternative justification remains valid after a retraction, as in `TestOutlistWithMultipleJustifications.test_alternate_justification_survives_outlist`.
