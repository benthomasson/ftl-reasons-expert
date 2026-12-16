---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: No Sphinx/apidoc/autodoc config was found; determine whether docs are generated elsewhere or not at all.

# No docs toolchain: documentation is hand-written, and `build_wiki.py` is a product feature, not doc generation

## Verdict

There is **no docs build step anywhere in this repo**. Documentation is hand-authored markdown (`README.md`, `CONTRIBUTING.md`) plus in-source docstrings. The one thing that *looks* like doc generation — `reasons/build_wiki.py` — generates markdown **from a user's beliefs database**, not API/HTML docs about the `ftl-reasons` package itself. It is a shipped feature, not infra.

## Evidence

### 1. The grep for doc tooling is effectively empty

`search_for_docs_generation_tools_and_references` used the pattern `sphinx|mkdocs|pdoc|autodoc|apidoc|doxygen|pydoc|doctest|github-pages|gh-pages|deploy-pages|documentation` and returned **2 matches, both false positives**:

- `reasons/repair.py:101` — the word "documentation" appears in prose about a repair strategy ("documentation review) could validate or refine it"), i.e. prompt/description text.
- `LICENSE:6` — the standard "…and associated documentation files" MIT boilerplate.

No `conf.py`, no `mkdocs.yml` content, no `pdoc` entry point, no `doctest` runner, no pages-deploy job.

### 2. `pyproject.toml` (35 lines) declares no docs dependency or config

- Line 11: `dependencies = []` — zero runtime dependencies.
- Lines 13–23: `[project.optional-dependencies]` has `test`, `pg`, `test-pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm` — **no `docs` extra**. Nothing pulls in Sphinx, MkDocs, or pdoc.
- Lines 25–27: `[project.scripts]` exposes only `reasons` and `reasons-mcp` — no doc-build entry point.
- Lines 29–30: `[tool.setuptools] packages = ["reasons", "reasons_lib"]` — no `package-data` for docs.
- Lines 32–34: the only tool table is `[tool.pytest.ini_options]`.

Also absent: any `[project.urls]` table, so the package metadata declares no homepage/docs/ReadTheDocs URL — consistent with no hosted site.

### 3. CI has exactly one workflow and it is tests-only

`inspect_ci_workflows_for_docs_deploy` lists `.github/workflows` with `total_entries: 1` and a single file, `.github/workflows/tests.yml`. There is no `pages.yml`, no `docs.yml`, no `gh-pages` branch push.

### 4. `CONTRIBUTING.md` has no docs step

`CONTRIBUTING.md` (45 lines) walks through *Setting up* (`pip install -e ".[test]"`), *Running tests* (`pytest`), *Submitting changes* (fork → branch → tests → PR), *Reporting bugs*, and *Code of Conduct*. There is no "building the docs" section and no docs link — if docs were generated, the contributor guide would be where you'd expect to find it.

### 5. `README.md` (244 lines) is the documentation

The README is the entire user-facing manual: the "Core Ideas" section explains the TMS model, "Install" (lines ~30–45), a long "Usage" section with ~40 CLI examples, a full "Commands" table mapping every `reasons` subcommand to a description, a "Semantic search" section, a "Tests" section (`uv run --extra test pytest tests/ -v`, "2,149 tests…"), and a single academic "References" entry (Doyle 1979). It links to no hosted documentation site.

## The trap: `reasons/build_wiki.py` is not a docs generator

Worth being explicit, because this is the file a "is docs generated elsewhere?" reviewer will trip on.

- Its module docstring (`reasons/build_wiki.py`, top of file) reads: *"Exports beliefs as interlinked markdown pages grouped by topic (word-frequency) or semantic cluster. Optionally uses an LLM to synthesize each topic page into a coherent narrative."* That is a **feature for the tool's users** — it renders *their* belief network to a wiki — not a pipeline that documents the `reasons` Python API.
- The helpers confirm the domain: `_assign_topics(node_ids, topics)` assigns belief *node IDs* to topic labels by splitting IDs on `[-._:]`; `_page_name(label)` slugifies a topic into a titled-page filename; `_format_node(...)` renders one belief node to markdown with `**Status:** IN/OUT`, `**Duplicate of:**`, `**Superseded by:**`, `**Depends on:**` / `**Supports:**` cross-links, and `_out_reason(...)` explains why a node is OUT from justification truth values.
- `_format_sources`, `_used_by`, and `_links`/`_link` deal with source refs, pinned line ranges, and hidden access-tagged nodes — all beliefs-DB concepts, none of them package-doc concepts.
- `tests/test_build_wiki.py` (1,141 lines) imports `_assign_topics`, `_page_name`, `_format_node`, `_linkify`, `build_wiki`, `generate_wiki_page` and drives them through the CLI via `run_cli`, with fixtures that create a DB and call `api.add_node(...)`. It is tested as an application feature with the same rigor as `reasons retract`.

So the answer to "are docs generated elsewhere?" is: **the only generated documentation artifact in the codebase describes a user's data, never this library.** Nothing generates a reference for `reasons/`, `reasons_lib/`, `api`, or the CLI surface beyond the hand-maintained README table.

## What's still unverified

The conclusion is strongly supported but two holes remain:

1. **`pyproject.toml` line 35 was not returned** (34 of 35 lines). A trailing `[tool.sphinx]`/`[tool.mkdocs]` section cannot be 100% excluded from that file alone — though it would be odd to follow the pytest config, and the package would have nothing to run it (no docs extra, no CI).
2. **The search matched file *contents*, not file *names*.** A bare `mkdocs.yml` (containing only `site_name:` and `nav:`) or a `docs/conf.py` (containing `extensions = [...]`) could evade a content grep. There is also no directory listing of the repo root or a `docs/` directory in the observations, so the absence of `docs/`, `.readthedocs.yaml`, or `mkdocs.yml` is inferred from the CI/packaging evidence rather than observed directly. A single `ls` of the repo root would close this.

3. `.github/workflows/tests.yml` was listed but its contents were not read — it is the one place a docs step could hide, though its name and the absence of a `docs` extra argue against it.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only CI workflow; confirm it has no docs/doctest/deploy step so the "no docs pipeline" conclusion is airtight.
- [file] `reasons/build_wiki.py` — The belief-wiki exporter: see how `build_wiki` and `_assign_topics` group nodes into pages, and why it targets a beliefs DB rather than the Python API.
- [function] `reasons/build_wiki.py:generate_wiki_page` — The LLM-synthesized topic-page path; the clearest illustration that generated markdown here is product output, not docs.
- [file] `tests/test_build_wiki.py` — Shows `build_wiki` is exercised as a first-class CLI feature (fixtures create a DB, `run_cli` drives it), not as docs infrastructure.
- [general] `repository-root-listing` — A `ls` of the root and any `docs/` directory is the only definitive way to rule out `mkdocs.yml`, `docs/conf.py`, or `.readthedocs.yaml`, which a content grep can miss.

## Beliefs

- `documentation-is-hand-written-in-readme` — `README.md` (244 lines: install, usage, full `Commands` table, tests, references) is the sole end-user documentation surface; no generated site is linked or built.
- `pyproject-declares-no-docs-extra` — `pyproject.toml` sets `dependencies = []` (line 11) and its optional-dependencies list (lines 13–23) contains no docs extra, so Sphinx/MkDocs/pdoc are never installed.
- `build-wiki-produces-user-belief-wikis` — `reasons/build_wiki.py` renders a *beliefs database* into topic-grouped interlinked markdown and never generates documentation for the `reasons` package API.
- `ci-has-no-docs-deploy-workflow` — `.github/workflows` contains exactly one entry, `tests.yml`, so there is no gh-pages/pages-deploy job.
- `CONTRIBUTING-requires-no-docs-build` — `CONTRIBUTING.md`'s contributor steps (setup, `pytest`, fork/branch/PR) never mention building or publishing docs.
