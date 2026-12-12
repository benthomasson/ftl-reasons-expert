---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Decide between public `HAS_*_DEPS` flags (cluster-style, test-friendly) vs. lazy raise-on-use (pg/mcp style); the codebase currently has neither as a rule.

## Decision

**Standardize on lazy raise-on-use as the default rule.** Keep `_require_*()` helpers as the single enforcement point, and do **not** add new public `HAS_*_DEPS` flags. Treat `HAS_CLUSTER_DEPS` as an existing, documented compatibility exception rather than the pattern to copy.

The important nuance: `reasons/cluster.py` is already a **hybrid**, not a pure public-flag module. It exposes `HAS_CLUSTER_DEPS` at `reasons/cluster.py:16` and `:21`, but it also defines `_require_cluster_deps()` at `reasons/cluster.py:27` and calls it from `ClusterCache.__init__`, `cluster_beliefs`, `cluster_beliefs_intra`, and `list_clusters`. So the real choice is not “flag vs. lazy raise”; it is “lazy raise only” vs. “lazy raise plus a public availability flag.”

## What the codebase currently does

- `reasons/cluster.py:8-21` imports `SentenceTransformer`, `numpy`, and `KMeans` inside `try/except ImportError`, sets the names to `None` on failure, and toggles the public `HAS_CLUSTER_DEPS`.
- `reasons/cluster.py:27-32` defines `_require_cluster_deps()`, which raises an `ImportError` with the `ftl-reasons[cluster]` install hint.
- Multiple tests consume the public flag. For example:
  - `tests/test_cluster.py:12-23` imports `HAS_CLUSTER_DEPS` and builds `skip_no_cluster`.
  - `tests/test_contradictions.py:376-381`, `tests/test_derive.py:1022-1027`, `tests/test_api.py:1139-1144`, and `tests/test_cli.py:996-1001` also import or use `HAS_CLUSTER_DEPS` to gate cluster-dependent tests.
- `reasons/pg.py:10-15` catches missing `psycopg`, sets `psycopg = None`, and exposes no public `HAS_PG_DEPS`. `_require_psycopg()` at `reasons/pg.py:88-93` raises with the `psycopg[binary]>=3.1` hint, and `PgApi.__init__` calls it before use.
- `reasons/mcp_client.py:9-15` catches missing `mcp`, stores `_mcp_available` privately, and `_require_mcp()` at `reasons/mcp_client.py:18-24` raises with the `mcp>=1.0` hint. `McpBridge.__init__` calls it before use.
- `pyproject.toml:12-24` shows optional extras for `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, and `llm`, with the base `dependencies = []`.

Also note: the observation fields `lazy_dependency_errors.total_count: 0` and `test_dependency_patterns.total_count: 0` are false negatives. The visible code clearly contains `ImportError`, `pip install`, and `_require_*()` helpers in `reasons/cluster.py`, `reasons/pg.py`, and `reasons/mcp_client.py`. Do not use those zero counts as evidence.

## Why lazy raise-on-use should be the rule

| Concern | Public `HAS_*_DEPS` | Lazy raise-on-use |
|---|---|---|
| API surface | Leaks environment-specific availability as public API | Keeps dependency state private |
| Error quality | Still needs `_require_*()` for a good error | Raises at the exact feature-use site with install hint |
| Test ergonomics | Simple `skipif(not HAS_*_DEPS)` | Use `pytest.importorskip(...)` or a test-local predicate |
| Drift risk | Flag can become stale or coarsely wrong | `_require_*()` reads the actual imported state at call time |
| Consistency | Encourages a new public flag per extra | One pattern for all optional extras |

The strongest argument against making public flags the rule is that optional dependency availability is an **environment fact, not a stable public API contract**. The codebase already has many optional extras in `pyproject.toml`; adding `HAS_PG_DEPS`, `HAS_MCP_DEPS`, `HAS_API_DEPS`, etc. would create a growing public surface that most callers should not branch on. Callers should either use the feature and get a precise `ImportError`, or use a private/test-local availability check if they truly need to skip.

The strongest argument for the cluster flag is test ergonomics: five test files already gate on `HAS_CLUSTER_DEPS`. That is real and should not be ignored. The practical answer is: keep it for now, but do not generalize it.

## Recommended rule

1. **Every optional-dependency module should be import-safe.** Catch `ImportError`, assign `None` or a private sentinel, and never fail at package import time.
2. **Every feature entry point should call a private `_require_*()` helper** before using optional dependencies. `reasons/pg.py:_require_psycopg`, `reasons/mcp_client.py:_require_mcp`, and `reasons/cluster.py:_require_cluster_deps` are the right shape.
3. **Do not add new public `HAS_*_DEPS` flags.** If a caller needs capability probing, use `importlib.util.find_spec(...)` at the edge or a private helper such as `_has_cluster_deps()`.
4. **In tests, prefer `pytest.importorskip(...)`** for new optional-dependency tests. For example, use `pytest.importorskip("psycopg")` for PG tests and `pytest.importorskip("mcp")` for MCP tests.
5. **Keep `HAS_CLUSTER_DEPS` as a legacy compatibility exception** until its test consumers are migrated. If it remains, document it and ensure it stays exactly equivalent to the import-success state used by `_require_cluster_deps()`.
6. **Do not remove `_require_cluster_deps()`** even if `HAS_CLUSTER_DEPS` stays. The lazy raise is what gives users an actionable error.

## What is missing from the observations

The observations only show `cluster`, `pg`, and `mcp`. To fully enforce a rule, inspect the modules behind the other extras in `pyproject.toml:14-24`: `api`, `vertex`, `langfuse`, `openai`, and `llm`. Also inspect the PG and MCP tests to see whether they already use `pytest.importorskip` or environment-based skips. If any downstream consumer imports `HAS_CLUSTER_DEPS` as documented API, that changes the migration plan.

## Topics to Explore

- [file] `reasons/pg.py` — Compare `_require_psycopg()` and `PgApi.__init__` against the cluster hybrid pattern.
- [function] `reasons/cluster.py:_require_cluster_deps` — The central lazy check for the cluster extra and the message tested by `tests/test_cluster.py`.
- [file] `tests/test_cluster.py` — Shows the current `skipif(not HAS_CLUSTER_DEPS)` pattern and the missing-dependency error-message test.
- [general] `optional-dependency-policy` — Decide where to document the rule and enumerate all optional-extra modules from `pyproject.toml`.
- [file] `pyproject.toml` — Maps extras to packages and shows why a per-extra public flag would proliferate.

## Beliefs

- `cluster-exposes-public-deps-flag` — `reasons/cluster.py` sets `HAS_CLUSTER_DEPS` to `True`/`False` based on importing `sentence_transformers`, `numpy`, and `sklearn` at lines 16 and 21.
- `cluster-requires-lazy-check` — `ClusterCache.__init__`, `cluster_beliefs`, `cluster_beliefs_intra`, and `list_clusters` call `_require_cluster_deps()` before using optional cluster dependencies.
- `pg-uses-lazy-raise` — `reasons/pg.py` has no public `HAS_PG_DEPS`; `PgApi.__init__` calls `_require_psycopg()`, which raises an `ImportError` with the `psycopg[binary]>=3.1` install hint.
- `mcp-uses-private-availability` — `reasons/mcp_client.py` stores `_mcp_available` privately and `McpBridge.__init__` calls `_require_mcp()` before opening a session.
- `cluster-flag-consumed-by-multiple-tests` — `tests/test_cluster.py`, `tests/test_contradictions.py`, `tests/test_derive.py`, `tests/test_api.py`, and `tests/test_cli.py` import or use `HAS_CLUSTER_DEPS` to gate cluster-dependent tests.
