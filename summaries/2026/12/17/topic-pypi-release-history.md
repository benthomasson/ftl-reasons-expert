---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Check PyPI `ftl-reasons` versions, because a package release can exist without a local/remote Git tag.

## Why check PyPI instead of relying on Git tags

A Git tag is just a pointer in the repository. A PyPI release is an uploaded artifact. They can diverge: a package can be published manually or from CI without creating a local/remote tag, and tags can also be absent because they were never created or were not fetched locally.

The observations support this concern:

- The remote is `git@github.com:benthomasson/ftl-reasons.git` (`​.git/config:7`).
- The available Git fetch metadata shows branches such as `main` and many feature branches in `.git/FETCH_HEAD:1-26`, but it does **not** show tag refs. `.git/FETCH_HEAD` is not a tag database anyway.
- The only observed workflow is `.github/workflows/tests.yml`, and the workflow search for `tag|release|version|publish|pypi|twine` found zero matches. So there is no evidence in the observed codebase of tag-driven PyPI publishing.
- `CHANGELOG.md:110` explicitly says the package was “Published to PyPI as `ftl-reasons`”, so PyPI is definitely part of the release story.

That means the authoritative answer to “what versions exist?” is PyPI, not the presence of a Git tag.

## Where the version appears in this repo

- `pyproject.toml` declares the package version as:
  - `version = "0.59.0"` in `[project]` (`pyproject.toml`, project metadata)
- Runtime version reporting does **not** read `pyproject.toml` directly:
  - `reasons/metadata.py:17-18` imports `version` from `importlib.metadata` and calls `version("ftl-reasons")`
  - `reasons/cli.py:13` imports `version as _pkg_version`
  - `reasons/cli.py:3395` wires `--version` to `_pkg_version('ftl-reasons')`

So `reasons --version` reports the version of the **installed distribution**, which may be a local editable install, a wheel from PyPI, or something else. It is not necessarily a live query against PyPI.

The changelog is also not a reliable complete release index: its latest observed entry is `## [0.18.0] - 2026-04-25`, while `pyproject.toml` says `0.59.0`. That suggests the changelog is stale or incomplete relative to packaging metadata.

## How to check PyPI versions

Use PyPI as the source of truth for published artifacts. For example:

```bash
python -m pip index versions ftl-reasons
```

Or query the PyPI JSON API directly:

```bash
curl -s https://pypi.org/pypi/ftl-reasons/json | jq -r '.releases | keys[]' | sort -V
```

After installing, confirm what runtime metadata sees:

```bash
python -c "import importlib.metadata as m; print(m.version('ftl-reasons'))"
reasons --version
```

Compare that PyPI release list against:

- `pyproject.toml`’s `[project].version`
- `git tag` output, if any
- `CHANGELOG.md` entries

## What the observations do and do not establish

The observations are enough to justify checking PyPI, but not enough to state the actual PyPI version history.

Missing information includes:

- The actual PyPI JSON response or `pip index versions ftl-reasons` output
- `git tag` output or `.git/refs/tags` contents
- Any release workflow outside the observed `.github/workflows/tests.yml`
- Whether `0.59.0` in `pyproject.toml` has actually been published

So the safe conclusion is: `pyproject.toml` and `reasons --version` tell you about local/build metadata, while PyPI must be queried directly to know which releases actually exist.

## Topics to Explore

- [file] `pyproject.toml` — Declares `ftl-reasons` version `0.59.0` and packaging entry points; compare this against PyPI releases.
- [file] `CHANGELOG.md` — Latest entry is `0.18.0`, far behind `pyproject.toml`’s `0.59.0`, so it likely does not enumerate current releases.
- [file] `.github/workflows/tests.yml` — The only observed workflow; it appears to contain no release or PyPI publishing logic.
- [general] `git-tags-vs-pypi-releases` — Compare local/remote Git tags with the PyPI JSON release list to find untagged published versions.
- [function] `reasons/cli.py:_pkg_version` — Used by `--version` at `reasons/cli.py:3395`; shows runtime version comes from installed distribution metadata.

## Beliefs

- `pyproject-version-is-0-59-0` — `pyproject.toml` declares the project version as `0.59.0`.
- `runtime-version-requires-installed-metadata` — `reasons/metadata.py` and `reasons/cli.py` use `importlib.metadata.version("ftl-reasons")` rather than parsing `pyproject.toml`.
- `changelog-lags-pyproject` — `CHANGELOG.md`’s latest documented version is `0.18.0`, while `pyproject.toml` says `0.59.0`.
- `no-release-workflow-observed` — The only observed workflow is `.github/workflows/tests.yml`, and the workflow search found no `tag`, `release`, `publish`, `pypi`, or `twine` references.
- `pypi-release-is-documented` — `CHANGELOG.md:110` records that version `0.3.0` was published to PyPI as `ftl-reasons`.
