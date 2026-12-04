---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: How other TMS implementations structure explanations (`support-list` vs `support-graph`) and whether a single-valid-justification IN report loses information.

## Explanation

### What the observed code actually shows

The observed repo is a Doyle-style TMS. Its core data model is already graph-like:

- A node can have **multiple justifications** (`reasons/review.py:54-55`).
- A belief is IN if **any** justification is sound:
  - `reasons/review.py:54`: “A belief may have multiple justifications (alternative support paths).”
  - `reasons/review.py:55`: “It is valid if ANY justification is sound. Evaluate each independently.”
- `supporting_justification` is stored as an index into the node’s `justifications` list:
  - `reasons/__init__.py:37`: `supporting_justification: int | None = None  # index into justifications list`
- The network designates a support when needed:
  - `reasons/network.py:964`: “(last-added) valid justification as the designated support.”
  - `reasons/network.py:970`: checks `_justification_valid(node.justifications[i])`
- The API can expand one SL rule into multiple OR-style justifications:
  - `reasons/api.py:306` and `reasons/api.py:426`: `any_mode` expands SL into one justification per antecedent.

So the underlying TMS model supports a **support graph**: multiple justification hyperedges per node, each with antecedents and outlist conditions.

### “support-list” vs “support-graph” in this codebase

The only direct hit for this terminology is:

- `reasons/derive.py:33`: derived conclusions are “Justified by antecedents via SL (support-list) rules”

That is a narrow usage: an SL justification is a **support list** — the antecedents that must be IN, plus outlist nodes that must be OUT. The repo does not contain a separate `support-graph` renderer or documented terminology:

- `search_support_explanation_terms_docs` returned `total_count: 0`
- No code match for `support-graph` was observed.

So from the observations, the codebase’s **internal model is graph-like**, but the explanation/report surface is closer to a **single support-list trace** than a full support-graph presentation.

### How `report_belief` structures the explanation

`report_belief` is defined at:

- `reasons/report_belief.py:179`: `def report_belief(node_id, node_detail, explain_steps, premises_data, ...)`

Its structured renderer is `_build_structured_report`, and it emits sections like:

- `## Belief`
- `## Justification Chain`
- `## Root Premises (N)`

The “Justification Chain” is rendered as a linear list of explain steps. Each step can show:

- node ID
- truth value
- reason
- antecedents
- label
- outlist

But it does **not** appear to show:

- the node’s full `justifications` list
- how many justifications the node has
- which `supporting_justification` index was selected
- alternative valid justification chains
- invalid or defeated justifications
- the hypergraph structure of all justifications and shared subgraphs

That is important because the underlying network can represent alternative support paths, but `report_belief` appears to render one selected chain.

### Does a single-valid-justification IN report lose information?

**Yes, if “single-valid-justification report” means the report shows only one chosen valid justification even though the node may have multiple valid justifications.**

Reasons:

1. **The TMS semantics are OR across justifications.**
   - A node is IN if any justification is valid (`reasons/review.py:54-55`).
   - If a node has two valid justifications, a report showing only one is not false, but it is incomplete about *why the node is robustly supported*.

2. **The implementation explicitly tracks a designated support index.**
   - `supporting_justification` is an integer index (`reasons/__init__.py:37`).
   - `reasons/network.py:964` says the system uses the last-added valid justification as the designated support.
   - Code such as `reasons/build_wiki.py:110`, `reasons/build_wiki.py:201`, `reasons/derive.py:127`, `reasons/export_card.py:18`, and `reasons/network.py:854` all check or use that selected support index.

3. **`report_belief` renders a chain, not all justifications.**
   - The report’s main explanatory section is literally `## Justification Chain`.
   - Tests such as `tests/test_report_belief.py::TestBuildStructuredReport::test_basic_report` verify a single chain of explain steps and root premises.
   - I did not observe a test for “node has multiple valid justifications; report displays all of them.”

So the information loss depends on what is meant:

- If the node truly has only one valid justification, the report may not lose **valid support alternatives**.
- If the node has multiple valid justifications and the report shows one, it loses:
  - alternative support paths
  - the fact that support is redundant/robust
  - the selected `supporting_justification` index
  - possibly invalid/defeated justifications and their outlists, which matter for understanding non-monotonic defeat and future changes.

### Important caveat

The observations do **not** contain other TMS implementations, external documentation, or a `support-graph` implementation. So we cannot conclude from these observations how “other TMS implementations” structure explanations beyond the local hint that this repo calls an SL justification a “support-list.” To compare with other TMS implementations, we would need external source/docs or additional repository files.

## Topics to Explore

- [file] `reasons/report_belief.py` — Shows exactly how the report flattens explanations into a single “Justification Chain” and root-premise list.
- [function] `reasons/report_belief.py:report_belief` — Main entry point for belief reports; check whether callers pass all justifications or only one explain chain.
- [file] `reasons/__init__.py` — Contains the `supporting_justification` index and Node/Justification model that a support-graph renderer would need.
- [file] `reasons/review.py` — Documents multiple-justification semantics: IN if any justification is sound.
- [general] `support-graph-explanations` — Explore adding a renderer that shows all justifications as alternative hyperedges rather than one selected chain.

## Beliefs

- `multiple-justifications-semantics` — A belief is IN if any one of its justifications is valid, as stated in `reasons/review.py:54-55`.
- `supporting-justification-is-index` — `supporting_justification` is an integer index into the node’s `justifications` list (`reasons/__init__.py:37`).
- `network-designates-last-valid-support` — The network code selects the last-added valid justification as the designated support (`reasons/network.py:964`).
- `report-belief-renders-single-chain` — `report_belief` renders a single “Justification Chain” section and does not enumerate all node justifications.
- `any-mode-expands-sl-to-or` — `any_mode` expands an SL rule into one justification per antecedent, creating OR-style support alternatives (`reasons/api.py:306`).
