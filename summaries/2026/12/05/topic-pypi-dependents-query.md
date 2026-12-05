---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Query pypi.org/project/ftl-reasons and libraries.io for reverse dependencies to count downstream consumers of the shim.

# Query "pypi.org/project/ftl-reasons" and libraries.io for reverse dependencies

## What the query asks for

The described task is an **outward-facing research/measurement step**: hit PyPI's project page (and/or JSON API) plus libraries.io's reverse-dependency endpoint, then tally how many packages depend on (or otherwise consume) the `ftl-reasons` shim. In many repos this lives as a script under `scripts/`, a CI job, or a maintenance CLI subcommand.

## What the observations actually show

**The codebase contains no implementation of this query.** Every pattern probe returned zero matches:

| Probe | Pattern | Matches | Total |
|---|---|---|---|
| Package references | `ftl-reasons` | none | 0 |
| Shim references | `shim` | none | 0 |
| External dependency services | `pypi\|libraries\.io\|downstream\|reverse[ _-]?depend` | none | 0 |

So there is:
- **No HTTP client** (`requests`, `httpx`, `urllib`) referenced anywhere in the captured files.
- **No CLI subcommand** for "reverse deps" — `README.md` lines listing `reasons init`, `add`, `retract`, `assert`, `status`, `show`, `explain`, `challenge`, `defend`, `nogood`, `trace`, `hash-sources`, `propagate`, `log`, `search`, `list`, `import-beliefs`, `export`, `export-markdown`, `check-stale`, `compact` (see the "Commands" table in `README.md`) do **not** include a dependency-audit command.
- **No project metadata hints** — `pyproject.toml` declares `dependencies = []` (line 12) and only test/pg/cluster/mcp/api/vertex/langfuse/openai/llm extras; there is no `httpx`/`requests` extra, and no `[project.urls]` block that would typically hold a libraries.io or PyPI badge reference.
- **The only literal occurrence of `ftl-reasons`** is `[project].name` in `pyproject.toml` (line 5). It is the *distribution* name — nothing in Python source refers to it.
- **The "shim" question is ambiguous.** The closest thing to a shim in the codebase is `reasons_lib/__init__.py` (3 lines), which is a pure re-export:

  ```python
  from reasons import *  # noqa: F401,F403
  ```

  That is a compatibility *namespace shim* for the `reasons` package, not a network shim. Nothing here consumes PyPI or libraries.io.

## What "count downstream consumers" would require

For this feature to exist, the repo would need (and currently lacks) at least:

1. **A network layer** — an API client for `https://pypi.org/pypi/ftl-reasons/json` (which exposes `releases` and, for some projects, `dependents`) and for `https://libraries.io/api/pypi/ftl-reasons/dependents?api_key=…`.
2. **Credentials handling** — libraries.io requires an API key; there is no config file, env var, or secret reference in `pyproject.toml`, `README.md`, `reasons/__init__.py`, or `reasons_lib/__init__.py`.
3. **A CLI surface** — likely a new subcommand such as `reasons audit-dependents`, which does not appear in the `README.md` command table.
4. **Caching/rate-limit logic** — libraries.io rate-limits unauthenticated calls; nothing like this exists.
5. **JSON output schema** — the existing `reasons export` writes the belief network as JSON (`reasons/cli.py:main` in `[project.scripts]`), but there is no downstream-consumer schema.

## Why the answer is "not implemented"

The `reasons/__init__.py` module (lines 1–58) defines only dataclasses `Justification`, `Node`, and `Nogood` — the domain model of a truth-maintenance network. The README describes the same TMS semantics (Doyle 1979, dependency-directed backtracking, outlist non-monotonicity). There is no code path, symbol, or subcommand anywhere in the observed files that performs an outbound HTTP request to PyPI or libraries.io. The pattern probes confirm this: zero matches across all three searches.

**Conclusion:** the activity described by the query is an *idea for a tool*, not something currently wired into `ftl-reasons`. Measuring downstream consumers would be a new script + new CLI subcommand + new optional dependency (`httpx`), plus a libraries.io API key. The `reasons_lib` package (`reasons_lib/__init__.py`) is the closest thing to a "shim" in this repo, but no code counts its consumers.

## Topics to Explore

- [file] `pyproject.toml` — Confirm the absence of any `httpx`/`requests` dependency and any `[project.urls]` badges that would point at PyPI/libraries.io; this is where a new network dependency and URL metadata would be added.
- [function] `reasons/cli.py:main` — The actual CLI entry point referenced by `[project.scripts]`; a reverse-dependency subcommand would have to be added here.
- [file] `reasons_lib/__init__.py` — The 3-line re-export that is the only plausible "shim" in the repo; verify whether its consumers are what the query is trying to count.
- [general] `libraries-io-api-key-management` — Where a secret/config would live, and why the current `pyproject.toml` has no `[tool.*]` section to hold it.
- [general] `pypi-json-api-dependents-field` — Whether PyPI's `/pypi/<name>/json` even exposes reverse-dependency data, which determines whether libraries.io is required at all.

## Beliefs

- `ftl-reasons-is-distribution-name-only` — The string `ftl-reasons` appears exactly once in the codebase, as `[project].name` in `pyproject.toml` line 5; no Python module references it.
- `reasons-lib-is-a-reexport-shim` — `reasons_lib/__init__.py` contains only `from reasons import *  # noqa: F401,F403`, making it a pure namespace shim over `reasons`.
- `ftl-reasons-has-no-runtime-dependencies` — `pyproject.toml` line 12 declares `dependencies = []`; all third-party packages are confined to optional extras.
- `missing-http-client-is-a-blocker` — No `requests`, `httpx`, or `urllib` reference exists in the observed files, so PyPI/libraries.io queries cannot be issued by current code.
- `missing-cli-subcommand-is-a-blocker` — The `[project.scripts]` entries (line 32–33) and the README command table expose no reverse-dependency audit command.
