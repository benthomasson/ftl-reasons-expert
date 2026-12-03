---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Explore how `threading.Lock` behaves across server workers and whether cost stats need shared storage.

# How `threading.Lock` Behaves Across Server Workers

## The lock and what it protects

There is exactly one lock in the codebase, at `reasons/llm.py:57`:

```python
_cost_lock = threading.Lock()
```

It guards a module-level dict, `_cost_tracker`, defined immediately below (`llm.py:59-66`) with fields `calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`, and `by_model`. Every mutation and read of that dict is wrapped in `with _cost_lock:`:

- `reset_cost_tracker()` — clears all fields
- `get_cost_summary()` — returns a `copy.deepcopy` snapshot
- `format_cost_summary()` — formats for human display
- `_record_cost(model, ...)` — bumps counters after each LLM call

The important property: **this is a single in-process primitive**. `threading.Lock` only serializes threads that share the same Python interpreter. It does not coordinate across processes.

## Behavior within one process (multi-threaded)

This is the case the lock was designed for. Several callers fan out LLM invocations with `ThreadPoolExecutor`:

- `reasons/build_wiki.py:303` — `ThreadPoolExecutor(max_workers=parallel)`
- `reasons/repair_premises.py:151`
- `reasons/review_justifications.py:153`
- `reasons/review_premises.py:172`

All of these import `llm.invoke_model`, which (for CLI/API models that don't error out) calls `_record_cost`, which takes `_cost_lock`. Concurrency is safe here: no lost increments, no torn reads from `get_cost_summary()`, and the `deepcopy` prevents callers from mutating the internal dict. The `by_model` sub-dict creation is also inside the lock, so it can't be raced.

## Behavior across server workers (multi-process)

Here the lock provides **no cross-process protection — but it also isn't needed for correctness, only for accounting**. The mechanism:

1. When a server is launched with multiple workers (e.g., `uvicorn --workers 4`, `gunicorn -w 4`), each worker is a **separate OS process**.
2. Each process forks/spawns its own interpreter, which executes the module body fresh — meaning each worker gets its **own `_cost_lock`** and its **own `_cost_tracker`** dict.
3. Calls to `invoke_model` in worker A update worker A's tracker; worker B's tracker never sees them.
4. `get_cost_summary()` in any worker only ever reports that worker's slice.

The consequence is **not** data corruption (there's no shared memory to corrupt) — it's **fragmented stats**. If a caller needs an "all workers" total, the existing implementation cannot provide it.

## Do cost stats need shared storage?

It depends entirely on the consumption model:

| Use case | Shared storage needed? |
|---|---|
| CLI tools (`reasons build-wiki --parallel N`, `repair_premises`, etc.) | **No** — single process, `ThreadPoolExecutor` threads share the dict, lock is correct |
| MCP server via Claude Code (`reasons/mcp_server.py`) | **Likely no** — `FastMCP('reasons')` defaults to a stdio transport and runs as a single process, so the lock plus one tracker is sufficient. See `reasons/mcp_server.py:24` |
| HTTP/ASGI server with `--workers N > 1` | **Yes, if aggregate stats matter** — a per-process dict won't sum across workers; you'd need Redis, a DB table, or a stats sidecar |

Nothing in the observations shows:
- an ASGI entrypoint (`uvicorn.run`, `gunicorn` config, `hypercorn`)
- a persistence layer that writes `_cost_tracker` to `reasons.db`
- any IPC/cross-process aggregation for cost stats

The `reasons/mcp_server.py` file uses `FastMCP` and `_get_db()` for network state, but there's **no MCP tool exposed for cost stats** — the tools are `search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`, `what_if`, `add_justification`, `nogood`, `trace`, `compact`, `propose_update`. So cost stats aren't exposed through the MCP surface at all.

## What's missing to be sure

- The truncated tail of `reasons/llm.py:300-327` (the body of `invoke_model`) — this is where CLI subprocess output is parsed and where `elapsed_seconds` is presumably updated. `_record_cost` as shown does **not** touch `elapsed_seconds`, which suggests that field is updated elsewhere.
- The full `reasons/mcp_server.py` (only 300/600 lines returned) — could reveal a `@mcp.tool()` for cost stats or a custom transport.
- Any deployment config (`Dockerfile`, `docker-compose.yml`, `Procfile`, systemd unit) that would confirm or rule out multi-worker serving.
- Call sites of `get_cost_summary()` / `format_cost_summary()` outside the shown files — determines whether aggregate-through-worker-boundary stats actually matter.

## Bottom line

`threading.Lock` in `reasons/llm.py:57` is **correct for the intended single-process multi-threaded use case** exercised by the ThreadPoolExecutor-based CLI commands. It becomes insufficient the moment an ASGI/HTTP layer is deployed with `--workers > 1`, because each worker silently has its own lock and its own tracker, and the two never reconcile. If cost visibility across workers becomes a product requirement, the tracker needs to move behind a shared store (Redis, SQLite row updates, or a metering sidecar) — but nothing in the current snapshot forces that decision.

## Topics to Explore

- [function] `reasons/llm.py:invoke_model` — The truncated tail likely updates `elapsed_seconds` and handles CLI subprocess JSON parsing that feeds `_record_cost`
- [file] `reasons/mcp_server.py` — Read the remaining ~300 lines to confirm transport (stdio vs. HTTP) and whether any cost-related tool exists
- [general] `multi-worker-deployment` — Search the repo for `uvicorn.run`, `gunicorn`, `--workers`, `Procfile`, or systemd units to determine if the multi-process concern is live
- [general] `cost-stats-consumers` — Grep for `get_cost_summary` and `format_cost_summary` callers to see whether aggregated cross-worker totals are actually displayed anywhere
- [file] `reasons/build_wiki.py` — Confirm how the ThreadPoolExecutor wraps `invoke_model` and whether any per-worker aggregation happens today

## Beliefs

- `cost-tracker-is-per-process` — `_cost_tracker` at `reasons/llm.py:59` is a module-level dict, so each OS process holds an independent copy with no cross-worker sharing
- `cost-lock-protects-only-threads` — `_cost_lock` at `reasons/llm.py:57` is a `threading.Lock`, which serializes threads within one process but not across worker processes
- `cost-lock-enables-threadpool-safety` — The lock is required because `build_wiki.py`, `repair_premises.py`, `review_justifications.py`, and `review_premises.py` all fan out `invoke_model` via `ThreadPoolExecutor`
- `cost-stats-have-no-shared-storage` — No persistence or IPC layer for `_cost_tracker` is visible; stats live only in process memory
- `mcp-server-exposes-no-cost-tools` — `reasons/mcp_server.py` registers tools for beliefs/network operations but not for `get_cost_summary`, so cost stats never cross the MCP boundary
- `cost-summary-returns-deepcopy` — `get_cost_summary()` snapshots the tracker via `copy.deepcopy` under the lock, so callers cannot race-mutate the internal dict
