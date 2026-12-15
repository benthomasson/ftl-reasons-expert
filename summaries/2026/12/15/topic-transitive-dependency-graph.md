---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Resolve extras such as `cluster` and `llm` to see the real transitive blast radius.

## Resolving extras: dependency graph, not just extra names

`pyproject.toml` defines optional dependency groups at `pyproject.toml:14`. The two extras in question are:

| Extra | Declared direct dependencies | Line |
|---|---|---|
| `cluster` | `sentence-transformers>=2.2`, `scikit-learn>=1.2` | `pyproject.toml:18` |
| `llm` | `langchain-anthropic>=0.3`, `langchain-google-vertexai>=2.0`, `langfuse>=2.0` | `pyproject.toml:24` |

The base `[project]` block has `dependencies = []`, so a plain install has no declared third-party runtime dependencies. Third-party packages enter only through extras such as `cluster`, `llm`, `pg`, `mcp`, `api`, `vertex`, `langfuse`, and `openai`.

Resolving `ftl-reasons[cluster]` means: install the base package, then resolve `sentence-transformers>=2.2` and `scikit-learn>=1.2` plus every transitive package those require. The direct list is short, but the resolved closure is likely a large ML stack, including transitive packages pulled by `sentence-transformers` and `scikit-learn`. Because the specifiers use `>=`, the exact closure depends on resolver state, Python version, platform, and time.

Resolving `ftl-reasons[llm]` means: install the base package, then resolve `langchain-anthropic>=0.3`, `langchain-google-vertexai>=2.0`, and `langfuse>=2.0` plus their transitive dependencies. This `llm` extra is effectively an aggregate of the `api`, `vertex`, and `langfuse` extras. It does **not** include the separate `openai` extra.

## Code-level blast radius vs package-level blast radius

The observed static imports do not show direct use of the extra packages:

- `reasons/cluster.py` imports only stdlib `random` and `hashlib.sha256`.
- `reasons/llm.py` imports only stdlib `json`, `os`, `shutil`, `subprocess`, and `threading`.
- `reasons_lib/cluster.py` is a shim: `from reasons.cluster import *`.
- `reasons_lib/llm.py` is a shim: `from reasons.llm import *`.

So importing `reasons.cluster`, `reasons.llm`, `reasons_lib.cluster`, or `reasons_lib.llm` does not, by the observed imports, pull in `sentence-transformers`, `scikit-learn`, LangChain, Langfuse, or their transitive dependencies. The package-level blast radius from installing the extras still exists, but the observed code-level blast radius is stdlib-only.

That distinction matters: the extras may be used dynamically, through `subprocess`, through other modules not included in the observations, or by external callers. The observations here are not enough to compute the exact transitive closure or the full repository import graph.

What is missing to fully resolve the real blast radius:

- A lock file or resolved package metadata, such as `uv.lock`, `poetry.lock`, `requirements.txt`, or a `pip --report` output.
- A repository-wide import search for `sentence_transformers`, `sklearn`, `langchain_anthropic`, `langchain_google_vertexai`, `langfuse`, and `openai`.
- Details of dynamic imports or subprocess commands in `reasons/llm.py`, which uses `subprocess`.
- Deployment or packaging configuration showing which extras are installed in production.

To actually resolve it, use a resolver report, for example:

```bash
python -m pip install --dry-run --report report.json ".[cluster,llm]"
```

Then inspect `report.json` for the full transitive package set.

## Topics to Explore

- [file] `pyproject.toml` — Confirm the extra definitions and how `llm` aggregates `api`, `vertex`, and `langfuse` without including `openai`
- [general] `dependency-lock-resolution` — Generate a resolver report for `.[cluster,llm]` to enumerate the real transitive package set
- [file] `reasons/llm.py` — Inspect `subprocess` usage and any dynamic imports to see whether LLM extras are runtime requirements
- [file] `reasons/cluster.py` — Confirm whether ML extras are used dynamically or only by external callers
- [repo] `ftl-reasons` — Search the full repository for imports of `sentence_transformers`, `sklearn`, `langchain_*`, `langfuse`, and `openai`

## Beliefs

- `base-install-has-no-declared-third-party-dependencies` — The `[project]` block declares `dependencies = []`, so third-party runtime packages are declared only through optional extras.
- `cluster-extra-installs-ml-stack` — The `cluster` extra at `pyproject.toml:18` directly declares `sentence-transformers>=2.2` and `scikit-learn>=1.2`, which pull their transitive ML dependencies when installed.
- `llm-extra-aggregates-anthropic-vertex-langfuse` — The `llm` extra at `pyproject.toml:24` is the union of `langchain-anthropic>=0.3`, `langchain-google-vertexai>=2.0`, and `langfuse>=2.0`, and it does not include the separate `openai` extra.
- `reason-cluster-module-has-no-third-party-static-imports` — `reasons/cluster.py` statically imports only stdlib `random` and `hashlib.sha256` in the observed imports.
- `reason-llm-module-has-only-stdlib-static-imports` — `reasons/llm.py` statically imports only `json`, `os`, `shutil`, `subprocess`, and `threading` in the observed imports.
