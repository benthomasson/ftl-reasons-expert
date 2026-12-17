---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Practice anchored `repo:` and `file:` filters for multi-repo import audits.

## What the observations support

The codebase clearly treats `repo:` as a **provenance/source-reference prefix**. Examples include:

- CLI help describes `--source` as `Provenance (repo:path)` in `reasons/cli.py:3419`, `reasons/cli.py:3568`, and `reasons/cli.py:3721`.
- A positional `source_ref` is documented as `Source reference (e.g. repo:path/file.md)` in `reasons/cli.py:3547`.
- API-level source values are represented as strings such as `repo:file.py`, `repo:src/foo.py`, `repo:a.md`, and `repo:main.py` in `tests/test_api.py:136`, `tests/test_api.py:1505`, `tests/test_api.py:2267`, `tests/test_api.py:2301`, etc.
- `reasons/pg.py:1050` builds keys as `repo:{name}`, and `reasons/pg.py:1067` queries for keys using `LIKE 'repo:%%'`. This is the closest observed “anchored” filter behavior: prefix-based selection of `repo:`-prefixed keys.

However, the observations do **not** show an implementation of a “practice anchored `repo:` and `file:` filter” for multi-repo import audits.

In particular:

- No matches were found for `practice` (`find_practice_concept` total_count is `0`).
- No matches were found for `multi.?repo|multi_repo` (`find_multi_repo` total_count is `0`).
- The observed `file:` matches are mostly unrelated identifiers or display text, e.g. `review_file`, `beliefs_file`, `nogoods_file`, `Source file:`, and `Source file:`. They are not evidence of a `^file:` or `file:` provenance filter.
- `repo/reasons/import_agent.py` and `repo/tests/test_search_sources.py` were not found, so the likely audit/search implementation and tests are missing from the provided evidence.

So the supported interpretation is: `repo:` is a source-ref prefix used in node/source provenance and in PostgreSQL key filtering. There is not enough evidence to explain anchored `file:` filters or a multi-repo import-audit practice in detail.

## Practical takeaway

If you are auditing imported beliefs across multiple repos, the observed contract is likely:

1. Source refs are stored as strings with a provenance prefix, e.g. `repo:path/file.md`.
2. Repo-prefixed values can be selected by prefix, as shown by `key LIKE 'repo:%%'` in `reasons/pg.py:1067`.
3. Multiple source refs can be attached to a node; tests exercise this around `tests/test_api.py:2267`–`tests/test_api.py:2320`.
4. For an anchored `file:` filter, you would need to inspect the actual filter/search implementation, because the observed `file:` hits are not filter syntax.

## Topics to Explore

- [file] `reasons/pg.py` — Inspect key construction and the `LIKE 'repo:%%'` query around lines 1050–1067 to confirm how repo-prefixed keys are stored and retrieved.
- [file] `reasons/api.py` — Trace `source` / `source_ref` handling in `add_node`, `add_source`, export, and snapshot paths, especially around the behaviors tested in `tests/test_api.py:2267`–`2320`.
- [file] `reasons/cli.py` — Review source-reference argument definitions at lines 3419, 3547, 3568, and 3721 to understand the user-facing provenance contract.
- [general] `missing-search-filter-implementation` — Locate the actual anchored `repo:` / `file:` filter code; it is not present in the observations.
- [general] `multi-repo-import-audit-tests` — Find or add tests that verify multi-repo provenance grouping and anchored `file:` filtering; `tests/test_search_sources.py` was not found.

## Beliefs

- `repo-prefix-is-a-source-ref-contract` — Observed API and CLI contracts represent source references as strings beginning with `repo:`, such as `repo:path/file.md`.
- `pg-repo-filter-uses-prefix-like-query` — `reasons/pg.py:1067` filters domain keys with `LIKE 'repo:%%'`, matching only `repo:`-prefixed keys.
- `file-colon-matches-are-not-filter-evidence` — The observed `file:` matches are identifiers or messages such as `review_file`, `beliefs_file`, and `Source file:`, not anchored `file:` filter syntax.
- `practice-identifier-is-absent` — No `practice` concept appears in the searched observations.
- `multi-repo-identifier-is-absent` — No `multi_repo` or `multi-repo` identifier appears in the searched observations.
