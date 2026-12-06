---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Normalize hyphens, underscores, and dots so dependency searches do not miss equivalent package names.

## What the observations show

I can’t point to an actual package-name normalization implementation in the provided observations. The symbol searches report:

- `normalize_package_name`: **0 definitions / 0 occurrences**
- `search_sources`: **0 definitions / 0 occurrences**
- `grep_tests_for_package_normalization`: **0 matches**

So the feature “normalize hyphens, underscores, and dots for dependency searches” is **not visible** in the captured code snippets.

The closest search-related code is `tests/test_search_sources.py`, which tests `reasons.ask.search_source_chunks`. That code creates a SQLite FTS5 `chunks` table and searches natural-language source text such as `"retraction"` and `"justifications"`; it is not package/dependency-name lookup. See `tests/test_search_sources.py` throughout, especially the `_create_fts_db` helper and `TestSearchSourceChunks`.

The normalization grep hits are unrelated:

- `reasons/import_agent.py:95` defines `_normalize_markdown` for belief import formatting.
- `reasons/import_agent.py:131` defines `_normalize_json` for belief import formatting.
- `reasons/build_wiki.py:63-68` uses `canonical_id` to resolve duplicate belief links.
- `reasons/__init__.py:38` stores a `dependents: set[str]` reverse index for the belief dependency graph.
- `reasons/import_agent.py:31` defines `_fixup_dependents` to rebuild belief-network dependents.

Those are about belief networks and import formats, not Python/package-name canonicalization.

The only separator-replacement matches are display-formatting code:

- `reasons/export_card.py:107`: `project_name.replace("-", " ").replace("_", " ").title()`
- `reasons/cli.py:581`: `ts_key.replace("_", " ").title().replace(" At", "")`

Those convert separators into spaces for human-readable labels. They do **not** create canonical lookup keys, and they would not make `foo-bar`, `foo_bar`, and `foo.bar` equivalent for a dependency search.

## What the desired behavior would require

For package-name searches, normalization needs to be applied on both sides of the lookup:

1. When package dependency names are stored/indexed.
2. When a search query is normalized before comparison.

A PEP 503-style canonicalization is typically:

```python
import re

def normalize_package_name(name: str) -> str:
    return re.sub(r"[-_.]+", "-", name).lower()
```

That would map equivalents like:

- `foo-bar`
- `foo_bar`
- `foo.bar`

to the same canonical key, such as `foo-bar`.

The key invariant is: **store/search by canonical key, but preserve the original string for display**. The existing `replace(...)` calls in `reasons/export_card.py:107` and `reasons/cli.py:581` are insufficient because they are display formatting, not identity normalization.

## What is missing from the observations

To explain the actual implementation, we would need:

- The definition of `normalize_package_name` or equivalent helper.
- The dependency/package search entry point.
- The write/index path that stores package dependency names.
- The query path that looks them up.
- Tests covering `foo-bar`, `foo_bar`, and `foo.bar` equivalence.

Because those are absent, the conclusion is: **the observed code does not demonstrate package-name separator normalization for dependency searches.**

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — The actual search function exercised by `tests/test_search_sources.py`; confirm whether it performs any name canonicalization or only FTS text search.
- [file] `tests/test_search_sources.py` — Shows the current search tests target source-chunk FTS lookup, not package-name or dependency-name equivalence.
- [file] `reasons/__init__.py` — Defines belief dependency node fields such as `dependents`; inspect how dependency identifiers are stored and whether any canonical key exists.
- [function] `reasons/import_agent.py:_normalize_markdown` — Contains normalization logic, but for belief import formats rather than package names; useful to distinguish unrelated overloaded terminology.
- [general] `package-name-canonicalization` — Search for PEP 503-style normalization separately from the existing belief/import normalization code.

## Beliefs

- `normalize-package-name-is-not-present` — The provided observations contain no definition or occurrence of a `normalize_package_name` symbol.
- `search-sources-tests-target-fts-chunks` — `tests/test_search_sources.py` exercises `reasons.ask.search_source_chunks` against an SQLite FTS5 `chunks` table, not package dependency lookups.
- `separator-replacements-are-display-formatting` — The only observed replacements of `-`, `_`, or `.` are in `reasons/export_card.py:107` and `reasons/cli.py:581` and produce human-readable labels.
- `dependency-graph-code-lacks-package-normalization` — The dependency-related matches in `reasons/__init__.py:38` and `reasons/import_agent.py:31` concern belief-network `dependents`, not canonical package-name search.
- `package-normalization-tests-are-absent` — The test grep for `normaliz|hyphen|underscore|package.?name|equivalent` returned zero matches.
