---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Function: _cost_lock in reasons/llm.py

## `_cost_lock` — Module-level mutex guarding mutable cost statistics

### Purpose

`_cost_lock` is a process-wide, non-reentrant mutex (`threading.Lock()`) that serializes all reads and writes of the module-level `_cost_tracker` dict. It exists because LLM calls in this module can be issued concurrently from multiple threads (e.g., parallel review stages); every invocation mutates shared aggregate counters, so unsynchronized updates would produce lost increments and torn snapshots. The lock also makes `get_cost_summary()` and `format_cost_summary()` return a consistent view rather than observing a half-applied update.

It is deliberately a plain `Lock`, not an `RLock`: no code path in this module re-enters it in the same thread, so the stricter primitive is used.

### Contract

- **Precondition:** Callers of the internal cost helpers do not need to touch the lock themselves; they call `_record_cost`, `reset_cost_tracker`, `get_cost_summary`, `format_cost_summary`, or `invoke_model`, and each acquires the lock internally.
- **Postcondition (per acquired function):** While held, all reads and writes to `_cost_tracker` are atomic with respect to other threads using this lock.
- **Invariants:**
  - Every mutation of `_cost_tracker` in this module occurs inside `with _cost_lock`.
  - The lock is never held across long-running work: `_record_cost` holds it only for dict updates; `get_cost_summary` holds it only for a `copy.deepcopy`; `format_cost_summary` holds it only for string construction; the `finally` in `invoke_model` holds it only for a couple of arithmetic mutations. No subprocess or network call occurs while the lock is held.
  - Because `_record_cost` is called from inside `invoke_model`'s `try` body and the `finally` block runs *after* that body completes, the lock is never acquired twice by the same thread through nesting.
  - `_cost_tracker` maintains a stable schema: top-level keys `calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`, `by_model`; each `by_model[m]` has `calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`.

### Parameters

The lock itself takes no parameters. Its effective "parameters" are the `acquire`/`release` semantics: **no timeout, no reentrancy, and blocking**. A thread waiting to acquire it blocks indefinitely until the holder releases.

### Return Value

`_cost_lock` has no return value. Acquired contexts simply execute their block. The observable "return" is the data protected by the lock: `_cost_tracker` snapshots.

### Algorithm / Walkthrough

The lock is used at five sites:

1. **`reset_cost_tracker()`** — acquires, zeroes every scalar and replaces `by_model` with a fresh dict — atomic reset.
2. **`get_cost_summary()`** — acquires, `import copy` locally, returns `copy.deepcopy(_cost_tracker)`. The deep copy is important: the caller mutates freely without corrupting state, and no shallow reference to the inner `by_model` dicts leaks.
3. **`format_cost_summary()`** — acquires, reads `_cost_tracker`, and builds the human-readable string. Returns `""` inside the lock when `calls == 0`.
4. **`_record_cost(model, input_tokens, output_tokens, cost_usd)`** — acquires, increments aggregate counters, lazily creates the `by_model[model]` record if absent, then increments per-model counters. The lazy-create is why `_record_cost` is the *only* path that can introduce a new `by_model` key.
5. **`invoke_model`'s `finally` block** — acquires after the call completes (success or failure), adds the measured elapsed time to `_cost_tracker["elapsed_seconds"]`, and — only `if model in _cost_tracker["by_model"]` — adds it to the per-model record.

The critical ordering property: `_record_cost` runs inside the `try` body; the elapsed-time update runs in `finally` *after* `_record_cost` has released. There is no nested acquisition.

**Asymmetry worth knowing:** global `elapsed_seconds` is accumulated for *every* `invoke_model` return (including errors and ollama paths), but per-model `elapsed_seconds` is only updated when `by_model[model]` already exists. That means errors and raw-output (ollama, unparsable JSON) calls contribute to the global timer but not to per-model timers.

### Side Effects

- Mutates `_cost_tracker` (and its nested `by_model` entries).
- Blocks calling threads while the lock is held — bounded by short dict/string/copy operations, not I/O.
- Does not perform logging, file I/O, or network I/O itself.

### Error Handling

- The lock cannot raise on acquire/release; `with` guarantees release even if the body raises.
- If `copy.deepcopy` were to fail on unexpected values (it won't for the current numeric/dict schema), the lock would still release.
- `_record_cost` assumes numeric token/cost arguments; a non-numeric value would raise mid-block, but the lock is released by `with` and prior increments remain — so a partially updated aggregate is possible *only* if a caller passes bad types. Nothing in the type system enforces `int`/`float`.
- No timeout or try-acquire behavior: a bug that leaves the lock held (e.g., a future caller wraps an I/O call in `with _cost_lock`) would block forever.

### Usage Patterns

- **Never acquired by external callers.** Callers use the public functions (`get_cost_summary`, `format_cost_summary`, `reset_cost_tracker`) and `invoke_model`; those are safe to call from any thread.
- **Thread-safe read is a snapshot.** `get_cost_summary()` returns a deep copy precisely so downstream code can hold or mutate it without lock discipline.
- **`reset_cost_tracker` is global and racy with active calls.** It's safe (atomic), but a concurrent `invoke_model` will still add its elapsed time to `elapsed_seconds` after the reset in `finally` — a semantic quirk, not a data race.

### Dependencies

- `threading` (stdlib) — `threading.Lock`.
- The protected operation `copy.deepcopy` (stdlib `copy`, imported lazily inside `get_cost_summary`).
- The module-level dict `_cost_tracker` and the functions above.

### Assumptions not enforced by the type system

- Every access to `_cost_tracker` in this module is guarded by `_cost_lock`. Nothing prevents a future contributor from reading it directly.
- No path re-enters the lock in the same thread. `threading.Lock` is not reentrant; a nested `with _cost_lock` in `_record_cost` would deadlock.
- Callers will not hold `_cost_lock` while calling functions that acquire it.
- Token/cost arguments to `_record_cost` are numeric (ints/floats); no validation.
- The lock is only an in-process mutex — it does not coordinate across processes or guard CLI-side output files.

## Topics to Explore

- [function] `reasons/llm.py:_record_cost` — The only path that creates per-model entries; understand incremental updates and lazy initialization.
- [function] `reasons/llm.py:invoke_model` — See global vs per-model `elapsed_seconds` asymmetry, and which paths skip `_record_cost` (ollama, parse failure, errors).
- [file] `tests/test_llm.py` — Tests covering cost tracker reset/summary and likely timeout/error paths.
- [general] `locking-semantics` — Non-reentrant vs reentrant locks, and copy-under-lock snapshot patterns.
- [general] `cost-accounting-sources` — Why Gemini and OpenAI paths record `cost_usd=0.0` while Claude CLI reads `total_cost_usd` from JSON.

## Beliefs

- `cost-lock-guards-all-cost-tracker-access` — Every `_cost_tracker` read/write in `reasons/llm.py` happens while holding `_cost_lock`.
- `cost-lock-is-non-reentrant` — `_cost_lock = threading.Lock()` cannot be re-acquired by the same thread; no current caller nests acquisitions.
- `cost-summary-returns-deep-copy` — `get_cost_summary()` deep-copies `_cost_tracker` under the lock so callers cannot mutate shared state.
- `elapsed-seconds-accumulates-regardless-of-outcome` — The `finally` in `invoke_model` adds elapsed time even when the call raises or when the model isn't recorded in `by_model`.
- `by-model-entry-requires-record-cost` — A per-model entry (including its `elapsed_seconds`) exists only after `_record_cost` runs for that model; ollama and parse-failure paths never create one.
