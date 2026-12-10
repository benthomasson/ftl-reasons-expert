---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Search tests and external callers for callbacks that mutate or retain the `all_results` reference.

## Summary

The gathered search shows that `all_results` is a production-code local list passed directly to callbacks in several modules. There are **no observed tests that reference the literal identifier `all_results`** (`all_results_in_tests.total_count == 0`). That does **not** prove tests do not mutate or retain the list, because a callback can receive it under a different parameter name such as `results` or `batch`.

The clearest callback exposure is in `reasons/repair_premises.py`:

- `on_result: Callback(all_results) after each result.` at line 141.
- `on_result(all_results)` at lines 165 and 173.
- The list is mutated locally with `all_results.append(result)` before those calls at lines 163 and 171.
- No copy is made before invoking `on_result`, so the callback receives the same mutable list.

Other modules also pass `all_results` to callbacks, though the provided callback search pattern misses `on_batch`:

- `reasons/propose_update.py` line 327: `on_batch(all_results)`.
- `reasons/review.py` line 267: `on_batch(all_results)`.
- `reasons/review_justifications.py` lines 168 and 179: `on_batch(all_results)`.
- `reasons/review_premises.py` documents `on_batch` at line 140 and mutates `all_results` at lines 183 and 196, but the actual `on_batch(all_results)` call is not present in the observed matches. That is likely a search gap.
- `reasons/contradictions.py` has `all_results` but no observed callback call.

All observed `all_results` mutation operations are production internals (`extend`/`append`), not callback bodies. Since callbacks receive the same list reference, any callback that does something like `results.clear()`, `results.pop()`, or stores `results` for later use would affect the returned `all_results` and later callback invocations.

## Tests and External Callers

### Tests

The direct test search for `all_results` returned zero matches. However, callback-related tests exist:

- `tests/test_repair_premises.py:142` defines `test_on_result_callback`.
- `tests/test_repair_premises.py:150` initializes `callbacks = []`.
- The observed data does not show the callback body. It is therefore unknown whether the test mutates the received list or retains it, e.g. via `callbacks.append(results)`.
- `tests/test_propose_update.py:439` defines `test_on_batch_callback`, but its body is not shown.
- `tests/test_pubsub.py` and `tests/test_llm.py` callback matches are unrelated to `all_results`.

So the test search is **insufficient** to determine whether any test mutates or retains `all_results`.

### External callers

The most relevant external callback is in `reasons/cli.py`:

- `reasons/cli.py:3062`:  
  `on_result = (lambda results: _write_report(results, "partial")) if write_report else None`
- `reasons/cli.py:3071`: passes `on_result=on_result`.

The lambda itself does not mutate or retain the list; it delegates to `_write_report`. Whether `_write_report` mutates or retains `results` is not visible in the observations.

The API layer appears to be a pass-through:

- `reasons/api.py:5170`: defines `on_result: Callable | None = None`.
- `reasons/api.py:5237`: forwards `on_result=on_result`.

No mutation or retention is visible at the API layer, but any downstream caller can supply a callback that mutates or stores the list.

## What Is Missing

The observations are not enough to answer definitively whether callbacks mutate or retain `all_results`. Missing pieces include:

- Full bodies of `tests/test_repair_premises.py:test_on_result_callback` and `tests/test_propose_update.py:test_on_batch_callback`.
- The implementation of `_write_report`.
- Complete search for `on_batch`, which is not included in the provided callback regex.
- Actual `on_batch` call site in `reasons/review_premises.py`.
- External callers of `propose_update`, `review`, `review_justifications`, and `review_premises` that may supply `on_batch`.

## Topics to Explore

- [file] `tests/test_repair_premises.py` — Inspect `test_on_result_callback` to see whether the callback mutates or retains the received results list.
- [function] `reasons/cli.py:_write_report` — Determine whether the partial report writer mutates or stores the `results` list passed by the CLI `on_result` lambda.
- [file] `tests/test_propose_update.py` — Inspect `test_on_batch_callback` to see whether the `on_batch` test mutates or retains `all_results`.
- [function] `reasons/review_premises.py:review_premises` — Find the omitted `on_batch(all_results)` call and confirm whether it passes the live list.
- [general] `on-batch-callback-callers` — Search the repo for all `on_batch` callers, since the provided callback pattern did not include `on_batch`.

## Beliefs

- `all-results-in-tests-zero` — The supplied test search for `all_results` returned zero matches.
- `repair-premises-on-result-passes-mutable-list` — `reasons/repair_premises.py` calls `on_result(all_results)` at lines 165 and 173 without copying the list.
- `propose-update-on-batch-passes-all-results` — `reasons/propose_update.py` calls `on_batch(all_results)` at line 327 after extending the list.
- `cli-on-result-delegates-to-write-report` — `reasons/cli.py` defines `on_result` as a lambda that calls `_write_report(results, "partial")` at line 3062.
- `callback-search-excludes-on-batch` — The provided callback-occurrence regex does not include `on_batch`, so its coverage of on-batch callers is incomplete.
