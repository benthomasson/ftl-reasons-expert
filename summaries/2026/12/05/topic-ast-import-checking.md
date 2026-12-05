---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Why parsing Python imports with `ast` is more reliable than regex or grep.

# Why AST beats regex/grep for parsing Python imports

## First, a caveat about the observations

The evidence above does **not** contain any AST-based import parsing to compare against. In fact, it shows the opposite:

- `find_ast_import_parsing` matched **0** occurrences of `ast.parse`, `ast.walk`, `ast.NodeVisitor`, `ast.Import`, `ast.ImportFrom`, or `from ast import`.
- `find_parse_imports_symbol`, `find_extract_imports_symbol`, and `find_get_imports_symbol` all returned **0** definitions.
- `find_regex_usage_near_imports` returned **0** matches — so there isn't even a regex import parser to contrast with.
- Every "import" hit in `find_import_parser_symbols` refers to **data import** into a network, not Python source import statements. For example `reasons/import_agent.py:522 def import_agent(`, `reasons/pg.py:2391 def import_beliefs(`, `reasons/api.py:1960 def import_beliefs(`, and the CLI subcommands in `reasons/cli.py:3581` (`import-agent`) and `reasons/cli.py:3595` (`import-beliefs`).

So the premise ("this codebase parses Python imports with `ast` and that's more reliable than regex") is not supported by the observations. What the code does parse textually is **beliefs markdown** and **export JSON** — e.g. `reasons/import_agent.py:239 _import_nogoods` and `reasons/import_agent.py:263 _import_claims`, plus normalizers `_normalize_markdown` / `_normalize_json` in the same file.

What's missing if you want to verify the claim against this repo:
- A file or function that actually walks a Python source file looking for `import` statements.
- A test that exercises that function on tricky inputs (multiline imports, `try/except ImportError`, `from . import`, strings/comments containing the word "import").
- A regex-based alternative to diff against for a concrete reliability comparison.

## The general argument (not grounded in this codebase)

Even though this repo doesn't implement it, the standard reason AST is preferred for Python import discovery is:

1. **Structural fidelity.** `ast.Import` gives you a list of `alias(name, asname)` nodes; `ast.ImportFrom` gives you `module`, `level` (relative depth for `from . import x`), and `names`. Regex has to reconstruct all of that from text.
2. **No false positives from comments and strings.** A grep for `^\s*import` will happily match `# import foo` or `"import os"` inside a docstring. The AST sees only real `Import`/`ImportFrom` nodes.
3. **Syntactic variants are free.** Multiline imports inside parentheses, backslash continuations, `from ..pkg.sub import *`, aliased imports (`import x as y`), and semicolon-separated statements all reduce to the same node types; a regex has to enumerate every variation.
4. **Conditional and lazy imports remain visible.** `try: import foo / except ImportError:` is still a pair of `Import` nodes, so `ast.walk` sees them; a naive grep might too, but a naive "top-of-file regex" misses them.
5. **No import-time side effects.** `ast.parse` only tokenizes and builds the tree; it never executes the module, so you can analyze files that would fail to import (missing deps, `sys.exit()`, etc.).

A cautionary example of regex fragility that *is* in this repo: `reasons/verify.py:parse_verify_response` does

```python
m = re.search(r"\{.*\}", response, re.DOTALL)
```

which greedily grabs the outermost braces of LLM output — it works only because the response is a single JSON object. If the model ever emits prose with `{...}` before the JSON, or two JSON objects, this silently misparses. That's exactly the class of brittleness that `ast` (or `json.loads`) avoids for structural inputs. But again — this is parsing LLM replies, **not** Python imports.

## Bottom line

For Python import discovery specifically, `ast.parse` + `ast.walk` (looking for `ast.Import` / `ast.ImportFrom`) is the correct tool: it gives you structured `module`/`names`/`level` data, ignores comments and string literals, and handles every syntactic form. But **this codebase does not currently contain such a parser**, so the reliability claim can't be validated against the observations — it's an argument about the tool, not a finding about this repo.

## Topics to Explore

- [file] `reasons/verify.py` — Contains `parse_verify_response` using `re.search(r"\{.*\}", response, re.DOTALL)`; a concrete example of regex brittleness when the input is textual but meant to be structured.
- [function] `reasons/verify.py:parse_verify_response` — The regex-plus-`json.loads` extraction path for LLM output; shows the failure mode grep-style matching introduces.
- [file] `reasons/import_beliefs.py` — Where the actual textual belief parsing lives (`parse_beliefs`, `parse_nogoods`); a natural place to compare hand-rolled parsing vs. a structured parser.
- [function] `reasons/import_agent.py:_normalize_json` — Walks a dict tree (`data["nodes"]`, `data["nogoods"]`) rather than regex-matching text before importing claims.
- [general] `ast-vs-regex-import-parsing` — If a Python import extractor is ever added, this is the design question to answer: `ast.Import`/`ast.ImportFrom` nodes vs. line-oriented matching.

## Beliefs

- `no-ast-import-parsing-exists` — `find_ast_import_parsing` returned 0 matches; the codebase contains no `ast.parse`, `ast.walk`, `ast.Import`, or `ast.ImportFrom` usage.
- `import-functions-target-beliefs-not-python-imports` — All `import_*` symbols (`reasons/import_agent.py:522`, `reasons/pg.py:2391`, `reasons/api.py:1960`) import agent/belief/JSON data into a network, not Python `import` statements.
- `verify-uses-regex-for-json-extraction` — `reasons/verify.py:parse_verify_response` extracts JSON from LLM responses via `re.search(r"\{.*\}", response, re.DOTALL)` before calling `json.loads`.
- `import-agent-delegates-to-dedicated-parsers` — `reasons/import_agent.py:import_agent` normalizes inputs through `_normalize_markdown` and `_normalize_json`, which in turn call `parse_beliefs`/`parse_nogoods` from `reasons/import_beliefs.py`.
- `verify-parsing-has-no-import-or-ast-symbols` — `find_parse_imports_symbol`, `find_extract_imports_symbol`, and `find_get_imports_symbol` all returned 0 definitions, confirming no named import-parsing helper exists.
