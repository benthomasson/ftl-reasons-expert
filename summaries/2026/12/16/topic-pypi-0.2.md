---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: The shim only protects users who installed 0.1.0/0.2.0 under the old import name. Check PyPI download stats for those versions to gauge whether the "external-user motivation" is real or hypothetical.

## What the shim actually is

The current package ships two importable packages: `reasons` and `reasons_lib`. In `pyproject.toml`, `[tool.setuptools] packages = ["reasons", "reasons_lib"]`. The `reasons_lib` package is explicitly a compatibility layer:

- `reasons_lib/__init__.py:1-2` says it is a “Backwards-compatibility shim — use `import reasons` instead” and does `from reasons import *`.
- `reasons_lib/api.py:1` says it is a shim for `reasons.api`.

So the shim protects code that still says `import reasons_lib` or `from reasons_lib.api import ...` even after the canonical import name became `reasons`.

## Who the shim protects

More precisely, it protects **code written against the old import name**, not necessarily every user who installed 0.1.0/0.2.0.

It helps:

- users who installed/used 0.1.0 or 0.2.0, wrote imports against `reasons_lib`, and later upgraded to a release where `reasons` is canonical
- anyone running old example/import code that still uses `reasons_lib`

It does **not** help:

- users who only ever used `import reasons`
- users who only use the CLI
- users who are pinned to the old package version, because they are still running the old code
- potentially old CLI users of `rms`: `pyproject.toml` defines only `reasons` and `reasons-mcp` under `[project.scripts]`, not an `rms` CLI shim

The changelog supports this history:

- `CHANGELOG.md:126` introduces 0.1.0.
- `CHANGELOG.md:136` lists the old Python API layer as `reasons_lib.api`.
- `CHANGELOG.md:112` introduces 0.2.0.
- `CHANGELOG.md:110` says 0.3.0 was renamed from `rms` to `reasons` and published to PyPI as `ftl-reasons`.

All three versions are dated 2026-03-23 in the changelog, so the window in which 0.1.0/0.2.0 were the current old-import-name releases was very short.

## Checking PyPI download stats

The observations do **not** contain actual PyPI download statistics for 0.1.0 or 0.2.0. The `find_pypi_download_stat_references` search found only changelog mentions of PyPI at `CHANGELOG.md:110` and `CHANGELOG.md:115`; the other “stats” matches are unrelated variables such as `cluster_stats` and `agents_stats` in `reasons/derive.py` and `reasons/cluster.py`.

To actually test the “external-user motivation,” you would need external data, for example:

- PyPI download counts by version, via BigQuery’s `pypi.file_downloads` filtered to `file.version IN ('0.1.0', '0.2.0')`
- pypistats for package-level trends, though version-specific counts usually require BigQuery or another source
- GitHub code search for external repositories importing `reasons_lib`
- issue reports or user reports mentioning the old import name

One important caveat from the changelog: `CHANGELOG.md:110` says 0.3.0 was “Published to PyPI as `ftl-reasons`,” while `CHANGELOG.md:115` under 0.2.0 only says “PyPI packaging with readme and license.” That raises the possibility that 0.1.0/0.2.0 were not meaningfully available on PyPI at all. If so, PyPI download stats for those versions cannot support the external-user motivation.

## Verdict

The statement is directionally correct: the `reasons_lib` shim is a narrow upgrade aid for old-import-name consumers. Given the changelog timeline, the old-version window was extremely short and explicit PyPI publication is tied to 0.3.0, so the external-user motivation is plausible but currently unproven. Without actual download/usage data, it remains hypothetical.

## Topics to Explore

- [general] `pypistats-version-downloads` — Query PyPI download counts for `ftl-reasons` 0.1.0 and 0.2.0 to test whether old-version adoption is measurable.
- [file] `CHANGELOG.md` — Lines around 108-136 document the `rms` → `reasons` rename, PyPI publication, and `reasons_lib.api` history.
- [file] `pyproject.toml` — Confirms current package metadata, that both `reasons` and `reasons_lib` are packaged, and that no `rms` CLI script exists.
- [diff] `0.2.0...0.3.0` — Shows exactly what changed during the rename and whether other compatibility aliases were added or dropped.
- [general] `github-code-search-reasons_lib` — Search external repositories for `reasons_lib` imports to find real consumers beyond download counts.

## Beliefs

- `reasons-lib-is-backward-compat-shim` — `reasons_lib/__init__.py:1-2` declares itself a backwards-compatibility shim and re-exports from `reasons`.
- `reasons-lib-api-shims-reasons-api` — `reasons_lib/api.py:1` identifies itself as a shim for `reasons.api`.
- `pyproject-packages-reasons-lib` — `pyproject.toml` includes both `reasons` and `reasons_lib` in `[tool.setuptools] packages`.
- `changelog-0-1-0-lists-reasons-lib-api` — `CHANGELOG.md:136` lists `reasons_lib.api` under version 0.1.0.
- `changelog-0-3-0-publishes-ftl-reasons` — `CHANGELOG.md:110` says version 0.3.0 was published to PyPI as `ftl-reasons`.
