---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Whether a `DeprecationWarning` or removal date is planned; `CHANGELOG.md:136` is the only historical pointer.

No explicit `DeprecationWarning` or removal date is planned in the observed codebase. The evidence points to **informal CLI deprecation labels only**, with no runtime warning and no scheduled removal.

### What the observations show

- A search for `DeprecationWarning` across Python files returned **zero matches**.
- The only Python matches for `deprecat` are:
  - `reasons/cli.py:3211` — `help="(deprecated alias for --domain-id)"`
  - `reasons/cli.py:4027` — `p = sub.add_parser("research", help="Alias for 'repair' (deprecated)")`
  - `reasons/api.py:4349` — `'outdated', 'deprecated', 'fragile', ...`, which is a word in a literal list, not a deprecation mechanism.
- Searches for removal/sunset/EOL phrases found only test-related belief-removal text such as `tests/test_sync_agent.py:433`, not API or CLI removal plans.
- The docs grep for deprecation/removal language returned **zero matches**.
- `CHANGELOG.md:136` is in the `[0.1.0]` Added section and lists initial CLI commands such as `add`, `retract`, `assert`, etc. It is a historical record of the original command surface, not a deprecation notice or removal date.

So the practical answer is: **the CLI marks two aliases as deprecated in help text, but there is no `DeprecationWarning`, no removal date, and no documented deprecation policy visible in these observations.** If a removal is intended, it is not recorded in the files examined.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect the argparse definitions around lines 3211 and 4027 to confirm whether deprecated aliases are only help-text labels or also route through warning-emitting code.
- [function] `reasons/cli.py:main` — Entry point for the CLI; check whether warning filters or alias dispatch behavior exist outside the grep-visible deprecation strings.
- [file] `CHANGELOG.md` — Read the full changelog, not just around line 136, to verify whether any later entry mentions deprecation, removal, or a migration window.
- [file] `reasons/api.py` — Examine the context around line 4349 to confirm that `'deprecated'` is only a keyword/list item and not an API lifecycle marker.
- [general] `deprecated-cli-aliases` — Enumerate all CLI aliases marked deprecated and determine whether any user-facing warning or removal policy exists for them.

## Beliefs

- `no-deprecationwarning-in-python-source` — A grep for `DeprecationWarning` across Python files returns zero matches.
- `cli-deprecated-aliases-are-help-only` — The only CLI deprecation labels are help strings in `reasons/cli.py` at lines 3211 and 4027; there is no corresponding `DeprecationWarning`.
- `changelog-line-136-is-not-a-removal-notice` — `CHANGELOG.md:136` falls in the `[0.1.0]` Added section and lists initial CLI commands, not a deprecation or removal date.
- `removal-date-search-finds-only-belief-removal-tests` — The removal/sunset/EOL grep matches only tests about removed beliefs, not API or CLI removal plans.
- `docs-have-no-deprecation-or-removal-language` — A docs grep for deprecation and removal terms returns zero matches.
