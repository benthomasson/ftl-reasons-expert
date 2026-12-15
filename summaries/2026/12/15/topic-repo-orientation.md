---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Read `README.md`, `CLAUDE.md`, `pyproject.toml`, and resolve the `reasons` vs `reasons_lib` duplication before diving in.

# Reading Order & Resolving `reasons` vs `reasons_lib`

Before touching the implementation, the three files give you (a) the domain model, (b) the map of the codebase, and (c) the packaging contract. They also settle the `reasons`/`reasons_lib` question definitively.

## 1. `README.md` — the domain model

Read first because it establishes the vocabulary you'll see everywhere in the code. The mental model:

- **Nodes** carry an `IN`/`OUT` truth value; **premises** are nodes with no justifications and are IN by default.
- **Justifications** are typed `SL` (support list) or `CP` (conditional proof). A node is IN if **any** justification is valid.
  - SL: all `inlist` antecedents IN **and** all `outlist` nodes OUT.
  - The `outlist` is what makes the system non-monotonic ("believe X unless Y").
- **Retraction cascades** propagate OUT-state to dependents whose justifications become invalid; **restoration** recomputes them automatically, without rederivation (because retracted nodes stay in the DB).
- **Nogoods** capture contradictions and trigger **dependency-directed backtracking** to retract the *responsible premise* using entrenchment scoring — not just any node.
- **Dialectical** commands `challenge` / `defend` are the user-facing face of the outlist mechanism.

The full CLI surface is enumerated in the "Commands" table (`add`, `retract`, `assert`, `nogood`, `challenge`, `defend`, `trace`, `explain`, `import-beliefs`, `check-stale`, `compact`, `similar`, …). `reasons add ID "text" --sl a,b` and `--unless y` are the two forms you'll see most in tests.

Distribution name vs import name is a gotcha worth registering now: `pip install ftl-reasons` installs the package, but you `import reasons`.

## 2. `CLAUDE.md` — the codebase map (and the source of truth for the shim)

This is the more load-bearing file for a newcomer. It declares:

```
reasons/                # importable as `import reasons` (also aliased as reasons_lib for backwards compat)
  __init__.py         # Node, Justification, Nogood dataclasses
  network.py          # Network class — dependency graph + propagation + dialectical
  api.py              # Functional Python API (returns dicts, for CLI + LangGraph)
  storage.py          # SQLite persistence
  cli.py              # CLI entry point
  ...
reasons_lib/            # backwards-compat shim — re-exports from reasons/
```

One-line purposes per module + a `tests/` layout (test file → feature) + 211 tests. Design decisions at the bottom are unusually useful:

- SQLite (not markdown) so propagation cascades are **ACID**.
- No `STALE` truth value — staleness causes retraction; the only states are `IN`/`OUT`.
- BFS propagation.
- Tool name "reasons" was chosen over "rms" because of a 5pp accuracy improvement in an ablation — that's *why* the old name survives as `reasons_lib`.

⚠️ The phrase **"also aliased as `reasons_lib`"** is imprecise. It's not an `import reasons as reasons_lib` alias — there is an actual package directory. The next section shows what it really is.

## 3. `pyproject.toml` — the packaging contract

- `name = "ftl-reasons"`, `version = "0.59.0"`, `requires-python = ">=3.10"` (matches the `list[str]` / `int | None` annotations in `reasons/__init__.py`).
- **`dependencies = []`** — the core is stdlib-only. Everything heavy (psycopg, sentence-transformers, mcp, langchain-anthropic, vertex, langfuse, openai) is an optional extra. If you can run `init`/`add`/`retract` without installing anything but `ftl-reasons`, that's by design.
- Two entry points:
  - `reasons = "reasons.cli:main"`
  - `reasons-mcp = "reasons.mcp_server:main"`
- **It ships both packages**: `[tool.setuptools] packages = ["reasons", "reasons_lib"]`.
- Pytest is scoped to `tests`.

## 4. Resolving `reasons` vs `reasons_lib` — it's a one-way shim, not duplication

The search of `(from|import)\s+reasons(_lib)?\b` returned **304 matches**, but the distribution is decisive:

**All `reasons_lib/*.py` files are 2–3 lines. Nothing else.**

- `reasons_lib/__init__.py` (3 lines): docstring + `from reasons import *`
- `reasons_lib/api.py` (2 lines): `from reasons.api import *`
- `reasons_lib/cli.py` (2 lines): `from reasons.cli import *`
- `reasons_lib/ask.py`, `build_wiki.py`, `check_stale.py`, `cluster.py`, `compact.py`, `contradictions.py`, `derive.py`, `export_card.py`, `export_markdown.py`, `hf.py`, `import_agent.py` — same pattern, docstring + `*`.

**The only real imports inside the codebase are in `reasons/`:**

- `reasons/mcp_server.py:23` — `from reasons import api`
- `reasons/pg.py:943` — `from reasons.api import _STOP_WORDS`
- `reasons/pg.py:1324` — `from reasons.api import _TOPIC_STOP_WORDS`
- `reasons/cli.py` — a from-import of `api` (recorded with `module: ""`, which is a **relative** import, i.e. `from . import api`).

**Zero imports from `reasons_lib` anywhere in the codebase.**

Conclusion:

1. **`reasons/` is canonical. `reasons_lib/` is a compatibility layer only.** The dependency is one-way: `reasons_lib → reasons`. There is no cycle.
2. **Do not edit `reasons_lib/`** — fixes go into `reasons/` and the shim forwards them.
3. **When you add a new module `reasons/foo.py`** that was previously reachable under the old name, you must add a matching `reasons_lib/foo.py` two-liner, or legacy callers import-breaking. (This is the maintenance cost of the shim; the shim exists precisely so `import reasons_lib.api` still resolves to `reasons.api`.)
4. **`from reasons.X import *` will not re-export underscore names.** Both `_STOP_WORDS` and `_TOPIC_STOP_WORDS` used at `reasons/pg.py:943,1324` are private — fine internally, but a `from reasons_lib.api import _STOP_WORDS` under the old name would fail. Worth a mental note if you see a private-symbol import at a legacy boundary.
5. **`reasons/cli.py` cannot reach into `reasons_lib`** — the shim only re-exports public names, and `reasons_lib/cli.py` does `from reasons.cli import *`, so `reasons_lib.cli.main` is the same object as `reasons.cli.main`. Live aliasing, not a copy.
6. **`pyproject.toml` packages the shim deliberately** via `packages = ["reasons", "reasons_lib"]`. Don't remove `reasons_lib` from that list without a coordinated deprecation.

So the "duplication" is a **naming rename captured in the packaging**: the project used to be `rms` → rename to `reasons` → old import path preserved as a shim package. The 304 search hits look scary, but ~300 of them are just the shims.

## 5. What you can't determine from the observations

- Lines 200–244 of `README.md` (44 lines on `similar`, `compact`, env vars) — you'll want those when you touch embeddings.
- The actual **contents** of `reasons/api.py` — the functional API that `cli.py` and `mcp_server.py` both call. This is the real seam between CLI and logic, and the shims exist to forward it.
- Whether `reasons/*.py` modules define `__all__`. If they don't, `from reasons.X import *` (used by the shims) exports the public names by default — usually fine, but relevant if any module has an overloaded name.
- Who **still imports `reasons_lib`** — the shim's lifetime depends entirely on that, and the pinned `0.59.0` won't tell you.

## Topics to Explore

- [file] `reasons/api.py` — The functional API returning dicts; `cli.py`, `mcp_server.py`, and `pg.py` all depend on it, so it's the real integration seam.
- [function] `reasons/cli.py:main` — Parses the entire command surface (`--sl`, `--unless`, `--cp`, `--show-out`, `--budget`) and dispatches into `api`; reading it gives you the exact translation from CLI flags to network operations.
- [file] `reasons/network.py` — The `Network` class: system of record for propagation (BFS), cascades, and dialectical challenge/defend; test coverage is described in `tests/test_network.py` and `tests/test_dialectical.py`.
- [file] `reasons/storage.py` — SQLite schema and transaction boundaries; important because cascades are ACID per `CLAUDE.md`'s design decisions.
- [general] `reasons-lib-deprecation-policy` — The shim ships in 0.59.0; decide when (or whether) `reasons_lib` should be retired, given that adding modules to `reasons/` silently requires matching shim files.

## Beliefs

- `reasons-lib-is-a-shim` — `reasons_lib/` contains only 2–3 line forwarding modules (`from reasons.X import *`); no implementation lives there.
- `reasons-package-is-canonical` — The `reasons_lib → reasons` dependency is one-way; no file under `reasons/` imports from `reasons_lib/`.
- `reasons-ships-both-packages` — `pyproject.toml` hard-codes `packages = ["reasons", "reasons_lib"]`, so the shim is a shipped artifact, not a dev-only convenience.
- `reasons-core-has-zero-runtime-deps` — `dependencies = []` in `pyproject.toml`; psycopg, mcp, sentence-transformers, langchain, openai, etc. are all optional extras.
- `reasons-cli-depends-on-api` — `reasons/cli.py` contains a from-import of `api` (recorded with `module: ""`, i.e. a relative import), confirming the CLI is a thin adapter over `reasons/api.py`.
- `reasons-lib-cli-re-exports-main` — `reasons_lib/cli.py` line 2 is `from reasons.cli import *`, so `reasons_lib.cli.main` and `reasons.cli.main` resolve to the same object.
