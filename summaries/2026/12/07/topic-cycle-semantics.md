---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Whether RMS permits cyclic justifications and what truth/depth should mean for non-well-founded cycles.

# Cyclic justifications and non-well-founded truth/depth in RMS

## What the observed code establishes

The observations do **not** include the actual truth-propagation implementation. Both `compute_truth` and `compute_depth` have zero definitions, and the searched tests contain no matches for cycle/recursion/depth/truth terms. So the codebase as observed is **insufficient to definitively say whether RMS permits cyclic justifications**.

That said, the depth code clearly *tolerates* cycles rather than rejecting them:

- In `reasons/derive.py`, `_get_depth` contains a cycle guard:
  ```python
  memo[node_id] = 0  # cycle guard
  ```
  If recursion reaches an in-progress node, it returns the memoized `0` instead of recursing forever. Later the node’s memo entry is overwritten with the computed depth.
- `CHANGELOG.md` line 46 explicitly lists “Cycle guard in depth computation,” confirming that cycles were at least considered in depth calculation.
- The `reasons/derive.py` prompt describes a TMS/RMS with:
  - depth-0 base premises,
  - depth-1+ derived conclusions,
  - ALL/ANY support-list justifications,
  - outlist-gated conclusions,
  - automatic retraction cascades.
- `README.md` line 43 uses a belief named `graph-has-cycles` as an example premise, but that is a belief *about* cycles, not evidence that the RMS itself supports cyclic justifications.

So the safe reading is: **the depth helper is defensive against cycles, but no observed code defines the truth semantics for cyclic justifications.** The actual `reasons propagate` implementation, validation/insertion logic, and schema for justifications are missing from the observations.

## What truth should mean for non-well-founded cycles

If RMS allows cyclic justifications, truth cannot be computed by naive recursive evaluation: a cycle like `A` justified by `B` and `B` justified by `A` would recurse forever. The system needs an explicit fixed-point semantics. Reasonable choices are:

1. **Reject cyclic justifications**  
   Enforce well-founded support at insertion or propagation time. A cycle with no external support is invalid or forced OUT. This keeps depth as a simple well-founded height.

2. **Least fixed point / well-founded semantics**  
   Iterate truth propagation from premises. A node is IN only if it has a justification whose antecedents are IN and whose outlist nodes are OUT. A self-supporting cycle with no external support remains OUT. This matches the “retraction cascade” intuition in `reasons/derive.py`.

3. **Greatest fixed point / coinductive semantics**  
   Self-supporting cycles may be IN if they can be consistently assumed IN. This is less aligned with ordinary premise-based truth maintenance but can be valid for some non-well-founded domains.

4. **Stable-model or stratified semantics**  
   Outlist/negative dependencies make cycles non-monotonic. If outlist-gated conclusions participate in cycles, fixed-point semantics may need stratification or alternating fixed points to avoid ambiguous or oscillating truth values.

The key point: **the code must choose and document one of these.** The current observations show no such choice.

## What depth should mean for cyclic justifications

`_get_depth` in `reasons/derive.py` is not a full cyclic-depth algorithm. Its guard prevents stack overflow, but for a cycle the returned depth is finite and traversal-order-dependent. For example, a back-edge returns `0`, then ancestors get incremented, so cyclic nodes receive some arbitrary finite depth rather than a semantically defined rank.

If cycles are permitted, depth should be defined in one of these ways:

- **Reject cycles**, so depth remains a well-founded longest path from premises.
- **Condense strongly connected components (SCCs)** and compute depth on the resulting DAG. All nodes in the same SCC share the same depth; external support determines the SCC’s depth; a self-supporting SCC with no external support has depth 0 or is marked cyclic.
- **Mark cyclic nodes explicitly**, e.g. `depth = ∞` or `cyclic = true`, rather than silently assigning a finite depth.

As written, `_get_depth` is a defensive guard, not a definition of depth for non-well-founded cycles. If RMS intends to permit cycles, `_get_depth` should be replaced with an SCC-based or iterative fixed-point-aware computation. If RMS intends to forbid cycles, validation should reject them and the guard should become an error path.

## Missing information

To answer the question conclusively, the following are needed:

- The implementation behind `reasons propagate`.
- The data model/schema for justifications, especially how `antecedents`, `outlist`, and `supporting_justification` are stored.
- Any validation code that rejects or accepts cyclic justifications.
- Tests covering cyclic justifications, self-support, and outlist cycles.
- Documentation defining whether RMS uses well-founded, least-fixed-point, greatest-fixed-point, or stable-model semantics.

## Topics to Explore

- [general] `reasons propagate` — The actual truth-propagation algorithm is not present in the observations and is required to determine whether cycles are rejected, ignored, or fixed-point evaluated.
- [function] `reasons/derive.py:_get_depth` — The only observed cycle-handling code; its memo guard prevents recursion but does not define semantically correct depth for cycles.
- [file] `reasons/derive.py` — Contains the RMS description, ALL/ANY and outlist semantics, and the depth helper, but not the truth engine.
- [file] `CHANGELOG.md` — Line 46 records “Cycle guard in depth computation,” which is the strongest observed evidence that cycles are at least tolerated in depth logic.
- [general] `RMS cycle semantics tests` — The observed test search found no cycle/depth/truth matches, so test coverage for cyclic justifications is currently unverified.

## Beliefs

- `rms-depth-computation-has-cycle-guard` — `reasons/derive.py:_get_depth` memoizes an in-progress node as `0` to prevent infinite recursion on cycles.
- `rms-truth-propagation-not-observed` — The observed files contain no definition of `compute_truth` and no truth-propagation implementation.
- `rms-derive-prompt-defines-depth-0-premises` — The `reasons/derive.py` prompt defines base premises as depth-0 and derived conclusions as depth-1+.
- `rms-cycle-behavior-lacks-observed-tests` — The searched tests contain no matches for cycle, recursion, depth, or truth terms.
- `rms-depth-cycle-guard-produces-finite-but-traversal-dependent-depth` — The `_get_depth` cycle guard returns a finite value for a back-edge instead of raising an error or marking the node cyclic.
