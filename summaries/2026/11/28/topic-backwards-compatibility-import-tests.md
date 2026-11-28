---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Worth designing tests that import every `reasons_lib.*` shim and assert key symbols are identical to `reasons.*`.

## Explanation

The test idea is worthwhile, but it should be a **targeted compatibility test**, not a blanket “all names in `dir(reasons_lib)` must equal `dir(reasons)`” test.

### Why it is worth doing

- `reasons_lib/__init__.py:2` does only `from reasons import *`, and `reasons_lib/api.py:2` does only `from reasons.api import *`. These are pure re-export shims.
- The search for dynamic re-export mechanisms found no `__getattr__`, `sys.modules`, or `import_module` usage. That means the compatibility contract is exactly Python’s star-import behavior.
- `pyproject.toml` line 31 packages both `["reasons", "reasons_lib"]`, so `reasons_lib` is shipped as part of the distributed API.
- There are currently no tests matching `reasons_lib` in the suite. A rename, removed symbol, wrong shim target, or accidental duplicated class could regress silently.
- The correct assertion is usually **identity**, i.e. `reasons_lib.Node is reasons.Node`, not just equality. For classes, dataclasses, and exceptions, duplicate definitions can break `isinstance`, `except`, and dataclass identity checks.

A parameterized test over shim/source pairs would be cheap and useful:

```python
PAIRS = [
    ("reasons_lib", "reasons", ["Justification", "Node", "Nogood"]),
    ("reasons_lib.api", "reasons.api", [...]),
]

@pytest.mark.parametrize("shim_name, source_name, key_names", PAIRS)
def test_shim_reexports_same_objects(shim_name, source_name, key_names):
    shim = importlib.import_module(shim_name)
    source = importlib.import_module(source_name)

    for name in key_names:
        assert hasattr(shim, name), f"{shim_name}.{name} is missing"
        assert getattr(shim, name) is getattr(source, name)
```

Do **not** assert `reasons_lib.api is reasons.api`; those are different module objects. Assert that exported symbols are the same objects.

### Where the idea needs guardrails

- Comparing only against the live `reasons.*` module is not enough to prove backwards compatibility. If a symbol is removed from both `reasons` and `reasons_lib` in the same change, an equality test can still pass. Use an explicit key-symbol list or historical snapshot for each shim.
- `reasons/__init__.py` has no visible `__all__`, and line 3 imports `dataclass` and `field`. Therefore `from reasons import *` also exposes `dataclass` and `field`. A naive `dir()` comparison would enshrine that implementation leakage.
- The observations only show `reasons_lib/__init__.py` and `reasons_lib/api.py`. To test “every `reasons_lib.*` shim”, we still need the full shim inventory and the corresponding `reasons.*` modules.
- The observations do not show whether `reasons.api` or other source modules define `__all__`. Key-symbol lists cannot be completed reliably without that.

So: **yes, design the tests**, but make them parameterized, identity-based, and driven by an explicit compatibility inventory rather than an accidental `dir()` diff.

## Topics to Explore

- [file] `reasons/__init__.py` — Confirms the top-level public classes and shows the `dataclass`/`field` star-import leak on line 3.
- [general] `reasons-lib-shim-inventory` — Enumerate every `reasons_lib.*` module and map it to its corresponding `reasons.*` module.
- [general] `public-api-allowlist` — Decide the explicit key symbols per shim; this prevents equality tests from missing symbol removals.
- [file] `pyproject.toml` — Verify packaging and test configuration for both `reasons` and `reasons_lib`.
- [general] `python-star-import-semantics` — Understand how `__all__` versus non-underscore names affect what `from ... import *` re-exports.

## Beliefs

- `reasons-lib-shims-use-star-imports` — The observed `reasons_lib/__init__.py` and `reasons_lib/api.py` both re-export through `from reasons... import *`.
- `reasons-lib-tests-are-absent` — The search for `reasons_lib` in the test suite returned zero matches.
- `reasons-init-exposes-dataclass-and-field` — `reasons/__init__.py` imports `dataclass` and `field` on line 3 and shows no `__all__`, so star import includes them.
- `reasons-lib-is-a-distributed-compatibility-surface` — `pyproject.toml` line 31 packages both `reasons` and `reasons_lib`.
- `shim-reexports-rely-on-python-star-import-semantics` — No dynamic re-export mechanisms were found, so the shim contract is determined by actual star-import behavior.
