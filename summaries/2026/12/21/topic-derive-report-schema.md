---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: The JSON schema and lifecycle of `partial` vs `complete` derive reports.

# The `partial` vs `complete` Derive Report

## The convention in one sentence

Long-running, LLM-heavy CLI commands in this repo write their results to a JSON report file with a top-level `status` field: **`"partial"` reports are checkpoint writes emitted while the run is in flight; `"complete"` is the single final write when the run ends normally.** The status key is the contract — a reader can distinguish a finished, trustworthy record from an in-progress or interrupted one. Derive is the flagship user of the pattern, and review/repair reuse it.

## Where the code lives

- The derive machinery is in `reasons/derive.py`: prompt building (`build_prompt`), parsing the LLM's markdown proposals (`parse_proposals`, hence the `re` import), validation (`validate_proposals`), and application to the network (`apply_proposals`).
- The report writing itself is CLI-level: `_write_derive_report(report_state, status)` in `reasons/cli.py`.
- `reasons_lib/derive.py` and `reasons_lib/report_gated.py` are three-line `from reasons.derive import *` shims — there is exactly **one** implementation. Don't waste time reading the `reasons_lib` copies.

## The JSON schema, as far as the evidence goes

```json
{
  "status": "partial" | "complete",
  "...": "payload assembled from report_state — contents not visible in these observations"
}
```

**Confirmed:** `status` is a top-level key, set in dict literals at `reasons/cli.py:3137` (`"status": "partial",`) and `reasons/cli.py:3191` (`"status": "complete",`). Tests consume the report as a mapping and pin the terminal value: `tests/test_derive.py:959` and `:1012` both assert `report["status"] == "complete"` (as does `tests/test_review.py:560` for the review report).

**Unknown:** every other key. The body of `_write_derive_report` and the shape of `report_state` aren't in the observations, so the payload (rounds, accepted/skipped proposals, stats, timestamps), the output path, and whether partial and complete share a filename can't be stated from this evidence.

## The lifecycle

```
run starts (report_state initialized — site not visible)
      │
      │   build_prompt → LLM call → parse → validate → apply
      │        └──────────┬─────────┴────────┴────────┘
      ▼                   ▼
 [partial]  ← _write_derive_report(report_state, "partial")
              at reasons/cli.py:1781, 1805, 1825, 1835
      │
 exhaust loop (rounds …)
      ├─ saturated          → cli.py:1942
      ├─ hit max rounds     → cli.py:1947
      ▼
 [complete] ← _write_derive_report(report_state, "complete")
              at reasons/cli.py:1957
```

1. **Checkpoint writes (`partial`).** Four call sites — `reasons/cli.py:1781`, `:1805`, `:1825`, `:1835` — sit within ~55 lines of each other, i.e. inside one command flow. That reads as stage-based checkpointing (after the LLM round, after parse, after validate, after apply), but the surrounding lines aren't in the observations, so which stage triggers which write is a hypothesis.
2. **Termination (`complete`).** The exhaust loop exits one of two ways — saturation (`cli.py:1942`) or the round cap (`cli.py:1947`) — and ten lines later, `cli.py:1957` writes the final `"complete"` report.
3. **Verification.** `tests/test_derive.py:959`/`:1012` pin the end state.

Two consequences worth internalizing:

- **`complete` ≠ saturated.** Both exit conditions produce the same status. It answers *"did the run finish?"*, not *"did it converge?"* — the payload presumably distinguishes them, but that's unverified.
- **Crash safety is implicit.** If the process dies before line 1957, whatever is on disk still says `"partial"` — an interrupted run leaves an honest, parseable artifact instead of a silently truncated one.

## The same convention, wired differently, in review/repair

- `reasons/cli.py:2736` and `:2961` wire `on_batch = lambda results: _write_report(results, "partial")`; `:3062` wires `on_result` identically. The API layer fires these callbacks as batches finish (`reasons/api.py:5589` documents callbacks invoked as "each batch/cluster completes").
- Finals: `_build_report(reviews, "complete")` at `cli.py:2785` and `:3005` (the latter takes extra arguments), and `_write_report(repairs, "complete")` at `:3105`.
- `tests/test_review.py:566-567` states the semantics outright: *"on_batch callback writes partial report after each batch."*

So derive writes partials **inline at stage checkpoints**, while review/repair write them **via API-level callbacks per batch**. Both share the status envelope, but `_write_derive_report` and `_write_report`/`_build_report` may carry different payloads.

## Disambiguation: "partial"s that are *not* report status

The grep hits include several look-alikes — don't conflate them:

- `reasons/verify.py:25` — "PARTIAL" is a **per-belief verification verdict** ("the source partially supports the claim but key details differ"). `reasons/cli.py:2566-2602` buckets reviewed beliefs into `confirmed / stale / partial / inconclusive`; that `partial` is a belief verdict, not a report status.
- `reasons/ask.py:38, 67, 91` — prompt copy ("Do NOT attempt a partial or speculative answer").
- `tests/test_derive.py:626` (`test_jaccard_partial`) — partial string overlap in the `_jaccard` similarity helper used for proposal dedup.
- `tests/test_api.py:776` — a `partial.db` fixture filename.

## What the observations can't answer

1. The full payload schema — requires reading `_write_derive_report`'s body.
2. The output path, and whether partial/complete overwrite the same file.
3. Whether anything *reads* partial reports (resume, polling, a status command) or they exist purely as crash artifacts.
4. The test bodies at `tests/test_derive.py:959`/`:1012` — past the 600-line read window of a 1100-line file; they'd show the expected keys and how the report is loaded.
5. Which functions contain the dict literals at `cli.py:3137`/`:3191` — and note a grepping blind spot: these greps matched the *literals* `"partial"`/`"complete"`, so any call site passing a status **variable** (e.g. `_write_derive_report(report_state, final_status)`) would be invisible to them. There may be more lifecycle write sites than the greps reveal.

## Topics to Explore

- [function] `reasons/cli.py:_write_derive_report` — The single writer for derive reports; its body reveals the full JSON key set, output path, and how `report_state` is serialized.
- [file] `reasons/cli.py` — Lines ~1750–1970 hold the derive/exhaust flow: which stage triggers each partial write at 1781/1805/1825/1835, and how both exit conditions (1942/1947) funnel into the complete write at 1957.
- [file] `tests/test_derive.py` — Lines ~900–1100 (beyond the read window) contain the report tests asserting `report["status"] == "complete"`; they'll show the expected schema and how the report is loaded.
- [function] `reasons/cli.py:_write_report` — The review/repair counterpart invoked by `on_batch`/`on_result`; comparing it with `_write_derive_report` tells you whether partial/complete is a shared envelope or two distinct schemas.
- [general] `report-consumers` — Search for readers of the report file (status/resume/poll commands) to learn whether `partial` reports drive recovery workflows or exist purely as crash artifacts.

## Beliefs

- `derive-report-has-status-field` — Every derive report object carries a top-level `status` key set to either `"partial"` or `"complete"` (set at `reasons/cli.py:3137` and `:3191`; asserted at `tests/test_derive.py:959` and `:1012`).
- `derive-command-produces-partial-checkpoints-before-complete` — The derive flow contains four partial-write call sites (`reasons/cli.py:1781`, `:1805`, `:1825`, `:1835`) that precede the single complete write at `reasons/cli.py:1957`.
- `exhaust-termination-causes-complete-report` — The complete derive report is written only after the exhaust loop ends, either by saturation (`reasons/cli.py:1942`) or by hitting max rounds (`:1947`); `"complete"` means the run finished, not that it saturated.
- `on-batch-callback-produces-partial-report` — In review/repair commands, the `on_batch`/`on_result` callbacks write a `"partial"` report after each processed batch (`reasons/cli.py:2736`, `:2961`, `:3062`; pinned by `tests/test_review.py:566-567`).
- `report-status-is-distinct-from-verify-verdicts` — Report `status: "partial"` is unrelated to the per-belief verification verdict "PARTIAL" (`reasons/verify.py:25`), which is one of four review buckets at `reasons/cli.py:2566`.
