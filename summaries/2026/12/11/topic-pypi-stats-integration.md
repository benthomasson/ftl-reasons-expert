---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Where an external install-count fetch would have to live, since no module currently owns distribution metrics

## Where an external install-count fetch would have to live

### The problem in one sentence

Nothing in the code owns "distribution metrics." The word "stats" in the codebase refers only to clustering/prompt stats (`cluster_stats`, `agents_stats`), and the only external-network module is dedicated to HuggingFace. So a PyPI install-count fetch has to be **introduced from scratch** rather than bolted onto an existing owner.

### What currently exists (and why none of it qualifies)

| Candidate | Why it does *not* own install metrics |
|---|---|
| `reasons/cluster.py` (`cluster_stats`, lines 30–159) | Stats here are embedding-cluster results, not distribution/downloads. |
| `reasons/derive.py` (`agents_stats`, `cluster_stats`, lines 104–588) | These are prompt-injection stats, not package metrics. |
| `reasons/network.py` | Pure in-memory dependency graph; no I/O beyond Merkle hashing. |
| `reasons/metadata.py` | Knows the *package identity* but performs **no network I/O** (see below). |

### The three pieces that would have to be wired together

#### 1. New fetch module — closest pattern to copy is `reasons/hf.py`

`reasons/hf.py` is the *only* module in the observations that performs external HTTP fetches, and it does so with stdlib `urllib.request` (not `requests`):

- Imports at `reasons/hf.py:1–5`: `Request`, `urlopen`, `HTTPError`.
- `reasons/hf.py:download_network` (lines ~67–100) shows the canonical pattern: build a `Request`, call `urlopen(req, timeout=30)`, catch `HTTPError` per-status-code, decode to UTF-8.
- `reasons/hf.py:_resolve_token` (lines 14–28) shows the cache-dir convention, though it is HF-specific (`~/.cache/huggingface/token`).

A new module — e.g. `reasons/metrics.py` or `reasons/stats.py` — would be the natural owner. It would:

- Follow the `download_network` fetch pattern (timeout, `HTTPError` branches).
- Resolve the project name from `pyproject.toml:6` (`name = "ftl-reasons"`) or from `importlib.metadata`, mirroring `reasons/metadata.py:_get_generator` (lines 13–19), which already calls `version("ftl-reasons")`.
- Ideally cache results locally (there is no existing app-data cache dir convention in the observations — see "What's missing").

#### 2. Package identity — already resolved in `reasons/metadata.py`, but that module should stay pure

`reasons/metadata.py:_get_generator` (lines 13–19) is the only place that already knows the distribution name:

```python
from importlib.metadata import version
v = version("ftl-reasons")
```

`build_meta` (lines 22–56) is described in the docstring as the "single source of truth for field names and the generator string" used by JSON export, markdown export, and SQLite/PostgreSQL storage. **Adding a network call here is tempting but wrong**: it would inject fetch latency and failure modes into every export and every DB write. Reuse the `importlib.metadata` resolution, not `build_meta` itself.

#### 3. Exposure layers — `reasons/api.py` + `reasons/cli.py`

- `reasons/api.py` (lines 1–15 imports; `_with_network` context manager at ~112–170) is the functional façade the CLI and any other caller uses. It already exports functions like `init_db`, `list_namespaces`, `ensure_namespace` that return JSON-serializable dicts. A new function (`get_install_stats(...)` returning `{"total": int, "by_version": {...}, "source": "pypistats"}`) fits this contract. Note: since it doesn't need a `Network`, it should *not* use `_with_network`; it just needs the dispatch/mockable shape that `_pg_dispatch` uses at `reasons/api.py:~215`.
- `reasons/cli.py` (lines 1–300) already imports `_pkg_version` from `importlib.metadata` at line 12 — precedent for package-identity access at the CLI layer. A `cmd_stats` / `cmd_metrics` function taking `argparse.Namespace` and calling the new `api.*` function follows the existing `cmd_*` convention. Subparsers are registered in the same file (not shown, but the `cmd_*` pattern is consistent).
- `pyproject.toml` `[project.scripts]` (lines 30–32) defines `reasons = "reasons.cli:main"`, so any new subcommand lands on the existing binary.

#### 4. Dependency declaration — likely none needed

`pyproject.toml:10` has `dependencies = []`. Since `reasons/hf.py` already fetches over stdlib `urllib.request`, a new metrics module can do the same without touching `[project.optional-dependencies]` (lines 13–23). Only if you chose `requests`/`httpx` would you add a new extra or base dependency here.

### Recommended placement (concrete)

1. **`reasons/metrics.py`** — new module; owns the fetch, the project name resolution (`ftl-reasons`), and a local cache. Patterned after `reasons/hf.py:download_network`.
2. **`reasons/api.py`** — add `get_install_stats(...)` returning a dict, in the same style as `init_db` / `list_namespaces`.
3. **`reasons/cli.py`** — add `cmd_stats(args)` and register a subparser; reuse `_pkg_version` from `importlib.metadata` as the identity source.
4. **`reasons/metadata.py:build_meta`** — do **not** call the fetch here; instead, allow callers to pass `install_stats` into `build_meta` if exports ever need to carry it, keeping the function pure and offline.

### What's missing from the observations

- **No cache-directory convention** at app level (only `~/.cache/huggingface/token` inside `hf.py:24`). You'll need to pick one (`~/.cache/ftl-reasons/` or similar) and document it.
- **No evidence** of a `reasons/metrics.py`/`reasons/stats.py` file, a `cmd_stats`/`cmd_metrics` symbol, or a README badge — the search for `badge|pypi|pypistats` returned no matches, confirming there is no existing source of truth to hook into.
- **No `argparse` subparser registration** visible in the 300-line `cli.py` slice, so the exact insertion point for a new subcommand is not in the observations.

## Topics to Explore

- [file] `reasons/hf.py:download_network` — Concrete stdlib `urllib.request` fetch pattern (timeout, `HTTPError` branches) to copy for a PyPI/PyPIStats call.
- [file] `reasons/metadata.py:_get_generator` — The only place currently resolving the `ftl-reasons` distribution name via `importlib.metadata`.
- [file] `reasons/api.py` — Functional façade contract (dict returns, `_pg_dispatch`, `_with_network`) that a new `get_install_stats` should match.
- [file] `reasons/cli.py` — Where `cmd_*` handlers and subparsers live; the insertion point for a `reasons stats` command.
- [file] `pyproject.toml` — Where package name, version, and any HTTP dependency would be declared.

## Beliefs

- `no-module-owns-distribution-metrics` — Searching `install|download|metric|distribution|pypistats|badge|stats` across `reasons/` yields only cluster/agent stats and install instructions; no module fetches distribution metrics.
- `hf-module-owns-external-network-fetch` — `reasons/hf.py:download_network` is the only observed external HTTP fetch and uses stdlib `urllib.request` with `timeout=30` and per-status `HTTPError` handling.
- `metadata-resolves-distribution-name` — `reasons/metadata.py:_get_generator` resolves the package identity via `importlib.metadata.version("ftl-reasons")`; `build_meta` is documented as offline and side-effect-free.
- `api-functions-return-dicts` — `reasons/api.py` functions (`init_db`, `list_namespaces`, `ensure_namespace`) return JSON-serializable dicts, the contract a `get_install_stats` function should follow.
- `cli-exposes-api-via-cmd-functions` — `reasons/cli.py` is described as "thin wrappers around reasons.api," implemented as `cmd_*` handlers registered on the `reasons` entry point from `pyproject.toml` `[project.scripts]`.
