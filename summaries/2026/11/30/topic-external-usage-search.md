---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Search GitHub and package-registry dependents for `import reasons_lib` / `from reasons_lib`.

## What this task actually asks

You want to find **external consumers** of this project's importable module `reasons_lib` — i.e., code on GitHub that does `import reasons_lib` / `from reasons_lib import ...`, plus package-registry metadata showing which distributions depend on this project. The point is impact analysis: if `reasons_lib` is renamed, moved, or has a breaking `__init__`/`api` change, who breaks?

The observations give you **source-side facts** about the project, but **no actual GitHub/registry results**. So below I'll (a) state what the repo evidence does and doesn't establish, and (b) lay out the search that still needs to be run.

## What the repo evidence establishes

**`reasons_lib` is a shipped top-level package.** In `pyproject.toml` (`.forge` metadata, "project_metadata" block):

```toml
[project]
name = "ftl-reasons"
version = "0.58.0"
...
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"

[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

So the wheel contains two top-level import roots, `reasons` and `reasons_lib`. That means `reasons_lib` is a **public import surface** — anyone doing `pip install ftl-reasons` can `import reasons_lib`. The doc tree agrees: `.forge/proposed-entries.json` lists 13 `reasons_lib-*` entry files, including `reasons_lib-__init__.md`, `reasons_lib-api.md`, `reasons_lib-cli.md`, `reasons_lib-compact.md`, `reasons_lib-derive.md`, `reasons_lib-import_agent.md`, `reasons_lib-network*.md`, and `reasons_lib-storage.md`.

**The distribution name and the import name diverge.** This is the single most important operational fact for this task:

| What you search for | Where | Value |
|---|---|---|
| Import statement | GitHub code search, grep.app, Sourcegraph | `reasons_lib` |
| Distribution requirement | PyPI / deps.dev / libraries.io / lockfiles | `ftl-reasons` |

Searching a registry for `reasons_lib` finds nothing; searching GitHub for `ftl-reasons` finds only `requirements.txt`/`pyproject.toml` pins, not imports. You need **both queries**, and you cross-reference them to confirm a hit is really this project.

**Nothing in the repo imports `reasons_lib`.** `grep_reasons_lib_imports` returned `total_count: 0` for pattern `reasons_lib`. Read that carefully — it is **not** evidence that `reasons_lib` doesn't exist or is unused internally. `pyproject.toml` demonstrably contains the literal string `reasons_lib`, so a truly repo-wide grep could not return zero. The grep must have been scoped (e.g., `*.py` only, or a subdirectory). Two consequences:

1. The zero result tells you only that no `.py` file under the searched scope names `reasons_lib` — consistent with `reasons/` being the implementation and `reasons_lib` being a thin façade/alias layer re-exported at build time, but unconfirmed.
2. Any negative result you produce for this task carries the same caveat: **grep scope is a silent variable**. Record the glob and paths you scoped to.

**The documented interface is CLI-first, not import-first.** `README.md` (first 100 lines returned) documents `pip install ftl-reasons`, `uv tool install ftl-reasons`, `uvx ftl-reasons <command>`, and a table of `reasons` subcommands (`reasons init/add/retract/assert/nogood/explain/show/log/export/import-beliefs`, README lines ~168–181). It never mentions `import reasons_lib`. Same for `.claude/skills/reasons/SKILL.md`, whose 31 `github|pypi|registry|dependents` matches are all about the *belief-graph* "dependents" concept and CLI usage. This predicts **low external import usage** — users are steered to the `reasons` / `reasons-mcp` console scripts (declared in `[project.scripts]`), not to the Python API. Expect the GitHub hit count for `import reasons_lib` to be near zero and the registry dependent list to be empty or tiny.

**Beware the overloaded word "dependents."** `grep_dependents` returned **353** matches in this repo, but they are about the TMS reverse index, not package consumers — e.g. `reasons/__init__.py:38` (`dependents: set[str] = field(default_factory=set)  # reverse index`), `reasons/network.py:27` (`_rebuild_dependents`), `reasons/compact.py:146`, `reasons/derive.py:440` (`has_dependents` filter). A naive `grep dependents` will drown you in graph code. Use the exact import/distribution patterns instead.

## The search that still needs to run

**GitHub / code search** — use exact-phrase quoting plus a regex for the variants:

```text
"from reasons_lib import"
"from reasons_lib."          # submodule imports
"import reasons_lib"
"import reasons_lib as"
"reasons_lib."               # attribute access catch-all
"ftl-reasons" path:requirements.txt
"ftl-reasons" path:pyproject.toml
"ftl-reasons" path:setup.py
"ftl-reasons" path:*.lock
```

A tighter regex, if your search backend supports it (grep.app, Sourcegraph, local clone sweep):

```regex
^\s*(import\s+reasons_lib(\s*$|\s+as\s+\w+|\s*,)|from\s+reasons_lib(\.\w+)*\s+import\b)
```

Notes: GitHub code search requires authentication and does not index all repos; grep.app and Sourcegraph index public repos without auth and are better for a quick census. Private repos and vendored copies are invisible to all of these.

**Registry dependents** — PyPI has no official dependents API; use:

- `deps.dev` — package page for `pypi/ftl-reasons` shows a "Dependents" count derived from the dependency graph, backed by an API (`api.deps.dev/v3/...`).
- `libraries.io` — records downstream dependents per platform (API key required).
- PyPI project page "Used by" / reverse-dependency widgets, where available.
- Reverse search of the built wheel: `pip download ftl-reasons` then `unzip -l` to confirm `reasons_lib/__init__.py` is actually present (it should be, per `[tool.setuptools] packages`), and `python -c "import reasons_lib; print(reasons_lib.__file__)"` to see whether it re-exports `reasons`.

## Interpreting results — pitfalls

1. **Name collision.** `reasons_lib` is a generic-looking name; unrelated projects may define their own `reasons_lib`. Confirm each hit is this project by checking the repo's dependency manifest for `ftl-reasons`, or by checking the imported symbols against `reasons_lib-api` / `reasons_lib-network` (the entry files in `.forge/proposed-entries.json`).
2. **Fork noise.** `ftl-reasons` forks will show up as "dependents" of `reasons_lib` when they merely re-export it. Exclude forks.
3. **No lockfiles in this repo.** The observations contain no `requirements*.txt` or lockfile, so there's no vendored/reverse manifest to cross-check locally — the registry side must be queried externally.
4. **Version 0.58.0, `dependencies = []`, MIT.** A zero-dependency 0.x library with no README mention of its Python API is very likely to have ~0 registered dependents. A "0 results" answer here is plausible and should be reported as *"no public dependents found via X, Y, Z on <date>"*, not as *"nobody uses it"*.

## What's missing from the observations

- Any actual GitHub code-search response, deps.dev/libraries.io dependent listing, or download statistics.
- The contents of `reasons_lib/__init__.py` — needed to know which names constitute the public contract (is it `from reasons import *`? Does it define its own `Network`, `Storage`?).
- The scoping parameters of `grep_reasons_lib_imports` (the zero result is otherwise uninterpretable, since `pyproject.toml` contradicts it).
- Any `requirements.txt` / lockfile in this repo to anchor a reverse lookup.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Defines the actual public import contract that external dependents rely on; without it you can't say what a breaking change is.
- [general] `github-code-search-reasons-lib` — Run the exact-phrase queries above on grep.app/Sourcegraph and record hit counts with dates; the observations contain no search results.
- [general] `deps-dev-dependents-ftl-reasons` — Query deps.dev and libraries.io for the *distribution* name `ftl-reasons`, since `reasons_lib` will return nothing at the registry layer.
- [file] `pyproject.toml` — The `[tool.setuptools] packages` and `[project.scripts]` blocks are the authoritative statement of what is shipped and what the supported entry points are.
- [function] `reasons/network.py:_rebuild_dependents` — Illustrates the *other* meaning of "dependents" (TMS reverse index) so you don't conflate it with package consumers when reading grep output.

## Beliefs

- `reasons-lib-is-a-top-level-packaged-module` — The `[tool.setuptools] packages` entry in `pyproject.toml` lists both `reasons` and `reasons_lib`, so `import reasons_lib` is valid after installing the `ftl-reasons` wheel.
- `ftl-reasons-has-distinct-import-and-distribution-names` — Code search must target `reasons_lib` while registry dependent search must target `ftl-reasons`; neither query alone finds both classes of consumer.
- `reasons-lib-is-undocumented-in-readme` — `README.md` documents only `pip install ftl-reasons` and the `reasons`/`reasons-mcp` console scripts, never `import reasons_lib`.
- `reasons-lib-grep-zero-is-not-absence` — The repo-wide grep for `reasons_lib` returned 0 matches even though `pyproject.toml` contains that literal, so the grep scope excluded non-Python files.
- `reasons-lib-has-thirteen-forge-entries` — `.forge/proposed-entries.json` enumerates 13 `reasons_lib-*` documentation entries covering `__init__`, `api`, `cli`, `compact`, `derive`, `import_agent`, `network`, and `storage`.
