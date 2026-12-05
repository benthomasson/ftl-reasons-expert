---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Decide whether curation should include `warnings.warn(DeprecationWarning)` (currently absent) and whether that's appropriate given likely long-tail usage.

## Decision

**No — do not add `warnings.warn(DeprecationWarning)` to “curation” in the current state.** The observations do not identify an actual curation entry point: `find_curate_function` found **0** definitions, and both `grep_curation_in_api` and `grep_curation_in_cli` returned **0** matches. The `curat|curation` search hits are mostly false positives from the substring in “accurate” / “inaccurate”, e.g. `reasons/review_premises.py:24`, `reasons/review_premises.py:104`, and `reasons/cli.py:2742`. Those are review/repair code paths, not a curation API.

There is also no existing warnings infrastructure: `grep_warn_import_usage` found **0** matches for `import warnings` or `from warnings`. The only deprecation-adjacent signals are CLI help strings: `reasons/cli.py:3211` marks a `--domain` alias as deprecated, and `reasons/cli.py:4027` marks a `research` alias as deprecated. Neither emits a runtime warning. `reasons/api.py:4351` merely contains the word `"deprecated"` in a string list.

If curation is actually a public API being deprecated, then a warning would be appropriate only at the public boundary — the exported API function or CLI command — not inside internal helpers. The correct form would be something like `warnings.warn("...", DeprecationWarning, stacklevel=2)`, not a bare `warnings.warn(DeprecationWarning)`. Also, for CLI/end-user surfaces, `DeprecationWarning` is usually hidden by default, so a `FutureWarning` or explicit CLI message may be more appropriate. Given likely long-tail usage, a silent `DeprecationWarning` is probably too weak by itself; it should be paired with release notes and a migration window.

**What’s missing:** the actual curation module/function, its call sites, whether it is public or internal, and whether its users are Python developers or CLI users. The current observations are sufficient to say there is no visible curation symbol in `reasons/api.py` or `reasons/cli.py`, but not sufficient to justify adding a warning to an unseen curation implementation.

## Topics to Explore

- [general] `curation-entry-points` — Locate the real curation module and call sites to determine whether a public boundary exists for a deprecation warning.
- [file] `reasons/api.py` — Confirm whether curation is part of the exported API surface or absent from it.
- [file] `reasons/cli.py` — Review existing deprecated aliases at lines 3211 and 4027 and decide whether they should emit runtime warnings consistently.
- [general] `warning-filter-policy` — Check whether `DeprecationWarning` or `FutureWarning` are surfaced in CLI runs and tests.
- [general] `long-tail-migration-strategy` — Plan docs, changelog entries, and warning visibility for sporadic users if curation is deprecated.

## Beliefs

- `no-curate-definition` — `find_curate_function` reports 0 definitions for the symbol `curate`.
- `no-warnings-import` — `grep_warn_import_usage` reports 0 matches for `import warnings` or `from warnings`.
- `no-curation-in-api-cli` — `grep_curation_in_api` and `grep_curation_in_cli` both report 0 matches.
- `deprecated-aliases-are-help-text-only` — `reasons/cli.py:3211` and `reasons/cli.py:4027` mark aliases deprecated only via help strings, with no runtime warning.
- `curation-grep-hits-are-accurate-substrings` — The shown `curat|curation` matches are mostly `"accurate"`/`"inaccurate"` occurrences in review/repair code, not curation symbols.
