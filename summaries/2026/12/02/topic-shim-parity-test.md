---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Whether a test asserting `public(reasons_lib.X) >= public(reasons.X)` for every shim would be a cheap, no-CLI way to guard the 283 `reasons_lib` references.

## Short answer

No — not as stated. A test asserting `public(reasons_lib.X) >= public(reasons.X)` for every shim is cheap and no-CLI, but it is only a **shim-export completeness smoke test**. It does **not** guard the 283 `reasons_lib` references themselves, and in the current code it is almost tautological because the shims are literal star-imports:

- `reasons_lib/__init__.py:2` — `from reasons import *`
- `reasons_lib/api.py:2` — `from reasons.api import *`

With no observed `__all__` anywhere (`find_public_export_lists` returned 0 matches), Python’s star-import semantics already make `reasons_lib.X` re-export every non-underscore name from `reasons.X`. So the proposed assertion would mostly verify that Python’s `from ... import *` still works.

## What the proposed test would catch

It would catch some shim drift, for example:

- A shim changes from `from reasons.X import *` to explicit imports and misses a public symbol.
- A shim accidentally imports from the wrong module.
- `__all__` is added to `reasons.X` and the shim no longer re-exports the expected names.
- A shim module fails to import at all.

That is useful as a cheap guard, but it is not a guard for the 283 call sites.

## Why it does not guard the 283 references

The test compares exported names between paired modules. It does not inspect or resolve the 283 `reasons_lib` references. In particular, it would not catch:

1. **Removed or renamed names**
   If `foo` is removed from both `reasons.api` and `reasons_lib.api`, then `public(reasons_lib.api) >= public(reasons.api)` can still pass because both sides lost `foo`. A real caller doing `from reasons_lib.api import foo` would still break.

2. **Missing shim modules**
   If code references `reasons_lib.some_module`, the test only covers shims that exist. It does not prove every referenced `reasons_lib.*` module path exists.

3. **Private-name imports**
   A reference like `from reasons_lib.api import _internal_helper` is not covered if `public(...)` filters names starting with `_`.

4. **Submodule import behavior**
   `from reasons_lib import api` can work via Python’s submodule import machinery even if `api` is not a public attribute of `reasons_lib/__init__.py`. A package-level public-set comparison does not model that.

5. **Attribute-access forms**
   The observation `find_reasons_lib_attribute_references` returned 0 matches for `reasons_lib\.`, which conflicts with the stated 283 references. That likely means the references are mostly `from reasons_lib... import ...`, or the search was incomplete. Either way, a public-set comparison does not directly validate those import statements.

6. **Undefined `public` semantics**
   `locate_public_helper_definition` found no `def public` or `public =` definition. So the proposed test needs a new helper and a clear definition: `__all__`? non-underscore `dir()`? curated API list? The answer affects whether the test is meaningful.

## Better cheap, no-CLI guard

Keep the public-set test as a smoke test, but add a reference-level static test. For example, a pytest test using `ast` could scan all `.py` files and:

- Resolve `from reasons_lib.api import foo` to `reasons_lib/api.py` and assert `hasattr(module, "foo")`.
- Resolve `import reasons_lib.api` to an existing module.
- Resolve simple attribute chains like `reasons_lib.api.foo` against the actual module.
- Fail on references to missing `reasons_lib.*` modules.

That directly guards the 283 references without invoking the application CLI.

## Missing from the observations

The observations are insufficient to fully validate the current 283 references:

- No definition or semantics for `public`.
- No `__all__` matches were found, but the search may be incomplete.
- `find_reasons_lib_attribute_references` found 0 `reasons_lib.` matches, which conflicts with “283 `reasons_lib` references.”
- `inspect_shim_import_patterns` returned 0 matches even though `reasons_lib/api.py:2` clearly contains `from reasons.api import *`, so that tool result is unreliable or the pattern did not behave as expected.
- The actual 283 reference sites and their import forms are not listed.

## Topics to Explore

- [file] `reasons_lib/api.py` — Inspect all shim files to see whether any use explicit imports, `__all__`, or `__getattr__` instead of the one-line star import shown here.
- [file] `reasons/api.py` — Determine the real public surface of `reasons.api`; with no `__all__`, imported names like `logger`, `DEFAULT_DB`, `Storage`, etc. are also public under a naive `dir()` check.
- [general] `reasons-lib-reference-inventory` — Classify the 283 references into `from reasons_lib... import ...`, `import reasons_lib...`, and attribute access so a reference-level test can be designed.
- [general] `public-export-semantics` — Decide whether “public” means `__all__`, non-underscore `dir()`, or a curated compatibility API list.
- [general] `ast-import-test` — Prototype a static import-resolution test that validates every `reasons_lib` reference without running the CLI.

## Beliefs

- `reasons-lib-shims-use-star-imports` — `reasons_lib/__init__.py:2` and `reasons_lib/api.py:2` re-export via `from reasons... import *`.
- `reasons-package-has-no-observed-all` — The gathered `reasons/__init__.py` and `reasons/api.py` content contains no `__all__`.
- `public-helper-not-observed` — No `def public` or `public =` definition was found by the locate pattern.
- `public-superset-test-is-not-reference-level` — The proposed assertion compares shim exports but does not resolve the 283 call sites.
- `simultaneous-api-removal-can-pass-superset-test` — If a name is removed from both `reasons.X` and `reasons_lib.X`, the superset assertion can still pass while old callers fail.
