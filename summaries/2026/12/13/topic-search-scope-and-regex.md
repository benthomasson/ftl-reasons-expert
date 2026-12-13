---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Check glob targeting, regex mode, full-line matching, ignored files, cached indexes, and file-length truncation.

## Overview

The observations do **not** contain enough implementation detail to fully explain check-specific **glob targeting, full-line matching, ignored files, cached indexes, or file-length truncation**. They mainly show adjacent behavior: regex search in `reasons/api.py`, truncation in compact/verify paths, embedding/FTS caches, and wiki-related ignore tests.

Also note a path mismatch: `find_check_quotes` looked for `reasons_lib/check_quotes.py` and got “File not found,” while grep hits show `reasons/check_quotes.py`. `reasons_lib/check_stale.py` exists only as a 3-line compatibility shim importing `reasons.check_stale`.

## Glob targeting

There is **no evidence of check-specific glob targeting** in the observations.

- `grep_glob_targeting` searched for `glob|fnmatch|pathspec`. Most hits are the word `global`, not glob logic.
- The only real glob usage shown is in tests: `tests/test_build_wiki.py:869`, `:872`, `:924`, `:946`, and `:1033` use `out.glob("*.md")` to inspect generated wiki Markdown files.
- `reasons/check_quotes.py` is referenced at lines `57` and `60` for compiled regexes, but the observations do not show how files or targets are selected.
- `reasons_lib/check_stale.py` is only a shim, so its target-selection behavior lives in `reasons/check_stale.py`, which is not shown beyond line-level grep matches.

Conclusion: check glob targeting cannot be explained from these observations alone.

## Regex mode

The visible regex mode is for **search**, not for “check” behavior.

- `reasons/api.py:3244` defines `regex: bool = False`.
- `reasons/api.py:3252` and `:3259` document regex search, e.g. `test.*plan`.
- `reasons/api.py:3269` explains that `regex=True` treats the query as a regex instead of FTS5 search.
- `reasons/api.py:3288-3290` switches into regex mode, calls `_warn_regex_experimental()`, then calls `_regex_search(query, net)`.
- `reasons/api.py:3701-3706` defines `_regex_search`, compiles with `re.compile(query, re.IGNORECASE)`, and raises `ValueError` for invalid regexes.
- `reasons/cli.py:3938` exposes `--regex`; `reasons/cli.py:1413-1418` reads it from args and passes it to search.
- Tests in `tests/test_api.py:2050-2071` cover regex matching, case-insensitivity, invalid patterns, and alternation.

`reasons/check_quotes.py:57` and `:60` do contain internal compiled regexes, but those appear to be quote/ellipsis and `path:line` parsing patterns, not a user-facing check regex mode.

## Full-line matching

No full-line matching implementation is visible.

- `grep_full_line` searched for `full_line|full-line|whole_line|exact_line` and returned `0` matches.
- `reasons/check_quotes.py:60` has `_LINE_SUFFIX`, but its regex parses `path:first-last` style references, not full source-line equality.

Conclusion: full-line matching is unsupported by the observations. The relevant code would need to be inspected directly.

## Ignored files

The ignore-related hits are mostly unrelated or test-specific.

- `tests/test_build_wiki.py:765` covers manifest paths outside the target directory being ignored.
- `tests/test_build_wiki.py:965` covers a spelling variant of a user file inside the directory being ignored.
- `tests/test_build_wiki.py:973` covers a file in a subdirectory being ignored.
- `tests/test_build_wiki.py:981` covers a case variant of a page being ignored.
- `reasons/export_card.py:145` says `reasons.db` is gitignored.
- `reasons/check_quotes.py:10` and `:20` discuss ignored quote marks, not ignored files.

Conclusion: there is no shown check-specific ignored-file configuration or matching logic. The observations only demonstrate ignore behavior in wiki tests and unrelated docs.

## Cached indexes

The cache/index grep has `509` total matches, but only a sample is shown. The visible cache/index behavior is not check-specific.

- `reasons/cluster.py:41` initializes `self._cache = {}`.
- `reasons/cluster.py:44-74` uses that cache to avoid re-embedding previously seen belief texts.
- `reasons/cluster.py:91-118` accepts an optional `ClusterCache` and uses `cache.embed(beliefs)`.
- `reasons/ask.py:220` and `:252` reference an FTS5 index for search.
- `reasons/storage.py:105` mentions an ignored file that readers skip and `reasons embed` removes.

Conclusion: cached indexes for the check pipeline are not shown. The only directly interpretable caches are the embedding cache and FTS index.

## File-length truncation

The observations show truncation in several places, but not a clear check-specific file-length truncation policy.

- `reasons/compact.py:21` defines `truncate: bool = True`.
- `reasons/compact.py:33` documents truncating node text to 80 chars.
- `reasons/compact.py:60` implements that: `if truncate and len(t) > 80`.
- `reasons/api.py:3036`, `:3066`, and `:3082` pass truncation through the public compact API.
- `reasons/cli.py:3918` exposes `--no-truncate`.
- `reasons/verify.py:55` says file content is truncated to `MAX_SOURCE_CHARS`.
- `reasons/verify.py:70` implements it and appends `[... truncated ...]`.
- `reasons/check_stale.py:194` and `:313` mention truncated hashes, not file-length truncation.
- `reasons/cli.py:1158-1184` handles and warns about truncated source hashes.

Conclusion: compact truncation is node-text truncation, and verify truncation applies to fetched source content via `MAX_SOURCE_CHARS`. There is no shown evidence of a check-specific file-length truncation limit.

## Topics to Explore

- [file] `reasons/check_quotes.py` — Inspect the real check implementation for target selection, line matching, ignored files, and truncation behavior; only lines 57, 60, 10, 20, and 310 appear in the observations.
- [file] `reasons/check_stale.py` — Review whether stale-source checks have their own glob, ignore, cache, or file-length handling; the observed `reasons_lib` file is only a shim.
- [function] `reasons/api.py:_regex_search` — Compare user-facing search regex behavior with any check-specific regex mode.
- [file] `reasons/cli.py` — Find where check commands and flags are wired, especially `--regex` at line 3938 and `--no-truncate` at line 3918.
- [general] `check-targeting-config` — Locate configuration or CLI parsing that defines check globs, ignore rules, cached indexes, and maximum source file length.

## Beliefs

- `check-quotes-path-mismatch` — `reasons_lib/check_quotes.py` was not found, while regex hits reference `reasons/check_quotes.py`; `reasons_lib/check_stale.py` is a 3-line shim importing `reasons.check_stale`.
- `api-search-regex-uses-re-ignorecase` — `reasons/api.py:_regex_search` compiles the query with `re.IGNORECASE` and raises `ValueError` for invalid regex patterns.
- `api-search-regex-is-experimental` — `reasons/api.py:3288-3290` calls `_warn_regex_experimental()` before executing `_regex_search(query, net)`.
- `compact-truncates-node-text-at-80-chars` — `reasons/compact.py:60` truncates node text when `truncate` is true and text length exceeds 80 characters.
- `verify-truncates-source-content-at-max-source-chars` — `reasons/verify.py:70` truncates fetched file content to `MAX_SOURCE_CHARS` and appends `[... truncated ...]`.
