---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Decide whether adding `parallel` to `review_beliefs` means pipelining batches (each `invoke_model` in a pool) or restructuring to one belief per call.

# Decision: Pipelining batches — `parallel` is a scheduling knob, not a restructuring

**Verdict:** Add `parallel` as *concurrent batches* through a `ThreadPoolExecutor`, keeping exactly one `invoke_model` call per batch. Restructuring to one-belief-per-call is the wrong reading, and — importantly — it's already available as a configuration without touching the architecture.

## The unit of work is already fixed: the batch

`review_beliefs` (`reasons/review.py:216`) is deliberately batch-structured:

- `REVIEW_BATCH_SIZE = 20` (module top of `review.py`) and the `batch_size` parameter define the payload: up to 20 beliefs rendered into one `REVIEW_PROMPT`.
- The loop at `review.py:251` slices `belief_ids` into batches and issues **exactly one** `invoke_model(prompt, model=model, timeout=timeout)` per batch (`review.py:263`).
- The multi-belief contract is baked into both the prompt ("Return one object per belief reviewed, in the same order as presented") and `parse_review_response`, which scans for a JSON *array* and raw-decodes it.

The decisive point: **one-belief-per-call already exists** — it's `batch_size=1`. It's a parameter, not an architecture. Anyone who wants per-belief calls *with* concurrency gets it from `batch_size=1, parallel=N`. Restructuring the function would duplicate a knob that's already there.

## What `parallel` means everywhere else in this repo

Four sibling modules establish the convention with an identical shape:

| Module | Signature | Executor |
|---|---|---|
| `reasons/repair_premises.py:130` | `parallel=0, on_result=None` | `repair_premises.py:151` |
| `reasons/review_justifications.py:113` | `on_batch=None, parallel=0` | `review_justifications.py:153` |
| `reasons/review_premises.py:130` | `parallel=0` | `review_premises.py:172` |
| `reasons/build_wiki.py:532` | `parallel=0` | `build_wiki.py:595` |

In every case: docstring "Number of concurrent workers (0 = sequential)" (`repair_premises.py:140`, `review_premises.py:141`, `build_wiki.py:544`) and `if parallel > 0: with ThreadPoolExecutor(max_workers=parallel) as executor:`. The CLI agrees — `--parallel` is documented as "Number of concurrent LLM workers (default: 0 = sequential)" at `cli.py:4150`, and again at `cli.py:4201`, `4225`, and `4239`. Across all 42 `parallel` references, adding the parameter **never redefines what one LLM call contains** — it only multiplies how many existing units run at once.

`review_justifications.py` is the decisive precedent: it shares `review_beliefs`' `on_batch` callback *and* already has `parallel` — i.e., the codebase has already built "batches through a pool, with a batch callback." Copy that pattern; don't invent a new one.

## `invoke_model` is already concurrency-ready

`invoke_model` (`reasons/llm.py:281`) is safe to call from worker threads:

- `llm.py` imports `threading` and guards the shared cost tracker with a module-level `_cost_lock`; `_record_cost` acquires it on every call. That lock exists *because* the module's authors expected concurrent callers.
- `_invoke_api` constructs a fresh `ChatAnthropic` / `ChatAnthropicVertex` per call — no shared client state.
- CLI models run via subprocesses, and everything is I/O-bound, so `ThreadPoolExecutor` is the right tool (the GIL is released while waiting on the subprocess/network).

Per-batch pipelining therefore requires **zero changes to `llm.py`**.

## Shape of the change

```python
def review_beliefs(nodes, belief_ids=None, model="claude", timeout=300,
                   batch_size=REVIEW_BATCH_SIZE, on_batch=None, parallel=0):
    """...
        parallel: Number of concurrent workers (0 = sequential).
    """
```

- Pre-build all batch payloads, then run the existing sequential loop when `parallel == 0`, or submit one task per batch to `ThreadPoolExecutor(max_workers=parallel)` otherwise.
- Preserve error semantics: the per-batch try/except (`review.py:262–269`) that warns and continues must move inside the worker.
- **Watch the `on_batch` contract.** Today `on_batch(all_results)` fires after each batch with *cumulative* results, in order (`review.py:266–267`). Under a pool, completions arrive out of order — either fire on completion (documenting unordered calls) or buffer to preserve order. Match whatever `review_justifications.py` does.
- Thread the parameter through **both** definitions: the core (`review.py:216`) and the API wrapper (`api.py:4877`), mirroring how `api.py` already passes `parallel=parallel` for other functions (`api.py:4084`, `5032`).

Latency math: 100 beliefs at `batch_size=20` → 5 batches. Sequential = 5× batch latency; `parallel=4` → ~2×. Call count and cost per call are unchanged.

## Why not one-belief-per-call

- It's a `batch_size` decision, not a `parallel` decision — conflating them couples orthogonal knobs.
- 20× the calls means 20× the prompt-preamble overhead, rate-limit pressure, and per-call cost floor that batching was introduced to amortize.
- The multi-belief contract is embedded in `REVIEW_PROMPT` and `parse_review_response`.
- The one legitimate motivation for per-belief calls — isolating failures so one bad batch doesn't lose 20 reviews — is addressed by lowering `batch_size`, and applies independently of `parallel`.

## Gaps in the observations

1. **Executor submit bodies.** We see the `ThreadPoolExecutor(...)` lines but not what's submitted or how `on_batch` fires under parallelism. `review_justifications.py:151–160` is the single most important thing to read before implementing.
2. **api.py ownership.** Which functions own `parallel` at `api.py:4017`, `5001`, `5056`, and what the `api.py:4877` wrapper currently passes.
3. **Search-scope artifacts.** `find_review_cli_wiring` returned 0 matches for "review" even though `api.py:4877` literally contains `def review_beliefs(`; `find_concurrency_patterns` returned 0 despite `ThreadPoolExecutor` at `repair_premises.py:151`. Both null results reflect search scoping, not absence — don't conclude review lacks CLI wiring. `cli.py:2971` and `cli.py:3070` pass `parallel=getattr(args, "parallel", 0)`; confirm whether either is the review path.
4. **The tail of `llm.py`** (the CLI subprocess branch of `invoke_model`, truncated around line 300) — to confirm no shared mutable state on that path.

## Topics to Explore

- [file] `reasons/review_justifications.py` — The closest sibling: combines `on_batch` with `parallel` and a `ThreadPoolExecutor` (lines 113, 151–153); the implementation template, especially its callback ordering under concurrency.
- [file] `reasons/api.py` — Contains the second `review_beliefs` definition (line 4877) and existing `parallel` plumbing (lines 4017, 4084, 5001, 5032, 5056); shows how to thread the new parameter through the API layer.
- [function] `reasons/llm.py:invoke_model` — Verify thread-safety end-to-end, particularly the CLI subprocess branch truncated in the observations (lines ~300–333).
- [file] `reasons/cli.py` — `--parallel` flag definitions (lines 4150–4239) and call sites (2662, 2862, 2971, 3070); determine whether a review subcommand exists and needs the flag added.
- [general] `on-batch-ordering-semantics` — Whether API consumers rely on ordered, cumulative `on_batch` callbacks; this determines whether parallel completions may fire out of order.

## Beliefs

- `parallel-maps-to-threadpool-workers` — In all four sibling modules (`repair_premises.py`, `review_justifications.py`, `review_premises.py`, `build_wiki.py`), `parallel > 0` opens a `ThreadPoolExecutor(max_workers=parallel)` over existing units of work; `parallel` never changes prompt structure or batch composition.
- `review-beliefs-issues-one-llm-call-per-batch` — `review_beliefs` (`review.py:216`) formats up to `batch_size` beliefs into a single prompt and calls `invoke_model` exactly once per batch (`review.py:263`).
- `batch-size-one-enables-one-belief-per-call` — Setting `batch_size=1` already yields one-belief-per-call behavior; `parallel` (scheduling) and `batch_size` (payload) are orthogonal parameters.
- `invoke-model-is-thread-safe-under-concurrency` — `llm.py` guards shared cost state with a `threading.Lock` (`_cost_lock`) and constructs a fresh API client per call, so concurrent invocations from worker threads are safe.
- `on-batch-receives-cumulative-results` — `on_batch` is invoked with the cumulative `all_results` list after each successful batch, in batch order — a contract that parallel execution must consciously preserve or revise.
