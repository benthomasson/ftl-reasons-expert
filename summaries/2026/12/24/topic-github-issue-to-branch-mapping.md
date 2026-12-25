---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: The missing design decision: issues do not carry branch names directly, so linked PRs or timeline events must be used.

# The Missing Design Decision: Issues Don't Carry Branch Names

## Short version

This design decision is missing from the codebase in every sense we can check: **no code implements it, no documentation records it, and no changelog entry discusses it.** Four independent repo-wide searches — for GitHub API usage, timeline events, linked-PR resolution, and PR head-ref extraction — all returned zero matches. The only branch-aware code in the repo is the "pin sources" URL rewriter in `reasons/check_stale.py`, which solves a *different* problem (mutable refs in source URLs). So what we're explaining is (1) what the decision *would* say, (2) why GitHub's data model forces it, and (3) why nothing in this repo has had to confront it yet.

## The evidence of absence

| Search | Pattern | Matches |
|---|---|---|
| GitHub API usage | `graphql\|api.github.com\|/repos/\|gh api` | **0** |
| Timeline events | `timeline` | **0** |
| Linked PR resolution | `linked\|crossReferenced\|connectedEvent\|closingIssuesReferences` | **0** |
| PR head-ref extraction | `head_ref\|headRef\|head ref` | **0** |

Because these patterns were run repo-wide, they also cover the undocumented `reasons/import_agent.py` — which means **no module in the project talks to GitHub at all**. The only "branch" match in `import_agent.py` (line 404) is a false positive: `"the else branch clears _retracted"` refers to control flow, not a git branch. The changelog search (`issue.*branch|branch.*issue`) also came back empty, and CLAUDE.md's "Design Decisions" section lists six bullets (SQLite over markdown, IN/OUT without STALE, retention of retracted nodes, BFS propagation, entrenchment scoring, tool naming) — none touch GitHub, issues, or branches.

## What the decision actually says

GitHub's data model never puts a branch name on an issue. Issues are GitHub objects; branches are git refs, and there is no `branch` field on the issue in REST or GraphQL. The association exists only *implicitly*, via:

1. **Linked PRs** — a PR that references the issue with closing keywords ("Fixes #123") or manual linking. In GraphQL: PR → `closingIssuesReferences`, or from the issue side, a timeline `CROSS_REFERENCED_EVENT` → source PR → `headRef`/`headRefName`.
2. **Timeline events** — the issue's timeline records cross-references from commits and PRs that mention the issue.

So "which branch is this issue being worked on in?" requires a resolution chain (issue → linked PR → head ref), and it **fails entirely in the pre-PR window**: a branch can be pushed before any PR exists, at which point the only signal is branch naming conventions like `123-fix-login`, which are heuristic. That's why this is a *design decision* rather than a lookup — someone must choose the resolution path, handle zero-or-many linked PRs, handle the pre-PR window, and decide whether to store the mutable branch name or pin to a head SHA.

## The nearest analog that *does* exist

The pin-sources feature is the codebase's only engagement with branch refs, and it reveals the house philosophy:

- `reasons/check_stale.py:572` — docstring: *"Rewrite GitHub blob URL from branch ref to commit SHA."*
- `reasons/check_stale.py:575` — *"…(handles branch names containing slashes)."*
- `reasons/cli.py:3903` — CLI option: *"Rewrite source_url from branch URLs to SHA-pinned URLs"*
- `tests/test_pin_sources.py:94–111` — `test_rewrites_branch_url`, `test_rewrites_any_branch` (using `https://github.com/owner/repo/blob/feature-branch/src/main.py`), `test_rewrites_slashed_branch_with_source_path`

Two details matter for the missing decision:

1. **The repo's answer to mutable branch refs is to eliminate them** — rewrite to SHA. Any future issue→branch feature would face the same choice (store `feature-branch`, or pin the head SHA?), and the existing precedent argues for pinning.
2. **Slashed branch names break naive parsing.** The test at `tests/test_pin_sources.py:111` (`test_rewrites_slashed_branch_with_source_path`) implies that for a URL like `.../blob/feature/foo/src/main.py`, the branch/path split is ambiguous and an *external* source path is needed to disambiguate. That's a small-scale rehearsal of the exact problem in the missing decision: GitHub doesn't hand you the branch — you must reconstruct it from context you bring yourself.

## Where it would live if it existed

`reasons/import_agent.py` is the plausible landing spot: it already imports node state from a "remote" (line 404: *"remote explicitly sends IN (the else branch clears _retracted)"*). But it isn't listed in CLAUDE.md's project tree, its only branch mention is control flow, and the GitHub API search confirms it makes no GitHub calls. If "the remote" is ever meant to become GitHub issues, the entire resolution chain — API client, timeline fetch, closing-references traversal, headRef extraction — would have to be built from zero.

## What the observations can't tell us

- Whether issue import is on any roadmap (no TODOs or issue references surfaced).
- What `import_agent.py`'s "remote" actually is — another reasons instance, an HTTP API, a file.
- Whether the design discussion lives in git commit messages or PR descriptions — the changelog pattern search found nothing, but git history was not read.
- Whether any docs beyond CLAUDE.md exist (e.g., a `docs/` folder) that weren't searched.

To close those gaps: read `import_agent.py` in full, run `git log --oneline -- reasons/import_agent.py tests/test_pin_sources.py`, and grep all markdown for "issue" and "pull request".

## Topics to Explore

- [file] `reasons/import_agent.py` — The undocumented import path for remote node state (see the comment at line 404); the natural landing spot for any future GitHub issue import, and the place to determine what "remote" actually means.
- [function] `reasons/check_stale.py:pin_sources` — The branch→SHA URL rewriter around line 572 (symbol name inferred from `tests/test_pin_sources.py` — confirm locally); the repo's only existing convention for handling mutable git refs.
- [file] `tests/test_pin_sources.py` — Exact rewrite semantics, including the slashed-branch case at line 111 showing that URL parsing alone cannot split branch from file path.
- [general] `github-issue-branch-resolution` — The GitHub API constraint behind the missing decision: issues have no branch field, so resolution must go through `closingIssuesReferences` or timeline `CROSS_REFERENCED_EVENT` → PR → `headRef`.
- [general] `documentation-drift` — CLAUDE.md's project tree omits `reasons/import_agent.py` and its test list omits `tests/test_pin_sources.py`; git history is the only place design rationale for these features might survive.

## Beliefs

- `github-integration-is-absent` — Repo-wide searches for `graphql|api.github.com|/repos/|gh api`, `timeline`, `head_ref|headRef`, and `linked|crossReferenced|connectedEvent|closingIssueReferences` all return zero matches.
- `issue-branch-requires-pr-or-timeline` — GitHub issue objects carry no branch field, so any issue-to-branch mapping must be derived indirectly from linked PR head refs or issue timeline cross-reference events.
- `pin-sources-rewrites-branch-urls-to-shas` — The rewriter at `reasons/check_stale.py:572`, exposed as a CLI option at `reasons/cli.py:3903`, converts GitHub blob URLs from branch refs to commit-SHA-pinned URLs.
- `slashed-branch-url-requires-source-path` — Branch names containing `/` make GitHub blob URLs ambiguous, so `tests/test_pin_sources.py:111` supplies the source path to disambiguate branch from file path.
- `claude-md-omits-recent-files` — CLAUDE.md's project tree omits `reasons/import_agent.py` and its test list omits `tests/test_pin_sources.py`, even though both files exist and contain working code.
