---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Run GitHub/GitLab code search for `from reasons_lib`, `import reasons_lib`, and `reasons_lib.` across orgs and public repos; this is the only way to satisfy the "downstream projects" half of the check.

## Explanation

This check is an **external evidence-gathering step**, not something the local checkout can satisfy by itself. The observation `find_reasons_lib_usages` returned `total_count: 0`, so the current repository contains no `reasons_lib` references. The only way to answer “who downstream imports or calls `reasons_lib`?” is to run GitHub/GitLab code search for the three requested patterns and record the results.

### Why the local observations are insufficient

- `pyproject.toml` declares the distribution as `ftl-reasons` version `0.59.0`, and `[tool.setuptools]` includes `packages = ["reasons", "reasons_lib"]`. That means `reasons_lib` is a real importable package name, but this only proves the package exists locally — not that anyone downstream uses it.
- `find_reasons_lib_usages` searched locally and found `total_count: 0`. A local grep cannot see external consumers.
- `find_github_gitlab_mentions` returned 32 hits, but these are not code-search results. They are URL parsing tests and regexes, e.g. `reasons/check_stale.py:298`:
  ```python
  m = re.match(r'(https://github\.com/[^/]+/[^/]+/blob/).+', url)
  ```
  and test fixtures like `tests/test_pin_sources.py`, `tests/test_roundtrip.py`, etc.
- `find_code_search_logic` found many `repos` matches, but they are local filesystem mappings, not remote code search. For example, `reasons/check_stale.py:24` defines:
  ```python
  repos: dict[str, Path] | None = None,
  ```
  and `reasons/check_stale.py:37-38` resolves local paths:
  ```python
  if agent and repos and agent in repos:
      p = repos[agent] / source
  ```
  Likewise `reasons/check_stale.py:54-55` and `79-80` map repo names to local `Path` objects. There is no GitHub/GitLab search API client visible in the observations.
- `reasons/export_card.py:35` and `:87` deal with `source_repos` metadata for export cards; that is not downstream verification.
- The only “downstream” reference is `reasons/report_gated.py:24`, which is report wording:
  ```text
  description, how it was resolved, and its downstream impact (number of ...
  ```
  and `find_downstream_in_docs` returned `0`. That does not establish downstream project usage.
- `.github/workflows/tests.yml` exists, but it is CI config, not code search.

So the “downstream projects” half of the check cannot be completed from the provided local evidence. It requires authenticated GitHub/GitLab code search across the target orgs and public repositories.

### Execution checklist

1. **Use the import name, not the distribution name.**
   Search for `reasons_lib`, not `ftl-reasons`. The distribution is `ftl-reasons`, but downstream imports use `reasons_lib`.

2. **Run the three exact patterns.**
   - `from reasons_lib`
   - `import reasons_lib`
   - `reasons_lib.`

   GitHub examples:
   ```bash
   gh api search/code -f q='"from reasons_lib"' -f per_page=100
   gh api search/code -f q='"import reasons_lib"' -f per_page=100
   gh api search/code -f q='"reasons_lib."' -f per_page=100
   ```

   For each org, add an org qualifier:
   ```bash
   gh api search/code -f q='"from reasons_lib" org:YOUR_ORG' -f per_page=100
   ```

   For public repositories, omit the org qualifier and scope to Python where useful:
   ```bash
   gh api search/code -f q='"import reasons_lib" language:Python' -f per_page=100
   ```

   GitLab blob search examples:
   ```text
   GET /api/v4/search?scope=blobs&search=from%20reasons_lib
   GET /api/v4/groups/:id/search?scope=blobs&search=from%20reasons_lib
   ```
   Use a `PRIVATE-TOKEN` header. On GitLab.com, global blob search availability may be limited, so also run group/project-scoped searches for known orgs.

3. **Record evidence, not just counts.**
   Capture:
   - exact query string,
   - scope: global / org / group / project,
   - timestamp,
   - API or UI URL,
   - repository/project,
   - file path and snippet,
   - commit SHA or ref if available.

4. **Treat zero results as valid evidence only when documented.**
   A zero-result search is meaningful only if the query, scope, auth context, and date are recorded. Without that, the downstream check is incomplete.

### What is missing from the observations

The observations do not include:
- the list of GitHub/GitLab orgs to search,
- credentials/tokens for code search,
- actual API search responses,
- pagination handling,
- exclusion rules for forks, vendored code, or generated files,
- the expected report format for downstream evidence.

Therefore, the downstream-projects half of the check remains unsatisfied by the local codebase alone.

## Topics to Explore

- [file] `reasons/check_stale.py` — Shows the local `repos` path-resolution logic; useful for distinguishing local source lookup from remote code search.
- [function] `reasons/check_stale.py:resolve_source_path` — Resolves source files through local `Path` mappings, not GitHub/GitLab APIs.
- [file] `pyproject.toml` — Declares `ftl-reasons` and the `reasons_lib` package name used in the search queries.
- [general] `github-code-search-api` — Authentication, qualifiers such as `org:` and `language:`, rate limits, and pagination.
- [general] `gitlab-blob-search-api` — `scope=blobs`, group/global search limitations, and token requirements.

## Beliefs

- `reasons-lib-is-packaged` — `pyproject.toml` includes `reasons_lib` in `[tool.setuptools] packages`, so `reasons_lib` is an importable package in the distribution.
- `local-reasons-lib-search-is-empty` — `find_reasons_lib_usages` returned `total_count: 0` for the observed checkout.
- `github-gitlab-mentions-are-not-code-search-results` — The observed `gitlab|github` hits are URL regexes, test fixtures, and CI config, not remote code-search output.
- `check-stale-repos-map-to-local-paths` — `reasons/check_stale.py:24-55` uses `repos: dict[str, Path]` to resolve local source files, not to query remote repositories.
- `downstream-projects-check-requires-external-search` — The observed local evidence cannot establish downstream `reasons_lib` usage; GitHub/GitLab code search for the three patterns is required.
