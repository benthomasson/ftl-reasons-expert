---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Grep for quoted `"reasons.storage"` / `"reasons_lib.storage"` strings to close the remaining dynamic-import gap.

# Grep for Quoted `"reasons.storage"` / `"reasons_lib.storage"` Strings

## Purpose of This Step

After the `reasons_lib` package was reduced to a thin backwards-compat shim (`reasons_lib/__init__.py` and `reasons_lib/storage.py` are each three lines), the remaining concern is **dynamic imports**: any call like `importlib.import_module("reasons.storage")`, `__import__("reasons_lib.storage")`, or `import_module(f"reasons{'.storage'}")` hides the module reference inside a string, so ordinary static import analysis (which catches `from reasons.storage import …`) will miss it. This grep closes that gap by searching for the literal quoted module path.

## What the Observations Show

### 1. No quoted module paths exist (the gap is closed)

Both targeted patterns returned zero matches:

- `[\"']reasons\.storage[\"']` → **0 matches**
- `[\"']reasons_lib\.storage[\"']` → **0 matches**

No source file constructs `"reasons.storage"` or `"reasons_lib.storage"` as a string, so there is no argument passed to `import_module`/`__import__` that references the storage submodule.

### 2. Every dynamic-import mechanism found is unrelated to storage

The broader grep for `import_module|__import__|find_spec|importlib` returned 5 hits, none of which touch `storage`:

| File | Line | Text | What it does |
|------|------|------|--------------|
| `reasons/metadata.py` | 17 | `from importlib.metadata import version` | Reads the installed package version, not a module. |
| `reasons/cli.py` | 13 | `from importlib.metadata import version as _pkg_version` | Same purpose in the CLI entry point. |
| `tests/test_pg_dispatch.py` | 43, 59, 85 | `env = {k: v for k, v in __import__("os").environ.items() …}` | Test helper that imports `os` to snapshot environment variables for subprocess runs. |

None of these are dynamic *submodule* imports — they are stable stdlib imports used to resolve distribution metadata or snapshot the environment.

### 3. The shims are statically resolvable

The two files that would be the natural places for a dynamic front are written with plain static imports:

- `reasons_lib/storage.py` (line 2): `from reasons.storage import *  # noqa: F401,F403`
- `reasons_lib/__init__.py` (line 2): `from reasons import *  # noqa: F401,F403`

Because the shim text is a static `from … import …`, any consumer of `reasons_lib.storage` resolves to `reasons.storage` through the regular import machinery — no string indirection to audit.

### 4. `reasons/storage.py` uses only static relative imports

In `reasons/storage.py` the imports (lines 6–12 of the module header) are all relative and static:

```python
from . import Node, Justification, Nogood
from .metadata import SCHEMA_VERSION, build_meta
from .network import Network
```

No `import_module`, no `__import__`, no `importlib` usage inside the storage module itself. The 482-line file is consumed elsewhere exclusively via static imports.

## Conclusion

The dynamic-import gap for `reasons.storage` / `reasons_lib.storage` is closed: neither the exact quoted string nor any string-building construct was detected, and the only dynamic import machinery in the codebase is `importlib.metadata.version` (metadata only) and `__import__("os")` (tests only).

**Residual risk / what is not fully proven by this grep:** the pattern matches only a *complete* quoted string. A construct such as `import_module("reasons." + name)`, `import_module(f"reasons.{name}")`, or `getattr(importlib.import_module("reasons"), "storage")` would evade the regex. None of the recorded hits resemble that style, but if you want a hermetic guarantee you would need to grep for `import_module(`, `__import__(", or f-string concatenation *targeting* the `reasons` package and inspect each hit manually.

## Topics to Explore

- [file] `reasons/metadata.py` — Confirm that `importlib.metadata.version` (line 17) is only used for package-version resolution and does not branch on module names
- [file] `tests/test_pg_dispatch.py` — The three `__import__("os")` calls at lines 43, 59, 85 are the only raw `__import__` usages in the repo; verify they are idiomatic or can be simplified
- [file] `reasons_lib/storage.py` — Validate the shim's `from reasons.storage import *` still covers every symbol downstream callers expect (check against the `Storage` class and `SCHEMA` constants)
- [general] `dynamic-import-audit` — Add complementary greps for `import_module(`, `__import__("`, and string concatenation/`f"` patterns targeting `reasons` so the residual risk noted above is explicitly covered
- [function] `reasons/storage.py:Storage.__init__` — The only consumer of the storage module's public surface; verify no indirection resolves `reasons.storage` at runtime for backends

## Beliefs

- `no-quoted-storage-module-paths-exist` — There are zero occurrences of `"reasons.storage"`, `'reasons.storage'`, `"reasons_lib.storage"`, or `'reasons_lib.storage'` as string literals in the codebase.
- `storage-shims-are-statically-imported` — Both `reasons_lib/__init__.py` and `reasons_lib/storage.py` re-export their parent via static `from … import *` statements, so shim use never requires a dynamic import.
- `dynamic-import-machinery-excludes-storage` — All five dynamic-import mechanism matches target `importlib.metadata` or `os` via `__import__`, and none reference `reasons` or `reasons_lib` submodules.
- `reasons-storage-has-no-dynamic-internals` — `reasons/storage.py` imports the entire dependent surface (`. Node`, `.metadata`, `.network`) statically, with no `importlib`/`__import__`/`find_spec` usage inside the module.
- `importlib-metadata-imports-enable-version-reporting` — The two `importlib.metadata` imports (`reasons/metadata.py:17`, `reasons/cli.py:13`) exist solely to expose package version strings for metadata and CLI output.
