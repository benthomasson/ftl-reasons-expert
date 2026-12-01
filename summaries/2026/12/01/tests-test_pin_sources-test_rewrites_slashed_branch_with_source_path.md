---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: test_rewrites_slashed_branch_with_source_path in tests/test_pin_sources.py

# `test_rewrites_slashed_branch_with_source_path`

## Purpose

This test covers a specific ambiguity in `pin_source_url`: **a GitHub branch name that itself contains a slash** (e.g. `feature/fix`). Because a blob URL like `.../blob/feature/fix/src/main.py` has no delimiter between "branch" and "file path", the parser cannot know from the URL alone whether the branch is `feature` (with file path `fix/src/main.py`) or `feature/fix` (with file path `src/main.py`). The test asserts that when the caller passes an explicit `source_path="src/main.py"`, `pin_source_url` resolves this ambiguity correctly and rewrites the branch to the pinned SHA.

Without `source_path`, a naïve "first segment after `/blob/` is the branch" strategy would produce `.../blob/<sha>/fix/src/main.py`, which points at the wrong content. This test exists to lock in the correct behavior for slashed branches, which are common in GitFlow-style workflows.

## Contract

- **Precondition:** `pin_source_url` must accept a `source_path` keyword argument. The `source_path` must correspond to the trailing portion of the URL path that follows the branch.
- **Postcondition:** Given a GitHub `blob` URL, a matching `source_path`, and a SHA, the returned string is `<scheme>://<host>/<owner>/<repo>/blob/<sha>/<source_path>`.
- **Invariants verified by the test:**
  - The entire branch segment — including slashes — is replaced by `sha`.
  - The owner (`owner`), repo (`repo`), and file path (`src/main.py`) segments are preserved verbatim.
  - The `/blob/` marker is retained.

## Parameters

The test itself is parameterless (only `self`). The interesting "parameters" are the values it feeds into `pin_source_url`:

| Value | Meaning / Edge case |
|---|---|
| `url = ".../blob/feature/fix/src/main.py"` | GitHub blob URL where the branch is `feature/fix` (two path segments). This is the ambiguous case the test targets. |
| `sha = "b" * 40` | A 40-character hex string. The test only checks string substitution, not SHA validity — so any 40 chars would pass here. |
| `source_path = "src/main.py"` | Caller-supplied file path used to disambiguate branch vs. file path in the URL. The test relies on `source_path` being an exact suffix of the URL path (`.../feature/fix/src/main.py` ends with `/src/main.py`). |

## Return Value

`pin_source_url` is expected to return a `str`. This test asserts exact string equality against:

```
https://github.com/owner/repo/blob/bbbb…bbbb/src/main.py
```

Any deviation (wrong branch split, dropped segments, encoding changes) fails the assertion. The test implies the caller can rely on a well-formed, byte-identical URL result for these inputs.

## Algorithm

From the caller/test perspective, the underlying `pin_source_url` logic must be something like:

1. **Classify the URL.** Confirm it is a GitHub blob URL of the form `https://github.com/<owner>/<repo>/blob/<branch>/<path...>`. Non-GitHub URLs are supposed to be returned unchanged (covered by `test_preserves_non_github_url`).
2. **Locate the branch boundary.** From the end of the URL path, strip the known `source_path` suffix (e.g. `/src/main.py`). Everything between `/blob/` and that suffix is the branch — here `feature/fix`.
3. **Rewrite the branch.** Replace the entire branch segment with the given `sha`.
4. **Reassemble.** Join scheme + netloc + owner/repo + `/blob/` + `sha` + `/` + `source_path`.

The crucial step is (2): the branch is computed by *subtracting* the known file path from the URL tail, not by splitting on the first `/`.

## Side Effects

None. The test method itself is pure; `pin_source_url` is expected to be a pure function (returns a string). No I/O, no network calls, no state mutation.

## Error Handling

This specific test does not exercise error paths — it's a single happy-path assertion. It implicitly relies on:

- `pin_source_url` **not raising** for a valid URL + valid `source_path`.
- Silent, unspecified behavior if `source_path` does not match the URL suffix (not tested here; likely the function falls back to first-segment branch detection, but only `pin_source_url`'s own tests would confirm).

Broader error handling for `pin_source_url` must be inspected in `reasons/check_stale.py` — the test file's sibling tests (`test_preserves_non_github_url`, `test_rewrites_any_branch`) show that non-GitHub inputs are expected to pass through unchanged.

## Usage Patterns

This is the pattern exercised by `pin_sources(..., pin_urls=True)` in `TestPinSources.test_pin_urls_rewrites_source_url`:

```python
pin_source_url(node.source_url, node.metadata["pinned_sha"], source_path=node.source)
```

Callers therefore must:

- Have the source's local path available (the `source` attribute) so it can be forwarded as `source_path`.
- Ensure `source_path` matches the URL's file path suffix — otherwise disambiguation is not possible.

The test guards against a regression where a later refactor might "simplify" `pin_source_url` to take the first segment as the branch, silently breaking slashed-branch URLs.

## Dependencies

- **`reasons.check_stale.pin_source_url`** — the function under test (imported at the top of the file).
- **`pytest`** — provides the runner; this class (`TestPinSourceUrl`) uses plain asserts.
- **Sibling tests in the same class** establish the broader contract: `test_rewrites_branch_url`, `test_preserves_non_github_url`, `test_rewrites_any_branch`. This test is the "slashed branch + explicit source_path" corner of that matrix.

### Assumptions not enforced by the type system

- `source_path` is a *suffix* of the URL path — not validated structurally; a mismatched `source_path` has unspecified behavior.
- `sha` is a 40-char hex string; the test uses `"b"*40` but the type is just `str`.
- The URL is a GitHub blob URL with a branch that legitimately contains slashes — nothing in the type signature distinguishes slashed from unslashed branches.
- The branch segment is required to appear *after* `/blob/` and *before* `source_path`; if a repo has a subdirectory named `blob` this inference could be wrong.

## Topics to Explore

- [function] `reasons/check_stale.py:pin_source_url` — The actual implementation; confirm how it locates the branch boundary and what happens when `source_path` does not match.
- [function] `reasons/check_stale.py:pin_sources` — The main caller that supplies `source_path` when `pin_urls=True`.
- [file] `reasons/check_stale.py` — Contains all git-aware pinning logic (`pin_lines`, `pin_update`, `check_stale`).
- [general] `github-url-parsing-of-slashed-branches` — How other tools (e.g. `gh`, `git-cliff`) disambiguate branch names containing `/`.
- [general] `git-flow-branching-conventions` — Why `feature/...`, `release/...`, `hotfix/...` branches produce the slashed-branch ambiguity in the first place.

## Beliefs

- `pin-source-url-requires-source-path-for-slashed-branches` — For GitHub blob URLs whose branch name contains a slash, correct pinning requires the caller to pass `source_path`; the URL alone is ambiguous.
- `pin-source-url-accepts-source-path-keyword` — `pin_source_url` exposes a `source_path` keyword argument used to disambiguate branch from file path.
- `pin-source-url-replaces-whole-branch-with-sha` — `pin_source_url` replaces the entire branch segment (including embedded slashes) with the supplied SHA, producing `.../blob/<sha>/src/main.py`.
- `pin-source-url-preserves-repo-and-path-segments` — Owner, repo, and file path segments are preserved verbatim; only the branch segment is mutated.
- `pin-source-url-is-a-pure-string-transform` — The function has no observable side effects and returns a new string; the test performs exact string equality only.
