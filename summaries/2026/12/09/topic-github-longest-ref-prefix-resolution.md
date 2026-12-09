---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: The server-side algorithm GitHub uses (try longest candidate ref down to shortest) that this code must emulate to pass the `feature/fix/src/main.py` test.

## What the `feature/fix/src/main.py` test is asserting

The relevant test is in `tests/test_pin_sources.py:112-115`:

```python
url = "https://github.com/owner/repo/blob/feature/fix/src/main.py"
...
result = pin_source_url(url, sha, source_path="src/main.py")
assert result == f"https://github.com/owner/repo/blob/{sha}/src/main.py"
```

So `pin_source_url` must replace whatever part of the URL is the Git ref with the commit `sha`, while preserving the file path `src/main.py`.

This is simple for `main` and `feature-branch`, as shown by `tests/test_pin_sources.py:95-98` and `tests/test_pin_sources.py:106-109`, but ambiguous for `feature/fix` because the ref itself contains a slash.

## The GitHub ref/path ambiguity

A GitHub blob URL has this shape:

```text
https://github.com/{owner}/{repo}/blob/{ref}/{path}
```

The URL does not delimit `{ref}` from `{path}`. For:

```text
https://github.com/owner/repo/blob/feature/fix/src/main.py
```

the portion after `/blob/` is:

```text
feature/fix/src/main.py
```

Possible interpretations include:

- ref = `feature/fix/src/main.py`, path = `""`
- ref = `feature/fix/src`, path = `main.py`
- ref = `feature/fix`, path = `src/main.py`
- ref = `feature`, path = `fix/src/main.py`

GitHub resolves this by considering candidate refs from longest to shortest and using the first candidate that is a valid ref. The remaining segments are the file path.

## The longest-first candidate algorithm this code must emulate

For the test to pass, `pin_source_url` must effectively try candidate refs in this order:

1. `feature/fix/src/main.py` → remaining path `""`
2. `feature/fix/src` → remaining path `main.py`
3. `feature/fix` → remaining path `src/main.py`
4. `feature` → remaining path `fix/src/main.py`

The test supplies `source_path="src/main.py"` at `tests/test_pin_sources.py:114`. That gives the implementation a concrete validation condition: choose the candidate ref whose remaining suffix equals `source_path`.

Under that rule, the first matching candidate is:

```text
ref  = feature/fix
path = src/main.py
```

Then `pin_source_url` should produce:

```text
https://github.com/owner/repo/blob/{sha}/src/main.py
```

which matches the assertion at `tests/test_pin_sources.py:115`.

A conceptual implementation would look like:

```python
segments = rest_after_blob.split("/")
source_segments = source_path.split("/")

# Try longest candidate ref first.
for i in range(len(segments), 0, -1):
    candidate_ref = "/".join(segments[:i])
    candidate_path = "/".join(segments[i:])

    if candidate_path == source_path:
        return f"{base}{sha}/{candidate_path}"
```

For `feature/fix/src/main.py`, this returns the split at `feature/fix` + `src/main.py`.

If the code instead split at the first slash, it would incorrectly treat the ref as `feature` and the path as `fix/src/main.py`, producing:

```text
https://github.com/owner/repo/blob/{sha}/fix/src/main.py
```

That would fail the assertion.

If the code split at the last slash, it would treat the ref as `feature/fix/src` and the path as `main.py`, also failing.

## Existing parsing code is insufficient by itself

`reasons/check_stale.py:577` contains:

```python
m = re.match(r'(https://github\.com/[^/]+/[^/]+/blob/).+', url)
```

That regex can capture the stable prefix:

```text
https://github.com/owner/repo/blob/
```

but it does not decide where the ref ends and the file path begins. A candidate-ref loop is still required for slash-containing branch names like `feature/fix`.

The only observed “longest” match is `tests/test_build_wiki.py:406: def test_longest_first(self):`, but the observations do not tie that test to `pin_source_url`. It may indicate a broader longest-first convention in the codebase, but the actual `pin_source_url` implementation is not included in the observations.

## What is missing from the observations

The observations show the failing test and a related GitHub URL regex, but they do not show the implementation of `pin_source_url` or any helper that splits the ref from the path. So the exact candidate-validation mechanism cannot be verified from the provided data.

To implement the test correctly, the missing implementation should either:

- validate candidate refs against known/ref-resolvable branch names, or
- when `source_path` is supplied, use `source_path` as the suffix constraint to select the candidate ref.

## Topics to Explore

- [file] `tests/test_pin_sources.py` — Contains the normal, single-segment branch, and slash-containing branch URL-pinning expectations.
- [general] `pin-source-url-implementation` — Locate the actual `pin_source_url` code and verify whether it uses `source_path`, ref existence checks, or a simple first-slash split.
- [file] `reasons/check_stale.py` — Its GitHub URL regex at line 577 shows an existing URL-prefix parsing approach but does not resolve ambiguous slash-containing refs.
- [function] `tests/test_build_wiki.py:test_longest_first` — The only observed “longest first” test; determine whether it reflects a shared codebase convention or is unrelated.
- [general] `github-slash-branch-resolution` — Explore GitHub’s actual server-side behavior for resolving refs containing `/` in blob URLs.

## Beliefs

- `feature-fix-test-requires-source-path-disambiguation` — The test at `tests/test_pin_sources.py:114` passes `source_path="src/main.py"`, which lets `pin_source_url` identify `feature/fix` as the ref rather than `feature`.
- `pin-source-url-must-preserve-file-path` — The expected result at `tests/test_pin_sources.py:115` keeps `/src/main.py` after replacing the ref with the SHA.
- `longest-first-ref-resolution-picks-feature-fix` — For `feature/fix/src/main.py`, the first longest candidate whose remaining suffix equals `src/main.py` is ref `feature/fix` with path `src/main.py`.
- `check-stale-regex-does-not-resolve-slashed-refs` — The regex at `reasons/check_stale.py:577` captures the GitHub `/blob/` prefix but does not split a slash-containing ref from the file path.
