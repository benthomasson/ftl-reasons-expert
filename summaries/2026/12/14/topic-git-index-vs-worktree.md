---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Why `git add` changes `git ls-files` and affects SCM-based sdist inclusion.

## Short answer

`git add` updates Git’s **index**. By default, `git ls-files` reports what is in that index. SCM-based sdist builders use Git as the source of truth for “which files belong to the project,” often through `git ls-files` or an equivalent Git query. So:

- an untracked file is absent from the index;
- `git add file` puts it in the index;
- `git ls-files` now reports it;
- an index-based SCM file finder now includes it in the sdist.

However, in the observations shown, there is **no evidence that an SCM-based sdist file finder is actually configured**. `pyproject.toml:1-2` declares only `setuptools>=68.0` and `setuptools.build_meta`; there is no `setuptools_scm`, `hatch-vcs`, `include_package_data`, or packaging `MANIFEST.in` visible. The only `MANIFEST` hits are in `reasons/build_wiki.py:363`, which is a wiki build manifest, not packaging. So the general mechanism is real, but this repository’s observed config does not prove it is active.

## Why `git add` changes `git ls-files`

Git has three relevant views of a file:

| State | Default `git ls-files` | `git ls-files --others --exclude-standard` | Index-based SCM sdist |
|---|---:|---:|---:|
| Untracked, not ignored | no | yes | no |
| Staged with `git add` | yes | no | yes |
| Committed | yes | no | yes |
| Ignored by `.gitignore` | no | no | no, unless force-added |

The key point is that `git ls-files` without `--others` reads the **index**, not the working tree. `git add` does not need to be followed by `git commit` for default `git ls-files` to change. It only needs to stage the path.

For example:

```bash
touch reasons/new_data.json
git ls-files reasons/new_data.json        # empty
git add reasons/new_data.json
git ls-files reasons/new_data.json        # reasons/new_data.json
```

If the file is ignored, `git add` will normally refuse unless forced:

```bash
git add reasons.db          # fails because .gitignore has *.db
git add -f reasons.db       # force-stages it; now git ls-files lists it
```

This matters in this repo because `reasons.db` appears at top level in `list_top_level_build_files`, but `.gitignore:4` contains `*.db`. So `reasons.db` is intentionally excluded from default Git file enumeration and would not be included by an SCM file finder unless force-added.

## Why that affects SCM-based sdist inclusion

A source distribution, or sdist, is a file-list problem: the build backend must decide which project files to copy into the tarball.

Many SCM-aware build integrations solve this by asking Git for the project’s file list. For example, a `setuptools_scm`-style file finder registers itself with setuptools and supplies files found from Git. If that finder uses `git ls-files` or the Git index, then:

1. a new file is created but not staged;
2. `git ls-files` does not list it;
3. the sdist builder does not see it;
4. the file is missing from the sdist;
5. after `git add`, `git ls-files` lists it;
6. the next sdist build includes it.

Some tools use `git ls-files --cached --others --exclude-standard`, which includes both staged and untracked-but-not-ignored files. In that case `git add` may not change inclusion for a non-ignored untracked file. Other tools may use `git archive` or `HEAD`, in which case `git add` alone is not enough and a commit is required. So the exact effect depends on the file finder implementation and version.

The important distinction is:

- **Working-tree globbing** does not care about `git add`.
- **Index-based SCM file finding** does care about `git add`.
- **Commit/HEAD-based SCM file finding** cares about commit, not just `git add`.
- **Ignored files** are excluded from SCM file finding unless force-added.

## What the observations say about this repository

The observed packaging config is:

- `pyproject.toml:1-2`: build system requires only `setuptools>=68.0`, backend `setuptools.build_meta`.
- `pyproject.toml:29-30`: `[tool.setuptools]` with explicit `packages = ["reasons", "reasons_lib"]`.
- No visible `[tool.setuptools_scm]`, `hatch-vcs`, `include_package_data`, or top-level `MANIFEST.in`.
- `.gitignore` excludes `*.db`, `dist/`, `build/`, logs, etc.
- `search_ci_for_sdist_build` found no CI references to `sdist`, `python -m build`, `twine`, or `setuptools_scm`.
- The only `git ls-files` match is a comment in `.git/info/exclude:1`, not application code.
- The `MANIFEST_NAME` in `reasons/build_wiki.py:363` is `.build-wiki-manifest`, used for wiki output at lines 377, 405, 411, and 440. It is not packaging `MANIFEST.in`.

So, from the observed code, an isolated `python -m build --sdist` would install only `setuptools>=68.0` and would not have an SCM plugin in the build environment. In that setup, `git add` should not affect the default setuptools sdist file list. If you are observing `git add` affecting the sdist, the missing evidence is likely one of:

- a `setup.cfg` or `MANIFEST.in` not shown;
- a non-isolated build environment with `setuptools_scm` installed globally;
- a build backend configuration outside the observed `pyproject.toml`;
- a CI workflow file not included in the search results;
- actual `git ls-files` output before and after staging;
- the generated sdist contents.

## Topics to Explore

- [file] `pyproject.toml` — Check build-system requires and whether any SCM file finder or `include-package-data` setting is added beyond the observed lines 1-2 and 29-30.
- [file] `.gitignore` — Confirm which files are excluded from Git enumeration, especially `*.db`, `dist/`, and `build/`, and how that affects SCM-based sdists.
- [general] `git-index-vs-worktree` — Compare `git ls-files`, `git ls-files --others --exclude-standard`, and `git status` before and after `git add`.
- [general] `sdist-inspection` — Build an sdist with `python -m build --sdist` and inspect `tar -tzf dist/*.tar.gz` before and after staging a new file.
- [file] `reasons/build_wiki.py` — Lines 363, 377, 405, 411, and 440 implement a wiki-output manifest, not a packaging `MANIFEST.in`.

## Beliefs

- `build-system-requires-only-setuptools` — `pyproject.toml:1-2` declares `setuptools>=68.0` with `setuptools.build_meta` and no SCM plugin in `build-system.requires`.
- `git-ls-files-reads-index` — Default `git ls-files` enumerates the Git index, so `git add` changes its output without requiring a commit.
- `gitignore-excludes-reasons-db` — `.gitignore:4` contains `*.db`, so `reasons.db` is excluded from default `git ls-files` and from SCM file finders unless force-added.
- `build-wiki-manifest-is-not-packaging-manifest` — `reasons/build_wiki.py:363` defines `.build-wiki-manifest` for wiki output, not sdist inclusion.
- `scm-sdist-inclusion-unconfirmed` — The observed `pyproject.toml` lacks `setuptools_scm`/`hatch-vcs` configuration, and the top-level listing has no packaging `MANIFEST.in`, so SCM-based sdist inclusion is not demonstrated by these observations.
