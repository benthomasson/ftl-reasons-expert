---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: SL vs CP vs outlist (non-monotonic) semantics; the concept that unifies derive, contradictions, and verify.

# SL vs CP vs outlist: Justification Semantics in `reasons`

## The three justification kinds

The `reasons/__init__.py` docstring (lines 11–21) states the core semantics directly:

- **SL (Support List)** — a node is **IN iff** *all* `antecedents` (the "inlist") are IN **AND** *all* `outlist` nodes are OUT.
- **CP (Conditional Proof)** — a node is **IN iff** its assumptions are *consistent*.
- **Outlist** is the non-monotonic addition to SL: *"believe X unless Y is [believed]"*. A default/fact holds until the defeater turns IN.

These are stored per-node as a list of `Justification` objects, each with a `type` field (`"SL"` or `"CP"`), an `antecedents` list, and an `outlist` list (`reasons/__init__.py:19-21`, persisted in the `justifications` table with `type`, `antecedents_json`, `outlist_json` — `reasons/storage.py:42-51`).

## SL semantics in depth

An SL justification is a *literal* set of conditions:

```
GREAT
  antecedents ⊂ IN  ∧  outlist ∩ IN = ∅
```

`tests/test_outlist.py` encodes the exact truth table:

- `test_outlist_valid_when_out` — X with empty antecedents and a retracted `outlist=["y"]` → **IN** (a default).
- `test_outlist_invalid_when_in` — asserting `y` flips X → **OUT** (`test_outlist.py:TestOutlistBasic`).
- `test_outlist_with_inlist` — X holds only when `a` is IN *and* `y` is OUT.
- `test_outlist_node_not_in_network` — an absent outlist node is treated as OUT (not believed), so X holds.
- `test_multiple_outlist_nodes` — **all** outlist nodes must be OUT; any single one IN defeats the justification.

Crucially, **multiple justifications are independent OR-branches**: `test_alternate_justification_survives_outlist` proves X stays IN as long as *some* justification is valid, even when one is defeated.

## CP semantics

CP is a *conditional-proof* justification: the node is warranted by the **consistency** of a set of assumptions, rather than by their truth. That is exactly where **nogoods** enter the picture — a nogood is a set of beliefs that cannot all be true simultaneously (`reasons/contradictions.py:1-5`). A CP justification is effectively "assuming A, B, C is consistent (no nogood is satisfied), therefore X." CP is only *documented* in `reasons/__init__.py:13`; the full consistency-checking implementation lives in `reasons/network.py`, which is **not included in these observations**.

## Non-monotonicity: outlist + nogood

Reasoning here is **non-monotonic**: adding a belief can *retract* conclusions. Two mechanisms:

1. **Outlist** — asserting a defeater node flips a dependent from IN to OUT (`test_assert_outlist_node_retracts_dependent`). Retracting it flips it back (`test_retract_outlist_node_restores_dependent`), and the flip cascades through chains (`test_outlist_cascade_through_chain`).
2. **Nogood** — a global constraint `¬(A ∧ B ∧ …)`. If all members go IN, the network is inconsistent; resolution retracts or flags one. (In these files nogoods are only *detected* — see below.)

## The unifying concept

**Every belief is IN iff it has at least one valid justification, and validity is a predicate over other beliefs' truth values.** That's the invariant connecting all three modules:

| Operation | Role in the justification machinery |
|---|---|
| **`derive.py`** | *Proposes new justifications*. `DERIVE` proposals become SL justifications over existing beliefs (with `Mode: ALL` or `ANY` — `reasons/derive.py:46-60`); `GATE` proposals become SL **with an outlist**, directly encoding the non-monotonic "unless" pattern (`reasons/derive.py:80`, parsed by `parse_proposals` at `reasons/derive.py:392-466`). Derive is *authoring justifications*. |
| **`contradictions.py`** | *Detects invalidity constraints*. `detect_contradictions` batches IN beliefs to an LLM (`reasons/contradictions.py:130-176`) to produce `NOGOOD` sets (`parse_contradiction_response`, requiring ≥2 claims — `test_contradictions.py:TestParseContradictionResponse::test_requires_minimum_two_claims`). Nogoods are the consistency predicates that justify CP nodes and that *must remain unsatisfied* for the network to be coherent. |
| **`verify.py`** | *Validates the ground-level warrant*. `verify_beliefs` reads each belief's source file and asks an LLM for CONFIRMED / STALE / PARTIAL / INCONCLUSIVE (`reasons/verify.py:21-50`). A STALE verdict breaks the belief's warrant; `api.verify_belief(..., retract=True)` then retracts the belief and lets the SL cascade propagate (`test_verify.py:test_retract_stale`). |

So the same loop runs everywhere: **a belief is a node; a node's truth is a function of its justifications; a justification's validity depends on the truth of other nodes (inlist, outlist, or consistency against nogoods); and changing one node's truth propagates by re-evaluating justifications.** `derive` adds candidates to the function, `contradictions` supplies consistency constraints (the CP side), and `verify` pins the function's base cases to the real world.

**Outlist is what makes this loop non-monotonic; nogoods are what make CP justifications meaningful; and verify grounds the iteration.** They are three faces of one propagation engine whose implementation lives in `reasons/network.py` (referenced but not in these observations) and whose constraints are persisted atomically in SQLite (`reasons/storage.py:45-50`, `test_outlist.py:TestOutlistPersistence`).

## What's missing

- The actual `reasons/network.py` propagation algorithm (how `assert_node`/`retract` re-evaluate SL vs CP, how CP checks consistency against `network.nogoods`).
- Whether CP justifications are ever *created* by any command, or only parsed from imports — not shown.
- The full `reasons/__init__.py` (`Justification`, `Node`, `Nogood` class definitions).

## Topics to Explore

- [file] `reasons/network.py` — The real propagation engine: how `assert_node`/`retract` re-evaluate SL and CP justifications and cascade changes.
- [function] `reasons/contradictions.py:detect_contradictions` — Batching logic and how found nogoods are applied to the network (auto-apply path in `test_contradictions.py`).
- [function] `reasons/verify.py:verify_beliefs` — The LLM source-checking contract that grounds premises, and how `api.verify_belief` stitches it to retraction cascades.
- [general] `cp-consistency-checking` — How CP justifications query `network.nogoods`; the code path that turns "no nogood satisfied" into warrant.
- [file] `reasons/derive.py` — The `GATE`/`unless` proposal → outlist-gated SL justification pipeline (lines 80, 392–466).

## Beliefs

- `sl-justification-requires-all-antecedents-in` — An SL justification is valid only when every antecedent is IN and every outlist node is OUT; multiple justifications OR together, so a node survives if any one is valid.
- `outlist-enables-non-monotonic-retraction` — Asserting an outlist node flips its dependent OUT and retracting it flips the dependent back IN, cascading transitively (tests/test_outlist.py:TestOutlistCascading).
- `derive-produces-outlist-gated-justifications` — `parse_proposals` in reasons/derive.py converts `### GATE` responses with an `Unless:` line into SL justifications carrying an outlist.
- `nogood-requires-two-claims` — `parse_contradiction_response` drops any NOGOOD with fewer than two claim IDs after filtering (tests/test_contradictions.py:test_requires_minimum_two_claims).
- `verify-stale-retract-cascades` — A STALE verdict with `retract=True` retracts the belief and lets the SL dependency cascade propagate OUT (tests/test_verify.py:test_retract_stale).
