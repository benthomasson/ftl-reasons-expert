---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Search the repo for all `on_batch` callers, since the provided callback pattern did not include `on_batch`.

# Searching for `on_batch` Callers

## TL;DR

`on_batch` is an **optional, per-batch progress callback** threaded through the reasons pipeline. The search found **40 matches across 6 files**, which fall cleanly into three roles: four worker modules that *define and fire* the callback, an `api.py` layer that *forwards* it, and `cli.py` as the **only place that actually constructs callback implementations**. Notably, the search also explains why "the provided callback pattern did not include `on_batch`": there are **zero documentation matches** and **zero formal symbol definitions** — it exists purely as a keyword parameter with a `None` default, invisible to any interface-based or docs-based discovery.

## The Invocation Convention

Every producer uses the identical, guarded pattern:

```python
if on_batch is not None:
    on_batch(all_results)
```

Two details matter:

1. **Always guarded** — every fire site is preceded by a `None` check, so the callback is strictly optional.
2. **Cumulative payload** — the callback receives `all_results`, the *accumulated* list so far, not just the batch just processed. Both docstrings that mention it confirm this: `reasons/review_justifications.py:123` ("Optional callback after each batch") and `reasons/review_premises.py:140` ("Callback(all_results) after each batch").

## Role Breakdown

### Producers (define the parameter and fire it)

| Module | Parameter | Fire sites |
|---|---|---|
| `reasons/propose_update.py` | line 292 | 326–327 (once) |
| `reasons/review.py` | line 217 | 266–267 (once) |
| `reasons/review_justifications.py` | line 113 | 167–168 **and** 178–179 (twice) |
| `reasons/review_premises.py` | line 129 | 186–187 **and** 197–198 (twice) |

The doubled fire sites in `review_justifications.py` and `review_premises.py` most likely cover the batch loop *plus a post-loop flush* for a final partial batch — but the grep lines don't include surrounding control flow, so that's a hypothesis, not a confirmed fact. Also worth noting: `propose_update.py` and `review.py` have no docstring matches for `on_batch` while the two `review_*` files document it, consistent with the callback being retrofitted or inconsistently documented.

### Forwarding layer: `reasons/api.py`

Three wrappers accept `on_batch: Callable | None = None` (lines 4887, 5000, 5055) and forward it unchanged (lines 4967, 5031, 5131). `api.py` never fires or constructs the callback itself — it's pure pass-through.

### Terminal callers: `reasons/cli.py`

The only place concrete callbacks are built:

- **Lines 2736 and 2961**: `on_batch = (lambda results: _write_report(results, "partial")) if write_report else None` — checkpoint reporting gated on a `write_report` flag, passed at 2748 and 2970. The `"partial"` label strongly suggests the purpose: persist intermediate results after each batch so a long-running LLM job doesn't lose completed work on interruption.
- **Line 3133**: a named `def on_batch(results):` (body not captured), passed at 3149.

## What the Search Rules Out

- `find_symbol_on_batch` returned **zero definitions** — `on_batch` is not a class method or module-level function anywhere. It lives only in function signatures (plus one local function at `cli.py:3133`).
- The broader `def on_` sweep found only `cli.py:3133` — there is **no `on_*` callback family**; `on_batch` is the entire family.
- Zero doc matches — the callback is undocumented outside two docstrings, which directly explains why it was missing from the originally provided callback pattern.

## Gaps in These Observations

1. **Enclosing function names are missing.** Grep matched only lines *containing* `on_batch`, so the `def` lines for the four workers and three API wrappers weren't captured — I can't name which function in `review.py` owns line 217.
2. **Call targets are invisible.** `cli.py:2748/2970/3149` and `api.py:4967/5031/5131` show the argument but not the function being called (it's on a neighboring line). The assumed chain *CLI → api.py → workers* is inferred from structure, not confirmed — and the arithmetic is suspicious: **3 CLI sites and 3 API wrappers, but 4 producers**. Either one producer is reached without `api.py`, or one CLI site calls a worker directly.
3. **Control flow at the double-fire sites** (`review_justifications.py:167–179`, `review_premises.py:186–198`) needs surrounding lines to confirm the flush hypothesis.
4. **Bodies of `cli.py:3133`'s named callback and `_write_report`** are unknown.

## Topics to Explore

- [file] `reasons/api.py` — Read around lines 4887, 5000, and 5055 to identify the three wrapper functions and their forwarding targets, completing the CLI→API→worker call graph.
- [file] `reasons/review_premises.py` — Inspect the loop between lines 129–198 to confirm whether the second `on_batch` call (197–198) is a post-loop flush of the final partial batch; mirror the check in `review_justifications.py`.
- [function] `reasons/cli.py:_write_report` — Both lambda callbacks delegate here with `"partial"`; its behavior determines what gets checkpointed mid-run and how it differs from the final report.
- [general] `callback-call-graph` — Trace the actual call targets at `cli.py:2748`, `2970`, and `3149` to resolve the 3-CLI-sites vs. 4-producers mismatch.
- [general] `batch-boundary-semantics` — Determine whether `on_batch` fires strictly per `batch_size` or also at other boundaries, and whether any caller assumes per-batch deltas rather than cumulative results.

## Beliefs

- `on_batch-is-optional-guarded-parameter` — Every producer declares `on_batch=None` by default and guards each invocation with `if on_batch is not None:`.
- `on_batch-receives-cumulative-results` — The callback is always invoked as `on_batch(all_results)`, passing the accumulated result list, never just the current batch.
- `cli-on_batch-produces-partial-reports` — The lambda callbacks at `cli.py:2736` and `2961` call `_write_report(results, "partial")` after each batch, checkpointing long-running jobs.
- `api-py-forwards-on_batch-without-invoking` — `reasons/api.py` only accepts (lines 4887, 5000, 5055) and forwards (4967, 5031, 5131) `on_batch`; it never fires or constructs it.
- `on_batch-lacks-formal-interface` — `on_batch` has no class or module-level definition and no documentation; it exists only as function parameters plus one local function at `cli.py:3133`.
