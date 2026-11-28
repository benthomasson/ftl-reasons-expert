---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Run the six audited imports to verify actual importability, not just file existence.

# Running the Six Audited Imports (Importability Check)

## What this step actually is

The task is a **runtime verification step**, not a filesystem check: for each of the six audited modules, call something like `importlib.import_module("<name>")` and assert it succeeds. The distinction matters because a `.py` file can be present on disk and still fail to import — the failure modes the check is designed to catch are:

- Missing optional dependencies (all of `mcp`, `api`, `vertex`, `langfuse`, `openai`, `cluster` are declared as extras in `pyproject.toml`; if the extra is not installed, the module raises `ModuleNotFoundError` at import time).
- Circular imports between `reasons` and the `reasons_lib` shim.
- Import-time side effects that raise (config lookups, env vars, module-level `sys.exit`).
- Broken package layout (a file exists but has no `__init__.py` up the chain).

## Why "file existence" is not the same check

Two structures in the observations make the gap concrete:

- `reasons_lib/__init__.py` (`reasons_lib/__init__.py:1-3`) is a one-liner:  
  `from reasons import *  # noqa: F401,F403`. Importing `reasons_lib` therefore only executes `reasons/__init__.py` — it does **not** exercise `reasons_lib/api.py`, `reasons_lib/cli.py`, `reasons_lib/network/*.py`, or any of the other audited modules. A green `import reasons_lib` does not prove `import reasons_lib.api` works.
- The proposed entries confirm those files were discovered on disk (`reasons_lib-api.md`, `reasons_lib-cli.md`, `reasons_lib-check_stale-check_stale.md`, `reasons_lib-compact.md`, `reasons_lib-derive.md`, `reasons_lib-import_agent.md`, `reasons_lib-storage.md`, `reasons_lib-network.md` + submodules). That is exactly the "file existence" evidence the task says is *not* sufficient.

`pyproject.toml` also declares 10 optional-dependency keys; once you strip the dev/test ones (`test`, `pg`, `test-pg`) and the meta extra (`llm`), exactly **six leaf runtime extras remain**: `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`. That is a plausible interpretation of "the six audited imports" — one representative import per optional extra.

## What the observations show (and what they don't)

- `search_import_verification_tests` searched for `import_module|importlib|__import__|importability` and returned **zero matches**. So the importability check does not currently exist anywhere in the tree — this step is new work, not a re-run.
- `search_audited_imports` found only **one** hit, at `reasons/review.py:69` (`"that can be audited through the graph."`). That is about reason-maintenance graph auditing, not Python imports. Nothing in the observations directly lists the six modules by name.
- `reasons/__init__.py:1-59` imports only `dataclasses` and defines `Justification`, `Node`, `Nogood` — so `import reasons` alone is a very weak smoke test; it will succeed even when every optional extra is uninstalled.

**Missing piece:** the concrete list of six audited imports. Candidates from the proposed-entry filenames are `reasons_lib.api`, `reasons_lib.check_stale`, `reasons_lib.cli`, `reasons_lib.compact`, `reasons_lib.derive`, `reasons_lib.import_agent`, `reasons_lib.storage`, `reasons_lib.network` — that's eight, not six. Either the audit artifact (`.forge/proposed-entries.json` is a hash map, not the audit list) or the task spec must disambiguate which six are in scope, or the six are the six leaf optional extras above.

## How to actually run it

Pseudo-implementation matching the intent:

```python
import importlib
AUDITED = [
    "reasons",                 # sanity baseline
    "reasons_lib.api",         # requires langchain-anthropic
    "reasons_lib.vertex",      # requires langchain-google-vertexai
    "reasons_lib.langfuse",    # requires langfuse
    "reasons_lib.openai",      # requires openai
    "reasons_lib.cluster",     # requires sentence-transformers + scikit-learn
    "reasons_lib.mcp_server",  # requires mcp (entry point reasons.mcp_server:main)
]
for name in AUDITED:
    importlib.import_module(name)  # raises on missing dep / cycle / side-effect error
```

Each failure then maps directly to a `pyproject.toml` extra, so the resulting report is "module X needs extra Y installed." That is the actual value: it turns file presence into a per-extra runtime contract.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirms the shim only re-exports `reasons`; importing it does not prove any audited submodule loads
- [file] `pyproject.toml` — Source of truth for which optional extras gate each audited import
- [file] `.forge/proposed-entries.json` — The list of files the audit scanned; use it to reconcile the "six" against the actual module set
- [general] `importlib-import-module-vs-file-stat` — Why `importlib.import_module` catches failures that `Path.exists()` cannot
- [general] `optional-extra-import-contracts` — Pattern of mapping each optional extra (`cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`) to one audited import

## Beliefs

- `importability-check-is-absent` — No file in the repo uses `importlib`, `import_module`, `__import__`, or the word "importability" (search returned 0 matches).
- `reasons-lib-shim-only-loads-reasons` — `reasons_lib/__init__.py` is a single `from reasons import *` and does not exercise any audited submodule such as `reasons_lib.api`.
- `pyproject-has-six-leaf-runtime-extras` — Excluding `test`, `pg`, `test-pg`, and the `llm` meta-extra, `pyproject.toml` declares exactly six runtime extras: `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`.
- `file-existence-does-not-imply-importability` — The `.forge/proposed-entries.json` entries prove files exist on disk, but do not prove `importlib.import_module` will succeed, since imports can fail on missing extras, circular deps, or import-time side effects.
- `reasons-package-is-import-safe` — `reasons/__init__.py` imports only `dataclasses` and defines three dataclasses, so `import reasons` succeeds regardless of which optional extras are installed and therefore cannot be used as a proxy for the six audited imports.
