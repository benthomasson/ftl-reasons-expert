---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: No `DeprecationWarning` exists anywhere today; a strategy would need to be introduced from scratch alongside a `CONTRIBUTING.md` policy.

## Explanation

The observations paint a consistent picture: this repo has **no runtime deprecation machinery of any kind today**, and no written policy to define what "deprecated" should mean. Introducing a strategy would be greenfield work, not a refactor.

### 1. The warning infrastructure is completely absent

Two independent searches confirm this from different angles:

- `search_deprecation_warning_classes` (pattern `DeprecationWarning|PendingDeprecationWarning|FutureWarning`) returned **0 matches**. Not a single module references the standard library's deprecation warning categories.
- `search_warning_calls` (pattern `warnings\.warn|warn\(`) returned **0 matches**. Even if `warnings` were imported somewhere, nothing ever calls `warn()`.

So there is no existing convention to extend — no helper module, no decorator, no `stacklevel=` idiom, nothing to imitate. The first PR would have to establish the pattern.

### 2. The only "deprecation" today is human-readable help text in the CLI

`search_deprecation_text` found 3 hits, but only two are about API lifecycle, and both are argparse `help=` strings:

- `reasons/cli.py:3211` — `help="(deprecated alias for --domain-id)"` — a flag alias whose deprecation exists only as prose in `--help` output.
- `reasons/cli.py:4027` — `p = sub.add_parser("research", help="Alias for 'repair' (deprecated)")` — a whole subcommand kept as an alias, again marked only in the help string.

These are advisory: nothing warns at runtime, nothing appears in `stderr`, and nothing is discoverable programmatically by a caller or a test.

The third hit, `reasons/api.py:4349` — `'outdated', 'deprecated', 'fragile', 'brittle', 'hack', 'workaround',` — is almost certainly **not** a deprecation mechanism at all. Those words sit in a vocabulary list alongside qualifiers like `fragile`/`brittle`/`hack`, which reads like a text-classification or heuristic-quality signal applied to node text. The observations don't include the enclosing function, so treat that as inference rather than fact.

Note also the version floor: `pyproject.toml` declares `requires-python = ">=3.10"`, and `dependencies = []`. That means:

- PEP 702's stdlib `@warnings.deprecated` decorator is not reliably available (3.13+ only).
- `typing_extensions.deprecated` would require adding the project's **first** runtime dependency.
- `argparse.add_argument(deprecated=...)` is likewise 3.13+, so the CLI's help-text-only approach is what's compatible with the stated floor.

The zero-dependency constraint makes stdlib `warnings.warn(..., DeprecationWarning, stacklevel=2)` the only viable substrate for a hand-rolled decorator.

### 3. There is no policy document — and no `CONTRIBUTING.md` in the tree

The single "contribut" hit, `reasons/derive.py:111` (`ALL contributing agents agree."""`), is a docstring phrase inside the derivation logic — unrelated to contribution guidelines.

The root directory listing (dirs `costs/`, `reasons/`, `reasons_lib/`, `tests/`) contains no `CONTRIBUTING.md`, no `docs/` directory, and no `CHANGELOG`. `README.md` (199 lines) documents core concepts, usage, and commands, plus a test invocation and a reference to Doyle 1979 — but says nothing about API stability, versioning guarantees, or a deprecation window. `pyproject.toml` is 35 lines and carries only packaging metadata, entry points, and a single `[tool.pytest.ini_options]` block with `testpaths = ["tests"]`.

**Caveat worth stating plainly to your colleague:** the root listing is truncated (`total_entries: 143`, cut off at `tests/test_export_markdown.py`), so absence of `CONTRIBUTING.md` cannot be proven from that field alone. Likewise the three pattern searches appear to have only surfaced `.py` matches — a policy could theoretically exist in a `.md`/`.rst` file that these patterns didn't scan. Both gaps should be closed before claiming "there is no policy."

### 4. Scope questions a from-scratch strategy must answer first

The codebase shape adds two decisions that a naive `warnings.warn` rollout would miss:

- **Which package tree is canonical?** `pyproject.toml` ships `packages = ["reasons", "reasons_lib"]`, and both trees contain the same 44 module names (`api.py`, `cli.py`, `derive.py`, … `verify.py`). Any deprecation shim placed in `reasons/api.py` must either be mirrored in `reasons_lib/api.py` or explicitly scoped away from it. `reasons_lib`'s purpose (compat shim vs. vendored fork) isn't determinable from these observations.
- **Which surface is public?** Two entry points are declared in `[project.scripts]` (`reasons = "reasons.cli:main"`, `reasons-mcp = "reasons.mcp_server:main"`), and `reasons/api.py` is a 6,316-line module explicitly documented as "standalone functions that any Python caller can use" (`init_db` at the top of the file, `ensure_namespace`, `list_namespaces`, the `_with_network` context manager, `_pg_dispatch` backend switch — see lines 1–250). Deprecation policy should target these boundaries, not internal modules.

### 5. Tests would surface new warnings immediately — and there's no filter config

`[tool.pytest.ini_options]` has only `testpaths`. There is no `filterwarnings` entry, so as soon as `warnings.warn(DeprecationWarning, ...)` lands, every test exercising a deprecated path will start emitting output (and, if anyone later sets `-W error`, failing). A complete strategy therefore includes a pytest policy — typically `filterwarnings = ["error::DeprecationWarning"]` plus explicit `pytest.warns(...)` assertions per shim — which is a change to `pyproject.toml`, not just to Python modules.

### Summary

| What exists | Where | Machine-actionable? |
|---|---|---|
| Two CLI aliases labelled "deprecated" in `help=` | `reasons/cli.py:3211`, `reasons/cli.py:4027` | No |
| A word in a heuristic vocabulary list | `reasons/api.py:4349` | No (unrelated) |
| `DeprecationWarning` / `warnings.warn` usage | — | None (0 matches) |
| `CONTRIBUTING.md` / deprecation policy | — | Not found in observations |
| Warning-filter test config | `pyproject.toml` `[tool.pytest.ini_options]` | Missing |

Introducing a strategy means simultaneously adding (a) a `warnings.warn`-based helper module, (b) a `CONTRIBUTING.md` defining the deprecation window and naming convention, (c) application at the `api.py` / `cli.py` boundaries in **both** package trees, and (d) a pytest `filterwarnings` regime to keep the 211-test suite clean.

## Topics to Explore

- [file] `reasons/cli.py` — The two and only deprecation markers live here at lines 3211 and 4027; read the surrounding argparse setup to see how aliases (`--domain-id`, `research`→`repair`) are wired today.
- [function] `reasons/api.py:init_db` — Representative public API entry point showing the `_pg_dispatch` / `_with_network` pattern that any deprecation decorator would need to wrap consistently.
- [file] `reasons_lib/cli.py` — The mirrored tree; determine whether it is a compat shim, a fork, or dead code before deciding whether deprecation shims must be duplicated.
- [file] `pyproject.toml` — 35 lines defining `requires-python = ">=3.10"`, empty `dependencies`, dual `packages`, and the warning-filter-free pytest block; the constraint source for any strategy.
- [general] `deprecation-policy-design` — Decide the deprecation window, version-bump signaling given `version = "0.58.0"`, and whether to add `typing_extensions` as the project's first runtime dependency.

## Beliefs

- `no-deprecation-warning-classes-present` — Searching for `DeprecationWarning`, `PendingDeprecationWarning`, and `FutureWarning` yields 0 matches across the codebase.
- `warnings-warn-never-invoked` — Searching for `warnings\.warn|warn\(` yields 0 matches, so no runtime warning is ever emitted today.
- `deprecation-markers-are-cli-help-text-only` — Both lifecycle-related deprecation hits (`reasons/cli.py:3211`, `reasons/cli.py:4027`) are argparse `help=` strings, not runtime signals.
- `api-py-deprecated-token-is-not-deprecation-machinery` — The `deprecat` hit at `reasons/api.py:4349` is an element of a word list containing `outdated`, `fragile`, `brittle`, `hack`, and `workaround`, consistent with text heuristics rather than API lifecycle.
- `dual-package-trees-share-the-deprecation-surface` — `pyproject.toml` declares `packages = ["reasons", "reasons_lib"]`, and both trees contain the same 44 module names, so a shim in one tree does not automatically cover the other.
- `pytest-config-lacks-warning-filters` — `[tool.pytest.ini_options]` in `pyproject.toml` contains only `testpaths = ["tests"]`; no `filterwarnings` key exists to govern newly introduced warnings.
