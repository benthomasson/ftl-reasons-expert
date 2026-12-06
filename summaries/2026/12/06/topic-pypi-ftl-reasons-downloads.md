---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Use PyPI/pepy download statistics for `ftl-reasons` as a coarse adoption proxy.

# Using PyPI/pepy Download Statistics as a Coarse Adoption Proxy for `ftl-reasons`

## What the goal means

The intent is to answer "is anyone actually using this package?" without instrumenting the library itself (no telemetry, no phone-home). The idea is to treat the public **PyPI download counter** (fronted by services like [pepy.tech](https://pepy.tech) or the official `pypistats.org` API) as a low-fidelity signal of adoption.

Concretely, this would mean something like:
- Querying `https://pypi.org/pypi/ftl-reasons/json` (or `https://pypistats.org/api/packages/ftl-reasons/recent`) to fetch download counts.
- Surfacing those numbers in a badge on `README.md`, in a report/graph, or as a maintenance script.
- Treating the numbers as **coarse** because PyPI counts include CI runs, mirror re-downloads, cache misses, bots, and re-installs on version bump — *not* distinct users.

## What the codebase actually shows

**There is no existing implementation of this.** The observations make that clear:

- The search for `pepy|pypistats|pypi.org|download` returned 12 matches, but **every one of them is about HuggingFace network download** (e.g., `reasons/hf.py:57` `download_network(repo_id, token)`, `reasons/api.py:2383-2385` importing and calling it). None relate to PyPI statistics.
- The search for `adoption|proxy|coarse|usage stats|telemetry` returned **zero matches** across the repo.
- `search_pepy_in_docs` returned **zero matches** in documentation (the returned README content has no mention of downloads/popularity).
- `search_downloads_in_md` returned **zero matches**.
- The `CHANGELOG.md` (lines 1–100 shown) has entries from 0.4.0 up to 0.18.0 and includes features like `--version`, access tags, `derive`, `import-agent`, etc. — **but nothing about adoption metrics or statistics collection**.

So this is a *proposal*, not a description of existing behavior.

## Relevant anchors in the repo

Even though the feature doesn't exist, these are the pieces a future implementation would touch:

- **`pyproject.toml` line 6** — `name = "ftl-reasons"` is the exact PyPI distribution name to query.
- **`pyproject.toml` line 7** — `version = "0.59.0"` lets you segment downloads per release (or use `pypistats` "by version" endpoints).
- **`pyproject.toml` `[project.scripts]`** — `reasons = "reasons.cli:main"` is where a new subcommand such as `reasons stats` would be wired in (the CLI already has ~27 subcommands per `CHANGELOG.md` preamble and README table).
- **`reasons/metadata.py:15-21`** — `generator()` already reads `version("ftl-reasons")` via `importlib.metadata`, so the codebase already has a canonical place to compute the installed distribution version. Any adoption-report code can reuse this identifier rather than re-declaring the package name.
- **`dependencies = []`** (pyproject line 12) — the core distribution has no runtime deps, which means adding HTTP calls to pepy/pypistats should use `urllib.request` from the stdlib (see pattern already used in `reasons/hf.py` for `download_network`) rather than introducing `requests`.

## What is missing from the observations

To actually implement this well, we'd need information that the observations **do not provide**:

1. **Any existing HTTP client pattern** — `hf.py:57` is the only network call surfaced, and it's HuggingFace-specific. We can't tell whether it uses `urllib` or `requests`.
2. **Whether a `reasons` subcommand dispatch table exists** — `cli.py:3256` shows an `argparse` parser is used (`parser.add_argument("--version"...)`) but the full subcommand registry wasn't provided.
3. **The `CHANGELOG.md` entry between 0.18.0 and 0.59.0** — version mismatch (pyproject says 0.59.0, changelog excerpt stops at 0.18.0) means we can't verify whether the feature was already added *after* 0.18.0 and simply isn't in the excerpt.
4. **The `.github/workflows/` directory** — a natural home for a scheduled "fetch stats and update a badge" job. Not shown.
5. **Any existing `docs/` directory** — where adoption notes might live. Not shown.

## Suggested shape (fits the codebase)

Given the constraints above, the cleanest design is:

1. **A stdlib-only fetch module**, e.g. `reasons/stats.py`, using `urllib.request` to GET `https://pypistats.org/api/packages/ftl-reasons/recent` and/or `https://pypi.org/pypi/ftl-reasons/json`. This mirrors the no-dep philosophy already enforced in `pyproject.toml`.
2. **A `reasons stats` subcommand** registered in `reasons/cli.py` (same `add_argument` mechanism as `--version` at line 3256).
3. **A README badge** pointing at pepy (`https://pepy.tech/project/ftl-reasons`) — a one-line Markdown change in `README.md` which currently has no such line (confirmed by `search_downloads_in_md` = 0).
4. **Optional** `reasons/metadata.py` exposure so `ftl_reasons.generator()`'s version string can be joined with the fetched stats for a per-version table.

The **coarse** framing matters: the README should explicitly label the number as a proxy because PyPI counts include CI installs, `uvx ftl-reasons <command>` runs (documented in the README), and mirror traffic — not unique developers.

## Topics to Explore

- [file] `reasons/hf.py` — Contains `download_network` (line 57); the only HTTP-fetch precedent in the repo and the pattern to imitate for stdlib-only stats fetching
- [function] `reasons/metadata.py:generator` — Reads `version("ftl-reasons")` via `importlib.metadata`; the natural source for per-version stats correlation
- [file] `reasons/cli.py` — Home of the argparse parser (`--version` added at line 3256); where a `stats` subcommand would be registered
- [general] `pypistats-api` — Endpoint shape (`/api/packages/{pkg}/recent`) and how "with_mirrors" vs "without_mirrors" counts differ for adoption interpretation
- [general] `readme-badges` — Whether to embed a live pepy badge in `README.md` (currently has none) or generate a periodic report in CI

## Beliefs

- `ftl-reasons-distributed-name-is-ftl-reasons` — The PyPI distribution name to query is exactly `ftl-reasons`, per `pyproject.toml` line 6.
- `no-existing-pepy-or-pypistats-integration` — Searches for `pepy|pypistats|pypi.org|download` and `adoption|proxy|coarse|usage stats|telemetry` yield zero related matches in code or docs.
- `existing-download-references-are-huggingface-only` — All 12 `download` matches refer to `reasons/hf.py:download_network` and its callers/tests, not to PyPI statistics.
- `core-package-has-zero-runtime-dependencies` — `pyproject.toml` line 12 declares `dependencies = []`, so any adoption-stats fetch should use `urllib` from the stdlib rather than adding `requests`.
- `cli-uses-argparse-subcommands` — `reasons/cli.py:3256` shows `parser.add_argument("--version", ...)`, confirming an argparse-based CLI where a `stats` subcommand would be added.
- `version-mismatch-between-pyproject-and-changelog-excerpt` — `pyproject.toml` reports `0.59.0` while the provided `CHANGELOG.md` excerpt (100 of 140 lines) stops at `0.18.0`, so changelog coverage of later versions is unverified.
