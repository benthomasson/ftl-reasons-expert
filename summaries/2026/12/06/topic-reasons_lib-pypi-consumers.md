---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Scan PyPI dependents / download stats / downstream repos for `import reasons_lib` to size the actual external blast radius before any deletion.

# Sizing the External Blast Radius of `reasons_lib`

## Short answer: the scan as described cannot be run, and would return a false negative if it were

There is **no PyPI dependents / download-stats / downstream-repo scanning capability anywhere in this repo**. The search for `(?i)(pypi|pypistats|download stats|dependents|downstream|blast radius|library.io|libraries.io)` returned **0 matches** (`search_external_scanning_terms.total_count: 0`). The only automation present is `.github/workflows/tests.yml` — a single test workflow, not a usage-intelligence pipeline.

More importantly, **`reasons_lib` is not a PyPI distribution**, so "scan PyPI dependents for `reasons_lib`" is a category error:

- `pyproject.toml` `[project]` declares exactly one name: `name = "ftl-reasons"` (version `0.59.0`).
- `[tool.setuptools] packages = ["reasons", "reasons_lib"]` ships both top-level packages inside that **single wheel**.
- There is no second `[project]` table, no separate build target, and no `reasons-lib` distribution on PyPI.

Every PyPI-ecosystem index (libraries.io, deps.dev, pypistats, PyPI JSON) keys on **distribution name**, not import name. Querying them for `reasons_lib` returns nothing — not because nobody uses it, but because the resolver has never heard of it. Querying them for `ftl-reasons` tells you how many projects depend on the *distribution*, which cannot distinguish `import reasons` from `import reasons_lib`.

## What the observations actually establish

| Fact | Evidence |
|---|---|
| The shim is 3 lines, no logic | `reasons_lib/__init__.py`, `total_lines: 3` |
| It re-exports `*` from `reasons` | `reasons_lib/__init__.py` line 2: `from reasons import *  # noqa: F401,F403` |
| Its docstring already tells users to migrate | line 1: `"""Backwards-compatibility shim — use ``import reasons`` instead."""` |
| It ships in the same wheel as `reasons` | `pyproject.toml` `[tool.setuptools] packages = ["reasons", "reasons_lib"]` |
| It has **no runtime dependencies** | `pyproject.toml` `dependencies = []` |
| It emits **no deprecation warning** | the full 3-line file contains no `warnings.warn` |
| The rename rationale is documented | `CLAUDE.md` "What This Is": *"Previously called `rms` — renamed…"* |
| It is explicitly labelled a compat shim | `CLAUDE.md` Project Structure: `reasons_lib/  # backwards-compat shim — re-exports from reasons/` |

Two consequences follow immediately:

1. **No runtime signal exists.** Because the shim never warns, a user on `import reasons_lib` gets no feedback and cannot self-report. You have zero telemetry. Static scanning of public source is the *only* observable channel.
2. **Surface area is inherited.** `from reasons import *` means the shim exposes whatever `reasons/__init__.py` exports (`__all__`, or all non-underscore names). The observation set does **not** include `reasons/__init__.py`, so the shim's actual public API is unknown here.

## A data-integrity warning before you trust any "0 results"

`search_reasons_lib_references` reports `total_count: 0` for the pattern `reasons_lib`. That is **provably wrong** for this repo, since the literal token appears in at least three observed artifacts:

- `pyproject.toml` — `packages = ["reasons", "reasons_lib"]`
- `CLAUDE.md` — `# importable as \`import reasons\` (also aliased as reasons_lib for backwards compat)` and `reasons_lib/  # backwards-compat shim`
- the file path `reasons_lib/__init__.py` itself

So the search was **scoped or filtered** (likely ignoring `.md`, `.toml`, and path components). If the same tooling is used to conclude "nothing internally references it," that conclusion is unsafe. Verify the scope (glob set, `.gitignore` handling) before relying on any zero-count result — that caveat applies to the external scan design too.

## The scan you should actually run — in layers of decreasing certainty

### Layer 1 — Distribution-level signals (PyPI, keyed on `ftl-reasons`)

```bash
# Download counts by version/day — reveals whether 0.59.x is actively pulled
curl -s https://pypistats.org/api/packages/ftl-reasons/recent
curl -s https://pypistats.org/api/packages/ftl-reasons/overall

# Dependent count (aggregated from GitHub manifests, not imports)
curl -s https://api.deps.dev/v3alpha/systems/pypi/packages/ftl-reasons

# Release timeline — when did reasons_lib first ship, and when did `reasons` appear?
curl -s https://pypi.org/pypi/ftl-reasons/json | jq '.releases | keys'
```

**What this buys you:** an upper bound on the *population* of installs and a timeline. **What it cannot buy you:** any distinction between the two import names. Treat this as a ceiling, never as the answer.

### Layer 2 — Source-level scan (the *only* way to find `import reasons_lib`)

```bash
# GitHub code search API (requires token; unauthenticated returns 401)
# Matches any of: import reasons_lib / from reasons_lib import X
gh api -X GET search/code -f q='reasons_lib in:file language:python' --paginate

# grep.app (public, no auth, searches indexed OSS)
curl -s 'https://grep.app/api/search?q=reasons_lib'

# BigQuery GitHub dataset — broadest recall, most expensive
# SELECT repo_name, path FROM `bigquery-public-data.github_repos.contents`
# WHERE REGEXP_CONTAINS(content, r'(from|import)\s+reasons_lib')
```

**Blind spots to state explicitly in your report:** private repos, vendored wheels, `pip download` mirrors, container images, and anyone importing via `importlib.import_module("reasons_lib")` string indirection.

### Layer 3 — Manifest pivot (find dependents, then grep them)

Search dependency manifests for the *distribution* name, then re-grep that smaller repo set for the *import* name:

```bash
gh api -X GET search/code -f q='"ftl-reasons" in:file filename:requirements.txt'
gh api -X GET search/code -f q='"ftl-reasons" in:file filename:pyproject.toml'
```

This is the highest-signal/lowest-noise path: `reasons_lib` is a distinctive token, but `ftl-reasons` in a manifest tells you a project is a *real* dependent rather than a passing mention in a blog or issue.

### Layer 4 — Bound the risk by release history instead of by scan

Given `CLAUDE.md` states the tool was renamed (`rms` → `reasons`) because of an LLM ablation result, `reasons_lib` almost certainly exists for users who pinned **pre-rename** import paths. The actual blast radius is therefore:

> (installs of `ftl-reasons` versions that predate `import reasons`) ∩ (repos that never migrated)

That intersection is small if the rename happened early and the package is at `0.59.0`. Cross-reference the PyPI release timeline from Layer 1 against the git history of `reasons_lib/__init__.py` — if the shim is untouched since introduction, it was never a hot migration path.

### Layer 5 — Convert silence into signal before deleting

The decisive gap is the **missing `warnings.warn`**. Before any removal:

1. Add `DeprecationWarning` to `reasons_lib/__init__.py` and ship it for **one minor release** (`0.60.0`). This costs nothing and changes an unobservable unknown into a user-visible, reportable event.
2. Wait one release cycle. Absence of reports is weak evidence, but presence is *strong* counter-evidence — cheap asymmetric information.
3. Removing the package from `[tool.setuptools] packages` is a **breaking change for any `import reasons_lib`** (`ModuleNotFoundError` at import time, not at call time). Under semver, that is `1.0.0`, not `0.60.0`.

### The 3-line alternative

`reasons_lib/__init__.py` is 3 lines, zero dependencies (`dependencies = []`), and zero maintenance cost. The shim already carries its own migration message in the docstring. The expected value of the scan is likely *negative* once you price the engineering time against the cost of keeping three lines. If you still want to delete it, you need a stated policy — e.g. "shims are retained for 12 months from rename" — because you will never get a precise number.

## What the observations are missing

- **`reasons/__init__.py` contents** — defines what `from reasons import *` actually exposes; without it the shim's public API is unspecified.
- **`.github/workflows/tests.yml` contents** — does CI build the wheel and assert `import reasons_lib` succeeds? If yes, deletion is caught internally; if no, it isn't.
- **Any test importing `reasons_lib`** — none appears in the `tests/` listing in `CLAUDE.md`, suggesting **no internal contract test guards the shim**. That is itself a finding.
- **Git history of `reasons_lib/__init__.py`** — needed for the "when did this become vestigial" bound.
- **Test-count discrepancy** — `README.md` claims 2,149 tests; `CLAUDE.md` claims 211. Unreconciled, and relevant because it tells you how much the docs can be trusted as ground truth for a risk decision.

## Topics to Explore

- [file] `reasons/__init__.py` — Defines `__all__` and the names that `from reasons import *` re-exports, i.e. the shim's real API surface
- [file] `.github/workflows/tests.yml` — The only workflow; confirms whether CI exercises `import reasons_lib` after building the wheel
- [general] `ftl-reasons-pypi-history` — Release timeline from the PyPI JSON API, to bound blast radius by "versions predating `import reasons`" rather than by an unanswerable scan
- [general] `github-code-search-reasons-lib` — The only channel that can actually observe `import reasons_lib` in downstream repos; must be run authenticated and with blind spots documented
- [general] `deprecation-shim-policy` — Whether to add `warnings.warn(DeprecationWarning)` before removal, converting an unobservable unknown into a reportable signal

## Beliefs

- `reasons-lib-is-not-a-pypi-distribution` — `pyproject.toml` `[project]` declares only `ftl-reasons`; `reasons_lib` ships as a subpackage of that single wheel via `[tool.setuptools] packages`, so no per-package PyPI dependents query exists.
- `reasons-lib-shim-reexports-reasons` — `reasons_lib/__init__.py` line 2 is `from reasons import *`, making the shim's public surface identical to `reasons/__init__.py`'s exported names.
- `reasons-lib-shim-emits-no-deprecation-warning` — The full 3-line `reasons_lib/__init__.py` contains no `warnings.warn` call, so runtime import of the shim is completely silent.
- `repo-has-no-external-scan-tooling` — The `pypi|pypistats|dependents|downstream|libraries.io` pattern search returned 0 matches, and the sole workflow is `.github/workflows/tests.yml`.
- `reasons-lib-reference-search-is-incomplete` — The `reasons_lib` search returned 0 matches despite `pyproject.toml`, `CLAUDE.md`, and the `reasons_lib/__init__.py` path all containing the token, so the search scope is not repo-wide.
- `reasons-lib-has-no-runtime-dependencies` — `pyproject.toml` sets `dependencies = []`, so removing the shim introduces no dependency-resolution side effects.
