---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Search for `logging.warning`, exceptions, metrics, feature flags, or documentation-only deprecation mechanisms.

## What the search found

An audit of the codebase for observability primitives (`logging`, metrics, feature flags) and deprecation plumbing came back essentially **empty**. That absence is itself the story: **Reasons** deliberately has no logging framework, no metrics stack, no feature-flag system, and no runtime deprecation warnings — user feedback flows through the CLI and SQLite instead.

### Logging
- **`logging.warning` — 0 matches.** The project does not emit warnings via Python's `logging` module.
- Caveat: the regex only matched the exact `logging.warning` token. It would *not* have detected `warnings.warn(...)`, a module-level `logger = logging.getLogger(__name__)`, `logging.getLogger().warning(...)`, or `print(..., file=sys.stderr)`. The CHANGELOG (0.17.0) advertises a "3+ premise warning" and restoration hints — those user-facing warnings exist somewhere, just not through `logging.warning`.

### Custom exceptions
- Pattern `class .*Error` returned **one** match: `tests/test_cli.py:1272` → `class TestErrorCases:`. That is a **test grouping class**, not an exception type. So no project-defined exception classes were found under that naming convention.
- The most recent release (0.18.0) advertises `PermissionError` for access-denied queries (`show`, `explain`, `trace`) — that is Python's **builtin**, not a Reasons-specific subclass.
- Caveat: the pattern misses styles like `class FooException(Exception)` or `class FooWarning(Warning)`, so the true count could be > 0.

### Metrics
- Pattern `metric|Metrics|METRIC` — **0 matches.** No counters, timers, histograms, or telemetry SDKs.
- The closest thing to observability is the propagation log described in `CLAUDE.md`: `uv run reasons log` reads from the SQLite store. That's application state, not metrics.

### Feature flags
- Pattern `feature_flag|FEATURE_FLAG|featureflag|FeatureFlag` — **0 matches.** No rollout/gating machinery.
- Behaviour toggles are **CLI flags**, e.g. `--any` (0.17.0), `--exhaust` (0.10.0), `--premises`/`--has-dependents` (0.15.0), `--visible-to` (0.18.0) — resolved per-invocation, not at runtime.

### Deprecation mechanisms
Three matches, none of which warn at runtime:

| File | Line | Text | What it actually is |
|---|---|---|---|
| `reasons/cli.py` | 3211 | `help="(deprecated alias for --domain-id)"` | argparse help string only |
| `reasons/cli.py` | 4027 | `help="Alias for 'repair' (deprecated)"` | argparse help string only |
| `reasons/api.py` | 4351 | `'outdated', 'deprecated', 'fragile', 'brittle', 'hack', 'workaround',` | **false positive** — the word appears in a literal adjective list (likely a staleness/smell classifier for belief text) |

The pattern is: **deprecation is documentation-only.** Old command aliases (`--domain-id`, `research`) continue to work; users are told via `--help`, not via a runtime `DeprecationWarning` or stderr message. There is no deprecation registry, no version-based removal schedule, and no shim that emits a warning when an old path is used.

### What this implies about project style
- **CLI-first, single-user, local-first** — consistent with the CLAUDE.md design decision to use SQLite "for ACID transactions during propagation cascades."
- **Feedback via argparse help + likely `print`/`rich`**, not via a logging pipeline.
- **Extensibility via flags**, not via config files or feature-flag services.
- `reasons/cli.py` is a monolith (matches at line 4027+ mean ≥ 4027 lines) and `reasons/api.py` is likewise large (≥ 4351 lines). Both are candidates for where any hidden warning/exceptions plumbing lives.

### What the observations cannot tell you
- Whether warnings are emitted via `print(..., file=sys.stderr)`, `rich.console`, or `warnings.warn`.
- Whether any custom exception class is defined with a name not ending in `Error`.
- Where the "3+ premise warning" (CHANGELOG 0.17.0) is actually implemented.
- Whether CI (GitHub Actions, added in 0.13.0) produces metrics/logs outside the application code.

## Topics to Explore

- [file] `reasons/cli.py` — Hosts the only two real deprecation markers (lines 3211, 4027); compare the deprecated alias handler to its canonical sibling to see whether any runtime notice is emitted beyond help text.
- [file] `reasons/api.py` — Line 4351 is inside an adjective list for the staleness/smell heuristic; trace the surrounding function to confirm this is text classification, not deprecation plumbing.
- [general] `warning-emission-mechanism` — `logging.warning` has 0 matches but CHANGELOG 0.17.0 promises a "3+ premise warning"; find the real channel (`warnings.warn`, `rich.print`, `print(file=sys.stderr)`) so future warnings use the same path.
- [file] `CHANGELOG.md` — Cross-reference the `PermissionError` claim (0.18.0) against `reasons/api.py` and `reasons/cli.py` to confirm it is the builtin and not shadowed by a project class.
- [general] `feature-flag-alternatives` — With no flag SDK, behaviour toggles ride on argparse (`--any`, `--exhaust`, `--visible-to`); decide whether that pattern is a deliberate invariant or a gap worth addressing before the next major release.

## Beliefs

- `no-logging-warning-usage` — The repository contains zero `logging.warning` calls, so user-facing warnings must be emitted through a non-`logging` channel (e.g. `print`, `rich`, or `warnings`).
- `deprecation-is-documentation-only` — The only deprecation signals are argparse help strings at `reasons/cli.py:3211` (`--domain-id`) and `reasons/cli.py:4027` (`research`); the deprecated aliases still execute without a runtime warning.
- `permission-uses-builtin-exception` — Access-control denial is signalled via Python's builtin `PermissionError` (CHANGELOG 0.18.0), not a Reasons-defined exception subclass.
- `no-metrics-or-feature-flags` — Zero matches for `metric|Metrics|METRIC` and zero for any `feature_flag` spelling; behaviour toggles are resolved from CLI flags per invocation.
- `api-py-deprecation-match-is-false-positive` — The `reasons/api.py:4351` hit for "deprecated" is a word inside a literal adjective list used for staleness/smell scoring, not a deprecation mechanism.
