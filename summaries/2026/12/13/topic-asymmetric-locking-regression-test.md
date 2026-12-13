---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Add a concurrency test where one thread writes cost under `_cost_lock` and another reports cost; assert readers never see partial or inconsistent cost state.

# Adding a Concurrency Test for `_cost_lock`

## Where the state lives

The cost tracker is module-level state in `reasons/llm.py` (the shim `reasons_lib/llm.py` just re-exports it):

- `_cost_lock = threading.Lock()` — `reasons/llm.py:57`
- `reset_cost_tracker()` — `reasons/llm.py:69`, acquires the lock at `line 71`
- `get_cost_summary() -> dict` — `reasons/llm.py:80`, acquires the lock at `line 83`
- `format_cost_summary() -> str` — `reasons/llm.py:87`, acquires the lock at `line 89`
- `_record_cost(model, input_tokens, output_tokens, cost_usd)` — `reasons/llm.py:103`, acquires the lock at `line 105`
- One more lock acquisition at `reasons/llm.py:323` (likely a CLI reporting path).

The key architectural invariant is: **every read and every write of the accumulators takes the same `_cost_lock`.** If a reader sees any snapshot taken while the writer is mid-update, then either the writer is updating fields outside the lock, or the reader is reading fields outside the lock. There are currently **zero** concurrency tests in the repo — the `threading|Thread|Barrier|Event|concurrent` sweep returned `total_count: 0`.

## What "partial or inconsistent state" means here

`_record_cost("claude", 100, 50, 0.01)` almost certainly mutates several correlated fields in one critical section (calls counter, input/output token totals, total cost, per-model sub-dicts). A torn read is one where, for example, `calls` has been incremented but `total_cost_usd` has not yet been. The right assertion is therefore a **cross-field invariant**, not a per-field range check:

> For every snapshot returned by `get_cost_summary()` during the run, the caller must observe some integer `k` such that `calls == k`, `input_tokens == k * 100`, `output_tokens == k * 50`, and `total_cost_usd ≈ k * 0.01`.

If the lock is doing its job, `k` ranges monotonically from `0` to `n_writes`. If the lock is incomplete (e.g. the writer bumps `calls` outside the lock, or the reader reads `calls` and `total_cost_usd` in separate lock acquisitions), one of these equalities will fail.

The exact key names (`total_cost_usd`, `input_tokens`, …) are not present in the observations — only `"calls"` is confirmed at `tests/test_llm.py:429`. Confirm the full shape at `reasons/llm.py:80` before writing the final assertions.

## Test skeleton

Place it in `tests/test_llm.py` (the module already imports `_record_cost`, `get_cost_summary`, `reset_cost_tracker` at lines 15–18, and `pytest` at line 6). A new `TestCostConcurrency` class fits alongside the existing `TestFormat*`/summary tests around lines 427–466.

```python
import threading

def test_get_cost_summary_never_sees_partial_state():
    reset_cost_tracker()
    n_writes   = 5000
    per_in, per_out, per_cost = 100, 50, 0.01

    errors    = []
    start     = threading.Barrier(2)
    writer_ok = threading.Event()

    def writer():
        try:
            start.wait()
            for _ in range(n_writes):
                # Writes under _cost_lock (line 105)
                _record_cost("claude", per_in, per_out, per_cost)
        except BaseException as exc:
            errors.append(exc)
        finally:
            writer_ok.set()

    def reader():
        try:
            start.wait()
            last_calls = 0
            while True:
                s = get_cost_summary()          # lock at line 83
                calls = s["calls"]

                # 1. Monotonic — no torn/backwards snapshots
                assert calls >= last_calls, "calls went backwards"

                # 2. Cross-field consistency — proves the update is atomic
                assert s["input_tokens"]  == calls * per_in
                assert s["output_tokens"] == calls * per_out
                assert s["total_cost_usd"] == pytest.approx(
                    calls * per_cost, rel=1e-9, abs=1e-12
                )
                # 3. per-model view (verify key name in impl before using)
                # pm = s["by_model"]["claude"]
                # assert pm["calls"] == calls

                last_calls = calls
                if writer_ok.is_set() and calls == n_writes:
                    return
        except BaseException as exc:
            errors.append(exc)

    t_w = threading.Thread(target=writer, name="cost-writer")
    t_r = threading.Thread(target=reader, name="cost-reader")
    t_w.start(); t_r.start()
    t_w.join(timeout=30); t_r.join(timeout=30)

    assert not t_w.is_alive() and not t_r.is_alive(), "threads did not finish"
    assert errors == [], errors

    final = get_cost_summary()
    assert final["calls"] == n_writes
```

### Why each piece matters

- **`threading.Barrier(2)`** — forces both threads to enter the contended region at the same instant so the reader genuinely races the writer. Without it, one thread usually completes before the other starts and the lock is never exercised.
- **`n_writes = 5000`** — enough iterations that `get_cost_summary()` will be blocked on the lock many times. `_record_cost` is cheap, so this still finishes in well under a second.
- **`writer_ok` Event** — the reader knows when the writer has stopped and it can stop looping. Without it you'd need a timeout loop.
- **Cross-field assertions** — the point of the test. If `_record_cost` ever mutated `calls` and `total_cost_usd` under **separate** lock acquisitions (or not at all), the reader would eventually observe `calls == k` and `total_cost_usd ≈ (k-1) * 0.01` and fail the `approx` check.
- **`reset_cost_tracker()` first** — cost state is process-global; this isolates the test from earlier tests in the same module.
- **Assertions collected in `errors`** — pytest's `assert` inside a thread doesn't fail the test, so exceptions must be re-raised in the main thread.

### Optional adversarial variant

If you want to prove the reader's lock is what protects *it* (not just that the writer happens to be fast), patch `_record_cost` to acquire `_cost_lock`, update `calls`, `time.sleep(0.001)`, then update `total_cost_usd`. The same reader assertions must still pass — only the lock taken by `get_cost_summary` prevents a torn view in that scenario. That variant tests the reader's lock scope; the base test above tests the combined guarantee.

### Coverage gaps in the observations

- The exact keys of the dict returned by `get_cost_summary()` at `reasons/llm.py:80` are not shown. Only `"calls"` is confirmed (via `tests/test_llm.py:429`). Read lines 80–110 of `reasons/llm.py` before finalizing assertions.
- The purpose of the lock acquisition at `reasons/llm.py:323` is unknown; presumably a CLI summary path. If it also reads the accumulators, consider running `format_cost_summary()` in a second reader thread to widen coverage.

## Topics to Explore

- [file] `reasons/llm.py` — Contains `_cost_lock` (line 57), `_record_cost` (line 103), `get_cost_summary` (line 80); needed to confirm exact summary dict keys and lock scope
- [function] `reasons/llm.py:_record_cost` — The only writer; verify every field it mutates happens inside the `with _cost_lock:` block at line 105
- [function] `reasons/llm.py:get_cost_summary` — The reader; verify it reads every field it returns inside the same `_cost_lock` block at line 83
- [file] `tests/test_llm.py` — Existing summary/format tests at lines 427–466 show the current expectation of summary keys; nearby is the natural home for the new test
- [general] `pytest-threaded-race-tests` — Patterns for deterministic thread tests (Barrier vs Event vs concurrent.futures) so the assertion can't pass by race luck

## Beliefs

- `_cost_lock-is-a-module-level-lock` — `_cost_lock` is instantiated as `threading.Lock()` at `reasons/llm.py:57` and shared by every cost-touching function in the module
- `_record_cost-holds-_cost_lock-for-all-mutations` — All state mutations performed by `_record_cost` occur inside `with _cost_lock:` at `reasons/llm.py:105`
- `get_cost_summary-holds-_cost_lock-for-all-reads` — `get_cost_summary` acquires the same lock (line 83) before reading, so a snapshot cannot interleave with an in-progress write
- `get_cost_summary-produces-calls-key` — The dict returned by `get_cost_summary` includes a `calls` key (verified by `tests/test_llm.py:429`)
- `no-concurrency-tests-exist` — A `threading|Thread|Barrier|Event|concurrent` scan over the test tree returned zero matches, so this is a genuinely new test class
- `_record_cost-has-signature-model-input-output-cost` — `_record_cost(model: str, input_tokens: int, output_tokens: int, cost_usd: float)` at `reasons/llm.py:103`
