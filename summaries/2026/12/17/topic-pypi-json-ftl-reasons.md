---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Fetch `https://pypi.org/pypi/ftl-reasons/json` and diff `releases` keys against the changelog version list to see whether any `0.2.x` was ever uploaded.

# Fetching PyPI Releases and Diffing Against the Changelog

## What this task actually is

There is **no existing code** in the repository that performs this fetch-and-diff. The observations confirm this:

- `grep_pypi_usage` (pattern `pypi|/pypi/|releases`) matched only **two comments** — `reasons/storage.py:174` and `tests/test_api.py:353` — both mentioning "releases up to 0.59.0" when describing index-migration behavior. Neither calls out to `https://pypi.org/pypi/ftl-reasons/json`.
- `find_version_symbol` for `__version__` returned **zero definitions**, so there is no in-package version constant to compare against either.

So this is a **one-off investigation** (e.g. `curl` + `jq`, or a short `python -c` script), not a piece of shipped logic. Your job is to interpret the two halves of the diff.

## The two halves of the diff

### 1. PyPI side — `releases` keys

`GET https://pypi.org/pypi/ftl-reasons/json` returns a JSON object whose `releases` field is a map from *version string* → *list of upload records*. The comparison key is simply `Object.keys(releases)`, e.g. `["0.1.0", "0.2.0", "0.3.0", ...]`.

Relevant confirmation that the package name is correct: `pyproject.toml` line 7 (`name = "ftl-reasons"`) and CHANGELOG.md line 130, which explicitly says *"Published to PyPI as `ftl-reasons`"*.

### 2. Changelog side — version list

`CHANGELOG.md` is a Keep-a-Changelog file. Versions are the bracketed headings that match `## \[([0-9.]+)\]`. From the observatoins the headings are (with line numbers):

| Version | Line |
|---|---|
| 0.18.0 | 9 |
| 0.17.0 | 26 |
| 0.16.0 | 34 |
| 0.15.0 | 44 |
| 0.14.0 | 51 |
| 0.13.0 | 60 |
| 0.12.0 | 71 |
| 0.10.0 | 76 |
| 0.7.0 | 83 |
| 0.6.0 | 89 |
| 0.5.0 | 94 |
| 0.4.0 | 99 |
| 0.3.0 | 108 |
| **0.2.0** | **112** |
| 0.1.0 | 127 |

`grep_version_strings` (pattern `0\.2\.`) confirms **exactly one match: line 112, `## [0.2.0] - 2026-03-23`**. There is no `0.2.1`, `0.2.2`, or any other `0.2.x` entry in the changelog.

### 3. Applying the diff

Pseudo-code for the check:

```python
import re, urllib.request, json

# PyPI side
data = json.load(urllib.request.urlopen(
    "https://pypi.org/pypi/ftl-reasons/json"))
pypi_versions = set(data["releases"].keys())

# Changelog side
text = open("CHANGELOG.md").read()
changelog_versions = set(re.findall(r"^## \[(\d+\.\d+\.\d+)\]", text, re.M))

# The question: any 0.2.x ever uploaded?
pypi_02x = {v for v in pypi_versions if v.startswith("0.2.")}
print("PyPI 0.2.x:", sorted(pypi_02x))
print("Changelog 0.2.x:", sorted(v for v in changelog_versions if v.startswith("0.2.")))
print("Uploaded but undocumented:", pypi_02x - changelog_versions)
print("Documented but not uploaded:", changelog_versions - pypi_versions)
```

The **changelog side of the answer is already known**: only `0.2.0`. The PyPI side requires the actual HTTP response, which the observations **do not include** — so a definitive yes/no on "was any `0.2.x` ever uploaded" cannot be reached from the supplied snippets alone.

## What is missing

- **The PyPI JSON response body.** Without it, the diff's left-hand side (`releases` keys) is unknown. You would need to actually run the `GET` (or paste the `releases` object into a new observation) before drawing a conclusion.
- **No `__version__` constant** (per `find_version_symbol`) to cross-check the runtime version against either the changelog or PyPI.

## What the observations *do* already reveal

- **`ftl-reasons` is the correct PyPI slug** — `pyproject.toml:7` and CHANGELOG.md:130.
- **The changelog covers `0.2.0` only** — CHANGELOG.md:112, and `grep_version_strings` shows no other `0\.2\.` occurrence in the repo. If PyPI lists an extra `0.2.x`, it was uploaded but never documented.
- **Version drift exists**: `pyproject.toml` says `version = "0.59.0"` but the changelog tops out at `0.18.0`. Any naïve "changelog = truth" comparison will therefore treat all `0.19.0`–`0.59.0` PyPI releases as "missing from changelog". If you only care about `0.2.x`, this drift is irrelevant — but it does mean the diff is otherwise very noisy.
- **No automated tracking**: the only two "releases" mentions (`reasons/storage.py:174`, `tests/test_api.py:353`) are documentation comments about the FTS tokenizer, not PyPI queries.

## Topics to Explore

- [file] `CHANGELOG.md` — Source of the version list; verify that no `0.2.1`/`0.2.2` heading exists between lines 112 and 127.
- [file] `pyproject.toml` — `name`/`version` at lines 7–8 are the canonical PyPI slug and publish version; note the 0.59.0↔0.18.0 drift.
- [general] `pypi-json-api` — The `GET https://pypi.org/pypi/<project>/json` contract; `releases` keys are uploaded version strings, values are per-upload metadata.
- [general] `version-drift-between-changelog-and-pyproject` — Why changelog headers stop at 0.18.0 while `pyproject.toml` reports 0.59.0; affects any automated diff.
- [file] `reasons/storage.py` — Line 174 is the only in-repo reference to "releases"; confirms there is no PyPI-fetch code to reuse.

## Beliefs

- `ftl-reasons-is-pypi-project-name` — `pyproject.toml:7` sets `name = "ftl-reasons"`, and CHANGELOG.md:130 states "Published to PyPI as `ftl-reasons`".
- `changelog-has-single-0-2-x-heading` — The only `0.2.x` heading in `CHANGELOG.md` is `## [0.2.0]` at line 112; `grep_version_strings` for `0\.2\.` returns exactly one match.
- `pyproject-version-diverges-from-changelog` — `pyproject.toml:8` reports `0.59.0` while the highest changelog heading is `0.18.0`.
- `no-pypi-fetch-code-exists` — `grep_pypi_usage` matches only comments in `reasons/storage.py:174` and `tests/test_api.py:353`; no code calls the PyPI JSON API.
- `no-version-symbol-in-package` — `find_version_symbol` for `__version__` returns zero definitions.
