---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Search downstream repositories or deployment scripts for `zipapp`, `shiv`, `pex`, or PyInstaller usage.

## Findings

The observed searches do **not** find any use of `zipapp`, `shiv`, `pex`, PyInstaller, or `pyinstaller` in the current repository.

- The all-files search for `zipapp|shiv|pex|PyInstaller|pyinstaller` returned `matches: []` and `total_count: 0`.
- The same pattern searched specifically under `.github/workflows` also returned `matches: []` and `total_count: 0`.
- The only GitHub workflow present is `.github/workflows/tests.yml` (`list_github_workflows` reports one file, total entries `1`).
- `pyproject.toml` uses a standard `setuptools` build backend: `build-backend = "setuptools.build_meta"` and `requires = ["setuptools>=68.0"]` near the top. It defines console scripts around `[project.scripts]`:
  - `reasons = "reasons.cli:main"`
  - `reasons-mcp = "reasons.mcp_server:main"`
  and packages under `[tool.setuptools]` around lines 29–30: `packages = ["reasons", "reasons_lib"]`.
- `README.md` documents installation via `pip install ftl-reasons`, `uv tool install ftl-reasons`, and `uvx ftl-reasons <command>` in the Install section around lines 16–32. It does not describe `zipapp`, `shiv`, `pex`, or PyInstaller-based packaging.
- The additional deployment/release-term search returned zero matches. That result should be treated cautiously because the observation does not fully specify its scope; it is surprising given that `pyproject.toml` contains `[tool.setuptools] packages`, which would match a broad `package` search over all files. This suggests the search may have been scoped to deployment scripts or used a different file set.

Conclusion: within the repository contents represented by these observations, there is no evidence of `zipapp`, `shiv`, `pex`, or PyInstaller usage. There is also no observed deployment/release script set, and no downstream repository list was provided. To answer the full question about **downstream repositories**, the missing inputs are the downstream repo names/paths or access to their contents.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Confirm whether CI only uses `pip`/`uv` installs and pytest, and whether it ever invokes standalone packaging tools.
- [file] `pyproject.toml` — Inspect the build backend, package list, optional dependencies, and console-script entry points as the current packaging contract.
- [file] `README.md` — Verify the documented install and run paths (`pip`, `uv tool`, `uvx`) and check that no standalone bundler instructions exist.
- [general] `downstream-repository-inventory` — Missing list of downstream repositories or paths; needed to actually search outside the observed codebase.
- [general] `deployment-script-locations` — Missing deployment/release script directories or commands; current observations show no matches, but cannot prove absence without search scope.

## Beliefs

- `packaging-tools-absent-from-all-file-search` — The all-files search for `zipapp|shiv|pex|PyInstaller|pyinstaller` returned zero matches.
- `github-workflow-search-finds-no-packaging-tools` — The same packaging-tool pattern returned zero matches under `.github/workflows`.
- `repo-has-one-github-workflow` — `.github/workflows` contains only `tests.yml`.
- `pyproject-uses-setuptools-build-backend` — `pyproject.toml` specifies `setuptools.build_meta` and requires `setuptools>=68.0`.
- `pyproject-defines-console-scripts` — `[project.scripts]` maps `reasons` and `reasons-mcp` to module entry points `reasons.cli:main` and `reasons.mcp_server:main`.
