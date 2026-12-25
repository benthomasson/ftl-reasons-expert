---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Design note / test gap around `on_batch` seeing out-of-order batch results; a common source of subtle caller bugs.

# The `on_batch` Out-of-Order Gap

## What `on_batch` actually is

First, a structural fact that frames everything: `on_batch` is **never defined as a symbol anywhere** — the definition lookup returned zero results. It exists only as a keyword parameter threaded through four batched LLM-review pipelines, plus the API and CLI layers that wrap them:

| Pipeline | Signature | `on_batch` call sites |
|---|---|---|
| `propose_update` | `reasons/propose_update.py:292` | 326–327 (one) |
| `review` | `reasons/review.py:217` | 266–267 (one) |
| `review_justifications` | `reasons/review_justifications.py:113` | 167–168 **and** 178–179 (two) |
| `review_premises` | `reasons/review_premises.py:129` | 186–187 **and** 197–198 (two) |

Every call site follows the identical bare pattern:

```python
if on_batch is not None:
    on_batch(all_results)
```

The payload is always a variable named `all_results`, and the only documentation of the parameter is two one-line docstring entries: "Optional callback after each batch" (`review_justifications.py:123`) and "Callback(all_results) after each batch" (`review_premises.py:140`). Nothing states whether `all_results` is cumulative-so-far or per-batch, whether callbacks fire in batch order, or what happens if the callback raises.

## The chain that makes this an external contract

`on_batch` isn't an internal implementation detail — it's exposed to callers at two levels:

- **Public API**: three functions in `reasons/api.py` accept `on_batch: Callable | None = None` (lines 4887, 5000, 5055) and forward it into the pipelines (4967, 5031, 5131). Per CLAUDE.md, `api.py` is the functional API "for CLI + LangGraph" — so third-party consumers write against this contract.
- **CLI**: `reasons/cli.py` binds it three times — two lambdas writing partial reports (`cli.py:2736`, `cli.py:2961`: `lambda results: _write_report(results, "partial")`, passed at 2748 and 2970) and one named `def on_batch(results):` at `cli.py:3133` (passed at 3149), likely a progress callback.

## Why out-of-order results are plausible

The concrete signal: `review_justifications.py:113` is the **only** `on_batch`-bearing signature that also takes a `parallel=0` parameter. Any concurrency in that path makes batch *completion* order nondeterministic — and notably, it's one of the two pipelines with **dual** call sites (167–168, 178–179), consistent with separate sequential and parallel branches that may have different callback behavior. `review_premises.py` mirrors the dual-site pattern (186–187, 197–198), while `propose_update.py` and `review.py` each have a single site.

## The gap, evidenced by three empty searches

1. **No ordering contract in code.** Searching for `out.of.order|unordered|ordering` across the codebase returned zero matches. No comment or docstring anywhere addresses callback ordering.
2. **No prose documentation.** The docs search for `on_batch` returned zero matches. CLAUDE.md has an entire "Design Decisions" section (SQLite, BFS propagation, entrenchment scoring, tool-name ablation) but never mentions the batching callback.
3. **No visible tests.** CLAUDE.md's test inventory lists nothing for the review/propose_update batching machinery. Caveat: that inventory is demonstrably stale — it also omits `tests/test_pubsub.py`, which exists at 347 lines — so absence from the list isn't proof. But nothing in the gathered evidence shows any test exercising `on_batch`, let alone asserting ordering invariants.

## The contrast case: `pubsub.py` shows the house standard

`reasons/pubsub.py` is what a callback contract looks like when done deliberately, and the comparison makes the gap stark:

- Its module docstring documents **when** events fire ("after each _with_network write transaction completes (after save)") and an **atomicity guarantee** ("Events are never emitted for intermediate cascade states — only the final stable state is visible").
- It names its callback type (`Subscriber = Callable[[list[ChangeEvent]], None]`) with a typed payload (`ChangeEvent`).
- It documents and implements **exception isolation**: `publish()` catches each subscriber's exceptions ("logged but do not propagate"). The observed `on_batch(all_results)` call sites show no visible try/except — a raising callback may abort the whole review run, though we'd need the surrounding lines to confirm.
- It has a dedicated test suite covering dispatch, db-scoping, and subscriber failure isolation.

`on_batch` has none of these four properties.

## How the caller bugs actually manifest

This is why the topic calls it "a common source of subtle caller bugs" — the failures are silent, not loud:

- The partial-report lambdas (`cli.py:2736`, `2961`) write a user-visible file after each batch. If `all_results` is cumulative-so-far and batch 3 completes before batch 2, the partial report silently **omits** batch 2's rows — a file that looks plausible but is incomplete. If `_write_report` appends rather than overwrites, you get interleaved, duplicated, or non-monotonic sections instead.
- Callers computing deltas ("what's new since last callback") or progress counters ("N of M reviewed" — plausibly `cli.py:3133`) will misattribute or double-count under reordering.
- Because the ordering contract is unspecified, every consumer — including external LangGraph callers via `api.py` — fills the vacuum with the most convenient assumption: "in order."

The fix is cheap: define the contract once (named callback type, "called with all results completed so far, in unspecified order; final call includes everything; exceptions propagate/isolate — pick one"), then test order-*independent* invariants: cumulative superset growth across calls, and final-call completeness, with a deterministic fake forcing out-of-order completion in the `parallel` path.

## What the observations cannot tell us

Being honest about the limits of what was gathered:

- Whether `all_results` is cumulative or per-batch — the name and `review_premises.py:140`'s docstring suggest cumulative, but that's inference from a signature, not a read loop body.
- What the second call sites (`review_justifications.py:178–179`, `review_premises.py:197–198`) correspond to — per-batch + final flush, or sequential vs. parallel branch.
- Whether `_write_report` in `cli.py` overwrites or appends — the main determinant of how ordering bugs appear.
- The payload element type (`Callable | None` at `api.py:4887` says nothing about the list contents).
- Whether `parallel > 0` invokes `on_batch` concurrently from worker threads — a thread-safety question on top of the ordering one.

---

## Topics to Explore

- [file] `reasons/review_justifications.py` — The only pipeline with a `parallel` parameter and dual `on_batch` call sites; reading the loop reveals whether parallel completion can invoke callbacks out of order or concurrently.
- [function] `reasons/cli.py:_write_report` — The consumer behind the "partial" report lambdas at `cli.py:2736`/`2961`; overwrite-vs-append determines how ordering nondeterminism corrupts output.
- [file] `reasons/pubsub.py` — The house exemplar for callback contracts: named `Subscriber` type, documented delivery semantics, exception isolation in `publish` — a template for formalizing `on_batch`.
- [file] `reasons/review_premises.py` — Mirrors the dual call-site pattern; comparing it with `review_justifications.py` clarifies whether two sites mean "per-batch + final flush" or "sequential vs. parallel branch."
- [general] `order-independent-callback-tests` — Patterns for testing callbacks without asserting exact order: cumulative-superset invariants, fake recorders, and deterministic fakes that force out-of-order completion.

## Beliefs

- `on_batch-ordering-is-undocumented` — No comment, docstring, or documentation file in the codebase specifies when or in what order `on_batch` fires; searches for "out.of.order|unordered|ordering" and for `on_batch` in docs both returned zero matches.
- `on_batch-receives-all_results` — Every observed `on_batch` invocation passes a variable named `all_results` (e.g., `reasons/propose_update.py:327`, `reasons/review.py:267`), and the only parameter docstring describing the payload calls it `Callback(all_results) after each batch` (`reasons/review_premises.py:140`) — no docstring describes a per-batch delta.
- `review_justifications-is-the-only-parallel-pipeline` — `reasons/review_justifications.py:113` is the only `on_batch`-bearing pipeline signature that also exposes a `parallel` parameter, making it the sole place where batch completion order is plausibly configurable.
- `cli-on_batch-writes-partial-reports` — `reasons/cli.py` binds `on_batch` to `_write_report(results, "partial")` at lines 2736 and 2961, so any callback nondeterminism surfaces in user-visible partial report files.
- `pubsub-isolates-subscriber-exceptions` — `reasons/pubsub.py`'s `publish` catches and logs subscriber exceptions so one failing subscriber cannot abort a write transaction; no equivalent exception-isolation guarantee is documented or visible at any `on_batch(all_results)` call site.
