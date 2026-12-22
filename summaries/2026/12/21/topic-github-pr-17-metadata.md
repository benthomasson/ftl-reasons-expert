---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: If this repository came from GitHub, `gh pr view 17 --json mergeCommit,author,mergedBy` would recover PR metadata directly.

## Verdict

The claim is sound as a recovery *procedure*, but the observations support it indirectly: they show the repo is documented as GitHub-hosted, they identify exactly where "PR 17" is recorded, and they confirm the metadata you'd want (merge commit, author, merger) exists **nowhere in the repo itself** — only on GitHub's servers. Here's the chain, piece by piece.

## What "recover directly" means

`gh pr view 17 --json mergeCommit,author,mergedBy` doesn't read your working tree. It asks GitHub's API for pull request #17 and returns structured JSON:

- `mergeCommit` — the merge commit object (`oid` = 40-char SHA, message, commit author/date)
- `author` — the user who opened the PR
- `mergedBy` — the user who merged it

"Directly" contrasts with the indirect routes you'd otherwise be stuck with: grepping `git log --grep "#17"` for squash-merge messages, or parsing the changelog prose. GitHub's server-side metadata is the only place this data lives.

## The repo is GitHub-hosted (per documentation)

- `CONTRIBUTING.md` line 9: `git clone https://github.com/benthomasson/ftl-reasons.git` — the canonical remote.
- `CONTRIBUTING.md` line 30: "Open a pull request against `main`" — PRs are the contribution mechanism.
- `.github/workflows/tests.yml` exists; CHANGELOG 0.13.0 (~line 51) records it was added to run "on push and PR (#8)" — which also establishes that this project *uses* pull requests.

Caveat: no `git remote -v` or `.git` inspection was performed, and `tests.yml`'s contents were never read — hosting is inferred from docs and directory structure, not verified.

## Where "17" comes from

`CHANGELOG.md` line 24 (1-indexed), the 0.16.0 "Fixed" section:

> Import-agent: moved active premise from antecedent to outlist so per-belief retraction works independently (#16, PR #17)

That parenthetical is the **only in-repo record of the PR number**. Note a subtlety in the observations: `search_pr17_references` (pattern `(PR|pr)[-_ /]?#?17\b`) returned 0 matches despite this line existing — the automated searches were evidently scoped to code files and skipped markdown. Same for `search_gh_pr_command_references`: CONTRIBUTING.md line 30 literally contains "pull request," yet 0 matches. So the zero-match results correctly say "no *code* references this," not "no reference exists anywhere." The PR number survives only as changelog prose.

The convention is consistent — "(#16, PR #17)", "(#11, PR #14)", "(#9, PR #12)", "(#10, PR #13)", "(#38, PR #42)" — so the same trick works for several releases. Issue = bug, PR = fix.

## Why the metadata isn't in the repo

The tool's own metadata schema has no git provenance whatsoever:

- `reasons/metadata.py:build_meta` (≈line 25) returns exactly six keys: `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, `generator` (from `_get_generator`, which just resolves the installed `ftl-reasons` version). No commit SHA, no PR id, no author identity.
- `search_provenance_tracking` (`commit_sha|git_commit|revision|origin_url|...`) found 0 matches in code. The closest things to provenance are free-text `--source` strings like `"agents-python:src/graph.py"` (README usage) and the 0.18.0 access-tags feature — belief-node provenance for RBAC, not git history.

So `mergeCommit.oid` plus `author`/`mergedBy` exist only remotely. The local snapshot holds exactly one pointer: the string "PR #17".

## What you'd get back, and the chain it enables

```json
{
  "author":      { "login": "..." },
  "mergedBy":    { "login": "..." },
  "mergeCommit": { "oid": "<sha>", "message": "Merge pull request #17 from ..." }
}
```

`mergeCommit.oid` is the payoff: `git show <oid>` or `gh pr diff 17` gives the diff that moved the active premise from antecedent to outlist in the import-agent path — and since PRs often bundle multiple bullets, it likely also contains the other two 0.16.0 fixes (`_retracted` flag, metadata-key filtering in JSON export).

## What the observations cannot confirm

1. **No git metadata was collected** — no remote URL, no commit log. If this copy is a detached export, plain `gh pr view 17` fails with "no git remotes found"; you'd need `gh pr view 17 -R benthomasson/ftl-reasons`.
2. **PR #17's existence and merge state are unverified.** `mergeCommit` and `mergedBy` are non-null only if the PR was actually merged; the changelog's "(PR #17)" is a human assertion that could be misnumbered. `gh issue view 16` is the complementary check.

## Topics to Explore

- [repo] `benthomasson/ftl-reasons` — The GitHub remote named in CONTRIBUTING.md line 9; verify PR #17 and issue #16 exist and match the 0.16.0 changelog entry.
- [file] `.github/workflows/tests.yml` — Listed but never read; confirm the `pull_request` trigger that CHANGELOG 0.13.0 claims, and note it's itself the artifact of PR #8.
- [function] `reasons/metadata.py:build_meta` — The six-key export schema that omits commit/PR provenance; consider whether a `source_commit` field belongs there.
- [general] `gh-cli-vs-git-history` — Compare what `gh pr view --json` recovers against `git log --merges` and `git remote -v`, and when each works (detached checkouts, renamed repos, deleted remotes).
- [diff] `pr-17-import-agent-fix` — The 0.16.0 change moving the active premise from antecedent to outlist; retrieve via `gh pr diff 17` to locate the module implementing import-agent.

## Beliefs

- `changelog-records-pr-numbers` — CHANGELOG.md pairs issues and PRs as "(#N, PR #M)" (0.16.0 → PR #17, 0.18.0 → PR #42), providing the only in-repo map from releases to PR numbers.
- `build-meta-omits-git-provenance` — `build_meta` in `reasons/metadata.py` returns only `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, and `generator`; exports carry no commit SHA or PR reference.
- `code-lacks-github-integration` — No source file references `gh pr`, `mergeCommit`, `mergedBy`, `pull_request`, `commit_sha`, or `origin_url`; PR metadata recovery is an external, manual step.
- `contributing-identifies-github-remote` — CONTRIBUTING.md line 9 gives `https://github.com/benthomasson/ftl-reasons.git` as the clone URL, so `-R benthomasson/ftl-reasons` is the fallback scope for `gh pr view 17`.
- `pr17-implements-issue16-fix` — Per CHANGELOG 0.16.0, PR #17 fixes issue #16 (import-agent outlist fix), so its `mergeCommit.oid` should point at the diff implementing per-belief retraction.
