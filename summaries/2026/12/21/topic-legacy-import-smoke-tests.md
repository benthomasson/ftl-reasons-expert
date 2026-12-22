---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Add tests that import every `reasons_lib.*` path, since no internal code references `reasons_lib`

# Adding tests that import every `reasons_lib.*` path

## The short version

`reasons_lib` is a deprecated alias package kept alive purely for *external* consumers. Nothing in our own code — library, CLI, or test suite — ever imports it. That means CI has **zero coverage of the compatibility surface**: if a shim breaks, or a new module ships without one, every test stays green while a downstream user's `import reasons_lib.api` blows up. This task closes that gap with a test that walks every module under `reasons_lib/` and imports it.

## The layout: one real package, one ghost

- `reasons/` is the real implementation. `reasons/__init__.py` defines the core data model — `Justification` (line 7), `Node` (line 27), `Nogood` (line 53) — and notably defines **no `__all__`**.
- `reasons_lib/` is a mirror of one-line shims. `reasons_lib/__init__.py:1` is just `from reasons import *`; `reasons_lib/storage.py:1` is `from reasons.storage import *`. Both docstrings say "use `import reasons` instead", and both carry `# noqa: F401,F403` — deliberately suppressing the linter checks (unused imports, star-import opacity) that might otherwise flag problems.
- CLAUDE.md documents the arrangement at lines 24 and 35: `reasons/` is "also aliased as reasons_lib for backwards compat."

## Why "no internal code references it" is the whole justification

The repo-wide grep for `reasons_lib` in Python code returns **0 matches**. The only references anywhere are docs:

- `CHANGELOG.md:136` — "Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers", i.e. this was *announced as a public path*.
- `CLAUDE.md:24` and `:35` — the layout notes above.

The failure modes the test guards against:

1. **A broken shim.** A typo or a rename in `reasons.storage` leaves the shim pointing at nothing; nothing internal notices.
2. **A missing shim.** `pyproject.toml:30` hand-maintains `packages = ["reasons", "reasons_lib"]`. New submodules/subpackages aren't picked up automatically, and nothing forces a `reasons_lib/foo.py` to exist when `reasons/foo.py` is added.
3. **`__all__` drift.** `from reasons.storage import *` exports a different set of names depending on whether the source defines `__all__`. A silent change there changes the shim's public surface with no internal signal.

## What the test should do

Placement: `testpaths = ["tests"]` (`pyproject.toml:33`), so e.g. `tests/test_reasons_lib_shims.py`. Two design requirements:

1. **Enumerate dynamically, don't hardcode.** Use `pkgutil.iter_modules(reasons_lib.__path__)` so shims added later are auto-covered. A hardcoded list rots exactly like the surface it guards.
2. **Assert parity, not just importability.** Importing proves the shim doesn't raise; identity checks prove it re-exports the same objects.

```python
"""Guard the reasons_lib backwards-compatibility surface."""
import importlib
import pkgutil

import pytest

import reasons_lib


def _public_names(module):
    if hasattr(module, "__all__"):
        return set(module.__all__)
    return {n for n in dir(module) if not n.startswith("_")}


def _shim_paths():
    yield "reasons_lib"  # the package __init__ itself
    for info in pkgutil.iter_modules(reasons_lib.__path__):
        yield f"reasons_lib.{info.name}"


@pytest.mark.parametrize("shim_path", sorted(_shim_paths()))
def test_shim_imports_and_matches_source(shim_path):
    try:
        shim = importlib.import_module(shim_path)
    except ModuleNotFoundError as exc:
        missing = exc.name or ""
        if missing == "reasons" or missing.startswith("reasons."):
            pytest.fail(f"{shim_path} is a broken shim: cannot import {missing}")
        pytest.skip(f"optional dependency {missing!r} missing for {shim_path}")

    source_path = "reasons" + shim_path[len("reasons_lib"):]
    source = importlib.import_module(source_path)
    for name in _public_names(source):
        assert hasattr(shim, name), f"{shim_path} is missing {name}"
        assert getattr(shim, name) is getattr(source, name)
```

The `exc.name` classification is the key trick: a shim pointing at a vanished `reasons.X` is a real regression (**fail**), while `ModuleNotFoundError: psycopg` (or `mcp`, `langchain_anthropic`, …) is an environment issue (**skip**). The extras in `pyproject.toml` lines 14–23 tell you which third-party imports to expect.

## Constraints from the existing test infra

- **Repo-root hygiene** (`tests/conftest.py:12–40`): `pytest_sessionfinish` fails the *entire session* if a test leaves new files in the repo root. Imports shouldn't write files, but if any shim target does (e.g., a default-path store), this hook is what catches it.
- **PG conventions** (`tests/conftest.py:8–9, 43–44`): the `pg` marker is registered in `pytest_configure`, and `pg_available`/`skip_no_pg` gate on `DATABASE_URL`. Note `tests/conftest.py:53` imports `from reasons.pg import PgApi` *lazily inside the fixture* — a hint that `reasons.pg` is only importable when psycopg is installed. Your skip-vs-fail classification handles that; import-time availability and runtime `DATABASE_URL` are separate concerns.
- **Names leaking through the star-import chain**: `reasons/__init__.py:3` does `from dataclasses import dataclass, field` and there's no `__all__`, so `reasons_lib.dataclass` and `reasons_lib.field` both exist. Parity-over-public-names handles this naturally; an exact `dir()` comparison would not.

## Gaps in the observations

1. **No directory listing of either package.** We've only seen `reasons_lib/__init__.py` and `reasons_lib/storage.py`. `CHANGELOG.md:136` implies `reasons_lib/api.py`; `pyproject.toml:26–27` implies `reasons/cli.py` and `reasons/mcp_server.py`; `conftest.py:53` confirms `reasons.pg`. The full shim inventory is unknown — which is exactly why the test must enumerate at runtime.
2. **Whether source modules define `__all__`** — determines what `import *` re-exports and what the parity assertion compares.
3. **Which extras CI installs** — with only the `test` extra, most shims skip; with all extras, none do. The test is correct either way, but coverage differs.
4. **The inverse policy**: should every `reasons.X` have a `reasons_lib.X`? The task as stated only covers shims that *exist*. Whether to also enumerate `reasons/` and assert shim coverage needs a decision (check the rename commit).
5. **Tooling caveat**: the `^(from|import) reasons` search reported 0 matches, yet `tests/conftest.py:53` imports `reasons.pg` — the pattern is line-anchored and that import is indented. Be careful what you conclude from anchored greps.

## Topics to Explore

- [file] `reasons_lib/api.py` — `CHANGELOG.md:136` names `reasons_lib.api` as the public Python API layer; confirm this shim exists and inventory its surface (likely the biggest compat risk).
- [file] `pyproject.toml` — the hand-maintained `packages` list (line 30) and the optional extras (lines 14–23) that determine which shims can import in a given environment.
- [function] `tests/conftest.py:pytest_sessionfinish` — the repo-root hygiene hook (lines 29–40) that any new test must not trip; understand what counts as an allowed tool artefact.
- [general] `star-import-semantics` — how `from x import *` interacts with `__all__` and underscore prefixes; determines exactly what a shim re-exports and what the parity test can assert.
- [diff] `git log --follow reasons_lib/__init__.py` — the commit that introduced the shim should state the compat promise (which modules, which versions), settling whether the inverse "every `reasons` module has a shim" check is in scope.

## Beliefs

- `reasons_lib-reexports-reasons` — Every file in `reasons_lib/` is a shim whose only functional statement is `from reasons.<module> import *` (seen in `reasons_lib/__init__.py:1` and `reasons_lib/storage.py:1`).
- `reasons_lib-has-no-internal-consumers` — Zero Python files in the repository import `reasons_lib`; the only references are `CHANGELOG.md:136` and `CLAUDE.md:24,35`, so only external users exercise the package.
- `star-import-chain-exposes-dataclass-helpers` — `reasons_lib.dataclass` and `reasons_lib.field` resolve, because `reasons/__init__.py:3` imports them and neither `reasons/__init__.py` nor the shim defines `__all__` to filter the star-import.
- `pyproject-explicitly-packages-reasons-lib` — The shim package ships only because `pyproject.toml` lists `packages = ["reasons", "reasons_lib"]` explicitly; new subpackages under either must be added manually to be installed.
- `conftest-fails-session-on-new-repo-root-entries` — `tests/conftest.py:pytest_sessionfinish` sets exit status to `TESTS_FAILED` if a test leaves new files in the repository root beyond the allowed tool artefacts.
