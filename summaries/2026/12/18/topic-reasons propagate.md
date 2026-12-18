---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: The actual truth-propagation algorithm is not present in the observations and is required to determine whether cycles are rejected, ignored, or fixed-point evaluated.

Short answer: the observations do **not** contain the actual truth-propagation algorithm, so they cannot determine whether cycles are rejected, ignored, or evaluated to a fixed point. The snippets contain several adjacent hints, but they belong to different concerns: depth calculation, Merkle hashing, import ordering, and docstring/comment-level descriptions of fixpoint recomputation.

## What the observations do show

- `reasons/derive.py:123` and `reasons/api.py:3820` contain `memo[...] = 0  # cycle guard`. These guards are in recursive depth-computation helpers, not in the network truth-status propagation algorithm. They prevent infinite recursion while estimating derivation depth, but they do not define what happens to a cyclic justification graph when computing IN/OUT status.
- `reasons/network.py:907` says: `Iterates to a fixpoint so cascading changes propagate regardless of`. This is strong evidence that some network operation is intended to iterate to a fixed point, but the function body and cycle-handling semantics are not included in the observations.
- `reasons/pg.py:1593` has the docstring `"""Recompute truth values for all derived nodes to a fixpoint."""` This again suggests fixed-point recomputation exists in the persistence layer or network recomputation path, but the implementation is absent.
- `reasons/import_beliefs.py:201` mentions `# Iterative topological sort (handles missing deps gracefully)`. A topological sort is often used to process dependencies before dependents, but this observation does not say whether cycles are rejected, ignored, or solved iteratively.
- `tests/test_merkle.py:193-200` defines `test_cycle_safety` and artificially creates an antecedent cycle. However, that test is explicitly about Merkle hashing not infinite-looping on a hypothetical cycle. It is not a truth-propagation test.
- `reasons/__init__.py:30-31` states the intended RMS semantics: a node is IN if any justification is valid, and a premise is IN by default. The derive prompt also describes SL justifications and outlist-gated conclusions. But these are high-level semantics, not the propagation algorithm.

## Why this is insufficient

To classify cycle handling, we need the actual code that computes node status after justifications are added, removed, or retracted. The observations do not show:

1. The implementation of the network propagation/recompute operation near `reasons/network.py:907`.
2. The implementation of the truth-value recomputation referenced by `reasons/pg.py:1593`.
3. Whether `add_node`, `add_justification`, or related APIs validate and reject edges that would create cycles.
4. How the algorithm traverses justifications: DFS, worklist, topological order, iterative fixpoint, etc.
5. What happens when a cycle is encountered: skip back-edge, mark node OUT, raise an error, or iterate until stable.
6. Any test that asserts truth-status behavior on a cyclic justification graph, as opposed to Merkle-hash safety.

The presence of cycle guards in depth calculation (`derive.py:123`, `api.py:3820`) does not imply the truth-propagation algorithm rejects cycles. It only implies depth calculation avoids infinite recursion. Similarly, the Merkle cycle test at `tests/test_merkle.py:193` proves only that Merkle hashing terminates on a cyclic antecedent structure.

The comment at `reasons/network.py:907` and docstring at `reasons/pg.py:1593` make fixed-point evaluation plausible, but “plausible” is not “determined.” The actual propagation function must be inspected to know whether cycles are supported by the fixed-point iteration or bypassed/ignored/rejected before truth propagation begins.

## Topics to Explore

- [file] `reasons/network.py` — Inspect around line 907 and locate the actual propagation/recompute method that iterates to a fixpoint and handles cascading IN/OUT changes.
- [file] `reasons/pg.py` — Inspect the implementation behind the docstring at line 1593 that recomputes all derived truth values to a fixpoint.
- [file] `tests/test_merkle.py` — Confirm that the cycle-safety test at lines 193-200 covers Merkle hashing termination, not network truth-status semantics.
- [general] `cycle-detection-branch` — Review the branch `issue-204-explain-cycle-detection` referenced in `.git/packed-refs:67` for intended cycle-detection behavior.
- [file] `reasons/__init__.py` — Confirm the intended IN/OUT and ANY-justification semantics that the missing propagation algorithm must implement.

## Beliefs

- `cycle-guards-do-not-implement-truth-propagation` — The `memo[...] = 0  # cycle guard` lines in `reasons/derive.py:123` and `reasons/api.py:3820` protect depth computation, not IN/OUT truth-status propagation.
- `network-fixpoint-comment-indicates-fixpoint-recomputation` — `reasons/network.py:907` states that an operation iterates to a fixpoint so cascading changes propagate, but the function body is not included in the observations.
- `pg-recompute-truth-values-to-fixpoint` — `reasons/pg.py:1593` contains a docstring for recomputing truth values for all derived nodes to a fixpoint.
- `merkle-cycle-test-does-not-test-truth-propagation` — `tests/test_merkle.py:193-200` verifies Merkle hashing does not infinite-loop on an antecedent cycle, not how cycle status affects truth propagation.
- `truth-propagation-algorithm-absent-from-observations` — The supplied observations do not include the actual network propagation/recompute implementation, so cycle handling cannot be classified as rejected, ignored, or fixed-point evaluated.
