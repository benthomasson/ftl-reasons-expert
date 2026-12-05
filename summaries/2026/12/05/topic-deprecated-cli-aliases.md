---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Enumerate all CLI aliases marked deprecated and determine whether any user-facing warning or removal policy exists for them.

## Summary

The observed codebase contains **two CLI aliases explicitly marked deprecated**, both in `reasons/cli.py`:

| Alias | Evidence | Kind | Notes |
|---|---|---|---|
| Legacy option alias for `--domain-id` | `reasons/cli.py:3211` — `help="(deprecated alias for --domain-id)"` | Argument/option alias | The exact deprecated flag token is **not visible** in the observation; only its help text is present. |
| `research` | `reasons/cli.py:4027` — `sub.add_parser("research", help="Alias for 'repair' (deprecated)")` | Subcommand alias | `reasons research` is registered as a deprecated alias for `repair`. |

The third `deprecat` match, `reasons/api.py:4351`, is not a CLI alias. It is part of a keyword list:

```python
'outdated', 'deprecated', 'fragile', 'brittle', 'hack', 'workaround',
```

So it should not be counted as a deprecated CLI alias.

## Warning / Removal Policy

Based on the provided observations, the deprecated aliases have **help-text deprecation notices only**:

- `reasons/cli.py:3211` tells the user in `--help` output that the option is a deprecated alias for `--domain-id`.
- `reasons/cli.py:4027` tells the user in `--help` output that `research` is an alias for `repair` and is deprecated.

There is **no observed user-facing runtime warning** and **no observed removal policy**:

- `find_deprecated_python_references` found only the two CLI alias help strings plus the unrelated API keyword list.
- `find_deprecated_docs_references` found **0** matches, so no documentation-level deprecation or removal policy was observed.
- No `DeprecationWarning`, `FutureWarning`, `warnings.warn(...)`, or comparable warning code appears in the `deprecat` matches.
- `pyproject.toml` contains package metadata and entry points but no deperecation/removal policy for these aliases.
- `reasons_lib/cli.py` is only a re-export shim (`from reasons.cli import *`) and does not define separate aliases or policy.

### Important caveat

The full `reasons/cli.py` file has **4,192 lines**, but the observation only includes lines **1–1000**. The deprecated aliases are at lines **3211** and **4027**, so their surrounding implementation is not shown. Therefore:

- We can confidently say the aliases are marked deprecated in help text.
- We cannot conclusively inspect whether either alias emits a warning at runtime from the provided excerpts.
- However, because a broad `deprecat` search found no `DeprecationWarning` or warning-message match, there is no evidence of a user-facing runtime deprecation warning.
- A removal policy could exist without using the word `deprecated`; the observations do not include a full changelog/docs/removal-version search.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect the exact code around lines 3211 and 4027 to identify the full deprecated flag, the parser wiring, and whether any runtime warning is emitted.
- [function] `reasons/cli.py:main` — Confirm how aliases are registered and whether argparse help is the only user-facing deprecation signal.
- [general] `deprecation-removal-policy` — Search docs, README, changelog, and release notes for a removal version or support window for `research` and the `--domain-id` alias.
- [file] `tests/test_cli.py` — Check whether tests exercise the deprecated aliases, whether they assert help text, or whether they assert warning behavior.
- [general] `runtime-warning-mechanisms` — Search for `warnings.warn`, `DeprecationWarning`, `sys.stderr` writes, and custom argparse actions near the deprecated aliases.

## Beliefs

- `research-is-deprecated-repair-alias` — `reasons research` is registered as a deprecated alias for `repair` at `reasons/cli.py:4027`.
- `domain-id-alias-help-marks-deprecated` — An option alias at `reasons/cli.py:3211` is marked in help text as deprecated for `--domain-id`.
- `deprecated-alias-notices-are-help-only-in-observed-code` — The observed deprecation notices for both aliases appear only in argparse help strings, not in warning code.
- `no-docs-deprecation-policy-observed` — The provided documentation search found zero references to `deprecat`, so no docs-level removal policy was observed.
- `api-deprecated-match-is-not-a-cli-alias` — `reasons/api.py:4351` contains the word `deprecated` in a keyword list, not as a CLI alias declaration.
