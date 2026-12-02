---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: External source needed for install counts and release adoption.

# External Source Needed for Install Counts and Release Adoption

## Short answer

The repository **does not measure install counts or release adoption anywhere**. Every search for metrics-related terms (`install`, `download`, `pypi`, `release`, `adoption`) returned **zero matches** in documentation, CI workflows, and code history. Consequently, any number describing "how many people installed this" or "how widely a release was adopted" must be pulled from an **external service** — the repo cannot answer that question on its own.

## Evidence from the observations

### 1. No in-repo metrics surface exists

| Search scope | Pattern | Matches |
|---|---|---|
| Exact-phrase (`external source\|install counts\|release adoption\|adoption`) | — | **0** |
| Docs | `install\|download\|pypi\|release\|adoption` | **0** |
| Workflows | same | **0** |
| Code | same | 12 (all false positives, see below) |

The `exact_phrase_search.total_count == 0` and `workflow_mentions_metrics.total_count == 0` results are the decisive ones: there is no telemetry hook, no analytics call, and no CI job that records or publishes usage data.

### 2. Every code match is unrelated to package installs

The 12 code hits are all about **downloading model/data artifacts**, not counting installs:

- `reasons/hf.py:57` — `def download_network(repo_id, token)` pulls a belief network JSON from HuggingFace.
- `reasons/api.py:2383-2385` — imports and calls `download_network` for the import-from-HF flow.
- `reasons/mind_service.py:33` — docstring for `GET /api/agents/{agent_id}/export — download full network JSON`, i.e. an **export endpoint**, not an install counter.
- `tests/test_import_hf.py:13,90-133` — tests for the HF downloader.

None of these touch pip/uv installs, PyPI, or release adoption.

### 3. The distribution channel is known, so the external source is identifiable

Even though the repo doesn't collect the data, it tells you *where* it lives:

- `README.md` → `## Install` section: `pip install ftl-reasons`, `uv tool install ftl-reasons`, `uvx ftl-reasons <command>`.
- `pyproject.toml`: `name = "ftl-reasons"` (project metadata block, top of file), `version = "0.59.0"`.
- `CHANGELOG.md` under `## [0.3.0] - 2026-03-23`: *"Published to PyPI as `ftl-reasons`"*.
- `CHANGELOG.md` under `## [0.13.0] - 2026-04-17`: *"GitHub Actions CI workflow for running tests on push and PR (#8)"* — confirming the project lives on GitHub.

So the authoritative external sources are:
- **PyPI download stats** (e.g. `pypistats.org` / the `pypistats` API) keyed on the `ftl-reasons` distribution name.
- **GitHub Releases / tag traffic** for per-release adoption (repo inferred from PR references like `#38`, `#42`, `#16`).
- **HuggingFace Hub API** only if the package were distributed as an HF artifact — no evidence of that here.

### 4. Notable discrepancy worth flagging

`pyproject.toml` declares `version = "0.59.0"`, but `CHANGELOG.md` (140 lines, all returned) stops at `## [0.18.0] - 2026-04-25`. That means **release history is under-documented relative to the shipped version** — another reason external metadata (PyPI release list, git tags) is required to reconstruct adoption timelines. Anything derived from the in-repo CHANGELOG alone would be wrong.

## What is missing / insufficient

The observations cannot tell you:
- Whether a PyPI stats fetch exists in a branch or private repo (no `pypistats`, `requests`, or `httpx` usage appeared).
- The GitHub org/repo slug — only issue/PR numbers (`#8`, `#12`, `#38`) are visible, not a URL.
- Any stored snapshot of download counts (nothing under docs, workflows, or `reasons/` references one).

If you need to *add* this capability, the entry point would be a new command alongside the existing CLI commands in `reasons/cli.py` (the `main` entry point declared in `pyproject.toml`), since **no existing module owns package-distribution statistics**.

## Topics to Explore

- [file] `pyproject.toml` — Confirms the PyPI distribution name `ftl-reasons` and version `0.59.0`; the key used to query any external install-count API
- [file] `CHANGELOG.md` — Release timeline stops at 0.18.0 while the package is at 0.59.0; shows why the repo alone cannot answer adoption questions
- [file] `README.md` — `## Install` section is the only place distribution channels (pip/uv/uvx) are documented
- [function] `reasons/hf.py:download_network` — The only "download" implementation in the codebase; useful as a pattern if you add an external stats fetcher (token handling, error paths per `tests/test_import_hf.py`)
- [general] `pypi-stats-integration` — Where an external install-count fetch would have to live, since no module currently owns distribution metrics

## Beliefs

- `install-counts-require-external-source` — The codebase contains zero install, download-count, PyPI, or adoption telemetry; such numbers must come from outside the repository.
- `ftl-reasons-is-the-pypi-distribution-name` — `pyproject.toml` sets `name = "ftl-reasons"`, making it the correct key for querying external PyPI stats.
- `download_network-is-about-hf-artifacts-not-installs` — `reasons/hf.py:57` downloads a belief network from HuggingFace and is unrelated to package install counting.
- `changelog-lags-shipped-version` — `pyproject.toml` declares version 0.59.0 while `CHANGELOG.md` only documents releases through 0.18.0.
- `no-cli-command-owns-distribution-metrics` — All commands listed in README's command table operate on the belief database, not on package distribution data.
- `mind-service-export-is-not-an-install-metric` — `reasons/mind_service.py:33`'s "download" refers to a network-JSON export endpoint, not artifact or package downloads.
