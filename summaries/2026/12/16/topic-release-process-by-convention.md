---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Since no docs exist, check `git tag -l` and any maintainer notes/PR templates to see how releases are actually tagged.

# Release Tagging: What the Repo Actually Shows

## Short answer

There is **no documented release/tagging process and no tags in the repository**. The only observable "release" artifacts are the `version` field in `pyproject.toml` and a `CHANGELOG.md` — and those two disagree, which tells you a lot about how releases are (and aren't) handled.

## 1. `git tag -l` → empty

- `.git/refs/tags` has **0 entries** (`list_git_tag_refs`).
- `.git/packed-refs` contains **109 lines, all of the form `refs/remotes/origin/<branch>`** (`inspect_git_packed_refs`). There is **no `refs/tags/` line anywhere** in the returned content.

So a `git tag -l` in this clone produces nothing. Combined with the branch inventory (dozens of `origin/feature/…`, `origin/fix/…`, `origin/issue-…` branches) this is a **PR/branch-based workflow**, not a tag-based release model.

## 2. Maintainer notes / PR templates → none exist

- `.github/` contains only two entries (`list_github_config`):
  - `.github/workflows/` (dir)
  - `.github/workflows/tests.yml` (file)
- No `PULL_REQUEST_TEMPLATE.md`, no `ISSUE_TEMPLATE/`, no `RELEASE.md`, no `MAINTAINERS.md`.
- `CONTRIBUTING.md` (45 lines, 44 returned) covers setup, tests, and the PR flow:
  - Lines under **"Submitting changes"**: "Fork the repository and create a branch from `main`", "Open a pull request against `main`", "Keep pull requests focused."
  - It never mentions versioning, tagging, changelog updates, or publishing.

## 3. The search for tagging language found nothing useful

`search_release_tagging_notes` (pattern `git tag|tagging|release|version|refs/tags|tag_name`) matched only:

- `CHANGELOG.md:19` — `- \`--version\` flag on CLI` (a CLI feature, not a release process)
- `CODE_OF_CONDUCT.md:118–129` — the Contributor Covenant "version 2.1" boilerplate

`search_workflow_tagging_logic` (pattern `tags:|tag_name|release|github.ref|refs/tags|version`) returned **0 matches** in the workflow files. `tests.yml` has no `on: push: tags:` trigger, no `gh release create`, no PyPI publish step. CI is tests-only.

## 4. What the versioning actually looks like

| Source | Version |
|---|---|
| `pyproject.toml` line 6 | **`version = "0.59.0"`** |
| `CHANGELOG.md:6` (latest heading) | **`## [0.18.0] - 2026-04-25`** |

So the **`pyproject.toml` `version` field is the live version (0.59.0)**, while the changelog is stale by ~41 minor releases. This indicates releases are performed by:

1. Bumping `pyproject.toml` `[project].version`,
2. Publishing to PyPI (established as early as the `0.3.0` entry: *"Published to PyPI as `ftl-reasons`"*),
3. **Without** creating a git tag and **without** consistently backfilling `CHANGELOG.md`.

The changelog itself is formally Keep-a-Changelog-shaped (`CHANGELOG.md:4`: *"The format is based on [Keep a Changelog]…"*), but it shows signs that tags/versions were never enforced:

- Jump from `[0.12.0]` → `[0.10.0]` (no `0.11.0` entry).
- `0.8.0` / `0.9.0` feature notes folded into the `[0.10.0]` section rather than their own headings.
- No trailing compare-link reference block (the usual Keep-a-Changelog `[0.18.0]: https://…/compare/…` lines), which would normally pair with tags.

Entries also reference PR numbers (`#38, PR #42`, `#16, PR #17`, etc.), reinforcing that **PR merge is the unit of change tracking**, not tag+release.

## 5. What is missing from the observations

- We never see an actual `git tag -l` command output; the conclusion is inferred from an empty `.git/refs/tags` and no `refs/tags/*` in `packed-refs`. If tags exist only server-side and weren't fetched, they wouldn't be visible. A `git ls-remote --tags origin` would settle it definitively.
- The final line of `CHANGELOG.md` (line 140) was not returned — but the link-reference block does not appear in the 139 returned lines, so it's unlikely to be there.
- No publishing workflow was found, yet PyPI publishing is claimed at `0.3.0`. Where the publish happens (manual `python -m build && twine upload`? a CI job outside `.github/workflows/`? a local script?) is **not observable** from these files.

## Bottom line

If you follow the instruction literally — "check `git tag -l` and maintainer notes/PR templates" — the result is: **no tags, no PR template, no maintainer release notes.** The de facto release mechanism is a manual `version` bump in `pyproject.toml` plus a PyPI publish, with a `CHANGELOG.md` that has fallen far behind (`0.18.0` vs `0.59.0`) and is not used as the tag source.

## Topics to Explore

- [file] `pyproject.toml` — Confirm `[project].version = "0.59.0"` is the only machine-readable version source; there is no `setuptools_scm`, no `__version__` derive step visible.
- [file] `.github/workflows/tests.yml` — Verify the `on:` triggers and steps; no tag-gated publish exists, so releases are manual.
- [file] `CHANGELOG.md` — Inspect the `[0.18.0]` heading at line 6 and the `0.12.0 → 0.10.0` gap to see how version headings are (in)consistently written.
- [general] `remote-tag-presence` — Run `git ls-remote --tags origin` to confirm whether tags exist on GitHub but were never fetched locally.
- [general] `pypi-publish-path` — Locate the mechanism that published `ftl-reasons` to PyPI (claimed at CHANGELOG `0.3.0`), since no workflow in `.github/workflows/` performs it.

## Beliefs

- `repo-has-no-git-tags` — `.git/refs/tags` is empty and `.git/packed-refs` contains only `refs/remotes/origin/*` entries, so no tags are present locally.
- `pyproject-version-is-release-source-of-truth` — `pyproject.toml` declares `version = "0.59.0"`, which is the current release number.
- `changelog-lags-current-version` — The newest `CHANGELOG.md` entry is `[0.18.0] - 2026-04-25` (line 6), 41 minor versions behind `pyproject.toml`'s `0.59.0`.
- `ci-does-not-tag-or-release` — `.github/workflows/tests.yml` contains no `tags:`, `github.ref`, or `release` matches, so CI neither triggers on tags nor publishes releases.
- `github-config-has-no-pr-or-issue-template` — `.github/` contains only `workflows/tests.yml` and the `workflows/` directory; no `PULL_REQUEST_TEMPLATE.md`, `ISSUE_TEMPLATE/`, or maintainer notes exist.
- `changelog-is-keep-a-changelog-shaped-but-incomplete` — `CHANGELOG.md:4` declares the Keep a Changelog format, yet headings skip `0.11.0` and have no compare-link reference block.
