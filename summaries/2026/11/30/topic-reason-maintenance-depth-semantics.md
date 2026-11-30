---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Explore how depth is defined and used in the broader RMS, especially why `outlist` dependencies are excluded from `_get_depth`.

## How depth is defined in RMS

In this RMS, “depth” is a **positive-support distance** from base premises through SL justifications:

- Base premises with no justifications are depth `0` (`reasons/derive.py:32-33`).
- A derived conclusion is one level deeper than the deepest positive antecedent that supports it (`reasons/derive.py:44-45`).
- `_get_depth` is defined at `reasons/derive.py:114` with the docstring “Compute the depth of a node in the reasoning chain.”
- The visible recursive call at `reasons/derive.py:134` walks `antecedents`:
  ```python
  max_d = max(max_d, _get_depth(a, nodes, derived, memo))
  ```
  This indicates depth is computed as `max(antecedent depths) + 1` for justified nodes, with memoization passed through `memo`.
- The depth test confirms the intended chain semantics: `a` is depth `0`, `c` is depth `1`, and `d` is depth `2` (`tests/test_derive.py:109-120`).

The full body of `_get_depth` is not included in the observations, so exact handling of multiple justifications, missing nodes, and cycles cannot be fully confirmed without reading `reasons/derive.py:114-136`. However, the recursive call and tests make the intended definition clear: depth follows positive antecedent support chains.

## Where depth is used

Depth is used across derivation, prompt generation, and API filtering:

- `reasons/derive.py:356` sorts derived beliefs by descending depth when rendering them.
- `reasons/derive.py:360` and `reasons/derive.py:367` label rendered belief sections as `depth-{depth}`.
- `reasons/derive.py:470` computes the maximum depth over all derived beliefs before filtering.
- `reasons/derive.py:488-491` applies `min_depth` and `max_depth_filter` using `_get_depth`.
- `reasons/derive.py:500` recomputes `max_depth` over the filtered derived set.
- `reasons/api.py:4513` imports `_get_depth`, and `reasons/api.py:4551` uses it in API-level filtering by `min_depth`.

So depth is not just metadata: it affects ordering, prompt content, filtering, and reported derivation statistics.

## Why `outlist` dependencies are excluded from `_get_depth`

An `outlist` is a **negative condition**, not a positive antecedent. In Doyle-style SL justifications, a node holds if its antecedents are IN and its outlist nodes are OUT. The outlist tests show this directly:

- `tests/test_outlist.py:TestOutlistBasic.test_outlist_valid_when_out` — X holds unless Y; Y is OUT, so X is IN.
- `tests/test_outlist.py:TestOutlistBasic.test_outlist_invalid_when_in` — Y is IN, so X is OUT.
- `tests/test_outlist.py:TestOutlistCascading.test_assert_outlist_node_retracts_dependent` — asserting the outlist node retracts the dependent.

Therefore, an outlist node is a **defeater/gate**, not a source of support. Including it in `_get_depth` would make the depth of a belief depend on the depth of its counter-evidence. For example, “X unless Y” would become deeper if Y were derived through a long chain, even though Y does not support X; Y actually blocks X when Y is IN.

That would conflate two different notions:

- **support depth**: how far a conclusion is from its positive premises;
- **defeat condition**: what must be absent for a default/justification to hold.

It would also distort downstream behavior: sorting at `reasons/derive.py:356`, prompt depth labels at `reasons/derive.py:367`, and min/max depth filters at `reasons/derive.py:488-491` and `reasons/api.py:4551`. A shallow default could appear deep merely because its counter-evidence is deep.

The code still treats outlist as relevant elsewhere. For example, `reasons/derive.py:476` adds outlist nodes into `referenced` for dependency/reference analysis, and `reasons/derive.py:364-371` renders outlist as a separate “Unless” line. The exclusion is specific to `_get_depth`: outlist is a dependency for truth maintenance and rendering, but not part of the positive derivation chain that depth measures.

## Topics to Explore

- [file] `reasons/derive.py` — Read the full `_get_depth` implementation and surrounding filtering/prompt-generation code.
- [function] `reasons/derive.py:_get_depth` — Verify memoization, multiple-justification handling, and behavior for missing or cyclic nodes.
- [file] `reasons/api.py` — Inspect the API query path that imports `_get_depth` and applies `min_depth` at line 4551.
- [file] `tests/test_derive.py` — Review the depth expectations for premise and derived chains.
- [file] `tests/test_outlist.py` — Understand outlist defeater semantics and why outlist nodes are not positive antecedents.

## Beliefs

- `depth-zero-is-a-premise` — A node with no justifications is treated as depth `0`, as shown by `tests/test_derive.py:118`.
- `depth-increments-along-positive-antecedents` — Derived nodes are one level deeper than their deepest positive antecedent, as shown by `c == 1` and `d == 2` in `tests/test_derive.py:119-120`.
- `outlist-is-a-negative-condition` — A justification is valid only when all outlist nodes are OUT, as tested in `tests/test_outlist.py:TestOutlistBasic`.
- `get-depth-excludes-outlist` — The visible recursion in `_get_depth` at `reasons/derive.py:134` walks only `antecedents`, not `outlist`.
- `depth-filters-ordering` — Depth is used for sorting, prompt labels, and min/max filtering in `reasons/derive.py:356-367`, `reasons/derive.py:488-491`, and `reasons/api.py:4551`.
