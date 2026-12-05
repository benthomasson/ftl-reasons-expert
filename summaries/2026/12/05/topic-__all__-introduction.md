---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Adding `__all__` to `reasons/api.py` and `reasons/__init__.py` would make "public" explicit rather than "non-underscore in `dir()`", which the new tests currently rely on

# Adding `__all__` to make "public" explicit

## What "public" means today

Neither file declares `__all__`. The `find_existing_all_exports` search across the repo returns **0 matches**, so the entire package currently relies on the implicit convention: *"anything in the module's namespace whose name doesn't start with `_` is public."*

That convention is imprecise because `dir(module)` reflects the module's `__dict__`, which includes:

- **Imports** that are only used internally.
- **Re-exports** coincidentally pulled in via `from .x import Y`.
- **Constants** like `DEFAULT_DB`.
- **Module-level singletons** like `logger = logging.getLogger(__name__)` at `reasons/api.py:28`.
- **Cache structures** — `_network_cache` at `reasons/api.py:32` happens to start with `_`, so it's filtered out, but that's incidental, not declared.

Concretely, from the observations:

- **`reasons/api.py` (first 200 lines)** imports `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path` (lines ~8–19) and re-imports `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage` (lines ~21–25). All of these appear in `dir(api)` today alongside the real API functions (`init_db`, `clear_network_cache`, etc.). A naive "non-underscore" filter therefore surfaces `sqlite3`, `Path`, and `Justification` as if they were API surface — they aren't.
- **`reasons/__init__.py`** (59 lines, fully visible) imports `dataclass` and `field` from `dataclasses` (line ~3) and defines three dataclasses: `Justification` (~line 6), `Node` (~line 18), `Nogood` (~line 42). `dir(reasons)` will list `dataclass` and `field` too — they are implementation helpers, not part of the intended public surface.
- **Helpers in `reasons/api.py`** (`_is_visible` ~35, `_get_node_tags` ~45, `_filter_by_tags` ~64, `_resolve_namespace` ~89, `_with_network` ~98, `_pg_dispatch` ~160) correctly start with `_`, so the naming convention already excludes them — but only for helpers that happen to be named that way; a future non-underscore helper would silently leak into the "public" set.

The implicit convention is thus a **guardrail that leaks imports and needs the author to remember a convention** rather than a **contract the module declares**.

## What `__all__` actually changes (and what it does not)

This is the subtle part. Adding `__all__ = [...]` to each module:

1. **Declares intent** — readers and tools can see the intended public surface in one place.
2. **Controls wildcard imports** — `from reasons.api import *` stops pulling `json`, `copy`, `Storage`, `logger`, etc.
3. **Unblocks "unused import" linters** in `reasons/__init__.py` — a re-export like `Justification` is flagged as unused by pylint/mypy unless it appears in `__all__`. Listing it explicitly is the canonical fix for re-exports.
4. **Guides static analysis / IDEs** — the surface shown in autocomplete is narrowed to the declared names.

**Crucially, `__all__` does *not* remove names from `dir()`.** `dir(api)` still returns `copy`, `sqlite3`, `Justification`, `logger`, and `DEFAULT_DB` — anything bound in `api.__dict__`. So if the new tests literally call `dir(api)` and filter on `not name.startswith("_")`, then **adding `__all__` alone will not change their result** (except that `"__all__"` itself is now a member named with a leading underscore, so it is filtered out). To realize the stated benefit, the tests must switch to reading `api.__all__` (and `reasons.__all__`) directly — that's the "explicit" surface, not the `dir()`-derived one.

This also makes the design decision obvious: the current tests and the code change are coupled. The change is only meaningful together with the test update.

## Proposed shape

For `reasons/__init__.py` (59 lines, fully visible), the surface is unambiguous:
```python
__all__ = ["Justification", "Node", "Nogood"]
```
This also tells linters that `dataclass` and `field` are imported *for use inside the module*, not re-exported — and, importantly, signals that callers should import `Node`, `Justification`, `Nogood` from `reasons`, not from `reasons.api`.

For `reasons/api.py`, the difficulty is scale: it's **6 318 lines**, of which the observations show only the first 200. The tests import `from reasons import api` and call at least `init_db`, `add_node`, `retract_node`, `assert_node`, `propagate`, `get_status`, `show_node`, `explain_node`, `add_nogood`, `add_justification`, and `clear_network_cache`. `__all__` should be the curated subset of those public functions that the project intends callers to use — **not** every non-underscore function, and **not** the re-exports (`Justification`, `Storage`, `Network`, `pubsub`). If `Justification` re-export is a deliberate convenience (that's why `reasons/api.py` imports it at line ~21), list it; if callers should import it from `reasons` instead, leave it out of `__all__`.

## Gap in the observations

The `find_dir_usage_in_tests`, `find_private_filtering_in_tests`, and `find_public_references_in_tests` searches **all return 0 matches**, and `find_existing_all_exports` is empty. That means:

- The "new tests that rely on `dir()`" **are not present in the observation set**. They may live in a file other than `tests/test_api.py`, may be uncommitted, or may use an idiom the searches didn't cover (e.g., `vars(api).keys()`, `inspect.getmembers`, a helper wrapping `dir`).
- Without seeing those tests, we cannot confirm which name they expect in `__all__`, nor verify the specific behavior change they are asserting.

To fully validate the change, inspect the test file that actually performs the enumeration and confirm it reads `module.__all__` rather than `dir(module)`.

## Topics to Explore

- [file] `tests/test_api.py` — Search results for `dir(`, `startswith("_")`, and `public` are empty; find the file (or commit) that actually enumerates module names so the new tests can be reviewed.
- [general] `python-all-semantics` — Confirm the exact interaction between `__all__`, `dir()`, `from module import *`, and re-export lint rules (pylint `unused-import` in `__init__.py`).
- [function] `reasons/api.py:init_db` — The representative public function whose lifecycle/return-dict contract should be reflected in `__all__` and in tests.
- [function] `reasons/api.py:_with_network` — The private context manager used by every public API function; serves as the example of what `__all__` should exclude.
- [file] `reasons/__init__.py` — Confirm `dataclass` and `field` are only implementation imports (not re-exports) before finalizing `__all__ = ["Justification", "Node", "Nogood"]`.

## Beliefs

- `all-requires-test-update` — Adding `__all__` to `reasons/api.py` does not change the result of `dir(api)`, so the new tests must read `api.__all__` directly to see a behavior change.
- `api-dir-includes-imports-today` — `dir(reasons.api)` today exposes internal imports (`copy`, `json`, `sqlite3`, `Path`, `logger`) and re-exports (`Justification`, `pubsub`, `Storage`) in addition to real API functions.
- `reasons-init-defines-three-dataclasses` — `reasons/__init__.py` defines exactly three dataclasses — `Justification` (~line 6), `Node` (~line 18), `Nogood` (~line 42) — that constitute its intended public surface.
- `api-private-helpers-underscore-prefixed` — All helpers shown in `reasons/api.py` (`_is_visible`, `_get_node_tags`, `_filter_by_tags`, `_resolve_namespace`, `_with_network`, `_pg_dispatch`) begin with `_`, so they are excluded by a `not startswith("_")` filter but would also need to be omitted from `__all__`.
- `api-is-too-large-to-enumerate-from-observations` — `reasons/api.py` is 6 318 lines with only the first 200 shown, so the exact public function list for `__all__` cannot be derived from the observations alone; the test file and the untruncated module are required.
