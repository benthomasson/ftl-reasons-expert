---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Establish default root/glob for each observation tool before treating "zero matches" as evidence of absence

# Establish default root/glob for each observation tool before treating "zero matches" as evidence of absence

## What the rule actually says

A search tool's "zero matches" is a claim about its **search scope**, not about the codebase. Formally:

> `grep(pattern) → 0 matches` proves only `pattern ∉ files(root, glob)` — nothing more.

To upgrade that to "the pattern is absent from the repo," you need `files(root, glob)` to cover everything you care about. Every observation tool ships *silent* defaults — the root it searches when none is passed (cwd vs. repo root vs. a source subdir), the glob it applies (`*.py` only? `**/*`?), whether dot-directories like `.claude/` are included, whether `.gitignore`d files are skipped, case sensitivity. Those defaults determine what a zero *means*. Hence the rule: establish each tool's default root/glob **first**; until then, every zero-match result means "absent from an unknown scope," never "absent."

## This observation set contains its own counterexample

The clearest demonstration is `grep_reasons_lib_references`: pattern `reasons_lib`, `total_count: 0`.

Yet two other observations in the same batch read files that contain that exact string verbatim:

- **`CLAUDE.md`** (read in full, 99 lines, `start_line: 0`):
  - line 23 — `reasons/  # importable as import reasons (also aliased as reasons_lib for backwards compat)`
  - line 34 — `reasons_lib/  # backwards-compat shim — re-exports from reasons/`
- **`pyproject.toml`** (read in full, 35 lines):
  - line 30 — `packages = ["reasons", "reasons_lib"]` under `[tool.setuptools]`

So the only correct reading of that grep is: *"`reasons_lib` does not appear in whatever root/glob that invocation searched."* It is provably **not** "the repo has no references to `reasons_lib`." Anyone who acted on the zero — e.g., concluding the compat shim is unreferenced and deletable — would be contradicted by their own packaging config: setuptools builds `reasons_lib` as a package, and the console scripts at `pyproject.toml` lines 26–27 (`reasons.cli:main`, `reasons.mcp_server:main`) depend on those imports resolving.

Plausible mechanisms (none confirmable from the data — see below): a default root pointed at a source subdirectory, a default glob limited to `*.py`, or a policy that skips root-level config/docs files. Note the shim itself might legitimately not contain the literal string (a pure `from reasons import *` re-export wouldn't) — which is exactly why a zero without a scope is uninterpretable.

## Why zeros are hit hardest: the provenance asymmetry

Compare what each observation tool records about its own scope:

| Tool | Scope metadata recorded |
|---|---|
| `read` (×2) | `file`, `start_line`, `total_lines`, `lines_returned` — complete |
| `list` | `dir: ".claude/skills"` — explicit root |
| `grep` (×4) | `pattern`, `matches`, `total_count` — **no root, no glob, no hidden-file policy** |

A `read` returning 99 lines is self-describing. A `list` of `.claude/skills` returning 2 entries tells you exactly what was enumerated. A `grep` returning 5 matches is still usable — the matches cite their files (`.claude/skills/reasons/SKILL.md` lines 173–175, 188, 196). But a grep returning **zero** has no matches to self-describe: the scope metadata *is* the entire informational content of the result, and it's missing. Zero-match results are precisely the ones where provenance is load-bearing, and precisely the ones this observation format strips.

## Scope demonstrably varies between invocations

The `observation` grep found matches inside `.claude/skills/reasons/SKILL.md` — a path under a dot-directory — while the `reasons_lib` grep missed root-level `CLAUDE.md` and `pyproject.toml`. Whatever the individual causes (explicit root vs. default, different globs), the batch shows "grep" is not one uniform experiment across observations. Any cross-observation reasoning like "we grepped all files and found neither X nor Y" silently assumes identical scopes that the data disproves.

This also applies to the two greps that searched for the meta-phrases themselves: `"zero matches"` and `"evidence of absence"` both returned `total_count: 0`. That's *consistent* with the two files we read in full (neither CLAUDE.md nor pyproject.toml contains those phrases), but SKILL.md and README.md were never read in full, so those zeros remain plausible-but-unverified pending scope.

## The mirror trap: presence needs scope too

Scope discipline also guards against false *positives* in interpretation. All five `observation` hits (SKILL.md lines 173–175, 188, 196) are TMS **belief-node IDs** in CLI examples — `reasons add observation-1 "What we observed" --source "repo:entries/2026/03/17/finding.md"`, `reasons retract observation-1`, `reasons assert observation-1` — not discussion of grep/read/list tooling. Searching "observation" to find tool documentation returns hits about something else entirely. A match is evidence of a *string*, not a *concept*.

There's a nice resonance with this repo's own design: `check_stale.py` and `merkle.py` exist (per CLAUDE.md's project structure, lines 31–32) because a belief is only as trustworthy as its verified provenance (`--source` at SKILL.md line 173). The observation-tool rule is the same epistemology applied to code exploration: a conclusion ("X is absent") is only as trustworthy as the recorded provenance of the search that produced it.

## What's missing from the observations

The observations are **insufficient to fully ground the rule**, because:

1. **Root/glob parameters for each grep** — the decisive metadata — are absent from all four grep results.
2. **The grep tool's own source or docs** are not in this repo (pyproject.toml packages only `reasons` and `reasons_lib`; the observation tools are harness-level), so defaults cannot be read from code.
3. **`reasons_lib/__init__.py` was never read** — needed to determine whether the shim's code contains the literal string, separating "scope excluded the file" from "the file genuinely lacks the string."
4. **Only 5 matched lines of SKILL.md were captured** — we cannot confirm whether it discusses search discipline elsewhere.
5. **`.gitignore` and harness config** were not examined, so hypotheses like "grep respects gitignore" or "grep skips dot-directories by default" can't be tested.

## Practical takeaways

- Phrase every negative result as "absent from ⟨scope⟩," and make the scope explicit.
- **Canary-validate scope**: grep a string you *know* exists (`reasons_lib`, after reading `pyproject.toml` line 30). A canary returning zero invalidates every zero from that configuration.
- Prefer self-describing observations (`read`: file + line range; `list`: dir) when absence claims matter; triangulate greps against reads.
- Record the effective root/glob on every search result — downstream consumers (human or LLM) cannot weigh evidence they cannot see.

## Topics to Explore

- [file] `.claude/skills/reasons/SKILL.md` — The repo's only agent-guidance doc; just 5 matched lines (173–196) were observed, all TMS node examples. Reading it in full would show whether its `--source` convention extends to any search/verification discipline.
- [file] `reasons_lib/__init__.py` — The shim referenced at CLAUDE.md line 34 and packaged at pyproject.toml line 30, but never read. Its content adjudicates whether the "reasons_lib" grep zero is purely a scope artifact or also a content fact.
- [function] `reasons/cli.py:main` — The in-repo analogue of the problem: the CLI dispatch behind `reasons search "query"` (documented in CLAUDE.md's Commands section). Inspect what a zero-result search means — which node states (IN/OUT), fields (text vs. ID), and sources are in scope.
- [general] `grep-tool-defaults` — Determine the harness grep tool's default root, glob, dot-directory handling, case sensitivity, and gitignore behavior; none of it is discoverable from this repo, yet it defines the meaning of every zero.
- [general] `canary-verification` — The practice of validating search scope with a known-present string before citing zero matches as evidence of absence; this dataset's `reasons_lib` result is a failed canary.

## Beliefs

- `grep-reasons-lib-zero-is-false-negative` — The grep for `reasons_lib` returned `total_count: 0` even though the string appears verbatim in CLAUDE.md (lines 23 and 34, 0-indexed) and pyproject.toml (line 30), so the result reflects search scope, not the codebase.
- `grep-observations-omit-root-and-glob` — All four grep observations record only `pattern`, `matches`, and `total_count` with no root or glob, while the read and list observations record their full scope (`file`/`start_line`/`lines_returned` and `dir` respectively).
- `grep-coverage-varies-between-invocations` — The "observation" grep reached the dot-directory `.claude/skills/reasons/SKILL.md` while the "reasons_lib" grep missed root-level CLAUDE.md and pyproject.toml, proving effective search scope is not uniform across grep invocations in this dataset.
- `observation-matches-are-belief-node-ids` — All five "observation" matches in `.claude/skills/reasons/SKILL.md` (lines 173–175, 188, 196) are TMS belief-node IDs in CLI examples (`observation-1`, `observation-2`), not references to grep/read/list tooling.
- `reasons-lib-is-backwards-compat-shim` — `reasons_lib/` exists solely as a backwards-compatibility shim re-exporting from `reasons/`, per CLAUDE.md's project structure and pyproject.toml's `packages = ["reasons", "reasons_lib"]`.
