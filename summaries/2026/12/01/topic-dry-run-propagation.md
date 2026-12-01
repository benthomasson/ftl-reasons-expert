---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Trace where `dry_run` is honored vs. ignored (inline review is always dry; repair must honor the flag) and verify nothing mutates the DB in a `dry_run=True` call.

## Summary

`dry_run` is **not** a concept inside the core review module because review is already read-only. The review module only formats beliefs, calls the LLM, and parses results; it does not import `api` or storage and cannot mutate the DB.

`repair` is different: it performs DB mutations, so `dry_run` must be threaded through and checked at every mutation site. In `reasons/repair.py`, the orchestrator `repair_beliefs` does honor the flag: every DB write I can see is inside an `if not dry_run` block.

One caveat: `_do_search_and_link` still calls `search_fn` even when `dry_run=True`. If `search_fn` is the default `api.search`, that is expected to be read-only, but the observations do not include the `api.search` implementation, so that specific assumption is not fully proven here.

---

## Trace: review is always dry

`reasons/review.py` contains the core review logic:

- `review_beliefs(...)` builds prompts, calls `invoke_model`, parses LLM output, and returns a list of review-result dicts.
- The module imports only `json`, `sys`, and `invoke_model`.
- It does **not** import `api`, storage, or any mutation helper.
- It does not accept a `dry_run` argument because there is nothing to dry-run.

So “inline review is always dry” is structurally true: review itself has no DB write path. The only side effects are LLM subprocess calls and stderr logging.

There is a separate mutating CLI path for review, `review-beliefs --auto-retract`. That path must handle `--dry-run` itself. The tests show it does:

- `tests/test_review.py::TestCmdReviewBeliefs::test_auto_retract_retracts_invalid` verifies that `--auto-retract` retracts an invalid node.
- `tests/test_review.py::TestCmdReviewBeliefs::test_dry_run_prevents_retraction` verifies that adding `--dry-run` prevents retraction and leaves the node `IN`.

So: **review module = always read-only; CLI auto-retract = separate mutation path with explicit dry-run test coverage.**

---

## Trace: repair honors `dry_run`

`repair_beliefs` is defined in `reasons/repair.py`:

- `reasons/repair.py:361`: signature includes `dry_run=False`.
- `reasons/repair.py:430`: `dry_run` is passed into `_do_search_and_link`.
- `reasons/repair.py:301`: `_do_search_and_link(..., dry_run, search_fn)` receives it.
- `reasons/repair.py:344`: `api.add_justification(...)` is guarded by `if not dry_run:`.

The four repair branches are all guarded:

| Pattern | Mutation | Guard |
|---|---|---|
| `search_and_link` | `api.add_justification` | `reasons/repair.py:344` |
| `search_and_link` | `api.set_metadata(..., "repair_action", ...)` | `reasons/repair.py:437` |
| `soften` | `api.supersede_with_text(...)` plus metadata | `reasons/repair.py:455` |
| `abandon` | `api.retract_node(...)` plus metadata | `reasons/repair.py:464` |
| `research` | `api.set_metadata(...)` | `reasons/repair.py:476` |

`repair_smuggled_beliefs` also defaults to `dry_run=False`:

- `reasons/repair.py:497`: `repair_smuggled_beliefs(..., dry_run=False, ...)`
- `reasons/repair.py:507`: docstring says “dry_run: if True, report without applying”
- `reasons/repair.py:597`: `if not dry_run:`

The test `tests/test_repair.py::TestRepairSmuggledBeliefs::test_dry_run_no_apply` patches `reasons.api.add_justification` and asserts it is **not called** when `dry_run=True`.

---

## Does `dry_run=True` mutate the DB?

For the paths visible in the observations:

### Core review

No. `reasons/review.py` has no DB mutation calls at all. It cannot mutate the DB.

### `repair_beliefs`

No visible DB mutation is unguarded. Every call to:

- `api.add_justification`
- `api.supersede_with_text`
- `api.retract_node`
- `api.set_metadata`

is inside an `if not dry_run` block.

### `repair_smuggled_beliefs`

The visible guard at `reasons/repair.py:597` plus the test `test_dry_run_no_apply` supports that mutations are skipped. However, the observations only include `repair.py` through line 500 plus sparse dry-run matches. The full body of `repair_smuggled_beliefs` is not shown, so I cannot enumerate every mutation inside it from the provided data.

### Unguarded external call: `search_fn`

`_do_search_and_link` still calls:

```python
raw = search_fn(claim, format="json", db_path=db_path)
```

This happens regardless of `dry_run`. If `search_fn` is read-only, this is fine and necessary to produce a dry-run preview. If a custom `search_fn` writes to the DB, `dry_run=True` would not stop it.

The default is `api.search(...)` from `repair_beliefs`, but the implementation of `api.search` is not included in the observations. So the final safety condition is:

> `repair_beliefs(dry_run=True)` does not call known mutation APIs. It still calls `search_fn`; verify that `api.search` is read-only if you need a complete no-write guarantee.

The API layer also contains `_with_network(db_path, write=not dry_run)` at `reasons/api.py:1634` and `reasons/api.py:3860`, which is the right pattern for API functions that support dry-run natively. For `repair_beliefs`, however, the protection is the explicit `if not dry_run` guards rather than a single read-only API context.

---

## Where `dry_run` is effectively ignored, and why that is okay

These paths do not check `dry_run` because they are pure/read-only or are needed to compute the dry-run proposal:

- `format_belief_for_review`
- `parse_review_response`
- `extract_smuggled_claim`
- `find_matching_premises`
- `triage_belief`
- `soften_belief`
- `_compute_depth`
- `_format_antecedents`
- LLM prompt construction and LLM calls

`dry_run=True` still invokes LLM calls and `search_fn` so the repair result can report what *would* happen. That is expected dry-run behavior: no DB mutation, but external reads/LLM previews still occur.

---

## Topics to Explore

- [function] `reasons/api.py:search` — Verify that the default `search_fn` used by `_do_search_and_link` is strictly read-only and does not open a writable network or touch FTS tables.
- [function] `reasons/repair.py:repair_smuggled_beliefs` — Read the full body beyond line 500 to enumerate every mutation and confirm all are guarded by the `dry_run` check at line 597.
- [function] `reasons/cli.py:main` — Trace how `--dry-run` and `--auto-retract` are wired into `review-beliefs` and repair commands.
- [file] `reasons/api.py` — Map the other `dry_run` references around lines 1623, 3823, 4221, and 4498 to their API functions and confirm the `_with_network(write=not dry_run)` pattern is used consistently.
- [general] `dry-run-db-write-tests` — Add tests that hash or mock the DB file before/after `dry_run=True` calls to prove no writes occur, not just that selected mutation functions are not called.

## Beliefs

- `review-beliefs-is-read-only` — `reasons/review.py:review_beliefs` has no DB/API imports and only returns LLM review results, so inline review cannot mutate the DB.
- `repair-beliefs-honors-dry-run` — `reasons/repair.py:repair_beliefs` wraps all visible DB mutation calls (`add_justification`, `supersede_with_text`, `retract_node`, `set_metadata`) in `if not dry_run`.
- `repair-smuggled-honors-dry-run` — `reasons/repair.py:repair_smuggled_beliefs` defaults `dry_run=False`, guards mutation at line 597, and `test_dry_run_no_apply` asserts `api.add_justification` is not called when true.
- `review-auto-retract-honors-dry-run` — `tests/test_review.py::TestCmdReviewBeliefs::test_dry_run_prevents_retraction` verifies `review-beliefs --auto-retract --dry-run` leaves the node `IN`.
- `repair-search-called-even-when-dry-run` — `_do_search_and_link` invokes `search_fn` regardless of `dry_run`, so DB safety depends on the search function being read-only.
