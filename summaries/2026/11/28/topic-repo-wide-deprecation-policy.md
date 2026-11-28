---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Scan all modules, tests, and config for `warnings.warn`, `DeprecationWarning`, and shim patterns to determine whether docstring-only deprecation is project-wide.

## Direct Answer

**Yes — based on the scanned observations, deprecation signaling in this project is docstring/help-text-only, not runtime-enforced.** There is no use of `warnings.warn`, no `DeprecationWarning` class, no `pytest.warns`/`warnings.catch_warnings` assertions, and no `filterwarnings` config anywhere the scan covered. The only occurrences of the string "deprecat" are user-facing text (argparse `help=` strings and a keyword list), not executable deprecation logic.

## Evidence Breakdown

### 1. No runtime warning emission

`all_warnings_warn_calls` (pattern `warnings\.warn`) returned **0 matches across all modules, tests, and config**. If any code path was meant to warn callers at runtime, there is no such call. `DeprecationWarning` references are likewise **0** — so even if a warning were emitted, it wouldn't use the standard deprecation category.

### 2. Deprecation text exists, but only as user-facing strings

Three `[Dd]eprecat` hits, none of which are runtime signals:

| File | Line | What it is |
|---|---|---|
| `reasons/api.py` | 4349 | A **string in a keyword list** (`'outdated', 'deprecated', 'fragile', ...`) — likely a vocabulary used for tagging/classification, not a deprecation signal. |
| `reasons/cli.py` | 3211 | `help="(deprecated alias for --domain-id)"` — an **argparse help string**. |
| `reasons/cli.py` | 4027 | `sub.add_parser("research", help="Alias for 'repair' (deprecated)")` — another **argparse help string**. |

These tell a user reading `--help` that something is deprecated, but invoking the deprecated alias does not warn at runtime (consistent with the zero `warnings.warn` count).

### 3. No test-side warning expectations

`test_warning_expectations_and_filters` (pattern `pytest\.warns|warnings\.catch_warnings|filterwarnings`) returned **0 matches**. This means:
- No test asserts that a deprecation warning is emitted.
- No test suppresses warnings.
- Nothing prevents `DeprecationWarning` from being visible.

So the deprecation contract, if any, is not exercised by tests.

### 4. No project-level warning config

The **full contents of `pyproject.toml`** (35 lines) were read. `[tool.pytest.ini_options]` contains only:

```toml
testpaths = ["tests"]
```

There is **no `filterwarnings` entry**, no warning-as-error policy, no `-W` config. Combined with the empty test-side matches, the project has no configuration surface for deprecation enforcement.

### 5. Shim/legacy structure: `reasons_lib` exists but no import shim found

Notable mixed signal:

- `pyproject.toml` **declares two packages**: `packages = ["reasons", "reasons_lib"]`.
- But the observation `legacy_reasons_package_imports_canonical_lib` (pattern `reasons_lib`) returned **0 matches**.

Two readings:
1. The scanner ran only against `reasons/` modules and `tests/`, not `pyproject.toml`, and `reasons_lib` source is genuinely a separate legacy package with no cross-imports.
2. The scan is incomplete (see caveats).

Either way, no shim pattern (import forwarding, `DeprecationWarning` on import, etc.) was observed.

### 6. The canonical package itself has no deprecation markers

`reasons/__init__.py` (all 59 lines read) defines `Justification`, `Node`, and `Nogood` dataclasses — no module-level deprecation notice, no `__getattr__` shim for legacy attributes. `reasons/api.py`'s module docstring (lines 1–200, part of 6316 total lines) describes the functional API but contains no deprecation notice.

## Verdict

The data supports a stronger claim than "docstring-only": it's **help-text-only**, and only for two CLI aliases (`--domain-id` alias and the `research` subparser). There is no project-wide runtime deprecation mechanism. Any existing deprecation policy is purely advisory documentation and is invisible to programmatic callers.

## Caveats — What the observations do **not** cover

- **`reasons/api.py` beyond line 200** — the file is 6316 lines but only 200 were read; a `warnings.warn` or `DeprecationWarning` could exist later in the file (though the project-wide `warnings.warn` scan returned 0, so this is unlikely).
- **The `reasons_lib` package contents** — existence is confirmed by `pyproject.toml`, but no file listing or `__init__.py` was read.
- **The `tests/` directory source** — only the `testpaths` config was seen; no test file was read directly (the `warnings.warn` and `pytest.warns` scans cover this, but a manual read would confirm intent).
- **Other config files** — only `pyproject.toml` was read; `pytest.ini`, `tox.ini`, `setup.cfg`, `.flake8`, and CI workflows were not scanned for `-W`/`filterwarnings`.

## Topics to Explore

- [file] `reasons/cli.py` — Read around lines 3211 and 4027 to confirm the deprecated aliases have no runtime warning path and understand how `--domain-id` maps to its canonical option.
- [file] `reasons_lib/__init__.py` — Establish whether `reasons_lib` is a real legacy package, a shim, or dead config; check for import forwarding or `DeprecationWarning` on import.
- [file] `reasons/api.py` — Scan lines 200–6316 for any deprecation markers, especially around resources re-exported from `reasons/__init__.py`.
- [repo] `tests/` — Verify no test asserts deprecation behavior and check whether deprecated CLI aliases are covered at all.
- [general] `warning-filter-config` — Check `pytest.ini`, `tox.ini`, `setup.cfg`, and CI workflow files for `-W error`/`filterwarnings` overrides the scan may have missed.

## Beliefs

- `no-warnings-warn-calls-exist` — The pattern `warnings.warn` has zero matches across all scanned modules, tests, and config.
- `no-deprecationwarning-references-exist` — `DeprecationWarning` is never referenced anywhere in the scanned codebase.
- `deprecation-signaling-is-help-text-only` — The three "[Dd]eprecat" hits are argparse `help=` strings (`reasons/cli.py:3211`, `reasons/cli.py:4027`) or a keyword-list entry (`reasons/api.py:4349`), not runtime signals.
- `deprecation-is-not-test-covered` — No `pytest.warns`, `warnings.catch_warnings`, or `filterwarnings` usage exists, so no test enforces or suppresses deprecation warnings.
- `pytest-config-has-no-warning-filters` — `[tool.pytest.ini_options]` in `pyproject.toml` contains only `testpaths = ["tests"]`, with no `filterwarnings` key.
- `reasons-lib-is-packaged-but-uncross-referenced` — `pyproject.toml` declares `packages = ["reasons", "reasons_lib"]`, yet the `reasons_lib` pattern produced zero matches against scanned source.
