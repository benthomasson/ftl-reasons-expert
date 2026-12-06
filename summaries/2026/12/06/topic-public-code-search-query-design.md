---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: How to use GitHub code search, Sourcegraph, and grep.app with regexes that catch import variants without excessive false positives.

The key is to separate three questions:

1. **What exactly is an import of the `reasons` package?**  
   `reasons` is not the same string as `reasons_lib`. In Python, `_` is a word character, so `\b` after `reasons` does **not** match inside `reasons_lib`. That is why the observed pattern `^\s*from\s+reasons(\.|\b)` correctly matches:
   - `reasons/mcp_server.py:23` — `from reasons import api`
   - `reasons/pg.py:943` — `from reasons.api import _STOP_WORDS`
   - `reasons/pg.py:1324` — `from reasons.api import _TOPIC_STOP_WORDS`

   and does **not** match `from reasons_lib...`. The observed `absolute_imports_from_reasons_lib` search returned `0` matches.

2. **Which import form are you hunting?**  
   The codebase contains at least four relevant variants:
   - Absolute from-imports: `from reasons import api`, `from reasons.api import ...`
   - Bare imports: `tests/test_llm.py:10` — `import reasons.llm as llm_module`
   - Relative imports inside `reasons/`: `reasons/ask.py:14` — `from . import api`; `reasons/ask.py:15` — `from .llm import invoke_model`; `reasons/ask.py:224` — `from .api import _STOP_WORDS`
   - Star re-exports in `reasons_lib/`: `reasons_lib/__init__.py:2` — `from reasons import *`; `reasons_lib/api.py:2` — `from reasons.api import *`; many more `reasons_lib/*.py` line 2

3. **What is your search scope?**  
   A repo-wide search for `^\s*from\s+\.+` is broad: it found `140` relative-import matches. If you only want imports inside the `reasons/` package, restrict with `path:reasons/` on GitHub/grep.app or `file:^reasons/` on Sourcegraph. Otherwise, relative imports in tests or other packages become noise.

## Recommended regexes

Use these as a small toolkit rather than one giant regex:

```regex
# Absolute from-imports of the reasons package
^\s*from\s+reasons(?:\.|\s+import\b)

# Bare imports of reasons
^\s*import\s+reasons\b

# Relative imports inside the reasons package
^\s*from\s+\.+

# Star re-exports from reasons into reasons_lib
^\s*from\s+reasons(?:\.[A-Za-z_]\w*)*\s+import\s+\*
```

Notes:

- `reasons(?:\.|\s+import\b)` matches `from reasons import api` and `from reasons.api import ...`, but not `from reasons_lib ...`.
- `^\s*import\s+reasons\b` is safer than `^\s*import\s+reasons`; the latter would also match `import reasons_lib` if it existed.
- `^\s*from\s+\.+` catches `from . import api`, `from .llm import invoke_model`, `from .api import ...`, and `from .import_beliefs import ...`.
- `^\s*from\s+reasons(?:\.[A-Za-z_]\w*)*\s+import\s+\*` is useful for auditing wildcard re-export layers like `reasons_lib/__init__.py:2` and `reasons_lib/api.py:2`.

## Tool recipes

### GitHub code search

In current GitHub code search, use slash-delimited regexes and filters like `repo:`, `path:`, and `language:`:

```text
repo:OWNER/REPO language:python /^\s*from\s+reasons(?:\.|\s+import\b)/
repo:OWNER/REPO language:python /^\s*import\s+reasons\b/
repo:OWNER/REPO language:python path:reasons/ /^\s*from\s+\.+/
repo:OWNER/REPO language:python path:reasons_lib/ /^\s*from\s+reasons(?:\.[A-Za-z_]\w*)*\s+import\s+\*/
```

GitHub code search generally uses RE2-style regex, so avoid lookarounds and backreferences. Use `\b`, `\s`, character classes, and alternation.

### Sourcegraph

Use `patternType:regexp`, `repo:`, and `file:` filters. Sourcegraph is especially useful when you want to search multiple repos or branches:

```text
repo:^github\.com/OWNER/REPO$ file:\.py$ patternType:regexp ^\s*from\s+reasons(?:\.|\s+import\b)
repo:^github\.com/OWNER/REPO$ file:^tests/.*\.py$ patternType:regexp ^\s*import\s+reasons\b
repo:^github\.com/OWNER/REPO$ file:^reasons/.*\.py$ patternType:regexp ^\s*from\s+\.+
repo:^github\.com/OWNER/REPO$ file:^reasons_lib/.*\.py$ patternType:regexp ^\s*from\s+reasons(?:\.[A-Za-z_]\w*)*\s+import\s+\*
```

Add `count:all` if you need all matches, and use `rev:` if you need a non-default branch.

### grep.app

grep.app is public-GitHub-oriented and also supports slash-delimited regex plus filters. Use path/language filters to keep noise down:

```text
repo:OWNER/REPO lang:Python /^\s*from\s+reasons(?:\.|\s+import\b)/
repo:OWNER/REPO lang:Python /^\s*import\s+reasons\b/
repo:OWNER/REPO lang:Python path:reasons /^\s*from\s+\.+/
repo:OWNER/REPO lang:Python path:reasons_lib /^\s*from\s+reasons(?:\.[A-Za-z_]\w*)*\s+import\s+\*/
```

Like GitHub and Sourcegraph, grep.app’s regex engine will not support advanced lookaround-heavy patterns, so keep the regex line-oriented and token-based.

## Avoiding excessive false positives

- Use `\b` after `reasons`. It is the difference between catching `reasons` and accidentally catching `reasons_lib`.
- Do not use `^\s*import\s+reasons` without a boundary. Add `\b`.
- Restrict relative-import searches to `path:reasons/` or `file:^reasons/`; otherwise any relative import in tests or other packages can match.
- Use `language:python` / `lang:Python` / `file:\.py$` filters.
- Search for `reasons_lib` separately. The observations show `0` matches for `from reasons_lib`, but they do not show a bare `import reasons_lib` query. A complete audit should also run `^\s*import\s+reasons_lib\b`.
- Regex search cannot perfectly exclude import-like text inside docstrings or comments. For a definitive import audit, use Python’s `ast` module or a linter. The observed `sample_import_file` for `reasons/import_agent.py` already shows the AST-like shape you would want to validate against.
- The observations do not include the repository owner/name or remote URL, so replace `OWNER/REPO` with the actual GitHub/Sourcegraph repo identifier.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Contains `from reasons import *` at line 2, making it a good test case for star re-export regexes.
- [file] `reasons/import_agent.py` — Shows relative import shapes such as `from . import Justification, Nogood` and `from .import_beliefs import ...` for regex validation.
- [file] `pyproject.toml` — Declares both `reasons` and `reasons_lib` in `[tool.setuptools] packages`, explaining why searches must distinguish the two package names.
- [general] `ast-import-audit` — Replace regex with Python `ast` parsing to classify imports without string/comment false positives.
- [general] `sourcegraph-patternType-regexp` — Practice anchored `repo:` and `file:` filters for multi-repo import audits.

## Beliefs

- `pyproject-declares-two-packages` — `pyproject.toml` lists both `reasons` and `reasons_lib` in `[tool.setuptools] packages`, so they are separate packages.
- `reasons-lib-has-no-from-reasons-lib-imports` — The `^\s*from\s+reasons_lib(\.|\b)` search returned `0` matches in the observed codebase.
- `reasons-lib-re-exports-reasons-with-star-imports` — `reasons_lib/__init__.py:2` and many `reasons_lib/*.py` line 2 files use `from reasons... import *`.
- `relative-imports-are-pervasive-inside-reasons` — The `^\s*from\s+\.+` search found `140` matches, including `reasons/ask.py:14` and `reasons/network.py:14`.
- `tests-use-bare-reasons-import` — `tests/test_llm.py:10` contains `import reasons.llm as llm_module`.
