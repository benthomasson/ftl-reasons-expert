---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Understand how GitHub resolves ambiguous `/blob/` URLs when branch names contain slashes.

## How GitHub resolves ambiguous `/blob/` URLs when branch names contain slashes

### The ambiguity problem

A GitHub URL of the form:

```
https://github.com/owner/repo/blob/<ref>/<path>
```

becomes ambiguous the moment `<ref>` itself can contain slashes. For example, in the URL below:

```python
url = "https://github.com/owner/repo/blob/feature/fix/src/main.py"
```

The parser cannot tell from the URL string alone whether:

- **ref** = `feature` and **path** = `fix/src/main.py`, or
- **ref** = `feature/fix` and **path** = `src/main.py`, or even
- **ref** = `feature/fix/src` and **path** = `main.py`

Any slash-delimited prefix could in principle be a branch (or tag). This is exactly the scenario codified in `tests/test_pin_sources.py:112`.

### What this codebase reveals about the intended behavior

The production implementation lives in `reasons/check_stale.py`, but the observation only captured:

- the docstring at `reasons/check_stale.py:293` — `"""Rewrite GitHub blob URL from branch ref to commit SHA."""`
- the splitter regex at `reasons/check_stale.py:298` — `(https://github\.com/[^/]+/[^/]+/blob/).+`, which isolates the `owner/repo` prefix plus `/blob/` and treats everything after it as an opaque `ref + path` blob.

The function body — the part that actually disambiguates the ref/path boundary — is **not in the observations**.

The tests, however, pin down the intended semantics:

```python
# tests/test_pin_sources.py:106-109  — unambiguous branch
url = "https://github.com/owner/repo/blob/feature-branch/src/main.py"
# → result == "https://github.com/owner/repo/blob/{sha}/src/main.py"

# tests/test_pin_sources.py:112-115 — ambiguous branch
url = "https://github.com/owner/repo/blob/feature/fix/src/main.py"
assert result == f"https://github.com/owner/repo/blob/{sha}/src/main.py"
```

The second assertion is the key one: the resolver is expected to treat **`feature/fix` as the ref** and **`src/main.py` as the path**. Since this cannot be decided from the URL string alone, the implementation must be doing one of:

1. **Querying the GitHub API** to test whether `feature/fix` is a real ref, falling back to `feature` if not.
2. **Resolving against the actual git remote / local checkout** (the module is named `check_stale`, so it likely has repo context).
3. Some deterministic heuristic (e.g., "the last slash-free segment is always the filename, so pick the longest known branch").

The docstring and regex do not tell us which. That is a real gap in the observations.

### How GitHub itself resolves it (conceptual model)

> This is general knowledge about GitHub's behavior, not something visible in the observation dump.

GitHub's server resolves the ambiguity by **testing candidate refs against the repository**, not by parsing the URL. The algorithm is effectively:

1. Try the **longest possible prefix** of the post-`/blob/` segments as a ref (`feature/fix/src/main.py`) — reject if not a ref or if the remaining path is empty.
2. Shrink the candidate ref from the right one segment at a time (`feature/fix/src`, then `feature/fix`, then `feature`).
3. The first prefix that exists in `refs/heads/` or `refs/tags/` wins, and the remainder of the URL is treated as the file path.

This means the *same URL string* can resolve to different `(ref, path)` pairs on different repositories. For example:

- If repo A has a branch `feature/fix`, then `/blob/feature/fix/src/main.py` → ref `feature/fix`, path `src/main.py`.
- If repo B only has a branch `feature`, then the same URL → ref `feature`, path `fix/src/main.py`.

GitHub prefers the **longest matching ref** because that is the interpretation closest to the user's likely intent and it avoids silently truncating a legitimate slash-named branch.

For the `test_pin_sources.py:112` case to be correct, the `check_stale.py` implementation must replicate this longest-prefix rule — most plausibly by calling `GET /repos/{owner}/{repo}/git/refs/heads/...` or the branches endpoint and checking existence of each candidate.

### What is missing from the observations

To fully answer "how *this codebase* resolves it," we would need:

- The body of the function immediately below `reasons/check_stale.py:298` (the function name, HTTP calls, candidate-ref iteration order).
- Whether the tests actually stub a network call or a filesystem lookup — the test body around `tests/test_pin_sources.py:85-120` is not in the dump.
- Any regex or helper used to strip the filename from the end before ref matching.

Without those, the best we can say is: **the module *intends* to mimic GitHub's longest-ref-wins resolution** (per the test at line 112–115), whereas the naive parse would break that URL at the first slash.

### Side note: only `/blob/` is handled

The codebase-wide search for `tree/` returns **zero matches**. So GitHub's sibling URL form for directory views (`/tree/<ref>/<path>`) is not handled at all by this module. Slash-containing refs in `/tree/` URLs would therefore be unresolved by this code — a real functional gap if `check_stale.py` is ever fed a directory URL.

## Topics to Explore

- [file] `reasons/check_stale.py` — The actual URL-rewriting implementation (lines ~293–320) that performs the ref/path disambiguation is not in the observation dump.
- [file] `tests/test_pin_sources.py` — The full test file, especially any fixtures that mock the GitHub API or a local repo, would reveal *how* the resolver learns which prefix is a real ref.
- [general] `github-longest-ref-prefix-resolution` — The server-side algorithm GitHub uses (try longest candidate ref down to shortest) that this code must emulate to pass the `feature/fix/src/main.py` test.
- [general] `github-git-refs-api` — The `GET /repos/{owner}/{repo}/git/refs/heads/{ref}` / branches endpoints typically used to test whether a candidate ref exists.
- [general] `tree-url-gap` — Whether `/tree/<ref>/<path>` directory URLs are handled anywhere else, given the zero-match search for `tree/`.

## Beliefs

- `slashes-in-refs-cause-url-ambiguity` — A `/blob/` URL like `feature/fix/src/main.py` is ambiguous between `ref=feature/fix` / path `src/main.py` and `ref=feature` / path `fix/src/main.py`.
- `test-pin-sources-requires-longest-ref-match` — `tests/test_pin_sources.py:112-115` requires the resolver to treat `feature/fix` as the ref, so a naive first-slash parse would fail that test.
- `check-stale-splits-url-at-blob` — `reasons/check_stale.py:298` splits the URL into `(owner/repo/blob/)` prefix and an opaque `ref + path` suffix using `re.match(r'(https://github\.com/[^/]+/[^/]+/blob/).+', url)`.
- `check-stale-rewrites-branch-to-sha` — `reasons/check_stale.py:293` documents that the function's job is to rewrite the branch ref in a GitHub blob URL to a commit SHA.
- `tree-urls-are-not-handled` — The codebase-wide `tree/` search returned zero matches, so directory-view URLs are not resolved by this module.
