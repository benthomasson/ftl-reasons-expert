---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Write a script that checks each `reasons_lib/<module>.py` imports `reasons.<module>`, and `reasons_lib/__init__.py` imports `reasons`.

## Explanation

The invariant is a simple mapping between the compatibility shim package and the real package:

| Shim file | Required import |
|---|---|
| `reasons_lib/__init__.py` | `reasons` |
| `reasons_lib/<module>.py` | `reasons.<module>` |

The observed files already satisfy this:

- `reasons_lib/__init__.py` contains `from reasons import *` on its second logical line, and the AST observation confirms `from_imports` module `reasons`.
- `reasons_lib/api.py` contains `from reasons.api import *`, and the AST observation confirms `from_imports` module `reasons.api`.
- `reasons_lib/cli.py` contains `from reasons.cli import *`, so it follows the same pattern.
- `pyproject.toml` packages both `reasons` and `reasons_lib` via `[tool.setuptools] packages = ["reasons", "reasons_lib"]`, so the shim package is intentionally shipped.

A key detail: the observation `grep_reasons_imports_in_reasons_lib` reports zero matches, but `file_imports_reasons_lib_init` and `file_imports_reasons_lib_api` show real `from reasons...` imports. That means a regex/grep-based check is unreliable here. The script below uses Python’s `ast` module instead.

```python
#!/usr/bin/env python3
"""Verify that reasons_lib shims re-export the matching reasons module."""

from __future__ import annotations

import ast
import sys
from pathlib import Path


def find_repo_root(start: Path) -> Path:
    for parent in [start, *start.parents]:
        if (parent / "reasons_lib").is_dir():
            return parent
    raise SystemExit("could not find reasons_lib/ in any parent directory")


ROOT = find_repo_root(Path(__file__).resolve())
LIB = ROOT / "reasons_lib"


def imported_module_paths(tree: ast.Module) -> set[str]:
    """Return fully-qualified module paths imported at module top level."""
    paths: set[str] = set()

    for node in tree.body:
        if isinstance(node, ast.Import):
            for alias in node.names:
                paths.add(alias.name)

        elif isinstance(node, ast.ImportFrom):
            if node.level != 0 or not node.module:
                continue

            paths.add(node.module)

            # Accept `from reasons import api` as importing `reasons.api`.
            for alias in node.names:
                if alias.name != "*":
                    paths.add(f"{node.module}.{alias.name}")

    return paths


def expected_import(path: Path) -> str:
    if path.name == "__init__.py":
        return "reasons"
    return f"reasons.{path.stem}"


def check_file(path: Path) -> list[str]:
    rel = path.relative_to(ROOT)
    try:
        tree = ast.parse(path.read_text(encoding="utf-8"), filename=str(rel))
    except SyntaxError as exc:
        return [f"{rel}: syntax error: {exc}"]

    expected = expected_import(path)
    found = imported_module_paths(tree)

    if expected in found:
        return []

    return [
        f"{rel}: expected import of {expected!r}; "
        f"found top-level imports {sorted(found)!r}"
    ]


def main() -> int:
    paths = sorted(LIB.glob("*.py"))
    errors: list[str] = []

    for path in paths:
        errors.extend(check_file(path))

    if errors:
        print("reasons_lib shim check failed:", file=sys.stderr)
        for error in errors:
            print(f"  {error}", file=sys.stderr)
        return 1

    print(f"OK: checked {len(paths)} reasons_lib shim(s)")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

How the script works:

- `find_repo_root()` walks upward until it finds the `reasons_lib/` directory.
- `LIB.glob("*.py")` discovers every direct shim file under `reasons_lib/`, rather than hard-coding only the three observed files.
- `expected_import()` implements the special case: `__init__.py` must import `reasons`; `api.py` must import `reasons.api`, `cli.py` must import `reasons.cli`, etc.
- `imported_module_paths()` parses top-level imports with `ast`, so it handles both `import reasons.api` and `from reasons.api import *`. It also treats `from reasons import api` as importing `reasons.api`.
- `main()` returns exit code `1` on any failure, making it suitable for CI.

If you want to enforce the exact observed wildcard style, tighten the check to require an `ast.ImportFrom` node whose `module` equals the expected module and whose names are exactly `["*"]`.

What the observations do not fully cover: the complete list of files under `reasons_lib/`, and the AST import data for `reasons_lib/cli.py`. The script discovers files dynamically, and the observed `cli.py` content matches the expected pattern.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The package-level compatibility shim that must re-export `reasons`.
- [file] `reasons_lib/api.py` — Module-level shim showing the `from reasons.api import *` pattern.
- [file] `reasons_lib/cli.py` — CLI shim showing the `from reasons.cli import *` pattern.
- [general] `ast-import-checking` — Why parsing Python imports with `ast` is more reliable than regex or grep.
- [file] `pyproject.toml` — Confirms `reasons` and `reasons_lib` are both packaged for distribution.

## Beliefs

- `reasons-lib-init-imports-reasons` — `reasons_lib/__init__.py` imports `reasons` via `from reasons import *`.
- `reasons-lib-api-imports-reasons-api` — `reasons_lib/api.py` imports `reasons.api` via `from reasons.api import *`.
- `reasons-lib-cli-imports-reasons-cli` — `reasons_lib/cli.py` imports `reasons.cli` via `from reasons.cli import *`.
- `reasons-lib-check-requires-ast` — Regex grep is contradictory here, while AST import extraction correctly sees the observed `from reasons... import ...` statements.
- `reasons-lib-is-packaged-with-reasons` — `pyproject.toml` includes both `reasons` and `reasons_lib` in `[tool.setuptools] packages`.
