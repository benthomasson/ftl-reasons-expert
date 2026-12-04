---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: How `python -m build` / setuptools decide what ships; an untracked `reasons_lib/` is invisible to a git-based sdist even though it sits on disk

## How `python -m build` / setuptools decide what ships

`python -m build` is a frontend around the configured build backend. For this project, the build-system section in `pyproject.toml` lines 2-3 declares `setuptools>=68.0` and `setuptools.build_meta`.

By default, `python -m build`:

1. Builds an sdist.
2. Builds the wheel from that sdist.

That means the sdist file list is the gatekeeper. If a file is not in the sdist, it will not be in the wheel produced by the default `python -m build` flow.

Setuptools computes the sdist manifest from several sources: default package discovery, `MANIFEST.in`, package data settings, and registered file-finder plugins. The line:

```toml
packages = ["reasons", "reasons_lib"]
```

at `pyproject.toml:31` tells setuptools that both `reasons` and `reasons_lib` are packages to consider. That is a package selection rule, not a promise that every file on disk under `reasons_lib/` must enter the sdist.

If a git-based file finder such as `setuptools_scm` is active, sdist inclusion is effectively driven by `git ls-files`: only files in Git’s index are candidates. An untracked `reasons_lib/` sits on disk but is absent from `git ls-files`, so its files are not added to the sdist manifest. `.gitignore` does not change this: `reasons_lib/` is not ignored by the observed `.gitignore`, but “not ignored” is not the same as “tracked.” `git add reasons_lib` would put it in the index and make it visible to `git ls-files`; committing is better for reproducible releases.

Because default `python -m build` builds the wheel from the sdist, missing `reasons_lib/` in the sdist propagates to the wheel. Depending on the setuptools version and whether `reasons_lib` is a valid package directory, the wheel build may fail because `packages` references a missing package, or the package may be absent/incomplete. A direct `python -m build --wheel` from the working tree can behave differently because it may use filesystem-based package discovery instead of the sdist manifest.

## What the observations actually show

The “git-based sdist” premise is not supported by the observed configuration:

- `pyproject.toml:31` explicitly lists `reasons_lib` in `[tool.setuptools] packages`.
- `pyproject.toml` lines 2-3 require only `setuptools>=68.0` and use `setuptools.build_meta`; no `setuptools_scm` is declared.
- `packaging_config_grep` has exactly one match, `pyproject.toml:31`; it finds no `setuptools_scm`, `include-package-data`, `package-data`, `package-dir`, `sdist`, or `wheel` settings.
- `root_files` shows no `MANIFEST.in`, `setup.py`, or `setup.cfg`.
- `version = "0.59.0"` at `pyproject.toml:6` is static; no `dynamic = ["version"]` is observed.
- `.gitignore` lines 1-20 contain no `reasons_lib` pattern.
- `.github/workflows/tests.yml` has no observed `python -m build`, `pip install`, `setuptools`, `sdist`, or `wheel` matches.

So with the exact observed config and an isolated `python -m build`, an untracked `reasons_lib/` should normally be included by setuptools’s default package discovery if it is a valid Python package, for example if it contains `.py` files. To get the git-based behavior described, something unobserved must be active: `setuptools_scm` installed in a non-isolated build environment, an omitted build requirement/config, or another file-finder plugin.

Missing evidence includes the actual `git ls-files` output, `git status`, any unlisted `MANIFEST.in`, the build environment contents, whether `python -m build --no-isolation` was used, and whether `reasons_lib` contains `__init__.py` or other Python files.

## Topics to Explore

- [file] `pyproject.toml` — Lines 2-3 and 31 show the backend and explicit package list; line 6 shows the static version.
- [general] `setuptools-scm-file-finder` — How an installed SCM file finder uses `git ls-files` to populate the sdist.
- [general] `python-build-sdist-to-wheel-flow` — Why default `python -m build` builds the wheel from the sdist and propagates omissions.
- [general] `git-index-vs-worktree` — Why `git add` changes `git ls-files` and affects SCM-based sdist inclusion.
- [file] `.github/workflows/tests.yml` — Confirm whether CI builds or publishes and whether it uses build isolation.

## Beliefs

- `pyproject-packages-lists-reasons-lib` — `pyproject.toml:31` explicitly lists both `reasons` and `reasons_lib` in `[tool.setuptools] packages`.
- `build-backend-is-setuptools-build-meta` — The build backend is `setuptools.build_meta` with `setuptools>=68.0` in the build-system section.
- `no-scm-packaging-config-observed` — The observed packaging grep has no `setuptools_scm`, `include-package-data`, `package-data`, `package-dir`, `sdist`, or `wheel` matches beyond line 31.
- `gitignore-does-not-ignore-reasons-lib` — `.gitignore` lines 1-20 contain no `reasons_lib` pattern.
- `workflow-has-no-observed-build-command` — `.github/workflows/tests.yml` contains no observed `python -m build`, `pip install`, `setuptools`, `sdist`, or `wheel` matches.
