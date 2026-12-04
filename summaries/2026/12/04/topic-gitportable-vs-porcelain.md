---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Distinguish plumbing commands (`ls-files`, `ls-tree`, `cat-file`) from porcelain (`status`, `diff`); only plumbing is safe to parse for authoritative decisions.

# Plumbing vs. porcelain: the rule

Git commands split into two rough layers:

- **Plumbing**: low-level, script-facing commands such as `git ls-files`, `git ls-tree`, `git cat-file`, `git rev-list`, `git diff-index`, `git diff-tree`. Their output is intended to be stable and machine-readable.
- **Porcelain**: human-facing commands such as `git status`, `git diff`, `git log`. Their output is convenient for people, but it can change across versions and is affected by user config, locale, pager settings, diff drivers, `.gitattributes`, textconv, color settings, external diff tools, etc.

The rule is: **porcelain is fine for display or for using a documented exit code, but do not parse porcelain output to make authoritative decisions.** In this codebase, authoritative decisions include “is this source stale?”, “did these pinned lines change?”, and “can we skip SHA-256 hashing?”. A false “unchanged” can leave a stale belief marked fresh.

## What the observations show

The search found **zero plumbing git commands** in the codebase:

- `find_plumbing_git_commands` returned `total_count: 0`.
- No `ls-files`, `ls-tree`, or `cat-file` usage exists.

The porcelain search found only one literal match:

- `tests/test_pin_sources.py:314` contains a test fixture string:  
  `diff = "diff --git a/file.py b/file.py\nindex abc..def\n"`  
  This is test data, not a production git invocation.

However, the subprocess search shows the real git calls are in `reasons/check_stale.py`:

- `reasons/check_stale.py:208` — `get_file_commit_sha` runs `git log -1 --format=%H -- <file>` and parses stdout. `git log` is porcelain; the plumbing equivalent is `git rev-list -1 ... -- <path>`.
- `reasons/check_stale.py:226` — `file_changed_since` runs `git log --format=%H <since_sha>..HEAD -- <file>`.
- `reasons/check_stale.py:238` — `file_changed_since` runs `git diff --quiet HEAD -- <file>`. This does not parse diff output; it uses the exit code. That is safer, but it is still porcelain. The strict plumbing equivalent is `git diff-index --quiet HEAD -- <path>` or `git diff-tree`.
- `reasons/check_stale.py:247` — `TimeoutExpired` returns `True`, forcing fallback to content hashing. The docstring at line 222 explicitly documents this behavior.
- `reasons/check_stale.py:276` — the surrounding function, `file_lines_changed_since`, runs a `git diff`-style subprocess.
- `reasons/check_stale.py:parse_diff_hunks` — parses unified diff hunk headers with a regex like `^@@ -(\d+)(?:,(\d+))? \+\d+(?:,\d+)? @@`. This is the clear violation: it treats porcelain `git diff` output as authoritative.

The porcelain grep under-reported because it searched for literal `git diff` text, while the code invokes git through list-form subprocesses such as `["git", "diff", ...]`. The only literal match was a test fixture.

## Why this matters in this codebase

In `reasons/check_stale.py`, `check_stale` uses `pinned_sha` and optionally `pinned_lines` as a fast path. When `pinned_lines` are present, it calls `file_lines_changed_since`. If that returns `False`, `check_stale` updates metadata and continues **without computing the SHA-256 content hash**.

That makes `parse_diff_hunks` an authority-bearing parser. If `git diff` output is affected by:

- `color.ui` or color-forced output,
- `diff.noprefix`,
- `diff.external`,
- textconv / `.gitattributes`,
- external diff drivers,
- locale or version changes,

then the regex may silently misread the hunk headers. A false “lines unchanged” result skips the content hash fallback and can leave a stale node reported as fresh.

`git diff --quiet` is less risky because the code only uses the exit status, not parsed text. Still, for consistency the safer plumbing replacement is `git diff-index --quiet HEAD -- <path>`.

Note: `git status --porcelain` is a machine-readable exception designed for scripts, but it is still higher-level than plumbing. For authoritative low-level state, prefer `ls-files`, `ls-tree`, `cat-file`, `rev-list`, and `diff-index`/`diff-tree`.

## Recommended direction

- Use `git rev-list -1 <sha> -- <path>` instead of parsing `git log -1 --format=%H`.
- Use `git diff-index --quiet HEAD -- <path>` or `git diff-tree` instead of `git diff` for change detection.
- For line-range checks, avoid parsing `git diff`. Read the blob at the pinned SHA with `git cat-file blob <sha>:<path>` and compare it to the current file in-process, e.g. with `difflib`.
- If you must consume diff output, use plumbing `git diff-tree -U0` and force stable options, but still treat parse failures as “changed” so content hashing runs.
- Document the rule. `find_git_mentions_in_docs` returned zero matches, so there is currently no written guardrail explaining why porcelain parsing is risky here.

## Topics to Explore

- [function] `reasons/check_stale.py:parse_diff_hunks` — The porcelain-diff parser; inspect how hunk headers are interpreted and where a false negative could skip hashing.
- [function] `reasons/check_stale.py:file_changed_since` — Uses `git log` and `git diff --quiet`; compare with plumbing `git diff-index --quiet`.
- [file] `reasons/check_stale.py` — Full git-aware staleness flow, including the `pinned_sha` / `pinned_lines` branches in `check_stale`.
- [general] `plumbing-vs-porcelain-git` — Git documentation on which commands and output formats are intended for scripts.
- [general] `git-config-effects-on-diff-output` — How `color.ui`, `diff.noprefix`, `diff.external`, textconv, and `.gitattributes` can break diff parsers.

## Beliefs

- `no-plumbing-git-commands-in-codebase` — The search found zero invocations of `ls-files`, `ls-tree`, or `cat-file`.
- `check-stale-parses-porcelain-diff-hunks` — `reasons/check_stale.py:parse_diff_hunks` parses `@@ -... +... @@` headers from `git diff` output.
- `check-stale-uses-git-diff-quiet-for-file-changes` — `reasons/check_stale.py:file_changed_since` runs `git diff --quiet HEAD -- <file>` and returns `True` on non-zero exit.
- `git-errors-force-content-hash-fallback` — `file_changed_since` returns `True` on `TimeoutExpired` and non-zero git status, forcing fallback to content hashing.
- `check-stale-skips-hashing-when-pinned-lines-unchanged` — In `check_stale`, a false `file_lines_changed_since` result causes `continue` before SHA-256 content hashing.
