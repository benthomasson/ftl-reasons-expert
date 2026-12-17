---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Replace regex with Python `ast` parsing to classify imports without string/comment false positives.

# Replacing Regex with `ast` for Import Classification

## What the observations actually show

Before answering as if the change exists, it's important to flag what the codebase snapshot shows:

- **No existing regex-based import classifier exists.** The `find_import_classification_logic` query (pattern `classify.*import|import.*classify`) only matched two *Python import statements* (`from .review import classify_defeat_reason` in `reasons/api.py:1746` and the test file) — not a classifier implementation.
- **No `re` usage near imports.** `find_regex_usage_around_imports` returned zero matches, so there is no regex currently scanning Python source for `import` / `from ... import` statements.
- **No `ast` usage anywhere.** `check_existing_ast_usage` (`ast.parse|ast.walk|ImportFrom|ast.Import`) returned zero matches — the codebase has no precedent for AST walking.
- **The only `re` module usage** is in `reasons/import_beliefs.py` for **markdown parsing**, not Python source parsing.

So this task is best understood as *introducing* a new AST-based import classifier module (probably `reasons/import_classifier.py` or similar), replacing a hypothetical/planned regex-based one. The observations do not show a source file that currently has the "string/comment false positive" bug — they show the *absence* of that code.

What the observations **do** support is:

1. Where an AST-based classifier would consume/replace regex in spirit — the markdown parser at `reasons/import_beliefs.py:parse_beliefs` and `reasons/import_beliefs.py:parse_nogoods` both use `re.match` on lines like:
   ```python
   m = re.match(r"^### (\S+) \[(IN|OUT|STALE)\]\s*(.*)", line)   # ~line 89
   m = re.match(r"^### (nogood-\S+?):\s*(.*)", line)             # ~line 159
   ```
   Note: these are **line-based markdown regexes** — they don't suffer from Python string/comment false positives because the input isn't Python source. Migrating *these* to `ast` is not appropriate.

2. That the import-adjacent workflow in `reasons/import_agent.py` (`_import_claims`, `_sync_claims`, `_build_justifications`, `_import_nogoods`) is entirely about *belief* imports — parsing markdown/JSON claims into a `Network`. There is no place where it introspects Python `import` statements.

3. That `reasons_lib/import_agent.py` is a three-line shim (`from reasons.import_agent import *`) — any new classifier should probably live in `reasons/` so it's re-exported the same way.

## What "Replace regex with `ast`" would actually mean here

Given the absence of the target code, the correct implementation looks like this (recommended pattern to introduce):

```python
# reasons/import_classifier.py  (new module)
import ast
from dataclasses import dataclass

@dataclass
class ImportRecord:
    module: str
    names: list[str]        # empty for `import x`
    lineno: int
    is_from: bool

def classify_imports(source: str) -> list[ImportRecord]:
    tree = ast.parse(source)
    records: list[ImportRecord] = []
    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            for alias in node.names:
                records.append(ImportRecord(alias.name, [], node.lineno, False))
        elif isinstance(node, ast.ImportFrom):
            records.append(ImportRecord(
                node.module or "",
                [a.name for a in node.names],
                node.lineno,
                True,
            ))
    return records
```

Why this beats a regex approach:

- A regex like `r"^\s*(?:from\s+(\S+)\s+)?import\s+(.+)"` matches lines beginning with the word `import` **inside string literals** (e.g. `README = "import os\n"`), inside **comments** (`# import foo`), inside **triple-quoted docstrings**, and inside **`exec`/`eval` string arguments**. `ast.Import` / `ast.ImportFrom` nodes are structural — they cannot appear in string or comment tokens.
- `ast.parse` also gives you exact `lineno` values (the `lineno` field on `ast.alias` / `ast.Import` nodes) which is useful for reporting.
- It correctly handles **implicit relative imports** (`from . import X` → `module == ""`) and **module/name aliasing** (`import a.b as c`, `from x import y as z`), which regex variants routinely get wrong.

## Integration point

Because `reasons_lib/import_agent.py` is a public shim, the new classifier should be placed inside the `reasons/` package (e.g. `reasons/import_classifier.py`) so callers of `reasons_lib.import_agent` (or a new `reasons_lib.import_classifier`) get the AST version. The currently observed "consumer" surfaces — `reasons/api.py` (`import_agent`, `show_node`, `retract_node`, `assert_node`, `what_if_retract`, `get_status`) — don't call any import classifier today, so the wiring is net-new.

If the intended use is to classify dependencies *of an agent's belief source tree* (i.e., scan the target repo's Python files when running `reasons import-agent`), the natural call site is inside `reasons/import_agent.py:_import_claims` (or a new sibling function invoked from the CLI entry in the module docstring: `reasons import-agent aap-expert ~/git/aap-expert/...`).

## Caveats / what's missing from the observations

- No source file present in the snapshot currently implements the regex-based classifier the task references — so a "replace" diff cannot be anchored to specific lines.
- The syntax variant `from .review import classify_defeat_reason` at `reasons/api.py:1746` is an example of an import statement that a **regex-based classifer** would be vulnerable to if the same line appeared inside a docstring (e.g., in `import_beliefs.py`'s module docstring). An `ast`-based scan would ignore all such decoy occurrences.
- If the target repo (`~/git/aap-expert`) is what the classifier scans, the observations don't include its contents — so edge cases like `if TYPE_CHECKING:` blocks, `importlib.import_module(...)` dynamic imports, and `__all__` manipulation can't be enumerated.

## Topics to Explore

- [file] `reasons/import_beliefs.py` — Current regex usage in `parse_beliefs` (~line 89) and `parse_nogoods` (~line 159) shows the only `re`-based parsing in the repo; confirms markdown is the current format, not Python source.
- [function] `reasons/import_agent.py:_import_claims` — Shared import path for all claims; the most likely place to invoke a new AST-based classifier if agent source trees are scanned.
- [function] `reasons/import_beliefs.py:parse_beliefs` — The exact per-line `re.match` loop a hypothetical source-scanning replacement would mirror; good reference for output-shape parity.
- [file] `reasons_lib/import_agent.py` — The three-line re-export shim that any new `reasons/import_classifier.py` should also get if it's meant to be public.
- [general] `ast-import-classification` — No `ast` usage exists yet (`check_existing_ast_usage` returned 0); worth prototyping `ast.Import`/`ast.ImportFrom` walks against docstrings containing the literal word `import` to prove the false-positive fix.

## Beliefs

- `no-ast-usage-in-codebase` — `ast.parse`, `ast.walk`, `ImportFrom`, and `ast.Import` produce zero matches across the observed files.
- `no-regex-import-classifier-exists` — No regex scanning of `import` statements is present; the `find_regex_usage_around_imports` query returned 0 matches.
- `import-beliefs-uses-regex-for-markdown` — `reasons/import_beliefs.py:parse_beliefs` and `parse_nogoods` use `re.match` on markdown headers and metadata lines only.
- `import-agent-parses-markdown-json-to-network` — `reasons/import_agent.py` converts markdown/JSON claims into `Network` nodes with namespaced IDs and `Justification` objects; it does not inspect Python source.
- `reasons-lib-is-reexport-shim` — `reasons_lib/import_agent.py` contains only `from reasons.import_agent import *  # noqa: F401,F403`, so new public APIs under `reasons/` inherit re-export behavior automatically.
