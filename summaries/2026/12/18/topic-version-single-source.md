---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Decide whether to keep manual versioning or adopt a tool such as setuptools-scm, bumpversion, or release-please to keep `pyproject.toml` and `CHANGELOG.md` in sync.

# Recommendation: adopt an automated release tool — preferably release-please

I would **not keep the current manual process**. The repository already shows version/changelog drift, and there is no release automation or documented release procedure to prevent more drift.

## What the observations show

- `pyproject.toml` has a static version:
  - `[project] version = "0.59.0"`
- `CHANGELOG.md`’s latest heading is:
  - `## [0.18.0] - 2026-04-25`
- That is a large gap between the packaged version and the changelog. Even if `0.59.0` is the real current version, the changelog is clearly not kept in sync.
- There are other stale version references:
  - `reasons/metadata.py:_get_generator` has a docstring example `'ftl-reasons/0.40.0'`.
- The runtime reads version from installed package metadata:
  - `reasons/cli.py:3395` uses `_pkg_version("ftl-reasons")` for `--version`.
  - `reasons/metadata.py:_get_generator` uses `importlib.metadata.version("ftl-reasons")`.
  - This is good: if packaging metadata is correct, the CLI and export metadata follow. But it also means `pyproject.toml`/build metadata is the effective source of truth for user-facing version.
- There is no release automation:
  - `.github/workflows` contains only `.github/workflows/tests.yml`.
  - The pattern search for `release|publish|version|tag|bump|setuptools[-_]scm` found **0 matches**.
- `CONTRIBUTING.md` covers setup, tests, PRs, and bugs, but has **no release checklist or versioning instructions**.
- The changelog also has apparent missing headings:
  - The `0.10.0` section mentions `--exhaust` as a `0.9.0` feature and topic/budget/sampling as `0.8.0` features, but there are no separate `0.8.0` or `0.9.0` headings.
  - There is no `0.11.0` heading between `0.10.0` and `0.12.0`.

That combination — manual version edit, manual changelog edit, no release workflow, no documented process, and visible drift — is exactly the failure mode an automated release workflow is meant to fix.

## Option comparison

| Option | Solves `pyproject.toml` version? | Solves `CHANGELOG.md` sync? | Main cost | Fit here |
|---|---:|---:|---|---|
| Keep manual | No | No | Already failing | Poor |
| `setuptools-scm` | Yes, derives version from git tags | No, changelog remains manual | Requires tag discipline; changelog still drifts | Partial |
| `bumpversion` / `bump-my-version` | Yes, if configured for `pyproject.toml` | Can update a version heading, but does not generate changelog content | Still relies on developers running it and writing notes | Partial |
| `release-please` | Yes, via release PR | Yes, generates/updates changelog from commits | Requires conventional commits and a GitHub release workflow | Best fit |

`setuptools-scm` is attractive because it removes the static version from `pyproject.toml` and makes git tags authoritative. But it does **not** keep `CHANGELOG.md` in sync. You would still need another mechanism such as `towncrier` or manual changelog maintenance. Since the stated goal is specifically to keep `pyproject.toml` and `CHANGELOG.md` in sync, `setuptools-scm` alone is not enough.

`bumpversion`-style tools are lighter, but they mostly bump configured version strings. They do not decide what changed or write `CHANGELOG.md` entries. You can configure them to update a changelog heading regex, but they will not prevent the next missing changelog section.

`release-please` is the best match because it is designed to open a release PR that updates both the package version and the changelog, based on commit history and conventional commit messages. It also creates tags/releases when the PR is merged.

## Practical migration plan

1. **Establish the authoritative current version first.**  
   The observations do not include git tags, PyPI release history, or commit history, so I cannot tell whether `0.59.0` or `0.18.0` is the true baseline. Check git tags and PyPI before bootstrapping release-please.

2. **Reconcile the current state.**
   - Update `CHANGELOG.md` with a current `0.59.0` section, or correct `pyproject.toml` if `0.18.0` is actually the latest release.
   - Remove or update stale examples like the `'ftl-reasons/0.40.0'` docstring in `reasons/metadata.py:_get_generator`.

3. **Adopt `release-please`.**
   - Add a GitHub Actions workflow for release-please.
   - Configure it to update `pyproject.toml` and `CHANGELOG.md`.
   - Decide whether to preserve the existing Keep a Changelog style or let release-please generate sections from commit messages.
   - Enable/enforce conventional commit messages such as `feat:`, `fix:`, `chore:`.

4. **If the team will not use conventional commits**, use `bump-my-version` plus a CI check instead. But that is a weaker solution: it can update version strings and a changelog heading, but it still will not generate changelog content or fully guarantee sync.

## Decision

**Adopt release-please.** The manual process has already drifted, there is no release workflow, and the runtime depends on installed package metadata in `reasons/cli.py:3395` and `reasons/metadata.py:_get_generator`. Automating the release PR is the straightforward way to keep `pyproject.toml`, `CHANGELOG.md`, tags, and installed metadata aligned.

The missing information is the authoritative git tag/PyPI version, current commit-message style, and whether the team wants generated changelogs or hand-curated Keep a Changelog entries. Those affect the migration, but not the conclusion that manual versioning is currently unsafe here.

## Topics to Explore

- [general] `git-tags-and-pypi-release-history` — Determine the real latest release before configuring release-please or reconciling `0.59.0` vs `0.18.0`.
- [file] `pyproject.toml` — Decide whether to keep a static `[project].version` for release-please or switch to `dynamic = ["version"]` with setuptools-scm.
- [file] `CHANGELOG.md` — Reconcile missing 0.8/0.9/0.11 entries and decide whether release-please should preserve the current Keep a Changelog style.
- [file] `.github/workflows/tests.yml` — Only existing workflow; a release-please workflow would be added alongside or near it.
- [general] `conventional-commits` — Release-please depends on commit-message conventions to infer version bumps and changelog sections.

## Beliefs

- `pyproject-version-is-0.59.0-while-changelog-latest-is-0.18.0` — `pyproject.toml` declares version `0.59.0`, while the newest `CHANGELOG.md` heading is `0.18.0`.
- `runtime-version-maps-to-installed-distribution-metadata` — Both `reasons/cli.py:3395` and `reasons/metadata.py:_get_generator` read the installed `ftl-reasons` package version from distribution metadata.
- `repository-lacks-release-automation` — `.github/workflows` contains only `tests.yml`, and the release/version pattern search returned zero matches.
- `changelog-contains-missing-version-headings` — The `0.10.0` section mentions features labeled `0.8.0` and `0.9.0`, and there is no `0.11.0` heading between `0.10.0` and `0.12.0`.
- `contributing-lacks-release-instructions` — `CONTRIBUTING.md` documents setup, tests, PRs, and bug reporting, but no release/versioning procedure.
