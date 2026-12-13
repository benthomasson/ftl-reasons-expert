---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Whether the environment was `pip install -e .` or a PyPI wheel determines whether `pip show` reflects `pyproject.toml` line 7 or a cached release.

Assuming “line 7” means the conventional 1-based `version = "0.59.0"` line in `pyproject.toml` — the extraction reports `start_line: 0`, so 0-based line 7 is actually the description line — the key distinction is this: **`pip show` never reads `pyproject.toml` directly. It reads the installed distribution’s `*.dist-info/METADATA`.**

For `pip install -e .`, setuptools (`pyproject.toml` lines 1–3) generates editable-install metadata from the local project at install time. If the metadata was generated while `pyproject.toml` line 7 was `version = "0.59.0"`, then `pip show ftl-reasons` should report `0.59.0`. If line 7 is edited afterward, `pip show` remains the old value until the editable install metadata is regenerated/reinstalled.

For a PyPI wheel, the wheel contains `METADATA` with the version frozen when that release was built/published. Installing `pip install ftl-reasons` (`README.md` line 20) copies that release metadata into the environment, so `pip show` reflects the wheel’s release version, not the local checkout’s `pyproject.toml`. This is the “cached release” case if “cached” means release metadata baked into the wheel; `pip show` is not consulting PyPI or pip’s HTTP cache at display time.

The repo supports both paths: `CONTRIBUTING.md` line 13 uses `pip install -e ".[test]"`, while `CHANGELOG.md` lines 110 and 115 document PyPI publishing. Runtime version handling also points at installed metadata: `reasons/metadata.py` line 17 and `reasons/cli.py` line 13 import `importlib.metadata.version`, which reads the same kind of installed distribution metadata.

However, the observations do **not** include actual `pip show ftl-reasons` output, the installed `.dist-info/METADATA`, `direct_url.json`, `pip freeze`, or install command history. So we cannot determine which environment was actually active. The precise rule is: editable install can match local `pyproject.toml` line 7 at install time; a PyPI wheel matches that wheel’s release metadata; both can be stale relative to the current `pyproject.toml`.

## Topics to Explore

- [file] `pyproject.toml` — Verify the 1-based version line and the build-system/backend that generate installation metadata.
- [file] `reasons/metadata.py` — Inspect how `importlib.metadata.version` is used and whether there is any fallback behavior.
- [file] `reasons/cli.py` — Check the CLI version-reporting path and the package name passed to metadata lookup.
- [general] `editable-vs-wheel-dist-info` — Compare `dist-info/METADATA` and `direct_url.json` for `pip install -e .` versus a PyPI wheel install.
- [general] `pypi-release-cache` — Understand how wheel `METADATA` is frozen at build/publish time and not updated by local `pyproject.toml` edits.

## Beliefs

- `pip-show-reads-installed-dist-info-not-pyproject` — `pip show` reports the installed distribution’s `dist-info` metadata, not `pyproject.toml` directly.
- `pyproject-version-is-0-59-0` — The conventional 1-based line 7 of `pyproject.toml` is `version = "0.59.0"`; with the extraction’s 0-based numbering, line 7 is the description.
- `runtime-version-uses-importlib-metadata` — `reasons/metadata.py:17` and `reasons/cli.py:13` import `importlib.metadata.version`, so runtime version queries read installed metadata.
- `editable-install-requires-reinstall-to-refresh-metadata` — Changing `pyproject.toml` after an editable install does not update `pip show` until the install metadata is regenerated.
- `observations-do-not-identify-active-install-mode` — No `pip show`, `direct_url.json`, or wheel/dist-info path is present, so the active environment cannot be determined from the supplied facts.
