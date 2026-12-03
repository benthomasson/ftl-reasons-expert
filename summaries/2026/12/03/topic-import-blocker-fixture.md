---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Design a reusable pytest fixture that temporarily blocks optional modules and restores `sys.modules` and `sys.meta_path`.

# Designing a reusable "block optional modules" fixture

## 1. What the codebase actually gives us (and what it doesn't)

The searches show this fixture **does not exist yet**. There is no reference to `sys.meta_path`, no `sys.modules` manipulation in tests, and no "block/unavailable/ImportError" helper anywhere in the tree. The only `importlib` usage found is `from importlib.metadata import version` in `reasons/metadata.py:17` and `reasons/cli.py:13` — those are metadata lookups, **not** `MetaPathFinder`s, so they are not the machinery we need but they are also not endangered by it (blocking an import root does not affect `importlib.metadata`).

So this is a greenfield fixture. What we *do* have is the design context to build it correctly:

| Evidence | Design consequence |
|---|---|
| `pyproject.toml:14-24` declares optional extras `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`, with `dependencies = []` at line 12 | Those extras are the exact import roots code must degrade gracefully without: `psycopg`, `sentence_transformers`, `sklearn`, `mcp`, `langchain_anthropic`, `langchain_google_vertexai`, `langfuse`, `openai` |
| `tests/conftest.py:17-38` defines the single existing fixture `pg_api` | Follow its shape: `@pytest.fixture` + lazy import inside the body (`from reasons.pg import PgApi` at line 23) + `yield` + cleanup after the yield |
| `tests/conftest.py:13-14` (`pg_available`, `skip_no_pg`) | Precedent for "environment-dependent availability" as a module-level constant; the blocking fixture deliberately does the opposite — it *forces* unavailability |
| `tests/conftest.py:9-10` (`pytest_configure` registers the `pg` marker) | If you later want `@pytest.mark.blocks("mcp")`, that marker must be registered here too |
| `pyproject.toml:33-34` (`testpaths = ["tests"]`) | `tests/conftest.py` is the correct home; it is auto-discovered for every test module |

Missing from the observations (state it, don't invent it): there are **no** tests currently exercising import-failure paths, so we have no example of the error semantics the production code expects (does `reasons/mcp_server.py` catch `ImportError`, `ModuleNotFoundError`, or nothing?). That should be checked before relying on the fixture.

## 2. Requirements the design must satisfy

1. **Configurable at call time**, not at collection time — a reusable *factory* fixture (`block_modules("mcp", "openai")`), so one fixture serves every optional extra without a combinatorial explosion of fixture names. This mirrors how `pg_api` is a single param-less fixture, but our need is genuinely parametric.
2. **Block new imports**, including submodules (`langchain_anthropic.chat_models`) and dotted names.
3. **Remove already-cached modules**, because `import x` short-circuits on `sys.modules` and never consults `sys.meta_path` — the finder alone would be a no-op for anything pytest already imported transitively.
4. **Restore exactly**, even if the test fails or raises mid-import: `sys.meta_path` must be identical (by identity of entries), and every shadowed `sys.modules` entry must be the *original object*, not a fresh re-import.
5. **No global leakage**: after teardown, a later test that imports the real module must get the real module.

## 3. Implementation

```python
# tests/conftest.py  (additions)
import importlib
import importlib.abc
import sys

import pytest


class _ModuleBlocker(importlib.abc.MetaPathFinder):
    """Refuse to resolve the configured top-level import roots."""

    def __init__(self, roots: frozenset[str]) -> None:
        self.roots = roots

    def find_spec(self, fullname, path=None, target=None):
        if fullname.split(".", 1)[0] in self.roots:
            # Must raise, not return None: returning None merely defers to
            # PathFinder, which would happily find the real package.
            raise ModuleNotFoundError(
                f"import of {fullname!r} blocked by block_modules", name=fullname
            )
        return None  # not ours -> next finder

    def __repr__(self) -> str:
        return f"<ModuleBlocker {sorted(self.roots)}>"


@pytest.fixture
def block_modules():
    """Factory: call `block_modules("mcp", "langchain_anthropic")` in a test."""
    finders: list[_ModuleBlocker] = []
    saved_modules: dict[str, object] = {}
    blocked_roots: set[str] = set()

    def _block(*names: str) -> None:
        roots = frozenset(n.split(".", 1)[0] for n in names)
        blocked_roots.update(roots)

        # 1. Evict anything already cached under those roots.
        for mod in [m for m in sys.modules if m.split(".", 1)[0] in roots]:
            saved_modules.setdefault(mod, sys.modules.pop(mod))

        # 2. Install the finder ahead of PathFinder (and everything else).
        finder = _ModuleBlocker(roots)
        sys.meta_path.insert(0, finder)
        finders.append(finder)
        importlib.invalidate_caches()

    try:
        yield _block
    finally:
        # 3. Remove our finders by identity, never by index.
        for finder in finders:
            while finder in sys.meta_path:
                sys.meta_path.remove(finder)

        # 4. Drop anything the test itself injected under a blocked root...
        for mod in [m for m in sys.modules if m.split(".", 1)[0] in blocked_roots]:
            del sys.modules[mod]

        # ...then put the originals back, object-identical.
        sys.modules.update(saved_modules)
        importlib.invalidate_caches()
```

Usage:

```python
def test_mcp_server_reports_missing_dependency(block_modules):
    block_modules("mcp")
    from reasons import mcp_server  # or importlib.reload(mcp_server)

    with pytest.raises(ImportError):
        mcp_server.main([])
```

## 4. Why each design decision matters

**`yield` + `try/finally`.** `tests/conftest.py:30-38` shows the house style: setup, `yield`, then teardown that *always* runs (it even rolls back before deleting). Fixture finalisation is LIFO, so if the own-test raises, teardown still executes — but only if the restore logic cannot itself raise. Hence `while finder in sys.meta_path: remove(...)` rather than `sys.meta_path.remove(finder)`, which would raise `ValueError` if the test already removed it and would then skip the `sys.modules` restore.

**Identity removal from `sys.meta_path`.** Restoring by `sys.meta_path[:] = original_meta_path` also works, but it would silently clobber finders installed by *other* fixtures or plugins between setup and teardown. Removing only our own instances keeps the operation commutative with the rest of the suite.

**`sys.modules` snapshot, keyed by name, values by object.** This is the part that is easy to get wrong. A naive `saved = dict(sys.modules)` and `sys.modules.update(saved)` leaves stale entries created during the test. Deleting-then-updating (steps 4 and 5 above) makes the restore exact: after teardown, `sys.modules` differs from before only in modules the test imported under non-blocked roots — which is normal pytest behaviour.

**Raise `ModuleNotFoundError`, not `ImportError`.** `ModuleNotFoundError` is a subclass of `ImportError`, so both `except ImportError` and `except ModuleNotFoundError` in production code catch it — this maximises compatibility with code we haven't inspected.

**Insert at `sys.meta_path[0]`.** Default order is `BuiltinImporter`, `FrozenImporter`, `PathFinder`. Index 0 means we win before anything else can resolve the name. The cost: blocking a stdlib/builtin name would also defeat the builtin importer. That's acceptable when the target list is third-party extras only (as in `pyproject.toml:16-24`); if you want to be conservative, insert at the index of `PathFinder` instead.

## 5. Caveats to document in the fixture docstring

- **It only blocks *new* imports.** If `reasons/cli.py` has already done `import mcp` at module import time and bound `mcp` locally, the fixture cannot retroactively unbind it. Tests must exercise the lazy-import code path — the same discipline `conftest.py:23` (`from reasons.pg import PgApi` inside the fixture body) already models.
- **`importlib.util.find_spec("mcp")` will raise** instead of returning `None`, because the exception propagates out of `find_spec`. Code that probes availability with `find_spec` must be tested with `pytest.raises(ImportError)`, or the fixture variant must be paired with `monkeypatch.setitem(sys.modules, "mcp", None)` for the `None`-style semantics.
- **The lightweight alternative.** For a single already-unimportable name you can skip the finder entirely: `monkeypatch.setitem(sys.modules, "mcp", None)` produces `ImportError: import of mcp halted; None in sys.modules` and `monkeypatch` handles restoration (`tests/conftest.py` does not currently use `monkeypatch`, so this would be new). The `meta_path` version is worth its extra complexity when you need to block several roots at once, block submodules of names that are *not yet* in `sys.modules`, or assert that "genuinely not installed" and "explicitly blocked" behave identically.
- **Parallelism.** `pytest-xdist` isolates per process, so mutating process-global `sys.meta_path` is safe. Threads inside one test are not — don't run the blocked code concurrently with unrelated imports.

## Topics to Explore

- [file] `tests/conftest.py` — The whole file is 40 lines; read it end-to-end to see the fixture/teardown conventions the new `block_modules` fixture must match.
- [function] `tests/conftest.py:pg_api` — The reference pattern for lazy optional imports plus guaranteed cleanup after `yield`.
- [file] `pyproject.toml` — `[project.optional-dependencies]` at lines 14-24 is the authoritative list of import roots worth blocking; `dependencies = []` at line 12 confirms all of them are genuinely optional.
- [general] `lazy-import-boundaries` — Find where optional extras are imported (inside functions vs. at module top level) in `reasons/mcp_server.py`, `reasons/pg.py`, and any LLM/vertex modules; only lazily-imported names are blockable.
- [general] `import-failure-error-semantics` — Determine whether production code catches `ImportError`, `ModuleNotFoundError`, or checks `find_spec`, since the finder's raise-vs-return behaviour must match.

## Beliefs

- `tests-conftest-defines-single-fixture` — `tests/conftest.py` contains exactly one fixture, `pg_api` (lines 17-38), so `block_modules` will be the second and should follow the same yield/cleanup shape.
- `pg-api-fixture-skips-without-database-url` — `pg_api` calls `pytest.skip` when `DATABASE_URL` is unset (line 20-21), gated by the module-level `pg_available` constant at line 13.
- `pg-api-fixture-imports-reasons-pg-lazily` — The only import of an optional dependency in the fixture is `from reasons.pg import PgApi` inside the fixture body at line 23, not at module top level.
- `optional-dependencies-are-declared-per-extra` — `pyproject.toml:14-24` maps eight named extras (`pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) to concrete distributions, while base `dependencies` is empty at line 12.
- `importlib-usage-is-metadata-only` — The only `importlib` imports in the repo are `importlib.metadata.version` in `reasons/metadata.py:17` and `reasons/cli.py:13`; no `MetaPathFinder`/`find_spec` code exists yet, so this fixture is new machinery.
- `module-blocking-fixture-restores-sys-modules-by-object` — Correct restoration requires re-inserting the *original* module objects captured before eviction, not re-importing the modules after the finder is removed.
