---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Search for `pickle`, `cloudpickle`, `dill`, `runpy`, `pkgutil`, `entry_points`, `getattr`, and `setattr` to locate any dynamic module resolution

## Summary

The searches return **no evidence of dynamic module resolution** in this codebase. There is no runtime lookup of modules by string name, no plugin discovery, no deserialization-based import, and no entry-point-driven loading from Python code. There is one **object-level dynamic dispatch** site (`reasons/api.py:188`) that is worth distinguishing from module resolution, but it does not import or resolve modules.

## Evidence by category

### Serialization / import gadgets (`pickle`, `cloudpickle`, `dill`)
- Zero matches across the codebase. Nothing uses these to smuggle imports or resolve modules at runtime.

### Module discovery / plugin machinery (`runpy`, `pkgutil`, `entry_points`)
- Zero matches. There is no plugin-style scanning of installed distributions or package namespaces.
- `pyproject.toml` defines `[project.scripts]` (`reasons = "reasons.cli:main"`, `reasons-mcp = "reasons.mcp_server:main"`) — these are **static console-script entry points resolved by setuptools/pip at install time**, not by Python code calling `entry_points` from importlib.metadata. The TOML grep for `entry[-_]?points|console_scripts|plugins` returns zero matches (they use the `[project.scripts]` table form instead).

### `importlib` / `__import__` / `import_module`
- `reasons/metadata.py:17` and `reasons/cli.py:13` only import `importlib.metadata.version` — a package-version string lookup, not module loading.
- `tests/test_pg_dispatch.py:43,59,85` use `__import__("os").environ` — a test-only idiom embedding a **hard-coded** module name. This is not dynamic resolution (the string is a literal).
- No `import_module(...)` calls and no `__import__(<variable>)` anywhere in the observations.

### `getattr` / `setattr` (149 matches)
The dominant pattern is **argparse `Namespace` inspection with default fallbacks**, e.g.:
- `reasons/cli.py:22, 44, 56–61, 79–80, 156, 178, 200, 209–210, 231, 252, 261, 286, 290, 323, 329, 424, 429, 457–458` — all `getattr(args, "<attr>", <default>)`.
- `reasons/api.py:3336` — `getattr(net.nodes.get(nid), "created_at", "")` — defensive attribute read on a node object.
- `reasons/api.py:4414` — `setattr(existing, field, val)` — field-by-field mutation of an existing record (likely a coercion/validation loop). This is attribute assignment, not module resolution.

None of these look up a **callable or class by name on a module**.

### The one dynamic-dispatch outlier: `reasons/api.py:188`
```python
return getattr(pg, method_name)(**kwargs)
```
This *is* string-driven attribute lookup — but on the object named `pg`, not on a module. It is almost certainly a **backend dispatch** (chosen Postgres/graph backend object exposing methods matching an API surface), driven by `method_name`. It cannot import arbitrary modules; it can only call whatever the caller already attached to `pg`. Worth noting, but it does not satisfy "dynamic module resolution."

### `__module__`, `__name__`, `globals()`, `sys.modules`
Only four matches, all benign:
- `reasons/llm.py:241` — `type(exc).__name__` for exception labeling.
- `reasons/mcp_server.py:598` — `if __name__ == "__main__"` guard.
- `reasons/pubsub.py:16` and `reasons/api.py:29` — `logging.getLogger(__name__)`.

No `sys.modules`, no `globals()`, no `__module__` reflection that could reach into import machinery.

## Verdict

**No dynamic module resolution exists in the observed code.** The only reflection-based behavior is:
1. `getattr(args, …)` default-handling for CLI options, and
2. `getattr(pg, method_name)(**kwargs)` for backend method dispatch on an already-constructed object.

Both operate on existing attributes, not on importable module names.

## Topics to Explore

- [function] `reasons/api.py:getattr_call_at_188` — Confirm what `pg` is and where `method_name` originates, to verify this is backend dispatch rather than deferred/reflected imports
- [file] `tests/test_pg_dispatch.py` — Shows how Postgres vs. in-memory backends are selected; confirms dispatch is via explicit object choice, not import-by-string
- [file] `pyproject.toml` — Verify `[project.scripts]` is the only entry-point table, confirming no dynamic `entry_points(...)` consumer exists
- [general] `argument-parsing-strategy` — The 149 `getattr` hits are dominated by `getattr(args, …, default)`; understanding this pattern matters more than module resolution here
- [general] `package-layout` — Confirm whether `reasons` and `reasons_lib` are the only shipped packages (as `[tool.setuptools].packages` suggests), ruling out plugin-style subpackage discovery

## Beliefs

- `no-serialization-import-gadgets` — The codebase contains zero references to `pickle`, `cloudpickle`, or `dill`.
- `no-plugin-entry-point-consumption` — No Python code calls `entry_points`, `pkgutil.iter_modules`, or `runpy`; plugins are not discovered at runtime.
- `importlib-used-only-for-version-strings` — The only `importlib` usage is `from importlib.metadata import version` in `reasons/metadata.py:17` and `reasons/cli.py:13`.
- `getattr-dominated-by-argparse-namespace` — The overwhelming majority of `getattr` calls read attributes off `argparse.Namespace` objects (`args`) with default fallbacks, not off modules.
- `api-py-188-is-object-dispatch` — `getattr(pg, method_name)(**kwargs)` in `reasons/api.py:188` dispatches methods on an existing `pg` object, not on a dynamically imported module.
- `entry-points-are-static-scripts` — Runtime entry points are declared statically in `[project.scripts]` of `pyproject.toml` and are consumed by the installer, not by application code.
