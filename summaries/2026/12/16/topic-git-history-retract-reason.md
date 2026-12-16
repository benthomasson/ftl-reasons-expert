---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Run `git log -Sretract_reason` or pickaxe-style searches to see whether the field was previously removed, deprecated, or discussed in merge commits.

## What `git log -Sretract_reason` and pickaxe searches would tell you

A pickaxe search (`git log -S<term>`, `git log -G<regex>`, or `git log --all --oneline -S"retract_reason" -- <path>`) shows every commit where the *count* of a string changed — i.e., commits that introduce, remove, or move occurrences of `retract_reason`. That's the right tool for answering "was this field ever deleted or deprecated?" It complements the static snapshot in the observations, which only shows the *current* state.

### What the current code tells us before you even run pickaxe

**1. The field is not removed — it is actively written and read.** See:
- `reasons/network.py:173` — `node.metadata["retract_reason"] = reason` (write site)
- `reasons/api.py:1341` and `reasons/api.py:1382` — additional write sites
- `reasons/pg.py:375` — PostgreSQL parity writes the same key
- `reasons/compact.py:100`, `reasons/export_markdown.py:103`, `reasons/build_wiki.py:129`, `reasons/cli.py:570`, `reasons/report_gated.py:67` — many read sites

52 usages across 8+ modules. If it had been removed, those reads would be dead code. So the "previously removed?" question is already answered **no** by static grep — see `find_usages_of_retract_reason` (total_count: 52).

**2. But there is an in-progress *deprecation path* — a migration to graph-native defeaters.** This is the strongest signal in the data:
- `reasons/api.py:1626` — docstring: *"Convert string-based retract_reason entries to graph-native defeaters."*
- `reasons/api.py:1648-1649` — reads `retract_reason` off OUT nodes
- `reasons/api.py:1708` — `node.metadata.pop("retract_reason", None)` — the migration **consumes and deletes** the field after converting it
- `reasons/cli.py:3493` — `sub.add_parser("migrate-defeaters", help="Convert string-based retract_reason to graph-native defeaters")`

So `retract_reason` is being superseded by a defeater *graph primitive* (outlist-based), not removed outright. `report_gated.py:104` even describes it as *"`retract_reason` metadata (fixed defects)"* — nodding to the fact that the migration is the remedy for the "string-based" form. Pickaxe on `retract_reason` would show the commit that added `migrate-defeaters` and the `.pop(...)` call — that's the deprecation commit you want.

**3. There is a sibling field — `stale_reason` — that `retract_reason` appears to have replaced or been added alongside.** Every read site does `metadata.get("retract_reason") or metadata.get("stale_reason")`:
- `reasons/compact.py:100`
- `reasons/export_markdown.py:103`
- `reasons/export_markdown.py:54`

That dual-lookup pattern is the classic fingerprint of a rename, and pickaxe on both terms would tell you whether `retract_reason` arrived first (and `stale_reason` is legacy from a prior import path) or vice versa. `export_markdown.py:102` comment says *"from retract --reason or imported stale_reason"* — suggesting `stale_reason` is the import path and `retract_reason` is the CLI path.

### What the CHANGELOG already confirms

The `read_changelog_for_deprecation_notes` observation contains the smoking gun for origins:

- **`[0.4.0] - 2026-03-23`** — *"`--reason` flag on `retract` command with audit trail"* and *"Retract reason included in `export-markdown` and `compact` output"*. This is when `retract_reason` was introduced.
- The same release added `supersede` — which is the outlist-based defeater mechanism that the string field would later migrate toward.
- **No `Deprecated` or `Removed` section** appears anywhere in the CHANGELOG for `retract_reason`. So while active migration exists, formal deprecation has **not been announced**.

### Where the observations are insufficient

A few things the static snapshot cannot answer — these are exactly what pickaxe would resolve:

1. **Merge-commit discussion** — pickaxe results from `git log --merges -Sretract_reason` would show PRs/merge commits where the field was designed or debated. The CHANGELOG references PRs `#1, #2, #3` for 0.4.0, so those merge commits exist and would be the ones to inspect.
2. **Rename history** — did any file previously carry `retract_reason` and then have it moved (e.g., when the package renamed from `rms` to `reasons` in `[0.3.0]`)? Note `reasons_lib/metadata.py` is a one-line shim re-exporting `reasons/metadata.py`, so package-level renames did happen; pickaxe per-directory would confirm whether the field moved with the rename.
3. **Changelog coverage gap** — `reasons/metadata.py:_get_generator` docstring shows `'ftl-reasons/0.40.0'`, but `CHANGELOG.md` tops out at `0.18.0`. The changelog is stale by ~22 minor versions, so entries between 0.19.0 and 0.40.0 that might formally deprecate `retract_reason` are simply **not in the file**. This is the most important gap: absence of a deprecation note in the changelog does not prove no deprecation was announced.
4. **Tests are missing from the corpus** — `find_related_retract_terms_in_tests` returned `total_count: 0`, which is implausible given the CHANGELOG's claim of *"`migrate-defeaters` … CLI test suite: 63 tests"*. Either the tests live outside the queried path glob or the observation was scoped narrowly. A pickaxe over tests would show whether a regression test for `migrate-defeaters` exists to pin current behavior.

### Suggested concrete commands

```bash
# Show every commit that changed the number of occurrences of the string
git log --all --oneline -Sretract_reason

# Show content changes (not just count changes) — catches renames
git log --all -G'retract_reason' --oneline

# Restrict the search to the file that creates the field
git log --oneline -Sretract_reason -- reasons/network.py

# Find merge commits / PRs that touched the migration
git log --merges --oneline -S'migrate-defeaters'

# Verify the rename hypothesis against stale_reason
git log --all --oneline -Sstale_reason
git log --all --oneline -S'retract_reason.*or.*stale_reason'
```

## Topics to Explore

- [function] `reasons/api.py:migrate_defeaters` — The function whose docstring at line 1626 converts string-based `retract_reason` into graph-native defeaters and pops the key at line 1708; this is the deprecation path the user is asking about.
- [repo] `git log --merges -Sretract_reason` — Merge-commit history is the only source for *discussion* around the field's design and deprecation, and is exactly the gap the static observations cannot fill.
- [file] `CHANGELOG.md` — Contains the 0.4.0 introduction of `retract_reason` (via `--reason`) but stops at 0.18.0 while `_get_generator` shows 0.40.0, so any formal deprecation note between those versions is likely missing.
- [general] `stale_reason-vs-retract_reason-rename` — Every read site uses `metadata.get("retract_reason") or metadata.get("stale_reason")`; pickaxe on both terms would confirm whether one replaced the other or both remain live for import vs. CLI paths.
- [file] `reasons_lib/metadata.py` — A one-line shim importing from `reasons.metadata`, evidence of the 0.3.0 `rms` → `reasons` package rename; relevant to detecting whether `retract_reason` moved between packages.

## Beliefs

- `retract-reason-is-actively-used` — `retract_reason` appears 52 times across 8+ modules in `reasons/`, confirming it is not removed.
- `migrate-defeaters-removes-retract-reason` — `reasons/api.py:1708` calls `node.metadata.pop("retract_reason", None)`, so running the `migrate-defeaters` CLI subcommand (`reasons/cli.py:3493`) deletes the field after conversion.
- `retract-reason-precedes-graph-defeaters` — The docstring at `reasons/api.py:1626` describes `retract_reason` as "string-based" and the migration target as "graph-native defeaters", establishing the field as the older representation.
- `read-sites-fall-back-to-stale-reason` — Every read site observed (`compact.py:100`, `export_markdown.py:103`, `export_markdown.py:54`) uses `metadata.get("retract_reason") or metadata.get("stale_reason")`, indicating `stale_reason` is a legacy/import-path alias.
- `changelog-does-not-announce-deprecation` — `CHANGELOG.md` contains no `Deprecated` or `Removed` section for `retract_reason`, and tops out at 0.18.0 while `_get_generator` references 0.40.0, so the changelog cannot rule out deprecation in unreleased versions.
