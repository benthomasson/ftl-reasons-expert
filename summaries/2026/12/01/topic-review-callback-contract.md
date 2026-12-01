---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Determine how callers consume the cumulative `all_results` list passed to `on_batch` and whether they copy it.

## How callers consume `on_batch(all_results)`

Short answer: the observed producer functions pass the **same live `all_results` list object** to `on_batch` after extending it. There is **no copy at the `on_batch(...)` call site**. The callback therefore receives a mutable, cumulative list that may continue to grow after the callback returns. The only possible copy point in the observed CLI path would be inside `_write_report`, whose implementation is not included.

### Producer side: no copy before invoking callback

The functions that accept and invoke `on_batch` all follow the same pattern:

- Initialize `all_results = []`
- Extend it with each batch’s results
- Call `on_batch(all_results)` directly
- Return `all_results`

Examples:

- `reasons/propose_update.py:308` initializes `all_results = []`
- `reasons/propose_update.py:325` calls `all_results.extend(results)`
- `reasons/propose_update.py:327` calls `on_batch(all_results)`
- `reasons/propose_update.py:331` returns `all_results`

Same pattern in:

- `reasons/review.py:248`, `265`, `267`, `271`
- `reasons/review_justifications.py:148`, `164`, `168`, `177`, `179`, `183`
- `reasons/review_premises.py:167`, `183`, `187`, `198`

Because `all_results` is extended in place rather than reassigned, its object identity stays stable across batches. If a callback stores the reference, it will observe later additions. If a callback mutates the list, that mutation is visible to the function and to the eventual return value.

`review_justifications.py` and `review_premises.py` even invoke `on_batch(all_results)` more than once per function, passing the same cumulative list each time.

### API wrappers: callback is forwarded, not copied

The public API wrappers accept `on_batch` as a `Callable | None` and forward it downstream without wrapping or copying:

- `reasons/api.py:4499`, `4579`
- `reasons/api.py:4612`, `4643`
- `reasons/api.py:4667`, `4743`
- `reasons/api.py:4895`, `4947`

So the public API does not add any copying behavior around the callback.

### CLI consumer: lambda forwards directly to `_write_report`

The observed CLI caller creates:

```python
on_batch = (lambda results: _write_report(results, "partial")) if write_report else None
```

at:

- `reasons/cli.py:2545`
- `reasons/cli.py:2770`

The lambda itself does **not** copy `results`. It passes the same object directly into `_write_report(results, "partial")`.

Therefore, from the observations, we can say:

- The `on_batch` callback receives the live cumulative `all_results` list.
- The observed callback implementations do not copy it before forwarding.
- Whether `_write_report` copies, serializes immediately, or retains the list is **not determinable from the provided observations**.

### Related but separate callback

`reasons/repair_premises.py` uses an analogous `on_result` callback rather than `on_batch`:

- `all_results = []` at line 148
- `all_results.append(result)` at lines 163 and 171
- `on_result(all_results)` at lines 165 and 173
- `return all_results` at line 175

This reinforces the same pattern: the cumulative list is passed by reference, not copied at the callback boundary.

## Topics to Explore

- [function] `reasons/cli.py:_write_report` — Determine whether `_write_report` copies `results`, serializes immediately, or retains the live list.
- [file] `reasons/review_justifications.py` — Inspect the two `on_batch` call paths and the ordering of `extend` versus callback invocation.
- [file] `reasons/api.py` — Review the public API documentation or type contracts around `on_batch` to see whether mutability/retention is specified.
- [general] `on_batch-mutability-contract` — Search tests and external callers for callbacks that mutate or retain the `all_results` reference.
- [file] `reasons/repair_premises.py` — Compare the analogous `on_result(all_results)` pattern for cumulative callback semantics.

## Beliefs

- `on_batch-receives-live-all_results-reference` — Producer functions call `on_batch(all_results)` directly after extending the list, without copying it at the call site.
- `all_results-identity-stable-across-batches` — `all_results` is initialized once and extended in place, so retained callback references can observe later batch additions.
- `api-forwards-on_batch-without-copy` — The API wrappers accept `on_batch` and pass it to underlying functions unchanged.
- `cli-on_batch-calls-write_report-directly` — The CLI lambda forwards its `results` argument straight into `_write_report`, with no copy visible in the lambda.
- `callback-mutation-affects-returned-results` — Because the same list is passed to the callback and later returned, callback mutations would affect the function’s final return value.
