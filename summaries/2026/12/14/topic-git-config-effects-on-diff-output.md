---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: How `color.ui`, `diff.noprefix`, `diff.external`, textconv, and `.gitattributes` can break diff parsers.

# How Git output settings can break diff parsers

The relevant parser in this codebase is narrow: `parse_diff_hunks` in `reasons/check_stale.py:448` scans only unified-diff hunk headers using the regex at `reasons/check_stale.py:454`:

```python
r'^@@ -(\d+)(?:,(\d+))? \+\d+(?:,\d+)? @@'
```

`parse_diff_hunks_full` does the same thing at `reasons/check_stale.py:463`, with its regex at `reasons/check_stale.py:470`. Both depend on hunk headers beginning exactly with `@@` at the start of a line.

The tests confirm the parser’s assumptions: `tests/test_pin_sources.py:291-308` cover hunk-header parsing, and `tests/test_pin_sources.py:314-315` show that a diff containing only `diff --git`/`index` lines returns `[]` because there is no `@@` hunk.

The search for `textconv|gitattributes|GIT_EXTERNAL_DIFF|diff.external` returned zero matches, so the observed code has no explicit handling for those Git features.

## Failure modes

### `color.ui` / `color.diff`

If `git diff` emits ANSI color codes, a hunk header can look like:

```text
\x1b[36m@@ -10,3 +10,4 @@\x1b[m
```

That line no longer starts with `@@`, so the `^@@` regex in `reasons/check_stale.py:454` and `reasons/check_stale.py:470` will not match. The parser then silently returns no ranges or incomplete ranges.

`color.ui=auto` often disables color when output is piped, but `color.ui=always`, `color.diff=always`, or related config can force color even in programmatic use. The observations did not show explicit `--no-color` or color-stripping handling.

### `diff.noprefix`

`diff.noprefix=true` changes headers from `a/file` / `b/file` to unprefixed paths. That breaks parsers that use `--- a/...`, `+++ b/...`, or `diff --git a/... b/...` to identify files or strip prefixes.

For the observed parser specifically, this is not a direct break: `parse_diff_hunks` and `parse_diff_hunks_full` only read `@@` headers and do not inspect path prefixes. The test at `tests/test_pin_sources.py:314-315` reinforces that file headers alone are ignored.

### `diff.external` / `GIT_EXTERNAL_DIFF`

`diff.external` or `GIT_EXTERNAL_DIFF` can replace Git’s built-in unified diff generator with an external command. The external command’s output is arbitrary and may not contain `@@` hunk headers at all, or may use a different format.

Because `parse_diff_hunks` only recognizes standard hunk headers, custom external output can be silently ignored. The existing test at `tests/test_pin_sources.py:314-315` already demonstrates the symptom: non-hunk input returns `[]`.

There is no observed handling for `GIT_EXTERNAL_DIFF` or `diff.external`.

### textconv

A textconv driver, usually configured through `.gitattributes` plus `diff.<driver>.textconv`, converts file content before diffing. For example, a PDF might be converted to text and then diffed.

The parser may still see `@@` headers, but the line numbers in those headers refer to the textconv output, not necessarily the original source file. If downstream logic treats the parsed old-side ranges from `parse_diff_hunks` as source line numbers, textconv can produce plausible but wrong ranges.

The observed code has no textconv handling.

### `.gitattributes`

`.gitattributes` can change diff behavior per path without changing application code:

- `*.bin -diff` marks files as binary, so Git may emit no textual hunks. The parser sees no `@@` headers and returns `[]`.
- `*.pdf diff=pdftext` can select a textconv driver, changing line-number semantics.
- `diff.<driver>.command` can select a custom external diff for matching paths, producing arbitrary output.
- Other diff-driver settings can change hunk context or formatting.

The parser in `reasons/check_stale.py` has no knowledge of attributes or diff drivers, so any attribute that suppresses or rewrites hunks can cause false negatives or wrong ranges.

## What the observations do not show

The observations do not show the actual production `git diff` invocation. They also do not show whether the caller uses `--no-color`, `--no-ext-diff`, `--no-textconv`, `-c color.ui=false`, or config isolation. So we can identify the parser’s assumptions and the Git failure modes, but cannot prove whether the production invocation is already hardened.

## Topics to Explore

- [function] `reasons/check_stale.py:parse_diff_hunks` — Confirms the old-side range regex and how callers treat empty or partial results.
- [function] `reasons/check_stale.py:parse_diff_hunks_full` — Clarifies old/new hunk-count semantics, especially for pure insertions and transformed diffs.
- [file] `tests/test_pin_sources.py` — Current fixtures cover normal hunk headers and file-header-only input, but not ANSI color, external diff, textconv, or `.gitattributes`.
- [general] `git-diff-subprocess-hardening` — Find the production `git diff` call and verify flags such as `--no-color`, `--no-ext-diff`, and `--no-textconv`.
- [general] `gitattributes-diff-drivers` — Explore how `-diff`, `diff=<driver>`, textconv, and custom diff commands change per-path output.

## Beliefs

- `parse-diff-hunks-requires-uncolored-hunk-headers` — The regex at `reasons/check_stale.py:454` anchors `^@@`, so ANSI-colored hunk headers will not match.
- `parse-diff-hunks-ignores-file-header-only-diffs` — A diff containing only `diff --git` and `index` lines returns `[]`, as asserted at `tests/test_pin_sources.py:314-315`.
- `parse-diff-hunks-does-not-use-path-prefixes` — The observed parser reads only `@@` hunk headers, so `diff.noprefix` does not directly affect it.
- `parse-diff-hunks-full-preserves-pure-insertions` — `parse_diff_hunks_full` keeps hunks with `old_count == 0`, as documented at `reasons/check_stale.py:463-470`, unlike the `parse_diff_hunks` behavior tested at `tests/test_pin_sources.py:307-308`.
- `no-textconv-or-gitattributes-handling-found` — The search for `textconv`, `gitattributes`, `GIT_EXTERNAL_DIFF`, and `diff.external` returned zero matches.
