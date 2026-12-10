---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Trace how `parallel` is passed from API/CLI into review functions and why it is absent from `review_beliefs`.

# Tracing `parallel` Through the Review Stack

## Summary

`parallel` is a thread-pool knob that flows from the CLI subparser into two of the three review APIs and reaches `ThreadPoolExecutor` in the underlying review modules. **It is missing entirely from the `review_beliefs` path** because `review_beliefs` uses a *batching* model (many beliefs per LLM call via `batch_size=20`) rather than the per-item parallelism used by `review_justifications` and `review_premises`.

---

## 1. API layer: where `parallel` is threaded through

Two review APIs accept and forward `parallel`; one does not.

### `review_justifications` — parallel is threaded

- **Definition** (`reasons/api.py:4993`), signature includes `parallel: int = 0,` at **line 4999**.
- **Forwards** it to the underlying `reasons/review_justifications.py` function via `parallel=parallel)` at **line 5030**.

### `review_premises` — parallel is threaded

- **Definition** (`reasons/api.py:5046`), signature includes `parallel: int = 0,` at **line 5054**.
- **Forwards** it via `parallel=parallel)` at **line 5130**.

### `review_beliefs` — no parallel

- **Definition** (`reasons/api.py:4875`).
- The `parallel_usage_all_python` list contains **no `parallel` line between the `def review_beliefs(` at 4875 and the `def review_justifications(` at 4993.** There is no `parallel=parallel` forwarding line either.
- Line 4900 simply imports the underlying implementation: `from .review import review_beliefs as _review`.
- The downstream calls at `api.py:5460` and `api.py:5524` invoke `review_beliefs(` without any parallel argument.

The sibling `repair_premises` API (`api.py:4015` `parallel: int = 0`) follows the same threaded pattern at **line 4082** (`parallel=parallel`), so `parallel` is a first-class concept for justification/premise/repair review — it just wasn’t added to `review_beliefs`.

---

## 2. CLI layer: where `--parallel` is registered and passed

- **Flag definitions** live in `reasons/cli.py:4150` and `reasons/cli.py:4201`:
  ```python
  p.add_argument("--parallel", type=int, default=0,
                 help="Number of concurrent LLM workers (default: 0 = sequential)")
  ```
- **Pass-through sites** (all use the safely-defaulted form):
  - `cli.py:2662` — `parallel=getattr(args, "parallel", 0) or 0,` (before `cmd_review_beliefs` at 2687, i.e. a justification-related command).
  - `cli.py:2862` — `parallel=args.parallel,`
  - `cli.py:2971` — `parallel=getattr(args, "parallel", 0),`
  - `cli.py:3070` — `parallel=getattr(args, "parallel", 0),`
- **`cmd_review_beliefs`** is defined at `cli.py:2687` and calls `api.review_beliefs(` at `cli.py:2738`. Because the API function has no `parallel` kwarg, this command **cannot** forward it.

The `getattr(args, "parallel", 0)` idiom in the sibling commands confirms the flag can be absent from some subparsers — the CLI is defensive even though the flag exists on at least two review subcommands.

---

## 3. Underlying modules: where `parallel` becomes a ThreadPoolExecutor

The two modules that receive `parallel` turn it into concurrency:

- **`reasons/review_justifications.py:111`** — signature ends `on_batch=None, parallel=0)` at **line 113**; at **line 151** checks `if parallel > 0:` and at **line 153** opens `with ThreadPoolExecutor(max_workers=parallel) as executor:`.
- **`reasons/review_premises.py:128`** — signature ends `parallel=0)` at **line 130**; at **line 170** checks `if parallel > 0:` and at **line 172** opens `with ThreadPoolExecutor(max_workers=parallel) as executor:`.
- **`reasons/repair_premises.py:130/150/151`** — same pattern.

Each of these parallelizes **one LLM call per item** (per justification / per premise), so worker pools are the natural fit. Docstrings explicitly document `parallel: Number of concurrent workers (0 = sequential).` (`review_premises.py:141`, `repair_premises.py:140`).

---

## 4. Why `review_beliefs` lacks `parallel`

The full source of `reasons/review.py` was returned (271 of 272 lines), and it contains:

- **No `from concurrent.futures import ThreadPoolExecutor`** anywhere.
- **No `parallel` parameter** in `def review_beliefs(...)` at **line 216** — signature ends `batch_size=REVIEW_BATCH_SIZE, on_batch=None)`.
- A **sequential batch loop** at lines ~`for i in range(0, len(belief_ids), batch_size):` — one `invoke_model(prompt, ...)` call per batch, blocking, with `on_batch(all_results)` invoked after each batch.
- `REVIEW_BATCH_SIZE = 20` at module top.

So `review_beliefs` already amortizes concurrency a different way: **up to 20 beliefs share one LLM call**. Its natural “parallel” axis would be *concurrent batches*, but that was never implemented — instead the code exposes `on_batch` as a streaming/incremental-result hook, not a worker-pool knob.

The two concurrency strategies are therefore structurally different:

| Module | Unit of LLM work | Parallelization |
|---|---|---|
| `review_justifications.py` / `review_premises.py` / `repair_premises.py` | 1 item per call | `ThreadPoolExecutor(max_workers=parallel)` |
| `review.py` | `batch_size=20` items per call | none — sequential batch loop |

Adding `parallel` to `review_beliefs` would mean dispatching *batches* to a pool (or breaking the batch model), which is why the parameter never appeared.

---

## 5. Caveats about the observations

Two gathered blocks are inconsistent with the rest and should not be trusted without re-checking:

- `api_review_parallel_references` reports `"total_count": 0`, yet `parallel_usage_all_python` clearly shows `parallel` at `api.py:4015, 4082, 4999, 5030, 5054, 5130, 5169, 5237`. The empty result is almost certainly a false negative from a strict pattern/quoting mismatch.
- `cli_review_parallel_references` similarly reports `0`, despite `cli.py:2662, 2862, 2971, 3070, 4150, 4201`.

Also missing from the observations:
- Which subparser(s) actually receive the `--parallel` flag at `cli.py:4150` and `4201` (i.e. whether `review-beliefs` even advertises `--parallel`).
- The exact body of `api.review_beliefs` (lines 4875–4940-ish), so we can confirm it never forwards `parallel` to `_review`.
- The exact functions containing `api.py:5460` and `api.py:5524` calls to `review_beliefs`.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the full `review_beliefs` body starting at line 4875 and confirm no `parallel` is forwarded to `_review`; also identify the internal callers at lines 5460 and 5524.
- [function] `reasons/cli.py:cmd_review_beliefs` — Confirm the call at line 2738 does not pass `parallel`, and check whether the `--parallel` flag is even added to the `review-beliefs` subparser.
- [file] `reasons/cli.py` — Read around lines 4150 and 4201 to see exactly which subparsers get `--parallel` (which likely explains why lines 2662/2862/2971/3070 all forward it).
- [function] `reasons/review_justifications.py:review_justifications` — Study the `if parallel > 0: with ThreadPoolExecutor(...)` block as the template for adding parallel batch dispatch to `review_beliefs`.
- [general] `review-batching-vs-per-item-parallelism` — Decide whether adding `parallel` to `review_beliefs` means pipelining batches (each `invoke_model` in a pool) or restructuring to one belief per call.

## Beliefs

- `review-beliefs-has-no-parallel-parameter` — Neither `reasons/review.py:review_beliefs` (line 216) nor `reasons/api.py:review_beliefs` (line 4875) declares a `parallel` argument, unlike `review_justifications` and `review_premises`.
- `review-beliefs-uses-sequential-batch-loop` — `reasons/review.py:review_beliefs` dispatches LLM calls inside a plain `for i in range(0, len(belief_ids), batch_size)` loop with no `ThreadPoolExecutor` import or usage.
- `parallel-maps-to-threadpoolexecutor-max-workers` — In `reasons/review_justifications.py:151-153` and `reasons/review_premises.py:170-172`, `parallel > 0` enables `ThreadPoolExecutor(max_workers=parallel)`; `parallel == 0` falls back to sequential iteration.
- `review-beliefs-uses-batch-size-twenty` — `REVIEW_BATCH_SIZE = 20` in `reasons/review.py` bundles up to 20 beliefs into a single `invoke_model` call, which is a different concurrency axis than the per-item worker pools used elsewhere.
- `parallel-defaults-to-sequential-everywhere` — Every observed `parallel` parameter (`api.py:4015/4999/5054/5169`, `review_justifications.py:113`, `review_premises.py:130`, `repair_premises.py:130`, `build_wiki.py:532`) defaults to `0`, documented as sequential execution.
