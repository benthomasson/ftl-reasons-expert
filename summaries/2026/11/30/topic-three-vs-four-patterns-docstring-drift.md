---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: The docstring at `reasons/repair.py:1` says three patterns while `VALID_PATTERNS` has four; auditing other doc/code drift in this module may surface related stale references.

## Explanation

### The specific drift at the top of the module

The file starts with a bare module docstring (before any import) at `reasons/repair.py:1`. It enumerates exactly **three** repair patterns:

```
1. Search-and-link — ...
2. Soften — ...
3. Abandon — ...
```

But the executable contract disagrees on the number of patterns in two places:

- **`VALID_PATTERNS` at `reasons/repair.py:127`** — `{"search_and_link", "soften", "abandon", "research"}` — four entries.
- **`TRIAGE_PROMPT`** — its "Patterns" section documents a fourth option, `research` ("plausible but cannot be confirmed or denied... worth preserving pending more information"), and the response schema is `{"pattern": "search_and_link" | "soften" | "abandon" | "research", ...}`.

So `parse_triage_response` (`reasons/repair.py:217`) accepts `research` as valid, and `triage_belief` can legitimately return `{"pattern": "research"}` — but the module-level docstring still tells a reader there are only three patterns. That's a genuine documentation defect, not just stale vocabulary, because it understates the module's API surface.

The one docstring that *was* updated is inside `repair_beliefs` — it explicitly says "Triages each invalid belief into search_and_link, soften, abandon, or research." So the drift is localized to the module header, not the function docstring. The header is what new readers hit first, which is why this is worth fixing.

### Why this is likely part of a broader drift pattern

Several other signals in the observations suggest the module was edited (a `research` pattern added) without a full pass over docs, tests, and orchestrator logic:

1. **Test imports are stale.** `tests/test_repair.py:13` imports `repair_smuggled_beliefs` from `reasons.repair`. The 400-line slice of `reasons/repair.py` shows only `repair_beliefs` — no function named `repair_smuggled_beliefs` appears. Either the import will fail, or the function is defined in the unshown tail (lines 400–618) and the entry point was renamed/duplicated.

2. **Test status names mismatch code return values.** `TestRepairSmuggledBeliefs.test_full_repair_flow` asserts `repairs[0]["status"] == "repaired"`, but the executor `_do_search_and_link` returns `"linked"` on success. That's another sign the test file predates a refactor of `_do_search_and_link`'s contract.

3. **The `research` branch may not have an executor.** `_do_search_and_link` is the only `_do_*` helper visible in the first 400 lines. If `repair_beliefs` (whose body is truncated at the end of the snippet, mid-line after `comment = r.get("comment", "")`) dispatches on `pattern` to `search_and_link` / `soften` / `abandon` but has no `research` branch, then the triage prompt can emit a value the orchestrator quietly mishandles. The provided slice doesn't cover the dispatch, so this can't be confirmed from the data — flag it for verification.

4. **The grep observation is self-inconsistent.** `grep_pattern_references_in_repair` reports `"pattern|three|3"` → **0 matches** in `reasons/repair.py`, yet the content clearly contains `"Patterns"`, `"pattern"`, `"3."`, and `"3. **abandon**"`. The grep was either scoped to a different path or failed silently. Treat that observation as unreliable and re-run before trusting any "no other drift" conclusion.

5. **`reasons_lib/repair.py:1`** does `from reasons.repair import *` — a compatibility shim. That means `VALID_PATTERNS` and any new status strings are re-exported. Any consumer that iterates `VALID_PATTERNS` now sees four values, so downstream code/docs that assume three are also stale. The shim itself is fine; it just propagates the inconsistency.

### What's missing to close the audit

The observations give only the first 400 of 618 lines. To finish confirming drift you'd need the tail of `repair_beliefs` (the triage dispatch and the `research` branch, if any) and the full `tests/test_repair.py` (which is 542 lines; only 350 were returned). Until those are read, we can confirm the docstring ↔ `VALID_PATTERNS` drift and the test-file drift, but not whether `research` is actually executable end-to-end.

### Recommended fix shape

- Update the module docstring at `reasons/repair.py:1` to list all four patterns (mirroring `repair_beliefs`'s docstring, which is already correct).
- Either add `_do_research` + a dispatch case in `repair_beliefs`, or remove `research` from `TRIAGE_PROMPT`/`VALID_PATTERNS` — pick one so the prompt, constant, and orchestrator agree.
- Reconcile `repair_smuggled_beliefs` vs `repair_beliefs` and `"repaired"` vs `"linked"` in the tests so they match the module's current API.

## Topics to Explore

- [file] `reasons/repair.py` — Read lines ~400–618 to confirm whether `repair_beliefs` dispatches on `research` and what status string is returned for each branch.
- [function] `reasons/repair.py:repair_beliefs` — The orchestrator; verify the pattern→executor dispatch table and whether `research` is handled.
- [function] `reasons/repair.py:_do_search_and_link` — The only visible executor; returns `"linked"`, which conflicts with test expectations of `"repaired"`.
- [file] `tests/test_repair.py` — Full file to trace all stale imports (`repair_smuggled_beliefs`) and status assertions.
- [general] `docstring-code-drift-audit` — Sweep sibling `reasons/*.py` modules for similar "N patterns / N cases" headers that may have fallen behind enum-like constants.

## Beliefs

- `module-docstring-underspecifies-patterns` — `reasons/repair.py:1` lists three repair patterns, while `VALID_PATTERNS` at line 127 and `TRIAGE_PROMPT` both include a fourth (`research`).
- `valid-patterns-contains-research` — `VALID_PATTERNS` is exactly `{"search_and_link", "soften", "abandon", "research"}`, and `parse_triage_response` rejects any pattern outside it.
- `triage-prompt-emits-research` — `TRIAGE_PROMPT`'s response schema allows `"research"`, so `triage_belief` can return it even if `repair_beliefs` has no executor for it in the shown 400 lines.
- `tests-reference-stale-function-name` — `tests/test_repair.py` imports `repair_smuggled_beliefs` from `reasons.repair`, but the current entry point visible in the module is `repair_beliefs`.
- `search-and-link-returns-linked-status` — `_do_search_and_link` returns `"linked"` on success, conflicting with `tests/test_repair.py` assertions that expect `"repaired"`.
- `reasons-lib-repair-reexports-symbols` — `reasons_lib/repair.py` does `from reasons.repair import *`, so any change to `VALID_PATTERNS` propagates to the compatibility shim without its own edit.
