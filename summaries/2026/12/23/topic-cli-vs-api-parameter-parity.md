---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Audit whether other `add_argument` names (`--pg`, `--db`, `--domain-id`, `--visible-to`) map cleanly to `api.*` kwargs, or whether (like `--scope-file`) they require CLI-side preprocessing.

# Audit: Do `--pg`, `--db`, `--domain-id`, `--visible-to` map cleanly to `api.*` kwargs?

**Verdict: this audit cannot be completed from the observations as collected.** All seven regex sweeps returned `total_count: 0` — including patterns that, given the audit's own premise, *must* match. The only observation that succeeded is the import inventory for `reasons/cli.py`. So I'll cover three things: what the imports *do* establish, why the zero-match results indicate a collection failure rather than genuine absence, and the concrete criteria for finishing the audit once real data exists.

## What the observations reliably establish

The one substantive data point is the import block of `reasons/cli.py`:

- `argparse` — flag parsing happens in this file.
- `json`, `os`, `sys`, and `Path` (from `pathlib`) — **the CLI does its own file I/O and JSON handling.**
- `version` (from `importlib.metadata`) — `--version`-style reporting is resolved CLI-side.
- `api` via a package-relative import (`from . import api`) — the CLI and the `api` module share the `reasons` package; `reasons/cli.py` is the orchestration layer over `reasons/api.py` (or `reasons/api/__init__.py`).

Three consequences for the audit:

1. **The flag→kwarg boundary is intra-package and passes through exactly one file.** `reasons/cli.py` is where argparse `dest` names must be reconciled with `api` signatures.
2. **The `json` + `Path` imports corroborate the premise that `--scope-file` is preprocessed CLI-side.** Reading a path and parsing JSON is precisely what those imports are for. It also implies the kwarg handed to `api` is probably named something like `scope=` (a parsed object), not `scope_file=` (a path) — flag name and kwarg name deliberately diverge, which is the signature of a preprocessing flag.
3. **The `os` import hints at environment-variable defaults** (plausibly for `--pg`/`--db` hosts or credentials). Default resolution is CLI-side, but doesn't by itself break clean kwarg mapping.

## Why the zero-match sweeps are not evidence of absence

| Pattern | Why `total_count: 0` is implausible |
|---|---|
| `add_argument\([^)]*--(pg\|db\|…)` | `[^)]*` doesn't cross newlines. Argparse calls are conventionally split across lines (`parser.add_argument(\n    "--pg", …)`), so even a working engine would miss multi-line definitions. |
| `api\.\w+\(` | `reasons/cli.py` *imports* `api`. A module imported and never referenced is either dead code or a failed search. A CLI whose purpose is to wrap `api` almost certainly calls it. |
| `^def \w+\(` | The most permissive pattern in the set. A functional CLI module and an `api` module both need top-level `def` lines. Zero matches points at the engine (line-start anchoring unsupported?) or wrong scope, not a codebase with no functions. |
| `(visible_to\|domain_id\|scope_file\|scope)` | Unanchored alternation over ordinary identifiers — would match even substring occurrences. Zero matches contradicts the premise that these flags exist at all. |
| `scope_file` (plain substring) | **The smoking gun.** The premise asserts `--scope-file` preprocessing exists; a literal substring search finding nothing means the searched scope never included the CLI source body — or the search didn't run. |
| `(--pg\|--db \|…)` in tests | Either there are no CLI tests (worth knowing on its own) or tests live outside the searched scope. The pattern itself is also fragile (`--db ` requires a trailing space). |

**Treat all seven `total_count: 0` results as "not searched," not "not present."** Also note: the observations contain no line numbers or matched file paths for any pattern — because nothing matched — so no line-level citation is possible for any claim about flag definitions or call sites. That absence is itself part of what's missing.

## The audit criteria (what to apply once data is re-collected)

A flag maps **cleanly** to an `api` kwarg iff all three hold:

1. argparse's automatic dash→underscore `dest` matches the kwarg name (`--domain-id` → `args.domain_id` → `api.f(domain_id=...)`) with no explicit `dest=` override;
2. the type argparse produces equals the type the `api` signature declares (str→str is clean; str→list requires splitting = preprocessing; path→parsed object requires file I/O = preprocessing);
3. the value reaches the call site untransformed (no f-string DSN assembly, no comma-split, no `json.loads`).

Working hypotheses from the imports (labeled as such — **not established facts**):

- `--domain-id` → `domain_id`: most likely clean string passthrough, unless `api` expects a parsed/int ID.
- `--visible-to` → `visible_to`: likely preprocessing *if* the kwarg is a list — `action="append"`/`nargs="+"` is argparse-native (borderline clean); comma-splitting is CLI-side preprocessing.
- `--pg`, `--db`: **highest risk.** Short flags like these rarely correspond 1:1 to `api` kwargs (an API function is more likely to take `dsn`/`connection` than `pg`). Expect either kwarg renaming at the call site or assembly into a connection string — i.e., CLI-side transformation — possibly with `os.environ` defaults.
- `--scope-file` → `scope` (or similar): the known preprocessing case; `json` + `Path` make this near-certain.
- `--version`: CLI-only; `importlib.metadata.version` never touches an `api` kwarg.

## What's missing

- Raw, line-numbered matches for the literal substring `add_argument` in `reasons/cli.py` (plain substring search, no regex — defeats the multiline problem).
- The `def` lines and full signatures of the `api` module — its file wasn't even identified, only that it's importable package-relative.
- Every `args.` consumption site with surrounding context — the actual `api.*(...)` call lines.
- The `--scope-file` handling block, to serve as the reference example of "preprocessing" against which to classify the other four flags.
- Whether the CLI uses `add_subparsers` — if so, flag definitions may be scattered across multiple functions or files, which would explain a single-file sweep coming up empty.
- CLI tests, to detect flag/kwarg drift (e.g., tests asserting `api.f(domain_id=...)`).

## Topics to Explore

- [file] `reasons/cli.py` — Re-read the raw source for `add_argument` calls and `api.*` call sites; every regex pattern returned zero matches, so line-level truth must come from reading the file directly.
- [file] `reasons/api.py` — The kwarg contract the CLI must satisfy; the relative import (`from . import api`) places it in the same package, and its signatures decide which flags map cleanly.
- [function] `reasons/cli.py:main` — The conventional argparse construction/dispatch entry point (name unconfirmed — the observations include no function names); this is where flag→kwarg reconciliation happens.
- [general] `argparse-dest-conventions` — How dashes auto-convert to underscores, and when explicit `dest=`/`metavar` breaks the clean flag→kwarg correspondence.
- [general] `observation-tooling-reliability` — Diagnose why all seven patterns (including plain substrings) returned zero matches; the sweep's scope or engine must be fixed before any negative result can be trusted.

## Beliefs

- `cli-contains-local-io-imports` — `reasons/cli.py` imports `json`, `os`, `sys`, and `pathlib.Path`, so the CLI layer performs its own file reading and JSON parsing rather than delegating all input handling to `api`.
- `cli-imports-api-package-relative` — `reasons/cli.py` imports `api` package-relatively, so the CLI and `api` share the `reasons` package and the flag→kwarg boundary is a single intra-package edge (`reasons/cli.py` → `reasons/api.py`).
- `cli-handles-version-cli-side` — `reasons/cli.py` imports `version` from `importlib.metadata`, so version reporting is resolved in the CLI and never maps to an `api` kwarg.
- `observation-sweep-results-unreliable` — All seven regex observations returned `total_count: 0`, including a plain-substring search for `scope_file` whose handling the audit premise asserts exists; the negative results are therefore evidence of a search failure, not of absence.
- `flag-definitions-unverified` — The observations contain no line-numbered evidence that `--pg`, `--db`, `--domain-id`, `--visible-to`, or `--scope-file` are defined anywhere, so the existence and shape of those flags remains unverified.
