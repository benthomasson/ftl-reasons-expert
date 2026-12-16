---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Search GitHub/GitLab issues and PRs for `retract_reason`, `legacy metadata`, `deprecation`, and `removal`; local issue/PR references returned zero matches.

# Why the Issue/PR Search Returned Zero Matches

## What the search actually queried

The `search_terms_in_docs` observation returned **0 matches** for the pattern `retract_reason|legacy metadata|deprecation|removal` across the repo's documentation (README, CHANGELOG, etc.). The only files with hits were Python modules, and those hits are *all* `retract_reason` (30 of the 55 reported matches are shown; every one is a `retract_reason` string literal or variable — none are the words "legacy metadata", "deprecation", or "removal"). Combined with the statement "local issue/PR references returned zero matches," the search was looking for on-disk references to issues/PRs (URLs, `#N` cross-links, vendored templates) that use any of those four terms.

The zero result is therefore **expected and informative**, not a bug in the search:

1. **There are no vendored issue/PR references in the repo.** `pyproject.toml` declares `name = "ftl-reasons"`, `version = "0.59.0"`, and a `readme = "README.md"` — but nothing identifies a GitHub or GitLab remote, and the observations include no `.github/` or `.gitlab/` directory contents. Without a remote config or issue templates on disk, a local grep of "issues/PRs" has nothing to match.
2. **The vocabulary doesn't appear in the codebase prose.** `reasons/metadata.py` uses `SCHEMA_VERSION = "1.0"` and a `build_meta(...)` helper but never uses the words "legacy metadata" or "deprecation." The README's usage examples (retract/assert, `--reason`, `import-beliefs`, `check-stale`, `compact`) never mention deprecation or removal either. Searching for those words in the tree is guaranteed to miss.
3. **The interesting work is labeled differently.** The actual migration story lives in `reasons/api.py:1626` (`"""Convert string-based retract_reason entries to graph-native defeaters."""`) and the CLI wrapper at `reasons/cli.py:3493` (`sub.add_parser("migrate-defeaters", help="Convert string-based retract_reason to graph-native defeaters")`). That is a *deprecation path* in spirit, but it never uses the tokens `deprecation` or `removal`, so a keyword search won't find it.
4. **`retract_reason` is not a symbol — it's a metadata key.** `locate_retract_reason_symbol` returned `definitions: []` and `count: 0`. The 52 "usages" are all `node.metadata.get("retract_reason")` / `meta["retract_reason"] = reason`-style accesses across `reasons/compact.py:100`, `reasons/export_markdown.py:54,103-105`, `reasons/network.py:173`, `reasons/report_gated.py:67,104,130`, `reasons/api.py:1341,1382,1626-1714,4515`, `reasons/build_wiki.py:129`, `reasons/cli.py:306,570-571,2813`, and `reasons/pg.py:375`. A symbol search is the wrong tool; a string search of metadata keys is the right one.

## The most consequential finding: the CHANGELOG is stale

`read_changelog` returns 140 lines ending at **`[0.18.0] - 2026-04-25`**, while `pyproject.toml` declares **`version = "0.59.0"`**. That's a 41-release gap (0.19.0 → 0.59.0) with no changelog entries. Any deprecation or removal decisions made in that window — including the `migrate-defeaters` work that `reasons/api.py:1626` implements and `reasons/cli.py:3493` exposes — are **not captured in the repo**. This is likely the real reason the search felt empty: the historical narrative the reviewer is looking for has been written down, if at all, in remote issues/PRs rather than in-tree.

## What is actually documented about retraction reasons

The changelog *does* record the origin of the feature: `[0.4.0] - 2026-03-23` added "`--reason` flag on `retract` command with audit trail (#1)" and "Retract reason included in `export-markdown` and `compact` output." Those `#1`/`#2`/`#3` cross-references are the *only* local issue references in the changelog, and none of them mention deprecation or removal. Meanwhile `reasons/compact.py:100-102` and `reasons/export_markdown.py:54,103-105` still read `retract_reason` (falling back to `stale_reason`), and `reasons/pg.py:375` / `reasons/network.py:173` still *write* `retract_reason` into metadata. So the string-keyed field is alive in code even though a graph-native defeater migration exists.

## What's missing from the observations

To actually answer "search issues/PRs," we'd need:
- The Git remote (`.git/config`) or a `repository`/`homepage` field in `pyproject.toml` — neither is present.
- The contents of `.github/` and `.gitlab/` (issue templates, PR templates, CODEOWNERS).
- The commit history or blame for `reasons/api.py:1626` and `reasons/cli.py:3493` (when was `migrate-defeaters` introduced?).
- The changelog entries for versions 0.19.0–0.59.0, which would tell us whether `retract_reason` is formally deprecated or still supported.

Without those, a local grep is guaranteed to be zero — and the correct next action is to query the remote issue tracker directly using the same four terms.

## Topics to Explore

- [function] `reasons/api.py:migrate_defeaters` — The actual "deprecation path" (`api.py:1626`) that converts string `retract_reason` into graph-native defeaters; inspecting it will tell you whether the field is being phased out or kept dual-written.
- [file] `reasons/api.py` — Contains the highest concentration of `retract_reason` reads/writes (`1341`, `1382`, `1626-1714`, `4515`); tracks the field's lifecycle better than any doc.
- [file] `reasons/metadata.py` — The `SCHEMA_VERSION = "1.0"` and `build_meta()` helper are the closest thing to a schema-versioning / migration contract; there is no "legacy metadata" handler here, which is itself notable.
- [general] `changelog-gap-0.19-to-0.59` — 41 releases of history are missing from `CHANGELOG.md`; fetching them from the remote tag history is required before concluding "deprecation" was never discussed.
- [repo] `github-gitlab-issue-tracker` — The search must target the remote tracker (not the local tree) because no issue templates, remote config, or on-disk cross-references exist in this repo.

## Beliefs

- `retract_reason-is-a-metadata-key` — `retract_reason` has zero Python symbol definitions; all 52 usages are string metadata accesses such as `node.metadata.get("retract_reason")` or `meta["retract_reason"] = reason` (e.g. `reasons/network.py:173`, `reasons/pg.py:375`).
- `migrate-defeaters-replaces-retract-reason` — The `migrate-defeaters` command (`reasons/cli.py:3493`) backed by `reasons/api.py:1626` converts string-based `retract_reason` entries into graph-native defeaters, which is the repo's only visible deprecation-style migration.
- `changelog-is-stale` — `CHANGELOG.md` stops at `[0.18.0]` while `pyproject.toml` declares `version = "0.59.0"`, leaving 41 releases undocumented in-tree.
- `retract-reason-feeds-export-and-compact` — `retract_reason` and its `stale_reason` fallback feed `export_markdown.py:54,103-105` and `compact.py:100-102`, so changing or removing the key would alter both markdown export and the budgeted summary output.
- `no-local-issue-tracker-references` — The repo contains no GitHub/GitLab issue or PR URLs, no `.github/`/`.gitlab/` templates referenced in observations, and no in-tree prose using "legacy metadata", "deprecation", or "removal"; the four-term search must query the remote tracker.
