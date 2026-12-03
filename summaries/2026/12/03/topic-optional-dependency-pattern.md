---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Compare the `HAS_*_DEPS` soft-import pattern here with the rest of `ftl-reasons` to see if it's used consistently across optional subsystems.

## Summary

**The `HAS_*_DEPS` pattern is not used consistently.** `HAS_CLUSTER_DEPS` is the *only* symbol matching `HAS_[A-Z0-9_]*_DEPS` in the source tree (all 19 matches are in `reasons/cluster.py` or its tests). The other optional subsystems in `ftl-reasons` use at least **two different soft-import conventions**, and none of them expose a public uppercase capability flag.

## Subsystem-by-subsystem comparison

### `reasons/cluster.py` — the pattern in question
- Lines 16 / 21: `HAS_CLUSTER_DEPS = True` / `= False` wrapping `except ImportError:` at line 17.
- Line 27: `if not HAS_CLUSTER_DEPS:` — the *only* `if not HAS_` in the codebase (per `has_deps_usage_checks`).
- The flag is **public**: exported and imported by 5 test files (`test_cluster.py:12`, `test_contradictions.py:376`, `test_derive.py:1022`, `test_api.py:1084`, `test_cli.py:994`) to drive `@pytest.mark.skipif` / `pytest.raises` guards.

### `reasons/llm.py` — private, per-dependency flags
- Four **underscore-prefixed** booleans: `_HAS_LANGCHAIN_ANTHROPIC` (line 22), `_HAS_LANGCHAIN_VERTEX` (line 29), `_HAS_LANGFUSE` (line 36), `_HAS_OPENAI` (line 43).
- Granularity differs: cluster has one aggregate flag; llm has one flag *per provider*.
- No test imports these; there is no equivalent skipif contract.

### `reasons/mcp_client.py` — lowercase flag + raise-on-use
- `_mcp_available = True/False` around `except ImportError:` at line 17.
- No `if not _mcp_available` at module top; instead `_require_mcp()` raises `ImportError` with an install hint.
- `reasons/mcp_server.py:17` mirrors the same shape (no public flag).

### `reasons/pg.py` — `None` sentinel + raise-on-use
- Line 18: `except ImportError:` sets `psycopg = None`.
- No boolean flag at all; failure is deferred to `_require_psycopg()` inside `PgApi.__init__`.
- This is the most divergent from cluster's "check once at module import, then branch at call sites".

### `reasons/hf.py` and `reasons/network.py` — no optional imports
- `hf.py` uses only stdlib (`urllib.request`, `json`, `pathlib`); `network.py` has no third-party imports. There is nothing to guard.

### `reasons/cli.py:1713` — localized guard, not a module pattern
- `except ImportError as e:` here is one-off CLI error handling, not a reusable soft-import flag.

## Verdict on consistency

Three conventions coexist in `ftl-reasons`:

| Convention | Files | Public? | Failure model |
|---|---|---|---|
| Public `HAS_*_DEPS` flag + call-site check | `cluster.py` only | Yes (test-importable) | Skip / graceful |
| Private `_HAS_*` per-dep flags | `llm.py` only | No | Inline branch |
| Sentinel + `_require_*()` raise-on-use | `mcp_client.py`, `mcp_server.py`, `pg.py` | No | Raise `ImportError` at first use |

Even within category 3 the naming is inconsistent: `_mcp_available` (boolean) vs. `psycopg = None` (sentinel). So treating `HAS_CLUSTER_DEPS` as the "house style" would be inaccurate — the newer optional subsystems (`pg`, `mcp`) actually favor **private state + raise-on-use**, and `llm` favors **private per-dependency flags**. The `HAS_*_DEPS` idiom is effectively a cluster-only convention, exported primarily so test suites can conditionally skip.

## Topics to Explore

- [file] `reasons/mcp_server.py` — Confirm whether its availability flag uses the same `_mcp_available` name as `mcp_client.py` or a third naming style.
- [function] `reasons/pg.py:_require_psycopg` — The canonical "raise with install hint" pattern, a candidate to standardize across optional subsystems.
- [general] `optional-dependency-policy` — Decide between public `HAS_*_DEPS` flags (cluster-style, test-friendly) vs. lazy raise-on-use (pg/mcp style); the codebase currently has neither as a rule.
- [file] `tests/test_cluster.py` — The only place tests import an optional-dependency flag; likely the template if the project standardizes on `HAS_*_DEPS`.
- [general] `pyproject-optional-extras` — Check how `psycopg`, `mcp`, and langchain are declared as extras — not covered by the observations, but it constrains which convention is viable.

## Beliefs

- `cluster-is-sole-has-deps-user` — `HAS_CLUSTER_DEPS` (`reasons/cluster.py:16,21`) is the only `HAS_*_DEPS` symbol in the entire source tree.
- `llm-uses-private-flags` — `reasons/llm.py` exposes four underscore-prefixed per-dependency flags and no aggregate `HAS_*_DEPS` flag.
- `mcp-client-raises-on-use` — `reasons/mcp_client.py:17` records availability in `_mcp_available`, but failures surface only via `_require_mcp()` raising `ImportError`.
- `pg-uses-none-sentinel` — `reasons/pg.py:18` sets `psycopg = None` and defers failure to `_require_psycopg()` inside `PgApi.__init__`, with no boolean flag.
- `cluster-flag-enables-test-skipif` — Five test files (`test_cluster.py`, `test_contradictions.py`, `test_derive.py`, `test_api.py`, `test_cli.py`) import `HAS_CLUSTER_DEPS` specifically to gate `skipif` / `pytest.raises` on the cluster feature.
