---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Static grep misses `getattr(module, "__name__")`, string-built imports, and `importlib.import_module`.

## Why static grep misses `getattr(module, "__name__")`, string-built imports, and `importlib.import_module`

Static grep is a text search over source lines. It succeeds only when the exact tokens it's looking for appear literally in the file. The three patterns called out by the reader each break a different assumption of that model — and, importantly, the observations show this codebase **does not currently contain any of them**. The note is about *detection risk* for future code, not about active dynamic dispatch today.

### 1. `getattr(module, "__name__")` — reflection hides both sides of the relation

A lookup like `getattr(module, "__name__")` (or `getattr(module, "__file__")`, `getattr(module, sym)`) has no literal module name and no literal attribute name at the callsite that a consumer can follow. The module is a runtime variable; the attribute name is a string. A grep for `__name__` would match the substring, but a grep for any concrete module (`reasons.pg`, `reasons.api`, etc.) would not — the relationship between the module and the string is bound at runtime.

`find_getattr_name` in the observations reports **`total_count: 0`** for the pattern `getattr\([^)]*__name__`, so this codebase has none today. That's the good news. The bad news is that this pattern is precisely the mechanism by which some codebases discover a module's fully-qualified name without an `import` statement floor. If it were ever introduced, `find_importlib_usage`, `find_dunder_import`, `find_import_module_calls`, and `find_getattr_name` wouldn't reconstruct the *dependency graph* — they'd only reconstruct the *syntactic shape* at the callsite.

### 2. String-built imports — resolved at runtime

Things like `import_module("reasons." + name)` or `__import__(f"reasons.{domain}")` are grep-visible as the *call* (the token `import_module` or `__import__` is present), but the *target* module is a value, not a literal. Tooling that lists which modules a package can reach (`pip check`, `deptry`, `vulture`, `ruff`'s `TID`), and static refactoring (rename module, move a symbol) all fail on these.

The observations contain **no examples of string-concatenated or f-string imports**. The only `__import__` calls found in `find_dunder_import` use a *literal* argument — `__import__("os")` at `tests/test_pg_dispatch.py:43`, `:59`, and `:85`. Those are semantically equivalent to `import os` but are invisible to tools that only scan for the `import`/`from` keyword form. The imports are inside `TestBackendKwargs` and `TestRequireSqlite`, where they patch `os.environ` clear of `REASONS_PG_CONNINFO` / `REASONS_PROJECT_ID` — the intent is environmental isolation, not dynamic module dispatch.

### 3. `importlib.import_module` — a function call, not an import statement

`importlib.import_module("reasons.pg")` produces the same effect as `from reasons import pg`, but it never appears in the AST as an `Import` or `ImportFrom` node. Tools that build the import graph from AST imports alone (e.g. `importlib.util.find_spec` based walkers, `pycycle`, some test-collectors) miss it entirely.

`find_import_module_calls` reports **`total_count: 0`**, and `find_importlib_usage` finds only two references — `reasons/metadata.py:17` (`from importlib.metadata import version`) and `reasons/cli.py:13` (`from importlib.metadata import version as _pkg_version`). Both are **metadata version lookups**, not dynamic imports. They set the version banner output, not module resolution.

Also note a subtler failure: grep for `import_module` misses aliases. `from importlib import import_module as im; im("reasons.pg")`, or `imp = importlib.import_module`, would both evade a token search for `import_module(`. The observation set used here doesn't check for that aliasing pattern.

### What this means for the current codebase

- **Nothing dynamic is actually present.** All three baseline checks come back empty (`find_import_module_calls: 0`, `find_getattr_name: 0`), and `find_importlib_usage` reveals only metadata, not dispatch. The `__import__` hits are literal `"os"` in tests.
- **The one static-form re-export** worth naming is `reasons_lib/__init__.py:2`:
  ```python
  from reasons import *  # noqa: F401,F403
  ```
  This is a star re-export, not dynamic import. It is *visible* to grep (`from reasons import *` matched), but it means `reasons_lib`'s public surface is defined implicitly by whatever `reasons/__init__.py` exports. If `reasons/__init__.py` ever gained a `__getattr__`-based or `importlib`-based lazy export, the shim would silently propagate it too — grep on `reasons_lib` would still find only the wildcard and nothing else.
- **Packaging** in `pyproject.toml:29` declares `packages = ["reasons", "reasons_lib"]`. If a future `reasons` submodule were imported only via `importlib.import_module` under a dynamic name, packaging is fine (subpackages are included by directory), but **test discovery and coverage attribution** would be the first tools to drift.

### What's missing from the observations

The four scans catch `importlib` as a token, `__import__` as a token, `import_module` as a token, and the `getattr(..., "__name__")` shape — which is a solid basis for *"these patterns aren't here."* They would **not** catch: aliased `import_module`, `find_spec` / `runpy` / `pkgutil.walk_packages`, `eval`/`exec` of import strings, or `importlib.import_module` called through a `__getattr__` proxy. If you want exhaustive dynamic-import detection, those patterns need their own greps.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Only 3 lines: a docstring plus `from reasons import *`. Confirms the shim is a static wildcard re-export, not a dynamic forwarder.
- [file] `reasons/__init__.py` — Defines the actual public surface that `reasons_lib` re-exports; the `Justification`, `Node`, and `Nogood` dataclasses live here. Anything added here becomes part of the shim's API implicitly.
- [function] `tests/test_pg_dispatch.py:TestBackendKwargs` — The only three `__import__` calls in the repo; inspect them to see whether a linter should flag dunder-imports even when the argument is literal.
- [general] `dynamic-import-detection-rules` — Ruff/vulture/Pyright rule sets that can catch aliased `import_module`, `find_spec`, and `__getattr__`-based lazy imports that plain grep misses.
- [general] `setuptools-package-discovery` — `[tool.setuptools] packages` in `pyproject.toml` enumerates `reasons` and `reasons_lib` explicitly; if lazy submodule resolution were introduced later, this manifest would need verification.

## Beliefs

- `reasons-lib-is-a-backwards-compat-shim` — `reasons_lib/__init__.py` re-exports everything from `reasons` via `from reasons import *  # noqa: F401,F403`, with no dynamic forwarding logic.
- `importlib-usage-is-metadata-only` — The only `importlib` references are `importlib.metadata.version` in `reasons/metadata.py:17` and `reasons/cli.py:13`; there are no `importlib.import_module` calls.
- `getattr-name-pattern-is-absent` — No `getattr(module, "__name__")` pattern exists in the codebase (0 matches for `getattr\([^)]*__name__`).
- `dunder-import-usage-is-test-only-with-literal-target` — All three `__import__` calls live in `tests/test_pg_dispatch.py:43, 59, 85` and pass the literal string `"os"`; no `__import__` calls exist in production modules.
- `reasons-has-two-declared-packages` — `pyproject.toml` lists exactly `["reasons", "reasons_lib"]` under `[tool.setuptools] packages`, so any dynamic submodule resolution would resolve inside these two packages.
- `dunder-and-wildcard-imports-share-the-same-grep-blind-spot` — Both `__import__("os")` and `from reasons import *` are visible to a grep for their literal token, but neither is visible to tools that only walk `Import`/`ImportFrom` AST nodes with concrete targets.
