---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Whether devs run `pip install -e .` locally; if not, the eager-evaluation of `_pkg_version` at line 3204 will crash the whole CLI, not just `--version`

# Whether `pip install -e .` is required (and whether omitting it crashes the whole CLI)

## Short answer

Based on the observations, **the concern is valid**. The `_pkg_version('ftl-reasons')` call is **eagerly evaluated when the argument parser is constructed**, and nothing in the excerpted code wraps it in `try/except`. If `ftl-reasons` distribution metadata is not installed, `importlib.metadata.version` raises `PackageNotFoundError`, and because it fires during startup — before any subcommand dispatch — every CLI invocation would crash, **not just `--version`**.

However, the observations do *not* fully prove that devs actually skip `pip install -e .`. What they do show is that the documented local workflow tells devs to do it, while CI’s install behavior is unclear.

## What the code actually shows

### 1. The call site is eager, not lazy

```
reasons/cli.py:13   from importlib.metadata import version as _pkg_version
reasons/cli.py:3395 parser.add_argument("--version", action="version",
                                        version=f"%(prog)s {_pkg_version('ftl-reasons')}")
```

- Line 13 is just an import; it doesn't raise if the dist is missing — only the *call* raises.
- Line 3395 passes `_pkg_version('ftl-reasons')` directly as an argument to `add_argument(...)`. The f-string is evaluated **before** `add_argument` runs, which means it is evaluated when the parser is built. `argparse`'s `action="version"` is only lazy at *print* time, not at *build* time.
- So the evaluation happens during parser construction (i.e., inside the `build_parser`/`main` path), not when the user passes `--version`. If that construction raises, no subcommand ever gets a chance to run.

**Note on line numbers:** the prompt refers to line 3204, but the observation `cli_context_line_3204` shows lines 3180–3260 containing `cmd_repair_smuggled` and the start of `cmd_repair` — no `_pkg_version` there. The actual match is at **line 3395**. The concern is still valid; the cited line number appears stale.

### 2. What triggers the crash

`importlib.metadata.version("ftl-reasons")` looks up the **distribution metadata** (`*.dist-info` / `*.egg-info`) that `pip install` (including `pip install -e .`) creates. Merely having `reasons/` on `sys.path` (e.g., running `python reasons/cli.py` or `python -m reasons.cli` from a checkout) is not sufficient — there will be no distribution named `ftl-reasons` in the environment, so `PackageNotFoundError` is raised.

Nothing in the observed code catches that exception. If the surrounding `main()` also doesn't catch it, it propagates and aborts the process before dispatch.

### 3. Evidence about local dev workflow

```
CONTRIBUTING.md:13   pip install -e ".[test]"
```

This is the only documented install command in the repo. So the intended workflow *does* install editable. Whether individual developers follow it is not observable from the codebase — but any developer who runs `python -m reasons.cli …` from a bare checkout is exposed to the crash.

### 4. Evidence about CI

```
ci_install_commands: pattern "pip install|uv pip install|poetry install|pipenv install"
                     matches: []   total_count: 0
workflow_files:      [".github/workflows/tests.yml"]
```

No matching install command appears in the workflow search. That could mean:

- CI uses `uv sync` / `uv run` / a custom install step **not covered by the pattern** (so the pattern is incomplete), or
- CI genuinely doesn't install the package, and the tests pass because they import `reasons` directly from the repo root (see `tests/conftest.py` which computes `_REPO_ROOT` and pytest runs with the repo on `sys.path`) and **do not exercise parser construction**.

If the second is true, CI would **not** catch this bug: `import reasons.pg` works, but `_pkg_version("ftl-reasons")` fails — orthogonal mechanisms.

## What would change the conclusion

- A `try/except PackageNotFoundError` (or `try/except Exception`) around the parser construction or around the `--version` argument in a part of `cli.py` not shown.
- A fallback like `_pkg_version("ftl-reasons", default="unknown")` — `importlib.metadata.version` accepts no `default`, but the code could have wrapped it.
- CI actually doing `pip install -e .` under a command the pattern missed (e.g., `uv sync`, `python -m pip install .`, `pdm install`).

None of these is visible in the observations.

## What’s missing

- The full body of `main()` / `build_parser` (or whatever function contains line 3395), to confirm there is no `try/except` wrapping it.
- The actual contents of `.github/workflows/tests.yml`, to know whether CI installs and how.
- Whether the test suite imports `reasons.cli` (and therefore builds the parser) — that determines whether CI would catch a regression.
- Persistent state: whether a dev’s environment has a previously-installed `ftl-reasons` dist-info sitting in `site-packages` from earlier `pip install -e .`.

## Topics to Explore

- [file] `reasons/cli.py` — Full definition of the parser builder and `main()` around line 3395, to confirm there is no `try/except` around `_pkg_version`
- [file] `.github/workflows/tests.yml` — Whether CI actually installs the package (via `uv`, `pip`, or not at all) and how it invokes pytest
- [file] `CONTRIBUTING.md` — The documented local dev workflow; whether editable install is mandatory or optional in guidance
- [general] `importlib.metadata-version-failure-modes` — How `Version` lookup behaves for editable vs. non-editable vs. uninstalled distributions
- [general] `argparse-version-action-evaluation-order` — Confirm that `version=` args are evaluated at parser-build time, not `--version` invocation time

## Beliefs

- `pip-install-editable-is-documented-for-local-dev` — CONTRIBUTING.md line 13 instructs `pip install -e ".[test]"` as the local setup command.
- `pkg-version-evaluation-is-eager-at-parser-construction` — `_pkg_version('ftl-reasons')` at `reasons/cli.py:3395` is evaluated when `add_argument` is called, not when `--version` is passed.
- `pkg-version-requires-installed-distribution-metadata` — `importlib.metadata.version('ftl-reasons')` requires dist-info/egg-info created by an install (e.g., `pip install -e .`), not just `reasons/` on `sys.path`.
- `eager-pkg-version-causes-cli-wide-crash` — If the distribution is not installed, the uncaught `PackageNotFoundError` at parser construction aborts the process before any subcommand can run, so every CLI invocation fails.
- `ci-pip-install-behavior-is-unconfirmed` — The workflow search for `pip install|uv pip install|poetry install|pipenv install` returned zero matches, so CI install behavior cannot be confirmed from the observations.
- `tests-import-package-without-editable-install` — `tests/conftest.py` sets `_REPO_ROOT` and imports `reasons.pg` directly, so test collection can succeed from a bare checkout without `pip install -e .`.
