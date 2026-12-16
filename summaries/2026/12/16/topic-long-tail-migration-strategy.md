---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Plan docs, changelog entries, and warning visibility for sporadic users if curation is deprecated.

## Summary

The short answer: **this question can't be answered as written for curation, because there is no "curation" feature in this codebase.**

- `search_curation_references` returned **0 matches** across the whole repo for the pattern `curation`.
- `search_sporadic_references` also returned **0 matches** for `sporadic`.
- The observations contain **no plan-docs directory** — only `CLAUDE.md` and `.claude/skills/reasons/SKILL.md` at the root of `.claude/skills` (`list_claude_skills_directory`). Nothing under `plans/`, `docs/plans/`, or similar.

So "if curation is deprecated" is a counterfactual with no referent. What we *can* answer is the adjacent, observable question: **how does this repo currently handle deprecation, changelog entries, and warnings — and how would sporadic users actually see them?** The observations give a fairly clear (and somewhat surprising) answer.

## Changelog: where a deprecation entry would go

`CHANGELOG.md` exists, is 140 lines, and explicitly states it follows **Keep a Changelog 1.1.0** (`read_changelog`, lines 1–5). The current structure:

- Latest released heading is `## [0.18.0] - 2026-04-25`, with subsections `### Added` (and other versions use `### Changed` / `### Fixed`).
- There is **no `## [Unreleased]` section** at the top — line 5 goes straight to `0.18.0`.
- No `### Deprecated` subsection appears in any released version, even though `0.3.0` records a rename (`rms` → `reasons`) under `### Changed`.

Under Keep a Changelog convention, a curation deprecation would need a new `### Deprecated` subsection (either under a new `[Unreleased]` block or the next version heading). Precedent suggests the maintainers currently fold breaking-ish changes into `### Changed` rather than `### Deprecated`, so a curation deprecation would likely need a convention decision, not just an entry.

## Deprecation: how this repo actually does it

There are only three `deprecat` matches (`search_deprecation_references`):

1. `reasons/api.py:4735` — this is **not** a deprecation mechanism; it's an entry in a keyword list (`'outdated', 'deprecated', 'fragile', ...`) used for text classification, alongside `api.py:4738` (`'warning'`, `'danger'`) and `api.py:4761` ("warning mechanisms as part of normal system behavior").
2. `reasons/cli.py:3402` — `help="(deprecated alias for --domain-id)"`.
3. `reasons/cli.py:4300` — `p = sub.add_parser("research", help="Alias for 'repair' (deprecated)")`.

Points 2 and 3 are the real precedent, and it's important: **deprecation in this codebase is documented in `--help` text only.** There is no runtime `DeprecationWarning`, no log entry, and no stderr nudge when a user actually invokes `research` or the old `--domain-id` alias. A sporadic user who runs the deprecated command gets the normal behavior silently.

## Warning visibility for sporadic users

Warning machinery exists, but in two very different visibility tiers:

**Tier 1 — surfaced during the CLI invocation** (visible to sporadic users):

- `_warn_multi_premise(premise_count, any_mode)` in `reasons/cli.py:35`, called at `cli.py:65` and `cli.py:87` after `add`-style commands. This is the only helper that functions as a *user-facing advisory* on the CLI path.
- The changelog credits this pattern: `0.17.0` added "3+ premise warning with `--any` tip" and "Restoration hints on retraction" (`read_changelog`, 0.17.0 `### Added`). So the established way to nudge users is a CLI-time message emitted from a handler, not a logger call.
- `_warn_regex_experimental()` is defined at `reasons/api.py:3715` and invoked at `api.py:3289`; it is a dedicated warning hook, but it lives in the API layer rather than the CLI, so its visibility depends on how it prints.

**Tier 2 — recorded, but not shown unless you go looking** (easy for sporadic users to miss):

- `reasons/network.py:942` — `self._log("warn", dep_id, f"dangling dependent of {current_id}")`. This pushes an `action: "warn"` entry into the network's in-memory log. It is only visible if the user later runs `reasons log` (listed in `CLAUDE.md` under Commands). `tests/test_dangling_dependents.py:49–87` verifies these entries exist (`warnings = [e for e in net.log if e["action"] == "warn"]`) — confirming that the contract is *log membership*, not console output.
- `reasons/api.py:2549` — `logger.warning("Failed to push node %s: %s", nid, exc)`. Standard library logging; a several-times-a-month user who hasn't configured logging will not see this.

## Implication for a curation deprecation

If curation were deprecated following existing precedent, a sporadic user would experience:

- **Changelog**: only if they read `CHANGELOG.md`, and only if a new `### Deprecated` (or `### Changed`) entry is added — none exists today for any feature. Acceptance criterion: entry lands under the next version heading, since there is no `[Unreleased]` block.
- **CLI**: nothing at runtime, unless the deprecation is wired through a helper like `_warn_multi_premise` (`reasons/cli.py:35`) instead of the `help=`-only pattern at `cli.py:3402` / `cli.py:4300`. Precedent argues *against* a runtime warning.
- **Logs**: nothing, unless the deprecation writes `self._log("warn", ...)` like `network.py:942` — and then it's only discoverable via `reasons log`, which sporadic users are unlikely to run unprompted.

**What's missing to give a definitive answer:** (a) the contents of `.claude/skills/reasons/SKILL.md` and any hidden plan-docs convention, (b) the body of `_warn_regex_experimental()` at `api.py:3715` to see whether the API layer prints to stderr or only logs, and (c) any curation implementation outside the searched paths (0 matches suggests none, but the search scope itself isn't described).

## Topics to Explore

- [file] `reasons/cli.py` — Inspect lines 3350–3450 and 4250–4350 to confirm the "deprecated alias via `help=` text only, no runtime warning" pattern before designing any curation deprecation.
- [function] `reasons/cli.py:_warn_multi_premise` — The only CLI-time advisory helper in the codebase; the natural template if a deprecation *should* be visible at runtime.
- [file] `reasons/network.py` — Examine `_log` and the `"warn"` action around line 942 to understand the tier-2 warning channel that only surfaces via `reasons log`.
- [file] `CHANGELOG.md` — Decide whether to introduce an `## [Unreleased]` block and a `### Deprecated` subsection, since neither exists yet.
- [file] `.claude/skills/reasons/SKILL.md` — The closest thing to a plan/agent-instructions doc; check whether deprecation policy is recorded there rather than in a plans directory.

## Beliefs

- `curation-absent-from-codebase` — A repo-wide search for `curation` returns 0 matches, so no curation feature exists to deprecate.
- `deprecation-is-help-text-only` — The two real deprecations (`reasons/cli.py:3402`, `reasons/cli.py:4300`) are surfaced exclusively through `help=` strings, with no runtime `DeprecationWarning` or log entry.
- `cli-warnings-emit-at-call-time` — `_warn_multi_premise` (`reasons/cli.py:35`) is invoked from command handlers at `cli.py:65` and `cli.py:87`, making it the only warning path visible during a normal CLI run.
- `network-warnings-persist-to-log` — `reasons/network.py:942` writes `action: "warn"` entries into the network log, which `tests/test_dangling_dependents.py` asserts against and which users only see via `reasons log`.
- `changelog-follows-keep-a-changelog-without-unreleased` — `CHANGELOG.md` declares Keep a Changelog 1.1.0, uses per-version `Added`/`Changed`/`Fixed` sections, and has no `## [Unreleased]` or `### Deprecated` section yet.
