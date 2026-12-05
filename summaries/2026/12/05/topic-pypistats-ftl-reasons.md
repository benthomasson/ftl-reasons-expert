---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Query pypistats.org or BigQuery for download counts of `ftl-reasons`; there is no in-repo way to measure this

# Measuring Download Counts for `ftl-reasons`

## Summary

There is **no code in this repository that measures or records download/install counts** for the `ftl-reasons` package. To obtain download counts you must query an external source that observes PyPI traffic — `pypistats.org` (which wraps BigQuery data) or the BigQuery public PyPI dataset directly. The repo only tells you *what* the package is called, not *how many times* it has been fetched.

## What the repo tells us

- **Package identity.** `pyproject.toml` declares:
  - `[project] name = "ftl-reasons"` — this is the exact string the pypistats/BigQuery queries must filter on.
  - `version = "0.59.0"` — the current published version at the time the observation was taken.
  - `[project.scripts]` exposes `reasons` and `reasons-mcp`, and the README confirms distribution via `pip install ftl-reasons`, `uv tool install ftl-reasons`, and `uvx ftl-reasons`, so it is a real PyPI package.

- **No repo-side telemetry.** The search `pypistats|pypi|bigquery|download` matched only 12 items, all of which are unrelated to PyPI stats:
  - `reasons/hf.py:57` — `download_network(repo_id, token)` for **HuggingFace** network imports.
  - `reasons/api.py:2383` — `from .hf import download_network`.
  - `reasons/api.py:2385` — call site `download_network(repo_id, token=token)`.
  - `tests/test_import_hf.py:13,90,97,104,112,121,128,133` — tests for the same HuggingFace function.
  - None of these count PyPI installs; the word "download" here refers to the HF artifact fetching.

- **No release/publish pipeline.** The only workflow under `.github/workflows/` is `tests.yml` (see `list_publish_workflows`). A regex search for `publish|twine|upload|release` in the workflow directory returned **0 matches**, so there is no in-CI step that even records which version was uploaded, let alone counts installs.

- **`.git` only records the origin URL** (`git@github.com:benthomasson/ftl-reasons.git`) and branch history — no stats.

Conclusion: nothing under version control observes PyPI download traffic. There is no `/metrics`, no counters, no periodic job writing stats to a DB.

## How to actually get the numbers

Because the package name is known (`ftl-reasons`), the read-only external options are:

1. **pypistats.org API** — the simplest, no auth:
   - `https://pypistats.org/api/packages/ftl-reasons/recent`
   - `https://pypistats.org/api/packages/ftl-reasons/overall?mirrors=false`
   - `https://pypistats.org/api/packages/ftl-reasons/python_minor`

2. **BigQuery public dataset** (`bigquery-public-data.pypi.file_downloads`), useful for exact time windows or per-version/per-Python breakdowns:

   ```sql
   SELECT DATE(timestamp) AS day, COUNT(*) AS downloads
   FROM `bigquery-public-data.pypi.file_downloads`
   WHERE file.project = 'ftl-reasons'
     AND timestamp > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
   GROUP BY day
   ORDER BY day;
   ```

   Filter by `file.version = '0.59.0'` to get per-release counts, and note that `details.installer.name` distinguishes pip vs. uv vs. others.

Both sources read the same underlying PyPI download log; pypistats is a convenience layer over the BigQuery dataset, so numbers should agree modulo update lag. Neither requires any change to this repository.

## Caveats

- The package must actually be published to PyPI for either source to return data. The repo *intends* to be published (README instructs `pip install ftl-reasons`), and `version = "0.59.0"` strongly suggests a live release, but **the publish workflow itself is not in this repo's `.github/workflows/`** — it may live in a separate release repo, or be run manually. If the package were never uploaded, both APIs would return empty/404 and any count would be meaningless.
- Download counts include CI/automated `pip install` traffic (e.g., GitHub Actions, Docker builds, dependency scanners), so they overstate human installs. pypistats' `mirrors=false` parameter removes PyPI mirror hits but not CI.
- Downloads of `uvx ftl-reasons` and `uv tool install ftl-reasons` are reported by uv as `pip`/`uv` installers under the same `file.project` key, so they *are* counted — but `git clone` of the repo and `pip install .` from a checkout are **not** visible to PyPI and will be missing from every external count.

## Topics to Explore

- [file] `pyproject.toml` — Source of truth for the `name = "ftl-reasons"` and version `0.59.0` used in the pypistats/BigQuery filter.
- [general] `pypistats-api` — The read-only HTTP endpoint (`/api/packages/ftl-reasons/recent`) that wraps BigQuery; easiest first stop.
- [general] `bigquery-pypi-file-downloads` — The public BigQuery dataset `bigquery-public-data.pypi.file_downloads` for per-version and per-installer breakdowns.
- [file] `.github/workflows/tests.yml` — The only workflow present; confirms there is no release/upload step in this repo.
- [function] `reasons/hf.py:download_network` — The only in-repo "download" function; unrelated to PyPI, useful to disambiguate false-positive grep hits.

## Beliefs

- `ftl-reasons-is-pypi-package-name` — `pyproject.toml` sets `[project] name = "ftl-reasons"`, which is the exact project key required for pypistats/BigQuery queries.
- `ftl-reasons-current-version-is-0-59-0` — `pyproject.toml` declares `version = "0.59.0"`; any per-version download query must use this string.
- `repo-contains-no-download-telemetry` — The regex `pypistats|pypi|bigquery|download` matches only HuggingFace `download_network` calls in `reasons/hf.py:57`, `reasons/api.py:2383-2385`, and `tests/test_import_hf.py`, none of which measure PyPI installs.
- `repo-has-no-publish-workflow` — `.github/workflows/` contains only `tests.yml`, and the `publish|twine|upload|release` search returns 0 matches.
- `download-counts-require-external-source` — Because neither code nor CI records installs, counts can only come from `pypistats.org/api/packages/ftl-reasons/*` or `bigquery-public-data.pypi.file_downloads`.
- `download-counts-exclude-git-installs` — PyPI download logs (and therefore both external sources) capture only PyPI fetches, not `git clone` + `pip install .` from this repository.
