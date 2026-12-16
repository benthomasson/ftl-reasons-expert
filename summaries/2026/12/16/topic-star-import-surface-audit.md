---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: A wholesale `dir(reasons.api)` diff before/after adding `__all__`, to prove no previously exported public name disappears.

## What the diff can and cannot prove

Adding `__all__` does **not** remove names from a module’s namespace. It only changes what `from reasons.api import *` exports. So a wholesale `dir(reasons.api)` diff should show essentially:

```diff
--- before
+++ after
@@
+  "__all__",
```

If any other previously existing name disappears from `dir(reasons.api)`, that is an accidental rename/move/deletion, not a side effect of adding `__all__`.

However, `dir()` diff alone is **not enough** to prove star-import compatibility. Before `__all__`, Python exports every non-underscore name from `reasons.api`. After `__all__`, Python exports exactly the names in `__all__`. So the proof needs two checks:

1. **Wholesale namespace check:** `set(dir(before_api)) <= set(dir(after_api))`
2. **Star-export check:** `{n for n in dir(before_api) if not n.startswith("_")} <= set(after_api.__all__)`

The second check is the real “no previously exported public name disappears” proof.

## Current state from the observations

- `reasons/api.py` has **6702 lines**, but only the first 600 lines were returned. The full public export surface cannot be enumerated from the observations.
- `find_existing_all_declarations` found **zero** `__all__` declarations in the repo. So this is a fresh `__all__`.
- `reasons_lib/api.py:2` does:
  ```python
  from reasons.api import *  # noqa: F401,F403
  ```
  That backwards-compatibility shim makes the old implicit star-export surface especially relevant.
- In the observed portion of `reasons/api.py`, public names already include `DEFAULT_DB`, `SOURCE_TYPES`, `logger`, `clear_network_cache`, `init_db`, `ensure_namespace`, `list_namespaces`, `add_node`, `add_justification`, `retract_node`, `what_if_retract`, and `what_if_assert` starts appearing.
- Because there is no `__all__`, the current star-import surface also includes imported names such as `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, and `Storage`. If “preserve every previously exported public name” is literal, those must either be included in `__all__` or explicitly accepted as removals.
- Private direct imports are used elsewhere and are unaffected by `__all__`:
  - `reasons/pg.py:943` imports `_STOP_WORDS`
  - `reasons/pg.py:1324` imports `_TOPIC_STOP_WORDS`
  - `tests/test_dependents_integrity.py:347,364` import `_rewrite_dependents`
  - `tests/test_merkle.py:109,151,202` import `_with_network`
  - `tests/test_network_cache.py:6,202` and `tests/test_pg_dispatch.py:9` import API symbols directly
- Tests also patch attributes such as `reasons.api.export_network` and `reasons.api.add_justification` (`tests/test_pg_dispatch.py:168-211`, `tests/test_repair.py:211`, etc.). A `dir()` subset check would catch accidental removal of those attributes.

## Recommended proof harness

Capture the before and after in **separate Python processes**, ideally from a clean checkout of the parent commit and the branch with `__all__`.

```python
# dump_api_dir.py
import json
import reasons.api as api

print(json.dumps(sorted(dir(api)), indent=2))
```

Run before:

```bash
git checkout <base-commit>
python dump_api_dir.py > /tmp/reasons-api-dir-before.json
```

Apply/add `__all__`, then run after:

```bash
git checkout <branch-with-all>
python dump_api_dir.py > /tmp/reasons-api-dir-after.json
diff -u /tmp/reasons-api-dir-before.json /tmp/reasons-api-dir-after.json
```

Then assert the important properties:

```python
import json
import reasons.api as api

before = set(json.load(open("/tmp/reasons-api-dir-before.json")))
after = set(dir(api))

removed = sorted(before - after)
assert not removed, f"Module attributes disappeared: {removed}"

# If only __all__ was added, this should be exactly {"__all__"}.
added = sorted(after - before)
assert added == ["__all__"], f"Unexpected new module attributes: {added}"

# Old implicit star-import surface: all non-underscore names.
old_star = {name for name in before if not name.startswith("_")}
new_star = set(api.__all__)

missing = sorted(old_star - new_star)
assert not missing, f"Previously star-exported public names missing from __all__: {missing}"
```

If the intent is to intentionally narrow the public API, the `missing` assertion will fail, which is good: it forces the change to be explicit and documented.

## What is missing from the observations

To produce the actual wholesale diff, we still need:

- the rest of `reasons/api.py` after line 600,
- the exact before/after `dir(reasons.api)` snapshots,
- the proposed `__all__` contents.

Without those, the observations are enough to prescribe the proof method and identify known compatibility risks, but not enough to claim the diff already passes.

## Topics to Explore

- [file] `reasons/api.py` — Full 6702-line module needed to enumerate every current public function, constant, imported name, and logger before generating `__all__`.
- [function] `reasons/api.py:_with_network` — Core load/save/cache lifecycle used by many public API functions; tests import it directly at `tests/test_merkle.py:109,151,202`.
- [file] `reasons_lib/api.py` — Star-import compatibility shim at line 2; this is where changed `__all__` semantics will surface for legacy callers.
- [diff] `api-dir-before-after` — Actual JSON `dir(reasons.api)` snapshots and unified diff; should show `__all__` as the only addition if nothing else changed.
- [general] `star-import-compatibility` — Compare old non-underscore names against new `__all__`; this is the real export-contract proof.

## Beliefs

- `reasons-api-has-no-all` — `reasons/api.py` currently has no `__all__`, based on zero `__all__` matches in the repo.
- `dir-includes-full-module-namespace` — `dir(reasons.api)` includes imported modules/classes, constants, public functions, private helpers, and dunder attributes, not only star-exported names.
- `all-controls-star-import` — Adding `__all__` changes `from reasons.api import *` in `reasons_lib/api.py:2` from exporting all non-underscore names to exporting only names listed in `__all__`.
- `pg-requires-private-stop-word-symbols` — `reasons/pg.py:943` and `:1324` directly import `_STOP_WORDS` and `_TOPIC_STOP_WORDS`, which `__all__` does not affect.
- `dir-diff-proves-no-attribute-removal` — A before/after `dir()` subset check proves no module attribute was removed, but a separate old-public ⊆ `__all__` check is required to prove star-import compatibility.
