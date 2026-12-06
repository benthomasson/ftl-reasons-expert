---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Ruff/vulture/Pyright rule sets that can catch aliased `import_module`, `find_spec`, and `__getattr__`-based lazy imports that plain grep misses.

# Catching Aliased Dynamic Imports: Rule Sets Beyond Grep

## What the observations establish

Before choosing rules, note what the repo actually contains today:

- `pyproject.toml` has **no** `[tool.ruff]`, `[tool.pyright]`, `[tool.vulture]`, or `[tool.mypy]` sections. The only tool config is `[tool.pytest.ini_options]` (lines ~30–35) and `[tool.setuptools]` (lines ~28–30).
- `grep_import_module_usage`, `grep_find_spec_usage`, and `grep_getattr_definitions` all return **0 matches** — no aliased `importlib.import_module(...)`, `importlib.util.find_spec(...)`, or module-level `__getattr__` exists right now.
- The one import that a star-pattern rule would flag is `reasons_lib/__init__.py` line 1:
  ```python
  from reasons import *  # noqa: F401,F403
  ```
  It is explicitly suppressed today.
- The only CI job is `.github/workflows/tests.yml`; grep for `ruff|vulture|pyright|mypy` returns zero matches — no static analysis currently runs.

So the honest answer is: **the rule sets below are what you would add to *keep* catching aliased dynamic imports going forward.** None of them fire today because no such pattern exists — but if a contributor adds one, none of the existing tooling (grep, pyproject config, or CI) would notice.

## Why plain grep misses aliased dynamic imports

Every dynamic-import pattern defeats a simple text search for `import_module` / `find_spec` / `__getattr__`:

| Pattern | Why grep misses it |
|---|---|
| `from importlib import import_module as im; im("foo")` | Only identifier is `im` |
| `import importlib as il; il.import_module(name)` | Alias `il` |
| `getattr(importlib, "import_module")` | Function name never appears as an attribute token |
| `if importlib.util.find_spec("psycopg") is not None` | `find_spec` appears, but grep on `import_module`/`find_spec` alone misses the *guard site* if the helper is wrapped |
| Module-level `__getattr__` that imports lazily | Needs AST context: `def __getattr__(name)` at module scope (PEP 562) |
| Strings passed through f-strings or config-driven names | No literal token to match |

Ruff, vulture, and Pyright all operate on the AST, but — importantly — **none of them is a dedicated dynamic-import detector.** What you get is the union of three weaker capabilities: (1) banning the *callable* (so aliasing must be blocked at the import site), (2) flagging structural symptoms (`__getattr__`, `__all__`, star imports), and (3) `noqa` hygiene. Combining them (plus CI) is what actually catches the aliasing.

## Ruff

Ruff does not have a single rule that says "you called `importlib.import_module`." The relevant ruleset is a small, deliberate cluster.

### `TID251` — banned API (`flake8-tidy-imports`)

This is the only Ruff rule that directly targets the aliasing problem. Configure it to **ban the import itself**, so any file that imports `importlib.import_module` (under any alias) fails lint:

```toml
[tool.ruff.lint.flake8-tidy-imports.banned-api]
"importlib.import_module".msg = "Use explicit imports; open a PR to add a feature-detection utility."
"importlib.util.find_spec".msg = "Use the project's optional-dependency probe, not find_spec directly."
```

- `from importlib import import_module as im` → flagged at the import (the alias is irrelevant; the source path is matched).
- `import importlib; importlib.import_module(...)` → flagged at the attribute use site.
- `getattr(importlib, "import_module")` → not caught by `TID251` directly, but see `TID252`/`PLC0415` below.

This policy is the closest thing to "no aliased `import_module`" without writing a custom rule. The cost: it requires maintainers to route any legitimate dynamic import through one whitelisted module.

### `TID252` — relative imports ban

Not directly about aliasing, but when combined with `TID251`, it removes one of the two ways to reach `importlib` (relative re-exports from a helper).

### `TID253` — banned module-level imports

Ban specific modules at **module scope only** — useful if you want to permit `importlib` inside a single helper but not sprinkled at the top of every file:

```toml
[tool.ruff.lint.flake8-tidy-imports]
banned-module-level-imports = ["importlib"]
```

### `PLC0415` — import-outside-top-level (`pylint`)

Flags `import x` inside functions/methods. Aliased dynamic imports are usually function-scoped; this rule won't catch `importlib.import_module`, but it will catch the sibling pattern `def f(): import foo` that lazy imports often replace. Paired with `TID251` it closes that gap.

### `F401` / `F403` / `RUF100`

- `F403` already fires on `reasons_lib/__init__.py` line 1 (`from reasons import *`); it's suppressed via `# noqa: F401,F403`.
- `RUF100` (unused-noqa) will flag stale `noqa` directives — currently this file's `noqa` is *used*, so it's silent today, but it will catch regressions when the star import is later removed.
- `F401` won't flag `from importlib import import_module as im` if `im` is used — but combined with `TID251` the import line itself is flagged regardless.

### Rules Ruff does **not** have

There is no `RUF` rule for `find_spec`, no rule for PEP 562 `__getattr__`, and no rule that resolves strings passed to dynamic importers. Ruff's `S` (bandit) rules cover `eval`/`exec` but not `importlib`.

## Vulture

Vulture is name-graph based, not call-path based. Its useful contribution is dead-code detection, and it exposes two rules that interact with aliasing:

- **Unused imports** — `from importlib import import_module as im` with `im` never called is flagged. But once `im` is called with a string, vulture sees `im` as used and stops looking. It cannot tell that the *string target* is unreachable.
- **`--ignore-names` / whitelist** — the fix mechanism. It's the reason a vulture whitelist (`vulture_whitelist.py`) is often needed once dynamic access is introduced, because vulture will otherwise flag PEP 562 `__getattr__`-served attributes as unused.

Practical vulture setup for this repo:

```toml
[tool.vulture]
min_confidence = 80
paths = ["reasons", "reasons_lib"]
ignore_names = ["visit_*", "do_*"]
```

Vulture will produce **false positives** on any future module-level `__getattr__` that serves symbols (the attributes look unused because vulture can't resolve the constant string in `getattr(module, "Foo")`). Expect to add whitelist entries rather than treat those hits as bugs.

## Pyright

Pyright cannot follow `importlib.import_module("literal")` — this is a documented limitation of static type checkers. What it *can* do is flag the surrounding structural symptoms.

Relevant settings (under `[tool.pyright]`, which is absent today):

- `reportUnusedImport` — same as `F401`.
- `reportMissingImports` — a `from importlib import *` dynamic surface won't be caught, but a literal `import importlib.util` will be resolved; typically `warning`.
- `reportUnsupportedDunderAll` — **directly relevant to `reasons_lib/__init__.py` line 1**. Star imports populate `__all__` implicitly; Pyright flags unsupported manipulations of `__all__` (e.g., `__all__ += ...`, `__all__.extend(...)`) which is exactly the pattern that a lazy import facade tends to add.
- `reportPrivateImportUsage` — flags importing private symbols from `reasons` via the star facade; will surface if the lazy `__getattr__` later exposes names not in `__all__`.
- `reportImportCycles` — many lazy-import refactors are introduced to break cycles; this rule tells you whether the cycle actually exists and whether the lazy import is necessary.
- **PEP 562 support**: Pyright understands module-level `__getattr__` and will type-check attributes served by it if the return type is annotated. It does **not** flag the pattern as suspicious; you cannot use Pyright to forbid lazy imports.

The takeaway from Pyright is the same as vulture: it's a hygiene signal, not a dynamic-import detector.

## Detection matrix

| Pattern | Ruff | Vulture | Pyright |
|---|---|---|---|
| `from importlib import import_module as im` | `TID251` (banned-api) | unused-import only | `reportUnusedImport` |
| `importlib.import_module("x")` | `TID251` | — | — |
| `getattr(importlib, "import_module")("x")` | — | — | — |
| `importlib.util.find_spec("psycopg")` | `TID251` (ban `find_spec`) | — | — |
| `def __getattr__(name): ...` at module scope | — (no rule) | false positive | `reportUnsupportedDunderAll` only if `__all__` touched |
| `from reasons import *` (existing) | `F403` + `RUF100` | — | `reportUnsupportedDunderAll` |
| Function-scoped `import foo` | `PLC0415` | — | — |

The one thing **none** of the three tools catch is `getattr(pkg, "import_module")("x")` or an alias resolved through `setattr`. For that, the only reliable option is a custom Semgrep/AST rule — outside the scope of these three tools. This is worth flagging in the PR guidelines as a residual gap.

## What's missing from the observations

The observations do not include:

- A `[tool.ruff]` or `[tool.pyright]` block — because none exists.
- The contents of `.github/workflows/tests.yml` — only that it exists.
- The bodies of `reasons/cli.py` and `reasons/mcp_server.py`, which are the entry points declared in `[project.scripts]` and the most likely future homes of `find_spec`-style optional-dependency probing.
- Any other file that imports from the `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, or `llm` optional dependency groups. `pyproject.toml` lists eight of these — they are exactly the surface where `find_spec` is normally introduced.
- The `reasons` package's full source tree — only `reasons/__init__.py` (dataclasses) and `reasons_lib/__init__.py` (star re-export) were read.

To answer the "is it being done here?" question rather than the "what would catch it?" question, I would need to read `reasons/cli.py`, `reasons/mcp_server.py`, and grep the remaining `reasons/*.py` for `importlib.` and `Optional[...]`-guarded imports.

## Topics to Explore

- [file] `reasons/cli.py` — The `reasons` script entry point; likely location for optional-dependency probing via `find_spec` for the `pg`, `mcp`, or `llm` extras
- [file] `reasons/mcp_server.py` — The `reasons-mcp` entry point; the `mcp` optional dependency is the kind of package that encourages a lazy/optional import and is a candidate for `__getattr__`-based access
- [file] `reasons_lib/__init__.py` — Contains the only surviving `# noqa: F401,F403` on line 1, marking the star-import surface that any `TID`/`F403` rule set must reason about
- [file] `.github/workflows/tests.yml` — The sole CI job; adding Ruff (`TID251`, `PLC0415`), Pyright (`reportUnsupportedDunderAll`), and Vulture here is what makes any rule set actually enforceable
- [general] `semgrep-dynamic-import-policy` — Write the residual `getattr(importlib, "import_module")(...)` pattern rule that Ruff/Vulture/Pyright cannot express

## Beliefs

- `no-static-analysis-configured` — `pyproject.toml` contains no `[tool.ruff]`, `[tool.pyright]`, `[tool.vulture]`, or `[tool.mypy]` sections, so none of the discussed rules are currently active.
- `no-dynamic-import-patterns-present` — Grep for `import_module`, `find_spec`, and `__getattr__` returns zero matches across the repo, so aliased dynamic imports are not currently used.
- `star-import-in-reasons-lib-init-suppressed` — `reasons_lib/__init__.py` line 1 is `from reasons import *  # noqa: F401,F403`, the only live `F403` suppression and the focus of `RUF100` and `reportUnsupportedDunderAll`.
- `ci-lacks-static-analysis` — The only workflow, `.github/workflows/tests.yml`, does not invoke `ruff`, `vulture`, `pyright`, or `mypy` (grep for those names in workflows returned zero matches).
- `optional-dependencies-enable-find-spec-probing` — `pyproject.toml` declares eight optional extras (`pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) that are the natural source of future `find_spec`-based import guards.
