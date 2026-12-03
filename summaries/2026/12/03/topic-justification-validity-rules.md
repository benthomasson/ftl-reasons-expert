---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: The exact semantics of `SL`, `CP`, `antecedents`, and `outlist`, and how a valid justification is chosen as the active one.

# Semantics of `SL`, `CP`, `antecedents`, and `outlist`

## The four concepts

### `SL` and `CP` — justification types

A `Justification` is the record of *why* a node is believed. The type field is constrained to exactly two values (see `reasons/pg.py:45` — `CHECK (type IN ('SL', 'CP'))`).

- **`SL` (Support List)** — the classic Doyle TMS support-list justification. Per `reasons/__init__.py:11-12` a node with an `SL` justification is IN iff *all* of its `antecedents` (a.k.a. "inlist") are IN **and** all of its `outlist` nodes are OUT. This is the workhorse justification that gives the system its retraction cascade: if any antecedent is retracted, the justification fails and the node follows.
- **`CP` (Conditional Proof)** — described in `reasons/__init__.py:13` as "node is IN iff assumptions are consistent." `reasons/network.py:982` shows both types are handled in the same branch (`if j.type in ("SL", "CP"):`), so in this implementation the *evaluation* of `CP` is identical to `SL`: antecedents must be IN and outlist nodes must be OUT. The distinction is semantic — a `CP` justification is one whose antecedents are treated as *assumptions* you are discharging conditionally, whereas `SL` antecedents are premises/facts. The mechanics of validity are shared. (Note: `reasons/derive.py:33` mainly calls out `SL` for derived conclusions, and `tests/test_add_justification.py::test_add_cp_justification` confirms the API supports adding a `CP` justification alongside an existing `SL` one.)

### `antecedents` (the "inlist")

`antecedents` is a list of node IDs that must all currently be IN for the justification to be valid (`reasons/__init__.py:11`; comment at `reasons/network.py:979`). Under SL semantics:

- Every antecedent must be `truth_value == "IN"`.
- An empty `antecedents` list means the justification is *not* gated on any antecedent — it succeeds as long as the outlist is also satisfied. This is how "default" beliefs (`Justification(type="SL", antecedents=[], outlist=["y"])`) and the challenge-justification (`reasons/network.py:588`) work.
- `antecedents` is what gives derived nodes their retraction cascade: when an antecedent flips OUT, every SL justification that referenced it becomes invalid (`tests/test_outlist.py::TestOutlistCascading::test_outlist_cascade_through_chain`).

### `outlist`

`outlist` is the non-monotonic half of the justification: a list of node IDs that must all be OUT for the justification to be valid (`reasons/__init__.py:12, 15, 21`; `reasons/network.py:979`). It encodes Doyle's "believe X unless Y is believed."

Behaviors shown by the tests:

- Missing nodes are treated as OUT, so an outlist entry referring to a node that doesn't exist is vacuously satisfied (`tests/test_outlist.py::TestOutlistBasic::test_outlist_node_not_in_network`).
- Every entry must be OUT; asserting *any one* of them flips the dependent OUT (`tests/test_outlist.py::TestOutlistCascading::test_multiple_outlist_nodes`).
- Both the inlist and outlist conditions must hold simultaneously (`tests/test_outlist.py::TestOutlistBasic::test_outlist_with_inlist_both_fail`).
- The system treats outlist nodes as reverse dependencies: asserting an outlist node triggers a retraction cascade into the dependent (`tests/test_outlist.py::TestOutlistCascading::test_assert_outlist_node_retracts_dependent`).

The challenge/defend machinery in `reasons/network.py:586-588` leans on this: to challenge a premise it attaches a `Justification(type="SL", antecedents=[], outlist=[challenge_id])`. Since `challenge_id` starts IN, this justification is invalid and the target flips OUT; dismissing the challenge (retracting the challenge node) satisfies the outlist and the target comes back IN (`tests/test_dialectical.py::TestChallenge::test_dismiss_challenge_restores_target`).

## Which justification is "active"

A node carries a *list* of justifications (`node.justifications`). The evaluation rule shown by the tests:

1. **No justifications** → the node is a base premise; it is IN unconditionally (e.g. `net.add_node("a", "Premise A")` in `tests/test_dialectical.py::TestChallenge` starts IN).
2. **One or more justifications** → the node is IN **iff at least one justification is valid**. This is what makes redundant justifications work:
   - `tests/test_add_justification.py::test_added_justification_keeps_node_in_after_retract` — retracting `a` invalidates the first SL justification but the added `SL(c)` keeps the node IN.
   - `tests/test_outlist.py::TestOutlistWithMultipleJustifications::test_alternate_justification_survives_outlist` — asserting an outlist node kills one SL justification but the other keeps the node IN.
   - Conversely, when the *only* justification becomes invalid (the challenge case in `test_challenge_premise`) the node goes OUT — i.e., once a justification exists, it fully determines truth; the "default IN" behavior of a bare premise no longer applies.

The **active** justification — the one whose antecedents are reported in `explain` and used for depth/derivation analysis — is tracked in a `supporting_justification` index field. `reasons/derive.py` shows the consumption side (in `_get_depth`):

```python
si = node_data.get("supporting_justification")
if si is not None and 0 <= si < len(all_justifications):
    justifications = [all_justifications[si]]
else:
    justifications = all_justifications
```

So the node's `supporting_justification` points to a single selected entry; consumers like `_get_depth` treat that entry as the canonical one for depth computation and derivation reasoning. The observations do not show the *setter* of `supporting_justification`, but the natural reading — consistent with "ANY valid justification is sufficient" — is that the engine records the first valid justification it finds (or the last one that validated) and stores its index.

`explain()` exposes this same state per step: `steps[0]["truth_value"]`, `steps[0]["outlist"]`, and `steps[0]["violated_outlist"]` (`tests/test_outlist.py::TestOutlistExplain`), which lets you see *why* the chosen justification passed or failed.

## Summary table

| Field | Meaning | Validity check |
|---|---|---|
| `type == "SL"` | Support-list justification | all `antecedents` IN **and** all `outlist` OUT |
| `type == "CP"` | Conditional-proof justification | same in/out check (per `reasons/network.py:982`); semantics = antecedents are assumptions |
| `antecedents` | Nodes that must all be IN | empty list = vacuously true (default/ungated belief) |
| `outlist` | Nodes that must all be OUT | missing node IDs treated as OUT |
| Node truth | `IN` iff (no justifications **or** ≥1 valid justification) | multiple justifications are OR'd (`tests/test_add_justification.py`, `tests/test_outlist.py`) |
| Active justification | `node.supporting_justification` index | chosen from valid ones; consumed by `derive.py::_get_depth` |

## Gaps in the observations

- The implementation body of `reasons/network.py` around line 979 — the loop that iterates justifications, sets `truth_value`, and selects `supporting_justification` — is not included. We only see the comment on line 979 and the `if j.type in ("SL", "CP"):` guard on line 982. The exact "first vs. last valid" rule for `supporting_justification` therefore isn't visible.
- Whether `CP` has *any* code-path divergence from `SL` beyond the label (the comment in `__init__.py:13` implies it might, but line 982 suggests it does not) cannot be confirmed from the snippet alone.
- The `explain()` body in `reasons/network.py` (which populates `outlist` and `violated_outlist`) is not shown — only its outputs are tested.

## Topics to Explore

- [file] `reasons/network.py` — Read the body of the truth-value propagation loop around lines 970–1050 to confirm the exact rule for setting `supporting_justification` (first valid vs. last valid) and whether `CP` really shares the `SL` code path.
- [function] `reasons/network.py:add_justification` — See how adding a justification re-evaluates truth and cascades, especially the "node was a premise with no justifications" → "node has justifications" transition that flips default-IN off.
- [function] `reasons/network.py:challenge` — Trace how challenge/defend use `SL(antecedents=[], outlist=[challenge-id])` and how `supporting_justification` is maintained across dialectical chains.
- [file] `tests/test_add_justification.py` — Read the alternative-justification and outlist cases to fully internalize the "OR over justifications" semantics.
- [general] `supporting-justification-selection` — Determine whether the active justification is deterministic (a stable index) or merely "whichever one validated last," since this affects reproducibility of `explain` traces and `derive` depth calculations.

## Beliefs

- `sl-justification-validity-requires-all-antecedents-in-and-all-outlist-out` — An `SL` justification is valid exactly when every `antecedents` node is IN and every `outlist` node is OUT (`reasons/__init__.py:11-12`, `reasons/network.py:979`).
- `cp-justifications-share-sl-validity-check` — `CP` justifications are evaluated through the same branch as `SL` (`reasons/network.py:982`), differing only in the intended role of their antecedents (assumptions vs. facts).
- `node-truth-is-or-over-justifications` — A node with at least one justification is IN iff at least one justification is valid; a bare premise with zero justifications is IN unconditionally until a justification is attached (`tests/test_add_justification.py`, `tests/test_dialectical.py::TestChallenge::test_challenge_premise`).
- `outlist-missing-nodes-are-treated-as-out` — Outlist entries referring to non-existent node IDs are vacuously satisfied because absent nodes are considered OUT (`tests/test_outlist.py::TestOutlistBasic::test_outlist_node_not_in_network`).
- `supporting-justification-index-drives-depth-computation` — `node.supporting_justification` selects the single active justification used by `derive.py::_get_depth` when computing depth (`reasons/derive.py`, `_get_depth`).
