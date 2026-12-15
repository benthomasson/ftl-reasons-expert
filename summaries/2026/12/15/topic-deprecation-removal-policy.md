---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Search docs, README, changelog, and release notes for a removal version or support window for `research` and the `--domain-id` alias.

# Removal Version / Support Window for `research` and `--domain-id`

## Short answer

**Nothing in the markdown docs, `README.md`, `CHANGELOG.md`, or release notes documents a removal version or support window for either item.** Both are undocumented as deprecations in the user-facing docs; the only deprecation signal for `research` lives in the CLI parser's `help=` string, and `--domain-id` never appears in the docs at all.

## Evidence for `research`

The command **is** explicitly marked deprecated in code, but only in one place:

- `reasons/cli.py:4286` — `# repair (formerly research)`
- `reasons/cli.py:4299` — `# research (backward-compatible alias for repair)`
- `reasons/cli.py:4300` — `p = sub.add_parser("research", help="Alias for 'repair' (deprecated)")`
- `reasons/cli.py:4463` — dispatch table maps `"research"` → `cmd_repair`
- `reasons/api.py:5568` — `research = repair` (Python alias)
- `reasons/api.py:5508` — the underlying `repair` docstring

However, **no markdown file mentions a removal version**:

- `README.md` (243 lines) does **not** list `research` or `repair` in its command table (see lines 160–197). The `research` matches at `README.md:13`, `:176`, `:187` are the word "reasoning"/"trace" contexts, not the command.
- `CHANGELOG.md` (140 lines, versions `0.1.0`–`0.18.0`) contains **zero** mentions of `research` or `repair`. The rename from `research` → `repair` is not recorded at all — not even as a "Changed"/"Deprecated" entry.
- `.claude/skills/reasons/SKILL.md:127` and `:170` mention "research registry" — this refers to *the activity of researching a registry*, not the CLI command, and is not a deprecation notice.
- The only true "backwards-compat" warnings in markdown are unrelated: `CLAUDE.md:24` and `CLAUDE.md:35` describe the `reasons_lib` shim, not the `research` command.

**Conclusion:** `research` is flag-level deprecated (`help="Alias for 'repair' (deprecated)"`) but has **no announced removal version and no support window** anywhere in docs/changelog/release notes. The changelog is also incomplete regarding this rename.

## Evidence for `--domain-id`

- The `search_markdown_for_research_and_domain_id` search returned **zero** hits for `--domain-id` or `domain-id` in any markdown file.
- `README.md` command table (lines 160–197) and `CHANGELOG.md` never mention `--domain-id`.
- The code search (`search_code_for_domain_id_alias`, 467 matches, 30 shown) shows `domain_id` only as a **Python function parameter** — e.g. `reasons/api.py:184` `def _pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)`, and `domain_id=None` on nearly every public API function (`api.py:193, 217, 243, 293, 415, 474, 513, 581, 649, 756, 774, 788, 870, 943`).
- **No match was returned within `reasons/cli.py`** for the pattern, meaning the `--domain-id` CLI flag (if it exists) was not captured in the sampled results.

So there is **no documented support window or removal plan** for `--domain-id`; more strongly, there is no documentation of it at all, and the observed evidence is consistent with `domain_id` being an internal PostgreSQL-dispatch parameter rather than a user-facing CLI alias.

## What's missing from the observations

To fully close this question you would need:

1. The actual `argparse` block in `reasons/cli.py` where `--domain-id` (if any) is registered, to confirm whether that flag even exists as a user-facing alias.
2. The full `CHANGELOG.md` history *before* `0.1.0` and *between* the missing version bumps (`0.8`, `0.9`, `0.11` are absent from the 140-line file) — the `research`→`repair` rename likely occurred in one of these omitted entries.
3. Any `docs/` directory or GitHub Releases page not enumerated by `list_top_level_for_release_notes` (only `reasons/`, `reasons_lib/`, and `tests/` are present; no `docs/` dir appears at top level).

## Topics to Explore

- [function] `reasons/cli.py:cmd_repair` — The command that `research` aliases; confirms whether deprecation warnings are emitted at runtime versus only in `--help`
- [file] `CHANGELOG.md` — The 140-line changelog is incomplete (versions `0.8`, `0.9`, `0.11` missing, no `repair` rename entry); check whether the missing history is elsewhere
- [general] `pg-domain-id-flag` — Confirm whether `--domain-id` is a real CLI flag in `reasons/cli.py` or only a Python API kwarg in `reasons/api.py`
- [function] `reasons/cli.py:argparse_parser` — Locate the parser registration block to see how deprecations are surfaced (help text vs. `warnings.warn`)
- [general] `release-notes` — Compare GitHub Releases / PyPI uploads against `CHANGELOG.md` to find the actual version where `research` was renamed to `repair`

## Beliefs

- `research-command-is-deprecated-alias-for-repair` — `reasons/cli.py:4300` registers `research` with `help="Alias for 'repair' (deprecated)"`, and `reasons/cli.py:4463` dispatches it to `cmd_repair`.
- `research-has-no-documented-removal-version` — Neither `CHANGELOG.md` nor `README.md` contains any removal version or support window for the `research` command.
- `changelog-omits-repair-rename` — The `research` → `repair` rename does not appear anywhere in `CHANGELOG.md`, indicating the changelog is incomplete for this change.
- `domain-id-is-api-kwarg-not-documented-cli-flag` — `domain_id` appears only as a Python parameter in `reasons/api.py` (e.g. `:184`, `:193`); no markdown or CLI-registration hit for `--domain-id` was observed.
- `reasons-lib-shim-is-unrelated-backwards-compat` — The only backwards-compat notices in markdown (`CLAUDE.md:24`, `:35`) concern the `reasons_lib` import shim, not `research` or `--domain-id`.
