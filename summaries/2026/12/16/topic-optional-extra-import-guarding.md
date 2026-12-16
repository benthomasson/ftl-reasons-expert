---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Audit whether core modules accidentally import optional packages at module load, breaking the zero-dependency base install. Run a clean-venv import of `reasons.cli` to verify.

## Audit result

The observed core modules are **clean at their own top level**, but the zero-dependency base install is **not yet fully verified** from the observations.

The critical import edge is in `reasons/cli.py`:

```python
from . import api
```

That means `import reasons.cli` does not just load `reasons.cli`; it transitively imports `reasons.api` and everything `reasons.api` imports at module load. The observations do **not** include `reasons/api.py` or its import graph, so we cannot certify that `reasons.cli` imports safely without optional packages.

The supplied scanner also reports no clean-venv execution log. The field `clean_venv_import_checks` has `matches: []`, which appears to be a repository text search result, not evidence that a clean virtual environment import succeeded.

## Evidence from the codebase

- `pyproject.toml` line 12 declares:
  ```toml
  dependencies = []
  ```
  Optional packages are isolated under `[project.optional-dependencies]` starting around line 14, including `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, and `llm`.

- `reasons/__init__.py` line 3 imports only:
  ```python
  from dataclasses import dataclass, field
  ```
  It defines `Justification`, `Node`, and `Nogood` dataclasses. No optional package imports are present.

- `reasons/cli.py` top-level imports are stdlib imports plus:
  ```python
  from importlib.metadata import version as _pkg_version
  from . import api
  ```
  `importlib.metadata` is stdlib. The risky part is `from . import api`.

- `reasons/llm.py` top-level imports are stdlib-only: `json`, `os`, `shutil`, `subprocess`, and `threading`.

- The optional top-level import scan reports:
  ```json
  "matches": [],
  "total_count": 0
  ```
  But this scan is not sufficient by itself because:
  - it does not show which files were scanned;
  - it misses optional distributions such as `langchain_anthropic`, `langchain_google_vertexai`, `langfuse`, `sklearn`, and `yaml`;
  - its regex is anchored at line start, so indented imports inside functions or `try` blocks may be missed.

- The lazy optional import guard scan also reports no matches, but again this is not enough to prove no optional imports exist transitively.

## Clean-venv verification

The clean-venv import was **not demonstrated in the observations**. To verify it properly, install only the base package, with no extras, and import `reasons.cli`:

```bash
python -m venv /tmp/reasons-zero
. /tmp/reasons-zero/bin/activate

python -m pip install --upgrade pip
python -m pip install .

python -c 'import reasons.cli; print("import reasons.cli OK")'
```

Optionally confirm that optional packages are absent:

```bash
python - <<'PY'
import importlib.util

packages = [
    "psycopg",
    "sentence_transformers",
    "sklearn",
    "mcp",
    "langchain_anthropic",
    "langchain_google_vertexai",
    "langfuse",
    "openai",
]

for name in packages:
    print(name, bool(importlib.util.find_spec(name)))
PY
```

Also exercise the installed entry point:

```bash
reasons --help
```

If `import reasons.cli` fails, the traceback should identify the exact module and import line that pulled in an optional package. If it succeeds in a venv with no extras, that is strong evidence that the base import path is clean. But the audit should still inspect `reasons/api.py` and its transitive imports to prevent future regressions.

## Topics to Explore

- [file] `reasons/api.py` — Imported at module load by `reasons/cli.py`; its transitive import graph is the main missing piece for the zero-dependency audit.
- [general] `optional-import-static-scan` — The current regex misses packages such as `langchain_anthropic`, `langchain_google_vertexai`, `langfuse`, `sklearn`, and `yaml`, and may miss indented imports.
- [general] `clean-venv-smoke-test` — Add a CI test that installs only the base package, imports `reasons.cli`, and asserts optional provider packages are absent.
- [file] `reasons/llm.py` — Top-level imports are stdlib-only, but provider-specific optional imports may still appear inside functions or branches.
- [file] `pyproject.toml` — Defines the intended zero-dependency base install and all optional extras; confirm that no optional package is required by the default import path.

## Beliefs

- `base-install-has-no-runtime-dependencies` — `pyproject.toml` sets `[project].dependencies = []`, so the base package is intended to have no third-party runtime dependencies.
- `reasons-init-imports-only-stdlib` — `reasons/__init__.py` imports only `dataclasses` and defines dataclasses without optional packages.
- `cli-import-loads-api-module` — `reasons/cli.py` performs `from . import api` at module load, so importing `reasons.cli` transitively imports `reasons.api`.
- `llm-top-level-imports-are-stdlib-only` — `reasons/llm.py` top-level imports are `json`, `os`, `shutil`, `subprocess`, and `threading`.
- `clean-venv-import-not-verified` — The observations contain no executed clean-venv import command or output for `reasons.cli`.
