---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Query PyPI download stats for the real distribution name `ftl-reasons`; remember downloads do not prove `reasons_lib` imports.

# Querying PyPI download stats for `ftl-reasons` — and why they say nothing about `reasons_lib`

*(Line numbers below are 0-indexed, matching the observation tool's output.)*

## 1. Three different names are in play — don't conflate them

This project has one **distribution name** but two **import names**, plus console scripts. Download stats exist only for the first:

| Role | Name | Defined at |
|---|---|---|
| Distribution (PyPI project) name | `ftl-reasons` | `pyproject.toml:5` — `name = "ftl-reasons"` |
| Import names (top-level packages in the wheel) | `reasons`, `reasons_lib` | `pyproject.toml:30` — `packages = ["reasons", "reasons_lib"]` |
| Console scripts | `reasons`, `reasons-mcp` | `pyproject.toml:26–27` |

PyPI's download statistics are keyed **by distribution name only**. So every query must use `ftl-reasons` — the same name users are told to install (`pip install ftl-reasons` at `README.md:19`, `uv tool install` at line 25, `uvx ftl-reasons <command>` at line 31), and the name `CHANGELOG.md:110` confirms was "Published to PyPI as `ftl-reasons`". The git remote (`benthomasson/ftl-reasons.git`) corroborates it.

If you query `reasons`, you'll either get a 404 or a *different project's* numbers — a silent wrong answer. If you query `reasons_lib`, you'll get nothing at all: it's a directory inside the wheel, not a distribution. And note `CLAUDE.md:4` says the project was previously called `rms` — yet another name that is not this PyPI project. (PEP 503 normalization means `ftl-reasons` and `ftl_reasons` are the same project; `reasons` is not.)

## 2. How to actually query the stats

The codebase contains **zero download data** — the numbers live on PyPI's infrastructure. Three practical routes:

```bash
# pypistats HTTP API (aggregates PyPI's BigQuery export)
curl -s https://pypistats.org/api/packages/ftl-reasons/recent
curl -s https://pypistats.org/api/packages/ftl-reasons/overall

# pypistats CLI — exclude mirror traffic, which inflates counts
uvx pypistats overall ftl-reasons --mirrors false
```

```sql
-- Source of truth: PyPI's public BigQuery export (~last 365 days)
SELECT DATE(timestamp) AS day, COUNT(*) AS downloads
FROM `bigquery-public-data.pypi.file_downloads`
WHERE file.project = 'ftl-reasons'
  AND DATE(timestamp) >= DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
GROUP BY day ORDER BY day;
```

BigQuery is the only place to get per-version breakdowns (`file.version`) — useful for gauging adoption of `0.59.0` (`pyproject.toml:6`), though BigQuery only retains roughly a year of data.

## 3. Why downloads prove nothing about `reasons_lib`

The caveat in the task is the whole point. Walk the inference chain and watch every link break:

```
file download of ftl-reasons
  ⇏ install        (pip/uv cache hits; `uvx ftl-reasons` downloads into a throwaway env)
  ⇏ any import     (CLI users run `reasons`/`reasons-mcp` scripts and never touch the library API)
  ⇏ a reasons_lib import  (both import names ship in the same wheel; the count can't be split)
```

Concretely, from the observations:

- **One wheel, two import names.** `pyproject.toml:30` puts both `reasons` and `reasons_lib` in a single distribution. Download stats are per-distribution, so a number like "1,000 downloads/month" is equally consistent with "nobody has ever typed `import reasons_lib`" and "everyone still does." The data contains **zero bits** about import-name usage.
- **`reasons_lib` is a pure re-export shim.** `reasons_lib/__init__.py` is two statements: a docstring saying "use ``import reasons`` instead" (line 0) and `from reasons import *` (line 1). `CLAUDE.md:24` and `:35` document it as backwards-compat only. Importing it yields objects identical to `import reasons` — no runtime trace distinguishes them.
- **Many downloads are CLI-only.** `README.md:31` pushes `uvx ftl-reasons <command>`, and `[project.scripts]` installs `reasons` and `reasons-mcp`. A user can download and use this project daily without ever importing either Python package.
- **PyPI collects download logs, not telemetry.** It has no visibility into imports (or even installs, thanks to caching). Counts are a noisy upper bound in both directions: mirrors inflate, caches deflate, CI runs and `uvx` cache misses inflate.

## 4. What would actually answer "is anyone still using `reasons_lib`?"

Download stats can't answer this — and it's a live question, because `CHANGELOG.md:136` shows `reasons_lib.api` was once the *documented* API layer, so legacy consumers plausibly exist. Better signals:

1. **Code search** for `import reasons_lib` / `from reasons_lib` across GitHub/Sourcegraph.
2. **Reverse-dependency analysis** (libraries.io or PyPI JSON API on suspected dependents).
3. **Add a `DeprecationWarning`** to `reasons_lib/__init__.py:1` and watch issue trackers — the only way to make invisible usage visible.

## 5. What's missing from the observations

- No actual download counts, dates, or version breakdowns — these require the external queries above.
- The full rename history (`rms` → `reasons_lib` → `reasons`) — only two CHANGELOG lines were surfaced; more context around lines 110–136 would date the shim's introduction.
- No list of downstream dependents who might be importing `reasons_lib`.

---

## Topics to Explore

- [general] `pypistats-and-pepy` — Fetch real numbers via `https://pypistats.org/api/packages/ftl-reasons/overall` or pepy.tech/project/ftl-reasons; the repo contains no download data, so external queries are the only source.
- [general] `bigquery-pypi-file-downloads` — Query `bigquery-public-data.pypi.file_downloads` filtered on `file.project = 'ftl-reasons'`; supports per-version and per-Python-version breakdowns that pypistats doesn't expose.
- [file] `CHANGELOG.md` — Reconstruct the rename history (`rms` per CLAUDE.md:4, `reasons_lib.api` at line 136, canonical `import reasons` today) to gauge how much legacy shim usage might exist.
- [file] `reasons_lib/__init__.py` — The two-statement shim; the natural place to add a DeprecationWarning to generate the usage signal download stats cannot provide.
- [general] `downstream-reasons-lib-usage` — GitHub/Sourcegraph code search for `import reasons_lib` / `from reasons_lib` in third-party repos to find real consumers of the shim.

## Beliefs

- `distribution-name-is-ftl-reasons` — The PyPI project name is `ftl-reasons` (pyproject.toml:5); `reasons` and `reasons_lib` are import names with no download stats of their own.
- `ftl-reasons-contains-reasons-and-reasons-lib` — A single `ftl-reasons` wheel ships both the `reasons` and `reasons_lib` top-level packages (pyproject.toml:30), so per-distribution download counts cannot be attributed to either import name.
- `reasons-lib-reexports-reasons` — `reasons_lib/__init__.py`'s only code line is `from reasons import *`, so `import reasons_lib` binds exactly the objects `import reasons` does.
- `downloads-do-not-prove-imports` — PyPI stats for `ftl-reasons` count wheel/sdist file fetches; they carry no information about whether `reasons`, `reasons_lib`, or only the `reasons`/`reasons-mcp` console scripts (pyproject.toml:26–27) were ever executed.
- `ftl-reasons-has-zero-runtime-dependencies` — `dependencies = []` (pyproject.toml:11), so a download of `ftl-reasons` always originates from an explicit request for this distribution, never from resolving its own requirements.
