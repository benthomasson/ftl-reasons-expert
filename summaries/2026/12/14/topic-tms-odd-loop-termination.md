---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Doyle’s original TMS does not guarantee a well-founded fixpoint for odd loops; deciding between stabilization, oscillation detection, and silent truncation is a design choice worth documenting

# Why "odd loops" are a design choice in this Doyle-based TMS

## The theoretical backdrop

Doyle's 1979 TMS represents each belief as a node with one or more *justifications*. A justification has antecedents (must be `IN`) and an *outlist* (must be `OUT`). A node is `IN` if **any** justification is valid, and it goes `OUT` when none is. That's the whole truth rule — see `reasons/__init__.py:30-31`:

> "A node is IN if ANY of its justifications is valid."
> "A premise has no justifications and is IN by default."

Now consider an **odd loop** — a cycle of justifications with an odd number of outlist (`unless`) edges, e.g.:

```
A unless B      (A is IN iff B is OUT)
B unless A      (B is IN iff A is OUT)
```

Each iteration flips both. Doyle's original propagation algorithm is not guaranteed to reach a fixed point on these graphs; it can cycle forever. The algorithm also isn't guaranteed to have a well-founded labeling to find. Practical TMS implementations therefore make a *design decision* about what to do: (a) run to a stabilization point (or a bounded number of iterations), (b) detect oscillation and mark all nodes in the loop `OUT` (defeasible/unknown), or (c) silently stop and accept whatever partial labeling exists at the iteration cap.

## What this codebase actually does

The observations show that the codebase identifies itself as Doyle-derived but does **not** expose any of these three loop-handling strategies in the searched surface:

- `reasons/__init__.py:1` — `"""Reason Maintenance System — data model based on Doyle (1979)."""`
- `reasons/__init__.py:16-17` — justifications are described ("If Y comes IN, the justification becomes invalid and X may go OUT …"), but nothing about odd-loop semantics.
- `search_loop_cycle_logic` (`pattern: loop|cycle|iterate|iteration|recursive|recursion`) returns **0 matches** across the files that were searched.
- `locate_fixpoint_symbols` (`pattern: def .*fix|def .*stabil|def .*derive|def .*loop`) finds no stabilization or fixpoint-solver function. The closest matches are `_fixup_dependents` in `reasons/import_agent.py:31` (about repointing antecedents to an imported agent's `:active` node) and the `derive_*` prompt builders — neither touches truth-value propagation.
- Every match for `truncat` in `search_odd_loop_terms` is about a *different* truncation: `reasons/compact.py:21` and `reasons/api.py:3036` truncate *node text* to 80 chars for display; `reasons/verify.py:70` truncates file content to `MAX_SOURCE_CHARS`; `reasons/check_stale.py:313` and `reasons/pg.py:910` truncate *hashes*; `reasons/derive.py:193` "truncates" the belief list to a budget by alphabetical or sampled selection. None of these is loop truncation.

So on the evidence we have, **none** of the three canonical odd-loop strategies is visibly implemented.

## The one cycle guard that *is* visible — and why it matters

The only cycle guard in the observations is inside `_get_depth` in `reasons/derive.py:114-138`:

```python
def _get_depth(node_id, nodes, derived, memo=None):
    ...
    if node_id not in derived:
        memo[node_id] = 0
        return 0
    memo[node_id] = 0  # cycle guard
    ...
    for j in justifications:
        for a in j.get("antecedents", []):
            max_d = max(max_d, _get_depth(a, nodes, derived, memo))
```

This *is* a form of silent truncation: if a node's antecedent chain revisits it, the recursion short-circuits at `memo[node_id] = 0`. But the consequence is only that `derive.py`'s prompt-filtering stats (the `min_depth` / `max_depth_filter` slicing the tests exercise in `tests/test_derive.py`) get an order-dependent, direction-biased depth. It does **not** resolve the IN/OUT status of a node in a loop.

That makes it a useful but *misleading* precedent: it uses the same "silent truncation" vocabulary the claim warns about, but it is at the *analytics/prompt-building* layer, not the *truth-maintenance* layer.

## What the test surface shows

`tests/test_dialectical.py` exercises `challenge` and `defend` chains of *bounded, finite depth*:

- `TestDialecticalChain.test_challenge_defense` — challenge → defend → challenge defense → A back to OUT.
- `test_three_level_chain` — same shape, one level deeper.

Every one of these is acyclic. There is no test constructing "A challenges B while B challenges A's defense" or any shape that would make the truth labeling oscillate. So the *tested contract* is silent on odd loops; if the propagation engine does something well-defined, the tests wouldn't catch a regression.

## Framing the documentation gap

The claim in the prompt is best read as a *recommendation* the code has not yet acted on:

1. **Stabilization** (iterate until no change, with a cap) — no evidence.
2. **Oscillation detection** (flip a bit per iteration, and if the same loop pattern recurs, mark all loop members `OUT`) — no evidence.
3. **Silent truncation** (bail out of the fixpoint loop on iteration N and keep whatever labeling you have) — no evidence; the only something-that-looks-like-truncation (`_get_depth`'s memo guard) is at a different layer.

Because none of the three appears in the observed files, the code is currently relying on whichever strategy lives inside the propagation code that `reasons/network.py` and `reasons/storage.py` (referenced by `tests/test_dialectical.py`) use. That code is **not among the observations**, so the actual design decision is not yet visible from what we have. The most useful next step is to read `reasons/network.py` and find where truth values propagate after `retract`, `challenge`, or `add_node` and see what happens on a constructed odd loop.

## Topics to Explore

- [file] `reasons/network.py` — Contains the `retract`, `challenge`, `defend`, and `add_node` truth-value propagation logic referenced by `tests/test_dialectical.py`; will reveal whether odd loops are stabilized, detected, or silently truncated.
- [function] `reasons/derive.py:_get_depth` — The only visible memo-based cycle guard; worth confirming it only affects prompt-budget depth labels and not the underlying IN/OUT truth assignment.
- [general] `odd-loop-propagation-policy` — Add a targeted test (A unless B; B unless A) and observe termination behavior; the current test suite only exercises finite dialectical chains.
- [file] `tests/test_dialectical.py` — Read alongside `reasons/network.py` to see which loop shapes the code is contractually expected to handle.
- [general] `doyle-citation-docs` — Reconcile the `reasons/__init__.py` docstring's Doyle (1979) framing with the absence of an explicit loop-handling policy; this is where the design decision should eventually be documented.

## Beliefs

- `odd-loop-search-returns-zero-matches` — The pattern `loop|cycle|iterate|iteration|recursive|recursion` produced 0 matches in the searched codebase, and no `def .*stabil|def .*fix` propagation function appears in the symbol search.
- `doyle-citation-has-no-loop-caveat` — `reasons/__init__.py:1` cites Doyle (1979) and `:30-31` states the ANY-justification rule, but the docstring does not describe how odd loops are handled.
- `derive-depth-cycle-guard-is-memo-truncation` — `reasons/derive.py:114`'s `_get_depth` sets `memo[node_id] = 0` before recursing, silently truncating depth on cycles rather than resolving truth values.
- `truncate-flag-affects-text-not-loops` — Every `truncat*` match in `search_odd_loop_terms` (`compact.py:21`, `verify.py:70`, `check_stale.py:313`, `pg.py:910`) truncates display text or hashes, not fixpoint iteration.
- `dialectical-tests-are-acyclic` — `tests/test_dialectical.py` builds challenge/defend chains of bounded depth (e.g. `TestDialecticalChain.test_three_level_chain`) and never exercises an odd-loop shape.
