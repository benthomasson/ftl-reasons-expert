---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Check whether `v0.8.0`, `v0.9.0`, and `v0.11.0` were ever tagged, which would settle whether those were real releases or skipped numbers.

## What the observations show

The local tag namespace is empty:

- `list_git_tag_refs` reports `.git/refs/tags` with `entries: []` and `total_entries: 0`. This rules out loose local tags such as `v0.8.0`, `v0.9.0`, or `v0.11.0`.

The packed refs file also shows no tag refs in its visible content:

- `read_git_packed_refs` returns content from `.git/packed-refs`. Every visible line is a remote-tracking branch under `refs/remotes/origin/...`, e.g. the first visible line is `27e2... refs/remotes/origin/258-hive-proposal-lifecycle` and the last visible line is `296bb... refs/remotes/origin/topics-command`.
- None of the visible lines are `refs/tags/v0.8.0`, `refs/tags/v0.9.0`, or `refs/tags/v0.11.0`.
- Caveat: the observation reports `total_lines: 109` but `lines_returned: 108`. One line is not shown. To be fully certain about packed tags, run `git show-ref --tags` or `git tag -l 'v0.8.0' 'v0.9.0' 'v0.11.0'`.

The changelog is consistent with these being skipped version headings:

- `grep_changelog_version_headings` lists `## [0.10.0] - 2026-03-29` at `CHANGELOG.md:72`, then `## [0.7.0] - 2026-03-28` at `CHANGELOG.md:79`. There is no `## [0.8.0]` or `## [0.9.0]`.
- It lists `## [0.12.0] - 2026-04-17` at `CHANGELOG.md:67`, then `## [0.10.0] - 2026-03-29` at `CHANGELOG.md:72`. There is no `## [0.11.0]`.
- `grep_target_versions_in_changelog` finds only two mentions of the target versions: `CHANGELOG.md:76` mentions `(0.9.0)` and `CHANGELOG.md:77` mentions `(0.8.0)`, both inside the `0.10.0` section. There is no `0.11.0` match.
- `pyproject.toml` currently declares `version = "0.59.0"`, so it does not tell us about historical `0.8.0`, `0.9.0`, or `0.11.0` tags.

So, based on the local repository observations, there is no evidence that `v0.8.0`, `v0.9.0`, or `v0.11.0` were ever tagged. The changelog also suggests `0.8.0` and `0.9.0` were feature labels folded into the `0.10.0` release, and `0.11.0` was skipped. However, this does **not** fully settle whether those tags ever existed on the remote, because the local clone may simply not have fetched them. To prove it upstream, query the remote tags:

```bash
git ls-remote --tags origin
```

or more directly:

```bash
git ls-remote --tags origin 'v0.8.0' 'v0.9.0' 'v0.11.0'
```

## Topics to Explore

- [repo] `origin` — Run `git ls-remote --tags origin` to check whether upstream ever had `v0.8.0`, `v0.9.0`, or `v0.11.0`.
- [file] `.git/packed-refs` — Inspect all 109 lines or use `git show-ref --tags` to close the 108/109 line gap and rule out a packed tag ref.
- [file] `CHANGELOG.md` — Compare lines 67-79 to see how the `0.8.0`/`0.9.0` feature notes ended up under `0.10.0` and why `0.11.0` is absent.
- [general] `release-tagging-policy` — Determine whether this repo tags every PyPI release, only some releases, or uses changelog headings independently of tags.
- [general] `pypi-release-history` — Check PyPI `ftl-reasons` versions, because a package release can exist without a local/remote Git tag.

## Beliefs

- `local-tag-ref-directory-is-empty` — `.git/refs/tags` has zero entries, so there are no loose local tag refs.
- `visible-packed-refs-have-no-tag-refs` — All 108 visible lines in `.git/packed-refs` reference `refs/remotes/origin/*`, not `refs/tags/*`.
- `changelog-headings-skip-0-8-0-0-9-0-and-0-11-0` — `CHANGELOG.md` headings jump from `0.10.0` at line 72 to `0.7.0` at line 79, and from `0.12.0` at line 67 to `0.10.0` at line 72.
- `changelog-target-version-mentions-are-only-0-8-0-and-0-9-0-parentheticals` — `CHANGELOG.md:76` and `CHANGELOG.md:77` mention `(0.9.0)` and `(0.8.0)` inside the `0.10.0` section; no `0.11.0` match exists.
- `pyproject-version-is-0-59-0` — `pyproject.toml` declares `version = "0.59.0"`, so it does not provide evidence about historical `0.8.0`, `0.9.0`, or `0.11.0` tags.
