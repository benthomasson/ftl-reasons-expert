---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Understand how review logic flags ALL/ANY misclassification without adding a special persisted justification type.

## How the ALL/ANY review flags misclassification without a new persisted type

The ALL/ANY audit is a **read-only diagnostic pass** in `reasons/review_justifications.py`. It does not invent a new justification type such as `"ANY"` or persist a `justification_type` field. Instead, it leans on the existing TMS representation:

- An `SL` justification means the node is IN only when **all** antecedents are IN and all outlist nodes are OUT (`reasons/__init__.py:11-12`).
- A node is IN if **any** of its justifications is valid (`reasons/__init__.py:30`).
- Therefore, “ANY” support is represented structurally as **multiple separate SL justifications**, each with its own antecedent set. The `--any` path in tests shows this clearly: `any_mode=True` expands `sl="a,b,c"` into three separate one-antecedent justifications (`tests/test_any_mode.py`, `TestAnyModeAdd`).

So the review logic flags a likely ALL/ANY misclassification by finding nodes whose current structure is suspicious: an IN node with an SL justification that has multiple antecedents. Such a justification is interpreted by the engine as conjunctive “ALL”, but the underlying claim might actually be disjunctive “ANY” or mixed support.

### 1. It selects suspicious multi-antecedent SL justifications

`review_justifications(...)` in `reasons/review_justifications.py:111-183` builds the candidate set:

- If no explicit `belief_ids` are given, it scans all nodes.
- It keeps only nodes with `truth_value == "IN"`.
- It keeps only nodes where `_has_multi_antecedent_sl(node, min_antecedents)` is true.
- `_has_multi_antecedent_sl` checks for any justification with `type == "SL"` and at least `min_antecedents` antecedents (`reasons/review_justifications.py:186-191`).

This is the key detection heuristic: a multi-antecedent SL is always treated as conjunctive by the TMS, so it is exactly the place where a semantically disjunctive or mixed support pattern could be misclassified.

### 2. It formats the existing justifications for an LLM audit

For each batch, `_process_batch` (`reasons/review_justifications.py:98-108`) reuses `format_belief_for_review` from `reasons/review.py`. That formatter includes:

- the node id and claim text,
- every justification,
- antecedent ids and texts,
- outlist ids and texts,
- optional label.

No new persistent structure is needed because the review prompt only needs the existing graph data.

### 3. The LLM classifies the support pattern as ALL, ANY, or MIXED

The prompt at `reasons/review_justifications.py:16-64` explicitly explains:

- `ALL`: every antecedent is required together.
- `ANY`: each antecedent independently supports the conclusion.
- `MIXED`: some antecedents form a required core, others are independent support.

The LLM returns transient JSON objects like:

```json
{
  "id": "belief-id",
  "classification": "ALL",
  "required_antecedents": ["id1", "id2"],
  "independent_antecedents": [],
  "comment": "brief explanation"
}
```

`parse_justification_review` (`reasons/review_justifications.py:67-95`) parses that response defensively:

- It finds the JSON array even if prose surrounds it.
- It skips items without an `id`.
- It normalizes `classification` to uppercase.
- It defaults missing or invalid classification to `"ALL"`.
- It sanitizes antecedent lists to `[]` when absent.

### 4. The result is a report, not a persisted justification type

The module docstring says it “Reports candidates for conversion but does not modify the database” (`reasons/review_justifications.py:1-6`). The tests confirm this explicitly:

- `tests/test_review_justifications.py`, `TestApiReviewJustifications.test_does_not_modify_db`, calls `api.review_justifications(...)`, then checks the node still has exactly the original justification count and antecedent count.
- The API returns summary counts such as `reviewed`, `convert_any`, `keep_all`, and `convert_mixed`, as shown in `TestApiReviewJustifications.test_returns_summary`.

There is also no persisted `justification_type` field in the observations: the grep for `justification_type|justification type|persisted justification|special.*type` returned zero matches.

### Bottom line

The review logic flags ALL/ANY misclassification by:

1. Finding existing multi-antecedent `SL` justifications on IN nodes.
2. Asking an LLM whether the semantic support is really ALL, ANY, or MIXED.
3. Returning a transient report with conversion candidates.

It does **not** add a new persisted justification type. “ANY” remains encoded as multiple independent SL justifications, and the audit merely tells you when the current single multi-antecedent SL looks semantically wrong for the claim.

## Topics to Explore

- [file] `reasons/review_justifications.py` — Contains the ALL/ANY audit prompt, parser, filtering, and batch orchestration.
- [file] `reasons/__init__.py` — Defines the core TMS semantics: SL is conjunctive, and a node is IN if any justification is valid.
- [function] `reasons/review_justifications.py:_has_multi_antecedent_sl` — The filter that selects suspicious multi-antecedent SL justifications.
- [file] `tests/test_any_mode.py` — Shows how ANY support is actually persisted as multiple one-antecedent SL justifications.
- [general] `review-justifications-api` — The API wrapper’s summary contract (`reviewed`, `convert_any`, `keep_all`, `convert_mixed`) is tested but the wrapper implementation is not shown in the observations.

## Beliefs

- `review-justifications-does-not-persist-classification` — `review_justifications` returns transient result dicts and does not modify the database.
- `any-mode-is-encoded-as-multiple-sl-justifications` — ANY semantics are represented by separate SL justifications with one antecedent each, not by a distinct persisted justification type.
- `multi-antecedent-sl-is-treated-as-all` — TMS semantics treat an SL justification with multiple antecedents as conjunctive, requiring all antecedents IN.
- `review-justifications-filters-to-in-nodes-with-multi-antecedent-sl` — The audit only scans IN nodes having at least one SL justification with at least `min_antecedents` antecedents.
- `parser-defaults-missing-classification-to-all` — `parse_justification_review` normalizes missing or non-string classification to `ALL`.
