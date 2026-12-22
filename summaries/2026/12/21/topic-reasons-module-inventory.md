---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Enumerate the actual `reasons/*.py` files to confirm which sibling modules the sweep should cover.

# Enumerating `reasons/*.py`: The Confirmed Coverage Set

## The short answer

The `reasons` package is **flat**: 36 entries, every one a `.py` file, zero subdirectories, zero non-code files. That means the sweep's coverage set is *exactly* these 36 modules — `__init__.py` plus 35 siblings — and a plain `reasons/*.py` glob is provably complete. No recursion needed.

But the enumeration surfaces two complications the sweep owner must resolve:

1. The sibling package **`reasons_lib` mirrors 33 of these files** and may or may not be in scope.
2. **Nothing in the repo defines what "the sweep" is** — `grep sweep` returns 0 matches in both code and docs.

## The confirmed inventory (36 files)

Grouping below is inferred from filenames; only `reasons/__init__.py`'s content and `reasons/cli.py`'s imports were actually observed:

| Inferred role | Modules |
|---|---|
| Package foundation | `__init__.py` |
| Entry points / dispatch | `api.py`, `cli.py`, `mcp_client.py`, `mcp_server.py` |
| Reasoning engine | `compact.py`, `contradictions.py`, `derive.py`, `network.py`, `repair.py`, `repair_premises.py`, `verify.py` |
| Persistence | `metadata.py`, `merkle.py`, `pg.py`, `pubsub.py`, `storage.py` |
| Ingest / export | `build_wiki.py`, `export_card.py`, `export_markdown.py`, `hf.py`, `import_agent.py`, `import_beliefs.py` |
| Review / QA | `check_quotes.py`, `check_stale.py`, `propose_update.py`, `report_belief.py`, `report_gated.py`, `review.py`, `review_justifications.py`, `review_premises.py` |
| LLM / ML | `ask.py`, `cluster.py`, `embeddings.py`, `llm.py`, `mind_service.py` |

1 + 4 + 7 + 5 + 6 + 8 + 5 = 36. ✓

## Structural facts that constrain the sweep

**`__init__.py` is a leaf.** All 59 lines define the core data model — `Justification` (lines 5–22), `Node` (lines 25–48), `Nogood` (lines 51–57; line numbers 0-indexed per the observation tool). Its only import is `dataclasses` (line 2). It consumes no sibling modules, so a sweep can only touch it as a *definition site* (if the dataclasses change) — never as an import site.

**Two module paths are a packaging contract.** `pyproject.toml` `[project.scripts]` (lines 25–27) pins `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`. If the sweep renames or moves `cli.py` or `mcp_server.py`, the installed commands break unless pyproject changes in the same commit.

**The CLI has exactly one intra-package edge.** `reasons/cli.py` imports only stdlib (`argparse`, `json`, `os`, `sys`, `pathlib.Path`, `importlib.metadata.version`) plus a relative `from . import api`. So `api.py` is the fan-out hub: if you want the real dependency graph of the other 34 siblings, read `api.py`'s imports next — `cli.py` won't tell you.

**Zero mandatory runtime dependencies.** `pyproject.toml` line 11 is `dependencies = []`; everything heavy is an optional extra (lines 13–23): `pg` → `pg.py`, `cluster` (sentence-transformers/scikit-learn) → `cluster.py`/`embeddings.py`, `mcp` → `mcp_client.py`/`mcp_server.py`, `llm`/`api`/`vertex`/`openai`/`langfuse` → `llm.py` and friends (mapping inferred from names). Whatever the sweep does to those modules, it must preserve guarded imports — a top-level `import psycopg` in `pg.py` would break a bare `pip install ftl-reasons`.

## The `reasons_lib` mirror — the scope ambiguity

`reasons_lib` has 33 files, and **every filename also exists in `reasons`**. Three `reasons` modules have no counterpart: **`check_quotes.py`, `embeddings.py`, `merkle.py`**. Since `pyproject.toml` line 30 ships both packages (`packages = ["reasons", "reasons_lib"]`):

- Sweep scoped to `reasons/` only → the 36-file list above is final.
- Sweep scoped repo-wide → 69 files, and the 3-module delta is the trap: edits to `check_quotes`/`embeddings`/`merkle` have no mirror, while edits to the other 33 must land **twice**.

We don't know whether `reasons_lib`'s files are byte-identical copies or divergent forks — only filenames were compared.

## What the observations cannot confirm

- **The sweep's definition.** With zero `sweep` matches in code and docs, the term lives in the external task plan, not the repo. The enumeration confirms *where* a sweep would apply, but not *what* it changes — so the `reasons_lib` scope question can't be resolved from the codebase alone.
- **The dependency graph beyond `cli.py`.** Import lists for the other 35 modules were never gathered, so blast-radius ordering is unmapped.
- **The test safety net.** pytest `testpaths = ["tests"]` (pyproject line 33), but `tests/` was never enumerated.
- **`reasons_lib/__init__.py`'s contents** — unknown whether it carries the same `Justification`/`Node`/`Nogood` model or something different.

**Bottom line:** for a `reasons/` sweep, coverage = the 36 files above, full stop. The open decisions are (a) whether the 33 `reasons_lib` mirrors join the scope, and (b) what the sweep actually does — both require information outside these observations.

## Topics to Explore

- [file] `reasons/api.py` — `cli.py`'s only sibling import; its import block is the fastest route to the intra-package dependency graph the sweep must respect.
- [diff] `reasons/storage.py..reasons_lib/storage.py` — Establish whether `reasons_lib` is a synced mirror or a divergent fork; this decides whether sweep edits must be applied twice across the 33 shared filenames.
- [file] `reasons/merkle.py` — One of only three modules with no `reasons_lib` counterpart (with `check_quotes.py` and `embeddings.py`); explains why the packages aren't 1:1.
- [general] `sweep-definition` — The word "sweep" matches nothing in the repo (0 grep hits in code and docs); recover the external task spec to decide whether `reasons_lib`'s 33 files are in scope alongside `reasons`' 36.
- [repo] `tests/` — pyproject's pytest `testpaths` (line 33) was never enumerated; knowing which of the 36 modules have coverage tells you the sweep's regression safety net.

## Beliefs

- `reasons-has-36-flat-modules` — The `reasons` package contains exactly 36 `.py` files (`__init__.py` plus 35 siblings) with no subdirectories or non-Python entries, so `reasons/*.py` is a complete enumeration.
- `reasons-lib-is-filename-subset-of-reasons` — Every one of `reasons_lib`'s 33 modules has a same-named counterpart in `reasons`; only `check_quotes.py`, `embeddings.py`, and `merkle.py` lack a `reasons_lib` mirror.
- `console-scripts-pin-cli-and-mcp-server` — `pyproject.toml` `[project.scripts]` binds `reasons` to `reasons.cli:main` and `reasons-mcp` to `reasons.mcp_server:main`, so those two module paths are a packaging contract that survives renames only if pyproject changes with them.
- `cli-has-single-sibling-import` — `reasons/cli.py` imports no sibling module except `api` (everything else is stdlib), making `api.py` the sole intra-package dependency of the CLI entry point.
- `core-data-model-lives-in-init` — `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood` while importing only `dataclasses`, so the core data model is isolated from all sibling modules.
