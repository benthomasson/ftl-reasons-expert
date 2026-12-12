---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Actual run durations, overlaps, and queue times are required to set a safe timeout and quantify concurrency savings.

# Actual Run Durations, Overlaps, and Queue Times

## What the code actually measures

The only duration signal in this codebase is inside the LLM transport layer:

- `reasons/llm.py:322` — `elapsed = time.monotonic() - t0`
- `reasons/llm.py:324` — `_cost_tracker["elapsed_seconds"] += elapsed`
- `reasons/llm.py:326` — per-model accumulation into `_cost_tracker["by_model"][model]["elapsed_seconds"]`
- `reasons/llm.py:98-99` — the tracker renders these as `"{s['elapsed_seconds']:.1f}s"` in cost output

That is a **per-single-LLM-call wall duration, measured only for calls that return successfully**. It is not measured for calls that raise `subprocess.TimeoutExpired` at `reasons/llm.py:242-243`, because the elapsed update at line 322 comes *after* the try/except path that raises. So the slowest, timing-out calls — the exact data you need to size a timeout — are invisible in the metrics you have.

## Where concurrency happens

Four modules use `ThreadPoolExecutor(max_workers=parallel)` with `as_completed`:

- `reasons/repair_premises.py:151`
- `reasons/review_justifications.py:153`
- `reasons/review_premises.py:172`
- `reasons/build_wiki.py:595`

None of these record:
- **Task start/end timestamps** — no `start_time`/`end_time` around each `submit`/`as_completed` pair.
- **Queue wait** — no timestamp captured at submission vs. at task start, so the time a task waits inside the executor's internal work queue (when `N > parallel`) is unobservable.
- **Overlap** — no per-thread or per-task timeline, so wall-clock vs. sum-of-durations (i.e., the actual concurrency saving) cannot be computed from the current data.

The `queue` matches in `reasons/network.py:220,452,930`, `reasons/api.py:741`, and `reasons/pg.py:561,3024` are all graph-traversal `deque`s for BFS/DAG walks — **not** task queues. They are unrelated to executor queue time.

## Timeout configuration is per-call, never per-batch

- `reasons/llm.py:202` — `_invoke_api(prompt, model, timeout=300)`
- `reasons/llm.py:212` / `:228` — the timeout is applied at the transport level (`ChatAnthropic(timeout=...)`, `request_timeout=...`)
- `reasons/ask.py:176,322,331,383` and `reasons/contradictions.py:122,184` — a `timeout=300` default is threaded through each public entry point

Consequences for the safety question:
1. **300 s is an upper bound on a single call, not on a run.** A single repair belief can issue up to three LLM calls (extract → match in `reasons/repair.py:_do_search_and_link`, or triage → soften), so a single task's worst case is ~600–900 s.
2. `repair_beliefs` (`reasons/repair.py`) is a **sequential** `for r in invalid:` loop, so its worst case scales linearly with the number of invalid beliefs, not with `parallel`.
3. The parallel modules produce `ceil(N / parallel)` batches; with a 300 s cap and no retry instrumentation visible, the outer run could take `ceil(N/parallel) × 300 × (calls per task)` before completing. Nothing in the code reports `N` or `parallel` at runtime.

## Why `_cost_tracker` can't answer the concurrency question

`reasons/llm.py:324` / `:326` do `_cost_tracker[...] += elapsed` on a module-global dict from inside a `ThreadPoolExecutor`. Python's `+=` on a float is a read-modify-write across multiple bytecodes, so it is **not atomic** under concurrency. Running the parallel review/repair modules will race on this counter and under-report elapsed totals. So even the total-sum figure can't be trusted as a basis for "we saved X seconds by going parallel."

Similarly, `reasons/mind_service.py` makes sequential HTTP calls with fixed timeouts (`timeout=60` for export at line 43, `timeout=30` for `push_belief` at line 78). There is no per-request timing there either, so sync cost is also unmeasured.

## What's missing to answer the question

To set a safe timeout and quantify savings you would need, per parallel batch:

1. **Submit timestamp vs. task-start timestamp** per belief (executor queue wait).
2. **Task-start vs. task-end timestamp** per belief (actual duration, including retries).
3. **Failure-mode timing** — capture `elapsed` before raising at `llm.py:242-243` so slow/timed-out calls appear in metrics.
4. **Batch metadata** — `N` (belief count) and `parallel` value logged per run, plus serial (no executor) baseline timings for the same workload.
5. **Thread-safe accumulators** in `llm.py` (e.g., `threading.Lock` around `_cost_tracker` updates) or a per-task result object instead of a shared global.

None of these are present in the observations.

## Topics to Explore

- [function] `reasons/review_premises.py:review_premises` — Entry point for the parallel review path; add submit/start/end timestamps here to measure queue wait and overlap.
- [file] `reasons/llm.py` — Where `elapsed_seconds` is produced; instrument the exception path at lines 242-243 and make `_cost_tracker` thread-safe.
- [function] `reasons/repair.py:repair_beliefs` — Sequential triage loop; the worst-case latency driver for repair runs and the main comparison target for concurrency savings.
- [general] `timeout-budget-analysis` — Derive per-call p50/p95/p99 from measured LLM durations, then set `timeout` as a multiple above p99 rather than the current flat 300 s.
- [file] `reasons/mind_service.py` — Sequential HTTP calls with fixed 30/60 s timeouts; a candidate for batching or parallelising once durations are known.

## Beliefs

- `threadpool-executor-requires-parallel-arg` — All four parallel call sites (`reasons/repair_premises.py:151`, `reasons/review_justifications.py:153`, `reasons/review_premises.py:172`, `reasons/build_wiki.py:595`) construct `ThreadPoolExecutor(max_workers=parallel)`, so effective concurrency is capped by the `parallel` value passed to each module.
- `timeout-is-per-call-not-per-run` — The `timeout` parameter defaulting to 300 seconds is applied per LLM invocation at `reasons/llm.py:202`, not as a budget for the overall review or repair run.
- `elapsed-seconds-omits-timeouts` — `_cost_tracker` elapsed is only incremented at `reasons/llm.py:324`, after `time.monotonic()` at :322, so calls that raise `subprocess.TimeoutExpired` at :242-243 are never counted.
- `cost-tracker-updates-are-not-thread-safe` — `_cost_tracker[...] += elapsed` at `reasons/llm.py:324` and `:326` is a non-atomic read-modify-write on a module global executed from `ThreadPoolExecutor` worker threads.
- `parallel-modules-contain-no-queue-instrumentation` — None of the four `ThreadPoolExecutor` call sites record submission or task-start timestamps, so executor queue wait and task overlap are not observable from existing data.
- `repair-beliefs-is-sequential` — `reasons/repair.py:repair_beliefs` iterates over invalid beliefs with a plain `for` loop, so its runtime scales linearly with belief count rather than with `parallel`.
