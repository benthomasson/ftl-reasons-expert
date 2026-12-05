---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Enumerate which names in `reasons_lib.api` are genuine API functions vs. inherited imports (`sqlite3`, `combinations`, `PROPOSALS_SCHEMA`, etc.).

## Explanation

`reasons_lib/api.py` is a compatibility/re-export shim, not an API implementation. The observed file content is effectively one line:

```python
from reasons.api import *  # noqa: F401,F403
```

Evidence from the observations:

- `reasons_lib/api.py` has zero top-level `def`, `async def`, `class`, or `__all__` matches (`api_top_level_definitions.total_count == 0`).
- Its only import is `from reasons.api import *` (`api_module_imports.from_imports`).
- `reasons_lib/__init__.py` is also a wildcard re-export from `reasons`, at line 1.

So:

- **Genuine API functions defined in `reasons_lib.api`: none.**
- Any API function visible as `reasons_lib.api.<name>` is re-exported from `reasons.api`.
- Any "inherited import" such as `sqlite3`, `combinations`, or `PROPOSALS_SCHEMA` would also come from `reasons.api` via Python's wildcard-import rules.

The key rule is:

- If `reasons.api` defines `__all__`, then `reasons_lib.api` receives exactly those names.
- If `reasons.api` does **not** define `__all__`, then `from reasons.api import *` imports every non-underscore name in `reasons.api`'s module namespace, including imported modules/functions/constants.
- Names starting with `_`, such as `_fts_search`, are excluded unless explicitly included in `__all__`.

From `tests/test_api.py`, the tests import `from reasons import api`, so they validate `reasons.api`, not `reasons_lib.api`. In the first 400 returned lines of that 2404-line file, the expected public API functions include:

- `init_db`
- `add_node`
- `retract_node`
- `assert_node`
- `propagate`
- `get_status`
- `show_node`
- `explain_node`
- `add_justification`
- `add_nogood`
- `get_belief_set`
- `get_log`
- `export_network`
- `list_nodes`
- `search`

The tests also directly import the private helper `_fts_search` from `reasons.api`. That name is unlikely to appear in `reasons_lib.api` unless `reasons.api.__all__` explicitly includes it, because wildcard imports skip underscore-prefixed names by default.

Regarding the named inherited imports:

- `PROPOSALS_SCHEMA` is defined at `reasons/storage.py:102`. If it appears in `reasons_lib.api`, it is inherited through `reasons.api`, not defined locally.
- `sqlite3` appears in `tests/test_api.py` as a local import inside a test, but the observations do not prove it is an attribute of `reasons_lib.api`.
- `combinations` does not appear in the provided observations at all.

Also, `api_usage_from_other_modules` shows zero observed imports of `reasons_lib.api` or `reasons_lib` API names, which is consistent with this being a compatibility shim. However, that does not tell us the actual exported names.

**Bottom line:** the observations are insufficient to enumerate every name in `reasons_lib.api`. You need `reasons/api.py`—especially its top-level imports, definitions, and `__all__`—or a runtime `dir(reasons_lib.api)`. What can be stated confidently is that `reasons_lib.api` defines no API symbols itself; it only wildcard-re-exports from `reasons.api`.

## Topics to Explore

- [file] `reasons/api.py` — Source of truth for real API functions and imported names re-exported by `reasons_lib.api`.
- [function] `reasons/api.py:_fts_search` — Private helper imported directly in tests; check whether it is excluded from wildcard re-export.
- [general] `reasons-lib-compatibility-shim` — Investigate why `reasons_lib/api.py` and `reasons_lib/__init__.py` both wildcard-import from `reasons`.
- [file] `reasons/storage.py` — Contains `PROPOSALS_SCHEMA` at line 102, an example of a constant that can leak through wildcard re-exports.
- [general] `star-import-export-surface` — Compare `dir(reasons_lib.api)` with `reasons.api.__all__` to enumerate public vs leaked names.

## Beliefs

- `reasons-lib-api-defines-no-symbols` — `reasons_lib/api.py` contains only a wildcard import from `reasons.api` and has zero top-level function, class, or `__all__` definitions.
- `reasons-lib-api-re-exports-reasons-api` — Public names in `reasons_lib.api` are determined entirely by `reasons.api` and Python's `from ... import *` semantics.
- `star-import-leaks-public-imports` — If `reasons.api` lacks `__all__`, every non-underscore name in its namespace, including imported modules and constants, is re-exported by `reasons_lib.api`.
- `underscore-names-excluded-by-star-import` — Private names such as `_fts_search` are not re-exported by `reasons_lib.api` unless explicitly listed in `reasons.api.__all__`.
- `proposals-schema-origin` — `PROPOSALS_SCHEMA` is defined at `reasons/storage.py:102`; any appearance in `reasons_lib.api` is inherited, not locally defined.
