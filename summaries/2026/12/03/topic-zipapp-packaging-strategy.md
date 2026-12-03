---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Whether the project (or a downstream consumer) ships a `.pyz`; if so, confirm the build includes `ftl_reasons-0.58.0.dist-info/` inside the archive.

## Answer

Based on the observations, the project does **not** ship a `.pyz`.

- The build backend is setuptools: `pyproject.toml` has `build-backend = "setuptools.build_meta"` on the second returned line.
- `pyproject.toml` declares the distribution name `ftl-reasons` and version `0.59.0` in the `[project]` table, around returned lines 5–6.
- The only workflow is `.github/workflows/tests.yml`, and the archive-related search for workflows returns `total_count: 0`.
- All archive/package searches for `pyz|zipapp|shiv|pex|pyinstaller|dist-info|...` return `total_count: 0`, including Python and Markdown files. There is no zipapp packaging step, no archive inspection code, and no `.pyz`-related build config.
- `[project.scripts]` defines installed console entry points like `reasons = "reasons.cli:main"`; those are normal package entry points, not evidence of a `.pyz`.

Therefore, the condition “if so” is not met within the observed repository, so there is no `.pyz` here in which to confirm `ftl_reasons-0.58.0.dist-info/`.

There is also a version mismatch: the current project version is `0.59.0`, not `0.58.0`. Even if a current distribution were built, the corresponding metadata directory would be expected as `ftl_reasons-0.59.0.dist-info`, not `ftl_reasons-0.58.0.dist-info`.

A downstream consumer could still build a `.pyz` outside this repository, but the observations do not include downstream build scripts or archive contents, so that cannot be confirmed from the provided information.

Note: the aggregate `version_and_distribution_references` search reports zero matches even though the `pyproject.toml` snippet contains `ftl-reasons`; that search may exclude `pyproject.toml` or be inconsistent. It does not change the archive conclusion.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only observed workflow; confirm whether CI publishes any artifacts or invokes packaging beyond tests.
- [file] `pyproject.toml` — Check the full packaging configuration, build backend, version, and console scripts for any omitted distribution behavior.
- [general] `downstream-pyz-build` — Search downstream repositories or deployment scripts for `zipapp`, `shiv`, `pex`, or PyInstaller usage.
- [general] `pyz-archive-inspection` — If a `.pyz` exists elsewhere, inspect it with `zipinfo` or `unzip -l` to verify whether `*.dist-info/` is included.
- [general] `distribution-version-0-58-0` — Determine whether `0.58.0` is a historical release with a separate archived artifact.

## Beliefs

- `project-declares-version-0-59-0` — `pyproject.toml` declares the package version as `0.59.0`.
- `project-uses-setuptools-build-backend` — `pyproject.toml` sets `build-backend = "setuptools.build_meta"`.
- `project-has-no-pyz-build-references` — Archive-related searches find zero references to `pyz`, `zipapp`, `shiv`, `pex`, `pyinstaller`, or archive inspection in workflows, Python, and Markdown.
- `dist-info-version-mismatches-requested-0-58-0` — The current declared version `0.59.0` would not generate `ftl_reasons-0.58.0.dist-info`.
- `archive-dist-info-inclusion-is-unverified` — No `zipfile`, `zipinfo`, `unzip`, or `namelist` usage is present to confirm any archive’s `dist-info` contents.
