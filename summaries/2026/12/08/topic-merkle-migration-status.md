---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Determine whether `merkle` was removed, renamed, intentionally unsupported, or simply never shimmed.

## Conclusion

`merkle` was **never shimmed** — it was not removed, renamed, or intentionally unsupported. The module is alive and well in `reasons/merkle.py`; it just has no `reasons_lib/merkle.py` backwards-compatibility shim.

## Evidence

### 1. The module exists and is fully functional

`reasons/merkle.py` is 147 lines and defines:

- `compute_text_hash` (line 16)
- `_fresh_merkle_hash` / `compute_merkle_hash` (lines 17, 52)
- `_fresh_content_hash` / `compute_content_hash` (lines 41, 62)
- `verify_node`, `verify_justification`, `verify_all` (lines 71, 88, 108)
- `backfill_hashes` (line 127)

So the symbol `merkle` was not "removed."

### 2. It is actively imported from production code

- `reasons/network.py:130` — `from .merkle import compute_text_hash, compute_content_hash`
- `reasons/network.py:514` — `from .merkle import compute_content_hash`
- `reasons/network.py:516` — `from .merkle import compute_text_hash`
- `reasons/api.py:2903` — `from .merkle import verify_all`
- `reasons/api.py:2917` — `from .merkle import backfill_hashes as _backfill`

### 3. It is covered by tests

`tests/test_merkle.py` (246 lines) exercises the full public surface, including:

- `test_content_hash_incorporates_antecedents` (line 31)
- `test_merkle_transitive` (line 61)
- `test_verify_chain_mutation` (line 121)
- `test_backfill_hashes` (line 140)
- `test_export_import_preserves_hashes` (line 173)

`CLAUDE.md:33` and `CLAUDE.md:48` also document `merkle.py` and `test_merkle.py` as first-class files.

### Why `find_merkle_definition` returned nothing

The empty `find_merkle_definition` result for `symbol: "merkle"` is a **red herring**. That lookup searched for a symbol *literally named* `merkle` (a function, class, variable, etc.). No such symbol exists — the module exposes functions like `compute_merkle_hash`, `compute_content_hash`, etc. Module existence is proven by `reasons/merkle.py` itself and by the `from .merkle import ...` statements above.

### The actual gap: `reasons_lib/` never got a `merkle.py` shim

`reasons_lib/__init__.py` is a backwards-compatibility shim (`from reasons import *`), and the `grep_shim_references` output lists **30** sibling shim files:

```
reasons_lib/api.py
reasons_lib/ask.py
reasons_lib/build_wiki.py
...
reasons_lib/network.py
reasons_lib/pg.py
...
reasons_lib/review_justifications.py
```

`reasons_lib/merkle.py` is **not in that list**, and `find_merkle_definition` did not surface any file under `reasons_lib/` for it either. `pyproject.toml` packages `reasons_lib` (`packages = ["reasons", "reasons_lib"]`), so any shim placed there would be shipped — there simply isn't one.

## Why it likely was never shimmed

The observations don't include git history for `reasons_lib/`, so we can't prove intent. But two plausible explanations fit:

1. **`merkle` may be a newer module** added after the `reasons_lib`-as-a-bundle shim set was created in one sweep. The list of shims reads like a snapshot of the package at a particular commit.
2. **`merkle` may be treated as an internal implementation detail** (its API is hooked up via `reasons/api.py`'s `check_integrity` / `backfill_hashes`, not intended for direct consumption under the old `reasons_lib.*` path).

Either way, it is **not** a case of "removed," "renamed," or "unsupported" — the code is live. The correct answer to "what happened to `merkle`?" is that the `reasons_lib` shim author never created a sibling for it.

## Topics to Explore

- [file] `reasons_lib/network.py` — Reference shim you'd copy to create `reasons_lib/merkle.py` in the same pattern (a single `from reasons.merkle import *` line)
- [diff] `reasons_lib/` git history — Check whether shims were generated in a single sweep and `merkle.py` was added to `reasons/` afterwards, which would explain the omission
- [function] `reasons/merkle.py:compute_merkle_hash` — The canonical public-ish entry point a shim would need to re-export, and the one referenced by the transitive test
- [file] `reasons/api.py` — Confirms that public integrity features (`check_integrity`, `backfill_hashes`) are already exposed via `reasons.api`, so a `reasons_lib.merkle` shim may be redundant for users
- [general] `reasons-lib-shim-policy` — Whether `reasons_lib` is a curated subset (public API only) or a mechanical 1:1 mirror; this determines whether the missing `merkle.py` is a bug or by design

## Beliefs

- `merkle-module-exists` — `reasons/merkle.py` is 147 lines and defines `compute_text_hash`, `compute_merkle_hash`, `compute_content_hash`, `verify_node`, `verify_justification`, `verify_all`, and `backfill_hashes`.
- `reasons-api-imports-merkle` — `reasons/api.py:2903` imports `verify_all` from `.merkle`, and `reasons/api.py:2917` imports `backfill_hashes as _backfill` from `.merkle`.
- `reasons-network-imports-merkle` — `reasons/network.py` imports `compute_text_hash` and `compute_content_hash` from `.merkle` at lines 130, 514, and 516.
- `reasons-lib-has-no-merkle-shim` — `reasons_lib/` contains shim files for ~30 modules but has no `reasons_lib/merkle.py` shim.
- `merkle-is-tested` — `tests/test_merkle.py` covers text/content hash creation, transitive chain-mutation detection, backfill, and export/import hash preservation.
