---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: How `Version` lookup behaves for editable vs. non-editable vs. uninstalled distributions

# How `Version` lookup behaves across install states

**Short version:** this repo never defines its own `Version` symbol and never branches on install state. All version resolution funnels through the stdlib's `importlib.metadata.version("ftl-reasons")`, wrapped in a broad `try/except Exception`. Regular and editable installs produce identical results (stdlib reads `.dist-info`, which exists in both cases); an uninstalled distribution raises `PackageNotFoundError` *inside the stdlib*, which the broad catch converts to the literal string `"ftl-reasons/unknown"`.

## 1. Premise check: there is no `Version` type here

`locate_version_symbol` found **zero definitions** of `Version`. So "Version lookup" in this codebase doesn't mean a `packaging.Version` object — it means calling the **stdlib function** `importlib.metadata.version()`. There are exactly two import sites:

- `reasons/metadata.py:17` — inside `_get_generator()`, the only resolver in the metadata module
- `reasons/cli.py:13` — `from importlib.metadata import version as _pkg_version` (call site *not* shown in the observations; see §5)

## 2. The single resolution path

`_get_generator()` (`reasons/metadata.py:14`) is the whole story for the metadata path:

```python
def _get_generator() -> str:
    """Return the generator string, e.g. 'ftl-reasons/0.40.0'."""   # line 15
    try:
        from importlib.metadata import version   # line 17 — deferred import
        v = version("ftl-reasons")               # line 18 — lookup by *distribution* name
    except Exception:                            # line 19 — broad catch, nothing named
        v = "unknown"                            # line 20
    return f"ftl-reasons/{v}"                    # line 21
```

Details that matter:

- **The lookup key is the distribution name** `"ftl-reasons"` — the PyPI/install name, *not* the import packages `reasons` / `reasons_lib`. PEP 503 normalization applies, so `ftl_reasons` resolves to the same distribution.
- **The import is deferred** into the function body, so importing `reasons.metadata` can never fail over metadata problems, and the lookup re-runs fresh on every call (no caching at import time).
- **The handler is `except Exception`, not `except PackageNotFoundError`.** The search for `PackageNotFoundError` returned **0 matches** — the uninstalled case is handled only *implicitly*, by the broad catch.

`_get_generator()` has exactly one consumer: the `"generator"` key in `build_meta()`'s return dict (`reasons/metadata.py:54`). So every JSON export, markdown export, and SQLite/PostgreSQL record carries the same resolved-or-fallback string.

## 3. Behavior by install state

The repo itself differentiates nothing — `find_editable_handling` returned **0 matches** for "editable", so there is a *single* code path for all states. All behavioral differences come from stdlib semantics:

| Install state | What `version("ftl-reasons")` does | `_get_generator()` returns |
|---|---|---|
| Installed (regular) | Finds `ftl_reasons-<v>.dist-info` on `sys.path`, parses METADATA | `ftl-reasons/0.40.0` (docstring example) |
| Installed (editable, PEP 660) | Same — editable installs also write `.dist-info` | `ftl-reasons/0.40.0` — byte-identical path |
| Not installed | Raises `PackageNotFoundError` | `ftl-reasons/unknown` |

### Non-editable installed
Stdlib scans `sys.path` for a matching `.dist-info`/`.egg-info` directory and returns the version recorded at install time. Formatted into `ftl-reasons/<v>`.

### Editable installed
There is no editable branch, and none is needed: `pip install -e .` (PEP 660) still writes a `.dist-info` into site-packages (marked editable via `direct_url.json`), and `importlib.metadata` reads that metadata without caring how the code is *imported*. Result: identical to a regular install.

The one practical difference is **staleness**: the version comes from dist-info frozen at install time. With an editable checkout, the code you run is the working tree, but the version string is not — bump the version in `pyproject.toml` and `_get_generator()` keeps reporting the old one until you re-run `pip install -e .`. The code has no mechanism to notice or correct this.

### Uninstalled
If the distribution is absent (e.g., running from a source checkout that was never installed), `import reasons` still works — only the *version lookup* fails. The stdlib raises `PackageNotFoundError`; since it's never named in the code (0 matches), the only thing between that exception and the caller is `except Exception` (line 19) — which does catch it, because `PackageNotFoundError` subclasses `ModuleNotFoundError` → `ImportError` → `Exception`. Consequences:

- `_get_generator()` → `"ftl-reasons/unknown"`; `build_meta()` succeeds, so **exports never crash over missing version metadata** — a deliberate graceful degradation.
- The docstring doctest (lines 41–45, `>>> "ftl-reasons/" in meta["generator"]` → `True`) passes even uninstalled, because the fallback preserves the prefix.
- The flip side: the broad catch silently swallows *every other* failure mode too — corrupted `.dist-info`, metadata parse errors, a renamed distribution — collapsing them all to `"unknown"` with no logging.

## 4. The `reasons_lib` shim

`reasons_lib/metadata.py` is a two-statement backwards-compat shim (docstring + `from reasons.metadata import *`). Two consequences:

1. All version logic lives in `reasons/metadata.py`; nothing is duplicated.
2. Since `reasons/metadata.py` defines no `__all__`, the star import skips underscore-prefixed names — `_get_generator` is **not** re-exported. `reasons_lib.metadata.build_meta` works (and internally uses the real `_get_generator`), but `reasons_lib.metadata._get_generator` doesn't exist.

## 5. What the observations can't tell us

- **`reasons/cli.py`'s call site.** We only see the import (line 13, aliased `_pkg_version`). Whether the CLI mirrors `_get_generator`'s fallback or lets `PackageNotFoundError` escape (e.g., crashing a `--version` command on an uninstalled run) is unknown.
- **Packaging config.** The lookup hardcodes `"ftl-reasons"`; nothing confirms the distribution name in `pyproject.toml`, or whether the version is static or dynamic (setuptools-scm, hatch-vcs) — which changes how stale editable metadata can get.
- **The "uninstalled → unknown" contract is inferred, not coded.** Because `PackageNotFoundError` is never referenced, this behavior rests on the stdlib exception hierarchy plus the broad `except`. Anyone narrowing that `except` later needs to know that's the exception to keep catching.
- **Test coverage** of the `"unknown"` fallback is not visible in the observations.

## Topics to Explore

- [file] `reasons/cli.py` — Trace how `_pkg_version` (imported at line 13) is invoked; determine whether the CLI mirrors `_get_generator`'s `except Exception` fallback or can surface `PackageNotFoundError` to users
- [file] `pyproject.toml` — Confirm the distribution name is exactly `ftl-reasons` and whether the version is static or dynamically derived, which determines how quickly editable-install metadata goes stale
- [function] `reasons/metadata.py:build_meta` — Follow where the `generator` field flows into JSON export, markdown export, and SQLite/PostgreSQL storage, and whether `"ftl-reasons/unknown"` is ever surfaced to end users
- [general] `pep660-editable-installs` — How pip writes `.dist-info` plus `direct_url.json` for editable installs, and why `importlib.metadata` therefore returns identical results for editable and regular installs
- [general] `package-not-found-error-hierarchy` — `PackageNotFoundError` subclasses `ModuleNotFoundError`; verify why the broad `except Exception` catches it and which other error classes get silently collapsed to `"unknown"`

## Beliefs

- `version-lookup-delegates-to-importlib-metadata` — The repo defines zero `Version` symbols; all version resolution delegates to stdlib `importlib.metadata.version("ftl-reasons")`, imported at exactly two sites (`reasons/metadata.py:17`, `reasons/cli.py:13`)
- `editable-install-maps-to-identical-lookup` — Editable and regular installs produce the same version string because both write `.dist-info`; the codebase contains zero editable-specific branches, so install-state differences come entirely from stdlib semantics
- `missing-distribution-causes-unknown-fallback` — When `ftl-reasons` is not installed, the stdlib raises `PackageNotFoundError`, which `_get_generator` catches via its broad `except Exception` (line 19) and converts to the literal string `"ftl-reasons/unknown"`
- `build-meta-produces-generator-field` — Every dict returned by `build_meta` includes a `"generator"` key (line 54) whose value is re-resolved on each call — either `ftl-reasons/<installed-version>` or `ftl-reasons/unknown` — with no caching at import time
- `star-import-prevents-private-helper-reexport` — Because `reasons/metadata.py` defines no `__all__`, the `from reasons.metadata import *` shim in `reasons_lib/metadata.py` does not re-export the underscore-prefixed `_get_generator`; only public names like `build_meta` and `SCHEMA_VERSION` cross the shim
