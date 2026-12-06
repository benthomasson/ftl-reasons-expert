---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Define which repositories, branches, and import patterns are in scope so the search result is reproducible.

# Defining Repositories, Branches, and Import Patterns in Scope

## Short Answer

**The codebase does not currently define a "search scope" covering repositories, branches, or import patterns.** The observations show repeated searches for this concept returning nothing:

- `grep_search_scope` (pattern `search_scope|scope.*repositories|branches.*scope`) → **0 matches**
- `grep_reproducible_scope` → only hits for `seed: Random seed for reproducible sampling/clustering`, which is about RNG determinism in `reasons/derive.py:194`, `reasons/derive.py:452`, and CLI flags in `reasons/cli.py:3513`, `reasons/cli.py:3856`, `reasons/cli.py:3948` — unrelated to repository/branch scoping.
- `grep_branches` → the only "branch" concept in the code is **GitHub URL pinning** (branch ref → commit SHA) in `reasons/check_stale.py:293-296`, plus one code comment about an `else` branch in `reasons/import_agent.py:404`.

So the literal task — "define which repositories, branches, and import patterns are in scope so the search result is reproducible" — has **no first-class implementation** in the files observed. What exists are adjacent capabilities that you would compose to build it.

## What Actually Exists (Adjacent Functionality)

### 1. `search-sources` — FTS5 source-chunk search (no repo/branch scoping)
- Command registered at `reasons/cli.py:3824-3825`:
  > `p = sub.add_parser("search-sources", help="Search source document chunks from an FTS5 index (no LLM)")`
- Handler: `cmd_search_sources` at `reasons/cli.py:1403`
- Core function: `search_source_chunks(query, sources_db, top_k=10)` at `reasons/ask.py:219`, with `_search_source_chunks` wrapper at `reasons/ask.py:251`
- Tests: `tests/test_search_sources.py` (whole file) and `tests/test_ask.py:628-663`

This is the search surface that *would* need a scope filter, but its signature (`query, sources_db, top_k`) has no repository, branch, or path-pattern parameters. Scope is therefore implicit in **which rows happen to be in `sources_db`** — not declared anywhere.

### 2. `--source-repos` exists only on `export-card`, not on search
- `reasons/cli.py:3677` and `reasons/cli.py:3713`:
  > `p.add_argument("--source-repos", nargs="*", help="Source repository identifiers")`
- `reasons/export_card.py:44` documents `source_repos: Source repository identifiers`

This is the only place a "set of repositories" is an explicit argument — but it feeds the card export, and the observed code does **not** wire it into `search-sources` or `search_source_chunks`.

### 3. Branch → SHA pinning is the only branch concept
- `reasons/check_stale.py:293-296` rewrites GitHub blob URLs from a branch ref to a commit SHA (handles slashes in branch names).
- CLI flag at `reasons/cli.py:3752`: `help="Rewrite source_url from branch URLs to SHA-pinned URLs"`
- Tests: `tests/test_pin_sources.py:94, 105-111`

This is the *reproducibility* primitive the codebase already trusts: instead of recording "branch X", it records the SHA. Any reproducible search scope should reuse this convention rather than invent a new one.

### 4. `reasons search` (node search) is unrelated
- `reasons search QUERY` searches belief node text/ID (README "Commands" table; no dedicated grep hit here). It has no repo/branch awareness at all.

## What Is Missing

To make "which repositories, branches, and import patterns are in scope" reproducible, you would need to add, and none of the observations show these:

1. **A scope schema** — e.g., a `scope` table or a `--scope` file recording: repo URL, **pinned SHA** (per `check_stale.py:293`), and glob patterns for import paths.
2. **Plumbed parameters** — `search_source_chunks` (`reasons/ask.py:219`) has no repo/branch/path-pattern args; `cmd_search_sources` (`reasons/cli.py:1403`) would need to accept and pass them.
3. **Import-pattern filtering** — there is no grep hit for `import_patterns` / `import patterns`; the only import machinery references are the `reasons/import_beliefs.py` and `reasons/import_agent.py` **module importers**, not Python `import` statement pattern matching.
4. **Unread skill doc** — `.claude/skills/reasons/SKILL.md` is listed (`list_skills_dir` entries) but its content was *not* returned. It is the single most likely place a declared convention would live; its contents are the main gap in the observations.

### Verdict on sufficiency
The observations are **insufficient** to answer the stated question because the feature does not exist in the searched code. They are, however, sufficient to state that conclusion confidently: three independent greps (`grep_search_scope`, `grep_reproducible_scope`, `grep_branches`) each fail to surface a repo/branch/import-pattern scope definition, and the search entry points (`reasons/ask.py:219`, `reasons/cli.py:1403`) have signatures that exclude such filters.

## Topics to Explore

- [file] `.claude/skills/reasons/SKILL.md` — Listed under `.claude/skills/` but never read; the most likely place a scope convention is documented, and the key missing observation.
- [function] `reasons/ask.py:search_source_chunks` — The FTS5 search entry point whose signature (`query, sources_db, top_k`) would need repo/branch/pattern parameters for reproducible scoping.
- [function] `reasons/check_stale.py:_rewrite_branch_to_sha` (around line 293) — The existing branch→SHA pinning logic to reuse as the reproducible-branch primitive.
- [file] `reasons/export_card.py` — Where `--source-repos` is actually consumed (`source_repos` field at line 44); shows how a repo set is currently passed around.
- [general] `import-pattern-scoping` — The fully missing layer: no `import_patterns` symbol exists anywhere in the grep results, so this is greenfield.

## Beliefs

- `search-sources-uses-fts5-index` — The `search-sources` command searches an FTS5 index of source document chunks and explicitly performs no LLM call (`reasons/cli.py:3824-3825`).
- `search-source-chunks-has-no-scope-params` — `search_source_chunks(query, sources_db, top_k=10)` in `reasons/ask.py:219` accepts no repository, branch, or import-pattern arguments.
- `source-repos-is-an-export-card-arg-only` — `--source-repos` is declared only on the export-card parser (`reasons/cli.py:3677`, `reasons/cli.py:3713`) and maps to `source_repos` in `reasons/export_card.py:44`.
- `branch-reproducibility-requires-sha-pinning` — Reproducible branch references are implemented by rewriting GitHub blob URLs from branch refs to commit SHAs in `reasons/check_stale.py:293-296`.
- `no-search-scope-symbol-exists` — All three scope-related greps (`search_scope`, `search.*sources|repositor`, `branch|branches`) return zero definitions of a repository/branch/import-pattern scope object.
