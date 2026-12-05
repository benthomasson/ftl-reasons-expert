---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Search GitHub/Sourcegraph/PyPI dependents for normal and dynamic `reasons_lib` imports.

# Searching for `reasons_lib` dependents (normal + dynamic imports)

## 1. What `reasons_lib` actually is

`reasons_lib/__init__.py` is a **3-line backwards-compatibility shim**:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

It is shipped as a top-level package because `pyproject.toml` lists it in the `[tool.setuptools]` block:

```toml
packages = ["reasons", "reasons_lib"]
```

So anyone who installs the distribution **`ftl-reasons`** (version `0.59.0`, `requires-python >=3.10`, per `pyproject.toml`) gets both names importable. The distribution name — not `reasons_lib` — is what matters for PyPI-side dependent discovery: `CHANGELOG.md:110` confirms *"Published to PyPI as `ftl-reasons`"*.

Consequence for your search: **you must search two different identifiers.**
- `reasons_lib` — the *import path* (GitHub/Sourcegraph code search).
- `ftl-reasons` — the *distribution* (PyPI / libraries.io / GitHub dependency graph).

## 2. What we already know from the repo (and why it doesn't answer the question)

The in-repo scans came back empty (or irrelevant), which is itself informative:

| Observation | Result | Meaning |
|---|---|---|
| `normal_reasons_lib_imports` (`import reasons_lib\|from reasons_lib`) | **0 matches** | Nothing inside this repo depends on its own shim. All candidate dependents are external. |
| `dynamic_import_mechanisms` (`importlib\|__import__\|find_spec\|import_module\|spec_from_file_location`) | 5 matches | None target `reasons_lib`: `reasons/metadata.py:17` and `reasons/cli.py:13` are `importlib.metadata.version` lookups; `tests/test_pg_dispatch.py:43,59,85` are `__import__("os")`. |
| `test_import_patterns` (`reasons_lib\|importlib\|__import__\|import_module`) | **0 matches** | No tests exercise the shim at all — so its behavior is unverified. |
| `workflow_search_refs` | **0 matches** | No CI job currently runs a dependent search. |
| `docs_dependent_search_refs` | 31 matches, **all domain noise** | Every `dependents` hit (`README.md:11,116,171`, `.claude/skills/reasons/SKILL.md:35,146`, `CLAUDE.md:13,96`) refers to the TMS belief-retraction cascade, **not** PyPI dependents. `CHANGELOG.md:60` mentions GitHub Actions CI and `:115` mentions PyPI packaging, but nothing about dependent discovery. |

So the observations give you the *thing to search for* and *prove the search hasn't been done*, but contain **no actual marketplace search results**. Everything below is the methodology, not findings.

## 3. Normal-import searches

### GitHub code search
`reasons_lib` is a distinctive token (unlike the common word `reasons`), so a plain string search is high-signal:

```
"reasons_lib"
```

Then narrow:

```
"import reasons_lib" language:Python
"from reasons_lib import" language:Python
"from reasons_lib." language:Python          # submodule form, see caveat below
"reasons_lib" path:*.toml
"reasons_lib" path:requirements*.txt
"reasons_lib" path:*.yaml
```

Exclude this repo once you have its slug (`-repo:<owner>/<repo>`), and use `path:*.ipynb` because GitHub indexes notebooks that `pip install`/import packages.

### Sourcegraph
Sourcegraph is the better tool for *counting and enumerating* dependents because of `select:` and cross-repo filters:

```
reasons_lib count:all -repo:^github\.com/<owner>/<repo>$
reasons_lib select:repo
reasons_lib select:file lang:Python
```

Add `type:diff` or `type:commit` to see whether adoption is growing or shrinking.

### Important caveat specific to this shim
`from reasons import *` only re-exports whatever `reasons/__init__.py` exposes at top level (that file is **not in the observations**). Anyone writing `from reasons_lib.cli import main` is relying on a submodule that the star-import shim probably does **not** provide. That makes submodule-form queries (`from reasons_lib\.[a-z_]+ import`) especially valuable: those hits are either broken consumers or evidence that `reasons/__init__.py` eagerly imports its submodules.

Also check `pypi.org/project/reasons-lib/` — the *distinct* name (hyphen) may be unclaimed or squatted, which would make `import reasons_lib` ambiguous in the wild.

## 4. Dynamic-import searches

The repo's own dynamic mechanisms (from the observation) tell you exactly which call shapes to grep for, retargeted at `reasons_lib`. Sourcegraph `patterntype:regexp` is required because GitHub's code search regex is limited:

```
(?:import_module|__import__|find_spec)\s*\(\s*['"]reasons_lib patterntype:regexp
spec_from_file_location\s*\([^)]*reasons_lib patterntype:regexp
['"]reasons_lib(?:\.[\w.]+)?['"] patterntype:regexp
```

The plain string-literal query (`"reasons_lib"` inside quotes) is the catch-all: it covers `importlib.import_module("reasons_lib")`, `__import__('reasons_lib')`, `importlib.util.find_spec("reasons_lib")`, `pkgutil`/`pkg_resources` strings, `autodoc_mock_imports = ["reasons_lib"]` in `docs/conf.py`, and pytest invocations like `python -c "import reasons_lib"` in CI YAML or Dockerfiles.

Additional dynamic surfaces worth one query each:
- **Plugin/entry-point discovery** — `pyproject.toml` defines `[project.scripts]` (`reasons`, `reasons-mcp`) but **no `[project.entry-points]`** groups, so there is no documented hook for third-party extension loading. Still search `"reasons_lib"` under `path:*.cfg` / `entry_points`.
- **Namespace/package enumeration** — `pkgutil.iter_modules()` and `pkg_resources` scans won't contain the literal, so a literal-only search will under-count; pair it with a search for `import reasons as` / `from reasons import` and inspect repos that also import `ftl-reasons` (see §5).
- **Aliasing** — `imp = importlib.import_module; imp("reasons_lib")` defeats the regex. `select:repo` on the bare `reasons_lib` literal usually still catches the string.

## 5. PyPI / dependency-graph searches

| Surface | URL pattern | What it gives you | Constraint here |
|---|---|---|---|
| PyPI project page | `pypi.org/project/ftl-reasons/` | Version history, metadata, declared extras | PyPI has **no dependents tab** |
| GitHub dependents graph | `github.com/<owner>/<repo>/network/dependents` | Repos whose manifests pin `ftl-reasons` | **Blocked — the repo slug is not in the observations** |
| libraries.io | `libraries.io/pypi/ftl-reasons` | Dependent packages *and* repositories | Requires the distribution name, which you have |
| pypistats | `pypistats.org/packages/ftl-reasons` | Downloads only (no dependent identity) | Directional signal, not enumeration |

Two version facts shape the interpretation of any hit: `version = "0.59.0"` and `requires-python = ">=3.10"`. Any dependent pinned below `0.59.0`, or running Python 3.9, was adopting an older shim contract — and `CHANGELOG.md` gives you the timeline to correlate against.

Also note the extras (`mcp`, `api`, `vertex`, `cluster`, `pg`) in `pyproject.toml`: search `ftl-reasons[` to find dependents that opted into a specific integration surface, since those are the ones most likely to break when the shim is removed.

## 6. What's missing from the observations

1. **GitHub repository slug** — `CHANGELOG.md:60` proves GitHub Actions CI exists and `:8`/`:6`-era PRs are referenced, but no `owner/repo` appears. Without it you cannot construct `/network/dependents`, nor exclude the canonical repo from Sourcegraph queries.
2. **`reasons/__init__.py` content** — needed to know exactly which symbols `reasons_lib`'s star-import exposes, and therefore which submodule-import searches are meaningful.
3. **No actual marketplace result counts** — the zeros above are *intra-repo* zeros; the whole point of the task is external discovery, which hasn't been executed.
4. **No deprecation policy or removal target** for `reasons_lib` in `README.md` (the entire 199-line README documents only the `reasons` CLI — zero Python-API or `reasons_lib` mentions) or `CHANGELOG.md`. Without a sunset date, "who depends on the shim" has no enforcement consequence.
5. **No CI workflow file** in the observations to attach the search to — `workflow_search_refs` is empty, and no `.github/workflows/*.yml` content is included despite `CHANGELOG.md:60`.

## Topics to Explore

- [file] `reasons/__init__.py` — Determines exactly what `from reasons import *` re-exports, i.e. which `reasons_lib.*` names can actually resolve
- [general] `github-dependents-graph` — Needs the `owner/repo` slug to reach `github.com/<owner>/<repo>/network/dependents`, the highest-fidelity dependent list
- [general] `sourcegraph-regexp-dynamic-import-audit` — Run the `import_module|__import__|find_spec` regexp query with `select:repo` to enumerate dynamic consumers
- [file] `CHANGELOG.md` — Establish when `reasons_lib` was introduced and correlate dependent pin versions against the `0.59.0` current release
- [file] `reasons/cli.py` — The `main` entry point behind `[project.scripts]`; the supported public surface that shim users should migrate to

## Beliefs

- `reasons-lib-is-a-star-import-shim` — `reasons_lib/__init__.py` contains only a docstring and `from reasons import *`, with no other logic.
- `ftl-reasons-contains-reasons-lib` — `pyproject.toml`'s `[tool.setuptools]` `packages` list ships both `reasons` and `reasons_lib` as top-level packages.
- `reasons-lib-has-no-internal-importers` — No file in the repository matches `import reasons_lib` or `from reasons_lib` (0 matches).
- `dynamic-import-hits-are-unrelated-to-reasons-lib` — All 5 dynamic-mechanism matches are `importlib.metadata.version` lookups (`reasons/metadata.py:17`, `reasons/cli.py:13`) or `__import__("os")` in `tests/test_pg_dispatch.py` (lines 43, 59, 85).
- `docs-dependents-references-are-domain-concepts` — All 31 `dependents`/`PyPI`/`GitHub` doc matches refer to the TMS retraction cascade or CI/packaging history, not to package-dependent discovery.
- `pypi-distribution-name-is-ftl-reasons` — The published distribution is `ftl-reasons` (per `pyproject.toml` and `CHANGELOG.md:110`), distinct from the `reasons_lib` import path.
