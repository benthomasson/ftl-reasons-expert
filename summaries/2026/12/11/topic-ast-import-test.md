---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Prototype a static import-resolution test that validates every `reasons_lib` reference without running the CLI.

The test should prove the `reasons_lib` compatibility package is statically coherent: every module path it exposes or imports resolves on disk, and packaging still points at a real package. It should **not** import `reasons_lib`, import `reasons.cli`, or invoke the console script `reasons = "reasons.cli:main"` from `pyproject.toml:27-28`.

Key observations:

- `pyproject.toml:31` still ships `reasons_lib`: `packages = ["reasons", "reasons_lib"]`.
- `reasons_lib/__init__.py:2` does `from reasons import *`.
- `reasons_lib/cli.py:2` does `from reasons.cli import *`.
- `reasons_lib/api.py:2` does `from reasons.api import *`.
- `find_all_reasons_lib_references` returned zero matches, but that is likely a content search over `.py` files: the shim files do not contain the literal string `reasons_lib`; they are named `reasons_lib`. It also conflicts with `pyproject.toml:31` if pyproject was in scope. So the static test should check imports, package directories, and `pyproject.toml`, not rely only on grep.
- `tests/conftest.py:17-18` and `tests/conftest.py:31-42` fail the test session if files are left in the repo root, so the test should only read files and write nothing.

A prototype test can live at `tests/test_static_reasons_lib_import_resolution.py`, which is collected by `testpaths = ["tests"]` in `pyproject.toml:34`.

```python
# tests/test_static_reasons_lib_import_resolution.py
from __future__ import annotations

import ast
import re
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
IGNORED = {
    ".git",
    ".venv",
    "__pycache__",
    ".pytest_cache",
    "build",
    "dist",
    ".mypy_cache",
}


def _py_files():
    for path in ROOT.rglob("*.py"):
        if any(part in IGNORED for part in path.parts):
            continue
        yield path


def _module_candidates(module: str):
    parts = module.split(".")
    yield ROOT.joinpath(*parts).with_suffix(".py")
    yield ROOT.joinpath(*parts, "__init__.py")


def _resolve_module(module: str) -> Path | None:
    for candidate in _module_candidates(module):
        if candidate.is_file():
            return candidate
    return None


def _reasons_lib_refs_in_ast(tree: ast.AST) -> set[str]:
    refs: set[str] = set()

    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            for alias in node.names:
                if alias.name == "reasons_lib" or alias.name.startswith("reasons_lib."):
                    refs.add(alias.name)

        elif isinstance(node, ast.ImportFrom):
            if node.level:
                continue  # prototype handles absolute imports; extend if needed

            if node.module and (
                node.module == "reasons_lib"
                or node.module.startswith("reasons_lib.")
            ):
                refs.add(node.module)

            if node.module == "reasons_lib":
                for alias in node.names:
                    if alias.name != "*":
                        refs.add(f"reasons_lib.{alias.name}")

    return refs


def _imports_from_reasons_in(path: Path) -> set[str]:
    tree = ast.parse(path.read_text(encoding="utf-8"), filename=str(path))
    mods: set[str] = set()

    for node in ast.walk(tree):
        if isinstance(node, ast.ImportFrom) and node.level == 0 and node.module:
            if node.module == "reasons" or node.module.startswith("reasons."):
                mods.add(node.module)

    return mods


def test_every_reasons_lib_import_resolves_statically():
    refs: set[str] = set()

    for path in _py_files():
        try:
            tree = ast.parse(
                path.read_text(encoding="utf-8"),
                filename=str(path),
            )
        except SyntaxError as exc:
            raise AssertionError(f"cannot parse {path.relative_to(ROOT)}: {exc}") from exc

        refs |= _reasons_lib_refs_in_ast(tree)

    missing = sorted(ref for ref in refs if _resolve_module(ref) is None)
    assert not missing, f"unresolved reasons_lib imports: {missing}"


def test_pyproject_packages_reasons_lib_exists():
    pyproject = ROOT / "pyproject.toml"
    text = pyproject.read_text(encoding="utf-8")

    # Prototype-safe subset parse. Prefer tomllib on Python 3.11+
    # or add tomli for Python 3.10 support.
    match = re.search(r"^\s*packages\s*=\s*\[(.*?)\]", text, re.M | re.S)
    assert match, "pyproject.toml has no [tool.setuptools].packages array"

    packages = re.findall(r'["\']([^"\']+)["\']', match.group(1))
    for pkg in packages:
        assert _resolve_module(pkg) is not None, f"packaged module missing: {pkg}"

    assert "reasons_lib" in packages


def test_reasons_lib_shims_import_existing_reasons_modules():
    shims = sorted((ROOT / "reasons_lib").glob("*.py"))
    assert shims, "reasons_lib package has no Python files"

    for shim in shims:
        for target in _imports_from_reasons_in(shim):
            assert _resolve_module(target) is not None, (
                f"{shim.relative_to(ROOT)} imports missing {target}"
            )
```

What this validates:

- Every AST import whose module starts with `reasons_lib` resolves to either `reasons_lib.py` or `reasons_lib/__init__.py`-style package files.
- `pyproject.toml:31` lists `reasons_lib`, and that package actually exists on disk.
- `reasons_lib/__init__.py:2` resolves its target `reasons` via `reasons/__init__.py`.
- `reasons_lib/cli.py:2` resolves its target `reasons.cli` via `reasons/cli.py`.
- `reasons_lib/api.py:2` resolves its target `reasons.api` via `reasons/api.py`.

It is static because it uses only `ast.parse`, `Path.read_text`, and `Path.is_file`. It never imports `reasons_lib`, never imports `reasons.cli`, and never calls `reasons.cli:main` from `pyproject.toml:27-28`.

Caveats: the observations do not confirm that `reasons/cli.py` and `reasons/api.py` exist, even though `reasons_lib/cli.py:2` and `reasons_lib/api.py:2` require them. The prototype test will catch that. Also, star imports cannot prove every re-exported symbol exists without importing or indexing definitions; if future code adds `from reasons_lib import SomeName`, extend the test with a static symbol index.

## Topics to Explore

- [file] `pyproject.toml` — Confirms `reasons_lib` is still packaged at line 31 and shows CLI entry points at lines 27-28.
- [function] `tests/conftest.py:pytest_sessionfinish` — Fails the session if tests leave new entries in the repo root; explains why the static test must not write files.
- [file] `reasons_lib/cli.py` — Shim that requires `reasons/cli.py` to exist and expose the CLI surface.
- [file] `reasons_lib/api.py` — Shim that requires `reasons/api.py` to exist and expose the API surface.
- [general] `reasons-lib-backcompat-strategy` — Whether `reasons_lib` should mirror every `reasons` submodule or only the current `__init__`, `cli`, and `api` shims.

## Beliefs

- `reasons-lib-is-a-backwards-compatibility-shim` — `reasons_lib/__init__.py:2`, `reasons_lib/cli.py:2`, and `reasons_lib/api.py:2` re-export from `reasons`, `reasons.cli`, and `reasons.api`.
- `pyproject-packages-includes-reasons-lib` — `pyproject.toml:31` lists `reasons_lib` in `[tool.setuptools].packages`.
- `reasons-lib-cli-requires-reasons-cli` — `reasons_lib/cli.py:2` imports from `reasons.cli`, so `reasons/cli.py` must resolve.
- `reasons-lib-api-requires-reasons-api` — `reasons_lib/api.py:2` imports from `reasons.api`, so `reasons/api.py` must resolve.
- `static-test-does-not-need-cli` — The prototype parses Python AST and `pyproject.toml`; it never invokes the `reasons` console script or `reasons.cli:main`.
