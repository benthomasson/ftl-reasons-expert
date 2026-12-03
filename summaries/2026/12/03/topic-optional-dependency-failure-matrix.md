---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: A written matrix of every optional extra (`mcp`, `pg`, `cluster`, `llm`, `vertex`, `langfuse`, `openai` in `pyproject.toml:10-21`) vs. where its guard fires, so the eventual helper doesn't accidentally homogenize heterogeneous cases.

# Matrix: Optional Extras vs. Where Their Guards Fire

The seven extras you named are **not** guarded the same way. There are four distinct guard archetypes in play, and `llm` isn't guarded at all — it exists only in `pyproject.toml`. Any helper that normalizes "check optional extra X" into a single function will silently break at least three of these.

## Archetype taxonomy

| Archetype | Package import behavior | Guard fires | Exception behavior | Examples |
|---|---|---|---|---|
| **Hard re-raise at import time** | `try/except ImportError: raise ImportError(...)` at module top | `import reasons.X` — before `main()` | Always raises | `mcp_server.py`, `mcp_client.py` |
| **Soft flag + lazy call-time raise** | `try: from X import Y; _HAS_X = True except: _HAS_X = False` | First call into the consumer function | Raises `ImportError` at use | `pg`, `cluster`, `vertex`, `openai`, `api` |
| **Soft flag + silent no-op** | Same soft flag, but consumer returns `None` instead of raising | First call, returns `None` | Never raises | `langfuse` |
| **Meta-extra, no code symbol** | Only in `pyproject.toml`; not referenced by name in any `.py` | — | — | `llm` |

## The matrix

| Extra | `pyproject.toml` deps | Guard site(s) | Fire when | Secondary conditions | Install hint |
|---|---|---|---|---|---|
| **`mcp`** | `mcp>=1.0` | `reasons/mcp_server.py:16-21` (raises on `FastMCP` import); `reasons/mcp_client.py:17`; also `reasons/cli.py:1713` (`except ImportError as e`) | **Module import** — the `reasons-mcp` entry point (`pyproject.toml` `[project.scripts]`, line ~27) hits this before `main()` runs | None | `"The 'mcp' package is required for the MCP server. Install with: pip install 'ftl-reasons[mcp]'"` |
| **`pg`** | `psycopg[binary]>=3.1` | `reasons/pg.py:17-19` (soft flag `psycopg = None`); `_require_psycopg()` in `reasons/pg.py` (~line 86); called from `PgApi.__init__` (~line 99) | First `PgApi(...)` construction | None | `"psycopg is required for PostgreSQL support. Install it with: pip install 'psycopg[binary]>=3.1'"` |
| **`cluster`** | `sentence-transformers>=2.2`, `scikit-learn>=1.2` | `reasons/cluster.py:13-20` (single `HAS_CLUSTER_DEPS` flag); `_require_cluster_deps()` at `reasons/cluster.py:~29-34`; invoked by `ClusterCache.__init__`, `cluster_beliefs`, `cluster_beliefs_intra`, `list_clusters` | First cluster call | **Both** packages must import — all-or-nothing bundle | `"sentence-transformers and scikit-learn are required for --cluster mode. Install them with: pip install 'ftl-reasons[cluster]'"` |
| **`llm`** | `langchain-anthropic>=0.3`, `langchain-google-vertexai>=2.0`, `langfuse>=2.0` | **None** — no `.py` file references `"llm"` as a capability | n/a | It is the union of `api` + `vertex` + `langfuse` deps | n/a |
| **`vertex`** | `langchain-google-vertexai>=2.0` | `reasons/llm.py:26-31` (soft flag `_HAS_LANGCHAIN_VERTEX`); `_invoke_api` branch `prefix == "vertex"` at `reasons/llm.py:213-222` | First `vertex:<model>` call in `invoke_model` (`reasons/llm.py:289`) | **Also** requires `GOOGLE_CLOUD_PROJECT`; missing env raises **`RuntimeError`**, not `ImportError` (`reasons/llm.py:218-222`) | `"langchain-google-vertexai is required for vertex: models. Install with: pip install 'ftl-reasons[vertex]'"` |
| **`langfuse`** | `langfuse>=2.0` | `reasons/llm.py:33-38` (soft flag `_HAS_LANGFUSE`); `_get_langfuse_handler()` at `reasons/llm.py:157-168` | First `api:` / `vertex:` call (called from `_invoke_api` at `reasons/llm.py:234`) | **Also** requires `LANGFUSE_PUBLIC_KEY` (`reasons/llm.py:163`); missing → returns `None` | None — **silently disabled** |
| **`openai`** | `openai>=1.0` | `reasons/llm.py:40-45` (soft flag `_HAS_OPENAI`); `_invoke_openai` at `reasons/llm.py:251-255` | First `openai:<model>` call in `invoke_model` (`reasons/llm.py:292`) | None | `"openai is required for openai: models. Install with: pip install 'ftl-reasons[openai]'"` |

### Bonus row (`api`, adjacent to `llm`, not in your list)

| Extra | `pyproject.toml` deps | Guard site(s) | Fire when | Install hint |
|---|---|---|---|---|
| **`api`** | `langchain-anthropic>=0.3` | `reasons/llm.py:20-23` (soft flag `_HAS_LANGCHAIN_ANTHROPIC`); `_invoke_api` branch `prefix == "api"` at `reasons/llm.py:204-209` | First `api:<model>` call | `"langchain-anthropic is required for api: models. Install with: pip install 'ftl-reasons[api]'"` |

## Why the helper cannot homogenize these

The heterogeneity you flagged lives in five different axes. Capture each axis in the table, not in a single `require_extra("x")` function:

1. **Fire time differs.** `mcp` is the only extra whose guard fires at *module import*. `pg`, `cluster`, `vertex`, `openai`, `api`, and `langfuse` all defer until the first call to their consumer function. A helper that eagerly `import` the guarded module to check availability will accidentally convert `pg`/`cluster`/`llm-*` from lazy to eager — that's exactly the regression `tests/test_pg_dispatch.py:43,59,85` is watching (it uses `subprocess` and rebuilds `env` with `__import__("os")` to observe dispatch behavior in a fresh interpreter).

2. **Exception type differs.** `vertex`'s missing env var raises **`RuntimeError`** (`reasons/llm.py:218-222`), not `ImportError`. Any helper that catches `ImportError` to detect "extra missing" will misclassify this.

3. **Failure mode differs.** `langfuse` **never raises** — `_get_langfuse_handler` returns `None` and the API call proceeds without tracing (`reasons/llm.py:157-168`). Treating it like `vertex` turns optional telemetry into a hard failure. Also note `_langfuse_checked` caches the decision (`reasons/llm.py:159-161`), so a helper that reads `_langfuse_handler` *before* the first API call will see `None` regardless of install state.

4. **Cardinality differs.** `pg` is one package (plus `psycopg.rows` from the same distribution). `cluster` is a **two-package bundle** behind a single `HAS_CLUSTER_DEPS` flag (`reasons/cluster.py:13-20`) — all-or-nothing, and the install hint names both. `llm` is a **three-package aggregate** with **no code reference at all**. A helper that keys off `extras` names must map `llm → {api, vertex, langfuse}` explicitly, because neither `_HAS_LANGCHAIN_ANTHROPIC` nor `_HAS_LANGFUSE` nor `_HAS_LANGCHAIN_VERTEX` knows it came from `llm`.

5. **Secondary gating differs.** `vertex` additionally gates on `GOOGLE_CLOUD_PROJECT`; `langfuse` additionally gates on `LANGFUSE_PUBLIC_KEY`. `pg`, `cluster`, `openai`, and `mcp` have no secondary gate. So "is the extra installed?" and "is the extra *usable*?" are distinct questions for two of the seven.

6. **Consumers are not in the same place.** `mcp` guards sit in dedicated modules (`mcp_server.py`, `mcp_client.py`) plus a CLI dispatch site (`reasons/cli.py:1713`). The `llm`-family guards all live in `reasons/llm.py` and are triggered by prefix routing in `invoke_model` (`reasons/llm.py:285-292`). `pg` and `cluster` are called from CLI dispatch paths.

7. **Tracing scope is asymmetric.** `langfuse` is consulted **only** inside `_invoke_api` (`reasons/llm.py:234`). The `openai:` path in `_invoke_openai` (`reasons/llm.py:249-268`) does not attach a Langfuse handler. Installing `ftl-reasons[llm]` (which includes `langfuse`) does not give you tracing on `openai:<model>` — you'd also need `openai` and would still get no handler.

8. **`test` / `test-pg` are also extras.** They appear in `[project.optional-dependencies]` (`pyproject.toml:14-16`) but are test-only and not in your list. A helper that enumerates `project.optional-dependencies` directly will include them; exclude them explicitly.

## Suggested shape for the eventual helper

A table (or list of dataclasses) keyed by extra, with fields mirroring the columns above:

```
Extra(name, deps, guard_sites, archetype, fire_time,
      exception_type, secondary_env_var, install_hint, meta_of)
```

Where:
- `llm` is the only entry with `meta_of = {"api", "vertex", "langfuse"}` and `exception_type = None`.
- `langfuse` is the only entry with `exception_type = SilentNoOp` and `secondary_env_var = "LANGFUSE_PUBLIC_KEY"`.
- `vertex` is the only entry with `secondary_env_var = "GOOGLE_CLOUD_PROJECT"` and `exception_type = RuntimeError` for that secondary path.
- `cluster` is the only entry with `len(deps) > 1` and a single flag.
- `mcp` is the only entry with `fire_time = ImportTime`.

If you collapse any of these rows, you'll lose the fact that `tests/test_pg_dispatch.py` exercises dispatch, that `tests/test_cluster.py:14` and `tests/test_derive.py:1023` skip on the cluster guard, that `tests/test_contradictions.py:377` and `tests/test_api.py:1085` skip on provider guards, and that `tests/test_cli.py:995` skips on a CLI-level guard. Those test sites document the actual expected semantics per extra.

## Topics to Explore

- [file] `reasons/llm.py` — Read `_get_langfuse_handler` (157-168), `_invoke_api` (200-241), `_invoke_openai` (249-268), and `invoke_model` (280-320) as one flow; the four soft flags (`_HAS_LANGCHAIN_ANTHROPIC`, `_HAS_LANGCHAIN_VERTEX`, `_HAS_LANGFUSE`, `_HAS_OPENAI`) are consumed here.
- [file] `reasons/mcp_client.py` — The full file (only ~17 lines observed) is the counterpart to `mcp_server.py`; confirm whether its guard is also a hard re-raise and whether the install hint matches.
- [function] `reasons/pg.py:_require_psycopg` — The canonical example of the "soft flag + lazy call-time raise" pattern; contrast with `reasons/cluster.py:_require_cluster_deps` to see where the bundle-vs-single-package difference lives.
- [file] `tests/test_pg_dispatch.py` — The three `__import__("os")` matches (lines 43, 59, 85) are the only dynamic-import test sites; they demonstrate that `pg`'s usability is dispatch-dependent and cannot be checked in-process.
- [general] `optional-extra-matrix-helper` — Design the table-driven helper so that adding a new extra forces the author to declare `fire_time`, `exception_type`, `secondary_env_var`, and `meta_of` explicitly.

## Beliefs

- `mcp-extra-requires-import-time-guard` — Importing `reasons.mcp_server` raises `ImportError` immediately if `mcp` is absent (module-level re-raise at `reasons/mcp_server.py:16-21`), so the `reasons-mcp` entry point fails before `main()` runs.
- `pg-cluster-vertex-openai-use-lazy-call-time-raise` — These four extras set a soft `HAS_*`/`_HAS_*` flag at import and only raise `ImportError` from a `_require_*` / `_invoke_*` function at first use.
- `langfuse-guard-is-silent-no-op` — `_get_langfuse_handler` returns `None` when the `langfuse` package is missing or `LANGFUSE_PUBLIC_KEY` is unset, and never raises (`reasons/llm.py:157-168`).
- `llm-extra-has-no-code-symbol` — The `llm` extra is a pure meta-extra (union of `api`, `vertex`, `langfuse` deps) and no `.py` file references `"llm"` as an optional capability.
- `vertex-extra-has-secondary-runtimeerror` — For `vertex:<model>`, missing `GOOGLE_CLOUD_PROJECT` raises `RuntimeError`, not `ImportError`, so an `except ImportError`-only helper will misclassify that failure (`reasons/llm.py:218-222`).
- `cluster-extra-is-all-or-nothing-bundle` — `HAS_CLUSTER_DEPS` is `True` only if both `sentence_transformers` and `sklearn` import, so `cluster` behaves as a single composite extra (`reasons/cluster.py:13-20`).
