---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Determine whether every repair path returns `"linked"` in dry-run mode or only this specific internal function.

## Answer

No. `"linked"` is not a dry-run-wide status, and it is not returned by every repair path. In the observed code, there is only one literal `return "linked"`:

- `reasons/repair.py:357` inside `_do_search_and_link`
  ```python
  return "linked", claim, matched_ids, match.get("rationale", "")
  ```

### What dry-run changes

In `_do_search_and_link`, `dry_run` only suppresses the write:

- If `dry_run` is `False`, it calls `api.add_justification(...)`.
- If `dry_run` is `True`, it skips that call.
- In both cases, if a matching premise was found, it still reaches `return "linked", ...`.

So `_do_search_and_link` returns `"linked"` in dry-run mode as well, but that is specific to this helper and to the successful search-and-link path.

### How the orchestrators use that status

In `repair_beliefs`:

- If triage selects `search_and_link`, it calls `_do_search_and_link(...)` and assigns the returned status to `result["status"]`.
- That is the only branch in `repair_beliefs` that can produce `"linked"`.
- Search-and-link failure statuses are different: `"extraction_failed"`, `"no_candidates"`, `"no_match"`.
- Other triage patterns produce different statuses:
  - `soften` → `"softened"`
  - `abandon` → `"abandoned"`
  - `research` → `"needs_research"`
- Missing/failed triage can produce `"triage_failed"` or `"error"`.

The tests for `repair_smuggled_beliefs` show a different public-facing success status: `tests/test_repair.py::TestRepairSmuggledBeliefs::test_dry_run_no_apply` expects:

```python
assert repairs[0]["status"] == "repaired"
mock_add.assert_not_called()
```

So `repair_smuggled_beliefs` appears to expose `"repaired"` as its success status, while the internal `_do_search_and_link` helper returns `"linked"`.

### Conclusion

Only the internal `_do_search_and_link` function returns the literal status `"linked"`. Dry-run mode does not cause every repair path to return `"linked"`; it only prevents database mutations. The broader `repair_beliefs` orchestrator can propagate `"linked"` from that helper, but other repair patterns return distinct statuses. The separate `repair_smuggled_beliefs` tests expect `"repaired"` rather than `"linked"`.

One observation is inconsistent: the grep summary says no `"linked"` or `dry_run` matches in `reasons/repair.py`, but the provided file excerpt clearly contains both. The explanation above follows the file excerpt and tests.

## Topics to Explore

- [function] `reasons/repair.py:_do_search_and_link` — The only function that returns the literal `"linked"` status; verify how its return tuple is consumed by callers.
- [function] `reasons/repair.py:repair_beliefs` — Maps triage patterns to repair statuses and propagates `"linked"` only through the search-and-link branch.
- [file] `tests/test_repair.py` — Shows expected behavior for `repair_smuggled_beliefs`, including the dry-run `"repaired"` status.
- [function] `reasons/repair.py:repair_smuggled_beliefs` — The excerpt is truncated here; examine the full implementation to see how it maps internal `"linked"` to public `"repaired"`.
- [general] `dry-run-semantics` — Compare how dry-run suppresses writes across `_do_search_and_link`, `repair_beliefs`, and `repair_premises`.

## Beliefs

- `linked-status-is-local-to-search-and-link` — The only literal `return "linked"` in `reasons/repair.py` is in `_do_search_and_link` at line 357.
- `dry-run-suppresses-writes-not-status` — In `_do_search_and_link`, `dry_run=True` skips `api.add_justification` but still returns `"linked"` when a match is found.
- `repair-beliefs-propagates-linked-status` — `repair_beliefs` assigns the `_do_search_and_link` status to `result["status"]` only for the `search_and_link` pattern.
- `repair-smuggled-beliefs-returns-repaired` — Tests for `repair_smuggled_beliefs` expect success status `"repaired"` in both normal and dry-run flows.
- `non-link-patterns-have-distinct-statuses` — `repair_beliefs` sets `"softened"`, `"abandoned"`, or `"needs_research"` for soften, abandon, and research patterns.
