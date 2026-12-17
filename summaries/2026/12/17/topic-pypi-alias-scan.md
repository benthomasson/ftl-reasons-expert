---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Probe `rms`, `ftl-rms`, `reasons`, `reasons-lib`, `ftl-reasons-lib` on PyPI's JSON API and compare `author`/`maintainers` fields against the current `ftl-reasons` record to identify a predecessor distribution, if any.

# Probing PyPI for a predecessor distribution

## TL;DR

The repository gives you one strong, explicitly documented rename signal — `rms` → `reasons` at version 0.3.0 — plus the actual PyPI distribution name `ftl-reasons`. It gives you **no** signal at all for `ftl-rms`, `reasons-lib`, or `ftl-reasons-lib`. And because `pyproject.toml` declares no `authors` or `maintainers`, the author-field comparison you're describing is likely to be a wash against the *current* record. The observations contain no PyPI JSON payloads, so the probe itself has not been run here — this is a plan for what to do and what the code already tells you about the answer.

---

## 1. What the codebase already says

### The distribution name vs. the import package

`pyproject.toml` (lines 4–11):

```toml
[project]
name = "ftl-reasons"
version = "0.59.0"
description = "Reasons — automatic belief retraction and dependency-directed backtracking"
...
```

But the importable packages are different:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"

[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

So the mapping is:

| Concept | Name |
|---|---|
| PyPI distribution | `ftl-reasons` |
| Primary import package | `reasons` |
| Back-compat import package | `reasons_lib` |
| CLI entry point | `reasons` |

`reasons/metadata.py:_get_generator()` (lines 15–22) hard-codes the *distribution* name, not the package name:

```python
def _get_generator() -> str:
    try:
        from importlib.metadata import version
        v = version("ftl-reasons")
    except Exception:
        v = "unknown"
    return f"ftl-reasons/{v}"
```

This is the one place in the codebase that asserts "my PyPI name is `ftl-reasons`" at runtime. It is also the string written into every export (`tests/test_metadata.py::TestBuildMeta::test_basic_fields` asserts `"ftl-reasons/" in meta["generator"]`).

### The rename is documented in the changelog

`CHANGELOG.md` line 110, under `[0.3.0] - 2026-03-23`:

> - Published to PyPI as `ftl-reasons`

And immediately preceding it (same 0.3.0 block):

> - Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study

That is the only direct evidence in the repo about a predecessor name. `rms` is the *pre-rename* CLI/library/package name. Note the careful wording: "Renamed from `rms` to `reasons`" — it does **not** say the PyPI distribution was ever called `rms` or `ftl-rms`; it says the *CLI, library, and package* were. Version 0.2.0 (line 115) is where "PyPI packaging with readme and license" first appears, but 0.2.0 predates the rename, so whatever the 0.2.0 distribution name was, it wasn't `ftl-reasons`.

Version 0.1.0's changelog notes `reasons_lib.api` as the Python API layer, so `reasons_lib` has existed as an import package since the very first release — before the rename to `reasons`.

### Author / maintainer metadata is absent

`find_author_maintainer_handling` returns `total_count: 7`, and every hit is unrelated — they are all HTTP `"Unauthorized"` strings in `tests/test_hf_default_org.py`, `tests/test_import_hf.py`, `tests/test_merkle.py`, `tests/test_mind_service.py`, and `tests/test_cli.py`. There is **zero** reference to `author`, `authors`, `maintainer`, or `maintainers` anywhere in `pyproject.toml` or the source.

Concretely, `pyproject.toml` has no `[project.authors]`, no `[project.maintainers]`, and no `[project.urls]`. That means:

- `info.author` / `info.author_email` on PyPI for `ftl-reasons` will be empty (**unless** it was set by hand on the PyPI project page, which PyPI no longer commonly permits for newer projects).
- The only owner identity PyPI will expose is the *project owner account* (e.g. `benthomasson`), which is **not** included in the `/pypi/{name}/json` `info` block — it appears on the HTML project page, not the JSON API.

Git does tell you the owner: `.git/config` line 7 is `url = git@github.com:benthomasson/ftl-reasons.git`, and the git log lines show `Ben Thomasson <bthomass@redhat.com>` as commit author.

### The compatibility shim

`reasons_lib/metadata.py` is three lines:

```python
"""Backwards-compatibility shim — use ``from reasons.metadata`` instead."""
from reasons.metadata import *  # noqa: F401,F403
```

This is *internal* back-compat for the import path, not evidence of a separate PyPI distribution named `reasons-lib`.

---

## 2. What the probe should actually do

The PyPI JSON API for a distribution is:

```
GET https://pypi.org/pypi/{name}/json
```

A `200` returns a payload; a `404` means the name is unregistered. The minimal probe:

```python
import json, urllib.request, urllib.error

def probe(name):
    url = f"https://pypi.org/pypi/{name}/json"
    try:
        with urllib.request.urlopen(url) as r:
            return json.load(r)
    except urllib.error.HTTPError as e:
        if e.code == 404:
            return None
        raise
```

Then for each of `rms`, `ftl-rms`, `reasons`, `reasons-lib`, `ftl-reasons-lib`, and the current `ftl-reasons`, extract:

- `info.name`, `info.version`, `info.summary`
- `info.author`, `info.author_email`
- `info.maintainer`, `info.maintainer_email`
- `info.home_page`, `info.project_urls`
- `info.requires_dist`
- `sorted(releases.keys(), key=packaging.version.parse)` — to compare release timelines
- `urls[*].filename` — sdist/wheel filenames embed the distribution name, and `urls[*].upload_time_iso_8601` gives per-release dates

Compare the candidate's earliest `upload_time` against `ftl-reasons` 0.3.0's `upload_time`. A predecessor must predate it.

### Three subtleties that will bite you

1. **There is no `maintainers` list in the JSON API.** The JSON schema exposes `info.maintainer` and `info.maintainer_email` as **singular strings**. PEP 621's `[project.maintainers]` is a list of `{name, email}` dicts, but setuptools flattens it and PyPI only surfaces one string. So "compare `author`/`maintainers`" is really "compare `author` and `maintainer` strings." If both are `""`, the comparison has no discriminating power.

2. **Absent metadata means empty strings, not missing keys.** For `ftl-reasons`, `info.author` will almost certainly be `""` (or `null`) because `[project.authors]` isn't in `pyproject.toml`. Any candidate that also published without authors will match "empty == empty," which is not evidence of common ownership.

3. **PEP 503 normalization.** `rms`, `RMS`, `r_m_s`, and `r-m-s` all resolve to the same project. `ftl-rms` and `ftl_rms` do too. Normalize before deduping the candidate list.

Because of #1 and #2, the **stronger identity signals** are:

- `info.project_urls["Source"]` / `["Homepage"]` matching `github.com/benthomasson/ftl-reasons`
- `info.summary` matching the `ftl-reasons` description ("Reasons — automatic belief retraction and dependency-directed backtracking")
- `info.requires_dist` containing a distinctive dependency from `[project.optional-dependencies]` (e.g. `psycopg`, `sentence-transformers`, `mcp`, `langchain-anthropic`)
- the sdist filename in `urls[*].filename` containing `rms` vs `reasons`

---

## 3. Applying it to each candidate

| Candidate | Evidence in repo | Likely interpretation |
|---|---|---|
| `rms` | `CHANGELOG.md` 0.3.0: "Renamed from `rms` to `reasons` (CLI, library, package)"; `find_candidate_distribution_names` matched `\brms\b` | Pre-0.3.0 **name** for the CLI/library/package. Whether a *PyPI distribution* was ever published under `rms` is not stated. Unlikely to be free on PyPI (very short, common). |
| `ftl-rms` | No references in `pyproject.toml`, `CHANGELOG.md`, `reasons/`, or tests. Only `ftl-reasons` appears in git paths. | Plausible PyPI-safe variant of `rms` used *before* the 0.3.0 rename to `ftl-reasons`. **This is the most likely predecessor distribution name** if the pre-0.3.0 releases were actually published. Unverified by the repo. |
| `reasons` | `[project.scripts]` and `packages = ["reasons", ...]`; the 0.3.0 rename target | The *import/CLI* name post-0.3.0, not the distribution name. No evidence the distribution was ever `reasons` (the distribution is and was `ftl-reasons` from 0.3.0 onward). |
| `reasons-lib` | `reasons_lib` import package (shim); 0.1.0 changelog names `reasons_lib.api` | Possible historical distribution name for the pre-0.3.0 library. Also consistent with `ftl-reasons` being chosen because a bare `reasons`/`reasons-lib` was taken. Unverified. |
| `ftl-reasons-lib` | Nothing in the repo beyond the `reasons_lib` package | Least likely; no changelog or config reference. |

The changelog structure — 0.1.0 already ships `reasons_lib.api`, 0.2.0 adds PyPI packaging, 0.3.0 renames and publishes as `ftl-reasons` — strongly suggests that whatever was on PyPI *before* 0.3.0 (if anything) was a `*-rms` or `*-lib`-flavored name. `rms` alone would have collided with a very common short name, so `ftl-rms` (the org prefix + `rms`) is the natural distribution name for the pre-rename era.

---

## 4. What is missing from the observations

The observations contain **no PyPI JSON responses** — no status codes, no `info` dicts, no release timelines. The only PyPI-related contents are:

- `find_pypi_and_metadata_references`: `CHANGELOG.md` lines 110 and 115
- `find_candidate_distribution_names`: a regex sweep of `.git/` files, all returning `ftl-reasons` or branch names
- `find_author_maintainer_handling`: seven false positives on `"Unauthorized"`

Therefore I can say, from the code alone: **`rms` is the documented predecessor name of the CLI/library/package, and the current distribution is `ftl-reasons` with no declared authors.** I cannot confirm from the observations that `ftl-rms`, `reasons`, `reasons-lib`, or `ftl-reasons-lib` exist (or existed) as PyPI distributions, nor whether any of them share `author`/`maintainer` with `ftl-reasons`. To finish this task you need the actual JSON payloads for each of the six names plus the `info.author` / `info.maintainer` / `project_urls` / release-date fields.

A caveat on the plan itself: given `pyproject.toml` declares no `[project.authors]`, comparing `info.author` against `ftl-reasons` will almost certainly compare `""` to `""`. The comparison will only be meaningful if the probe falls back to `info.project_urls`, `info.summary`, and release timestamps — or if it checks PyPI's project *owner* page (HTML) rather than the JSON `info` block, since owners are not in `/pypi/{name}/json`.

---

## Topics to Explore

- [file] `pyproject.toml` — Add `[project.authors]`, `[project.maintainers]`, and `[project.urls]` so future probes (and downstream `generator` strings) carry a real ownership signal instead of empty strings.
- [file] `CHANGELOG.md` — Read the full 0.1.0–0.3.0 range to see exactly which names (`rms`, `reasons_lib`, `reasons`) were renamed and when PyPI publishing first began.
- [function] `reasons/metadata.py:_get_generator` — The single hard-coded `version("ftl-reasons")` call; if the distribution is ever renamed again (or a predecessor was probed under a different name), this is where the name lives.
- [general] `pypi-json-probe` — Script the `/pypi/{name}/json` fetch, normalize names per PEP 503, and diff `info.author`/`info.maintainer`/`project_urls`/earliest upload time against `ftl-reasons` 0.3.0's upload date.
- [general] `pep-503-name-normalization` — Confirm that `ftl-rms` vs `ftl_rms` vs `FTL.RMS` are one project before you count candidates, or you will double-count.

---

## Beliefs

- `ftl-reasons-has-no-declared-authors` — `pyproject.toml`'s `[project]` section (lines 4–11) omits `authors` and `maintainers`, so `info.author`/`info.maintainer` on PyPI for `ftl-reasons` will be empty strings unless set out-of-band.
- `changelog-documents-rms-to-reasons-rename` — `CHANGELOG.md` under `[0.3.0] - 2026-03-23` (line ~109–110) records the rename from `rms` to `reasons` across CLI, library, and package immediately before the first PyPI publication as `ftl-reasons`.
- `pyproject-distribution-name-is-ftl-reasons` — `pyproject.toml` line 5 sets `name = "ftl-reasons"` while `tool.setuptools` lists packages `["reasons", "reasons_lib"]`; the distribution name and the import package names differ.
- `reasons-lib-module-is-a-compat-shim` — `reasons_lib/metadata.py` consists solely of `from reasons.metadata import *`, re-exporting the modern module rather than reimplementing it.
- `get-generator-hardcodes-distribution-name` — `reasons/metadata.py:_get_generator` resolves the version via `importlib.metadata.version("ftl-reasons")`, making the distribution name a runtime invariant for every export's `generator` field.
