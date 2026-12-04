---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Verify exception class hierarchy, BOM handling, and API parity (`parse_float`, `object_pairs_hook`) of the `json5` PyPI package.

# Verifying `json5` Package Properties — Insufficient Evidence

## Summary

The observations provided **do not contain any information about the `json5` PyPI package**. Every verification target in the prompt (exception hierarchy, BOM handling, `parse_float`/`object_pairs_hook` parity) depends on evidence of `json5` usage — but the searches show none. This codebase (`ftl-reasons`) uses the **standard library `json` module** throughout, not `json5`.

## Evidence-by-Target

### 1. Exception class hierarchy — ❌ Not verifiable from observations

The search `find_json5_exception_references` returned **15 matches, all for `json.JSONDecodeError`** (stdlib), not `json5.JSON5DecodeError`:

- `reasons/ask.py:125` — `except json.JSONDecodeError:`
- `reasons/llm.py:130` — `except (json.JSONDecodeError, ValueError):`
- `reasons/pg.py:1150` — `except json.JSONDecodeError:`
- `reasons/propose_update.py:176` — `except json.JSONDecodeError:`
- `reasons/repair.py:155, 212, 234, 319, 561` — `except json.JSONDecodeError` (and one with `TypeError`)
- `reasons/repair_premises.py:89` — `except json.JSONDecodeError:`
- `reasons/review.py:192` — `except json.JSONDecodeError:`
- `reasons/review_justifications.py:75` — `except json.JSONDecodeError:`
- `reasons/review_premises.py:94` — `except json.JSONDecodeError:`
- `reasons/verify.py:102` — `except (json.JSONDecodeError, TypeError):`
- `reasons/api.py:4460` — `except json.JSONDecodeError:`

None of these references `json5`. The hierarchy you were asked to verify (typically `JSON5DecodeError` inheriting from `ValueError` / `json.JSONDecodeError`) is **not exercised anywhere in this codebase**.

### 2. BOM handling — ❌ Not verifiable from observations

`find_bom_handling` (pattern `BOM|bom|utf-8-sig|utf_8_sig`) returned **0 matches**. There is no evidence of:

- Reading files with `encoding="utf-8-sig"` (the common way BOMs are tolerated)
- Any BOM detection/stripping logic
- `json5`'s internal BOM tolerance (which `json5` does implement, but which this repo does not rely on)

Notably, `tests/test_import_json.py` writes files with `Path(json_file).write_text(json.dumps(data))` and reads them back via `api.import_json(...)`. If `api.import_json` opened files with default UTF-8 (not `utf-8-sig`), a BOM-prefixed file would fail — and no test here covers that.

### 3. API parity (`parse_float`, `object_pairs_hook`) — ❌ Not verifiable from observations

`find_json5_api_options` (pattern `parse_float|object_pairs_hook`) returned **0 matches**. Neither option is passed to any parser anywhere in this repo.

### 4. Package dependency — ❌ `json5` is not a declared dependency

From `pyproject.toml`:

- `dependencies = []` (empty)
- Optional extras: `test`, `pg`, `test-pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`
- **`json5` appears in none of them.**

### 5. Imports in tests — stdlib only

`tests/test_import_json.py` line 3: `import json` — never `import json5`. All round-trip tests (`test_round_trip_premises`, `test_round_trip_justifications`, etc.) serialize with `json.dumps(...)` and read via `api.import_json`.

## What's Actually Established

- The repo standardizes on **`json.JSONDecodeError`** as its narrow parse-error contract across 15 call sites in `reasons/`.
- `llm.py:130`, `repair.py:319`, `repair.py:561`, and `verify.py:102` **widen to `(json.JSONDecodeError, ValueError)` / `(json.JSONDecodeError, TypeError)`** — suggesting these handlers are tolerant of non-`json` parsers too, but no caller actually supplies one.
- `json5` is **not installed, not imported, and not exercised**.

## What Is Missing to Answer the Original Question

To verify the `json5` package's properties you would need one of:

1. **The `json5` package source** (`json5/__init__.py`, `json5/parser.py`, `json5/lib.py`) — to inspect `JSON5DecodeError`'s MRO and the signature of `loads` for `parse_float`/`object_pairs_hook`.
2. **A code or test file that does `import json5`** and passes those options — e.g. `json5.loads(s, parse_float=Decimal, object_pairs_hook=dict)`.
3. **BOM-handling tests against `json5.loads`** — e.g. asserting `json5.loads("\ufeff{}")` succeeds while `json.loads("\ufeff{}")` raises.
4. **Exception catch tests** like `pytest.raises(json5.JSON5DecodeError)` and an `isinstance(e, ValueError)` assertion.

A quick `grep`-style suggestion for the next pass:
- `pattern: "import json5"` 
- `pattern: "json5\\.loads|json5\\.load"`
- `pattern: "JSON5DecodeError"`
- `pattern: "parse_float|object_pairs_hook"` in files that also contain `json5`

## Topics to Explore

- [repo] `json5` — Inspect the actual PyPI package source to confirm `JSON5DecodeError`'s MRO and whether `loads` accepts `parse_float`/`object_pairs_hook`; none of this is visible in the current repo.
- [function] `reasons/api.py:import_json` — The single ingestion path used by `tests/test_import_json.py`; check the `open(...)` encoding (UTF-8 vs `utf-8-sig`) to determine whether BOMs are tolerated today.
- [function] `reasons/repair.py:319` — One of the widened `except (json.JSONDecodeError, TypeError)` handlers; confirm whether it is a candidate for a pluggable parser (e.g. `json5`) that would change the exception hierarchy it needs to catch.
- [file] `pyproject.toml` — Confirms `dependencies = []` and that `json5` is absent; check whether an explicit extra would be needed before any parity work.
- [general] `parser-abstraction` — Whether the 15 `json.JSONDecodeError` sites should be wrapped behind a single `parse_json_text()` helper so future `json5` adoption (or BOM handling) is localized.

## Beliefs

- `json5-is-not-a-declared-dependency` — `pyproject.toml` lists `dependencies = []` and no extra includes `json5`.
- `json5-is-not-imported` — No file in the observed tree contains `import json5`; only stdlib `import json` appears (e.g. `tests/test_import_json.py:3`).
- `json-decode-error-is-the-only-parse-error-caught` — All 15 parse-error handlers in `reasons/` catch `json.JSONDecodeError`, not `json5.JSON5DecodeError`.
- `parse-float-and-object-pairs-hook-are-unused` — Neither `parse_float` nor `object_pairs_hook` appears anywhere in the codebase.
- `bom-handling-is-absent-from-observed-code` — Zero matches for `BOM`, `bom`, `utf-8-sig`, or `utf_8_sig`; JSON files are written with default UTF-8 via `Path.write_text(json.dumps(...))`.
