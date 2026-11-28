---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: The `[0.3.0]` changelog says the project was renamed from `rms` to `reasons`, which may affect which old package/import names to search externally.

# Renaming from `rms` to `reasons` — what to search for

## What the changelog actually claims

The `[0.3.0] - 2026-03-23` entry (`CHANGELOG.md:109`) states:

> Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study
>
> Published to PyPI as `ftl-reasons`

Three names are implied by that line, and they are **not** interchangeable:

1. **`rms`** — the pre-0.3.0 name for the CLI, the library, and the package.
2. **`reasons`** — the post-0.3.0 name (same three surfaces).
3. **`ftl-reasons`** — the PyPI distribution name, which was new at 0.3.0 and is *still* the distribution name today (`pyproject.toml`, `name = "ftl-reasons"`, current version `0.58.0`).

## What the codebase looks like today

The rename is effectively complete in-code. The live surfaces confirm the current naming:

- **Distribution**: `pyproject.toml` declares `name = "ftl-reasons"` — so `pip install rms` and `pip install reasons` would not fetch this project.
- **Packages installed**: `pyproject.toml` under `[tool.setuptools]` has `packages = ["reasons", "reasons_lib"]` — two importable packages, not one.
- **CLI entry points**: `[project.scripts]` maps `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`. There is no `rms` script.
- **Primary package**: `reasons/__init__.py` defines the core `Justification`, `Node`, and `Nogood` dataclasses.
- **Compat shim**: `reasons_lib/__init__.py` is a single line — `from reasons import *` — explicitly documented in `CLAUDE.md:24` and `CLAUDE.md:35` as a **backwards-compat shim** that re-exports `reasons/`.

## Answers to the practical question

If you are searching externally (PyPI, GitHub, Stack Overflow, model training corpora, MCP registries) for prior art about this project, **search all four of these independently**, because they address different surfaces:

| Search term | Surface | Notes |
|---|---|---|
| `rms` | Pre-0.3.0 CLI/library/package | Only 3 hits in this repo, all historical (`CHANGELOG.md:109`, `CLAUDE.md:5`, `CLAUDE.md:98`). **No live code references.** |
| `reasons` | Current CLI/library/package | Primary search term today. |
| `reasons_lib` | Backwards-compat import path | Users from 0.1.x/0.2.x eras may have `from reasons_lib.api import ...`. |
| `ftl-reasons` | PyPI distribution | The only name that resolves on PyPI. `README.md:20` installs with `pip install ftl-reasons`. |

The `\brms\b` regex scan across **Python files returned 0 matches**, so any external code that still does `import rms` or `from rms import ...` will fail against current versions — there is no `rms` shim analogous to `reasons_lib`. The `reasons_lib` shim protects the *library* import path (from the early `reasons_lib.api` era, seen in `CHANGELOG.md` under `[0.1.0]`), not the old `rms` name.

## Caveats / observations that need a second look

- **`reasons_lib_references` scan returned `total_count: 0`**, but `pyproject.toml` (`packages = ["reasons", "reasons_lib"]`) and `reasons_lib/__init__.py` clearly reference it. That scan is scoped too narrowly (likely docs-only) and is misleading — treat the `packages` field in `pyproject.toml` as the authoritative source.
- **`CLAUDE.md:5` matched `\brms\b` but the displayed line "Reasons — a belief tracking system…" is truncated** — the match presumably lives later in that line. Don't infer that the project is still describing itself as `rms`.
- **No `import reasons` example appears in `README.md`** — only the `pip install ftl-reasons` line. If you're writing external docs, confirm the canonical import path from a scratch file rather than from the README.
- **PyPI collision risk**: a package literally named `rms` on PyPI is almost certainly unrelated to this project. When searching, prefer `ftl-reasons` as a unique fingerprint, or search the `reasons` **module names together** (e.g. `reasons.cli`, `reasons.mcp_server`, `reasons_lib`) to disambiguate.

## Topics to Explore

- [file] `pyproject.toml` — Confirms distribution name (`ftl-reasons`), package list (`reasons`, `reasons_lib`), and CLI entry points; the authoritative source for the naming table above.
- [file] `reasons_lib/__init__.py` — Only 1 line; shows exactly which symbols are re-exported and what backward-compat surface is preserved.
- [general] `pypi-package-history` — Check the PyPI JSON for `ftl-reasons` to see if 0.2.x was ever published under a different distribution name (the changelog claims 0.2.0: "PyPI packaging" but doesn't name it).
- [general] `mcp-server-registration` — The `reasons-mcp = "reasons.mcp_server:main"` entry point suggests external registration under the name `reasons-mcp`; worth confirming whether an `rms-mcp` alias ever existed externally.
- [file] `CHANGELOG.md:109` — Read the full `[0.3.0]` block in context; the "5pp LLM accuracy improvement" claim is the rationale, not just a rename.

## Beliefs

- `distribution-name-is-ftl-reasons` — The PyPI distribution name is `ftl-reasons`; neither `rms` nor `reasons` resolves to this project on PyPI.
- `reasons-lib-is-a-compat-shim-for-reasons` — `reasons_lib/__init__.py` re-exports everything from `reasons` via `from reasons import *`, preserving only the `reasons_lib` import path, not the `rms` import path.
- `no-live-rms-references-in-python` — Zero matches for `\brms\b` in Python source files; remaining mentions are historical prose in `CHANGELOG.md` and `CLAUDE.md`.
- `rms-is-replaced-by-reasons` — Per `CHANGELOG.md:109` (0.3.0), the CLI, library, and package names were all renamed from `rms` to `reasons`.
- `two-installed-packages` — `pyproject.toml` declares `packages = ["reasons", "reasons_lib"]`, so both are importable after installation.
