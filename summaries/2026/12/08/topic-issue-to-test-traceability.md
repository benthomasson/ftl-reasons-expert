---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: How this repo links tracker issues to tests, and why only issue #16 lacks a docstring-level contract statement

# How this repo links tracker issues to tests (and why #16 is the odd one out)

## The linking mechanism

There are two observable conventions, both de facto rather than documented:

### 1. Filename convention: `<feature>_issue<N>.py`

The canonical example is `tests/test_check_stale_issue25.py`. The test module name encodes the tracker issue number directly:

```
tests/test_check_stale_issue25.py
```

This makes an issue–test relationship greppable at the filesystem level: `grep -r "_issue[0-9]" tests/` would surface every dedicated issue regression file.

### 2. Module-docstring "contract" statement

The same file opens with a docstring that does two things — names the issue and then states the *behavioral contract* the tests enforce:

```python
"""Tests for issue #25: check_stale reports missing source files.

Validates that check_stale() returns source_deleted results instead of
silently skipping nodes whose source files no longer exist on disk.
"""
```

The contract sentence ("`source_deleted` instead of silently skipping") is then reflected structurally in the test layout:
- `class TestSourceDeletedResult` — "Core behavior: missing source files produce source_deleted results"
- `test_missing_source_returns_source_deleted`
- `test_source_deleted_has_all_required_keys` (asserts the dict key set `{node_id, old_hash, new_hash, source, source_path, reason}`)
- `class TestSkipBehavior`, `class TestEdgeCases` — edge cases that stay in scope, e.g. empty file != deleted (`test_empty_file_is_not_deleted`).

So the docstring-level contract is the *abstract* promise, and the class/method names plus assertions are the *concrete* checks. This is the pattern the repo follows.

### What is *not* the mechanism

The formal docs do not describe this at all. `CLAUDE.md` (all 99 lines returned) and `CONTRIBUTING.md` (all 45 lines returned) never mention linking issues to tests — the only matches for `issue` are:
- `CONTRIBUTING.md:38` — "Open an issue on GitHub. A minimal reproduction…" (bug reporting, not tooling)
- `CODE_OF_CONDUCT.md:47` — "…issues, and other contributions…" (incidental)

`CONTRIBUTING.md:23-26` only says "Add tests for any new behaviour or bug fix" and "Make sure the full test suite passes" — no format requirement. So nothing in CI or docs enforces the convention; compliance depends on contributors copying the existing pattern.

## Why issue #16 lacks a docstring-level contract

The `issue_16_references` observation is decisive: there is exactly **one** reference to #16 anywhere in the repo, and it is an inline comment inside a test body, not a module docstring:

```
tests/test_import_agent.py:358
"This is the core bug from issue #16 — active premise as antecedent"
```

Compare with #25, where the issue number and contract live at the top of a dedicated file. For #16:
- There is no `tests/test_import_agent_issue16.py` (the naming convention was not followed).
- The reference is placed at line 358, deep inside a function, adjacent to the assertion it explains ("active premise as antecedent"), rather than at docstring level.

The most consistent explanation from the observations is **how the fix was landed**: #16 was added as a regression case to an existing behavioral test module (`test_import_agent.py`) that already had its own general-purpose module docstring, so the issue-specific note went into a code comment near the assertion instead of getting its own header. Issue #25, by contrast, was spun out into a new module, which is where the "Tests for issue #N + Validates that…" header pattern appears.

So #16 is not *untested* — it is tested — it's just that its **contract is asserted inline** at `test_import_agent.py:358` instead of being stated at module docstring level. That's the "missing docstring-level contract."

## Caveats — what the observations cannot confirm

1. **The grep result is self-inconsistent.** `issue_and_contract_mentions_in_tests` reports `total_count: 0` for the pattern `Issue #|issue #|Contract:|contract:`, yet the supplied `sample_issue_linked_test` contains `"""Tests for issue #25: ...` — which matches both `issue #`. Either the search was run on a stale tree, against a differently-scoped path, or the pattern was intended to be case-sensitive on a different casing. This needs a live `grep` re-run before trusting "0 matches."
2. **"Only #16" cannot be independently verified.** The observations enumerate exactly two issue-linked files (`test_check_stale_issue25.py`, and the inline `#16` hit) plus the two doc mentions. We don't have a full listing of `tests/`, so we can't rule out other `_issueN` files or other inline-only references. The claim is an inference, not a proven universal.
3. **We only see ~200 of 205 lines of `test_check_stale_issue25.py`** and no lines of `test_import_agent.py` other than line 358, so we can't tell whether `test_import_agent.py`'s module docstring is a general "agent import" description (the likelier case given the file name) or something else.
4. **No `Contract:` literal exists anywhere** per the pattern search — so the repo's contract statement is the prose form "Validates that …", not a labeled block. Worth keeping in mind if you want to introduce a lint.

## Topics to Explore

- [file] `tests/test_check_stale_issue25.py` — The reference implementation of the issue→test convention: `_issue25` filename plus the "Tests for issue #N / Validates that …" docstring and class-per-behavior structure.
- [file] `tests/test_import_agent.py` — Contains the sole #16 reference at line 358 as an inline comment; check its module docstring and surrounding tests to confirm whether it predates the dedicated-file convention.
- [general] `issue-test-convention-lint` — Whether any CI, pre-commit, or pytest plugin enforces the `_issue<N>.py` / docstring shape; absent that, drift like #16 is expected.
- [general] `grep-audit-for-issue-links` — Re-run `rg -n '(?i)(issue #|contract:)' tests/` to resolve the 0-match observation, and enumerate all `_issue[0-9]*` test files.
- [file] `CONTRIBUTING.md` — Lines 23–26 are the only contribution rules; confirming the absence of a test-naming spec shows the convention is undocumented and therefore unenforced.

## Beliefs

- `issue-linked-test-filenames-encode-issue-numbers` — Dedicated issue tests append `_issue<N>` to the module name (e.g., `tests/test_check_stale_issue25.py`).
- `issue-linked-test-modules-document-contract-in-docstring` — The convention places "Tests for issue #N: <summary>" plus a "Validates that …" contract sentence in the module docstring, as seen in `tests/test_check_stale_issue25.py`.
- `issue-16-contract-is-inline-not-docstring` — The only in-repo reference to #16 is an inline comment at `tests/test_import_agent.py:358`, with no module docstring or `_issue16` file.
- `issue-linking-requires-docstring-discipline-not-ci` — No documented or tool-enforced issue→test convention exists in `CLAUDE.md` or `CONTRIBUTING.md`; compliance relies on contributors imitating existing files.
- `issue-25-test-asserts-source-deleted-key-schema` — `test_source_deleted_has_all_required_keys` pins the result dict to exactly `{node_id, old_hash, new_hash, source, source_path, reason}`, which is the concrete contract behind #25's docstring.
