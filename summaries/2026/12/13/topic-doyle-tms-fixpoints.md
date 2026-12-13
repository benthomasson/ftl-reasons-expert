---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Background on Doyle 1979's fixpoint semantics, to understand why an "iff" SL rule without a well-foundedness guard yields non-unique truth values.

## Background: Doyle 1979 fixpoint semantics

Doyle’s TMS treats belief status as a solution to a system of recursive equations over the dependency graph. A node is `IN` when at least one of its justifications is valid; an SL justification is valid when its **inlist** antecedents are `IN` and its **outlist** antecedents are `OUT` (`tests/test_outlist.py:3`). In the simplified inlist-only SL form documented in this repo, that becomes a biconditional:

> `node IN` iff all antecedents are `IN`

That is exactly the statement in `reasons/__init__.py:11`: “SL (Support List): node is IN iff ALL antecedents (inlist) are IN.”

This is why the implementation talks about fixpoints. Changing one belief can cascade into dependents, so the network recomputes until statuses stop changing. `reasons/network.py:907` says the system “iterates to a fixpoint so cascading changes propagate regardless of” order. `reasons/pg.py:1593` has a function that recomputes truth values for derived nodes “to a fixpoint.” `CHANGELOG.md:54` notes that `recompute_all` uses fixpoint iteration with an iteration cap.

### Why an “iff” SL rule alone does not determine unique truth values

A set of `iff` rules defines a set of simultaneous boolean equations. In an acyclic, grounded network, those equations have a natural unique solution: start from premises, evaluate derived nodes bottom-up, and every `IN` node has a finite support chain ending in premises.

Without a well-foundedness guard, cycles can satisfy the equations in more than one way.

Example 1 — self-support:

```text
A: SL inlist = [A]
```

The equation is:

```text
A IN iff A IN
```

Both assignments satisfy it:

```text
A = IN
A = OUT
```

The `IN` solution is circular and unfounded: `A` is only supported by itself. A well-foundedness guard would reject that and force `A = OUT`.

Example 2 — mutual support:

```text
A: SL inlist = [B]
B: SL inlist = [A]
```

The equations are:

```text
A IN iff B IN
B IN iff A IN
```

Both assignments are consistent:

```text
A = IN,  B = IN
A = OUT, B = OUT
```

Again, the all-`IN` solution has no external grounding. Without a guard that requires every `IN` node to have a well-founded support path, the biconditional rules alone cannot distinguish the grounded solution from the self-supporting one.

This is the semantic problem: fixpoint iteration can converge to one of several consistent truth-value assignments depending on initialization, update order, or iteration cap. The `iff` rule says what must be true at a fixpoint; it does not by itself say which fixpoint is intended. A well-foundedness guard is what selects the grounded/least fixpoint and prevents circular support from making a belief independently true.

The gathered search found **zero** matches for `well.?founded|well_founded|well-founded`, so the codebase does not appear to expose that concept by name in the searched files. The relevant mechanisms visible here are fixpoint recomputation (`reasons/network.py:907`, `reasons/pg.py:1593`) and the iteration cap mentioned in `CHANGELOG.md:54`. The exact initialization and iteration-order logic are not included in the observations, so to confirm whether this implementation explicitly selects a least/grounded fixpoint, inspect the bodies around those lines.

## Topics to Explore

- [file] `reasons/network.py` — Contains the fixpoint loop at line 907; inspect initialization, update order, and any cycle handling.
- [file] `reasons/pg.py` — Contains `recompute truth values ... to a fixpoint` at line 1593; inspect how derived-node statuses are recomputed.
- [file] `CHANGELOG.md` — Documents that `recompute_all` uses fixpoint iteration with an iteration cap (#12), which is relevant to ambiguous or non-converging cycles.
- [file] `tests/test_outlist.py` — Explains the Doyle inlist/outlist semantics that make SL justifications non-monotonic.
- [general] `well-foundedness-guard` — Compare Doyle’s well-founded support notion with this codebase’s apparent lack of an explicitly named guard.

## Beliefs

- `sl-rule-documented-as-iff-all-antecedents-in` — `reasons/__init__.py:11` documents SL as “node is IN iff ALL antecedents (inlist) are IN”.
- `sl-justifications-have-inlist-and-outlist` — `tests/test_outlist.py:3` says SL justifications have both an inlist that must be `IN` and an outlist that must be `OUT`.
- `recompute-all-uses-fixpoint-iteration-with-cap` — `CHANGELOG.md:54` states that `recompute_all` uses fixpoint iteration with an iteration cap.
- `network-fixpoint-iteration-propagates-cascades` — `reasons/network.py:907` says fixpoint iteration lets cascading changes propagate regardless of order.
- `pg-recompute-truth-values-to-fixpoint` — `reasons/pg.py:1593` recomputes truth values for all derived nodes to a fixpoint.
