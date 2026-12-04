---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Whether a documented/typed contract exists that `status == "linked"` is prospective, and whether `"dry_run": True` in a per-result dict is the authoritative signal callers must check before counting mutations.

## Answer

**No documented or typed contract was found** that either:

1. guarantees `status == "linked"` is prospective in dry-run mode, or
2. establishes `"dry_run": True` in a per-result dict as the universal authoritative signal for callers before counting mutations.

The observations show implementation behavior that *suggests* both ideas, but not an explicit contract.

## What the observations support

### `status == "linked"` can be prospective, but only implicitly

In `reasons/repair.py`:

- The internal function starting around line 301 receives `dry_run`.
- At line 344, the actual mutation/link work is guarded with `if not dry_run:`.
- At line 357, the function returns `"linked"` unconditionally:
  ```python
  return "linked", claim, matched_ids, match.get("rationale", "")
  ```
- Later, line 437 guards mutation-related work with:
  ```python
  if not dry_run and status == "linked":
  ```

So the implementation allows `status == "linked"` to be returned even when `dry_run` is true, meaning it can represent “would be linked” rather than “was actually linked.” However, this is an implementation detail. There is no docstring, typed `Literal`, or `TypedDict` found that declares this semantics.

Additionally:

- `find_prospective_references` returned **0 matches**, so “prospective” is not documented in the codebase.
- `find_typed_contracts` found dataclasses in `reasons/__init__.py` and `reasons/pubsub.py`, but nothing defining the shape of these repair/result dicts.
- `find_dry_run_docs` returned **0 matches**, so no documentation explicitly defines dry-run result semantics.

### `"dry_run": True` exists in one per-result dict, but is not shown to be authoritative globally

In `reasons/api.py` around lines 4221–4335:

- A function accepts `dry_run: bool = False` at line 4221.
- Line 4235 appears to document/type the returned result shape including `"dry_run": bool`.
- At line 4283, `if dry_run:` branches.
- Line 4290 sets `"dry_run": True,` in the returned dict.
- Line 4335 sets `"dry_run": False,` in the non-dry-run path.

That establishes that at least one API result includes a per-result `dry_run` field. But the observations do **not** show that callers are required or expected to check `result["dry_run"]` before counting mutations.

In fact, other observed code does not do that:

- `reasons/repair.py:437` uses the function-level `dry_run` parameter, not a per-result dict field:
  ```python
  if not dry_run and status == "linked":
  ```
- `reasons/api.py:5171` counts linked results by status alone:
  ```python
  "linked": sum(1 for r in results if r["status"] == "linked"),
  ```
  There is no check of `r["dry_run"]` in that observed line.

So `"dry_run": True` is present in at least one result shape, but the observations do not establish it as the authoritative signal callers must check before counting mutations.

## Bottom line

- **Contract for `status == "linked"` being prospective?** No explicit documented/typed contract found. The code behavior in `reasons/repair.py` implies it can be prospective, but that is not formally guaranteed.
- **Contract that `"dry_run": True` is the authoritative per-result signal for mutation counting?** No explicit contract found. The field exists in `reasons/api.py` around lines 4283–4335, but other observed code uses status alone or the function-level `dry_run` parameter.

A caller should not rely on these as documented/typed guarantees without inspecting the exact function and result shape being used.

## Topics to Explore

- [file] `reasons/repair.py` — Inspect the full function definitions around lines 301–357 and 430–437 to confirm exactly when `"linked"` is returned versus when mutation work is applied.
- [file] `reasons/api.py` — Inspect lines 4221–4335 and 5152–5171 to understand which result dicts include `"dry_run"` and how summaries count linked results.
- [general] `dry-run-result-contract` — Search tests and docs for any assertion that `result["dry_run"]` must gate mutation counting.
- [general] `linked-status-semantics` — Determine whether every repair path returns `"linked"` in dry-run mode or only this specific internal function.
- [file] `tests/test_research.py` — Review assertions around statuses and summary totals, especially lines 233 and 522–549.

## Beliefs

- `status-linked-returned-before-dry-run-guard` — `reasons/repair.py` returns `"linked"` at line 357 even when `dry_run` is true, because the mutation work is guarded at line 344.
- `mutation-work-requires-not-dry-run-and-linked-status` — `reasons/repair.py` line 437 guards mutation-related work with `if not dry_run and status == "linked":`.
- `per-result-dry-run-key-present-in-api-result` — `reasons/api.py` lines 4283–4335 include `"dry_run": True/False` in a returned result dict.
- `linked-summary-counts-status-without-dry-run-check` — `reasons/api.py` line 5171 counts `"linked"` using only `r["status"] == "linked"`, without checking `r["dry_run"]`.
- `no-typed-result-status-contract` — No observed `TypedDict`, `Literal`, or dataclass defines allowed `status` values or dry-run semantics for these result dicts.
