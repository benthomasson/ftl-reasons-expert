---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Why `feature/...`, `release/...`, `hotfix/...` branches produce the slashed-branch ambiguity in the first place.

## Why `feature/...`, `release/...`, `hotfix/...` branches produce the slashed-branch ambiguity

GitHub blob URLs encode both a ref and a file path in one slash-delimited URL shape:

```text
https://github.com/<owner>/<repo>/blob/<ref>/<path>
```

The problem is that **the same `/` is used both as the separator between `<ref>` and `<path>` and inside branch names themselves**. Git branch names may contain `/`; the observations confirm real remote refs like:

- `.git/packed-refs:22-30` — `refs/remotes/origin/feature/derive-depth-filter`, `.../feature/list-nodes-pagination`, etc.
- `.git/FETCH_HEAD:23-31` — branch names such as `feature/derive-depth-filter`.

So for a branch named `feature/fix`, a URL like:

```text
https://github.com/owner/repo/blob/feature/fix/src/main.py
```

from `tests/test_pin_sources.py:112` can be split in multiple plausible ways:

- ref = `feature`, path = `fix/src/main.py`
- ref = `feature/fix`, path = `src/main.py`
- potentially more if deeper branch names are allowed

That is the “slashed-branch ambiguity”: the URL grammar alone does not tell you where the branch ref ends and the source path begins. The `feature/...`, `release/...`, and `hotfix/...` conventions make this common because they intentionally include at least one `/` in the branch name. The issue is not the words `feature`, `release`, or `hotfix` themselves; it is the slash inside the ref.

The codebase explicitly reflects this concern:

- `reasons/check_stale.py:572` — docstring: “Rewrite GitHub blob URL from branch ref to commit SHA.”
- `reasons/check_stale.py:575` — notes that it “handles branch names containing slashes.”
- `tests/test_pin_sources.py:111-112` — `test_rewrites_slashed_branch_with_source_path` exercises a URL containing `/blob/feature/fix/src/main.py`.

By contrast, `tests/test_pin_sources.py:105-106` tests `feature-branch`, which contains a hyphen rather than a slash, so it does not create the same ref/path boundary ambiguity.

What is missing from the observations is the actual disambiguation implementation. The docstring and tests show that slashed branch names must be handled, but they do not show whether the code resolves the ambiguity by using the known source path, checking repository refs, longest-prefix matching, or another strategy. Also, the provided matches show real `feature/...` refs, but no `release/...` or `hotfix/...` refs; the same slash-based reasoning applies if those refs exist.

## Topics to Explore

- [file] `reasons/check_stale.py` — Inspect the code around lines 572-575 to see the exact ref/path disambiguation algorithm.
- [file] `tests/test_pin_sources.py` — Compare the simple branch, hyphenated branch, and slashed branch tests at lines 94, 105, and 111.
- [general] `github-blob-url-grammar` — Understand how `/blob/<ref>/<path>` encodes refs and paths and why GitHub itself can resolve slashed refs.
- [file] `.git/packed-refs` — Verify that real remote refs contain nested slash segments such as `refs/remotes/origin/feature/...`.
- [general] `pin-sources-cli-flow` — Trace `reasons/cli.py:3903` to see what inputs are available when source URLs are rewritten.

## Beliefs

- `slashed-branch-ambiguity-is-caused-by-slash-sharing` — GitHub blob URLs use `/` both to separate ref from path and inside refs/paths, so `feature/fix/src/main.py` has multiple possible ref/path splits.
- `check-stale-rewrites-slashed-branch-urls` — `reasons/check_stale.py:572-575` documents rewriting GitHub blob URLs from branch refs to commit SHAs and explicitly handling branch names containing slashes.
- `pin-sources-tests-include-slashed-branch-case` — `tests/test_pin_sources.py:111-112` defines `test_rewrites_slashed_branch_with_source_path` using `/blob/feature/fix/src/main.py`.
- `remote-feature-branches-are-slashed-refs` — `.git/packed-refs:22-30` and `.git/FETCH_HEAD:23-31` show actual remote branch names such as `feature/derive-depth-filter`.
- `hyphenated-feature-branch-case-avoids-slash-ambiguity` — `tests/test_pin_sources.py:105-106` tests `feature-branch`, which has no slash inside the ref.
