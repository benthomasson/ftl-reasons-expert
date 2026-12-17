---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Why declared packages in build config are not the same as runtime import dependencies.

# Why Declared Packages in Build Config Are Not the Same as Runtime Import Dependencies

It helps to separate **three layers** that the word "package" hides:

| Layer | Where it lives | What it controls | Example in this repo |
|---|---|---|---|
| **Build declaration** | `[tool.setuptools] packages` | Which directories get copied into the wheel/sdist | `pyproject.toml:31` → `packages = ["reasons", "reasons_lib"]` |
| **Install metadata** | `[project.dependencies]` / `[project.optional-dependencies]` | Which *external* PyPI distributions must be installed | `pyproject.toml:12` (`dependencies = []`), `pyproject.toml:14–25` (extras) |
| **Runtime import graph** | Actual `import`/`from … import` statements | What code must be resolvable when modules load | `reasons/mcp_server.py:23`, all `reasons_lib/*.py:2` |

These three layers describe orthogonal facts and can legitimately disagree. That is exactly what you see here.

## 1. Build config lists *shipped directories*, not *load-time requirements*

`pyproject.toml:31`:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

This is a **whitelist of directories to bundle**. It answers: *"Will `import reasons_lib` find anything in site-packages after `pip install`?"* — **Yes.**
It does **not** answer: *"What must be installed for `import reasons_lib` to succeed?"*.

## 2. `reasons_lib` is declared as a package but is a strict runtime facade over `reasons`

Look at the 192 runtime-import matches. Nearly every single one is `reasons_lib/<module>.py`, and its **only substantive statement** is a re-export:

- `reasons_lib/__init__.py:2` — `from reasons import *`
- `reasons_lib/api.py:2` — `from reasons.api import *`
- `reasons_lib/llm.py:2` — `from reasons.llm import *`
- …and the same template across ~30 module files (see the matches list).

So at runtime the dependency direction is:

```
reasons_lib  ──depends on──▶  reasons
```

`reasons_lib` is **not** a peer of `reasons`. It cannot be imported without `reasons` being importable first. Yet `pyproject.toml:31` lists them as siblings in the same `packages` array, with no hint that one is derived from the other. The build config treats a facade and its backing package identically because, from *packaging*'s perspective, they are — both just directories to copy.

The only non-shim line in the whole result set is `reasons/mcp_server.py:23` (`from reasons import api`), showing the runtime graph is real, not just a set of disjoint directories.

## 3. `dependencies = []` is honest about the *base* import path but blind to everything else

`reasons/__init__.py` imports only `dataclasses` from the stdlib. That's why `pyproject.toml:12` can legitimately be:

```toml
dependencies = []
```

If you `pip install ftl-reasons`, you can safely `import reasons` — no third-party wheels are pulled in. But this says nothing about:

- **`reasons_lib → reasons`** (an intra-distribution import; PEP 621's `dependencies` only lists *external* distributions by design — intra-package imports are guaranteed by co-installation and are never expressible in metadata).
- **Feature-gated modules** like `reasons.pg`, `reasons.cluster`, `reasons.llm`, `reasons.mcp_server`, `reasons.api`, `reasons.hf`, etc. (This is inferred — the actual `import psycopg`, `import mcp`, `import langchain_*`, `import openai`, `import sentence_transformers`, `import sklearn`, `import langfuse` statements are not in the observations.)

Those are surfaced instead as **extras** in `pyproject.toml:14–25`:

```toml
pg       = ["psycopg[binary]>=3.1"]
cluster  = ["sentence-transformers>=2.2", "scikit-learn>=1.2"]
mcp      = ["mcp>=1.0"]
api      = ["langchain-anthropic>=0.3"]
vertex   = ["langchain-google-vertexai>=2.0"]
langfuse = ["langfuse>=2.0"]
openai   = ["openai>=1.0"]
llm      = [...]   # composite
```

These extras are **not package declarations**. They're user-chosen install-time selections (`pip install ftl-reasons[pg]`). In `pyproject.toml`, an extra name (`pg`) is not the same kind of object as a `packages` entry (`reasons_lib`) — one installs third-party wheels, the other ships a local directory.

## 4. Consequences visible in this repo

- **`reasons_lib` exists purely for backward compatibility.** `CLAUDE.md:35` says so explicitly: *"`reasons_lib/` — backwards-compat shim — re-exports from `reasons/`"*, and `CLAUDE.md:24` calls it *"also aliased as reasons_lib for backwards compat"*. It survives in `pyproject.toml:31` only because it must still be *shipped* — a packaging requirement, not a runtime one.
- **The test suite ignores it.** `find_reasons_lib_references_in_tests` returns `0` matches. The shim is not part of the exercised runtime graph; only `reasons` is. So a build config that bundles `reasons_lib` is packaging code that tests never load.
- **`dependencies = []` is not a bug; it's a layer mismatch.** It correctly describes the base install. The "extra" runtime deps live in `[project.optional-dependencies]` and in `import` statements inside `reasons/`. Anyone looking at line 12 and expecting to find `psycopg` / `mcp` / `langchain` would be confusing the install-metadata layer with the runtime-import layer.

## TL;DR

- `[tool.setuptools] packages` (`pyproject.toml:31`) describes **what files ship**.
- `[project.dependencies]` / `[project.optional-dependencies]` (`pyproject.toml:12–25`) describe **what external wheels must be installed** for a chosen install profile.
- `import` / `from … import` statements (`reasons_lib/*.py:2`, `reasons/mcp_server.py:23`) describe **what must resolve at load time**.
- A declared package can be a shim (`reasons_lib`), a base module requiring nothing (`reasons`), or a feature module requiring an extra (`reasons.pg` inferred from the `pg` extra). The three layers were never meant to be equal, and `dependencies = []` on line 12 is the honest output of the *metadata* layer, not a description of the *import graph*.

### What the observations don't show

- The actual third-party `import` statements inside `reasons/pg.py`, `reasons/llm.py`, `reasons/mcp_server.py`, `reasons/cluster.py`, etc. — needed to confirm the extras↔module mapping beyond inference.
- The built wheel contents (`site-packages/reasons`, `site-packages/reasons_lib`) — needed to prove the build config really produces those two directories.
- Whether every `reasons_lib/*.py` shim has a matching `reasons/*.py` module (the 192 matches are truncated in the listing).

## Topics to Explore

- [file] `reasons/mcp_server.py` — Only non-shim runtime import seen (`from reasons import api` at line 23); shows how feature modules depend on other first-party modules rather than on extras.
- [file] `reasons/cli.py` — Entry point declared at `pyproject.toml:[project.scripts]`; explore how it handles missing optional dependencies (e.g. `pg`, `mcp`) at startup.
- [file] `reasons_lib/api.py` — Simplest single example of the shim boundary: one file whose only behavior is `from reasons.api import *`.
- [file] `pyproject.toml` — Compare the structure of `[project.dependencies]` vs `[project.optional-dependencies]` vs `[tool.setuptools] packages` side by side.
- [general] `packaging-vs-import-graph` — General pattern: PEP 621 metadata describes distribution install requirements, not module-level import edges; intra-distribution imports are invisible to it.

## Beliefs

- `build-config-declares-shipped-directories` — `[tool.setuptools] packages` at `pyproject.toml:31` lists directories bundled into the distribution, not the modules they depend on at runtime.
- `reasons-lib-requires-reasons` — Every `reasons_lib/*.py` file present in the search results (e.g. `reasons_lib/api.py:2`, `reasons_lib/llm.py:2`) re-exports from `reasons.*`, so `reasons_lib` cannot be imported without `reasons`.
- `base-dependencies-are-empty` — `[project.dependencies]` at `pyproject.toml:12` is `[]`, so a base `pip install ftl-reasons` pulls in zero third-party runtime distributions.
- `optional-dependencies-gate-feature-modules` — Every third-party capability in this project is exposed as a named extra in `[project.optional-dependencies]` (`pyproject.toml:14–25`) rather than as a base dependency.
- `reasons-lib-is-not-tested` — The `reasons_lib` namespace appears in zero test-file matches, so the shim layer is packaged but never exercised by the test suite.
