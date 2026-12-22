---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Learn how `ast.Import` and `ast.ImportFrom` expose module names, aliases, and line/column metadata.

# `ast.Import` and `ast.ImportFrom`: Module Names, Aliases, and Position Metadata

## First, the honest headline from the observations

All four targeted searches came back empty:

| Search | Pattern | Matches |
|---|---|---|
| Import node usage | `ast\.ImportFrom\|ast\.Import\b` | **0** |
| AST parsing sites | `ast\.(parse\|walk\|iter_child_nodes)` | **0** |
| Position metadata | `lineno\|col_offset` | **0** |
| Alias attributes | `asname\|\.names\b` | **0** |

So **nothing in this repo currently parses Python source with the `ast` module** — there is no in-repo consumer of AST import metadata to walk through. Two caveats before we proceed:

1. **Naming trap**: `reasons/import_agent.py` "imports" another *agent's beliefs* (markdown/JSON claim files) into an RMS network. It has nothing to do with Python's import system. The only fully-observed real Python import is in the 3-line shim `reasons_lib/import_agent.py`.
2. **Grep blind spot**: all four patterns only match *qualified* usage (`ast.parse`, `.names`). A `from ast import parse` style import would evade them, so "no AST usage" is strongly suggested, not proven.

The good news: the observed module headers give us concrete, repo-native material to demonstrate every semantic detail below. Line numbers are 1-based, exactly as `ast`'s `lineno` reports them.

## `ast.Import` — plain `import` statements

**Fields**: `names: list[ast.alias]`, plus position attributes (see below). Each `ast.alias` has `name: str` (the dotted module name as written) and `asname: str | None`.

`reasons/check_stale.py` lines 14–16 are three textbook instances:

```python
import hashlib     # Import(names=[alias(name='hashlib',   asname=None)], lineno=14, col_offset=0)
import re          # Import(names=[alias(name='re',        asname=None)], lineno=15, col_offset=0)
import subprocess  # Import(names=[alias(name='subprocess', asname=None)], lineno=16, col_offset=0)
```

Key subtleties:

- **One statement = one node**, however many names it binds. `import os, sys` would be a single `Import` node with a two-element `names` list sharing one `lineno`. The three separate lines above are three separate nodes.
- **The binding rule that `asname=None` hides**: for `import a.b.c`, `alias.name` is `'a.b.c'` but the name actually bound is only `a` (the top package). With `asname='x'`, the full `a.b.c` module binds to `x`. The local binding is always `alias.asname or alias.name.split('.')[0]` — the AST never gives it to you directly.

## `ast.ImportFrom` — `from ... import ...` statements

**Fields**: `module: str | None`, `names: list[ast.alias]`, `level: int`, plus position attributes.

`reasons/import_agent.py` lines 20–24 exercise nearly every interesting case:

```
line 20: from pathlib import Path
    → ImportFrom(module='pathlib', level=0, names=[alias('Path', None)])
line 22: from . import Justification, Nogood
    → ImportFrom(module=None, level=1, names=[alias('Justification', None), alias('Nogood', None)])
line 23: from .import_beliefs import parse_beliefs, parse_nogoods
    → ImportFrom(module='import_beliefs', level=1, names=[alias('parse_beliefs', None), alias('parse_nogoods', None)])
line 24: from .network import Network
    → ImportFrom(module='network', level=1, names=[alias('Network', None)])
```

`reasons/check_stale.py` lines 17–20 add absolute forms:

```
line 17: from datetime import date    → module='datetime', level=0, names=[alias('date', None)]
line 18: from pathlib import Path     → module='pathlib',  level=0, names=[alias('Path', None)]
line 20: from .network import Network → module='network',  level=1, names=[alias('Network', None)]
```

Three gotchas:

1. **`module` can be `None`** — line 22 (`from . import ...`) parses with `module=None`, `level=1`. Code that assumes `node.module` is a string will crash on `.split()`. The canonical reconstruction is:
   ```python
   def module_string(node: ast.ImportFrom) -> str:
       return "." * node.level + (node.module or "")
   ```
   So line 22 displays as `"."` and line 24 as `".network"`.
2. **`level` encodes relative depth** (0 = absolute, 1 = `.`, 2 = `..`), and `level` + `module` alone **cannot be resolved** to a real module — `.network` only *means* `reasons.network` because we know the containing package. The AST gives structure, not resolution.
3. **Binding rule when `asname is None`**: the local name is `alias.name` itself (`from pathlib import Path` binds `Path`) — and for `from a.b import c`, the AST can't tell whether `c` is a submodule or an attribute.

## The alias/binding cheat sheet, using this repo's own imports

| Statement | Bound name(s) |
|---|---|
| `import subprocess` (check_stale.py:16) | `subprocess` |
| `import a.b.c` (hypothetical) | `a` only |
| `import a.b.c as x` (hypothetical) | `x` → module `a.b.c` |
| `from datetime import date` (check_stale.py:17) | `date` |
| `from . import Justification, Nogood` (import_agent.py:22) | `Justification`, `Nogood` |
| `from reasons.import_agent import *` (reasons_lib/import_agent.py:2) | target's `__all__`/public names |

## Line/column metadata

Both classes are `ast.stmt` subclasses, so every instance carries:

- `lineno` — 1-based line of the statement's first token.
- `col_offset` — **0-based UTF-8 *byte* offset** of the first token within its line (not a character count — beware when slicing non-ASCII source). Top-level imports here are `0`; an import inside `try:`/`if:`/a function carries the block's indentation instead.
- `end_lineno` / `end_col_offset` — since Python 3.8; `end_col_offset` is exclusive and excludes trailing comments.
- `import os; import sys` on one physical line yields **two nodes with the same `lineno`** but different `col_offset`s.

**Version caveat**: the `ast.alias` objects in `names` carry their own `lineno`/`col_offset`/`end_*` **only on Python 3.10+**; on 3.8/3.9 they have no position attributes at all, so per-alias locations on a multi-alias statement require 3.10+ (or tokenization).

**Class-hierarchy trap**: `ast.ImportFrom` is *not* a subclass of `ast.Import` — they're siblings. `isinstance(node, ast.Import)` is `False` for every `from ...` statement, so you must test both (or use `visit_Import`/`visit_ImportFrom` on an `ast.NodeVisitor`). And for traversal: `tree.body` gives top-level statements in source order but misses nested imports; `ast.walk(tree)` finds everything (including imports inside `try` blocks) in unspecified order; `ast.iter_child_nodes(node)` yields direct children only.

## Worked example: parsing the shim

`reasons_lib/import_agent.py` is fully observed — the perfect minimal experiment:

```python
"""Backwards-compatibility shim — use ``from reasons.import_agent`` instead."""
from reasons.import_agent import *  # noqa: F401,F403
```

```python
import ast
from pathlib import Path

tree = ast.parse(Path("reasons_lib/import_agent.py").read_text(),
                 filename="reasons_lib/import_agent.py")
for node in tree.body:                      # [Expr(Constant(docstring)), ImportFrom(...)]
    if isinstance(node, ast.ImportFrom):
        assert node.module == "reasons.import_agent"
        assert node.level == 0
        assert [(a.name, a.asname) for a in node.names] == [("*", None)]
        assert (node.lineno, node.col_offset) == (2, 0)
        assert (node.end_lineno, node.end_col_offset) == (2, 34)  # just past the '*'
```

Two lessons in three lines:

1. **Wildcard encoding**: `import *` is not a flag — it's `alias(name='*', asname=None)`. Consumers must special-case `'*'` before treating `alias.name` as an identifier, and the actually-bound names come from the *target* module's namespace, invisible to this file's AST.
2. **Why AST beats regex for import extraction**: line 1's docstring contains the literal text `from reasons.import_agent`, and line 2 has a `# noqa` comment. A text grep hits both; `ast.parse` puts the docstring in `Expr(value=Constant(...))` and drops the comment entirely, so only line 2 yields an `ImportFrom`. The same applies to the CLI usage lines in `reasons/import_agent.py`'s own docstring (lines 13–17, `reasons import-agent ...`).

## Where this would plug into the repo (hypothetical — it does not exist yet)

`reasons/check_stale.py` already has line-oriented machinery that would pair naturally with `lineno`/`end_lineno` output: `parse_pinned_lines` parses `"start-end"` strings from node metadata, `hash_lines` hashes a 1-based inclusive line range (terminators excluded), `locate_pinned_lines` classifies pinned text as `fresh`/`moved`/`changed` with new line numbers, and `store_source_hashes` persists a `pinned_lines_hash`. An import extractor that pinned "file X imports `.network` at lines 20–20" into `pinned_lines` metadata would get move-detection and staleness checking for free. Note the vocabulary mismatch, though: this repo speaks `line_start`/`line_end`, never `lineno`/`col_offset` — consistent with the zero-match grep.

## What's missing from the observations

- **No repo-specific usage exists to explain** — all four greps returned zero matches, so the semantics above come from the stdlib, demonstrated against this repo's own headers.
- Grep results carry no file context; only the first 200 lines of `reasons/import_agent.py` (600 total) and `reasons/check_stale.py` (765 total) were read — imports beyond the headers (nested, conditional, or `try`-wrapped) are unobserved.
- `reasons/import_beliefs.py` — whose `parse_beliefs`/`parse_nogoods` are imported at `reasons/import_agent.py:23` — was never read. It's the repo's actual parser code and the place to confirm belief parsing is regex/markdown-based rather than AST-based.
- No tests were observed, and no grep for bare `import ast` / `from ast import ...` was run.

## Topics to Explore

- [file] `reasons/import_beliefs.py` — Implements `parse_beliefs`/`parse_nogoods`, imported at `reasons/import_agent.py:23`; reading it confirms whether the repo's parsing is regex/markdown-based rather than AST-based, and shows what a homegrown parser looks like before reaching for `ast`.
- [function] `reasons/check_stale.py:locate_pinned_lines` — Classifies pinned line ranges as fresh/moved/changed using content hashes; the natural consumer if an AST import extractor ever records `lineno`/`end_lineno` per import.
- [file] `reasons_lib/import_agent.py` — The three-line wildcard-import shim; an ideal minimal corpus for experimenting with `ast.parse`, docstring/comment exclusion, and `alias(name='*')` handling.
- [general] `ast-position-attribute-history` — Which `ast` nodes carry `lineno`/`col_offset`/`end_*` per Python version (end positions added in 3.8, `alias` positions in 3.10, mandatory location constructor args in 3.13) and the UTF-8 byte-offset semantics of `col_offset`.
- [general] `relative-import-resolution` — How `level` and `module` combine with the containing package to name a real module; why the AST alone cannot resolve `from .network import Network` to `reasons.network` without package context.

## Beliefs

- `importfrom-is-not-a-subclass-of-import` — `ast.Import` and `ast.ImportFrom` are sibling subclasses of `ast.stmt`; `issubclass(ast.ImportFrom, ast.Import)` is False, so an `isinstance(node, ast.Import)` check never matches `from ...` statements.
- `relative-import-without-module-yields-none` — `from . import Justification, Nogood` (reasons/import_agent.py:22) parses to `ImportFrom(module=None, level=1, ...)`; `module` is `None` whenever no module name follows the leading dots.
- `asname-none-implies-derived-binding` — With `asname=None`, an `ast.Import` binds only the first component of `alias.name` while an `ast.ImportFrom` binds `alias.name` itself; `alias(name='*')` binds nothing enumerable from the importing file's AST alone.
- `import-node-has-position-metadata` — `lineno` (1-based), `col_offset` (0-based UTF-8 byte offset), `end_lineno`, and `end_col_offset` (Python 3.8+) live on the Import/ImportFrom statement node; the `ast.alias` entries in `names` gain position attributes only in Python 3.10+.
- `reasons-repo-analyzes-sources-without-ast` — All four observation greps (`ast.Import*`, `ast.parse/walk/iter_child_nodes`, `lineno|col_offset`, `asname|.names`) returned zero matches; the repo's source analysis is hash/line-based (`reasons/check_stale.py`) plus belief-file parsing, with no AST import extraction anywhere.
