---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Confirm whether any parallel review path exists outside the observed `review_beliefs` signature.

## Answer

For the observed core implementation, **`review_beliefs` is sequential, not parallel**.

- `reasons/review.py:216` defines:
  ```python
  def review_beliefs(nodes, belief_ids=None, model="claude", timeout=300,
                     batch_size=REVIEW_BATCH_SIZE, on_batch=None):
  ```
  There is **no `parallel` parameter**.
- The body walks batches with a normal `for i in range(...)` loop and calls `invoke_model(...)` synchronously. It does **not** import or use `ThreadPoolExecutor` or any other concurrency primitive.
- The `on_batch` callback is called after each batch, but it is invoked synchronously in the same loop.

So, based on the observed `reasons/review.py:review_beliefs` signature/body, there is **no parallel review path inside `review_beliefs` itself**.

However, **parallel review paths do exist outside that signature**, for other review functions:

- `reasons/review_justifications.py:111` defines `review_justifications(..., parallel=0, ...)`. Its body has an `if parallel > 0:` branch that uses `ThreadPoolExecutor`.
- `reasons/review_premises.py:128` defines `review_premises(..., parallel=0, ...)`. It also has an `if parallel > 0:` branch that uses `ThreadPoolExecutor`.

So the codebase does contain parallel review logic, but it is implemented for `review_justifications` and `review_premises`, not for the observed `review_beliefs` implementation.

One caveat: `reasons/api.py:4489` defines another `review_beliefs` wrapper, but the observations only show the function-start line and an import at `reasons/api.py:4514`:

```python
from .review import review_beliefs as _review
```

The full API wrapper signature and body are not shown. The CLI dispatch at `reasons/cli.py:2547` calls `api.review_beliefs(...)`, and tests call `api.review_beliefs(...)` with many filter options, but none of the observed calls pass a `parallel` argument. To fully rule out a wrapper-level parallel path, we would need the full `reasons/api.py:4489` definition and the call sites around `reasons/api.py:5074` and `reasons/api.py:5138`.

## Topics to Explore

- [file] `reasons/api.py` — Inspect lines around `4489–4520` and `5074–5140` to confirm whether the API-level `review_beliefs` wrapper exposes or introduces any parallelism.
- [function] `reasons/review_justifications.py:review_justifications` — Compare its `parallel=0` / `ThreadPoolExecutor` implementation with the sequential `review_beliefs`.
- [function] `reasons/review_premises.py:review_premises` — Review the other parallel review implementation and how it batches work.
- [function] `reasons/cli.py:cmd_review_beliefs` — Check whether the CLI exposes a `--parallel` flag for `review-beliefs`, and whether it only forwards to `api.review_beliefs`.
- [general] `parallel-review-flag-plumbing` — Trace how `parallel` is passed from API/CLI into review functions and why it is absent from `review_beliefs`.

## Beliefs

- `review-beliefs-has-no-parallel-argument` — The core `review_beliefs` signature at `reasons/review.py:216` does not include a `parallel` parameter.
- `review-beliefs-processes-batches-sequentially` — The observed `review_beliefs` body iterates over batches with a normal `for` loop and calls `invoke_model` synchronously.
- `review-justifications-supports-parallel-execution` — `review_justifications` at `reasons/review_justifications.py:111` accepts `parallel=0` and uses `ThreadPoolExecutor` when `parallel > 0`.
- `review-premises-supports-parallel-execution` — `review_premises` at `reasons/review_premises.py:128` accepts `parallel=0` and uses `ThreadPoolExecutor` when `parallel > 0`.
- `api-review-beliefs-imports-core-review-as-_review` — `reasons/api.py:4514` imports `review_beliefs` from `.review` as `_review`, suggesting the API wrapper delegates to the sequential core implementation.
