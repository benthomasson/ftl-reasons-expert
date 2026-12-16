---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Determine whether ignore behavior is only mentioned for git-pinned sources and `reasons.db`, or whether a real file-search ignore mechanism exists elsewhere.

## Explanation

No — based on the observations, ignore behavior is **not** limited to git-pinned sources and `reasons.db`. There is clear test evidence of a separate filesystem/file-selection ignore mechanism in the wiki builder, although the implementation source is not included in the observations.

### 1. `reasons.db` ignore is only a documentation mention

The only observed ignore-related mention of `reasons.db` is in exported Markdown text:

- `reasons/export_card.py:145` — `"| reasons.db | SQLite database (gitignored, regenerate with reasons import-json network.json) |"`

That is documentation about `.gitignore`, not a code path that filters file searches.

### 2. Git-pinned source ignore behavior is real and tested

The pinned-source tests exercise real git-aware ignore semantics:

- `tests/test_pin_sources.py:87` — `test_ignores_changes_to_other_files`
- `tests/test_pin_sources.py:278` — `test_git_false_ignores_pinned_sha`
- `tests/test_pin_sources.py:345` — `test_ignores_change_outside_pinned_range`

These import functions from `reasons.check_stale`, such as `file_changed_since` and `file_lines_changed_since`, so this is a real ignore mechanism for staleness/change detection, not just a comment.

### 3. There is a separate real ignore behavior tested for wiki file discovery/selection

The strongest evidence for a non-git, filesystem-oriented ignore mechanism is in `tests/test_build_wiki.py`:

- `tests/test_build_wiki.py:765` — `test_manifest_paths_outside_dir_are_ignored`
- `tests/test_build_wiki.py:965` — `test_spelling_of_a_user_file_inside_dir_is_ignored`
- `tests/test_build_wiki.py:973` — `test_file_in_a_subdirectory_is_ignored`
- `tests/test_build_wiki.py:981` — `test_case_variant_of_a_page_is_ignored`

These tests assert that certain files are ignored during wiki building, which is a real file-selection/filtering behavior. However, the observations do **not** include the corresponding implementation in `reasons/build_wiki.py`, so we cannot cite the exact function or line that performs the filtering.

### 4. The generic file-walk grep is inconclusive

The `os.walk|rglob|glob\(` grep only found matches in `tests/test_build_wiki.py` output assertions:

- `tests/test_build_wiki.py:869`
- `tests/test_build_wiki.py:872`
- `tests/test_build_wiki.py:924`
- `tests/test_build_wiki.py:946`
- `tests/test_build_wiki.py:1033`

These are assertions like `out.glob("*.md")`, not source-level file traversal. So either the wiki builder uses a different API such as `Path.iterdir()` / `os.listdir()` / `os.scandir()`, or the grep pattern missed the implementation.

### 5. Other “ignore” matches are unrelated to file-search ignoring

Examples:

- `reasons/check_quotes.py:10` and `:20` — quote parsing ignore behavior
- `reasons/pg.py:19` — `# type: ignore[assignment]`
- `reasons/storage.py:105` — comment about readers ignoring something and `reasons embed` removing it
- `tests/test_metadata.py:166` — frontmatter ignored gracefully
- `tests/test_search_sources.py` — tests `search_source_chunks` against a SQLite FTS `chunks.db`, not filesystem ignore behavior

### Bottom line

A real filesystem ignore mechanism exists elsewhere — most likely in the wiki-building code exercised by `tests/test_build_wiki.py`. But the observations are insufficient to identify the exact source implementation. To confirm it, read `reasons/build_wiki.py` and search for terms like `manifest`, `iterdir`, `listdir`, `scandir`, `skip`, `exclude`, `filter`, `suffix`, and `name`.

## Topics to Explore

- [file] `reasons/build_wiki.py` — Likely contains the implementation behind the ignore tests in `tests/test_build_wiki.py` lines 765, 965, 973, and 981.
- [general] `build-wiki-manifest-filtering` — Search for `manifest`, `iterdir`, `listdir`, `scandir`, `exclude`, and `skip` to find the exact file-discovery ignore mechanism.
- [function] `reasons/check_stale.py:file_changed_since` — Implements git-aware change detection used by pinned-source ignore tests.
- [function] `reasons/check_stale.py:file_lines_changed_since` — Covers pinned-line range ignore behavior and is imported by `tests/test_pin_sources.py`.
- [file] `tests/test_build_wiki.py` — Defines the expected file-selection ignore cases that should map back to source behavior.

## Beliefs

- `reasons-db-ignore-mention-is-documentation` — The `reasons.db` ignore mention at `reasons/export_card.py:145` is generated Markdown text, not a filesystem filter.
- `git-pinned-source-ignore-is-tested-in-test-pin-sources` — `tests/test_pin_sources.py:87`, `:278`, and `:345` assert that git-aware/pinned checks ignore unrelated files and changes outside pinned ranges.
- `build-wiki-has-filesystem-ignore-tests` — `tests/test_build_wiki.py:765`, `:965`, `:973`, and `:981` assert ignore behavior for manifest paths outside the directory, subdirectory files, spelling variants, and case variants.
- `search-sources-tests-do-not-test-filesystem-ignore` — `tests/test_search_sources.py` exercises `search_source_chunks` over a SQLite FTS `chunks.db`, not filesystem ignore rules.
- `file-walk-grep-matches-only-test-globs` — The observed `os.walk|rglob|glob\(` results are only test output assertions in `tests/test_build_wiki.py`, with no source traversal matches shown.
