---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Search callers of `reset_cost_tracker()` and the threading model to decide whether generation epochs are necessary.

## What the callers tell us

`reset_cost_tracker()` is defined in `reasons/llm.py:69`. It clears the process-global `_cost_tracker` dict fields under `_cost_lock`:

- `_cost_tracker` is declared at `reasons/llm.py:59`
- `_cost_lock` is declared at `reasons/llm.py:57`
- `reset_cost_tracker()` mutates `calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`, and `by_model` at `reasons/llm.py:72-77`

The production callers are all in `reasons/cli.py`, and each appears as a local import followed immediately by a reset:

- `reasons/cli.py:1861-1862`
- `reasons/cli.py:2469-2470`
- `reasons/cli.py:2505-2506`
- `reasons/cli.py:2538-2539`
- `reasons/cli.py:2649-2650`
- `reasons/cli.py:2691-2692`
- `reasons/cli.py:2852-2853`
- `reasons/cli.py:2919-2920`
- `reasons/cli.py:3031-3032`
- `reasons/cli.py:3117-3118`
- `reasons/cli.py:3258-3259`
- `reasons/cli.py:3331-3332`

Tests also reset global state directly:

- `tests/test_llm.py:19` imports it
- `tests/test_llm.py:345`, `365`, `382`, and `395` call it

This pattern strongly suggests resets are intended at **CLI command or test-case boundaries**, not per individual LLM call.

## Threading model

The cost tracker uses one module-level lock:

- `import threading` at `reasons/llm.py:18`
- `_cost_lock = threading.Lock()` at `reasons/llm.py:57`

All cost-tracker mutations/read paths shown use that lock:

- `reset_cost_tracker()` at `reasons/llm.py:71`
- `get_cost_summary()` deep-copies under lock at `reasons/llm.py:83-84`
- `format_cost_summary()` reads under lock at `reasons/llm.py:89-90`
- `_record_cost()` updates counters and `by_model` under lock at `reasons/llm.py:105-118`
- `invoke_model()` records elapsed time in `finally` under lock at `reasons/llm.py:323-326`

So the lock prevents interleaved dict updates from corrupting the tracker. But it does **not** provide logical isolation between different “generations” or runs. It only serializes operations against one shared `_cost_tracker`.

There are several parallel execution sites that can call LLM paths through thread pools:

- `reasons/repair_premises.py:151`
- `reasons/review_justifications.py:153`
- `reasons/review_premises.py:172`
- `reasons/build_wiki.py:595`

There is also a background asyncio/thread loop in `reasons/mcp_client.py:32-60`, but the observations do not show it touching `_cost_tracker` directly. If MCP tool calls can eventually invoke `invoke_model()`, they would participate in the same global tracker.

There is no observed use of `ContextVar`, `threading.local`, or any explicit per-run/per-generation state. The `generation|epoch` search only found unrelated “page generation” / “report generation” help text and test docstrings.

## Do generation epochs seem necessary?

The decision depends on whether multiple logical generations can overlap **in the same process**.

If the contract is:

1. a CLI command starts,
2. calls `reset_cost_tracker()` once,
3. spawns ThreadPoolExecutor workers that call `invoke_model()`,
4. waits for all workers to finish,
5. then reads `format_cost_summary()` / `get_cost_summary()`,

then the current design is probably adequate. The global tracker is intentionally shared across all parallel workers in that command, and `_cost_lock` protects concurrent updates. No generation epoch is needed.

Generation epochs become necessary if any of these are true:

- a reset can happen while another generation’s `invoke_model()` calls are still in flight;
- CLI command functions can be invoked concurrently or re-entrantly in one process;
- a background thread can invoke LLMs while a reset occurs;
- cost summaries must be scoped to a specific run/generation rather than “everything since the last reset”;
- a long-running call begins before a reset and finishes after it. In that case, its `_record_cost()` or elapsed-time update at `reasons/llm.py:323-326` can be attributed to the new tracker state because there is no run id attached to the call.

The key issue is that `reset_cost_tracker()` clears shared global state, while `invoke_model()` has no idea which generation it belongs to. The lock makes reset atomic with respect to individual dict operations, but not atomic with respect to an entire logical generation.

So the observed code supports a **process-global, reset-at-command-boundary** model. Whether epochs are required cannot be proven from these observations alone. We need to inspect the surrounding functions at each `reasons/cli.py` reset site and the thread-pool call sites to confirm that resets happen before worker submission and summaries happen after all workers join.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect the functions containing the reset calls at lines 1862, 2470, 2506, 2539, 2650, 2692, 2853, 2920, 3032, 3118, 3259, and 3332 to confirm whether they are command-scoped entry points.
- [file] `reasons/repair_premises.py` — Check whether ThreadPoolExecutor tasks call `invoke_model()` and whether reset/summary calls occur outside the executor.
- [file] `reasons/review_premises.py` — Same concurrency check for the review path.
- [file] `reasons/mcp_client.py` — Determine whether the background asyncio thread can invoke LLM calls that write to the global cost tracker.
- [general] `generation-epoch-design` — If overlapping generations are possible, evaluate passing an explicit run/generation id through `invoke_model()` and `_record_cost()` or using context propagation carefully with thread pools.

## Beliefs

- `cost-tracker-is-process-global` — `_cost_tracker` is a module-level dict in `reasons/llm.py:59`, shared by all callers in the same process.
- `cost-lock-serializes-mutations-only` — `_cost_lock` protects concurrent reads/writes at `reasons/llm.py:57`, `71`, `83-84`, `89-90`, `105-118`, and `323-326`, but does not isolate logical runs.
- `reset-callers-are-cli-command-boundaries-and-tests` — All observed production reset calls are in `reasons/cli.py`, paired with local imports, and tests reset at `tests/test_llm.py:345`, `365`, `382`, and `395`.
- `thread-pools-share-one-cost-summary` — Parallel workers created in repair, review, and wiki modules all accumulate into the same process-global cost tracker.
- `reset-does-not-isolate-in-flight-calls` — Because no generation id is attached to `invoke_model()` or `_record_cost()`, a call finishing after `reset_cost_tracker()` can be recorded into the new tracker epoch.
