---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Explore whether depth should use max, min, or supporting-justification-only traversal in cyclic or multi-justification networks.

## What the code currently does

The only observed depth implementation is `reasons/derive.py:_get_depth` (lines 113–135). The provided `reasons/network.py` excerpt has no depth traversal; its propagation logic is separate.

`_get_depth` currently behaves like this:

- Premises / non-derived nodes return `0` (lines 119–121).
- If `supporting_justification` is a valid index, it traverses **only that justification** (lines 124–127).
- Otherwise it traverses **all justifications** (lines 128–129).
- Within the selected justifications, it recursively takes `max(antecedent_depth)` and adds `1` (lines 130–135).
- The cycle guard sets `memo[node_id] = 0` before recursion (line 122), so a back-edge returns `0`.

So the current implementation is not a clean “max” or “min” algorithm. It is:

> supporting-justification-only when available, otherwise max over all justifications, with a DFS cycle guard that silently truncates back-edges to zero.

That depth is surfaced as `Max depth: {max_depth}` in the derive prompt (`reasons/derive.py`, lines 100–102). There are no observed depth tests in `tests/test_backtracking.py`; the search results also report zero `depth` matches in core/tests, which conflicts with `_get_depth` and suggests the search was scoped narrowly or missed `reasons/derive.py`.

## Max vs. min vs. supporting-only

| Strategy | What it means | Good fit | Risk |
|---|---|---|---|
| `max` | Longest dependency chain | “max depth” statistics; `ALL` justifications where every antecedent is required | Overstates active support if non-supporting justifications are included; cycles need explicit handling |
| `min` | Shortest support chain | `ANY` alternatives where one support is enough; minimal explanation depth | Understates `ALL` antecedents; cycles can hide non-well-foundedness |
| supporting-only | Follow only the justification currently making the node `IN` | TMS semantics: “why is this belief currently supported?” | Depends on `supporting_justification` being correct and current; ignores robustness from multiple supports |

The main semantic issue is that `_get_depth` does not use the `ALL`/`ANY` distinction described in `DERIVE_PROMPT` (`reasons/derive.py`, lines 61–67). For an `ALL` justification, `max` over antecedents is correct: the deepest antecedent controls the chain. For multiple alternative `ANY` justifications, `max` across alternatives is not the same as “the belief survives if any support survives.” If the goal is shortest surviving support, `min` across alternative justifications is more appropriate. If `supporting_justification` is authoritative, then supporting-only is the most consistent with the TMS’s active-justification model.

## Cyclic networks

The current cycle guard is fragile for cyclic graphs. `memo[node_id] = 0` at line 122 conflates three ideas:

1. “not computed yet,”
2. “base premise depth,” and
3. “we hit a cycle.”

For a simple cycle where `A` is justified by `B` and `B` is justified by `A`, calling `_get_depth("a")` can produce depth `2` for `A` and `1` for `B`, while calling `_get_depth("b")` first can produce the reverse. That is order-dependent and is neither a true max nor a true min.

If cyclic justifications are allowed, depth needs an explicit policy:

- compute depth over strongly connected components and depth the condensation DAG, or
- treat cyclic/non-well-founded nodes as `None`/infinite depth, or
- exclude cyclic nodes from max-depth statistics, or
- track `in_progress` separately from memoized results and document that back-edges do not contribute depth.

Simply returning `0` for a back-edge is not a safe general-purpose depth semantics. The network module already uses a `visited` set for cycle-safe traversal in `_propagate_access_tags` (`reasons/network.py`, lines 217–233) and `trace_access_tags` (lines 235–250), but that is not reused by `_get_depth`.

## Multi-justification networks

The current fallback behavior is also ambiguous. If `supporting_justification` is set, `_get_depth` follows one justification. If it is absent or invalid, it maxes over every justification. That means depth can change depending on metadata quality rather than graph semantics. It also does not check whether the node is `IN` or `OUT`, so it can compute depths for inactive derivations.

A clearer contract would separate the metrics:

- **Active-support depth:** `1 + max(antecedent_depth)` within the current supporting justification.
- **Shortest possible support depth:** `1 + min(justification_depth)` across alternative justifications, with each `ALL` justification using `max` over its antecedents.
- **Worst-case chain depth:** `1 + max(justification_depth)` across all justifications, useful only as a statistic.

For the current prompt statistic, `max` is defensible if it is documented as “longest observed chain” and cycles are explicitly handled. For truth-maintenance reasoning, supporting-justification-only is the most semantically faithful. For `ANY` alternatives, `min` is the more meaningful aggregation if the question is “how shallowly can this belief be supported?”

## Bottom line

The current `_get_depth` is a supporting-only traversal **when the field exists**, otherwise a max-over-all-justifications traversal, with a cycle guard that can silently undercount or produce order-dependent results. It is not sufficient as a general depth semantics for cyclic or multi-justification networks. Before choosing max, min, or supporting-only globally, define the purpose of depth: active explanation, shortest support, or worst-case chain. Then handle cycles explicitly rather than returning `0` for a back-edge.

## Topics to Explore

- [function] `reasons/derive.py:_get_depth` — Current depth calculation; inspect all call sites and how `max_depth` is used in prompt construction.
- [general] `supporting-justification-lifecycle` — How `supporting_justification` is set, invalidated, and whether it is always current for `IN` nodes.
- [file] `reasons/network.py` — Verify whether network-level truth propagation or cycle handling should provide a canonical graph-depth helper.
- [file] `tests/test_backtracking.py` — Existing diamond/deep-chain tests cover multi-path acyclic graphs, but there are no observed cyclic or multi-justification depth tests.
- [general] `cycle-semantics` — Whether RMS permits cyclic justifications and what truth/depth should mean for non-well-founded cycles.

## Beliefs

- `depth-computed-only-in-derive` — `_get_depth` in `reasons/derive.py` is the only observed depth implementation; `reasons/network.py` has no depth traversal in the provided excerpt.
- `_get_depth-uses-supporting-justification-when-valid` — When `supporting_justification` indexes a valid justification, `_get_depth` traverses only that justification (`reasons/derive.py`, lines 124–127).
- `_get_depth-uses-max-over-antecedents` — Within selected justifications, `_get_depth` takes the maximum antecedent depth and adds one (`reasons/derive.py`, lines 130–135).
- `_get_depth-cycle-guard-can-truncate-depth` — The memo cycle guard returns `0` for in-progress nodes, making cyclic depth order-dependent and not a true max/min (`reasons/derive.py`, line 122).
- `depth-prompt-stat-uses-max-depth` — The derive prompt surfaces `{max_depth}` as a “Max depth” statistic (`reasons/derive.py`, lines 100–102), but no observed tests assert its behavior.
