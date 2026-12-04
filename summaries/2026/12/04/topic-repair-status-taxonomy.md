---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Whether `"softened"` and `"abandoned"` share the same prospective-vs-applied semantics as `"linked"`, so all three counters need the same dry-run suppression.

## Answer

**Short version:** The three counters are implemented identically and have **no per-counter dry-run logic**. Whether `"softened"` and `"abandoned"` share `"linked"`'s prospective-vs-applied semantics depends entirely on *where the `result["status"] = ...` assignment sits relative to the `if not dry_run:` gate* — and the observations do not give us the indentation needed to decide this with certainty. On the evidence available, the code **suggests** an asymmetry: `"linked"` looks prospective (status emitted by classification at `reasons/repair.py:357`), while `"softened"`/`"abandoned"` look applied (status set inside/near the gated apply blocks at `reasons/repair.py:459` and `:471`). If that reading is correct, the counters do **not** currently share semantics and would need to be aligned — but by moving the status assignments, not by adding separate suppression logic to each counter.

### 1. The counters themselves are identical

All three counters are literal status aggregations with no conditional:

- `reasons/api.py:5152` `"linked": 0,`
- `reasons/api.py:5153` `"softened": 0,`
- `reasons/api.py:5154` `"abandoned": 0,`
- `reasons/api.py:5171` `"linked": sum(1 for r in results if r["status"] == "linked"),`
- `reasons/api.py:5172` `"softened": sum(1 for r in results if r["status"] == "softened"),`
- `reasons/api.py:5173` `"abandoned": sum(1 for r in results if r["status"] == "abandoned"),`

There is no `if dry_run` branch here. So whatever "suppression" happens is produced upstream by the **status assignment**, not by the counter. This directly answers the framing of the question: *nothing needs per-counter suppression added*; the counters already behave interchangeably. What can differ is which statuses appear in `results` when `dry_run=True`.

### 2. The apply side is gated consistently

All three side-effecting apply actions are wrapped in `if not dry_run:`:

- linked apply — `reasons/repair.py:437` `if not dry_run and status == "linked":`
- softened apply — `reasons/repair.py:455` `if not dry_run:` → `reasons/repair.py:456` `api.supersede_with_text(...)` → `reasons/repair.py:458` `api.set_metadata(..., "repair_action", "softened", ...)`
- abandoned apply — `reasons/repair.py:464` `if not dry_run:` → `reasons/repair.py:467` `reason=f"repair: abandoned — ..."` → `reasons/repair.py:470` `api.set_metadata(belief_id, "repair_action", "abandoned", ...)`

So the *side effects* of all three are suppressed in dry-run in the same way. That consistency is important: it means the only thing that separates the counters is **when `result["status"]` transitions to the final verb**.

### 3. The status assignments are at different call sites

- `linked` — `reasons/repair.py:357` `return "linked", claim, matched_ids, ...` This comes from the classification/helper function whose signature begins at `reasons/repair.py:301`. Note `reasons/repair.py:344` also has an `if not dry_run:` inside that helper, but the `return "linked"` is a distinct statement that *may* or *may not* be inside that gate.
- `softened` — `reasons/repair.py:459` `result["status"] = "softened"`, immediately after the gated `supersede_with_text` call (456) and `set_metadata` call (458).
- `abandoned` — `reasons/repair.py:471` `result["status"] = "abandoned"`, immediately after the gated `retract`/`set_metadata` calls at 467/470.

Because `reasons/repair.py:459` follows 456/458 (which are visibly inside the `if not dry_run:` opened at 455), and because the next `if not dry_run:` opens at 464, the line-number pattern is most consistent with `459` being **inside** the softened non-dry-run block and `471` being **inside** the abandoned non-dry-run block. If so:

- `linked` → status produced by classification ⇒ appears in `results` in both modes ⇒ **prospective** counter.
- `softened`, `abandoned` → status only set when `not dry_run` ⇒ never appears in dry-run `results` ⇒ **applied** counter (shows 0 in dry-run).

That would be a real semantic mismatch in the CLI summary at `reasons/cli.py:3103-3104`, which prints `Linked`, `Softened`, `Abandoned` side-by-side.

### 4. So: do all three need the same dry-run suppression?

The counters don't need *suppression* — they're already symmetric. What needs alignment is the **status-assignment location**:

- If the intent is *prospective dry-run reporting* (dry-run tells you what would be applied), all three `result["status"] = ...` sites must live outside the `if not dry_run:` gates. Today `linked` likely already does this; `softened`/`abandoned` likely don't.
- If the intent is *applied reporting* (dry-run shows nothing applied), all three status assignments must live inside the `if not dry_run:` gates — in which case `linked` at `:357` may need to move.

Either way, the fix is the same shape for all three, and the counters will follow automatically. There is no justification in the code for special-casing softened/abandoned in the aggregation.

### 5. What the observations do **not** establish

To be decisive, the following are missing:

- **Indentation** of `reasons/repair.py:344`, `:357`, `:455`, `:459`, `:464`, `:471`. Line numbers alone suggest but do not prove gate membership.
- The **default `result["status"]`** value in the result template around `reasons/repair.py:389` (we see `"softened_text": None,` but not `"status": ...`), which determines what dry-run `results` look like for softened/abandoned.
- The **caller/orchestrator** that starts near `reasons/repair.py:361` and the **summary function** around `reasons/api.py:5151-5173` — specifically whether dry-run results are post-processed (e.g., merged with a "would-apply" preview) before reaching the counters.
- Whether `reasons/cli.py:3062` `"(dry run -- no changes applied)"` and `reasons/cli.py:3108` are intended to also suppress the summary counters, or only the side effects.

## Topics to Explore

- [file] `reasons/repair.py` — Inspect the exact indentation of lines 344–357, 455–459, and 464–471 to confirm whether the `result["status"]` assignments are inside or outside the `if not dry_run:` gates.
- [function] `reasons/repair.py:apply_repair` (the function whose signature appears around `reasons/repair.py:430`) — This is where the three status transitions happen; reading it in full reveals the prospective/applied contract per action.
- [file] `reasons/api.py` — Read the summary function around lines 5140–5180 to confirm there is no upstream merge/preview step that changes the effective counts in dry-run.
- [file] `tests/test_research.py` — Examine lines 500–550 (`total_invalid == linked + softened + abandoned + failed + errors`) and any dry-run counter assertions to see what the tests actually lock in today.
- [general] `dry-run-reporting-semantics` — Decide and document whether dry-run is contractually "prospective" (report what would happen) or "applied" (report what happened); that decision dictates where all three `result["status"]` assignments must live.

## Beliefs

- `softened-and-abandoned-counters-implement-same-aggregation-as-linked` — `reasons/api.py:5171-5173` computes all three counters as `sum(1 for r in results if r["status"] == X)`, with no per-counter dry-run branch.
- `linked-apply-requires-not-dry-run` — The linked side effect is gated by `if not dry_run and status == "linked":` at `reasons/repair.py:437`.
- `softened-status-maps-to-softened-counter` — `result["status"] = "softened"` at `reasons/repair.py:459` is what feeds the softened counter at `reasons/api.py:5172`; the same mapping holds for `"abandoned"` at `reasons/repair.py:471` → `reasons/api.py:5173`.
- `dry-run-suppression-depends-on-status-assignment-location` — Because counters derive from `r["status"]`, whether a counter is suppressed in dry-run is determined solely by whether the corresponding `result["status"] = ...` statement sits inside an `if not dry_run:` block.
- `linked-status-is-set-outside-apply-gate` — The `"linked"` status is produced by the classification helper's `return` at `reasons/repair.py:357`, which is separate from the gated apply at `:437`, suggesting linked is a prospective counter while softened/abandoned (statuses at `:459`/`:471`) may be applied counters.
