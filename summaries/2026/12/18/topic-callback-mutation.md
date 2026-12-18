---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Check whether `on_batch`/`on_result` callbacks mutate the list passed at `propose_update.py:327`, `review.py:267`, `review_justifications.py:168/179`, and `repair_premises.py:165/173`.

At the cited call sites, the functions pass the live accumulator list directly:

| File / line | Callback | List state | Defensive copy? |
|---|---|---|---|
| `reasons/propose_update.py:327` | `on_batch(all_results)` | after `all_results.extend(results)` | No |
| `reasons/review.py:267` | `on_batch(all_results)` | after `all_results.extend(results)` | No |
| `reasons/review_justifications.py:168` | `on_batch(all_results)` | parallel branch, after `extend` | No |
| `reasons/review_justifications.py:179` | `on_batch(all_results)` | sequential branch, after `extend` | No |
| `reasons/repair_premises.py:165` | `on_result(all_results)` | parallel branch, after `append` | No |
| `reasons/repair_premises.py:173` | `on_result(all_results)` | sequential branch, after `append` | No |

So the call expression itself does not mutate the list. However, because Python passes the same list object, a callback *can* mutate it. If a callback calls methods such as `append`, `extend`, `clear`, `pop`, `remove`, `sort`, or assigns into it with `all_results[i] = ...`, those changes are visible to the calling function and to later callback invocations.

A callback that only rebinds its parameter, e.g. `all_results = []`, would not affect the caller’s list. A callback that mutates the passed object would.

The observations do **not** include the actual callback implementations. `reasons/api.py` appears to accept and forward `on_batch` around lines `4885`, `4965`, `4998`, `5029`, `5053`, and `5129`, but the callback bodies supplied by higher-level callers are not shown. Therefore, from the provided information, the correct conclusion is:

> The code exposes the live `all_results` list to the callbacks and does not protect against mutation, but the observations are insufficient to determine whether the actual callbacks mutate it.

If isolation is required, the call sites would need to pass a copy, e.g. `on_batch(list(all_results))`. A shallow copy protects only the list structure, not nested result dicts; a deep copy would be needed for full isolation.

## Topics to Explore

- [function] `reasons/review_justifications.py:review_justifications` — Contains both parallel and sequential `on_batch` invocations; confirm the intended callback contract.
- [function] `reasons/repair_premises.py:repair_premises` — Contains both parallel and sequential `on_result` invocations; check whether callers rely on incremental or final results.
- [file] `reasons/api.py` — Inspect the wrappers around lines `4885`–`5129` to see which callbacks are accepted and forwarded to these functions.
- [general] `callback-mutation-test-coverage` — Search tests for assertions about callback list identity, mutation, or incremental visibility.
- [general] `defensive-copy-policy` — Decide whether these callbacks should receive the live accumulator, a shallow copy, or a deep copy.

## Beliefs

- `all-results-passed-by-reference` — The cited call sites pass `all_results` directly without `copy()`, slicing, or other defensive copying.
- `callback-mutation-can-affect-return-value` — If a callback mutates the passed list, later callback calls and the function’s final return value see those mutations.
- `callback-implementations-are-not-in-observations` — The supplied observations show callback forwarding in `reasons/api.py` but do not show the actual callback bodies.
- `review-justifications-uses-same-callback-pattern-in-both-branches` — Both parallel and sequential branches in `review_justifications.py` pass the same `all_results` accumulator to `on_batch`.
- `repair-premises-uses-same-callback-pattern-in-both-branches` — Both parallel and sequential branches in `repair_premises.py` pass the same `all_results` accumulator to `on_result`.
