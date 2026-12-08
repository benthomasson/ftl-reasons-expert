---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Compare every module under `reasons/` against available `reasons_lib/` shim files to identify missing paths like `merkle`.

## Comparison result

`reasons/` has **36 files**, while `reasons_lib/` has **33 files**. Every `reasons_lib/` file has a same-named `reasons/` counterpart, so there are no orphan shims. The difference is exactly **three missing shim files**:

| Module | `reasons/` | `reasons_lib/` | Status |
|---|---:|---:|---|
| `__init__.py` | yes | yes | present |
| `api.py` | yes | yes | present |
| `ask.py` | yes | yes | present |
| `build_wiki.py` | yes | yes | present |
| `check_quotes.py` | yes | **no** | **missing shim** |
| `check_stale.py` | yes | yes | present |
| `cli.py` | yes | yes | present |
| `cluster.py` | yes | yes | present |
| `compact.py` | yes | yes | present |
| `contradictions.py` | yes | yes | present |
| `derive.py` | yes | yes | present |
| `embeddings.py` | yes | **no** | **missing shim** |
| `export_card.py` | yes | yes | present |
| `export_markdown.py` | yes | yes | present |
| `hf.py` | yes | yes | present |
| `import_agent.py` | yes | yes | present |
| `import_beliefs.py` | yes | yes | present |
| `llm.py` | yes | yes | present |
| `mcp_client.py` | yes | yes | present |
| `mcp_server.py` | yes | yes | present |
| `merkle.py` | yes | **no** | **missing shim** |
| `metadata.py` | yes | yes | present |
| `mind_service.py` | yes | yes | present |
| `network.py` | yes | yes | present |
| `pg.py` | yes | yes | present |
| `propose_update.py` | yes | yes | present |
| `pubsub.py` | yes | yes | present |
| `repair.py` | yes | yes | present |
| `repair_premises.py` | yes | yes | present |
| `report_belief.py` | yes | yes | present |
| `report_gated.py` | yes | yes | present |
| `review.py` | yes | yes | present |
| `review_justifications.py` | yes | yes | present |
| `review_premises.py` | yes | yes | present |
| `storage.py` | yes | yes | present |
| `verify.py` | yes | yes | present |

So the missing legacy import paths are:

- `reasons_lib.check_quotes`
- `reasons_lib.embeddings`
- `reasons_lib.merkle`

## Why this matters

The observed shims are simple re-export files. For example, `reasons_lib/__init__.py` does:

```python
from reasons import *  # noqa: F401,F403
```

and `reasons_lib/api.py` does:

```python
from reasons.api import *  # noqa: F401,F403
```

That means a legacy import such as `from reasons_lib.merkle import compute_merkle_hash` cannot work because there is no `reasons_lib/merkle.py` file, even though `reasons/merkle.py` exists and defines `compute_merkle_hash` at line 52. Similarly, `reasons/check_quotes.py` defines `check_quotes` at line 292, and `reasons/api.py` imports it at line 2850, but `reasons_lib/check_quotes.py` is absent. `reasons/embeddings.py` exists but has no shim either.

The codebase does not reference `reasons_lib` internally: `grep_reasons_lib_references` returned `total_count: 0`. So these shims are for external/backwards-compatible imports, and missing shims can easily go unnoticed by internal tests.

A likely fix is to add three files following the same pattern:

```python
# reasons_lib/merkle.py
"""Backwards-compatibility shim — use ``from reasons.merkle import ...`` instead."""
from reasons.merkle import *  # noqa: F401,F403
```

and equivalent files for `check_quotes.py` and `embeddings.py`.

One caveat: the observations show file lists and only the contents of `reasons_lib/__init__.py` and `reasons_lib/api.py`. To verify exact public-symbol parity, you would need to inspect the other shim files or compare `__all__`/public names, because star-import shims may not re-export private names such as `_fresh_merkle_hash`.

## Topics to Explore

- [file] `reasons_lib/api.py` — Shows the minimal 3-line shim pattern that the missing `merkle`, `check_quotes`, and `embeddings` shims should mirror
- [file] `reasons/merkle.py` — Contains the merkle hash implementation that `reasons_lib.merkle` would need to re-export
- [file] `reasons/check_quotes.py` — Defines `check_quotes` at line 292, whose legacy shim is currently absent
- [file] `reasons/embeddings.py` — Exists under `reasons/` but has no matching `reasons_lib/embeddings.py`
- [general] `legacy-import-smoke-tests` — Add tests that import every `reasons_lib.*` path, since no internal code references `reasons_lib`

## Beliefs

- `reasons-has-36-entries` — The `reasons/` directory contains 36 files, including `__init__.py`.
- `reasons-lib-has-33-entries` — The `reasons_lib/` directory contains 33 files, including `__init__.py`.
- `reasons-lib-missing-merkle-shim` — `reasons_lib/merkle.py` is absent while `reasons/merkle.py` exists.
- `reasons-lib-missing-check-quotes-and-embeddings-shims` — `reasons_lib/check_quotes.py` and `reasons_lib/embeddings.py` are absent while their `reasons/` counterparts exist.
- `reasons-lib-shims-use-star-import` — The observed `reasons_lib/__init__.py` and `reasons_lib/api.py` re-export using `from reasons... import *`.
