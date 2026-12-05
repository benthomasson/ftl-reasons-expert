---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Run `git tag --list` and `git ls-remote --tags` to check whether `0.58.0` or `v0.58.0` exists as a real tag.

## Verifying whether `0.58.0` or `v0.58.0` exists

Run the commands directly:

```bash
git tag --list
git tag --list '0.58.0'
git tag --list 'v0.58.0'

git ls-remote --tags origin
git ls-remote --tags origin 'refs/tags/0.58.0' 'refs/tags/v0.58.0'
```

Or filter the remote output:

```bash
git ls-remote --tags origin | grep -E 'refs/tags/(v)?0\.58\.0(\^\{\})?$'
```

`git tag --list` shows local tags only. It reads local tag refs, including loose refs under `.git/refs/tags/` and packed refs in `.git/packed-refs`. `git ls-remote --tags origin` contacts the remote and lists remote tag refs, which is necessary because a release tag can exist remotely without being fetched locally.

The two names are distinct: `0.58.0` and `v0.58.0` are different refs. For annotated tags, `git ls-remote --tags` may show both `refs/tags/v0.58.0` and the dereferenced `refs/tags/v0.58.0^{}` entry.

## What the observations currently show

The observations do **not** include the actual output of `git tag --list` or `git ls-remote --tags`, so tag existence cannot be conclusively determined from them.

Supporting evidence:

- `.git/config` lines 5-6 define the remote `origin` as `git@github.com:benthomasson/ftl-reasons.git`, so `git ls-remote --tags origin` would query that repository.
- `.git/packed-refs` returned 108 of 109 lines, and the visible lines are all `refs/remotes/origin/*` entries, not `refs/tags/*`. However, because one line was not returned, and because local tags can also be loose refs, this is not proof that no tag exists.
- `pyproject.toml:6` declares the project version as `0.59.0`, not `0.58.0`.
- Searches for `0.58.0` or `v0.58.0` in the changelog and repository returned no matches.
- `.github/workflows/tests.yml` is the only workflow, and no tag-related release convention was found in workflows.

So current evidence makes a real `0.58.0` or `v0.58.0` tag less likely, but the correct answer requires running the commands and checking exact ref names.

## Topics to Explore

- [general] `git-tag-verification` — Run both commands and compare local tags against remote `refs/tags` entries, including annotated-tag `^{}` lines.
- [file] `.git/packed-refs` — Inspect for `refs/tags/` entries and account for the one line not returned in the observation.
- [file] `.git/config` — Confirm the `origin` remote and fetch refspec used by `git ls-remote`.
- [file] `pyproject.toml` — Compare the current project version `0.59.0` with the release history around `0.58.0`.
- [general] `release-tagging-convention` — Determine whether this repository uses unprefixed tags like `0.58.0` or `v`-prefixed tags like `v0.58.0`.

## Beliefs

- `origin-url-is-benthomasson-ftl-reasons` — `.git/config` sets the `origin` remote URL to `git@github.com:benthomasson/ftl-reasons.git`.
- `visible-packed-ref-lines-contain-no-tag-refs` — The returned 108 lines from `.git/packed-refs` contain remote-tracking branch refs, not visible `refs/tags` entries.
- `project-version-is-0-59-0` — `pyproject.toml:6` declares `version = "0.59.0"`.
- `repo-search-finds-no-0-58-0-mentions` — Searches for `0.58.0` and `v0.58.0` in the changelog and repository returned zero matches.
- `only-workflow-is-tests-and-has-no-tag-patterns` — `.github/workflows/tests.yml` is the sole workflow, and workflow search found no `refs/tags`, `git tag`, `ls-remote`, or `tag_name` patterns.
