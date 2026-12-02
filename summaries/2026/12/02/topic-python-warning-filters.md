---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Default visibility of `DeprecationWarning` and how `-Wd` / `PYTHONWARNINGS` affect real user imports.

# Default Visibility of `DeprecationWarning` and How `-Wd` / `PYTHONWARNINGS` Affect Real User Imports

## What the Observations Tell Us

Two facts from the snapshot shape the answer:

1. **No warning is ever emitted in this package.**  
   - `find_deprecationwarning_mentions` → 0 matches  
   - `find_warning_filter_calls` (`filterwarnings` / `simplefilter`) → 0 matches  
   - `find_pythonwarnings_mentions` → 0 matches  
   - `find_cli_warning_handling` → 0 matches  
   - `find_test_warning_environment_usage` → 0 matches  

2. **The only "deprecation" surface is the shim** at `reasons_lib/__init__.py` (line 3):  
   ```python
   """Backwards-compatibility shim — use ``import reasons`` instead."""
   from reasons import *  # noqa: F401,F403
   ```
   That module re-exports everything from `reasons/__init__.py`, but the shim itself **never calls `warnings.warn(..., DeprecationWarning)`**. So users who `import reasons_lib` get a completely silent import.

This is the key point: the rest of the answer describes what Python *would* do, and contrasts it with what this codebase *does* (nothing).

---

## How Python Handles `DeprecationWarning` by Default

Python's warning filter is a list of `(action, message, category, module, lineno)` rules. The **default** state (i.e., before anyone calls `warnings.filterwarnings` or sets `PYTHONWARNINGS`) is roughly:

| Category | Default action |
|---|---|
| `DeprecationWarning` raised in `__main__` | **shown** (since 3.7, PEP 565) |
| `DeprecationWarning` raised anywhere else (library code, import machinery, etc.) | **ignored** |
| `PendingDeprecationWarning` | ignored |
| `FutureWarning` | shown |
| `UserWarning` and subclasses (default `warnings.warn` with no category) | shown |

Consequences for user imports:

- If a library’s `__init__.py` does `warnings.warn("...", DeprecationWarning)`, a normal `import mylib` produces **no output** in typical user scripts. This is deliberate: users are meant to see deprecations from *their own* code, not from the transitive closure of everything they import.
- If that same warning is emitted while the importing module is `__main__` (e.g., a script run with `python script.py` that imports directly), it *is* shown by default since Python 3.7.
- Package maintainers who *want* users to notice deprecations in library code typically either (a) emit `FutureWarning` instead, or (b) document that users must run with `-Wd`.

---

## How `-Wd` and `PYTHONWARNINGS` Change That

Both do the same thing — they prepend entries to `sys.warnoptions` before the interpreter builds the default filter. The interpreter parses each entry with the same grammar:

```
action[:category[:module[:lineno]]]
```

- `-Wd` is the shorthand for the default action `default` with no category, which in the warning-machinery vocabulary means **“show every warning once per location”** — including `DeprecationWarning` from any module.
- The long form is `-W default` or `-W always` etc. (`-W always` re-shows at every occurrence, not just once.)
- `PYTHONWARNINGS` accepts the same comma-separated mini-language, e.g. `PYTHONWARNINGS=default` or `PYTHONWARNINGS=default::DeprecationWarning`.

So the practical matrix for importing a module that *does* call `warnings.warn(..., DeprecationWarning)`:

| Invocation | Does the user see it? |
|---|---|
| `python script.py` (script imports lib) | **No** — the warning is raised from lib, not `__main__` |
| `python -Wd script.py` | **Yes** — once per call site |
| `PYTHONWARNINGS=default python script.py` | **Yes** |
| `PYTHONWARNINGS=ignore::DeprecationWarning python -Wd script.py` | **No** — `PYTHONWARNINGS` entries are inserted **after** `-W` entries in `sys.warnoptions`, so the ignore filter beats the default filter |
| Inside pytest, no config | `DeprecationWarning` from imports is **shown** — pytest sets `-W default::DeprecationWarning` (unless overridden) |

`-Wd` and `PYTHONWARNINGS` are equivalent in effect; they differ only in scope (process vs environment). Importantly, `-W` options are additive: if the user passes `-Wd` on the CLI *and* has `PYTHONWARNINGS=ignore::DeprecationWarning` set, the env var wins because it comes later in `sys.warnoptions`.

---

## What Actually Happens in This Repo

Applying the above to `reasons_lib/__init__.py`:

- Line 3, `from reasons import *`, imports the public names from `reasons/__init__.py` (the four dataclasses `Justification`, `Node`, `Nogood`, and whatever else is in `__all__` / namespace).
- `reasons/__init__.py` **does not import `warnings`** and contains no `warnings.warn` calls — the full 59-line content returned by `read_reasons_package_init` shows only `dataclasses`, `typing`-style field annotations, and dataclass definitions.
- Therefore no `DeprecationWarning` is emitted during `import reasons_lib` in any interpreter, and no amount of `-Wd`, `PYTHONWARNINGS=default`, or pytest defaults will make a deprecation appear. The shim is silent in all modes.

The practical impact for the reader:

- **If you expected the shim to nag users**, that expectation is unmet. `reasons_lib`'s docstring says "use `import reasons` instead," but that guidance is not surfaced at import time. The `# noqa: F401,F403` suppresses flake8, not Python warnings.
- **If users are migrating away from `reasons_lib`**, they won't be notified automatically. Any signal must come from elsewhere — e.g., a docs page, a `DeprecationWarning` added to `reasons_lib/__init__.py`, or a `FutureWarning` (which *is* shown by default, unlike `DeprecationWarning`).

To make the shim actually warn, line 3 would need to look something like:

```python
import warnings
warnings.warn(
    "reasons_lib is deprecated; import reasons instead",
    DeprecationWarning,
    stacklevel=2,
)
from reasons import *
```

Note that even *with* that edit, **default users see nothing** — they would need `-Wd` / `PYTHONWARNINGS=default` / pytest. That's why many shims use `FutureWarning` instead, which is on by default.

---

## What's Missing From the Snapshot

To fully answer “how do real user imports behave here,” the observations are insufficient on:

- No `docs/` or `README.md` was read, so we cannot see whether users are *told* to run with `-Wd` when using `reasons_lib`.
- No test files were included, so we cannot verify whether any test asserts on warning behavior or configures `pytest.ini` `filterwarnings`.
- `pyproject.toml` (35 lines) contains no `[tool.pytest.ini_options].filterwarnings` key, confirming no project-level warning filtering — but if the project is later configured to turn `DeprecationWarning` on, that change would live here.
- `find_warning_filter_calls` only searched for `filterwarnings` / `simplefilter`; it did **not** search for `warnings.filter`, `-W` passed via `sys.warnoptions`, or `warnings.catch_warnings`. If any module suppresses warnings for other reasons, that would not have been caught.

## Topics to Explore

- [file] `reasons/__init__.py` — Only 59 lines of dataclasses; confirm there is no `warnings.warn` and no hidden import-time deprecation
- [file] `reasons_lib/__init__.py` — The 3-line shim; a candidate for adding a real `warnings.warn(..., DeprecationWarning, stacklevel=2)` if migration awareness is desired
- [file] `pyproject.toml` — Check `[tool.pytest.ini_options]` for `filterwarnings` and `[project.urls]`/metadata that could affect user-visible warning configuration
- [general] `python-warning-filter-precedence` — Verify that `PYTHONWARNINGS` overrides `-W` because of `sys.warnoptions` ordering, and that pytest injects `default::DeprecationWarning` by default
- [general] `futurewarning-vs-deprecationwarning-policy` — Decide whether library-style deprecations in this repo should use `FutureWarning` (visible by default) instead of `DeprecationWarning`

## Beliefs

- `reasons-lib-shim-emits-no-warning` — `reasons_lib/__init__.py` line 3 performs only `from reasons import *` and never calls `warnings.warn`, so importing it is silent in every Python warning configuration.
- `deprecationwarning-is-silent-outside-main-by-default` — Because `reasons_lib` is not the `__main__` module, any future `DeprecationWarning` added there would be ignored by default and only appear under `-Wd`, `PYTHONWARNINGS=default`, or a `filterwarnings` override.
- `no-warning-filter-configuration-exists` — Neither `pyproject.toml` nor any module read contains `filterwarnings`, `simplefilter`, `PYTHONWARNINGS`, or `-Wd`, so the repo currently imposes no non-default warning policy.
- `reasons-lib-replaces-reasons-imports-via-star-reexport` — The shim re-exports the `reasons` package namespace, meaning any public symbol added to `reasons/__init__.py` is automatically reachable through `reasons_lib` without further changes.
- `reasons-package-has-no-deprecation-surface` — `reasons/__init__.py` contains only dataclass definitions and no `warnings` import, so there is no in-package mechanism to warn users during import.
