---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: The public BigQuery dataset `bigquery-public-data.pypi.file_downloads` for per-version and per-installer breakdowns.

# The public BigQuery dataset `bigquery-public-data.pypi.file_downloads`

## The observations are insufficient

**This dataset is not referenced anywhere in the observed codebase.** Every targeted search returned zero matches:

| Search pattern | Matches |
|---|---|
| `bigquery-public-data` | 0 |
| `file_downloads` | 0 |
| `(?i)pypi` | 0 |
| `(?i)installer` | 0 |
| `(?i)bigquery` | 0 |

The only context available is `README.md` (244 total lines, lines 1–150 returned) and a single skill file at `.claude/skills/reasons/SKILL.md`. Together these describe **`ftl-reasons`, an implementation of Doyle's (1979) Truth Maintenance System** (`README.md`, lines 1–3):

> "An implementation of Doyle's (1979) Truth Maintenance System. Tracks beliefs as nodes in a dependency network with automatic retraction cascades and restoration."

That is a belief/justification store, not an analytics pipeline. Nothing in the observed files queries BigQuery, enumerates PyPI distributions, or reads a `installer.name` column. I therefore **cannot** explain how this repository consumes or transforms `bigquery-public-data.pypi.file_downloads`, because nothing in the information gathered indicates that it does.

## What this dataset actually is (external knowledge, not from your codebase)

The dataset lives in BigQuery and holds one row per downloaded Python package file observed by the PyPI CDN logs. The columns relevant to your question are roughly:

- **`file.version`** — the normalized version string of the downloaded artifact (`pip` has already parsed `1.0.0rc1`, `1.0.0+local`, epochs, etc. out of the filename here).
- **`file.filename`** — the raw uploaded filename, needed if you want the *exact* artifact (wheel tag, sdist, `.tar.gz` vs `.whl`).
- **`file.python_version`** — the interpreter tag the download was served for (`cp311`, `py3`, `none`, …).
- **`file.project`** — the PyPI normalized project name (PEP 503 form).
- **`details.installer.name` / `details.installer.version`** — the client-reported tool, primarily `pip`, `uv`, `poetry`, `pypa/pip`, `bandersnatch`, `browser`, etc.
- **`timestamp`** — ingestion time of the log line.

Per-version breakdowns therefore usually look like `GROUP BY file.project, file.version` with a `COUNT(*)` and a filter excluding empty `file.version` (which happens when the filename cannot be parsed). Per-installer breakdowns are `GROUP BY file.project, details.installer.name, details.installer.version`.

**Important caveat for any `installer` work:** `details.installer` is populated from the user-agent stats that PyPI collects; rows from mirrors, bots, and older clients may have an empty `installer.name`. Any per-installer percentage you compute is a percentage *of rows with a non-empty installer*, not a percentage of all downloads, unless you handle the empty bucket explicitly.

## What is missing to answer your actual question

To explain how *this* repository uses the dataset, I would need:

1. Any `.sql`, `.py`, `.ipynb`, or dbt model file containing the project ID `bigquery-public-data.pypi.file_downloads` — the search confirms none exists.
2. Any dependency declaration (e.g. `google-cloud-bigquery` in `pyproject.toml`) that would let it query BigQuery at all. `README.md` only mentions `pip install ftl-reasons` / `uv tool install ftl-reasons`.
3. Any CLI subcommand or module that emits download statistics. The full command surface documented in `README.md` (`init`, `add`, `retract`, `assert`, `nogood`, `explain`, `show`, `log`, `export`, `import-beliefs`, `search`, `list`, `export-markdown`, `check-stale`, `compact`, `hash-sources`, `trace`, `challenge`, `defend`) is entirely about belief state — none of them touch download data.
4. `.claude/skills/reasons/SKILL.md` — the only skill present; it was not read into the observations, so it may (unlikely) mention analytics, but its directory name suggests it documents the TMS skill itself.

My best inference: the question and the codebase are **unrelated artifacts**. Either the dataset should be wired into a different repository, or the task framing was misattached to `ftl-reasons`.

## Topics to Explore

- [general] `pypi-file-downloads-schema` — The authoritative column list for `bigquery-public-data.pypi.file_downloads`, especially the `file.version` normalization rules and which rows have empty `installer.name`
- [general] `installer-user-agent-attribution` — How PyPI derives `details.installer.name` from the download user-agent, and which clients (pip, uv, mirror managers, bots) actually report it
- [file] `README.md` — Lines 1–150 define the TMS model (SL justifications, nogoods, outlist); confirms this repo has no download-analytics surface
- [file] `.claude/skills/reasons/SKILL.md` — The only registered skill; worth reading to confirm whether any analytics path exists that the grep patterns missed
- [general] `bigquery-cost-control` — `file_downloads` is one of the largest tables in BigQuery; per-version/per-installer aggregations over full history need partition pruning on `timestamp` or clustering on `file.project`

## Beliefs

- `codebase-has-no-bigquery-or-pypi-references` — Searches for `bigquery-public-data`, `file_downloads`, `(?i)pypi`, `(?i)installer`, and `(?i)bigquery` each returned `total_count: 0` across the repository.
- `ftl-reasons-implements-doyles-truth-maintenance-system` — `README.md` line 2 states the project is "An implementation of Doyle's (1979) Truth Maintenance System" with nodes in a dependency network.
- `retraction-of-a-premise-cascades-to-dependents` — The `README.md` example `reasons retract source-uses-langgraph` retracts `topology-is-static` and `no-runtime-modification`, dropping status from 4/4 IN to 1/4 IN.
- `assert-restores-cascaded-dependents-without-rederivation` — The paired `reasons assert source-uses-langgraph` example restores all three nodes, matching the README's "restoration without rederivation" claim.
- `justification-outlist-enables-non-monotonic-defaults` — `README.md` documents `--unless strong-field`, where asserting the outlist node automatically retracts `default-approx` and retracting it restores it.
- `skills-directory-contains-only-the-reasons-skill` — `.claude/skills` lists exactly two entries: the `reasons/` directory and `reasons/SKILL.md`.
