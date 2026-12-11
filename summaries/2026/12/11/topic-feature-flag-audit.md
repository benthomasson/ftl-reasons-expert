---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Search the whole `reasons/` package for `os.getenv`, `os.environ`, config toggles, `FEATURE_`, `ENABLE_`, and similar runtime gates not covered by `reasons_lib`.

## What the observations show

The search results and the file reads disagree in an important way:

- The literal `getenv` search found **0** matches. That is consistent with the shown snippets: there are no `os.getenv(...)` calls in `reasons/__init__.py`, `reasons/cli.py` first 300 lines, `reasons/llm.py` first 300 lines, or `reasons/network.py` first 250 lines.
- The `os.environ` search also reports **0**, but that is contradicted by the source reads. `reasons/cli.py` imports `os` at line 8 and uses `os.environ.get("REASONS_PG_CONNINFO")` several times. `reasons/llm.py` imports `os` at line 14 and uses `os.environ.get(...)` and `os.environ.items()`.
- The toggle search for `FEATURE_|ENABLE_|DISABLE_|TOGGLE|FLAG|_MODE|config\.` found **0** matches. That is plausible for the shown snippets, but it does not mean there are no runtime gates, because environment-variable gates use `os.environ`, and optional-dependency gates use `_HAS_*` flags.
- `reasons_lib` also reports **0** matches, so the observed environment gates are **not** in `reasons_lib`; they are in the `reasons` package itself.

So the useful answer is: **there are no observed `os.getenv` calls, but there are `os.environ` runtime gates in `reasons/cli.py` and `reasons/llm.py`.** The `os.environ` search result should be treated as unreliable or incorrectly scoped.

## Runtime gates found

### `reasons/cli.py`

`reasons/cli.py` imports `os` at line 8. It uses `REASONS_PG_CONNINFO` as a guard in several commands:

| Function | Approx. line | Gate |
|---|---:|---|
| `cmd_mark_duplicate` | 155 | `if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO"):` |
| `cmd_mark_superseded` | 177 | same pattern |
| `cmd_defeat_justification` | 199 | same pattern |
| `cmd_defeat_with_scope` | 230 | same pattern |
| `cmd_migrate_defeaters` | 285 | same pattern |

These commands exit early when either `--pg` is passed or `REASONS_PG_CONNINFO` is set, because the error says there is no `PgApi` implementation for these operations. For example, `cmd_mark_duplicate` at line 155 prints:

> `mark-duplicate is not supported with --pg (no PgApi implementation)`

This is a real runtime gate: setting `REASONS_PG_CONNINFO` disables these CLI commands. The observed reads only show the guard condition. The actual backend configuration via `_backend_kwargs(args)` is not shown, so we cannot yet confirm whether `REASONS_PG_CONNINFO` is also consumed there.

### `reasons/llm.py`

`reasons/llm.py` imports `os` at line 14. It has several environment/config gates:

1. **Langfuse tracing gate** — `_get_langfuse_handler()` around lines 156–166 checks:

   ```python
   if not os.environ.get("LANGFUSE_PUBLIC_KEY"):
       return None
   ```

   So Langfuse tracing is enabled only when `langfuse.langchain` imported successfully (`_HAS_LANGFUSE`) and `LANGFUSE_PUBLIC_KEY` is set. The handler is memoized with `_langfuse_handler` and `_langfuse_checked` at lines 53–54, so the environment is effectively checked once.

2. **Vertex model configuration** — Inside `_invoke_api()` around lines 201–230:

   - `GOOGLE_CLOUD_PROJECT` is required for `vertex:` models:

     ```python
     project = os.environ.get("GOOGLE_CLOUD_PROJECT")
     if not project:
         raise RuntimeError(...)
     ```

   - `GOOGLE_CLOUD_REGION` is optional with default `"us-east5"`:

     ```python
     location = os.environ.get("GOOGLE_CLOUD_REGION", "us-east5")
     ```

3. **Subprocess environment filtering** — In `invoke_model()` around line 299:

   ```python
   env = {k: v for k, v in os.environ.items() if k != "CLAUDECODE"}
   ```

   This is a runtime environment gate/sanitizer for CLI-based model subprocesses: `CLAUDECODE` is removed from the child process environment.

4. **Optional dependency gates** — At import time, `reasons/llm.py` defines capability flags:

   - `_HAS_LANGCHAIN_ANTHROPIC` around line 21
   - `_HAS_LANGCHAIN_VERTEX` around line 28
   - `_HAS_LANGFUSE` around line 35
   - `_HAS_OPENAI` around line 42

   These are not environment variables, but they are runtime gates that control whether `api:`, `vertex:`, Langfuse tracing, and `openai:` models are available.

### `reasons/__init__.py` and `reasons/network.py`

The shown portion of `reasons/__init__.py` contains only dataclass definitions (`Justification`, `Node`, `Nogood`) and no `os` import or environment access.

The shown portion of `reasons/network.py` contains the TMS `Network` implementation and no environment access in the first 250 lines. No config toggles or `FEATURE_`/`ENABLE_` style flags are visible there.

## Important caveat

The observations do **not** prove the whole `reasons/` package is clean. The search results are internally inconsistent, and only partial files were read:

- `reasons/cli.py`: 300 of 4,468 lines returned
- `reasons/llm.py`: 300 of 327 lines returned
- `reasons/network.py`: 250 of 1,002 lines returned
- `reasons/api.py`, backend modules, storage modules, and later parts of `cli.py` are not shown

A reliable follow-up search should be something like:

```bash
rg -n 'os\.(getenv|environ)|FEATURE_|ENABLE_|DISABLE_|TOGGLE|FLAG|_MODE|config\.' reasons/
```

and should include `_backend_kwargs` and the API/backend layers.

## Topics to Explore

- [file] `reasons/cli.py` — Full file is needed to find remaining `os.environ` reads and all `_backend_kwargs(args)` behavior beyond line 300.
- [function] `reasons/cli.py:_backend_kwargs` — Not shown; likely decides how `--pg` and `REASONS_PG_CONNINFO` select a backend.
- [file] `reasons/llm.py` — Confirm remaining environment usage after line 300 and how the filtered subprocess `env` is passed to CLI model commands.
- [general] `reasons-package-runtime-gates` — Re-run a repository-wide search for `os.getenv`, `os.environ`, `FEATURE_`, `ENABLE_`, `DISABLE_`, `TOGGLE`, `FLAG`, `_MODE`, and `config.` to resolve the zero-count contradiction.
- [file] `reasons/api.py` — The API layer may read environment/config values not visible in `__init__.py`, `cli.py` first 300 lines, or `network.py` first 250 lines.

## Beliefs

- `REASONS_PG_CONNINFO-disables-non-pg-commands` — Several CLI commands exit early when `REASONS_PG_CONNINFO` is set because no `PgApi` implementation exists for them.
- `llm-vertex-models-require-GOOGLE_CLOUD_PROJECT` — `reasons/llm.py` raises a `RuntimeError` for `vertex:` models unless `GOOGLE_CLOUD_PROJECT` is set.
- `llm-vertex-region-defaults-to-us-east5` — `GOOGLE_CLOUD_REGION` is read with a default of `"us-east5"` for Vertex model invocation.
- `llm-langfuse-tracing-requires-LANGFUSE_PUBLIC_KEY` — Langfuse tracing is enabled only when the Langfuse package imports successfully and `LANGFUSE_PUBLIC_KEY` is present.
- `llm-subprocess-env-excludes-CLAUDECODE` — CLI model subprocess environments are built from `os.environ` with `CLAUDECODE` removed.
- `os-environ-search-results-conflict-with-source` — The reported zero `os.environ` matches contradicts the observed `os.environ` reads in `reasons/cli.py` and `reasons/llm.py`.
