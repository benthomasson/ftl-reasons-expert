---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Whether the deployment target can raise `SQLITE_MAX_VARIABLE_NUMBER` at build time, and what the actual limit is on the target Python/SQLite version.

**Short answer:** The observations are insufficient to determine the deployment target’s SQLite limit. The repository does not mention `SQLITE_MAX_VARIABLE_NUMBER`, does not pin a SQLite version, and does not define a container/base image/CI matrix. The only Python constraint is `requires-python = ">=3.10"` in `pyproject.toml` line 11, with `dependencies = []` on line 12.

In principle, a deployment target **can** raise `SQLITE_MAX_VARIABLE_NUMBER` at build time, but only by compiling SQLite with a different `SQLITE_MAX_VARIABLE_NUMBER` value and ensuring Python’s `_sqlite3` extension links against that SQLite build. This repo does not configure or document that. If the target uses a stock Python/system SQLite, the limit is whatever that distribution was compiled with. At runtime, SQLite limits can generally be lowered, but not raised above the compile-time hard limit.

The actual limit on the target is therefore **unknown** from the observations. As general SQLite behavior:

- SQLite versions **before 3.32.0** default to **999** host parameters.
- SQLite **3.32.0+** defaults to **32766** host parameters.
- The compile-time hard maximum for `SQLITE_MAX_VARIABLE_NUMBER` is **250000**.

But the target’s SQLite version is not specified. `pyproject.toml` only says Python `>=3.10`; that does not tell us whether the target links SQLite 3.31, 3.32+, or a custom build. Also, searches for `SQLITE_MAX_VARIABLE_NUMBER`, variable-limit constants, `sqlite_version`, and batch/chunk patterns all returned **0 matches**. The README deployment search only found an unrelated line 42 mention of `agents-python:src/graph.py`.

To determine the real value on the target, run inside the deployment image:

```python
import sqlite3

con = sqlite3.connect(":memory:")
print("SQLite version:", sqlite3.sqlite_version)
print("Compile options:", con.execute("pragma compile_options").fetchall())

if hasattr(con, "getlimit") and hasattr(sqlite3, "SQLITE_LIMIT_VARIABLE_NUMBER"):
    print("Variable limit:", con.getlimit(sqlite3.SQLITE_LIMIT_VARIABLE_NUMBER))
```

**What is missing:** deployment/build configuration, the target Dockerfile or base image, the target Python patch version, the linked SQLite version, and whether the deployment environment is allowed to compile or override SQLite.

## Topics to Explore

- [file] `pyproject.toml` — Confirms Python `>=3.10` and no declared SQLite dependency; check whether future constraints or build hooks affect deployment.
- [general] `deployment-build-config` — Look for Dockerfile, Cloud Run, Nix, system package lists, or CI config that selects Python and SQLite versions.
- [general] `target-sqlite-runtime-probe` — Run `sqlite3.sqlite_version`, `pragma compile_options`, and `getlimit(SQLITE_LIMIT_VARIABLE_NUMBER)` inside the actual target image.
- [general] `sqlite-parameter-limit-usage` — Broader search for dynamic SQL, `executemany`, and query construction that could approach the 999/32766 limit.
- [repo] `ftl-reasons` — Check for hidden build scripts or deployment manifests not captured by the observed searches.

## Beliefs

- `no-sqlite-variable-limit-references` — The codebase search found zero references to `SQLITE_MAX_VARIABLE_NUMBER`, `SQLITE_LIMIT_VARIABLE_NUMBER`, or equivalent variable-limit constants.
- `python-requirement-is-3-10-or-newer` — `pyproject.toml` line 11 sets `requires-python = ">=3.10"` without specifying a SQLite version or implementation.
- `project-has-no-runtime-dependencies` — `pyproject.toml` line 12 sets `dependencies = []`, so the repository does not declare a SQLite package.
- `deployment-target-is-not-in-observed-files` — The README search found no Docker, Cloud Run, container, base image, or `python:` deployment definition; only line 42 matched an unrelated source path.
- `effective-limit-is-external` — Any effective `SQLITE_MAX_VARIABLE_NUMBER` is determined by the target’s compiled SQLite library, not by code observed in this repo.
