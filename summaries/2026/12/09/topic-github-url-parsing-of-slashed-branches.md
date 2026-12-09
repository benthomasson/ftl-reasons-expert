---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: How other tools (e.g. `gh`, `git-cliff`) disambiguate branch names containing `/`.

## Summary

The observations are **insufficient** to explain how `gh` or `git-cliff` disambiguate branch names containing `/`.

There are **zero references** to either tool in the searched codebase:

- `find_git_cliff_usage`: `0` matches for `git-cliff|git cliff|cliff`
- `find_gh_usage`: `0` matches for `\bgh\b`

So the repository does not contain `gh` or `git-cliff` source, usage examples, docs, wrappers, or configuration that would reveal their branch-ref parsing strategy.

## What the observations do show

The only branch-name-with-slash handling visible is in this project’s own source-URL pinning logic:

- `reasons/check_stale.py:572-575` contains a docstring:
  - “Rewrite GitHub blob URL from branch ref to commit SHA”
  - “of the URL (handles branch names containing slashes).”
- `reasons/cli.py:3903` exposes related CLI help:
  - `help="Rewrite source_url from branch URLs to SHA-pinned URLs"`
- `tests/test_pin_sources.py:111` defines:
  - `test_rewrites_slashed_branch_with_source_path`

That test name strongly suggests the relevant ambiguity is a GitHub URL like:

```text
https://github.com/owner/repo/blob/<branch>/<path>
```

where `<branch>` may itself contain slashes, e.g. `feature/foo`, so the parser must decide where the branch ref ends and the file path begins. However, the observations do **not** include the implementation of that parsing logic.

The search for disambiguation terms such as `refs/heads`, `branch name`, `slash`, or `disambiguat` found only the `check_stale.py` docstring and unrelated trailing-slash tests. There is no evidence of `refs/heads/...` parsing, `headRefName`, or `git rev-parse`-style branch resolution in the observed code.

The PR/head-ref search results are about accepted-PR metadata, not branch disambiguation. For example, `reasons/export_markdown.py:111`, `reasons/import_beliefs.py:120-121`, and `tests/test_roundtrip.py:78` deal with `Accepted PR` strings, not branch names containing `/`.

## What is missing

To actually answer the question for `gh` and `git-cliff`, we would need one or more of:

- `gh` source code or documentation for branch/PR ref parsing.
- `git-cliff` source code or documentation for ref/branch range parsing.
- Command invocations or scripts in this repository that call `gh` or `git-cliff`.
- Dependency/configuration files referencing either tool.
- The implementation body of `reasons/check_stale.py` around lines 572–575, if the goal is to compare this project’s approach to the others.

## Topics to Explore

- [file] `reasons/check_stale.py` — Inspect the URL-rewrite implementation around lines 572–575 to see how this project splits owner/repo/branch/path when the branch contains `/`.
- [file] `tests/test_pin_sources.py` — Read `test_rewrites_slashed_branch_with_source_path` around line 111 to see the exact URL fixture and expected output.
- [general] `gh-branch-ref-disambiguation` — Review GitHub CLI source/docs for how commands resolve `--head`, `--base`, PR branch refs, and remote branch names.
- [general] `git-cliff-ref-parsing` — Review `git-cliff` source/docs for how it parses refs, tags, and commit ranges containing slashes.
- [file] `.github/workflows/tests.yml` — Verify whether CI invokes `gh` or `git-cliff`; the observations list only this workflow and no tool references.

## Beliefs

- `no-gh-references-in-observed-codebase` — The search for `\bgh\b` returned zero matches.
- `no-git-cliff-references-in-observed-codebase` — The search for `git-cliff|git cliff|cliff` returned zero matches.
- `check-stale-docstring-claims-slashed-branch-support` — `reasons/check_stale.py:572-575` documents rewriting GitHub blob URLs from branch refs to commit SHAs and says it handles branch names containing slashes.
- `slashed-branch-url-rewrite-has-test-coverage` — `tests/test_pin_sources.py:111` defines `test_rewrites_slashed_branch_with_source_path`.
- `cli-exposes-source-url-pinning` — `reasons/cli.py:3903` defines CLI help text for rewriting `source_url` from branch URLs to SHA-pinned URLs.
