---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Establish the base commit/branch before trusting any "changed files" list; nothing in these observations pins a baseline SHA.

# "Changed Files" Is a Claim About *Two* Commits — and Nothing Here Names the Second One

## The principle in one sentence

A changed-files list is never a fact about a repository; it's a fact about a **pair** of repository states — `diff(base, head)`. "Changed" is a two-place relation, and if the base isn't pinned to a concrete SHA, the claim is unfalsifiable: two people running "the same" diff can get different answers, because git's implicit comparison point is whatever is ambient in their session (`HEAD`, the index, a stale `origin/main` from the last fetch, an editor buffer). So the working rule is: **no baseline SHA, no trust.** An unpinned changed-files list is a rumor, not an observation.

## What the observations establish

The greps were built to find anything in this repo that could pin a baseline, and every one came back empty:

- **CI can't be the source of a diff.** `.github/workflows/` contains exactly one file, `tests.yml` (`list_ci_workflows`, `total_entries: 1`), and `grep_changed_in_workflows` (pattern `changed`) returned **0 matches**. No `tj-actions/changed-files`-style step, no changed-file path filtering, no `changed_files` output. This is consistent with the testing posture documented in `CLAUDE.md` line 86 (`uv run --extra test pytest tests/ -v`) and line 89 ("211 tests covering all features"): the full suite runs on every trigger. CI output is therefore identical regardless of what changed — there is **no CI artifact against which a claimed changed-files list could be cross-checked**.
- **Nothing in the code references a git baseline.** `grep_git_baseline_references` searched for `rev-parse|merge-base|origin/main|origin/master|HEAD~|base_ref|base_sha` and found **0 matches**. Nothing runs `git rev-parse`, computes a merge-base, names a default branch, walks `HEAD~`, or reads `base_ref`/`base_sha` (which would also catch GitHub Actions contexts like `github.base_ref`). Note we don't even learn whether the default branch is `main` or `master`.
- **No docs describe a changed-files process.** `grep_changed_in_docs` (`changed files|changed-files|diff`): **0 matches**. Even the full 99-line `CLAUDE.md` never uses the word "diff" — its change vocabulary is *staleness* and *hashes*.
- **No Python computes one.** `grep_changed_in_python` (`changed|baseline|diff`): **0 matches** across the `reasons/` package.

Also note: no function names surfaced anywhere, because every grep returned empty — the evidence here is entirely *absence* of matches, plus one full file read.

And critically, the observations contain **no git metadata at all** — no `HEAD` SHA, no branch name, no `git status`, no remotes. The directory listings and greps describe the *working tree*, which may not even match `HEAD` (we have no way to know). The absence is the finding.

## The instructive contrast: this repo pins baselines everywhere *except* git

What makes this worth internalizing rather than filing under "generic git hygiene": the `reasons` project *does* have change detection, and it pins its baselines meticulously — inside its own data model:

- `reasons/check_stale.py` (`CLAUDE.md` line 32: *"Source hash comparison + hash_sources"*) backs `uv run reasons check-stale` — *"detect source file changes"* (line 74) — and `uv run reasons hash-sources` — *"backfill source hashes"* (line 75). The stored hash **is** the baseline; "stale" means `hash(current content) ≠ stored hash`.
- `reasons/merkle.py` (line 33: *"Per-justification Merkle hashes for mutation detection"*) backs `uv run reasons check-integrity` — *"verify Merkle hashes (detect text mutations)"* (line 77) — and `backfill-hashes` — *"compute hashes for nodes missing them"* (line 78).
- Those hashes persist in SQLite (Design Decisions section, ~line 93), so the baseline is **durable across sessions**, not ambient.

So the codebase itself demonstrates the principle: every change-detection mechanism here works by comparing against an explicitly persisted baseline. A git-level "changed files" claim has no such persisted baseline anywhere in the repo — meaning any such list was necessarily produced by git state *outside* the repository (someone's local checkout, a PR view, a chat session's `git diff`), and nothing in-repo corroborates or reproduces it.

## Where the observations fall short

Being precise about the blind spots:

- `tests.yml` was grepped, not read. A workflow can reference `github.event.before` or use `dorny/paths-filter` without containing the literal string "changed" — and `github.event.before` evades *both* grep patterns. Reading the file (it's the only workflow) would settle it.
- `.claude/skills/reasons/SKILL.md` was listed (`list_claude_skills`) but never read — the most likely home for any agent-facing "report changed files" workflow.
- The scope of `grep_git_baseline_references` isn't reported; shell scripts, Makefiles, or pre-commit config may not have been covered. The grep patterns are also tense-sensitive — a comment saying "changes" would slip past a search for "changed".
- Most fundamentally: no observation captured `git rev-parse HEAD`, the current branch, or remote state — the very data needed to pin a baseline was never collected. That gap *is* the point.

## What to do instead

1. Ask "changed relative to *what*?" and demand a SHA — a branch name alone isn't enough without knowing the fetch state.
2. Establish the baseline yourself and record **both endpoints**:
   ```bash
   git fetch origin
   git rev-parse HEAD                      # head endpoint
   git merge-base origin/<default> HEAD    # base endpoint
   git diff --name-only $(git merge-base origin/<default> HEAD)..HEAD
   ```
3. Keep the SHA pair alongside the list so the claim stays reproducible.
4. Don't expect CI to arbitrate — `tests.yml` doesn't diff, so it can neither confirm nor refute a changed-files claim.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repository's only workflow; read it to check triggers, `fetch-depth`, and whether it uses `github.event.before` or a paths filter that could serve as an implicit baseline (both would evade the "changed" grep).
- [file] `reasons/check_stale.py` — The repo's internal baseline mechanism: how stored source hashes are compared against current content, and what `hash-sources` backfills — a worked example of pinned-baseline change detection.
- [file] `reasons/merkle.py` — Per-justification Merkle hashing behind `check-integrity`; how mutation detection works without git, and where the hashes persist.
- [file] `.claude/skills/reasons/SKILL.md` — Listed but unread; the most likely place an agent workflow would define how "changed files" are reported and whether it pins a base.
- [general] `default-branch-identification` — Neither `origin/main` nor `origin/master` appears anywhere in the observed scope, so the canonical base branch is unknown; determine it from the remote before computing any merge-base.

## Beliefs

- `ci-workflow-lacks-changed-files-logic` — `.github/workflows/tests.yml` is the repository's only workflow and contains zero occurrences of "changed", so CI neither computes nor filters on a changed-files list.
- `repo-lacks-git-baseline-references` — No file in the observed scope matches `rev-parse`, `merge-base`, `origin/main`, `origin/master`, `HEAD~`, `base_ref`, or `base_sha`, so nothing in the repo records a git comparison base.
- `check-stale-requires-stored-source-hashes` — `uv run reasons check-stale` detects source-file changes only by comparing current content against hashes persisted in SQLite; `hash-sources` and `backfill-hashes` exist to populate those baselines.
- `merkle-hashes-enable-mutation-detection` — `reasons/merkle.py` computes per-justification Merkle hashes so `uv run reasons check-integrity` can detect belief-text mutations without any git diff.
- `changed-files-claim-requires-external-baseline` — Any changed-files claim about this repo must be anchored to a base SHA established outside the repository, because no workflow, doc, or module pins one.
