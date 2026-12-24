---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Understand how `/blob/<ref>/<path>` encodes refs and paths and why GitHub itself can resolve slashed refs.

# How `/blob/<ref>/<path>` encodes refs and paths

## The grammar, and where it breaks

A GitHub blob URL has this shape:

```
https://github.com/<owner>/<repo>/blob/<ref>/<path>
```

- `<owner>` and `<repo>` are **guaranteed** to be single, slash-free segments — GitHub usernames and repo names cannot contain `/`. The regex at `reasons/check_stale.py:577` encodes exactly this guarantee: `[^/]+` twice.
- `<ref>` is a git ref: a branch, a tag, or a commit SHA. And here's the problem — **git allows slashes in branch names** (`feature/fix`, `release/1.2`). The branch `feature/fix` lives at `refs/heads/feature/fix`.
- `<path>` is the file path at that ref.

The URL grammar has **no delimiter between `<ref>` and `<path>`**. So this string is ambiguous:

```
.../blob/feature/fix/src/main.py
```

Is that ref `feature` + path `fix/src/main.py`, or ref `feature/fix` + path `src/main.py`? Both parses are grammatically valid. The boundary is simply not encoded in the URL.

## Why GitHub can resolve it

GitHub resolves the ambiguity with **out-of-band knowledge the URL doesn't carry**: the repository's actual ref inventory. When GitHub routes `/blob/<rest>`, it tests candidate boundaries of `<rest>` against the real branch/tag/SHA list, then checks the remaining suffix against the file tree at the resolved ref. A 40-hex-character segment is recognized as a commit SHA outright. So GitHub can determine that `feature/fix` is a branch and `src/main.py` is a file on it.

A local function holding only the URL string has no such inventory — it cannot, in general, find the boundary. (Git itself constrains the problem somewhat: `feature` and `feature/fix` cannot *both* be branches — the refs directory forbids a file/dir name collision — so branch-vs-branch ambiguity is structurally impossible. But branch-vs-tag collisions, and branch-prefix-vs-path collisions, remain, and GitHub resolves those by its own precedence rules.)

## What `pin_source_url` does about it

`pin_source_url` in `reasons/check_stale.py` (the function whose regex sits at line 577; its docstring, ending at line 575 with "…of the URL (handles branch names containing slashes)", names this exact concern) rewrites the ref portion of a GitHub blob URL to a commit SHA. Its regex is instructive:

```python
m = re.match(r'(https://github\.com/[^/]+/[^/]+/blob/).+', url)   # line 577
```

Note what it deliberately does **not** do: it does not capture the ref as `[^/]+`, because that would fail on slashed refs. It captures only the unambiguous prefix through `/blob/` and defers the ref/path split to other logic. That logic has two modes, visible in the test contract (`tests/test_pin_sources.py`, `TestPinSourceUrl`):

1. **Single-segment assumption (no `source_path`)** — the first segment after `/blob/` is the ref. `test_rewrites_branch_url` (lines 95–98) and `test_rewrites_any_branch` (lines 106–109) exercise this with `main` and `feature-branch` — refs without slashes, where the assumption holds.
2. **Explicit `source_path`** — the caller states where the path starts. `test_rewrites_slashed_branch_with_source_path` (lines 112–115) is the crucial one:

   ```python
   url = "https://github.com/owner/repo/blob/feature/fix/src/main.py"
   result = pin_source_url(url, sha, source_path="src/main.py")
   assert result == f"https://github.com/owner/repo/blob/{sha}/src/main.py"
   ```

   The function knows the URL must end in `/src/main.py`, so the ref is everything between `/blob/` and that suffix — the **two-segment** branch `feature/fix` — and the whole ref is replaced. Under the naive first-segment split, this would have produced `/blob/<sha>/fix/src/main.py`: a URL pointing at a *different file on a different branch*, silently wrong. `source_path` is the local stand-in for GitHub's ref list.

Non-GitHub URLs pass through untouched (`test_preserves_non_github_url`, lines 100–102), since the grammar being rewritten is GitHub's own.

## Pinning to a SHA eliminates the ambiguity permanently

The SHA substituted in is a full 40-character commit hash (`"abc123def456" * 3 + "abcd"` at line 96; `"a" * 40`, `"b" * 40` later — matching what `get_file_commit_sha` returns, per `test_returns_sha_for_tracked_file`). That matters for two reasons:

- **It makes the URL unambiguous for all future consumers.** A SHA is one slash-free segment, so `/blob/<sha>/<path>` can be split at the first `/` by even the naivest parser. The rewrite normalizes the URL into the unambiguous corner of the grammar.
- **It freezes a moving target.** A branch ref drifts as commits land; a SHA doesn't. `pin_sources(..., pin_urls=True)` (exercised at `tests/test_pin_sources.py:181–185`) stores `pinned_sha` plus `verified_at` in node metadata, and `check_stale(git_aware=True)` later uses that SHA via `file_changed_since(path, pinned_sha)` to skip content hashing when no commit touched the file since the pin.

So the design split is: **GitHub resolves ambiguity with server-side knowledge; this codebase eliminates it** — by pinning refs to SHAs, and by taking `source_path` as the disambiguator for the slashed-ref case it can't otherwise parse.

## What the observations don't show

The returned window of `reasons/check_stale.py` covers lines 0–400 of 765; everything past the `# --- Git-aware pinning ---` marker — including the body of `pin_source_url` — was not returned. So we cannot confirm: the exact split logic (how `source_path` is matched against the URL suffix, and whether a mismatch is detected or silently mis-rewrites); what happens for a slashed ref with *no* `source_path` (no test covers that case); and how `pin_sources` derives the `source_path` it presumably passes — from `node.source`, or from the resolved file's path relative to the repo root (the two coincide in `test_pin_urls_rewrites_source_url`, where both are `source.md`).

## Topics to Explore

- [function] `reasons/check_stale.py:pin_source_url` — The implementation sits past the observed window (around line 577 of 765); read it to see how it splits ref from path with and without `source_path`, and what it does when `source_path` doesn't match the URL suffix.
- [function] `reasons/check_stale.py:pin_sources` — How the batch pinner derives the `source_path` it passes to `pin_source_url`, and how `pin_urls=True` threads the per-node rewrite into the pinning flow.
- [function] `reasons/check_stale.py:get_file_commit_sha` — The git plumbing behind the 40-char SHA that replaces branch refs, and why it returns `None` for untracked files or paths outside a repository.
- [general] `github-ref-path-disambiguation` — How GitHub's router actually picks the ref/path split when multiple parses are valid (branch-vs-tag namespace collisions, branch-prefix-vs-path), given git's own constraint that `feature` and `feature/fix` branches cannot coexist.
- [function] `reasons/check_stale.py:file_changed_since` — The downstream consumer of `pinned_sha` in `check_stale(git_aware=True)`; understanding it closes the loop from URL rewrite to staleness verdict.

## Beliefs

- `pin-source-url-replaces-ref-only` — `pin_source_url` swaps the ref portion of a GitHub blob URL for the given SHA while leaving owner, repo, and file path segments intact (`tests/test_pin_sources.py:95-98`).
- `slashed-ref-rewrite-requires-source-path` — For `.../blob/feature/fix/src/main.py`, only the `source_path="src/main.py"` argument lets `pin_source_url` replace the full two-segment ref `feature/fix`; the default single-segment parse would treat `feature` as the ref and leave `fix/` in the path (`tests/test_pin_sources.py:112-115`).
- `pin-source-url-preserves-non-github-urls` — URLs not matching the `https://github.com/<owner>/<repo>/blob/` prefix are returned unchanged, because the rewrite regex only matches GitHub blob URLs (`reasons/check_stale.py:577`, `tests/test_pin_sources.py:100-102`).
- `pinned-url-ref-is-single-segment-sha` — The SHA written into a pinned `source_url` is a full 40-character commit hash from `get_file_commit_sha`, so the ref occupies exactly one slash-free segment and the ref/path boundary becomes unambiguous to any parser.
- `pinned-sha-drives-git-aware-staleness` — `check_stale(git_aware=True)` reads `pinned_sha` from node metadata and skips content hashing entirely when `file_changed_since(path, pinned_sha)` reports no commits touched the file.
