---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Use `git log --all -- CHANGELOG.md` and `git show <commit>:CHANGELOG.md` if tags are unavailable.

# Recovering CHANGELOG History Without Tags

## What the command pair does

When git tags are unavailable — deleted, never pushed, missing from a shallow clone, or simply never created — you lose the primary anchors that normally map "release" → "commit". The instruction gives you a tag-independent substitute by treating the **commits that touched `CHANGELOG.md`** as de facto release markers.

### `git log --all -- CHANGELOG.md`

- `--all` makes `git log` walk **every ref** (local branches, remote-tracking branches, HEADs), not just the current branch. This is critical here because a clone may have the changelog history on a branch that's not checked out.
- `-- CHANGELOG.md` is a **pathspec** filter: only commits whose patch touched that path are listed. In a repo that maintains a Keep-a-Changelog file, those commits are almost always release commits — the file changes only when a version heading is added.
- Output is reverse-chronological SHAs. Each one is a candidate "release commit."

Add `--diff-filter=A` to find the initial addition of the file, and `--decorate -n 1` per SHA to see any surviving ref names.

### `git show <commit>:CHANGELOG.md`

- The `<commit>:<path>` revision syntax prints the **blob at that commit** to stdout, without checking anything out, without dirtying the working tree, and without needing a branch. This is exactly what you want for read-only history reconstruction.
- For each SHA returned by the first command, `git show <sha>:CHANGELOG.md` yields the entire changelog as it existed at that point. Diffing successive outputs (`git diff <sha1> <sha2> -- CHANGELOG.md`) tells you exactly what was announced in each release.

### Putting it together

For each changelog-touching commit, extract the **top version heading** from `git show <sha>:CHANGELOG.md`. That produces a SHA → version mapping that reconstructs the tag-to-commit relationship you lost.

## Why this repo specifically needs it

The observations strongly suggest tags are indeed unreliable here:

1. **No release workflow exists.** `find_release_or_tag_workflow_logic` returned 0 matches, and `.github/workflows/` contains only `tests.yml`. Nothing in CI creates or verifies tags — so tag presence is an accident, not a guarantee.
2. **No code references the changelog.** `find_changelog_references` returned 0 matches, meaning nothing in Python (e.g. a `__version__` sync check) or docs pins a specific version to a specific commit. `pyproject.toml` line 7 declares `version = "0.59.0"`, but `CHANGELOG.md`'s newest heading is `## [0.18.0] - 2026-04-25` — a **41-minor-version drift**. Tags are the only correct way to reconcile that gap, so if they're gone, `git show <sha>:CHANGELOG.md` is the fallback.
3. **CONTRIBUTING.md documents only the PR flow** (lines 18–24: fork → branch → tests → PR). There's no release or tagging procedure written down, which is consistent with tags being ad-hoc or ephemeral.
4. **The file itself has a gap.** The visible sequence in `CHANGELOG.md` skips from `## [0.12.0]` straight to `## [0.10.0]` — no 0.11.0 entry. If 0.11.0 was released, it exists only in git history (or not at all), reinforcing the need for historical inspection.

The `find_git_history_commands` search also returned 0 matches, so this workflow is **prescriptive advice** for a human/tool, not an existing automation path in the repo. You must run these commands by hand.

## Practical caveats

- `--all` will not resurrect commits that were `git gc`'d away or excluded by `--depth` in a shallow clone; in that case `git fetch --unshallow` first.
- `git show <sha>:CHANGELOG.md` fails on merge commits that don't contain the file (`fatal: path exists on disk, but not in ...`) — filter with `--no-merges` or check `<sha>^{tree}` first.
- Renames would require `--follow`, but the observations show no rename — the file is consistently `CHANGELOG.md`.

## Topics to Explore

- [file] `CHANGELOG.md` — The 140-line history; its newest heading (`0.18.0`) disagrees with `pyproject.toml`'s `0.59.0`, which is exactly the drift tags would resolve
- [file] `pyproject.toml` — Declares `version = "0.59.0"`; the version here is the thing you'd correlate against `git show <sha>:CHANGELOG.md` outputs
- [file] `.github/workflows/tests.yml` — The only CI workflow; its lack of `tag`/`release`/`CHANGELOG` logic explains why tags may be missing
- [general] `git-log-all-changelog` — Actually run `git log --all -- CHANGELOG.md` in a clone to enumerate the release-commit SHAs the instruction relies on
- [general] `missing-0.11.0-release` — The changelog jumps 0.12.0 → 0.10.0; use `git show` to check whether an 0.11.0 entry ever existed in history

## Beliefs

- `changelog-version-lags-pyproject-version` — `CHANGELOG.md`'s newest heading is `[0.18.0]` while `pyproject.toml` line 7 declares `version = "0.59.0"`.
- `no-tag-workflow-exists` — No code, docs, or workflow matches the `tag|release|version|CHANGELOG` pattern; `.github/workflows/` holds only `tests.yml`.
- `changelog-unreferenced-in-code` — `find_changelog_references` finds zero matches for the literal `CHANGELOG` anywhere in the codebase.
- `git-history-commands-undocumented` — `find_git_history_commands` finds zero matches for `git log --all|git show|tags are unavailable`, so the instruction is manual guidance, not automation.
- `changelog-skipped-0-11-0` — The version sequence in `CHANGELOG.md` jumps from `[0.10.0]` to `[0.12.0]` with no `0.11.0` entry.
- `contributing-omits-release-steps` — `CONTRIBUTING.md` documents clone → branch → `pytest` → PR but contains no tagging or release procedure.
