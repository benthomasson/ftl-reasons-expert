---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: The disjunction-vs-conjunction hazard guarded by the LLM review at `reasons/api.py:4186-4188` and the CLI tip at `reasons/cli.py:36-38`

# The disjunction-vs-conjunction hazard

## What the hazard is

In this system a belief can be supported by a **supported-by list (SL)**. Semantically, the premises in that list default to **AND (conjunction)**: the conclusion is only `IN` if *every* premise is `IN`. A common authoring mistake is to list several premises as if they were **OR (disjunction)** alternatives — "supported by A, B, or C" — when the engine will actually require A *and* B *and* C.

The CLI tip at `reasons/cli.py:36-38` is the clearest evidence of this concern in the observations:

```python
def _warn_multi_premise(premise_count, any_mode):
    """Print a tip when an SL has 3+ premises and --any was not used."""
    if premise_count >= 3 and not any_mode:
        print(f"  Tip: This SL requires ALL {premise_count} premises to be IN. If any single")
        print(f"  premise is sufficient, use --any to create separate justifications.")
```

So the mitigation path is:

- Conjunctive by default → premises are ANDed.
- If the user meant OR, they must pass `--any`, which sets `any_mode=True`.
- `cmd_add` (`reasons/cli.py`) forwards `any_mode=getattr(args, "any", False)` into `api.add_node`, and later calls `_warn_multi_premise(result.get("premise_count", 0), getattr(args, "any", False))`.
- `cmd_add_justification` does the same `any_mode=getattr(args, "any", False)` hand-off to `api.add_justification`.
- The API layer exposes this as the `any_mode` parameter on both `add_node` and `add_justification`.

The tip fires only when **three or more** premises were declared *and* `--any` was omitted — a pragmatic heuristic that catches the most error-prone shape (many premises, all silently treated as conjuncts) while staying silent for the common 1–2 premise cases.

## The claimed LLM review at `reasons/api.py:4186-4188`

The observations **do not support this claim**.

Line offsets in the returned snippet (`start_line=4120`, `lines_returned=120`, so `4120–4239`) map lines 4186–4188 to:

```python
4186:            premises_data.append({
4187:                "id": pid,
4188:                "text": detail.get("text", ""),
```

That code is inside `report_belief`, in the loop over `trace_data["premises"]` that assembles `premises_data` for the evidence report. It is **not** an LLM review, and it does not guard any disjunction/conjunction decision.

Three corroborating signals from the observations:

- `grep_disjunction_in_reasons` → `total_count: 0`
- `grep_conjunction_in_reasons` → `total_count: 0`
- `grep_llm_review_mentions` on `LLM review|llm_review|review` → `total_count: 0`

So the described guard either (a) lives at different line numbers than stated, (b) uses different terminology than grep matched, or (c) was in a different revision of `api.py` than the one sampled. The narrative is plausible — the CLI tip proves the project cares about this exact hazard — but the specific `api.py:4186-4188` anchor cannot be reconstructed from these observations.

## What is actually known vs. inferred

| Claim | Status from observations |
|---|---|
| Multi-premise SLs default to conjunction | **Supported** by the CLI tip text at `reasons/cli.py:36-38` |
| `--any` switches to disjunctive/separate justifications | **Supported** by the tip text and `any_mode` plumbing in `cmd_add` / `cmd_add_justification` |
| Tip fires at ≥3 premises and only when `any_mode` is falsy | **Supported** by `_warn_multi_premise` |
| An LLM reviews the same hazard at `api.py:4186-4188` | **Not supported**; observed code at those lines is part of `report_belief` |
| `add_node` / `add_justification` accept `any_mode` | **Supported** by CLI call sites |

## What is missing

To complete the picture the reader would need:

- The actual body of `reasons/api.py` around the review call — e.g. the definition of `_report_gated` (referenced at `api.py:4149-4152`), which takes `model=model, timeout=timeout` and is the only LLM-looking call in the returned window.
- The grep patterns actually used (the observations only show the *pattern* field; the searches were scoped to `reasons` and matched nothing, which may mean the code spells it `AND`/`OR`/`any`).
- The implementation of `api.add_node` / `api.add_justification` to confirm how `any_mode` changes justification creation.

## Topics to Explore

- [file] `reasons/api.py` — The full file, especially the true location of any LLM-based review; line 4186-4188 as sampled is `premises_data.append` inside `report_belief`, not a guard.
- [function] `reasons/api.py:add_node` — Confirm how the `any_mode` flag from `--any` translates the SL into one conjunctive justification vs. multiple disjunctive justifications.
- [function] `reasons/api.py:_report_gated` — Called at `api.py:4149-4152` with `model`/`timeout`; the only review-looking call in the observed window.
- [general] `any-mode-semantics` — Truth-value propagation difference between ANDed premises and the OR-style "separate justifications" mode.
- [file] `reasons/cli.py` — Search for every caller of `_warn_multi_premise` to see which commands share the hazard warning.

## Beliefs

- `cli-tip-threshold-is-three` — `_warn_multi_premise` prints the conjunction warning only when `premise_count >= 3` and `any_mode` is falsy.
- `any-flag-maps-to-any-mode` — Both `cmd_add` and `cmd_add_justification` pass `any_mode=getattr(args, "any", False)` into the corresponding `api` function.
- `api-4186-4188-is-report-belief` — Lines 4186-4188 in the observed `api.py` are the `premises_data.append({...})` call inside `report_belief`, not an LLM review.
- `reasons-has-no-literal-review-terms` — Greps for `disjunction`, `conjunction`, and `LLM review|llm_review|review` in `reasons` returned zero matches.
- `premises-data-requires-show-node` — `report_belief` builds each `premises_data` entry (lines 4186-4191) from a `show_node(pid)` call over `trace_data["premises"]`.
