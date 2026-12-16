---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Generate a per-test table of patched symbols by inspecting each test file rather than relying on aggregate grep counts.

# Explaining: Per-Test Patch Table via File Inspection

## What the feature does

Instead of running a single grep across the repo and reporting a total number of `patch(` calls, the tool walks **each test file**, parses it (via `ast`), and emits a row per test with the specific symbols it patches. The output is a table keyed by `(test_file, test_name)` → `[patched symbols]`, which is what you actually need for review (who is faking what, and where).

## Why aggregate grep is insufficient — the evidence is in the observations

The aggregate searches in the observations contradict a direct read of the codebase:

- `find_patch_usage_in_tests` searched `monkeypatch|mocker\.patch|unittest\.mock\.patch|patch\(` and returned `total_count: 0`.
- `find_patch_import_styles` searched `from unittest.mock import|import unittest.mock|pytest-mock|monkeypatch\.setattr|patch\.object` and also returned `total_count: 0`.

But `tests/test_llm.py` (lines 1–250 returned) obviously contains many patches:
- Line 5 of the returned slice: `from unittest.mock import MagicMock, patch` — a match for `find_patch_import_styles`.
- `TestInvokeModel.test_missing_binary_raises` uses `patch("reasons.llm.shutil.which", return_value=None)` — a match for `patch\(`.
- `TestInvokeApi.test_api_invokes_chat_anthropic` uses `patch.object(llm_module, "ChatAnthropic", ...)` — a match for `patch\.object`.

So the grep layer is returning wrong answers (likely filtered out test directories, mishandled the alternation, or only searched `reasons/`, not `tests/`). That is exactly the failure mode the feature is meant to remove: **aggregate counts are easy to mis-scope and hide per-test structure.** A parser that reads each file cannot miss a `Call` node named `patch`, `patch.object`, `patch.dict`, or a `monkeypatch` fixture receiver.

## The recipe

For each file under `testpaths = ["tests"]` (defined in `pyproject.toml` `[tool.pytest.ini_options]`):

1. Parse with `ast.parse`.
2. Walk `FunctionDef` nodes whose name starts with `test_` (or are methods of `Test*` classes).
3. For each `ast.With` / `ast.Call` nested inside, record calls that are:
   - `patch(<string literal>)` — dotted import path
   - `patch.object(<expr>, "<attr>")` — attribute path; resolve alias to canonical module
   - `patch.dict("<mapping>", ...)` — usually `os.environ`
   - `patch.multiple(...)`
   - `x.setattr` where `x` is a `monkeypatch` fixture argument
4. Resolve import aliases using the file's top-level `Import`/`ImportFrom` statements so `llm_module` becomes `reasons.llm` in the output.
5. Emit `(test_file, test_class, test_name, patched_symbol, patch_style, replacement_literal)`.

### Why alias resolution matters here

`tests/test_llm.py` imports `import reasons.llm as llm_module` and then writes `patch.object(llm_module, "ChatAnthropic", return_value=mock_model)`. A naive extractor would record `llm_module.ChatAnthropic`; the table is only useful if it records `reasons.llm.ChatAnthropic`. Same technique is needed for `patch.object(llm_module, "_HAS_LANGCHAIN_ANTHROPIC", True)` vs the sibling string form `patch("reasons.llm._invoke_api", ...)` used in `TestInvokeModelApiDispatch` — the table should normalize both to the same canonical form so reviewers can see that `_invoke_api` and `_HAS_LANGCHAIN_ANTHROPIC` are being faked through two different mechanisms.

## Concrete table for `tests/test_llm.py` (from the returned slice)

| Test | Patch style | Patched symbol | Replacement |
|---|---|---|---|
| `TestInvokeModel.test_missing_binary_raises` | `patch(str)` | `reasons.llm.shutil.which` | `None` |
| `TestInvokeModel.test_invokes_subprocess` | `patch(str)` | `reasons.llm.shutil.which`, `reasons.llm.subprocess.run` | `"/usr/bin/claude"`, stub `Result` |
| `TestInvokeModel.test_nonzero_exit_raises` | `patch(str)` | `reasons.llm.shutil.which`, `reasons.llm.subprocess.run` | `"/usr/bin/claude"`, stub `Result` |
| `TestInvokeModel.test_ollama_command` | `patch(str)` | `reasons.llm.shutil.which`, `reasons.llm.subprocess.run` | `"/usr/bin/ollama"`, stub |
| `TestInvokeModel.test_ollama_strips_thinking_output` | `patch(str)` | same two | same |
| `TestInvokeModel.test_ollama_no_thinking_markers_unchanged` | `patch(str)` | same two | same |
| `TestInvokeModel.test_ollama_incomplete_thinking_unchanged` | `patch(str)` | same two | same |
| `TestInvokeModel.test_claude_does_not_strip_thinking` | `patch(str)` | same two | same |
| `TestInvokeModel.test_strips_claudecode_env` | `patch(str)` + `patch.dict` | `reasons.llm.shutil.which`, `reasons.llm.subprocess.run`, `os.environ` | `CLAUDECODE=1, HOME=/home/test` |
| `TestInvokeModelApiDispatch.test_api_prefix_dispatches` | `patch(str)` | `reasons.llm._invoke_api` | `"api response"` |
| `TestInvokeModelApiDispatch.test_vertex_prefix_dispatches` | `patch(str)` | `reasons.llm._invoke_api` | `"vertex response"` |
| `TestInvokeModelApiDispatch.test_claude_still_uses_subprocess` | `patch(str)` | `reasons.llm.shutil.which`, `reasons.llm.subprocess.run` | `"/usr/bin/claude"`, stub |
| `TestInvokeApi.test_api_invokes_chat_anthropic` | `patch.object` | `reasons.llm._HAS_LANGCHAIN_ANTHROPIC`, `reasons.llm.ChatAnthropic`, `reasons.llm._langfuse_checked`, `reasons.llm._langfuse_handler` | `True`, mock model, `True`, `None` |
| `TestInvokeApi.test_vertex_invokes_chat_anthropic_vertex` | `patch.object` + `patch.dict` | `reasons.llm._HAS_LANGCHAIN_VERTEX`, `reasons.llm.ChatAnthropicVertex`, `_langfuse_checked`, `_langfuse_handler`, `os.environ` | `True`, mock, `True`, `None`, `GOOGLE_CLOUD_PROJECT/REGION` |
| `TestInvokeApi.test_vertex_default_region` | `patch.object` + nested `patch.dict` | same four `reasons.llm.*` + `os.environ` | as above, plus `clear=True` |
| `TestInvokeApi.test_api_missing_dep_raises` | `patch.object` | `reasons.llm._HAS_LANGCHAIN_ANTHROPIC` | `False` |
| `TestInvokeApi.test_vertex_missing_dep_raises` | `patch.object` | `reasons.llm._HAS_LANGCHAIN_VERTEX` | `False` |
| `TestInvokeApi.test_vertex_missing_project_raises` | `patch.object` + `patch.dict` | `reasons.llm._HAS_LANGCHAIN_VERTEX`, `os.environ` | `True`, empty dict (`clear=True`) |

This table immediately surfaces facts the aggregate grep cannot: `reasons.llm.shutil.which` and `reasons.llm.subprocess.run` are the dominant patches (shared across nine tests), `_invoke_api` is faked in two tests via the string form, and the module's capability flags (`_HAS_LANGCHAIN_ANTHROPIC`, `_HAS_LANGCHAIN_VERTEX`) plus Langfuse state (`_langfuse_checked`, `_langfuse_handler`) are toggled via `patch.object` — four distinct patch families that a count would blur into "some number."

## Implementation sketch

```python
# reasons/tools/patch_report.py (new)
import ast, pathlib, importlib.util, sys

PATCH_FUNCS = {"patch", "object", "dict", "multiple"}
MONKEY_ATTRS = {"setattr", "delattr"}

def iter_tests(tree: ast.Module):
    for node in ast.walk(tree):
        if isinstance(node, ast.FunctionDef) and node.name.startswith("test_"):
            yield node

def patch_calls(fn: ast.FunctionDef):
    for node in ast.walk(fn):
        if not isinstance(node, ast.Call):
            continue
        # patch(...) / patch.object(...) / patch.dict(...) / patch.multiple(...)
        if isinstance(node.func, ast.Attribute) and \
           isinstance(node.func.value, ast.Name) and node.func.value.id == "patch":
            yield classify_patch(node, node.func.attr)
        elif isinstance(node.func, ast.Name) and node.func.id == "patch":
            yield classify_patch(node, "patch")
```

Key details:

- Use the file's `ast.Import`/`ast.ImportFrom` table to resolve `llm_module` → `reasons.llm`. Do this per-file, not globally.
- Record `patch.dict` targets as their first string arg; for `patch.dict("os.environ", ...)` the symbol is `os.environ`, not `dict`.
- Handle nested `with` blocks (`test_vertex_default_region` nests a `patch.dict` inside another `with patch.dict`).
- Tables should be sorted by `(file, class, test, symbol)` for stable diffs.
- Emit as Markdown/CSV; can be wired into a pytest hook (`pytest_collection_modifyitems`) so the table is regenerated per run, not stored.

## What's missing from the observations

- **Only one file is partially visible.** `tests/test_llm.py` is 470 lines; only lines 0–249 were returned. The remaining half likely contains more patches (cost-tracker helpers like `_record_cost`, `get_cost_summary`) that belong in the table.
- **No list of test files.** `pyproject.toml` sets `testpaths = ["tests"]`, but the observations never enumerate `tests/`. Without that, you can't know the final table's row count.
- **No existing "reporting" code.** `find_existing_patch_reporting` matched nothing — this feature is greenfield, not a tweak of an existing script.
- **No confirmation of `pytest-mock` availability.** `pyproject.toml` `[project.optional-dependencies].test = ["pytest", "pytest-cov", "pyyaml"]` — no `pytest-mock`, so the `mocker` fixture used by `mocker.patch` is not available. The extractor can therefore ignore `monkeypatch`-style receiver checks except for the built-in `monkeypatch.setattr` form, which you should still support for future tests.

## Topics to Explore

- [file] `tests/test_llm.py` — Lines 250–470 likely contain additional `patch`/`patch.dict` usage (cost tracker tests) that must appear in the table.
- [function] `tests/conftest.py:pytest_sessionfinish` — Shows the repo's existing "inspect test artifacts" safety harness; the patch table could be produced alongside it.
- [general] `ast-patch-extraction` — How to classify `patch`, `patch.object`, `patch.dict`, `patch.multiple`, and `monkeypatch.setattr` from a `Call` node.
- [file] `.github/workflows/tests.yml` — Where a generated `patch_report.md` could be uploaded as a build artifact.
- [general] `pytest-hook-integration` — Generating the per-test table during `pytest_collection_modifyitems` instead of a standalone script.

## Beliefs

- `aggregate-grep-misses-patches` — Both `find_patch_usage_in_tests` and `find_patch_import_styles` return `total_count: 0` while `tests/test_llm.py` visibly contains many `patch(...)` and `patch.object(...)` calls.
- `tests-use-unittest-mock-patch` — Patching in `tests/test_llm.py` uses `from unittest.mock import MagicMock, patch`; no `mocker.patch` or `monkeypatch` fixture calls appear in the returned slice.
- `pyproject-omits-pytest-mock` — The test extra in `pyproject.toml` declares only `pytest`, `pytest-cov`, and `pyyaml`, so `mocker` is not a usable patching mechanism.
- `conftest-contains-no-patches` — `tests/conftest.py` defines fixtures (`pg_api`) and hooks but no `patch`/`monkeypatch` usage; all discovered patch targets originate in test modules such as `tests/test_llm.py`.
- `llm-tests-rely-on-two-patch-families` — `tests/test_llm.py` patches `reasons.llm` internals both via string targets (`patch("reasons.llm.shutil.which", ...)`) and via `patch.object(llm_module, "ChatAnthropic", ...)`, showing the extractor must normalize aliases to `reasons.llm.*` to be useful.
- `patch-dict-targets-os-environ` — Environment mutations in `tests/test_llm.py` use `patch.dict("os.environ", ...)`, a third patch style that the table must surface alongside `patch` and `patch.object`.
