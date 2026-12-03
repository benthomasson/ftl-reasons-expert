---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Confirm the contradiction trio (`write`/`parse`/`apply`) is truly structurally identical to dedup, or has its own quirks

# Confirming the contradiction "trio" vs. dedup

## Executive answer

**No — the contradiction trio is not structurally identical to dedup.** But that confirmation comes with two big caveats:

1. One of the observations used to gate this comparison is **unreliable**: `locate_contradiction_trio_definitions` reports `total_count: 0` for the pattern `def (write|parse|apply)`, yet `reasons/contradictions.py` visibly defines `parse_contradiction_response`. The same is true for `locate_dedup_symbols`, which returns 0 matches for `duplicate` even though `tests/test_deduplication.py` is literally full of that word. **Treat both search observations as broken, not as evidence of absence.**
2. Even with the code we *do* see, dedup has **no visible "trio" at all** — it is a single atomic mutation call. So the comparison the prompt asks for is between a real three-stage pipeline (contradiction) and what, from the tests, looks like a one-stage API call (dedup).

What follows is what I can actually establish from the observations, and where I'd stop until `reasons/api.py` and `reasons/cli.py` are inspected.

---

## What the contradiction pipeline actually looks like

From `reasons/contradictions.py` and `tests/test_contradictions.py`:

### Stage 1 — Parse (in-module)

`parse_contradiction_response(response, valid_ids=None)` in `reasons/contradictions.py` (~L78):

- Compiles `_NOGOOD_PATTERN` (~L68) which matches `### NOGOOD <id>` blocks.
- Extracts `claims`, `analysis`, `severity` per block.
- **Filters claims against `valid_ids`** (if provided).
- **Drops the whole nogood if `< 2` claims remain** after filtering.
- Returns `[{id, claims, analysis, severity}, ...]`.

Quirks visible here:

| Quirk | Evidence |
|---|---|
| Hallucinated IDs are silently dropped, not raised | `tests/test_contradictions.py::TestParseContradictionResponse::test_filters_nonexistent_claim_ids` |
| A nogood with only 1 surviving real claim is dropped entirely | `test_filters_to_below_two_claims_drops_nogood` |
| Malformed response (no `### NOGOOD`) returns `[]`, no error | `test_malformed_response_returns_empty` |
| Multi-line `Analysis:` is not supported — it takes `split(":")[1]` on one line | The parser in `contradictions.py` |

**Note the subtlety on `valid_ids` scope:** `detect_contradictions` sets `valid_ids = set(belief_ids)` **on the full shuffled belief list**, not per batch (`contradictions.py`, in `detect_contradictions`). So a claim ID that was shown to the LLM in a *different* batch would still pass validation — inconsistent with a "per-batch scope" reading of the function.

### Stage 2 — Write (imported from `api`)

`_flush_results(results, output_path, header_written)` in `reasons/contradictions.py` (~L115) does:

```python
from .api import write_contradiction_plan
write_contradiction_plan(results, output_path, append=header_written)
return True
```

`write_contradiction_plan` itself lives in `reasons/api.py` (**not shown**). From tests we know its output shape:

- `# Contradiction Plan` header
- `### NOGOOD <id> [APPLY]` per nogood
- `- Claims: ...`, `- Analysis: ...`, `- Severity: ...`
- A `--accept` hint

And `append=False` writes the header; `append=True` appends (`test_write_contradiction_plan_append`).

**Quirk in the write path:** the `header_written` toggle means no file is created at all if *every* batch returns zero results. `_flush_results` early-returns `header_written` unchanged when `results` is empty, so a caller passing `output_path` but hitting "no contradictions" gets a silent no-op — not an empty plan file.

### Stage 3 — Apply (CLI / API toggle, not inside `contradictions.py`)

- CLI: `reasons contradictions --accept` (hinted at by the plan text, referenced in `test_output_writes_plan`).
- API: `api.detect_contradictions(auto_apply=True, ...)` — confirmed by `tests/test_contradictions.py::TestDetectContradictionsApi::test_auto_apply_calls_add_nogood`, which asserts `result["applied"] >= 1` and implies the apply path calls `add_nogood`.

**Quirk: the trio is not colocated.** `parse` is in `reasons/contradictions.py`; `write` is in `reasons/api.py`; `apply` is in `reasons/cli.py` / `reasons/api.py`. Contrast with the dedup test surface, where everything is in `reasons/api.*`.

### Shared driver quirks (bboth `detect_contradictions` and `detect_contradictions_semantic`)

1. **Non-determinism**: `random.shuffle(belief_ids)` in `detect_contradictions` means batching (and therefore what the LLM can even see together) varies run-to-run.
2. **Warn-and-continue on batch failure**: 
   ```python
   except Exception as e:
       print(f"  WARN: batch {batch_num} failed: {e}", file=sys.stderr)
   ```
   Confirmed by `test_batch_failure_continues`.
3. **Two drivers, one trio**: `detect_contradictions` (flat) vs `detect_contradictions_semantic` (cluster-first). The semantic variant:
   - does **not** shuffle,
   - skips clusters with `< 2` beliefs **before** calling the LLM (`test_semantic_single_belief_skips_llm` asserts `mock_run.assert_not_called()`),
   - otherwise reuses the same `parse_contradiction_response` + `_flush_results` trio.

---

## What the dedup surface actually looks like (from tests only)

`tests/test_deduplication.py` shows two functions, both in `reasons.api`:

- `mark_duplicate(source_id, canonical_id, db_path=...)`
- `mark_superseded(old_id, new_id, db_path=...)`

Behavioral contract from tests:

| Behavior | Test |
|---|---|
| Raises `KeyError("not found")` if source or target missing | `test_mark_duplicate_errors`, `test_mark_superseded_errors` |
| Raises `ValueError` on self-reference | `test_mark_duplicate_self_reference`, `test_mark_superseded_self_reference` |
| Sets source OUT, writes `metadata.duplicate_of` / `superseded_by`, writes `retract_reason` | `test_mark_duplicate`, `test_mark_superseded` |
| **Cascades to dependents in the same call** | `test_mark_duplicate_with_cascade`, `test_mark_superseded_with_cascade` |
| Idempotent on already-OUT source | `test_mark_duplicate_already_out` |
| Returns `{source_id, canonical_id, changed}` (or `{old_id, new_id, changed}`) | All above |

Notice what is **absent** from the dedup test surface:

- No `parse_*_response` — dedup is not LLM-driven in the only tests shown.
- No plan file, no `[APPLY]`/`--accept` markers.
- No separate apply step — the write and apply happen *inside* `mark_duplicate`.
- **Raises** on invalid input rather than filtering it out. Contradiction parse silently drops, dedup raises.

So the two are different *shapes*: contradiction = discovery pipeline (`LLM → parse → plan file → human accept → apply`); dedup = point-to-point mutation (`(source, target) → validate → retract + cascade + tag → return changed`).

---

## The one important open question

The SQLite `PROPOSALS_SCHEMA` in `reasons/storage.py` is worth flagging:

```sql
action TEXT NOT NULL CHECK (action IN ('retract','supersede','add','nogood')),
status TEXT NOT NULL DEFAULT 'pending'
       CHECK (status IN ('pending','accepted','rejected','withdrawn','stale'))
```

Both `supersede` (dedup-ish) and `nogood` (contradiction) are valid proposal actions, and the status enum is exactly `pending → accepted/rejected/withdrawn/stale`. **If both dedup and contradiction go through this shared proposal infrastructure, the "trio" may in fact be `propose / parse-proposal / accept-proposal` — a genuinely shared shape.** But nothing in the observations connects `mark_duplicate` or `write_contradiction_plan` to the `proposals` table. This is exactly where the comparison becomes non-decidable from the current data.

**What's missing to confirm or refute:**
- `reasons/api.py` — `mark_duplicate`, `mark_superseded`, `write_contradiction_plan`, `detect_contradictions(auto_apply=…)`.
- `reasons/cli.py` — how `--accept` reads the plan and applies it.
- Any `reasons/proposals.py` (or similar) that turns the `proposals` table into a propose/write/apply pipeline.
- A successful `def (write|parse|apply)` search — the current search observations are demonstrably broken.

Until then, the safest statement is: **the contradiction trio is a real, multi-stage pipeline with unique quirks (defensive parsing, non-deterministic batching, per-batch warn-and-continue, incremental plan writing); dedup as visible in tests is a single atomic mutation. They are not structurally identical at the visible boundary.**

---

## Topics to Explore

- [file] `reasons/api.py` — This is where `mark_duplicate`, `mark_superseded`, `write_contradiction_plan`, and the `auto_apply` path all live; without it we can't decide whether both features share a proposal primitive.
- [function] `reasons/api.py:write_contradiction_plan` — The "write" leg of the trio; check whether it reads/writes the `proposals` table or just emits markdown.
- [function] `reasons/api.py:detect_contradictions` — The "apply" leg; verify it calls `add_nogood` and whether it goes through proposals or direct mutation.
- [general] `proposal-pipeline` — The `PROPOSALS_SCHEMA` in `reasons/storage.py` strongly suggests a shared propose/accept pipeline; confirming whether dedup and nogood both traverse it redefines the whole comparison.
- [diff] `tests/test_contradictions.py` vs `tests/test_deduplication.py` — The test suites encode the intended contract; comparing error semantics (raise vs. filter) and cascades is the fastest way to confirm structural divergence.

## Beliefs

- `contradictions-trio-is-split-across-files` — The parse, write, and apply stages live in `reasons/contradictions.py`, `reasons/api.py`, and `reasons/cli.py`, respectively, not in one module.
- `parse-contradiction-response-filters-invalid-claims` — `parse_contradiction_response` drops claims not in `valid_ids` and drops any nogood with fewer than two surviving claims, returning `[]` rather than raising on malformed LLM output.
- `detect-contradictions-warn-continues-on-batch-failure` — A failed LLM batch in `detect_contradictions` is caught and logged to stderr; it never aborts the run.
- `detect-contradictions-shuffles-before-batching` — `detect_contradictions` calls `random.shuffle(belief_ids)` before batching, making LLM groupings (and thus results) non-deterministic across runs.
- `mark-duplicate-is-atomic-with-cascade` — `api.mark_duplicate` performs validation, retraction, metadata write, and dependent cascade in one call, raising `KeyError`/`ValueError` on failure, with no separate parse or plan-file stage in the tests.
- `header-written-toggle-suppresses-empty-plan-file` — `_flush_results` early-returns when `results` is empty, so a run with zero contradictions produces no plan file even if `output_path` was supplied.
- `locate-search-observations-are-unreliable` — The `locate_contradiction_trio_definitions` and `locate_dedup_symbols` searches return 0 matches despite `parse_contradiction_response` and `duplicate_of` existing in the read files, so they should not be treated as evidence of absence.
