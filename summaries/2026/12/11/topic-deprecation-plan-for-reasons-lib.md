---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Whether the shim has a stated removal target, which would be the likely subject of any issue/PR body mentioning it.

Short answer: **No — the shim has no stated removal target.** The codebase identifies `reasons_lib` as a backwards-compatibility shim, but it does not state a version, date, or condition for removing it.

Evidence:

- `reasons_lib/__init__.py:1` only says:
  `"""Backwards-compatibility shim — use ``import reasons`` instead."""`
  and line 2 simply does `from reasons import *`.
- The per-module shims use the same pattern, e.g. `reasons_lib/api.py:1` says use `from reasons.api` instead, `reasons_lib/ask.py:1` says use `from reasons.ask` instead, etc. None mention “remove in”, “deprecated until”, or a target release.
- `CLAUDE.md:24` says `reasons/` is also aliased as `reasons_lib` for backwards compat, and `CLAUDE.md:35` says `reasons_lib/` is a backwards-compat shim re-exporting from `reasons/`. Neither line states a removal target.
- The `find_removal_target_language` results contain no match that assigns a removal version/date to `reasons_lib`. The “deprecated” hits are unrelated:
  - `reasons/cli.py:3402` — deprecated alias for `--domain-id`
  - `reasons/cli.py:4300` — `research` alias for `repair` marked deprecated
  - `reasons/api.py:4735` — a keyword vocabulary list containing `"deprecated"`
  - `reasons/storage.py:105` — data removed by `reasons embed`, not shim removal
- `find_todo_or_remove_comments_in_reasons` returned zero matches, so there is no visible TODO/FIXME/removal note in `reasons/`.
- `find_shim_compat_docs` only finds compatibility descriptions in `CLAUDE.md` and `README.md`; no removal timeline appears.

Therefore, if an issue/PR body mentions this shim, the likely subject is **the absence of a removal plan**: e.g. “Remove the `reasons_lib` backwards-compatibility shim” or “Define a removal target/deprecation schedule for `reasons_lib`.” It would not be citing an existing target.

What’s missing: the observations do not include `pyproject.toml`, changelog/release notes, issue templates, or actual deprecation warnings. If a removal target exists, it would likely be there rather than in the shim docstrings.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirms the shim is only a wildcard re-export from `reasons`; check whether any deprecation warning or version gate should be added.
- [file] `CLAUDE.md` — Lines 24 and 35 describe the backwards-compat alias but contain no removal policy; check whether project docs elsewhere define deprecation timelines.
- [general] `deprecation-policy` — Search changelogs, release notes, `pyproject.toml`, and issue templates for versioned removal targets or deprecation conventions.
- [general] `reasons_lib-usage-scan` — Identify internal and external imports of `reasons_lib` to estimate the blast radius before proposing removal.
- [file] `reasons/cli.py` — Contains other deprecated aliases at lines 3402 and 4300, useful for comparing whether the project ever states removal targets.

## Beliefs

- `reasons-lib-is-backward-compat-shim` — Every observed `reasons_lib` module docstring identifies it as a backwards-compatibility shim that points users to `reasons`.
- `reasons-lib-shim-has-no-removal-target` — No observed docstring, comment, or compatibility note states a version, date, or condition for removing `reasons_lib`.
- `reasons-lib-init-wildcard-reexports-reasons` — `reasons_lib/__init__.py` imports `*` from `reasons`, making it an alias package rather than an independent implementation.
- `backwards-compat-docs-lack-removal-date` — `CLAUDE.md:24` and `CLAUDE.md:35` describe the alias/shim but do not define a deprecation or removal schedule.
- `deprecated-cli-aliases-are-unrelated-to-shim` — The deprecated CLI aliases in `reasons/cli.py:3402` and `reasons/cli.py:4300` are UI aliases, not removal targets for `reasons_lib`.
