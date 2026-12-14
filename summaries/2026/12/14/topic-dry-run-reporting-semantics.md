---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Decide and document whether dry-run is contractually "prospective" (report what would happen) or "applied" (report what happened); that decision dictates where all three `result["status"]` assignments must live.

## Decision: dry-run is **prospective**

The codebase’s intended contract is that `dry_run=True` reports what **would happen**, not what already happened. The clearest evidence is the docstring in `reasons/repair.py:507`:

```python
dry_run: if True, report without applying
```

That is a prospective contract. The API examples are consistent:

- `reasons/api.py:1741` documents `dry_run` as “classify but don’t write to db”.
- `reasons/api.py:4436` reports the prospective count in dry-run mode: `"added": added if not dry_run else len(only_theirs)`.
- `reasons/api.py:4669-4676` returns a dry-run preview payload with `"dry_run": True`.
- `reasons/repair.py:437` uses `if not dry_run and status == "linked":` to guard only the write side effect. The status at `reasons/repair.py:432` is already set outside that guard.

So `result["status"]` is part of the report. It must be produced in dry-run mode too.

## Where the status assignments must live

Under the prospective contract, `result["status"]` assignments must **not** be nested inside `if not dry_run:` mutation guards. Only database/network mutations belong there.

In `reasons/repair.py`, the three relevant status assignments are currently inside mutation guards:

| Status assignment | Guard it appears under | Required under prospective dry-run |
|---|---|---|
| `result["status"] = "softened"` at `reasons/repair.py:459` | `if not dry_run:` at `reasons/repair.py:455` | Move outside the guard / set in both dry-run and applied success paths |
| `result["status"] = "abandoned"` at `reasons/repair.py:471` | `if not dry_run:` at `reasons/repair.py:464` | Move outside the guard / set in both paths |
| `result["status"] = "needs_research"` at `reasons/repair.py:483` | `if not dry_run:` at `reasons/repair.py:476` | Move outside the guard / set in both paths |

The correct shape is conceptually:

```python
if not dry_run:
    # perform the actual mutation
    _apply_soften(...)

# status is report data, so it must be set even in dry-run
result["status"] = "softened"
```

Or, if the write can fail and set a failure status:

```python
if not dry_run:
    try:
        _apply_soften(...)
    except ...:
        result["status"] = "soften_failed"
        return result
    else:
        result["status"] = "softened"
else:
    result["status"] = "softened"
```

The key point is that `"softened"`, `"abandoned"`, and `"needs_research"` are prospective outcomes, not side effects.

## What should remain guarded

The actual mutations should remain behind `if not dry_run:`:

- `reasons/repair.py:344`
- `reasons/repair.py:437`
- `reasons/repair.py:455`
- `reasons/repair.py:464`
- `reasons/repair.py:476`
- `reasons/repair.py:597`

Failure/no-op status assignments that are already outside mutation guards should stay outside:

- `"triage_failed"` at `reasons/repair.py:421`
- the status propagated at `reasons/repair.py:432`
- `"soften_failed"` at `reasons/repair.py:450`
- `"extraction_failed"` at `reasons/repair.py:549`
- `"no_candidates"` at `reasons/repair.py:579`
- `"no_match"` at `reasons/repair.py:591`

One caveat: the observations do not show indentation/function bodies for `reasons/repair.py:597-610`, so the placement of `result["status"] = "repaired"` at line 610 should be verified in the full file. If it is inside the `if not dry_run:` at line 597, the same prospective-dry-run rule applies: move the status out and leave only the write guarded.

## Why not choose “applied”?

If dry-run were contractually “applied”, then `result["status"]` could reasonably live inside `if not dry_run:` blocks because it would only describe mutations that actually occurred. But that contradicts `reasons/repair.py:507` (“report without applying”) and the API preview patterns. It would also mean dry-run callers get incomplete status information or stale status values—precisely what a dry-run is supposed to prevent.

## Topics to Explore

- [file] `reasons/repair.py` — Verify the full indentation of the `repair` and `repair_all` flows, especially lines 455-483 and 597-610.
- [function] `reasons/repair.py:repair` — Confirm the three prospective outcomes `softened`, `abandoned`, and `needs_research` are always reported under dry-run.
- [function] `reasons/repair.py:repair_all` — Check whether `result["status"] = "repaired"` at line 610 is guarded by `dry_run` and needs the same fix.
- [file] `reasons/api.py` — Review dry-run preview patterns at lines 1741, 4436, and 4669-4676 for consistency with the repair contract.
- [general] `dry-run-contract-tests` — Add or find tests asserting that dry-run and applied runs return the same `result["status"]` for would-succeed operations.

## Beliefs

- `dry-run-is-prospective` — `reasons/repair.py:507` documents `dry_run` as “report without applying,” making dry-run report-only.
- `repair-status-assignments-are-report-fields` — Under the prospective contract, statuses at `reasons/repair.py:459`, `:471`, and `:483` must execute outside their `if not dry_run:` guards.
- `repair-side-effects-are-guarded` — Actual writes are guarded by `if not dry_run:` at `reasons/repair.py:437`, `:455`, `:464`, `:476`, and `:597`.
- `api-dry-run-reports-prospective-counts` — `reasons/api.py:4436` reports `len(only_theirs)` in dry-run mode, confirming prospective reporting behavior.
- `classify-dry-run-does-not-write-to-db` — `reasons/api.py:1741` states that dry-run classifies but does not write to the database.
