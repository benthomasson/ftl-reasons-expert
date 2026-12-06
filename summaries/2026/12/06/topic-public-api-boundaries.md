---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Establish which names are supported API versus incidental imports.

## Supported API vs incidental imports

The codebase does **not** define an explicit export contract: the observations show `explicit_exports` searching for `__all__` returned `matches: []`, `total_count: 0`. So the supported surface has to be inferred from module intent, tests, package root exports, and internal usage.

### 1. Supported API: functional `reasons.api` callables

`reasons/api.py` opens with a module docstring describing a “Functional Python API for the Reason Maintenance System” for CLI, LangGraph tools, and scripts. It says each function opens the DB, operates, saves, closes, and returns JSON-serializable dicts. That is the clearest statement of intended public API.

Observed supported functional names include:

| Name | Evidence |
|---|---|
| `init_db` | `tests/test_api.py` `TestInitDb` |
| `add_node` | `tests/test_api.py` `TestAddNode` |
| `retract_node` | `tests/test_api.py` `TestRetractNode`; also imported at `tests/test_network_cache.py:202` |
| `assert_node` | `tests/test_api.py` `TestAssertNode` |
| `propagate` | `tests/test_api.py` `TestPropagate` |
| `get_status` | `tests/test_api.py` `TestGetStatus` |
| `show_node` | `tests/test_api.py` `TestShowNode` |
| `explain_node` | `tests/test_api.py` `TestExplainNode` |
| `add_nogood` | `tests/test_api.py` `TestAddNogood` |
| `get_belief_set` | `tests/test_api.py` `TestGetBeliefSet` |
| `add_justification` | patched as `reasons.api.add_justification` in `tests/test_repair.py`, `tests/test_research.py` |
| `set_metadata` | patched as `reasons.api.set_metadata` in `tests/test_research.py` |
| `supersede_with_text` | patched as `reasons.api.supersede_with_text` in `tests/test_research.py` |
| `export_network` | patched as `reasons.api.export_network` in `tests/test_pg_dispatch.py` |

These are module-level, non-underscore callables exercised by tests or integration patches. They are the strongest supported-API candidates in the observations.

### 2. Supported package-root data model

`reasons/__init__.py` defines and exports the core data model directly:

- `Justification`
- `Node`
- `Nogood`

Those are dataclasses in the package initializer, so `from reasons import Justification` / `Node` / `Nogood` is supported package-root API. Note that `reasons/api.py` also does `from . import Justification`, so `reasons.api.Justification` exists, but its supported status as `reasons.api.Justification` specifically is less clear than `reasons.Justification`.

### 3. Incidental imports leaked into module namespace

At the top of `reasons/api.py`, there are many ordinary imports:

`copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`, `logger`.

These are implementation imports, not supported API. However, because `reasons/api.py` has no `__all__`, they are technically accessible as `reasons.api.copy`, `reasons.api.Storage`, etc.

This leaks further through the backwards-compatibility shim:

```python
# reasons_lib/api.py
"""Backwards-compatibility shim — use ``from reasons.api`` instead."""
from reasons.api import *  # noqa: F401,F403
```

Because star import without `__all__` imports every non-underscore name, `reasons_lib.api` also exposes incidental names like `Storage`, `Network`, `sqlite3`, `Path`, etc. That does **not** mean they are supported API. It means the shim over-exports.

### 4. Private/underscore names are not supported API

Names beginning with `_` in `reasons/api.py` are private implementation details, even when other internal modules or tests import them:

- `_STOP_WORDS` imported by `reasons/pg.py:943`
- `_TOPIC_STOP_WORDS` imported by `reasons/pg.py:1324`
- `_rewrite_dependents` imported by `tests/test_dependents_integrity.py:347` and `:364`
- `_with_network` imported by `tests/test_merkle.py:109`, `:151`, `:202`

Those imports indicate internal coupling and white-box testing, not public API commitment. `_with_network`, `_pg_dispatch`, `_is_visible`, `_get_node_tags`, `_filter_by_tags`, and `_resolve_namespace` are private helpers.

### 5. Ambiguous public-looking names

Some non-underscore names are public-looking but not clearly part of the supported functional API:

- `DEFAULT_DB`: used as a default parameter value in `init_db`; accessible as `reasons.api.DEFAULT_DB`.
- `clear_network_cache`: defined in `reasons/api.py` within the first 200 lines and takes a `db_path` argument, but it returns `None`, while the module docstring says all API functions return JSON-serializable dicts. That mismatch suggests it is a utility, not part of the functional dict-returning API contract unless documented elsewhere.

So the safe rule is: **supported API = documented functional callables and package-root dataclasses; incidental = imported modules/classes/constants and underscore-prefixed helpers, even if technically reachable.**

### 6. Evidence gap

The observations are not sufficient to enumerate the complete supported API. We only see:

- the first 200 lines of a 6,414-line `reasons/api.py`
- the first 200 lines of a 2,441-line `tests/test_api.py`
- no API documentation matches (`api_documentation` total_count `0`)
- no `__all__`

Therefore the exact full supported list cannot be established from these observations alone. The full `reasons/api.py` and remaining `tests/test_api.py` are needed.

## Topics to Explore

- [file] `reasons/api.py` — Enumerate all non-underscore callables and their docstrings to establish the real public surface.
- [file] `tests/test_api.py` — Read the remaining 2,241 lines to identify additional API-contract tests beyond the first 200 lines.
- [general] `explicit-api-contract` — Decide whether to add `__all__` and documentation so `reasons.api` and `reasons_lib.api` do not leak incidental imports.
- [function] `reasons/api.py:clear_network_cache` — Determine whether cache clearing is intended public API despite returning `None`.
- [file] `reasons/cli.py` — See which `reasons.api` functions the CLI actually depends on as a consumer of the functional API.

## Beliefs

- `no-explicit-all` — Neither `reasons/api.py` nor `reasons/__init__.py` defines `__all__`; the explicit-export search found zero matches.
- `reasons-lib-api-star-import-leaks-non-underscore-names` — `reasons_lib/api.py:2` star-imports `reasons.api`, so every non-underscore name in `reasons.api` becomes available from `reasons_lib.api`.
- `private-api-helpers-are-imported-internally` — `reasons/pg.py` imports `_STOP_WORDS` and `_TOPIC_STOP_WORDS` from `reasons.api`, and tests import `_with_network` and `_rewrite_dependents`.
- `package-root-exports-dataclasses` — `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood` as dataclasses, making them package-root API.
- `tests-test-api-functions-as-module-level-callables` — `tests/test_api.py` imports `from reasons import api` and calls `api.init_db`, `api.add_node`, `api.retract_node`, and other functions as module-level API.
