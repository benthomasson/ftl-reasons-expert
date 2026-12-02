---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Reconcile the 3 `deprecat` code hits against doc mentions; likely needs a changelog/README addition.

## Reconciliation: 3 `deprecat` code hits vs. 0 doc mentions

**Bottom line:** Of the three `deprecat` matches in code, only **two are actual deprecations**. None are documented in `README.md` or `CHANGELOG.md`. This is a real doc gap, but smaller than "3 hits" suggests, and the fix is primarily a `CHANGELOG.md` addition plus a decision on whether deprecated aliases belong in user-facing README.

### Hit-by-hit breakdown

| # | File:line | Text | Classification |
|---|-----------|------|----------------|
| 1 | `reasons/api.py:4349` | `'outdated', 'deprecated', 'fragile', 'brittle', 'hack', 'workaround',` | **False positive** — a vocabulary/lexicon list (likely used for auto-tagging or classifying belief quality), not a deprecation notice. |
| 2 | `reasons/cli.py:3211` | `help="(deprecated alias for --domain-id)")` | **Real deprecation** — an argparse flag is marked as a deprecated alias for `--domain-id`. |
| 3 | `reasons/cli.py:4027` | `p = sub.add_parser("research", help="Alias for 'repair' (deprecated)")` | **Real deprecation** — `research` subcommand is a deprecated alias for `repair`. |

So the "reconcile 3 vs 0" task reduces to **2 real deprecations vs 0 doc mentions**, plus one grep noise term to exclude from any doc-lint check.

### What the docs are missing

- **`CHANGELOG.md`** (140 lines, Keep a Changelog format) has **no `### Deprecated` section** in any release. Per Keep a Changelog §"Deprecated", alias/command removals should be logged. The `research` → `repair` rename and the `--domain-id` flag canonicalization both warrant an entry.
- **`CHANGELOG.md` never mentions `repair` or `research` at all** — even as an "Added" feature. `sync-agent` (0.17.0), `import-agent` / `derive` (0.7.0), `accept` (0.10.0), `deduplicate` (0.12.0), `supersede` (0.4.0) are all credited, but `repair` (and therefore `research` as its alias) is absent.
- **`README.md` command table** (lines ~165–195) lists neither `repair` nor `research`, and neither `--domain-id` nor its deprecated alias appears anywhere in the README usage examples. So a user reading the README cannot even learn the *canonical* commands these aliases point to.
- **`--domain-id` is undocumented in README** — the canonical flag itself has no doc, so an "alias for X" line can't be added until X is documented.

### Recommended fix

1. **`CHANGELOG.md`**: add a `### Deprecated` subsection under the release that introduced each alias (for 0.18.0 or the correct prior version — see "Missing info" below):
   - `research` subcommand deprecated in favor of `repair`
   - deprecated alias for `--domain-id` on the relevant command
2. **`README.md`**: if the project's convention is to keep deprecated aliases visible (many CLIs don't), add a short note in the Commands table like `repair` (formerly `research`) and `--domain-id` (formerly `--<old-flag>`). If the convention is to hide deprecated aliases from README, at minimum document the canonical `repair` / `--domain-id` so users can migrate.
3. **Optional**: if there is doc-linting or grep-based CI that scans for `deprecat`, exclude `api.py:4349` (the lexicon) or move that word list into a named constant like `QUALITY_TAGS` to make the false positive obvious.

### Missing info (blocking precise edits)

- **Which version the deprecations landed in** — not derivable from the observations. The `grep` output has no surrounding context, and the CHANGELOG doesn't mention `repair`. Need `git log -S "deprecated alias for --domain-id"` or `git log -S '"research"' -- reasons/cli.py`.
- **What the pre-`--domain-id` flag was** — likely `--repo-id` or `--repo`, but the observation only shows the help string, not the `add_argument(...)` line around `cli.py:3211`. Without that, the README can't say "formerly `--X`".
- **What `repair` does** — the CHANGELOG doesn't describe it; README doesn't list it. Need to read the `repair` parser block in `cli.py` (roughly `~cli.py:4000–4050`) or its API function.

## Topics to Explore

- [file] `reasons/cli.py` — Read lines ~3180–3230 and ~3990–4050 to confirm the canonical flags/commands and the exact deprecated alias spellings.
- [file] `CHANGELOG.md` — Determine the target release for a new `### Deprecated` section; add `research`→`repair` and old-flag→`--domain-id` entries.
- [file] `README.md` — Decide whether to surface deprecated aliases in the Commands table or only document the canonical `repair`/`--domain-id`.
- [function] `reasons/api.py:4349` — Identify the vocabulary list's owner (tagging/classification) so it can be excluded from any deprecation grep-lint.
- [general] `deprecation-policy` — Whether this project has a documented policy for aliased commands/flags (e.g., "keep one minor release, then remove").

## Beliefs

- `deprecat-hits-are-two-real-not-three` — Only `cli.py:3211` and `cli.py:4027` are deprecations; `api.py:4349` is a vocabulary list.
- `research-subcommand-is-deprecated-alias-for-repair` — `reasons/cli.py:4027` registers `research` as a deprecated alias parser pointing to `repair`.
- `domain-id-flag-has-deprecated-alias-in-cli` — `reasons/cli.py:3211` defines an argparse flag whose help text marks it as a deprecated alias for `--domain-id`.
- `changelog-lacks-deprecated-section` — `CHANGELOG.md` contains no `### Deprecated` heading in any of the releases through 0.18.0.
- `readme-does-not-document-repair-or-domain-id` — Neither `repair`, `research`, nor `--domain-id` appear in `README.md`'s usage or command table.
