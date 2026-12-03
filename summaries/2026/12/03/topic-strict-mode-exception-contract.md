---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Decide whether to introduce `VerificationError` / `BackfillError` or reuse `ValueError`.

## Recommendation

Do **not** introduce `VerificationError` or `BackfillError` yet. Prefer the existing built-in exception/return-value conventions, and use `ValueError` only for new invalid-argument validation where raising is appropriate.

### Why

- **There is no existing custom exception taxonomy.** The observed search for `VerificationError|BackfillError` found **0 matches**, and the only `class ...Error` hit is `tests/test_cli.py:1272 class TestErrorCases`, which is a test class, not a library exception. Adding domain-specific exceptions now would be a new convention, not an extension of an existing one.
- **There is no observed `raise ValueError` convention in the library.** The exact search for `raise ValueError` found **0 matches**. So “reuse `ValueError`” really means “use Python’s standard built-in for invalid values if a new validation path needs to raise,” not “follow an existing in-repo `ValueError` pattern.”
- **Existing verification behavior is mostly non-raising or uses built-in exceptions.** In `tests/test_verify.py`:
  - `test_malformed` and `test_empty` expect `parse_verify_response(...)` to return `{}`.
  - `test_missing_file` and `test_empty_source` expect `read_source(...)` to return `None`.
  - `test_missing_node_raises` expects `api.verify_belief("nonexistent", ...)` to raise `KeyError`.
  
  A `VerificationError` would have to replace or wrap several different existing semantics, which is likely a breaking change without clear benefit.
- **Backfill is an operation, not a stable error domain.** `reasons/api.py:2820` defines `backfill_hashes`, and `reasons/api.py:2822-2824` delegates directly to `reasons.merkle.backfill_hashes` at `reasons/merkle.py:130`. Backfill failures are likely DB, file, or input errors, so `BackfillError` would overlap with `sqlite3.Error`, `FileNotFoundError`, `KeyError`, etc.
- **CLI backfill handling is command-oriented, not exception-oriented.** `reasons/cli.py:1200` defines `cmd_backfill_hashes`, `reasons/cli.py:1201` calls `_require_sqlite`, and `reasons/cli.py:1202` calls `api.backfill_hashes`. Tests such as `tests/test_cli.py:746 TestBackfillHashes` and `tests/test_merkle.py:142 test_backfill_hashes` exercise the return-value path, not a custom exception path.
- **Derivation already uses structured “skipped” results instead of exceptions.** `tests/test_derive.py` exercises `validate_proposals(...)`, which returns `(valid, skipped)` and records reasons like `"nonexistent"`, `"at least 2 antecedents"`, and `"already exists"`. A new `VerificationError`/`BackfillError` pair would be inconsistent with this existing style.

### Practical rule

Use built-ins:

- `ValueError` for invalid caller-provided argument values.
- `KeyError` for missing nodes where that contract already exists, e.g. `verify_belief("nonexistent", ...)` per `tests/test_verify.py`.
- Existing return contracts for non-fatal per-item failures: `parse_verify_response` returns `{}`, `read_source` returns `None`, and proposal validation returns `(valid, skipped)`.
- Let DB/IO errors propagate or map them at the CLI boundary.

If a future public API genuinely needs machine-distinguishable verification failures, introduce **one** base exception hierarchy later, after auditing every raise site. Do not start with two workflow-specific exception classes.

### What is still missing

The observations do not include the bodies of `reasons/api.py:verify_belief`, `reasons/api.py:backfill_hashes`, or `reasons/merkle.py:130 backfill_hashes`. A full `grep` for `raise ` and `except ` across `reasons/` is also missing. Those are needed before changing any existing exception contract.

## Topics to Explore

- [file] `reasons/api.py` — Contains `verify_belief` and `backfill_hashes`; inspect their actual raise/catch paths and public return contracts around lines 2820+.
- [function] `reasons/merkle.py:backfill_hashes` — The core backfill implementation; determine whether failures are fatal or per-node/recoverable.
- [function] `reasons/verify.py:parse_verify_response` — Current parser returns `{}` for malformed input; decide whether that non-raising behavior should remain.
- [file] `reasons/cli.py` — CLI handlers for `verify` and `backfill-hashes`; they determine user-facing error mapping and exit codes.
- [general] `exception-taxonomy` — Search all `raise`/`except` statements in `reasons/` to confirm whether any domain exception hierarchy already exists.

## Beliefs

- `no-verification-or-backfill-error-classes-exist` — The observed codebase has zero matches for `VerificationError` or `BackfillError`.
- `backfill-hashes-is-delegated-through-api-to-merkle` — `reasons/api.py:2820` exposes `backfill_hashes`, and `reasons/api.py:2822-2824` imports and calls `reasons.merkle.backfill_hashes`.
- `verify-missing-node-raises-keyerror` — `tests/test_verify.py` expects `api.verify_belief("nonexistent", ...)` to raise `KeyError`, not `ValueError` or a custom verification exception.
- `verification-parsing-and-source-reading-are-non-raising` — Tests expect `parse_verify_response` to return `{}` for malformed/empty responses and `read_source` to return `None` for missing/empty sources.
- `derivation-validation-returns-skipped-rather-than-raising` — `validate_proposals(...)` returns `(valid, skipped)` and records skip reasons such as missing antecedents and existing IDs.
