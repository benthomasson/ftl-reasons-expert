---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: The SL semantics at `reasons/__init__.py:11` require a well-founded network; understanding how cycles violate it informs severity levels.

## What `reasons/__init__.py:11` actually says

Line 11 is the second clause of the SL truth rule (lines 10–11 in the `Justification` docstring):

```
- SL (Support List): node is IN iff ALL antecedents (inlist) are IN
  AND ALL outlist nodes are OUT
```

The load-bearing word is **"iff"**. A node's truth value is defined as a strict logical equivalence over its antecedents and outlist — not merely an implication. That turns each node into a recursive equation, and computing its value means finding a *fixed point* over the whole dependency graph.

## Why this demands a well-founded network — in theory

- **Mutual inlist cycles are under-determined.** Take `A` justified by `B` and `B` justified by `A` (no premises). The iff is satisfied by both `(IN, IN)` and `(OUT, OUT)`. Without a base case to anchor the recursion, the network has multiple valid truth assignments and no canonical answer.
- **Self-referential outlist is unsatisfiable.** If `A`'s outlist contains `A`, then `A is IN ⇔ A is OUT` — the equation has no solution at all.
- **Mixed cycles oscillate.** A cycle that routes through both an `antecedents` edge and an `outlist` edge (e.g. `A`'s inlist includes `B`, `B`'s outlist includes `A`) can produce non-monotonic oscillation when `retract`/`assert_node` propagate.
- A **well-founded** network is one whose recursive chains bottom out either at a premise (no justifications → IN by default, per the `Node` docstring in `reasons/__init__.py`) or at a fixpoint that is provably unique. That's the property needed to make the iff give a single, order-independent answer.

## What the code actually enforces — and what it doesn't

The observations are decisive here:

| Regex | Target | Matches |
|---|---|---|
| `well[-_ ]?founded|wellfounded|well founded` | repo | **0** |
| `cycle|cyclic|acyclic|loop` | `reasons/` | **0** |
| `cycle|cyclic|acyclic|well[-_ ]?founded|severity` | `tests/` | **0** for cycle/well-founded parts |

`reasons/network.py` implements "Doyle's (1979) TMS algorithm" (module docstring lines 1–8) and exposes `_rebuild_dependents`, `verify_dependents`, `retract`, `assert_node`, `_propagate`, and `_compute_truth`. It performs **fixpoint propagation** — but there is no precondition check that the network is well-founded, no `_check_cycles()`, and no error raised when a cycle is present. The property exists in TMS theory; it is **not an enforced invariant in this repo.**

## What "severity" actually means here — and it is not cycle-derived

The second half of the claim ("…informs severity levels") is contradicted by the codebase. `severity` shows up in exactly three patterns:

1. **`reasons/contradictions.py:36–43`** — the `CONTRADICTION_PROMPT` asks the LLM: `- Severity: High|Medium|Low`.
2. **`reasons/contradictions.py:87, 96–97, 107`** — `parse_contradiction_response` reads `severity` back out of the LLM reply line-by-line (`elif line.lower().startswith("severity:")`).
3. **`reasons/api.py:5285` and `reasons/cli.py:3163`** — display the field; `tests/test_contradictions.py:100,148` assert the *parser* preserves the LLM's string.

Severity is a **free-text label attached to LLM-proposed nogoods**, not a classification of cycle structure. Nothing in the codebase inspects `antecedents`/`outlist` topology before assigning severity.

## The implied theory-to-code mapping (design intent, not implementation)

If cycle-aware severity were wired in, the natural mapping would be:

- No cycles → well-founded, unique fixpoint → **no severity signal**.
- Inlist-only cycle → mutual-support loop, multiple fixpoints possible → **Low–Medium**.
- Self-referential outlist → unsatisfiable (`A IN ⇔ A OUT`) → **High**.
- Mixed inlist/outlist cycle → potential oscillation → **High**.

None of these mappings appears in `reasons/network.py`, `reasons/contradictions.py`, or `tests/`.

## Verdict and what's missing

- The SL semantics at `reasons/__init__.py:11` **do** logically require well-foundedness for unique truth values — that part is TMS theory (Doyle 1979).
- This repo **does not check, enforce, or report** well-foundedness violations, and its only `severity` field is LLM-extracted from nogood text.
- If a colleague asserts "cycles inform severity," that is a **candidate design goal**, not existing behavior.

**Missing from the observations to fully close this question:**
- The body of `_compute_truth` and `_propagate` in `reasons/network.py` (only lines 1–250 of 1002 were returned — the fixpoint loop may silently handle cycles, or may infinite-loop on them).
- Any `validate()` / integrity-check function outside the grep patterns (e.g. named `_is_consistent` or `check_graph`).
- Whether `retract`'s return list of "changed" node IDs can grow without bound in a cycle — the answer depends on the unseen `_propagate` body.

## Topics to Explore

- [file] `reasons/network.py` — Read lines 250–1002 to inspect `_compute_truth` and `_propagate`; they are the point where cycle non-termination or fixpoint resolution actually happens (or doesn't).
- [function] `reasons/network.py:_compute_truth` — The evaluator that applies the SL iff rule; its behavior on self-referential justifications determines whether well-foundedness is a real runtime hazard.
- [function] `reasons/network.py:_propagate` — Retraction/restoration cascade; a cycle here can cause an unbounded "changed" list or oscillation.
- [file] `reasons/contradictions.py` — Confirms that `severity` is LLM-authored text, not cycle-derived, so any severity-from-cycle logic would be new code.
- [general] `doyle-tms-fixpoints` — Background on Doyle 1979's fixpoint semantics, to understand why an "iff" SL rule without a well-foundedness guard yields non-unique truth values.

## Beliefs

- `sl-semantics-uses-iff-not-implication` — The SL rule at `reasons/__init__.py:10-11` is stated as an "iff" over antecedents and outlist, making node truth values a fixed-point equation rather than a one-way rule.
- `well-foundedness-not-enforced` — No code path in `reasons/` or `tests/` checks for acyclicity or well-foundedness (grep returns 0 matches for both patterns).
- `severity-is-llm-extracted` — The `severity` field is parsed from an LLM response in `parse_contradiction_response` (`reasons/contradictions.py:96-97`), not computed from network topology.
- `cycles-causes-non-unique-truth-values` — A cycle through inlist edges satisfies the SL iff for multiple truth assignments, so without well-foundedness `_compute_truth` is under-determined.
- `premise-default-is-well-founded-base-case` — Nodes with no justifications default to `IN` (`Node` docstring, `reasons/__init__.py`), which is the only grounding the current `Network` uses to anchor fixpoints.
