---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Find distributions that declare a dependency on `ftl-reasons`; this measures package-level dependents, not direct `reasons_lib` imports.

## Explanation

The query is asking for **package-level dependents**, not code-level imports. A distribution declares a dependency on `ftl-reasons` when its packaging metadata contains `ftl-reasons` in a dependency field such as `[project].dependencies`, `[project.optional-dependencies]`, `setup.py` `install_requires`, `requirements.txt`, or a lockfile. This is different from finding `import reasons_lib` or `from reasons_lib import ...`, which only proves direct module usage.

From the observations, we can understand what the current repository declares:

- `pyproject.toml` line 6 declares the package name: `name = "ftl-reasons"`. That is the distribution whose dependents we would be looking for.
- `pyproject.toml` line 12 declares `dependencies = []`, so the current package has no required runtime dependencies.
- `pyproject.toml` line 14 begins `[project.optional-dependencies]`; lines 15–24 list this package’s optional extras. These are dependencies *of* `ftl-reasons`, not dependents of it.
- `pyproject.toml` line 31 has `packages = ["reasons", "reasons_lib"]`. This shows `reasons_lib` is an internal package bundled into the same `ftl-reasons` distribution. It is not a separate dependency declaration.

The available searches do not identify any external dependent distributions:

- `search_ftl_reasons_all_files` reports 146 matches, but the visible matches are all `.git` metadata such as `.git/config`, `.git/logs/...`, and `.git/FETCH_HEAD`. These are repository URLs and branch refs, not package dependency metadata.
- `search_dependencies_in_pyproject` only finds the local `dependencies = []` line and `[project.optional-dependencies]` in this repository.
- `search_reasons_lib_in_pyproject` finds only `packages = ["reasons", "reasons_lib"]` at line 31, which is packaging configuration, not a dependency.
- `.forge/report.json` and `.forge/proposed-entries.json` describe the diary-update/proposal pipeline, not package dependency metadata.

Therefore, from these observations alone, **no distributions can be confirmed as declaring a dependency on `ftl-reasons`**. The data only proves what this repository declares about itself. To answer the question, you would need an external dependency index or a broader repository scan: PyPI JSON metadata and `requires_dist`, deps.dev, Libraries.io, GitHub dependency graph, or all `pyproject.toml` / `setup.py` / `setup.cfg` / requirements files across candidate projects. Searches should also normalize package names per PEP 503, since `ftl-reasons`, `ftl_reasons`, and similar spellings are equivalent for Python packaging.

## Topics to Explore

- [general] `pypi-requires-dist` — Query PyPI release metadata and inspect `requires_dist` entries for normalized `ftl-reasons`.
- [general] `dependency-metadata-vs-import-usage` — Distinguish package-level declared dependents from code-level `reasons_lib` imports.
- [general] `pep-503-name-normalization` — Normalize hyphens, underscores, and dots so dependency searches do not miss equivalent package names.
- [file] `pyproject.toml` — Current project metadata: name, dependencies, optional dependencies, and bundled packages.
- [general] `workspace-dependency-manifest-scan` — Scan all packaging and requirements files for `ftl-reasons` in dependency fields.

## Beliefs

- `ftl-reasons-is-current-distribution-name` — `pyproject.toml` line 6 declares `name = "ftl-reasons"`.
- `ftl-reasons-declares-no-required-runtime-dependencies` — `pyproject.toml` line 12 sets `dependencies = []`.
- `reasons-and-reasons-lib-are-bundled-in-same-distribution` — `pyproject.toml` line 31 lists both packages under `packages = ["reasons", "reasons_lib"]`.
- `reasons-lib-is-not-declared-as-a-dependency` — The only `reasons_lib` match in `pyproject.toml` is its packaging entry at line 31, not a dependency entry.
- `visible-ftl-reasons-search-matches-are-git-metadata` — The shown `ftl-reasons` matches are `.git` config/log/FETCH_HEAD references, not external package manifests.
