---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: The `ast` module reference for `ImportFrom` fields `level`, `module`, `names`, and the pairing rule that `module is None` implies `level > 0`

The observations do **not** contain an implementation of `ast.ImportFrom` handling. Searches for `ImportFrom`, `.level`, `module is None`, and `import ast|from ast import` all returned zero matches. The only `.names` matches are in `reasons/cli.py` at lines 2718, 2744, and 3147, and they are false positives from `args.namespace`, not AST `names` lists. So the following is a general Python `ast` reference, not a description of code found in this repository.

## `ast.ImportFrom`

`ast.ImportFrom` represents a `from ... import ...` statement.

| Field | Type | Meaning |
|---|---|---|
| `module` | `str | None` | The module path after the dots, if any. `None` for bare relative imports such as `from . import x`. |
| `level` | `int` | Number of leading dots in the relative import. `0` means absolute import. |
| `names` | `list[ast.alias]` | Imported symbols/aliases. Each `ast.alias` has `name` and `asname`. |

Examples:

```python
from pkg import a, b as c
# ImportFrom(
#   module="pkg",
#   level=0,
#   names=[alias(name="a", asname=None), alias(name="b", asname="c")]
# )

from . import a
# ImportFrom(
#   module=None,
#   level=1,
#   names=[alias(name="a", asname=None)]
# )

from ..pkg import a
# ImportFrom(
#   module="pkg",
#   level=2,
#   names=[alias(name="a", asname=None)]
# )

from pkg import *
# ImportFrom(
#   module="pkg",
#   level=0,
#   names=[alias(name="*", asname=None)]
# )
```

The pairing rule is:

- In valid Python source, `module is None` implies `level > 0`.
- This is because `module is None` occurs for bare relative imports like `from . import x` or `from .. import x`. The dots are captured by `level`, and there is no module text left for `module`.
- The converse is **not** true: `level > 0` does not imply `module is None`. For example, `from .pkg import x` has `level=1` and `module="pkg"`.
- `level=0` with `module=None` is not produced by parsing valid source; it would correspond to an invalid form like `from import x`.

A typical traversal would look like:

```python
import ast

tree = ast.parse("from ..pkg import a as b")
for node in ast.walk(tree):
    if isinstance(node, ast.ImportFrom):
        assert node.level == 2
        assert node.module == "pkg"
        assert [(a.name, a.asname) for a in node.names] == [("a", "b")]
```

What is missing from the observations: any file or function that parses imports with `ast`, any use of `ImportFrom`, any `.level` access, and any `module is None` check. The only referenced file, `reasons/cli.py`, does not appear to contain relevant AST handling.

## Topics to Explore

- [general] `python-ast-importfrom` — Official Python documentation for `ast.ImportFrom` and `ast.alias` field semantics.
- [general] `relative-import-resolution` — How `level` maps to package traversal during import resolution.
- [file] `reasons/cli.py` — Confirms the `.names` regex hits at lines 2718, 2744, and 3147 are `args.namespace` false positives.
- [general] `ast-import-rewriting-tests` — Missing tests for bare relative imports, dotted relative imports, aliases, and star imports.
- [general] `ast-node-validation` — Whether manually constructed `ImportFrom` nodes enforce the `module`/`level` pairing or require custom validation.

## Beliefs

- `no-importfrom-usages-observed` — The `ImportFrom` search returned zero matches in the observed codebase.
- `no-ast-import-parsing-observed` — Searches for `import ast` and `from ast import` returned zero matches.
- `names-regex-matches-are-namespace-false-positives` — The only `.names` matches are `args.namespace` references in `reasons/cli.py` lines 2718, 2744, and 3147.
- `no-level-usage-observed` — The `.level` search returned zero matches.
- `no-module-none-pairing-observed` — The `module is None` search returned zero matches.
