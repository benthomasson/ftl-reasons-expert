---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Replace regex-based detection with `ast.parse` / `ast.walk`, checking `ImportFrom` nodes whose imported name is `*`.

## Explanation

The requested change is to stop identifying wildcard imports with a text regex and instead let Python’s parser tell you what the code actually means.

Today, the observed wildcard-import search uses a regex like:

```text
import\s+\*|from\s+\S+\s+import\s+\*
```

That regex found **33** wildcard imports in the repository, almost all in `reasons_lib/*.py` at line 2, for example:

- `reasons_lib/__init__.py:2` — `from reasons import *  # noqa: F401,F403`
- `reasons_lib/api.py:2` — `from reasons.api import *  # noqa: F401,F403`
- `reasons_lib/ask.py:2` — `from reasons.ask import *  # noqa: F401,F403`

The observations also show:

- `find_ast_and_importfrom_usage` has **0** matches, so the codebase currently does not appear to use `ast.parse` / `ast.walk` for this kind of detection.
- `search_tests_for_wildcard_import` has **0** matches, so this behavior is currently untested.
- There are many unrelated regexes in the codebase, such as `reasons/api.py:3701` `_regex_search` and `reasons/check_quotes.py` regex parsing. Those should **not** be replaced as part of this change.

The exact regex-based wildcard-import detector is not visible in the observations. The observations show the search pattern and results, but not the function that currently applies it. You’ll need to locate that function before editing.

### Recommended AST implementation

Use `ast.parse` to parse the file, then `ast.walk` to find `ast.ImportFrom` nodes whose imported alias name is `"*"`.

```python
import ast
import tokenize
from pathlib import Path


def find_wildcard_imports(path: Path):
    try:
        with tokenize.open(path) as f:
            source = f.read()

        tree = ast.parse(source, filename=str(path))
    except (SyntaxError, UnicodeDecodeError, ValueError) as exc:
        # Project-specific policy: report parse errors, skip file, or fail.
        return []

    hits = []

    for node in ast.walk(tree):
        if isinstance(node, ast.ImportFrom):
            if any(alias.name == "*" for alias in node.names):
                hits.append(
                    {
                        "path": str(path),
                        "line": node.lineno,
                        "column": node.col_offset,
                        "module": node.module,
                        "level": node.level,
                    }
                )

    return hits
```

Key points:

- `from x import *` becomes an `ast.ImportFrom` node.
- Its `node.names` is a list of `ast.alias` objects.
- For a wildcard import, one alias has `alias.name == "*"`.
- `node.lineno` gives the real source line number.
- `node.module` gives the imported module name, e.g. `"reasons.api"`.
- `node.level` captures relative-import depth, e.g. `1` for `from .x import *`.

This avoids false positives from comments, strings, or unrelated text that merely looks like an import. It also avoids trying to re-implement Python’s import grammar with regex.

One important behavior detail: the existing `reasons_lib/*.py` wildcard imports are annotated with `# noqa: F401,F403`. AST detection by itself will still report them. If the rule is supposed to honor `noqa`, that suppression logic must be preserved separately.

### What’s missing from the observations

The observations do not identify the actual function that currently applies the wildcard-import regex. They show the search pattern and the resulting matches, but not the checker or lint implementation. Before making the change, locate the code that uses the pattern equivalent to `from\s+\S+\s+import\s+\*`.

## Topics to Explore

- [general] `wildcard-import-detector-location` — Find the exact function currently applying the wildcard-import regex before replacing it.
- [file] `reasons_lib/__init__.py` — Example of an existing `from reasons import *` re-export with `# noqa: F401,F403`; use it to verify detector behavior.
- [function] `reasons/api.py:_regex_search` — Existing regex-based search feature; confirm it is unrelated and should not be converted to AST import detection.
- [general] `wildcard-import-tests` — Add tests for `from pkg import *`, `from pkg import name`, strings containing import-like text, and relative wildcard imports.
- [general] `syntax-error-policy` — Decide whether the AST-based checker should skip, warn about, or fail on Python files that cannot be parsed.

## Beliefs

- `wildcard-imports-present` — The repository contains 33 wildcard imports matched by the regex, with listed examples all on line 2 of `reasons_lib/*.py` and annotated with `# noqa: F401,F403`.
- `no-current-ast-importfrom-detection` — The observed codebase has zero matches for `ImportFrom|ast.parse|ast.walk`, so AST-based wildcard detection is not currently implemented.
- `no-current-wildcard-import-tests` — The observed tests contain zero matches for `ImportFrom|import *|wildcard`, so wildcard-import detection is currently untested.
- `ast-importfrom-star-is-alias` — In Python’s AST, `from x import *` is represented as an `ast.ImportFrom` node containing an `ast.alias` with `name == "*"`.
- `regex-uses-are-not-all-import-detection` — Regex matches such as `reasons/api.py:3701` `_regex_search` and `reasons/check_quotes.py` parsing are unrelated to wildcard-import detection and should be left alone.
