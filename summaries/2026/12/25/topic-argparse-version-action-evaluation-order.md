---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Confirm that `version=` args are evaluated at parser-build time, not `--version` invocation time

# Confirming `version=` evaluation timing in the `reasons` CLI

## Verdict

**Confirmed as a matter of argparse semantics; not yet confirmed as a matter of this codebase's wiring.** Stdlib argparse makes build-time evaluation mechanically unavoidable for `action="version"`, and `reasons/cli.py` contains exactly the imports that pattern requires. However, the decisive line — the `add_argument("--version", ...)` call — sits outside the observed window (lines 0–199 of 4,468), and the greps that should have located it returned results we can prove are unreliable.

## 1. What the observations actually establish

From `reasons/cli.py` (the reader tool reports `start_line: 0`, so line numbers below are 0-indexed; add 1 for editor line numbers):

```python
 6  import argparse
12  from importlib.metadata import version as _pkg_version
14  from . import api
17  def cmd_init(args): ...        # first of ~a dozen cmd_* handlers
```

Three facts:

- **Line 12 binds the lookup function at module-import time.** `from importlib.metadata import version as _pkg_version` executes when `reasons.cli` is first imported — before any parser exists. This only *binds* a function; no version string exists yet. The leading-underscore alias marks it as module-internal, implying an in-file call site we haven't seen.
- **Everything visible is post-parse.** Every observed function (`cmd_init` line 17, `cmd_add`, `cmd_add_justification`, `cmd_retract`, `cmd_mark_duplicate`, `cmd_mark_superseded`, the truncated `cmd_defeat_justification`) takes an already-parsed `args` namespace. Parser construction — where a `version=` kwarg would live — is somewhere in lines 200–4467.
- **The version value has no in-code home.** `pyproject.toml` line 7 (`version = "0.59.0"`) is the declared source of truth; at install time it's baked into the distribution's `METADATA`, which is what `importlib.metadata.version(...)` reads at runtime. No `__version__` constant appears in the observed code.

Also: `reasons_lib/cli.py` is a 3-line `from reasons.cli import *` shim, so any version behavior is defined solely in `reasons/cli.py`.

## 2. The zero-match searches are not evidence of absence

`find_version_value_source` searched `__version__|metadata\.version|importlib\.metadata` and reported **0 matches** — yet line 12 of the very file we read verbatim contains `importlib.metadata`. That pattern must match if the file was in scope. So the searches were either scoped away from `reasons/cli.py` or broken; either way, `find_all_version_kwarg_uses` (0 matches for `version\s*=`) and `find_version_flag_definitions` (0 matches for `--version`) tell us nothing about the 4,268 unobserved lines. By contrast, `read_pyproject_version` found its match, showing the tool works when the target is in scope. **Do not conclude "there is no `--version` flag" from these results.**

## 3. The mechanics: three distinct timestamps

Assuming the standard registration the imports imply:

```python
def build_parser():
    parser = argparse.ArgumentParser(prog="reasons", ...)
    ...
    parser.add_argument(
        "--version", action="version",
        version=f"%(prog)s {_pkg_version('<dist-name>')}",
    )
```

| Moment | What happens | `_pkg_version` called? |
|---|---|---|
| Module import (line 12) | function object bound | no |
| Parser build (the `add_argument` line) | f-string evaluated → installed `METADATA` read → string stored on the action | **yes** |
| `--version` invocation | `_VersionAction.__call__` prints the stored string, then `parser.exit()` | no |

CPython's implementation, abridged:

```python
class _VersionAction(Action):
    def __init__(self, option_strings, version=None, ...):
        self.version = version                 # frozen at add_argument() time

    def __call__(self, parser, namespace, values, option_string=None):
        formatter = parser._get_formatter()
        formatter.add_text(self.version)       # prints the stored string
        parser.exit()
```

Two things make invocation-time evaluation impossible in stdlib argparse:

1. `version=` is an ordinary keyword argument — Python evaluates the expression *before* `add_argument` begins executing. That moment is, by definition, parser-build time.
2. `__call__` never re-derives anything; it prints `self.version` and exits.

Deferring the lookup would require a custom `argparse.Action` whose `__call__` calls `_pkg_version(...)` — nothing observed suggests one exists. One nuance: `%(prog)s`-style placeholders in the stored string are resolved by the formatter at print time, but any Python expression inside the literal was already resolved at build time. "Dynamic-looking" is not "late-evaluated."

## 4. Why the timing matters (and when it doesn't)

For a normal CLI run — build parser, parse, execute, exit, all in one short-lived process — build time and invocation time are milliseconds apart in the same process, so the printed value is identical either way. The observable consequences of *eager* evaluation are:

1. **Unconditional cost:** the parser is rebuilt on every invocation, so the metadata read happens for `reasons init`, `reasons add ...`, etc. — not just `--version`.
2. **Widened failure surface:** if the distribution isn't installed (bare source checkout), an unguarded `_pkg_version(...)` raises `PackageNotFoundError` during parser construction, breaking *every* command. Whether this codebase guards it is invisible in the observations.
3. **Per-process freezing, not global freezing:** the string is frozen for the life of the process. Two separate `reasons --version` shell invocations each re-read metadata (new process, new build). Only a long-lived process embedding the parser would serve a stale version.
4. **Testability:** monkeypatching `_pkg_version` after the parser is built has no effect; tests must patch before the builder runs or assert against real installed metadata.

## 5. What's missing to close the confirmation

- The `add_argument("--version", ...)` call itself — in `reasons/cli.py` lines 200–4467, inside the (not-yet-named) parser-builder function.
- The distribution name passed to `_pkg_version(...)` — requires the `[project] name` from `pyproject.toml`, which wasn't shown.
- Whether the call is wrapped for `PackageNotFoundError`.
- Whether the expression sits inside the builder (build time) or at module scope (import time). Both precede invocation, but they are different claims.
- Search results from a tool whose scope demonstrably includes `reasons/cli.py`.

**Bottom line:** if the unobserved call site uses stdlib `action="version"` — which the `argparse` import (line 6) and the `_pkg_version` alias (line 12) strongly suggest — then build-time evaluation is guaranteed by construction, and `--version` is a pure print-and-exit of a string frozen earlier in the same process.

## Topics to Explore

- [file] `reasons/cli.py` — Read lines 200–4468 to find the parser-builder function and the `add_argument("--version", ...)` / `_pkg_version(...)` call site; this is the single missing piece of direct evidence.
- [function] `reasons/cli.py:main` — The entrypoint (likely `main`) that constructs the parser and calls `parse_args()` on every run; confirms the build-then-parse flow that makes the version lookup unconditional across all commands.
- [general] `argparse-versionaction-semantics` — Read CPython's `_VersionAction` in `Lib/argparse.py`: `self.version` is stored in `__init__` and only printed in `__call__` — the mechanical guarantee that no re-evaluation happens at `--version` time.
- [file] `pyproject.toml` — The project table (with `version = "0.59.0"` at line 7) that becomes installed metadata; identifies the distribution name `_pkg_version` must be called with.
- [general] `version-lookup-failure-handling` — Whether `_pkg_version(...)` is guarded against `PackageNotFoundError`; eager evaluation means an unguarded lookup breaks every CLI command when the package isn't installed, not just `--version`.

## Beliefs

- `version-kwarg-evaluated-at-parser-build-time` — In stdlib argparse, the `version=` kwarg passed to `add_argument(action="version")` is evaluated when `add_argument` executes; `_VersionAction.__call__` only prints the stored string and exits.
- `reasons-cli-binds-pkg-version-at-import` — `reasons/cli.py` line 12 (0-indexed) imports `importlib.metadata.version` as `_pkg_version` at module scope, before any parser construction or argument parsing can occur.
- `pkg-version-reads-installed-metadata` — `importlib.metadata.version(dist)` returns the version recorded in installed distribution metadata (sourced from `pyproject.toml` line 7, `version = "0.59.0"`) and raises `PackageNotFoundError` when the distribution is not installed.
- `version-searches-have-false-negatives` — The 0-match search results for `importlib\.metadata` are contradicted by `reasons/cli.py` line 12, which contains that string verbatim; absence of matches is not evidence of absence in the unobserved lines.
- `reasons-lib-cli-delegates-to-reasons-cli` — `reasons_lib/cli.py` is a 3-line `from reasons.cli import *` shim, so all CLI behavior — including any `--version` handling — is defined solely in `reasons/cli.py`.
