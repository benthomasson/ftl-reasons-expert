---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Decide and document the exact committed layout for `pypi_identity.json`, `libraries_io_dependents.json`, and `manifest.json`

## Decision

The exact committed layout for `pypi_identity.json`, `libraries_io_dependents.json`, and `manifest.json` **cannot be determined from the observations**. Documenting a path or JSON schema would be speculative.

Evidence from the observations:

- `pypi_identity.json` has **0 indexed references** (`search_pypi_identity_refs.total_count == 0`).
- `libraries_io_dependents.json` has **0 indexed references** (`search_libraries_io_dependents_refs.total_count == 0`).
- `manifest.json` has **0 indexed references** (`search_manifest_json_refs.total_count == 0`).
- `.gitignore` (21 lines total) lists artifacts such as `network.json`, `beliefs.md`, `entries/`, `logs/`, and `*.log`, but **none of the three target filenames**.
- `CLAUDE.md` (99 lines total) documents the project structure as `reasons/` and `tests/`; it does not mention PyPI identity data, Libraries.io dependents data, or a committed `manifest.json`.
- `tests/test_dependents_integrity.py` (377 lines total) tests `Network._rebuild_dependents()` and `Network.verify_dependents()` as an **in-memory dependents reverse index**, not a `libraries_io_dependents.json` artifact.
- `tests/test_dangling_dependents.py` (223 lines total) tests dangling dependent references during propagation in `_propagate`; this is also about `Network` state, not a JSON file.

**Interim documented state:** these three files have no observed committed layout. They should not be added to the committed tree until their producer, consumer, path, and schema are defined. If they are intended to be committed fixtures or generated artifacts, the repository needs a separate decision covering:

- exact repo-relative paths,
- whether they are generated or hand-maintained,
- required top-level JSON keys and types,
- whether `.gitignore` should exclude them,
- which code reads or writes them.

## Topics to Explore

- [general] `pypi-identity-json-producer-consumer` — Find any code that reads, writes, validates, or generates `pypi_identity.json`; the current search found zero references.
- [general] `libraries-io-dependents-json-producer-consumer` — Locate the intended producer and consumer for `libraries_io_dependents.json` and determine whether it is a fixture, cache, or generated report.
- [general] `manifest-json-producer-consumer` — Determine whether `manifest.json` belongs to packaging, test fixtures, an external integration, or does not exist yet.
- [file] `.gitignore` — Confirm whether the three JSON artifacts are intentionally unignored because they should be committed, or whether `.gitignore` is incomplete.
- [function] `reasons/network.py:verify_dependents` — Understand the in-memory dependents index tested by `tests/test_dependents_integrity.py` so it is not confused with a Libraries.io JSON file.

## Beliefs

- `pypi-identity-json-has-no-indexed-references` — The pattern `pypi_identity.json` returned 0 matches in the observed codebase search.
- `libraries-io-dependents-json-has-no-indexed-references` — The pattern `libraries_io_dependents.json` returned 0 matches in the observed codebase search.
- `manifest-json-has-no-indexed-references` — The pattern `manifest.json` returned 0 matches in the observed codebase search.
- `gitignore-does-not-ignore-target-artifacts` — The observed `.gitignore` content does not list `pypi_identity.json`, `libraries_io_dependents.json`, or `manifest.json`.
- `dependents-tests-cover-in-memory-index-not-json` — `tests/test_dependents_integrity.py` tests `Network._rebuild_dependents()` and `verify_dependents()` rather than a `libraries_io_dependents.json` file.
