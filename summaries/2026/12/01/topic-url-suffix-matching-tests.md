---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Add tests for query strings, fragments, encoded paths, trailing slashes, and path-boundary false positives.

## What this task is asking for

The task is to add unit tests around source-URL pinning, specifically for `pin_source_url` in `reasons/check_stale.py`. The existing coverage lives in `tests/test_pin_sources.py` under `TestPinSourceUrl`, and already tests basic GitHub `blob` URL rewriting, non-GitHub URL preservation, arbitrary branch names, and slashed branch names when `source_path` is supplied.

The new tests should pin down behavior for URL edge cases that are easy to break with string/regex-based rewriting:

- query strings
- fragments
- percent-encoded path segments
- trailing slashes
- path-boundary false positives when matching `source_path`

The observations show no existing coverage for these cases: `find_existing_url_edge_case_tests` returned zero matches for `query|fragment|encoded|trailing|boundary`. They also show no obvious URL-parsing library usage: `find_url_parsing_logic` returned zero matches for `urllib.parse`, `urlparse`, `urlsplit`, `parse_qs`, or `unquote`. That makes these tests especially valuable because the implementation may be doing manual string/regex splitting.

## Where the tests belong

Add new methods to `TestPinSourceUrl` in `tests/test_pin_sources.py`. That class already imports and exercises `pin_source_url` from `reasons.check_stale`.

Existing tests in that class include:

- `test_rewrites_branch_url`
- `test_preserves_non_github_url`
- `test_rewrites_any_branch`
- `test_rewrites_slashed_branch_with_source_path`

The last one is important because it shows `pin_source_url` accepts an optional `source_path` argument:

```python
pin_source_url(url, sha, source_path="src/main.py")
```

That `source_path` argument is likely the source of path-boundary false positives: the implementation must match `source_path` as a real path segment, not merely as an arbitrary substring.

## Suggested test cases

### Query strings

Input:

```text
https://github.com/owner/repo/blob/main/path/to/file.py?raw=1
```

Expected:

```text
https://github.com/owner/repo/blob/<sha>/path/to/file.py?raw=1
```

Assert that the query string is preserved and does not get included in the branch/path replacement.

Also consider a query string combined with a fragment:

```text
https://github.com/owner/repo/blob/main/path/to/file.py?raw=1#L10
```

### Fragments

Input:

```text
https://github.com/owner/repo/blob/main/path/to/file.py#L10-L20
```

Expected:

```text
https://github.com/owner/repo/blob/<sha>/path/to/file.py#L10-L20
```

The fragment should be preserved exactly.

### Encoded paths

Input:

```text
https://github.com/owner/repo/blob/main/path/to/file%20name.py
```

Expected:

```text
https://github.com/owner/repo/blob/<sha>/path/to/file%20name.py
```

Also test an encoded slash such as `%2F`:

```text
https://github.com/owner/repo/blob/main/path/to/dir%2Ffile.py
```

Expected: `%2F` remains `%2F`; it should not become a literal `/`. This is important because decoding/re-encoding URL paths can silently change behavior.

If testing `source_path`, use the encoded form:

```text
source_path="path/to/file%20name.py"
```

and assert it matches the encoded path.

### Trailing slashes

Input:

```text
https://github.com/owner/repo/blob/main/path/to/dir/
```

Expected:

```text
https://github.com/owner/repo/blob/<sha>/path/to/dir/
```

Also test a trailing slash plus query/fragment:

```text
https://github.com/owner/repo/blob/main/path/to/dir/?raw=1#section
```

Expected:

```text
https://github.com/owner/repo/blob/<sha>/path/to/dir/?raw=1#section
```

### Path-boundary false positives

This is the most important architectural edge case. If `pin_source_url` searches for `source_path` as a plain substring, it can rewrite the wrong part of the URL.

A negative case:

```text
url = "https://github.com/owner/repo/blob/main/othersrc/main.py"
source_path = "src/main.py"
```

The string `"src/main.py"` appears inside `"othersrc/main.py"`, but it is not a path-boundary match because it is preceded by `r`, not `/` or the start of the path. Expected behavior: do not rewrite at that false-positive location, likely return the URL unchanged.

Another negative case:

```text
url = "https://github.com/owner/repo/blob/main/src/domain.py"
source_path = "main.py"
```

`"main.py"` is a substring of `"domain.py"`, but it is not a whole path segment. Expected: no match / no rewrite.

A positive boundary case already exists in spirit:

```text
url = "https://github.com/owner/repo/blob/feature/fix/src/main.py"
source_path = "src/main.py"
```

This should match because `src/main.py` starts after a `/`.

## What is missing from the observations

The actual implementation of `pin_source_url` in `reasons/check_stale.py` is not included in the observations. To finalize exact expected values, inspect that function and any helper it uses. The key questions are:

- Does it use regex, `str.split`, or string replacement?
- Does it preserve query strings and fragments today?
- Does it decode/re-encode percent escapes?
- How does `source_path` get used to disambiguate slashed branch names?
- Does it raise on an unmatched `source_path`, or return the URL unchanged?

Also, `read_pin_sources_tests` only returned the first 300 lines of the 507-line test file. The pattern search suggests no edge-case tests exist, but inspect the remaining lines to avoid duplicating a test that was not shown.

## Topics to Explore

- [function] `reasons/check_stale.py:pin_source_url` — The function under test; inspect its URL splitting and `source_path` matching logic before writing exact assertions.
- [file] `tests/test_pin_sources.py` — Contains `TestPinSourceUrl` and related fixtures; extend this class with the new edge-case tests.
- [function] `reasons/check_stale.py:pin_sources` — The integration path that calls URL pinning when `pin_urls=True`; check whether an end-to-end test is warranted.
- [general] `url-parsing-strategy` — Determine whether the code uses regex/string splitting or `urllib.parse`; this explains why encoded paths and fragments are risky.
- [function] `reasons/check_stale.py:resolve_source_path` — Relevant to how encoded or trailing-slash source paths are resolved locally.

## Beliefs

- `pin-source-url-is-imported-from-check-stale` — `tests/test_pin_sources.py` imports `pin_source_url` from `reasons.check_stale`.
- `test-pin-source-url-has-basic-rewrite-coverage` — `TestPinSourceUrl` already covers basic GitHub branch replacement, non-GitHub preservation, arbitrary branch names, and slashed branch names with `source_path`.
- `pin-source-url-accepts-optional-source-path` — `pin_source_url` accepts an optional `source_path` argument, as exercised by `test_rewrites_slashed_branch_with_source_path`.
- `no-url-parsing-library-matches` — The observation search found zero uses of `urllib.parse`, `urlparse`, `urlsplit`, `parse_qs`, or `unquote`.
- `url-edge-case-tests-absent` — The observation search found zero existing tests matching query, fragment, encoded, trailing, or boundary.
