---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: If the project ever needs patent grants or explicit trademark terms, MIT provides neither; understanding the tradeoffs helps future license decisions.

# License Posture: Patent & Trademark Gaps in an MIT Project

## What the current license actually grants

`LICENSE` (22 lines, 21 returned starting at line 1) contains the verbatim MIT text, with `Copyright (c) 2026 Ben Thomasson` near the top. The operative clauses are:

- **Grant** (roughly lines 4–8): permission to "use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies," subject only to the notice condition on the following lines.
- **Condition** (lines ~10–11): the copyright and permission notice must ship with all copies.
- **Disclaimer** (lines ~13–21): the software is provided **"AS IS"**, with an explicit exclusion of *all* warranties, including fitness for a particular purpose and noninfringement, and a liability limitation.

Two things are conspicuously absent from that text:

1. **No express patent grant.** MIT says nothing about patents. Any patent license is at best *implied* as a matter of legal interpretation; there is no clause equivalent to Apache-2.0 §3, which explicitly grants a royalty-free patent license from contributors and terminates for patent litigants.
2. **No trademark clause.** MIT does not grant trademark rights, and it also does not include an explicit "no endorsement / no trademark license" statement like Apache-2.0 §6. The project name (`ftl-reasons`, per `pyproject.toml` line 7) and any branding are simply unaddressed.

## Where the license is declared

`pyproject.toml` line 9 is the only machine-readable declaration: `license = "MIT"`. That string is what PyPI and downstream tooling will surface. `CHANGELOG.md` line 115 mentions "PyPI packaging with readme and license" only as a historical note — there is no narrative license documentation.

## The "mit" strings in code are *not* the project license

A repo-wide search for `license|License|MIT|copyright` returns 45 hits, but most are noise (`LIMIT` in SQL in `reasons/ask.py:244`, `reasons/pg.py:750/756/1238`, `reasons/embeddings.py:291`, `reasons/api.py:3595`; git sample hooks; `prepare-commit-msg.sample`). The **real** license-related code is a *second, unrelated concept*:

- `reasons/export_card.py:33` — `license: str = "mit"` default
- `reasons/export_card.py:42, 80, 159, 161` — writes `license: mit` into an exported card's YAML and a `## License` section
- `reasons/api.py:2416, 2684, 2692, 2454` — passes `license=` through the API
- `reasons/cli.py:1028, 1100, 3814, 3850` — `--license` argument, default `"mit"`

These are **per-card content metadata** (labels stamped onto exported artifacts), not a licensing grant for the `ftl-reasons` source. A future license decision must change `LICENSE` and `pyproject.toml`; the `--license` default is a separate, arguably confusing knob that should not be mistaken for the project license.

## Contributor agreements: none

The pattern search for `CLA|Contributor License|DCO|Developer Certificate|patent|trademark` returned only three matches, all false positives: `.claude/skills/reasons/SKILL.md:162,221` and `CLAUDE.md:1` all hit the substring `CLA` inside "CLAUDE.md". Consequently:

- **No CLA** and **no DCO** exists in the observed tree.
- The repo-wide `patent|Patent|trademark|Trademark` search returns **0 matches**.

## The tradeoff, spelled out

**Staying with MIT is simple and maximally permissive:** short, OSI-approved, GPL-compatible, understood by every consumer, and already wired into `pyproject.toml`. For a research/utility library like this one, that's often the right default.

**But MIT buys you neither of the two protections you asked about:**

| Concern | MIT | What would address it |
|---|---|---|
| Explicit patent grant from contributors / covenant not to sue | ✗ (implied at best) | Apache-2.0 §3, MPL-2.0, or a patent grant in a CLA |
| Termination of patent rights if a user sues over patents | ✗ | Apache-2.0 §3 (defensive termination) |
| Explicit trademark / no-endorsement clause | ✗ | Apache-2.0 §6, or a separate `TRADEMARK.md` |
| Relicensing to a stricter license later | Depends on consent of *all* copyright holders | CLA (copyright assignment/license) or DCO at contribution time |

The last row is the nastiest tradeoff: `LICENSE` names a single holder (`Copyright (c) 2026 Ben Thomasson`), so **relicensing is painless today** — the holder can change it unilaterally. Every merged contribution made **without** a CLA/DCO adds a co-holder whose consent would be needed to add patent/trademark terms later. In other words, **the cost of adding patent/trademark protection grows over time**, exactly because no contributor agreement exists now.

## What the observations don't tell you

- Whether an external `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, or `TRADEMARK.md` exists (no such file appears in the searches, but the observation set is a sample, not a full tree listing).
- Whether the copyright holder has any employer/IP-assignment constraints that would affect relicensing.
- Whether any dependency licenses (e.g., `psycopg`, `sentence-transformers`, `langchain-*` in `pyproject.toml` lines 10–22) impose patent clauses that flow through — only the project's *own* license is in view here.

## Topics to Explore

- [file] `LICENSE` — Confirm the exact wording and line numbers of the grant and warranty clauses; verify there is no patent or trademark sentence.
- [file] `pyproject.toml` — See how `license = "MIT"` is declared for packaging and whether the modern SPDX string form is used correctly.
- [general] `relicensing-path-mit-to-apache-2` — What consent, notices, and file renames (LICENSE, pyproject, CHANGELOG) a move to Apache-2.0 would require.
- [general] `contributor-agreement-or-dco` — Evaluate adding a DCO (`Signed-off-by`) or CLA *before* accepting external PRs, to preserve future licensing flexibility.
- [file] `reasons/export_card.py` — Understand why the export card ships a `license: mit` field, so it isn't confused with the project license.

## Beliefs

- `license-file-is-mit` — `LICENSE` contains only the standard MIT permission grant plus an "AS IS" warranty disclaimer, with no express patent or trademark clause.
- `pyproject-is-only-license-metadata` — The only machine-readable license declaration is `license = "MIT"` at `pyproject.toml:9`.
- `no-patent-or-trademark-terms-anywhere` — A repo-wide search for `patent|trademark` returns zero matches.
- `no-cla-or-dco-enforcement` — No contributor license agreement or DCO exists; the three `CLA` hits are substring matches inside `CLAUDE.md` references.
- `export-card-license-is-content-metadata` — The `--license` default `"mit"` (`reasons/cli.py:3814`, `reasons/cli.py:3850`) and `license="mit"` defaults (`reasons/api.py:2416`, `reasons/api.py:2684`, `reasons/export_card.py:33`) label exported cards and do not license the source.
- `single-copyright-holder-enables-unilateral-relicensing` — `LICENSE` names one holder, "Ben Thomasson," so relicensing is currently easy but becomes harder with each contribution lacking a CLA/DCO.
