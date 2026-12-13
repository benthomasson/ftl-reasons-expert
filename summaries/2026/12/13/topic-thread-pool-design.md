---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Whether the caller uses `ThreadPoolExecutor`/concurrent.futures, which determines whether lock contention is even plausible

## Does the caller actually use `ThreadPoolExecutor` / `concurrent.futures`?

**Yes — unambiguously.** `ThreadPoolExecutor` is imported and used in four distinct modules, all with `max_workers=parallel`:

| File | Import line | Executor creation |
|---|---|---|
| `reasons/repair_premises.py` | L10 | L151 |
| `reasons/review_justifications.py` | L152 | L153 |
| `reasons/review_premises.py` | L171 | L172 |
| `reasons/build_wiki.py` | L589 | L595 |

Each of these is a real `with ThreadPoolExecutor(max_workers=parallel) as executor:` block, paired with `as_completed`, which is the canonical fan-out/fan-in pattern. So the codebase is definitively using concurrent futures — lock contention is therefore *structurally possible* for any shared mutable state touched from inside those work items.

## Which lock is actually in play?

The scan for `threading.(Lock|RLock)` finds exactly **one** explicit lock in the entire codebase:

```python
# reasons/llm.py:57
_cost_lock = threading.Lock()
```

There are **no** locks detected in `storage*`, `find_pg_usage`, `find_mind_service`, or `find_mcp_server` (all returned `total_count: 0`). So `_cost_lock` is the only candidate for contention from the thread pools. This is also consistent with `import threading` appearing only in `reasons/llm.py:18` and `reasons/mcp_client.py:11` — and the latter has no lock match, so its threading import is likely for something like `local()`/`current_thread()`.

## Is contention actually *plausible*?

Plausibility reduces to two conditions, and the observations let us verify only one of them cleanly:

1. **Concurrent workers exist** — Yes. `as_completed` + `max_workers=parallel` across four modules means multiple worker threads are in flight simultaneously (assuming `parallel > 1`, which is the normal case but the observations don't pin the value).
2. **The locked region is reachable from a worker** — **Not established by these observations.** We can see the `ThreadPoolExecutor` blocks but we cannot see what function each worker submits, nor whether that function transitively calls into `reasons/llm.py` and acquires `_cost_lock`. That link is the missing piece.

Because `reasons/llm.py` is the LLM client module, the natural hypothesis is that any worker performing a model call (e.g., a review, repair, or wiki-build step) goes through `_cost_lock` to update shared cost/token accounting. In that scenario, chunk-level parallelism of N workers will serialize at `_cost_lock` for every LLM invocation — which is contention in practice, even if each critical section is tiny. But this is inference, not proof from the observations above.

## Bottom line

The use of `ThreadPoolExecutor` in four modules is confirmed, so **lock contention is plausible in principle**. Whether it is plausible on `_cost_lock` specifically depends on whether the workers call LLM paths that acquire it — which the observations do not show. To answer definitively you'd need to inspect (a) the functions submitted inside the `with ThreadPoolExecutor(...)` blocks, and (b) what code `_cost_lock` guards in `reasons/llm.py`.

## Topics to Explore

- [file] `reasons/llm.py` — Inspect the `with _cost_lock:` blocks to see what is guarded (cost accumulation, counter state, call bookkeeping) and how long the critical section is
- [function] `reasons/repair_premises.py:repair_premises` — Trace the per-item function passed to the executor at line 151 to see if it reaches `llm.py`
- [file] `reasons/build_wiki.py` — Fan-out around line 595 is likely the highest-volume pool; measure how frequently the worker calls the LLM
- [general] `parallel-default-config` — Determine what `parallel` resolves to by default; `max_workers=1` would collapse the contention argument entirely
- [general] `lock-scope-vs-pool-scope` — Map the set of functions invoked inside pool workers against the set of functions that acquire `_cost_lock`

## Beliefs

- `threadpool-executor-used-in-four-modules` — `ThreadPoolExecutor` with `as_completed` is instantiated in `repair_premises.py`, `review_justifications.py`, `review_premises.py`, and `build_wiki.py`.
- `single-explicit-lock-is-cost-lock` — The only explicit `threading.Lock()` in the codebase is `_cost_lock` defined at `reasons/llm.py:57`.
- `cost-lock-requires-llm-call-from-worker` — Contention on `_cost_lock` requires the thread-pool worker functions to transitively call into the code path guarded by that lock in `reasons/llm.py`.
- `parallel-max-workers-is-caller-controlled` — Every `ThreadPoolExecutor` in the four modules is constructed with `max_workers=parallel`, so concurrency level is caller/config driven.
- `no-locks-in-storage-or-transport-layers` — Scans for lock/acquire/release in the storage, pg, mind_service, and mcp_server layers return zero matches, so cross-thread contention is not originating from those layers.
