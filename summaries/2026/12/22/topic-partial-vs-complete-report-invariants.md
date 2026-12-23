---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: How `_build_report` and `on_batch` interact with early returns and API crashes, and what consumers of the JSON report should assume about `status` and `total_derived`.

# How `_build_report` and `on_batch` interact with early returns and crashes

## A caveat first: `_build_report` was not found

The symbol lookup for `_build_report` returned **zero definitions** (`locate_build_report_definition.count: 0`). So I cannot quote its body, and some of what follows is reconstruction from call sites. What the greps did surface is the actual report-writing machinery:

- `reasons/cli.py:2723` — an initial report dict containing `"total_derived": None`
- `reasons/cli.py:2736` and `reasons/cli.py:2961` — `on_batch = (lambda results: _write_report(results, "partial")) if write_report else None`
- `reasons/cli.py:3133` — a third command defines a named `def on_batch(results):` (body not in the observations)

So the function persisting the JSON appears to be `_write_report` (plus whatever the named closure at 3133 calls). The "build report" step the question refers to is most plausibly the in-memory dict construction at `cli.py:2723`.

## The wiring: three layers

1. **CLI** builds an initial report dict with `total_derived: None` (`cli.py:2723`), then wires `on_batch` to a partial-writer — but only when `write_report` is truthy (`cli.py:2736`, `2961`). Otherwise `on_batch` is `None`, and every call site guards with `if on_batch is not None`, so no snapshots are written at all.
2. **API wrappers** (`reasons/api.py:4887`, `5000`, `5055`) accept `on_batch: Callable | None = None` and thread it down unchanged (`4967`, `5031`, `5131`). They do **not** enrich the callback payload.
3. **Review modules** invoke `on_batch(all_results)` after each batch (`review.py:266-267`; `review_justifications.py:167-168, 178-179`; `review_premises.py:186-187, 197-198`; `propose_update.py:326-327`).

Two contract details matter for consumers. First, the callback receives the **accumulated** `all_results`, not a per-batch delta — the docstrings say "Callback(all_results) after each batch" (`review_justifications.py:123`, `review_premises.py:140`). Each partial write is a self-contained snapshot. Second, the API computes the denominator *before* delegating (`api.py:4913`, `total_derived = len(all_derived)`, which precedes the `on_batch` pass-through at `4967`) but never passes it to the callback — so partial reports can show "N reviewed" but never "N of M".

## Early returns: callback coverage differs by module

Count the call sites:

| Module | `on_batch` call sites |
|---|---|
| `reasons/review.py` | one (`266-267`) |
| `reasons/propose_update.py` | one (`326-327`) |
| `reasons/review_justifications.py` | two (`167-168`, `178-179`) |
| `reasons/review_premises.py` | two (`186-187`, `197-198`) |

The dual-site modules fire the callback on some additional path the single-site modules don't cover. The identical 11-line spacing between the paired sites in both dual-site modules strongly suggests one site in the per-batch loop and one on an early-exit path (either a "nothing to review" pre-loop return or a caught-error return). The observations don't include the function bodies, so which site is which is unconfirmed — but the consumer-visible consequence is concrete: **whether an early return flushes a partial report to disk depends on which review module the command uses.** For `review.py`/`propose_update.py`, an early return before the loop fires no callback at all; the only write would be the CLI's final one after the call returns.

## API crashes: checkpoint semantics, not a transaction

No `try/except` appears anywhere in the observed code around the batch loops, so the default assumption is that a provider exception **propagates**: the loop aborts, that batch's `on_batch` never fires, and the CLI's post-call lines — the print at `cli.py:2780`, the merge `report["total_derived"] = result["total_derived"]` at `cli.py:2786`, and the implied final write — never execute. What's left on disk is the last completed batch's `"partial"` snapshot, with `total_derived` still `null` (from the `None` default at `2723`; `2786` is the only observed assignment).

Note also that the initial dict at `2723` appears to be in-memory only — no initial disk write is observed. A crash during the *first* batch may therefore leave **no file at all** (or a stale file from a previous run). File existence does not imply completed work.

## What consumers should assume

| On-disk state | `status` | `total_derived` | Consumer takeaway |
|---|---|---|---|
| After each completed batch | `"partial"` | `null` | Lower bound on reviewed results; run may be live, crashed, or killed |
| Crash/kill mid-run | `"partial"` | `null` | Terminal, but **indistinguishable from mid-run by content alone** |
| Early return (dual-site modules) | `"partial"` flush, then final | `null` → `int` | Normal return; CLI fills the denominator afterward |
| Successful completion | final (value **unobserved**) | `int` | Authoritative |

Key assumptions:

- **`"partial"` is a progress marker, not an error marker.** It is written after *every* batch (`cli.py:2736`, `2961`). The file alone cannot tell you whether the run is in flight, crashed, or finished-but-died-before-the-final-write; check process liveness or mtime.
- **`total_derived == null` is the reliable incompleteness signal** — more reliable than `status`, whose final value never appears in the observations. Non-null implies the API call returned normally and `cli.py:2786` executed.
- **`total_derived` is a scope count, not a progress count**: `len(all_derived)` (`api.py:4913`), the denominator in "Reviewed X of Y" (`cli.py:2780`). When present it's an `int` per the API docstring (`api.py:4899`); `tests/test_review.py:608` confirms it appears in the final report.
- **Don't conflate** with `derive.py`'s `total_derived` (`derive.py:546`, `568`, displayed at `cli.py:1723`) — same key, different producer (prompt-building stats).

## What the observations can't answer

- The body of `_write_report` (and whether `_build_report` exists under another name or inline at `cli.py:2723`).
- The three CLI command bodies (`cli.py` ~2700–2800, ~2950–3000, ~3130–3160): the final status string, whether the final write is unconditional, and whether exceptions around the API call are handled.
- Which of the paired `on_batch` sites in `review_justifications.py`/`review_premises.py` is the early-return flush, and whether provider crashes are caught or propagate.
- Whether the API wrappers at `api.py:5000` and `5055` return `total_derived` (only the first wrapper's return at `4990` is observed) — if not, the second and third CLI commands may never populate it.

## Topics to Explore

- [function] `reasons/cli.py:_write_report` — The actual serializer behind the "partial" snapshots; its body determines overwrite semantics, whether the shared report dict (with `total_derived: None`) is what lands on disk mid-run, and what the final status string is.
- [file] `reasons/cli.py` — The three command bodies spanning ~2700–3160: how each wires `on_batch`, whether the final write is unconditional after the API call, and how each handles exceptions.
- [file] `reasons/review_justifications.py` — The dual `on_batch` call sites (167/178) versus `review.py`'s single site (266): pinpoint which site is the early-return flush and whether LLM provider crashes propagate or are converted to early returns.
- [file] `reasons/api.py` — The three `on_batch`-accepting wrappers (4887, 5000, 5055): confirm which return `total_derived` and whether the denominator could be threaded into the callback payload.
- [general] `crash-consistency-contract` — Whether `"partial"` + null `total_derived` should be pinned as a documented, tested contract for downstream tooling (`tests/test_review.py:608` asserts presence of the key, not its value or the status semantics).

## Beliefs

- `partial-report-has-null-total-derived` — Every report written via the `on_batch` callback has `"status": "partial"` and `"total_derived": null`, because `cli.py:2723` initializes it to `None` and only `cli.py:2786` — executed after the API call returns — assigns the real count.
- `api-crash-prevents-final-report-write` — An exception raised during a review batch leaves the JSON report frozen at the last completed batch's "partial" snapshot; the post-call lines (`cli.py:2780`, `2786`, and the final write) never execute.
- `total-derived-counts-scope-not-progress` — In the review report, `total_derived` is the number of derived beliefs in scope (`len(all_derived)`, `api.py:4913`) — the denominator in "Reviewed X of Y" (`cli.py:2780`) — not the number actually reviewed.
- `on_batch-receives-accumulated-results` — The `on_batch` callback receives the accumulated `all_results` snapshot rather than per-batch deltas (`review.py:267`; docstrings at `review_justifications.py:123` and `review_premises.py:140`), so each partial report is self-contained.
- `on_batch-early-return-coverage-varies-by-module` — `review_justifications.py` and `review_premises.py` invoke `on_batch` at two points (167/178 and 186/197) while `review.py` and `propose_update.py` invoke it at one (266, 326), so whether an early return flushes a partial report depends on which review module a command uses.
