---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Design a concrete query against `pypistats.org` or BigQuery `pypi.file_downloads` for `ftl-reasons` filtered to `0.58.x`

## Design: Querying PyPI download stats for `ftl-reasons` 0.58.x

### What the observations tell us (and what they don't)

- The PyPI distribution name is `ftl-reasons` — set in `pyproject.toml` under `[project] name = "ftl-reasons"`, and confirmed by `README.md` (`pip install ftl-reasons`, `uvx ftl-reasons`).
- The current in-tree version is `0.59.0` (`pyproject.toml` `[project] version`), so `0.58.x` is an *earlier published release line*, not the current one.
- `CHANGELOG.md` stops at `[0.18.0] - 2026-04-25`, so there is no in-repo record of what shipped in `0.58.x`. The download query is therefore the only way to sanity-check the release-line picture from inside this repo.
- No existing code references PyPI download stats — `find_existing_pypi_download_references` returned `0` matches for `pypistats|file_downloads|pypi\.file_downloads|download stats|downloads`. This is a net-new query, not a mirror of existing code.
- The CLI resolves its version from installed metadata via `_pkg_version('ftl-reasons')` at `reasons/cli.py:3204`, not from a hard-coded `__version__` — so the *published* version string is authoritative on PyPI, not in the source.

Everything below is a **query design**; the raw numbers live in two data sources that both derive from PyPI's BigQuery export.

---

### Option A — `pypistats.org` (quick, 180-day retention)

pypistats.org is a pre-aggregated front-end for the same `pypi.file_downloads` data. Two ways to use it:

**A.1 — REST API (release breakdown)**

```bash
# Per-release, per-day counts. The /releases endpoint is the one that carries
# a `version` field; /overall and /recent do not expose version.
curl -sS 'https://pypistats.org/api/packages/ftl-reasons/releases?mirrors=false' \
  | jq '.data[] | select(.version | startswith("0.58."))'
```

Notes:
- The `?mirrors=false` query param excludes mirror traffic (bandersnatch/devpi) where supported.
- The `/releases` endpoint retains roughly 180 days of daily rows, so anything older requires BigQuery (Option B).
- Confirm the exact JSON shape (create-date vs. version vs. downloads fields) against a live call before wiring it into a script — the observed repo gives us zero prior art here.

**A.2 — `pypistats` CLI (release table)**

```bash
pip install pypistats
pypistats release ftl-reasons | grep -E '^\s*0\.58\.'
```

`pypistats release` prints one row per (date, version) pair; `grep` on `0.58.` does the version filter client-side because the CLI has no `--version` flag. To scope the window:

```bash
pypistats release ftl-reasons \
  --start-date 2025-08-01 \
  --end-date   2025-12-31 \
  | grep -E '\b0\.58\.'
```

---

### Option B — BigQuery `bigquery-public-data.pypi.file_downloads` (authoritative, full history)

This is the source pypistats.org reads from. The relevant columns are `timestamp` (partitioning column), `file.project`, and `file.version`.

**B.1 — Total 0.58.x downloads**

```sql
SELECT COUNT(*) AS downloads
FROM `bigquery-public-data.pypi.file_downloads`
WHERE file.project = 'ftl-reasons'
  AND STARTS_WITH(file.version, '0.58.')
  AND timestamp >= TIMESTAMP '2025-01-01 00:00:00'
  AND timestamp <  TIMESTAMP '2026-01-01 00:00:00';
```

**B.2 — Daily breakdown per patch version (0.58.0, 0.58.1, …)**

```sql
SELECT
  DATE(timestamp)   AS download_date,
  file.version      AS version,
  COUNT(*)          AS downloads
FROM `bigquery-public-data.pypi.file_downloads`
WHERE file.project = 'ftl-reasons'
  AND REGEXP_CONTAINS(file.version, r'^0\.58\.\d+$')   -- exclude 0.58.0rc1 / .postN
  AND timestamp >= TIMESTAMP '2025-01-01 00:00:00'
  AND timestamp <  TIMESTAMP '2026-01-01 00:00:00'
GROUP BY download_date, version
ORDER BY download_date DESC, version;
```

Swap `REGEXP_CONTAINS(..., r'^0\.58\.\d+$')` for `STARTS_WITH(file.version, '0.58.')` if you want pre-releases and post-releases included.

**B.3 — Excluding mirrors (parity with `?mirrors=false`)**

```sql
SELECT COUNT(*) AS downloads
FROM `bigquery-public-data.pypi.file_downloads`
WHERE file.project = 'ftl-reasons'
  AND STARTS_WITH(file.version, '0.58.')
  AND (details.installer.name IS NULL
       OR details.installer.name NOT IN ('bandersnatch','devpi'))
  AND timestamp >= TIMESTAMP '2025-01-01 00:00:00'
  AND timestamp <  TIMESTAMP '2026-01-01 00:00:00';
```

Run via `bq`:

```bash
bq query --use_legacy_sql=false --project_id="$GCP_PROJECT" < query.sql
```

---

### Cost and correctness notes

- **Partition filter is mandatory.** Without `timestamp >= …`, BigQuery scans the whole (~1 PB) table. Even with `file.project = 'ftl-reasons'`, the `timestamp` bound is what makes this cheap.
- **Version-string normalization.** PyPI versions are strings. `0.58.0` and `0.58.0.post1` are distinct `file.version` values; choose `STARTS_WITH` vs. a strict `^\d+\.\d+\.\d+$` regex based on whether you want pre/post releases in the count.
- **pypistats.org is a rolling ~180-day view**; treat Option A as "recent activity" and Option B as "historical truth."
- **Neither source can tell you a release date.** Combine with `pypi.org/pypi/ftl-reasons/json` (the `releases` map) to get each `0.58.x` publish timestamp, then bound the BigQuery `timestamp` window to `min(release)-1d` … `now`, rather than a hard-coded year.
- **Nothing in this repo currently runs any of this.** Any script you add will be new — there is no existing utility, test, or Makefile target to reuse (see `find_existing_pypi_download_references`, `0` matches).

---

## Topics to Explore

- [file] `pyproject.toml` — Confirms the published distribution name (`ftl-reasons`) and current version (`0.59.0`); the source of truth for what to pass as the `project` filter.
- [file] `CHANGELOG.md` — Stops at `0.18.0` while `pyproject.toml` is at `0.59.0`; you need to know whether `0.58.x` was a real published line before trusting any download figures.
- [function] `reasons/cli.py:_pkg_version` — How the CLI resolves the installed `ftl-reasons` version at `reasons/cli.py:3204`; useful for reconciling local `--version` output with the `file.version` values you query.
- [general] `pypistats-releases-endpoint-shape` — Verify the exact JSON keys before writing a parser; the repo has no prior art here.
- [general] `bigquery-file_downloads-schema` — Confirm `file.project`, `file.version`, `details.installer.name`, and `timestamp` column names for the public dataset version you're querying.

---

## Beliefs

- `ftl-reasons-pypi-name-is-ftl-reasons` — `pyproject.toml` declares `[project] name = "ftl-reasons"`, so PyPI queries must filter on `file.project = 'ftl-reasons'`.
- `ftl-reasons-version-in-tree-is-0-59-0` — `pyproject.toml` sets `version = "0.59.0"`, meaning `0.58.x` is a prior release line, not the current HEAD.
- `ftl-reasons-changelog-covers-only-through-0-18-0` — `CHANGELOG.md`'s highest entry is `[0.18.0]`, so `0.58.x` has no in-repo release notes.
- `ftl-reasons-cli-version-reads-installed-metadata` — `reasons/cli.py:3204` builds `--version` output via `_pkg_version('ftl-reasons')` rather than a hard-coded `__version__`.
- `repo-has-no-pypi-download-queries` — `find_existing_pypi_download_references` matched `0` files for `pypistats|file_downloads|downloads`, so any query you add is net-new.
