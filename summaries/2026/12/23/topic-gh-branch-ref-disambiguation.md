---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Review GitHub CLI source/docs for how commands resolve `--head`, `--base`, PR branch refs, and remote branch names.

## Short answer

The observations can't answer this question — they were gathered from the wrong repository. Every search that could have surfaced `--head`/`--base` handling, `gh` invocations, or branch-ref resolution ran against `benthomasson/ftl-reasons` (a small Python library, confirmed by the clone URL at `CONTRIBUTING.md` line 8), and every one came back empty. To understand how the GitHub CLI resolves those flags, you need the `cli/cli` codebase or the `gh pr` help text — neither of which was inspected.

## What the observations actually show

All four targeted greps returned **zero matches**:

- `grep_head_flag_usage` (`--head`) → 0 matches
- `grep_base_flag_usage` (`--base`) → 0 matches
- `grep_gh_cli_invocations` (`gh (pr|api|repo|release|run)`) → 0 matches
- `grep_branch_ref_resolution_in_workflows` (`head_ref|base_ref|GITHUB_REF|github\.ref|refs/heads|origin/`) → 0 matches

Combined with the file listings, that establishes three concrete facts about `ftl-reasons`:

1. **Nothing in the repo invokes the relevant `gh` subcommands.** No script, doc, or workflow step calls `gh pr`, `gh api`, `gh repo`, `gh release`, or `gh run`, so nothing here exercises flag resolution at all.
2. **The repo's only workflow is branch-ref-agnostic.** `.github/workflows/tests.yml` is the sole entry under `.github/workflows/`, and it contains none of the branch-ref tokens (`GITHUB_REF`, `refs/heads`, `origin/`, …), so it has no branch-conditional steps. One caveat: a plain `on: push: branches: [main]` trigger filter wouldn't match the grep pattern either, so reading the file is the only way to confirm whether it's filtered.
3. **The PR flow is entirely manual.** `CONTRIBUTING.md`'s *Submitting changes* section (lines 24–33, 0-indexed) tells contributors to "Fork the repository and create a branch from `main`" (line 26) and "Open a pull request against `main`" (lines 29–30). `main` is the only documented base branch; head branches are whatever the contributor names locally. No `--head`/`--base` selection is scripted anywhere.

`.claude/skills/reasons/SKILL.md` is also ruled out as a source: if it documented `gh pr` usage, the subcommand grep would have matched.

## What's missing to answer the question

You'd need material from `cli/cli` (or live `gh --help` output), none of which was gathered:

- **Flag definitions**: `pkg/cmd/pr/create/pr.go` (where `--head`/`--base` defaults and the `owner:branch` head syntax live) and `pkg/cmd/pr/list/pr.go` (where they act as server-side filters).
- **Branch/remote resolution**: cli/cli's `pkg/git/` package (current branch, remotes, tracking) and the `ghrepo` package (remote URL → repository identity → fork detection).
- **PR lookup plumbing**: `pkg/cmd/pr/shared/`, plus the GraphQL fields `headRefName`/`baseRefName` that `gh pr view --json` exposes.
- **The contents of `.github/workflows/tests.yml`** — we know it exists and lacks ref tokens, but we haven't read it.

**A sketch from the actual gh CLI (general knowledge — verify in `cli/cli`, names may have drifted):** `gh pr create --base` defaults to the repo's default branch; `--head` defaults to the *current local git branch* and accepts `owner:branch` for fork heads. Resolution goes: current branch → the remote that tracks it → that remote's URL converted to a repo identity → fork detection, which determines what `owner:branch` to compare. Both API refs (`headRefName`/`baseRefName`) and gh output use bare branch names without the `refs/heads/` prefix; full refs only appear in raw git and Actions' `GITHUB_REF`. GitHub Actions' `GITHUB_HEAD_REF`/`github.head_ref` is a runner-side mechanism entirely separate from gh's flags — and per the greps, this repo uses neither.

## Topics to Explore

- [repo] `cli/cli` — The actual GitHub CLI source repository; since every gh-related grep in ftl-reasons was empty, the `--head`/`--base` resolution question can only be answered here.
- [file] `pkg/cmd/pr/create/pr.go` — Where `gh pr create` (in cli/cli) defines `--head` and `--base`, defaults them to the current branch and repo default branch, and parses `owner:branch` head refs for fork PRs.
- [function] `pkg/git/remote.go:RemoteForBranch` — Resolves which git remote tracks a given local branch in cli/cli; the core of how gh maps a branch name to a fork owner when `--head` is omitted.
- [general] `actions-refs-vs-gh-flags` — The distinction between GitHub Actions' `GITHUB_HEAD_REF`/`github.head_ref` context and gh CLI's `--head`/`--base` flags — ftl-reasons uses neither, and conflating the two mechanisms is the most common source of confusion.
- [file] `.github/workflows/tests.yml` — The only workflow in ftl-reasons; reading it confirms whether it triggers on all pushes or uses a `branches:` filter that the ref-token grep couldn't detect.

## Beliefs

- `observed-repo-is-ftl-reasons-not-cli` — The clone URL at `CONTRIBUTING.md` line 8 pins the inspected repository as `benthomasson/ftl-reasons`, not the GitHub CLI (`cli/cli`) repository, so no observation here can describe gh's flag resolution.
- `ftl-reasons-contains-no-gh-subcommand-invocations` — A grep for `gh (pr|api|repo|release|run)` across ftl-reasons returns zero matches, so no script, doc, or workflow step in the repo invokes those gh subcommands.
- `ftl-reasons-uses-no-head-base-flags` — Greps for `--head` and `--base` each return zero matches in ftl-reasons, so PR head/base branch selection is never automated in this repo.
- `tests-workflow-lacks-branch-ref-tokens` — `.github/workflows/tests.yml`, the repo's only workflow, matches none of `head_ref`, `base_ref`, `GITHUB_REF`, `github.ref`, `refs/heads`, or `origin/`, so it contains no branch-ref-conditional logic.
- `main-is-sole-documented-pr-base` — `CONTRIBUTING.md`'s Submitting changes section (lines 26–30) names `main` as both the branch source and the PR target, making it the only documented base branch for pull requests.
