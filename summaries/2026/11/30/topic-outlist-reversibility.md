---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: How the outlist justification makes a supersession reversible (new node retracted ⇒ old node comes back), which is the mechanism that lets `network.py` promise reversibility without storing a "superseded" flag.

# How the outlist makes supersession reversible

## The naïve alternative (and why this codebase avoids it)

A typical supersession implementation stores the relationship as state on the old node — e.g. `old.superseded_by = new` or `old.is_superseded = True` — and then writes paired code to clear it when `new` is retracted. That has two costs: the flag can desync from the actual truth values, and reversal requires an explicit inverse operation.

This codebase instead re-uses Doyle's SL justification **outlist** to encode supersession structurally. The result is that the "superseded" relationship is a normal dependency edge, and reversal is just re-derivation.

## The encoding: "old holds unless new is believed"

`Justification` in `reasons/__init__.py` (lines 7–21) has both:

- `antecedents` — must all be IN (the inlist)
- `outlist` — must all be OUT (line 21)

To supersede `old` with `new`, you give `old` a justification whose `outlist` contains `new`. Nothing is added to `old`'s identity — no boolean, no pointer. The relationship is expressed as an ordinary SL condition: *"old holds unless new is IN."*

## Truth is derived, not stored

A node's `truth_value` is recomputed from its justifications rather than being set directly. `tests/test_outlist.py` pins the semantics:

- `test_outlist_valid_when_out` — `X` with `outlist=["y"]` and `y` OUT → `X` IN.
- `test_outlist_invalid_when_in` — same justification, `y` IN → `X` OUT.
- `test_outlist_with_inlist` — `SL(antecedents=["a"], outlist=["y"])` requires A IN *and* Y OUT.
- `test_outlist_node_not_in_network` — an absent outlist ID is treated as OUT, so the condition is satisfied.
- `test_alternate_justification_survives_outlist` — a node is IN iff *any* of its justifications is valid; a violated outlist only invalidates that one justification.

## Propagation carries the reversal

Because `old`'s truth value is a function of `new`'s truth value, changing `new` must reach `old`. `Network._rebuild_dependents` and `add_node` (in `reasons/network.py`) register every outlist ID as an upstream dependent of the gated node:

```python
for out_id in j.outlist:
    if out_id in self.nodes:
        self.nodes[out_id].dependents.add(node.id)
```

`verify_dependents` treats outlist edges symmetrically with antecedents, and the `add_node` docstring explicitly notes *"Both can affect this node's truth value when they change."*

The two mutators then cascade:

- `Network.retract(node_id, reason)` flips `new` to OUT and calls `self._propagate(node_id)`.
- `Network.assert_node(node_id)` flips `new` to IN and calls `self._propagate(node_id)`.

`_propagate` walks the dependents set and recomputes `_compute_truth` on each. For `old`, that re-evaluates the outlist:

- `new` now IN → outlist no longer satisfied → `old`'s justification invalid → `old` goes OUT.
- `new` now OUT → outlist satisfied → justification valid again → `old` restored IN.

The round trip is exactly what `test_assert_outlist_node_retracts_dependent` and `test_retract_outlist_node_restores_dependent` exercise, and `test_multiple_outlist_nodes` shows the behavior flipping back and forth with repeated assert/retract.

## Why "no superseded flag" is safe

Two invariants in `network.py`'s module docstring make the encoded condition sufficient:

1. **Retracted nodes stay in `Network.nodes`** — *"Retracted nodes stay in the network (enables restoration without rederivation)."* So `old`'s justifications and `new`'s node never disappear.
2. **Restoration is just a truth flip + propagation** — `assert_node` removes `_retracted` metadata and calls `_propagate`; there is no special "un-supersede" path.

Because supersession is only ever a normal dependency (`old` ← outlist ← `new`), reversal is the same code path used for any other outlist-gated default. There is no second piece of state to desync.

## A caveat worth clearing up

`build_wiki.py` (lines 72–73) and `compact.py` (lines 103–104) *do* read `metadata["superseded_by"]`, and `compact.py` reads `retract_reason`/`stale_reason`. `Node.retracted_at` (`reasons/__init__.py` line 49) and the `_retracted` metadata key written by `retract` also exist. All of those are **display/audit bookkeeping** — human-readable reasons and timestamps. None of them drive truth propagation. The reversibility guarantee is carried entirely by the outlist on the SL justification; the metadata just explains *why* the outlist flip happened.

## Topics to Explore

- [function] `reasons/network.py:_propagate` — The queue-based cascade that actually walks `dependents` when a truth value flips.
- [function] `reasons/network.py:_compute_truth` — Where SL validity (all antecedents IN, all outlist OUT) and multi-justification OR-semantics are combined.
- [file] `reasons/derive.py` — How outlist-gated DERIVE/GATE beliefs are generated (see lines ~80–90 and ~360–380); shows the outlist pattern being constructed rather than just consumed.
- [file] `reasons/import_agent.py` — Uses an `agent:inactive` sentinel in outlists (lines 11, 62, 232) to make an entire imported agent's beliefs reversible as a group.
- [file] `tests/test_outlist.py` — The full behavioral spec: validity, cascading, multi-justification, persistence round-trip.

## Beliefs

- `sl-justification-validity-requires-outlist-out` — An SL justification is valid only when all `antecedents` are IN and all `outlist` nodes are OUT.
- `outlist-nodes-registered-as-dependents` — `_rebuild_dependents` and `add_node` add every outlist ID to the gated node's `dependents`, so outlist changes trigger propagation.
- `reversibility-does-not-require-superseded-flag` — Restoring a superseded node needs no boolean or pointer on the old node; the "unless new" condition lives entirely in the SL justification's `outlist`.
- `retracted-nodes-stay-in-network` — Retracted nodes remain in `Network.nodes` (per the module docstring), enabling restoration by truth flip rather than re-adding.
- `node-is-in-iff-any-justification-valid` — A node is IN as long as at least one justification is valid; a violated outlist only invalidates that single justification, not the node.
