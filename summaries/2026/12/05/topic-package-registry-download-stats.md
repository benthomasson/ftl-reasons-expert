---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: The missing external signal needed to approximate whether anyone still installs the package.

# The missing external signal for "is anyone still installing `ftl-reasons`?"

## Short answer

The repository tells you **what** the package is and **how** it is meant to be installed, but it contains **no runtime signal** that records installs or usage. The only way to approximate "is anyone still installing this" is an **external PyPI download-statistics source keyed on `ftl-reasons`** — and that source is not in the observations.

## What the repo *does* give you

The identity a stats query would need:

- `pyproject.toml:6` — `name = "ftl-reasons"` (the PyPI project key)
- `pyproject.toml:7` — `version = "0.59.0"`
- `pyproject.toml:33-35` — console scripts `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`

The distribution channels that would generate installs:

- `README.md:20` — `pip install ftl-reasons`
- `README.md:26` — `uv tool install ftl-reasons`
- `README.md:29` — "Or run without installing:" (`uvx ftl-reasons <command>`)
- `CHANGELOG.md:110` — "Published to PyPI as `ftl-reasons`"
- `CHANGELOG.md:115` — "PyPI packaging with readme and license"

These tell you **where installs would land** (PyPI), not **how many happened**.

## What the repo does *not* give you (the missing signal)

The observations contain no telemetry, no install counter, and no self-reporting path:

- The grep pattern explicitly included `telemetry`, but **none of the 9 matches in `grep_install_download_usage_md` or any matches in `grep_install_download_usage_py` are telemetry code** — they are install instructions (`README.md:20,26`), PyPI publish notes (`CHANGELOG.md:110,115`), and conditional-import hints in error messages (`reasons/llm.py:210,217,254`, `reasons/cluster.py:30`, `reasons/mcp_server.py:20`, `reasons/mcp_client.py:25`, `reasons/pg.py:94`).
- The `usage` hits in `reasons/llm.py:149-151` and `reasons/llm.py:269-270` are **LLM API token usage**, not user/install telemetry.
- `reasons/hf.py:57` `download_network()` downloads belief networks *from* HuggingFace — a user action on the app's data, not an inbound usage signal.
- `grep_external_signal_approximate` is dominated by graph/DB concerns (`reasons/derive.py:627-630` "missing nodes", `reasons/merkle.py:113-127` "missing_hashes", `reasons/network.py:64-68` "missing dependents") — none of it is a usage/adoption signal.

There is no post-install hook, no first-run "phone home," and no update-check endpoint in the CLI. The only version-related surface mentioned is a `--version` flag added in 0.18.0 (`CHANGELOG.md` "Added" section, `--version` flag on CLI), which prints a string locally rather than reporting anything.

## The signal you would need to add / query

To answer "**still** installs" you need a **time series**, not a point-in-time count, from outside the repo:

1. **pypistats.org API** — `https://pypistats.org/api/packages/ftl-reasons/recent` for daily/weekly/monthly download deltas.
2. **pepy.tech** — visual/aggregate downloads for the same project.
3. **BigQuery public PyPI dataset** — `bigquery-public-data.pypi.file_downloads` filtered on `file.project = 'ftl-reasons'`, which lets you slice by date, version, installer user-agent, and country.
4. **PyPI JSON metadata** — `https://pypi.org/pypi/ftl-reasons/json` gives release timestamps (release recency), which is a weaker but repo-adjacent proxy for "still maintained / still pulled."

Caveats that matter when interpreting whichever source you pick:
- **Download totals include mirrors, CI, bots, and dependency resolution** — they overstate human installs. Trends/deltas are more trustworthy than absolute counts.
- `uvx ftl-reasons` (`README.md:29`) still fetches the wheel from PyPI, so it *does* register as a download even though the user "didn't install it."
- The version drift is a **maintainer-health** signal, not an install signal: `pyproject.toml:7` says `0.59.0`, but the top of `CHANGELOG.md` is `## [0.18.0] - 2026-04-25`. That tells you the changelog is behind, not whether anyone downloads.

## What's insufficient in the observations

The observations are entirely **in-repo** (README, Changelog, pyproject, grep results). They are sufficient to identify the package key (`ftl-reasons`) and prove no in-repo install signal exists, but they contain **no PyPI stats, no CI/deploy telemetry, and no external analytics data**. So the missing piece isn't a file — it's an **external data source query** (pypistats/pepy/BigQuery) that the reader must run themselves.

## Topics to Explore

- [file] `pyproject.toml` — The `name`/`version`/entrypoint lines (6-7, 33-35) are the exact keys any PyPI download-stats query must use.
- [general] `pypistats-query` — Fetch `https://pypistats.org/api/packages/ftl-reasons/recent` to get the actual daily/weekly download trend the repo lacks.
- [file] `reasons/cli.py` — Where a `--version` check or a first-run update ping *would* live if the project ever adds self-reported usage.
- [general] `telemetry-absence-audit` — Grep the package for network calls and install hooks to confirm there is no phone-home path (the `telemetry` grep returned only docs strings).
- [file] `CHANGELOG.md` — Compare the release timeline (top entry 0.18.0) with `pyproject.toml`'s 0.59.0 to understand the maintainer-health signal independent of installs.

## Beliefs

- `ftl-reasons-is-the-pypi-project-key` — `pyproject.toml:6` sets `name = "ftl-reasons"`, which is the identifier any external PyPI download-stat lookup must use.
- `repo-lacks-install-telemetry` — The package contains no post-install hook, analytics call, or version-check endpoint; the `telemetry` grep returned only documentation strings, not code.
- `llm-usage-metrics-are-not-adoption-signals` — `reasons/llm.py:149-151` and `:269-270` report LLM API token counts, not user or install telemetry.
- `pyproject-version-exceeds-changelog` — `pyproject.toml:7` declares `0.59.0` while the top of `CHANGELOG.md` is `0.18.0`, so version metadata and the release log drift.
- `uvx-run-without-install-still-hits-pypi` — `README.md:29` documents `uvx ftl-reasons`, which fetches the wheel from PyPI and therefore still registers as a download.
