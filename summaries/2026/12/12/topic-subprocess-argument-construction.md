---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Audit whether diff flags are assembled from variables, config, or split arguments such as `"-U", "0"` rather than literal `"-U0"`.

# Audit: Diff Flag Assembly in `reasons/check_stale.py`

## Summary

The evidence indicates that diff flags in this codebase are written as **literal combined strings** (e.g. `"-U0"`, `"--quiet"`), not:

- assembled from a variable (`diff_flags`, `context_lines`, …),
- read from config/env, or
- split into separate argv entries (`"-U", "0"`).

Only one diff site actually carries the `-U` flag, and it uses the literal `"-U0"` form. However, the search results contain a **contradiction** that limits confidence: the pattern `-U` returned 0 matches even though `-U0` plainly exists at `reasons/check_stale.py:514`. So this audit relies on the `git.*diff` search and the direct file read, not on the `-U` / `unified` searches.

## Evidence

### 1. The only `-U` flag is literal `"-U0"`

From `search_git_diff_invocations`:

```python
# reasons/check_stale.py:514
["git", "diff", "-U0", since_sha, "--", str(filepath.name)]
```

- The flag is a single string literal `"-U0"`.
- It is **not** split into `"-U", "0"`.
- It is **not** assembled from a variable or config; `since_sha` is the baseline SHA and `str(filepath.name)` is the path — neither is a flag.

The surrounding subprocess call is at `reasons/check_stale.py:513` (per `search_subprocess_invocations`). This appears to be the "where do pinned lines stand now, by the diff since `since_sha`" path described in the docstring at line 505.

### 2. The other diff call uses a literal `"--quiet"`

```python
# reasons/check_stale.py:436
["git", "diff", "--quiet", "HEAD", "--", str(filepath.name)]
```

Also a literal string; no variable, no config, no split. Wrapped by `subprocess.run` at line 435, used by `file_changed_since`.

### 3. No diff-flag variables were found

`search_diff_argument_variables` (patterns `diff_(flags|args)|diff_flags|diff_args|context_lines`) returned **0 matches**. Combined with (1) and (2), there is no evidence of a variable-bag or config-driven flag assembly for diff in the searched code.

The only configuration visible in `check_stale` is repository paths (`network.repos`, `repos` dict, `db_dir`) — used for resolving source paths, not for building diff argv.

### 4. Why `-U0` is the combined form

Line 527 feeds the raw diff output into `parse_diff_hunks_full(diff)`:

```python
parse_diff_hunks_full(diff), line_start, line_end)
```

`parse_diff_hunks_full` is documented at line 464 as parsing hunk headers into `(old_start, old_count, new_start, new_count)`. The test at `tests/test_pin_sources.py:307-308` explicitly asserts:

```python
diff = "@@ -89,0 +90,3 @@\n"
assert parse_diff_hunks(diff) == []
```

That `-89,0`/`+90,3` form is the zero-context hunk shape produced by `git diff -U0`. So the parser is designed for the output of the combined `"-U0"` literal — the two are coupled.

### 5. No split-argument form found

Nowhere in the observations do we see `"-U", "0"` as adjacent argv entries. The only list-argument constructions for git diff are:

- `["git", "diff", "--quiet", "HEAD", "--", str(filepath.name)]` (line 436)
- `["git", "diff", "-U0", since_sha, "--", str(filepath.name)]` (line 514)

Both combine flag + value into a single literal.

### 6. Search-result inconsistency (limitation)

`search_context_flags` (pattern `-U`) and `search_unified_flag` (pattern `--unified|unified`) both returned 0, yet line 514 contains `-U0`. This strongly suggests:

- the search tool interpreted the leading `-` as a CLI flag (e.g. `grep -U`), or
- the pattern was applied in a way that excludes `"-U0"` (e.g. word-boundary semantics, or scope restrictions).

Given that, the audit conclusion rests on the `git.*diff` search (which *did* surface line 514) and the direct file read — not on the searches that returned zero. This is worth re-running with a properly escaped pattern like `"-U\d?"` or `-U0`.

### 7. Coverage gaps

- The direct read of `reasons/check_stale.py` returned only the first 300 of 765 lines. Lines 405, 423, 435, 513, 545 contain `subprocess.run` calls (per `search_subprocess_invocations`), but only 435/513 have their argv lines surfaced by the diff search. The other three (`405`, `423`, `545`) are almost certainly `git log`, `git show`, or similar supporting `get_file_commit_sha` / `git_pinned_lines_hash` / `file_changed_since` — but their flag assembly is not visible in the provided observations.
- The searches did not surface any other file with a git-diff invocation. `reasons/ask.py`, `reasons/llm.py`, and `reasons/cli.py` contain subprocess calls, but these are LLM CLI invocations (see `reasons/llm.py:302` `subprocess.run(`), not git diff, and no diff flags are visible there.
- Tests (`tests/test_pin_sources.py:291-315`) exercise the *parser*, not the flag assembly, so they do not constrain the argv form.

## Verdict

**Literal combined form is used; variable/config/split forms are not observed.** The one `-U` flag is `"-U0"` at `reasons/check_stale.py:514`, consistent with the zero-context hunk parser it feeds. However, the initial `-U` / `unified` searches were unreliable (0 matches despite `-U0` existing), so the conclusion depends on the `git.*diff` search plus the file read. The three unexplained `subprocess.run` sites (405, 423, 545) should be inspected directly before fully clearing the audit.

## Topics to Explore

- [function] `reasons/check_stale.py:parse_diff_hunks_full` — Confirm the parser's assumptions match zero-context (`-U0`) hunks and would *not* silently misbehave if `-U0` were changed to `-U3`.
- [file] `reasons/check_stale.py` — Read lines 400–550 directly to see the full argv, `stdin`, `timeout`, and `check=` for all five `subprocess.run` sites (405, 423, 435, 513, 545).
- [general] `git-diff-flag-audit` — Re-run searches with escaped regexes (e.g. `"-U\d?"`, `git\s+diff`) across the whole repo, since the original `-U` search appears to have been mishandled.
- [function] `reasons/check_stale.py:file_changed_since` — Uses `git diff --quiet HEAD -- <file>` (line 436); verify exit-code handling is correct for the "changed vs. unchanged" contract.
- [file] `tests/test_pin_sources.py` — Hunk-parsing tests at lines 291–315 encode the zero-context hunk formats; useful for understanding why `-U0` was chosen.

## Beliefs

- `diff-U-flag-is-literal` — The only observed `-U` flag is a literal argv entry `"-U0"` at `reasons/check_stale.py:514`, not split or variable-assembled.
- `diff-quiet-flag-is-literal` — `"--quiet"` is a literal argv entry at `reasons/check_stale.py:436`, not sourced from config or a variable.
- `no-diff-flag-variable-search-hits` — Patterns for `diff_flags|diff_args|context_lines` return zero matches, consistent with inline literals for git-diff flags.
- `zero-context-required-by-hunk-parser` — `-U0` output is what `parse_diff_hunks_full` and `parse_diff_hunks` consume (tests at `tests/test_pin_sources.py:291-315` include zero-context hunks like `@@ -89,0 +90,3 @@`).
- `dash-U-search-is-unreliable` — The `-U` search returned 0 despite `-U0` existing at line 514, so any conclusion must be based on the `git.*diff` search and the file read, not the `-U`/`unified` searches.
