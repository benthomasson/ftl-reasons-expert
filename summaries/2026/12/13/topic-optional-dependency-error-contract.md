---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Determine whether missing optional dependencies are supposed to raise `ImportError`, `ModuleNotFoundError`, or a custom exception.

## Explanation

The codebase’s intended contract for missing optional dependencies appears to be **`ImportError`**, not `ModuleNotFoundError` and not a custom dependency exception.

Evidence:

- Optional dependency modules catch `ImportError` and then explicitly `raise ImportError(...)` with install instructions:
  - `reasons/cluster.py`: `except ImportError` at line 17, `raise ImportError(` at line 28, install message at line 30.
  - `reasons/llm.py`: `except ImportError` at lines 23, 30, 37, 44; explicit `raise ImportError(` at lines 208, 215, 252; install messages for `[api]`, `[vertex]`, and `[openai]`.
  - `reasons/mcp_client.py`: `except ImportError` at line 17, `raise ImportError(` at line 23.
  - `reasons/mcp_server.py`: `except ImportError` at line 17, `raise ImportError(` at line 18.
  - `reasons/pg.py`: `except ImportError` at line 18, `raise ImportError(` at line 92.

- There are **no explicit `ModuleNotFoundError` matches** in the searched code. That does not mean raw imports cannot produce `ModuleNotFoundError`, but the code does not intentionally surface that type by name.

- There are **no custom dependency/import exception class definitions** matching patterns like `DependencyError`, `OptionalDependency`, `ImportError` subclasses, etc. So there is no evidence of a custom exception contract.

- Callers/tests also treat this as an `ImportError` boundary:
  - `reasons/cli.py:1891` catches `except ImportError as e`.
  - Tests such as `tests/test_cluster.py:14`, `tests/test_contradictions.py:377`, `tests/test_derive.py:1023`, `tests/test_api.py:1140`, and `tests/test_cli.py:997` catch `ImportError`, likely to skip optional-dependency scenarios.

- `pyproject.toml` defines optional extras such as `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, and `llm` under `[project.optional-dependencies]`. The install messages in the source align with these extras.

Important nuance: `ModuleNotFoundError` is a subclass of `ImportError`, so an `except ImportError` guard will catch a raw missing-module failure. However, the observed modules generally catch that failure and re-raise a plain `ImportError`. Therefore downstream code should catch `ImportError` rather than catching only `ModuleNotFoundError`. Catching only `ModuleNotFoundError` would miss the explicitly raised `ImportError` instances.

The observations are sufficient to determine the intended public behavior, though the full function bodies are not shown, so we cannot verify every optional import path line-by-line.

## Topics to Explore

- [file] `reasons/llm.py` — Inspect the provider import guards and distinguish import-time availability checks from runtime `ImportError` raises.
- [file] `reasons/cluster.py` — Confirm whether the caught `ImportError` is chained with `from e` and which cluster dependencies are guarded.
- [file] `reasons/pg.py` — Verify whether all `psycopg` import failures are converted to the explicit `ImportError` at line 92.
- [general] `optional-dependency-exception-contract` — Decide whether a custom `OptionalDependencyError` would improve clarity or whether `ImportError` is the stable API.
- [file] `tests/test_cli.py` — See how tests expect missing optional dependencies to be handled at the CLI boundary.

## Beliefs

- `optional-dependency-failures-use-ImportError` — Optional dependency modules explicitly raise `ImportError` with install instructions rather than custom exceptions.
- `no-explicit-ModuleNotFoundError-usage` — The searched codebase contains no explicit `ModuleNotFoundError` references.
- `no-custom-dependency-exception-class` — No custom dependency or optional-import exception class is defined in the observed code.
- `ImportError-guards-catch-ModuleNotFoundError` — `except ImportError` guards also catch raw `ModuleNotFoundError` because it is a subclass of `ImportError`.
- `pyproject-defines-optional-extras` — `pyproject.toml` declares optional extras such as `pg`, `cluster`, `mcp`, `api`, `vertex`, `openai`, and `llm`.
