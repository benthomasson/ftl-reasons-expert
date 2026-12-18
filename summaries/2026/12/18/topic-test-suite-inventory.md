---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Enumerate `tests/test_*.py` to understand the one-file-per-feature layout and where a new feature's tests should land.

## Test layout: one file per feature

The `tests/` directory is flat. The enumeration reports **71 total entries**: `tests/__init__.py`, `tests/conftest.py`, and **69 `test_*.py` files**. There are no `unit/`, `integration/`, or per-module subdirectories; PostgreSQL tests are also in the flat directory and are controlled by markers/fixtures in `tests/conftest.py`.

Observed `tests/test_*.py` files:

```text
tests/test_access_tags.py
tests/test_add_justification.py
tests/test_any_mode.py
tests/test_api.py
tests/test_ask.py
tests/test_ask_mcp.py
tests/test_backtracking.py
tests/test_build_wiki.py
tests/test_check_quotes.py
tests/test_check_stale.py
tests/test_check_stale_issue25.py
tests/test_check_stale_pinned_lines.py
tests/test_classify_defeaters.py
tests/test_cli.py
tests/test_cluster.py
tests/test_compact.py
tests/test_contradictions.py
tests/test_dangling_dependents.py
tests/test_deduplication.py
tests/test_defeat_justification.py
tests/test_defeat_with_scope.py
tests/test_dependents_integrity.py
tests/test_derive.py
tests/test_derive_budget.py
tests/test_dialectical.py
tests/test_embeddings.py
tests/test_example.py
tests/test_export_card.py
tests/test_export_markdown.py
tests/test_hf_default_org.py
tests/test_hide_out.py
tests/test_import_agent.py
tests/test_import_beliefs.py
tests/test_import_hf.py
tests/test_import_json.py
tests/test_llm.py
tests/test_lookup_id_and_hidden_out.py
tests/test_mcp_server.py
tests/test_merkle.py
tests/test_metadata.py
tests/test_metadata_extended.py
tests/test_migrate_defeaters.py
tests/test_mind_service.py
tests/test_network.py
tests/test_network_cache.py
tests/test_nogood_id.py
tests/test_outlist.py
tests/test_pg.py
tests/test_pg_dispatch.py
tests/test_pin_sources.py
tests/test_propose_update.py
tests/test_pubsub.py
tests/test_remove_justification.py
tests/test_repair.py
tests/test_repair_premises.py
tests/test_report_belief.py
tests/test_report_gated.py
tests/test_research.py
tests/test_review.py
tests/test_review_justifications.py
tests/test_review_premises.py
tests/test_roundtrip.py
tests/test_search_sources.py
tests/test_source_type.py
tests/test_storage.py
tests/test_summarize.py
tests/test_sync_agent.py
tests/test_topics.py
tests/test_verify.py
```

## What the naming pattern tells us

The test module name generally maps to a feature or module:

| Test file | Feature area |
|---|---|
| `tests/test_network.py` | Core dependency graph / propagation / cascading, per `CLAUDE.md` project structure |
| `tests/test_storage.py` | SQLite persistence / round-trips, per `CLAUDE.md` |
| `tests/test_api.py` | Functional Python API, per `CLAUDE.md` |
| `tests/test_outlist.py` | Non-monotonic justifications, per `CLAUDE.md` |
| `tests/test_ask.py` | FTS5 search + LLM synthesis; its module docstring is `"""Tests for the ask module (FTS5 search + LLM synthesis)."""` |
| `tests/test_check_stale_pinned_lines.py` | Focused staleness behavior for pinned lines; its module docstring is `"""Staleness that follows a node's pinned lines instead of its whole file."""` |

The layout also uses **feature-family suffixes** for focused behaviors: `test_check_stale.py`, `test_check_stale_issue25.py`, and `test_check_stale_pinned_lines.py`; similarly `test_metadata.py` and `test_metadata_extended.py`, `test_network.py` and `test_network_cache.py`, and `test_review.py` / `test_review_justifications.py` / `test_review_premises.py`. So the convention is not “one file per module” strictly—it is “one file per feature area, with additional focused files when a sub-feature or issue needs isolated coverage.”

Pytest discovery is configured at the bottom of `pyproject.toml`:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
```

So by default `pytest` looks under `tests/`. `CONTRIBUTING.md:16-29` also says tests live in `tests/` and that contributors should add tests for new behavior or bug fixes.

## Where a new feature’s tests should land

For a new feature named `foo`, the natural location is:

```text
tests/test_foo.py
```

If the feature extends an existing area, add tests to the existing `tests/test_<area>.py` unless the new behavior is large enough or isolated enough to deserve its own file. Follow the existing suffix pattern if you create a focused file:

- `tests/test_<area>_<subfeature>.py`
- `tests/test_<area>_issueNN.py`

Examples from the enumeration: `tests/test_check_stale_pinned_lines.py` and `tests/test_check_stale_issue25.py`.

Put local fixtures and helpers in the new test file when they are specific to it. For example, `tests/test_ask.py` defines a local `db_path(tmp_path)` fixture and a local `run_cli(...)` helper, then groups tests into classes such as `TestExtractToolCall`. `tests/test_check_stale_pinned_lines.py` defines a local `repo(tmp_path)` fixture and helper functions like `_pinned_net` and `_check`.

Put shared fixtures in `tests/conftest.py` only when multiple test files need them. `conftest.py` already provides:

- `pytest_configure` marker registration for `pg` (`tests/conftest.py:pytest_configure`)
- a repo-root cleanliness guard that fails the session if tests leave new non-tool entries in the repository root (`tests/conftest.py:pytest_sessionstart`, `pytest_sessionfinish`, `_root_entries`)
- `pg_available`, `skip_no_pg`, and the `pg_api` fixture for PostgreSQL tests (`tests/conftest.py:pg_available`, `tests/conftest.py:pg_api`)

Use `tmp_path` for filesystem tests. The conftest guard explicitly enforces that tests must write into temporary directories, not the checkout. If the new feature needs PostgreSQL, use `pg_api` / `skip_no_pg` rather than creating a separate test directory.

Finally, the `tests/__init__.py` file makes `tests` importable as a package. That is why `tests/test_check_stale_pinned_lines.py` can do `from tests.test_cli import run_cli`. Reuse existing helpers this way when it is cleaner than duplicating CLI or fixture logic.

## Topics to Explore

- [file] `tests/conftest.py` — Shared PostgreSQL marker, `pg_api` cleanup fixture, and repo-root artifact guard that affect every new test.
- [function] `tests/test_cli.py:run_cli` — CLI invocation helper reused by feature tests such as `tests/test_ask.py` and `tests/test_check_stale_pinned_lines.py`.
- [file] `tests/test_check_stale_pinned_lines.py` — Example of a focused feature-family test with a local `repo` fixture and parameterized hash/git behavior.
- [file] `tests/test_ask.py` — Representative large feature test with local `db_path` fixture, `run_cli` helper, and class-based test grouping.
- [general] `pytest-testpaths-configuration` — How `testpaths = ["tests"]` and optional test extras such as `test` and `test-pg` affect test discovery and execution.

## Beliefs

- `tests-directory-has-69-test-modules` — The flat `tests/` directory contains 69 `test_*.py` modules plus `conftest.py` and `__init__.py`, totaling 71 entries.
- `pytest-testpaths-points-at-tests` — `pyproject.toml` configures `[tool.pytest.ini_options]` with `testpaths = ["tests"]`, so default pytest discovery starts under `tests/`.
- `tests-package-enables-cross-file-imports` — `tests/__init__.py` makes `tests` a package, enabling imports such as `from tests.test_cli import run_cli` in `tests/test_check_stale_pinned_lines.py`.
- `conftest-fails-on-new-repo-root-artifacts` — `tests/conftest.py` records repo-root entries before the session and fails the session if tests leave new non-tool entries in the repository root.
- `pg-api-fixture-requires-database-url` — `tests/conftest.py` skips PostgreSQL tests when `DATABASE_URL` is unset, and `pg_api` creates/cleans up data for a unique `domain_id`.
