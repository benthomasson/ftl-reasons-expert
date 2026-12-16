---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: How the `FOUND`/`FOUND ELSEWHERE`/`MISSING`/`UNRESOLVED` statuses feed into review, repair, and downstream trust decisions in this system.

## What the observations establish

The only concrete status logic shown is in `reasons/check_quotes.py` and `reasons/cli.py`. The `reasons_lib/*` files for review, repair, report gating, and verify are only re-export shims, so their implementations are not visible in these observations.

### Status production

- `reasons/check_quotes.py` defines the status strings and the full status tuple:
  - `FOUND_ELSEWHERE = "FOUND ELSEWHERE"` at line 45
  - `UNRESOLVED = "UNRESOLVED"` at line 47
  - `STATUSES = (FOUND, FOUND_ELSEWHERE, MISSING, UNRESOLVED)` at line 49
- The comments describe the semantics:
  - `FOUND ELSEWHERE` means “not within the pinned lines, but elsewhere in the file” (`reasons/check_quotes.py:32`), with further wording at line 271.
  - `UNRESOLVED` means “no source of the node resolves to a file” (`reasons/check_quotes.py:34`).
- `reasons/check_quotes.py:377` assigns `UNRESOLVED` to a quote with `"source": None`, confirming that source resolution failure produces `UNRESOLVED`.
- Tests assert these status strings are emitted in results, e.g. `tests/test_check_quotes.py:276`, `:348`, `:358`, `:389-392`, and `:475`.

The definition/classification logic for `MISSING` is not shown in the observations. It appears only in aggregation/gating and tests at `reasons/cli.py:1242-1245` and `tests/test_check_quotes.py:475`.

### How statuses feed into review

The observations do **not** show how statuses feed into review.

- `reasons_lib/review.py` only contains:
  - `from reasons.review import *`
- There are no observed references to `FOUND`, `FOUND ELSEWHERE`, `MISSING`, or `UNRESOLVED` inside review code.
- The only status-specific CLI handling shown is for `UNRESOLVED` at `reasons/cli.py:1220`, but that is in the CLI output path, not necessarily review.

So review behavior is **insufficiently observed**. To answer this part, the actual `reasons/review.py` implementation and its callers are needed.

### How statuses feed into repair

The observations do **not** show how statuses feed into repair.

- `reasons_lib/repair.py` only re-exports from `reasons.repair`.
- No repair logic, status checks, or status-to-action mapping is visible.
- It is reasonable to suspect `FOUND ELSEWHERE` might trigger pin/repair behavior and `MISSING`/`UNRESOLVED` might trigger other repair paths, but the observations do not prove that.

So repair behavior is also **insufficiently observed**.

### How statuses feed into downstream trust/gating decisions

The visible downstream trust decision is in `reasons/cli.py`.

- `reasons/cli.py:1242-1243` builds a summary string with counts for all four statuses:
  - `FOUND`
  - `FOUND ELSEWHERE`
  - `MISSING`
  - `UNRESOLVED`
- `reasons/cli.py:1220` special-cases `UNRESOLVED` when printing quote results.
- `reasons/cli.py:1245` contains the visible gating condition:

```python
if counts["MISSING"] or (args.strict and counts["UNRESOLVED"]):
```

That implies:

- `MISSING` always enters the failure branch.
- `UNRESOLVED` enters the failure branch only when `--strict` is enabled.
- `FOUND` is not a failure condition.
- `FOUND ELSEWHERE` is reported in counts but is **not** included in the visible failure condition, so under this CLI gate it is informational/non-failing.
- `UNRESOLVED` is therefore a softer trust signal unless strict mode is requested.

The wrapper files `reasons_lib/report_gated.py` and `reasons_lib/verify.py` are also just re-exports:

- `reasons_lib/report_gated.py`: `from reasons.report_gated import *`
- `reasons_lib/verify.py`: `from reasons.verify import *`

So any additional downstream trust behavior in report gating or verification is **not visible** in the observations.

## Bottom line

The observations show that statuses are produced by `check_quotes`, counted and displayed by the CLI, and gated at least by `reasons/cli.py:1245`, where `MISSING` always fails and `UNRESOLVED` fails only in strict mode. `FOUND ELSEWHERE` is surfaced but not gated by that visible condition. The actual review, repair, report-gated, and verify behavior cannot be determined from these observations because the `reasons_lib/*` files are only import shims.

## Topics to Explore

- [file] `reasons/check_quotes.py` — Full status classification logic, especially how `FOUND`, `FOUND ELSEWHERE`, `MISSING`, and `UNRESOLVED` are assigned.
- [file] `reasons/cli.py` — Status aggregation, `UNRESOLVED` special handling, and the `MISSING`/`--strict` gate around line 1245.
- [file] `reasons/review.py` — Actual review implementation behind the `reasons_lib/review.py` shim.
- [file] `reasons/repair.py` — Actual repair implementation and whether statuses drive repair actions.
- [file] `reasons/report_gated.py` — Downstream trust/report gating logic that may consume these statuses.

## Beliefs

- `statuses-defined-in-check-quotes` — `reasons/check_quotes.py` defines the four quote statuses and a `STATUSES` tuple containing them at lines 45-49.
- `unresolved-indicates-no-source-resolution` — A quote is marked `UNRESOLVED` when no source resolves to a file, per `reasons/check_quotes.py:34` and the assignment at `reasons/check_quotes.py:377`.
- `missing-always-enters-cli-failure-branch` — `reasons/cli.py:1245` enters the failure branch whenever `counts["MISSING"]` is nonzero.
- `unresolved-requires-strict-mode-to-enter-cli-failure-branch` — `reasons/cli.py:1245` only includes `UNRESOLVED` in the failure condition when `args.strict` is true.
- `found-elsewhere-is-reported-but-not-in-cli-failure-gate` — `FOUND ELSEWHERE` appears in the CLI summary counts at `reasons/cli.py:1242` but is absent from the failure condition at `reasons/cli.py:1245`.
