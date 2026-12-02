---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Reconcile `tests/test_contradictions.py:298` and `reasons/api.py:4815` with the manual `write_contradiction_plan` → `--accept` workflow.

## Reconciling the three code locations

The three locations you're citing are **not three steps of one workflow** — they're three separate (and partially incompatible) mechanisms in this codebase. The `--accept` flag you name does not appear anywhere under `reasons/` (the observation `grep_accept_flag_in_reasons` returns **0 matches**, and `grep_contradiction_plan_workflow` also returns **0 matches**). So what actually exists is different from what the "manual `write_contradiction_plan` → `--accept`" story implies.

### 1. `tests/test_contradictions.py:298` — auto-apply via a boolean, no plan file

Looking at the 100-line window (250–350) returned by `read_contradiction_test_around_298`, line 298 sits inside `TestDetectContradictionsApi`, just after `test_sample_limits` and at/around the start of `test_auto_apply_calls_add_nogood`:

```python
def test_auto_apply_calls_add_nogood(self, db_path):
    ...
    result = api.detect_contradictions(auto_apply=True, db_path=db_path)
    assert result["applied"] >= 1
```

Meaning: `detect_contradictions` has an **`auto_apply` boolean** that, when `True`, applies the detected contradictions directly (the test name says the mechanism is `add_nogood`) and reports `result["applied"]`. It is a single-call, programmatic accept — **no plan file is written or read**. So the "accept" behaviour is coded here, not as a separate CLI subcommand.

### 2. `reasons/api.py:4815` — `repair_premises`, not contradictions

The 120-line window returned (4760–4880) is entirely the body of `repair_premises(...)`, whose signature begins around line 4776:

```python
def repair_premises(
    review_file=None, belief_ids=None, model="claude",
    timeout=300, dry_run=False, parallel=0,
    on_result=None, db_path=DEFAULT_DB,
) -> dict:
```

Its control flow is: build a list of "inaccurate" review results (`inaccurate = [r for r in review_results_list if not r.get("accurate", True)]` — which is the line 4815 region), then gate state mutation on a **`dry_run` boolean**:

```python
if not dry_run:
    for r in results:
        if action == "rewrite" and r.get("corrected_text"):
            sup = supersede_with_text(nid, r["corrected_text"], db_path=db_path)
            ...
        elif action == "retract":
            retract_node(nid, reason=..., db_path=db_path)
```

Two things to note:
- This is **plan-vs-apply for repairing premises**, not for accepting contradictions. It's the closest analogue in the codebase to a "review, then commit" flow, but the subject matter is *premises whose text is inaccurate or over-generalized*, not *pairs of contradicting beliefs*.
- Even here the switch is a **`dry_run` boolean on a single function call**, not a `--accept` flag reading a previously-written plan file. The optional `review_file` input is the nearest thing to a plan file, but it holds *review results* (accurate / well_scoped verdicts), not the output of `write_contradiction_plan`.

### 3. `reasons/api.py:5266` + `reasons/contradictions.py:117-118` — `write_contradiction_plan` is output-only

```python
# reasons/api.py:5266
def write_contradiction_plan(contradictions, output_path, append=False):
    ...
```

```python
# reasons/contradictions.py
from .api import write_contradiction_plan                                         # :117
write_contradiction_plan(results, output_path, append=header_written)             # :118
```

The CLI handler in `reasons/contradictions.py` writes the plan file **unconditionally after detection**. The plan file is *markdown for humans*; nothing in the codebase consumes it back. Tests at `tests/test_contradictions.py:477`, `:485`, `:495`, `:499`, `:500` only assert the file's **text format** (`## NOGOOD ...`, etc.) and its **append semantics** — none of them feed the file into any accept path.

### What this means for your reconciliation

- **The "plan → `--accept`" workflow does not exist as a distinct mechanism here.** Contradiction acceptance is an **in-process boolean** (`auto_apply=True` on `detect_contradictions`), not a CLI accept step that reads `write_contradiction_plan`'s output.
- **`repair_premises` (around `api.py:4815`) uses the same *shape* you're describing** (compute plan → gate state mutation on a boolean → apply), but for a different domain (premises, not contradictions) and with a `dry_run` parameter, not `--accept`.
- **`write_contradiction_plan` (api.py:5266) is pure output** — `contradictions -o plan.md` produces human-readable markdown. The only way to actually persist those contradictions in the graph is to re-invoke detection with `auto_apply=True` (per the test at line 298), which calls `add_nogood`, bypassing the plan file entirely.

If a genuine manual `write_contradiction_plan → --accept` workflow is needed, **it hasn't been implemented yet** (or lives outside `reasons/`). Confirming which would require looking at the CLI in `reasons/contradictions.py` end-to-end, the definition of `detect_contradictions`, and `add_nogood` — none of which are in the observations.

## Topics to Explore

- [function] `reasons/api.py:detect_contradictions` — Verify exactly where `auto_apply` dispatches to `add_nogood` and whether any `--accept` mode exists on this function's CLI wrapper.
- [function] `reasons/api.py:add_nogood` — This is the in-graph state mutation that `auto_apply=True` invokes; it defines what "accepting" a contradiction actually means.
- [file] `reasons/contradictions.py` — The CLI handler that calls `write_contradiction_plan` at line 118; confirm there is no flag-gated re-read of the output file.
- [function] `reasons/api.py:repair_premises` — The dry-run gated apply block just after `api.py:4815` is the closest existing "plan → apply" pattern; useful as a template if a real `--accept` contradiction flow is added.
- [general] `contradiction-apply-path` — Whether the two-step accept story is aspirational, deprecated, or lives outside `reasons/` (e.g., in a sibling CLI package).

## Beliefs

- `detect-contradictions-auto-apply-produces-nogoods` — Calling `detect_contradictions(auto_apply=True, ...)` reports `result["applied"] >= 1` by invoking `add_nogood`, not by consuming a plan file.
- `write-contradiction-plan-is-output-only` — `write_contradiction_plan` (defined at `reasons/api.py:5266`, invoked at `reasons/contradictions.py:118`) serializes contradictions to markdown and is never read back by any code in `reasons/`.
- `no-accept-flag-exists-in-reasons` — Grep for `--accept` / `accept.*plan` / `plan.*accept` across `reasons/` returns zero matches, so no CLI accept step currently links `write_contradiction_plan` to `add_nogood`.
- `repair-premises-dry-run-gates-writes` — `repair_premises` only calls `supersede_with_text` or `retract_node` when `dry_run=False`; it is a premise repair flow, not a contradiction accept flow.
- `write-contradiction-plan-requires-header-tracking` — `write_contradiction_plan` accepts an `append=` flag, and `reasons/contradictions.py:118` passes `append=header_written`, so multi-batch runs depend on the caller tracking whether the header has already been emitted.
