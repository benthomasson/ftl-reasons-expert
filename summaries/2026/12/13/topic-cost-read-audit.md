---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Search `reasons/llm.py` for `_cost`, `cost`, and related names, then classify each read/write as inside or outside `_cost_lock`.

## Search result caveat

The `search_cost_terms_in_llm` observation reports `(?i)cost` with `total_count: 0`, but that is inconsistent with the full-file read: `reasons/llm.py` contains `_cost_lock`, `_cost_tracker`, `reset_cost_tracker`, `get_cost_summary`, `format_cost_summary`, `_record_cost`, `cost_usd`, and `total_cost_usd`. I treat the zero-match search as a tooling/scope issue and classify from `read_llm_py_full` plus `find_cost_lock_usages`.

## Classification

All direct reads/writes of `_cost_tracker` after module initialization are protected by `_cost_lock`. The lock is acquired at `reasons/llm.py` lines 71, 83, 89, 105, and 323.

| Lines | Name / access | Operation | Inside `_cost_lock`? |
|---:|---|---|---|
| 57 | `_cost_lock = threading.Lock()` | lock creation | No, module definition |
| 59–66 | `_cost_tracker = {...}` | initializes tracker dict and keys | No, import-time initialization |
| 69–77 | `reset_cost_tracker` | writes `calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`, `by_model` | Yes, `with _cost_lock` at line 71 |
| 80–84 | `get_cost_summary` | reads entire `_cost_tracker` via `copy.deepcopy` | Yes, `with _cost_lock` at line 83 |
| 87–100 | `format_cost_summary` | reads `_cost_tracker` at line 90; reads `calls`, `total_cost_usd`, `input_tokens`, `output_tokens`, `elapsed_seconds` at lines 91–99; builds string at line 100 | Yes, `with _cost_lock` at line 89 |
| 103–120 | `_record_cost` | reads/writes `_cost_tracker` counters at lines 106–109; reads `by_model` membership at line 111; writes nested model dict at lines 112–115; reads/writes nested counters at lines 116–120 | Yes, `with _cost_lock` at line 105 |
| 145 | `_record_cost(...)` in `_parse_cli_json` | cost-recording call; actual tracker write occurs inside `_record_cost` | No at call site; protected inside callee |
| 152 | `cost_usd = data.get("total_cost_usd", 0.0)` | local JSON read, not `_cost_tracker` access | No |
| 153 | `_record_cost(... cost_usd)` | cost-recording call; actual tracker write occurs inside `_record_cost` | No at call site; protected inside callee |
| 271 | `_record_cost(...)` in `_invoke_openai` | cost-recording call; actual tracker write occurs inside `_record_cost` | No at call site; protected inside callee |
| 278–279 | docstring mentions token/cost data and `get_cost_summary()` | documentation only | No |
| 322 | `elapsed = time.monotonic() - t0` | local calculation | No |
| 323–326 | `invoke_model` `finally` block | reads/writes `_cost_tracker["elapsed_seconds"]`; reads `by_model` membership; reads/writes nested `elapsed_seconds` | Yes, `with _cost_lock` at line 323 |

Also note that `total_cost_usd` appears in two different roles:

- As a `_cost_tracker` key, it is initialized at line 63 outside the lock, then read/written under the lock at lines 75, 95, 109, 114, and 120.
- As an external JSON field, it is read into the local variable `cost_usd` at line 152 outside the lock; actual tracker recording happens inside `_record_cost`.

## Topics to Explore

- [function] `reasons/llm.py:_record_cost` — Centralizes all per-call token/cost tracker mutations and is the main protected write path.
- [function] `reasons/llm.py:invoke_model` — Dispatches CLI/API calls and updates elapsed-time tracker fields in its `finally` block under `_cost_lock`.
- [function] `reasons/llm.py:format_cost_summary` — Holds `_cost_lock` while reading and formatting summary state, which may matter for lock contention.
- [file] `reasons/llm.py` — Full module context for cost tracking, CLI parsing, and API invocation paths.
- [general] `cost-tracker-concurrency` — Audit whether module initialization and all post-import tracker mutations are safely synchronized.

## Beliefs

- `cost-tracker-mutations-are-lock-protected` — After module initialization, direct `_cost_tracker` mutations in `reset_cost_tracker`, `_record_cost`, and `invoke_model` occur inside `with _cost_lock`.
- `cost-tracker-initialization-is-unlocked` — `_cost_tracker` is initialized at import time outside `_cost_lock` at lines 59–66.
- `cost-summary-reads-are-lock-protected` — `get_cost_summary` and `format_cost_summary` read `_cost_tracker` only while holding `_cost_lock`.
- `record-cost-calls-are-protected-by-callee` — Call sites at lines 145, 153, and 271 do not hold `_cost_lock`, but `_record_cost` acquires it before mutating tracker state.
- `cost-lock-has-five-acquisition-sites` — `_cost_lock` is acquired by `with` blocks at lines 71, 83, 89, 105, and 323.
