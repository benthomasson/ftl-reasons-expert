---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Explore GitHub’s actual server-side behavior for resolving refs containing `/` in blob URLs.

# GitHub's Slashed-Ref Resolution: What This Codebase Knows, and What It Deliberately Doesn't

## The core problem

A GitHub blob URL has the grammar `https://github.com/{owner}/{repo}/blob/{ref}/{path}` — and **both** `ref` and `path` may contain `/`. The tests make the resulting ambiguity concrete: `https://github.com/owner/repo/blob/feature/fix/src/main.py` (`tests/test_pin_sources.py:112`) could mean ref `feature` + path `fix/src/main.py`, or ref `feature/fix` + path `src/main.py`. The URL string alone cannot distinguish them.

GitHub's server resolves this because it consults the repository's *live ref database* (branches, tags, SHAs) when routing. That's the actual server-side behavior this codebase is built around: the split is per-repo and per-moment, so the same URL resolves in one repo and 404s in another, and no client can parse the tail correctly without side knowledge of the repo's refs. The design of this repo concedes that point rather than reimplementing it.

## The client-side strategy

`pin_source_url` in `reasons/check_stale.py` (docstring at line 572: *"Rewrite GitHub blob URL from branch ref to commit SHA"*; regex at line 577) is the **only** place this repo touches blob-URL grammar:

```python
re.match(r'(https://github\.com/[^/]+/[^/]+/blob/).+', url)
```

Note what it captures: only the *unambiguous* prefix. Owner and repo are single segments by GitHub's grammar (`[^/]+/[^/]+`), and the entire ambiguous `ref/path` tail is left as one undifferentiated `.+`. The function never tries to parse the ref out of the URL. The tests show two ways the tail is then handled:

1. **Refs without slashes** — `test_rewrites_branch_url` (`tests/test_pin_sources.py:95-98`) and `test_rewrites_any_branch` (:106-107) cover `main` and `feature-branch`. A first-segment split is unambiguous here, and the rewrite swaps the ref for a SHA while preserving the path verbatim: `.../blob/main/path/to/file.py` → `.../blob/{sha}/path/to/file.py`.

2. **Refs with slashes** — `test_rewrites_slashed_branch_with_source_path` (:112-115) does **not** guess. The caller passes `source_path="src/main.py"` — the true file path, known from the local checkout — and the function rebuilds the URL as `prefix + sha + source_path`, discarding the ambiguous tail entirely. This test is the codebase's tacit acknowledgment that GitHub's server-side resolution cannot be replicated client-side from the URL string alone.

3. **Unrecognized URLs pass through** — `test_preserves_non_github_url` (:100-104): anything not matching the `https://github.com/{owner}/{repo}/blob/` prefix is returned unchanged. The regex at line 577 doubles as the gate.

## Why a SHA ends the problem

The rewrite target is always a full **40-hex commit SHA** (`"abc123def456" * 3 + "abcd"` at :96; `"a" * 40` and `"b" * 40` at :107, :113), produced locally by `get_file_commit_sha` (its tests assert `len(sha) == 40`). A commit SHA is a valid GitHub ref that can never contain `/`, so the pinned URL `.../blob/{sha}/{path}` has exactly one valid decomposition and survives branch renames and deletions. `pin_sources(..., pin_urls=True)` (see `test_pin_urls_rewrites_source_url`) applies this to a node's `source_url` metadata in place. Direction of travel: URL ambiguity decreases monotonically — the repo only ever rewrites toward slash-free refs.

## What the observations cannot tell us

Two empty searches are diagnostic:

- `find_ref_parsing_functions` (patterns like `parse_ref`, `resolve_ref`) → **0 matches**. There is no ref-resolution logic anywhere in the codebase; ref semantics are always delegated — to the local `git` binary (`get_file_commit_sha`; `git show` via `git_pinned_lines_hash` in `check_stale`'s git-aware path) or to GitHub's server.
- `search_docs_for_github_ref_notes` → **0 matches**. No documentation of GitHub's URL behavior exists in the repo.

Also missing: **the body of `pin_source_url` itself** (only its docstring at line 572 and regex at line 577 were captured). So three questions remain open:

1. **The uncovered case:** what happens with a slashed ref when `source_path` is *not* provided? No test pins this down. If the implementation falls back to a first-`/` split, `.../blob/feature/fix/src/main.py` would become `.../blob/{sha}/fix/src/main.py` — pointing at the wrong file. This is the sharpest unknown.
2. **GitHub's tie-break order:** when a URL admits two valid decompositions (branch `feature` + file `fix/src/main.py` vs. branch `feature/fix` + file `src/main.py`), which does github.com serve? Not answerable from this codebase. Note that git's ref storage prevents two *branches* from being prefix-colliding (`refs/heads/feature` can't be both a file and a directory), but branch-vs-tag collisions (branch `feature`, tag `feature/fix`) are possible, and the ref-vs-path decomposition ambiguity exists regardless.
3. **Repo identity:** nothing verifies that the local repo producing the SHA matches the URL's `owner/repo` — no test covers a mismatch.

In short: this codebase neither implements nor documents GitHub's server-side resolution. It encodes the minimal assumptions needed (two-segment owner/repo prefix; ref-then-path tail; slashed refs exist and are ambiguous) and routes around the ambiguity using locally-known `source_path` and slash-free SHAs.

## Topics to Explore

- [function] `reasons/check_stale.py:pin_source_url` — The function body (around lines 570–620) wasn't captured; read it to learn the tail-splitting fallback when `source_path` is absent — the one case no test covers.
- [function] `reasons/check_stale.py:get_file_commit_sha` — Where the 40-char SHA that makes pinned URLs unambiguous comes from; how it shells out to git and what it returns for untracked or out-of-repo files.
- [file] `tests/test_pin_sources.py` — The full rewrite contract; look for the missing negative cases (slashed ref without `source_path`, local-repo/URL owner-repo mismatch).
- [general] `github-ref-tie-breaking` — Empirically probe github.com's resolution when a URL admits two valid ref/path decompositions; the codebase treats this as a black box, so it must be established externally.
- [general] `git-ref-namespace-rules` — Why two branches can never be each other's prefixes (the `refs/heads` file-vs-directory conflict) but branch/tag collisions can occur — the constraint that shapes which ambiguities GitHub can even face.

## Beliefs

- `pin-source-url-replaces-ref-with-sha` — For a GitHub blob URL whose ref contains no `/`, `pin_source_url` swaps the ref segment for a 40-hex commit SHA while preserving the file path verbatim (tests/test_pin_sources.py:95-98, 106-107).
- `slashed-ref-rewrite-requires-source-path` — A blob URL whose ref contains `/` is only tested-correct when the caller supplies `source_path`, which provides the ref/path split the URL string alone cannot (tests/test_pin_sources.py:112-115).
- `pin-source-url-preserves-non-github-urls` — URLs not matching `https://github.com/{owner}/{repo}/blob/...` pass through `pin_source_url` unchanged (tests/test_pin_sources.py:100-104; gate at reasons/check_stale.py:577).
- `repo-contains-no-ref-resolution-logic` — No code in the repo parses or resolves refs; the regex at reasons/check_stale.py:577 is the only blob-URL grammar knowledge, and all ref resolution is delegated to local git and GitHub's server.
- `sha-pinning-prevents-url-ambiguity` — Because a full 40-char commit SHA cannot contain `/`, a pinned URL `.../blob/{sha}/{path}` has exactly one valid ref/path decomposition, unlike branch refs such as `feature/fix`.
