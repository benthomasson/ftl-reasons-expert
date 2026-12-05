---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Standard pattern: warn → wait one minor → remove → document removal in CHANGELOG.

# Standard Pattern: Warn → Wait One Minor → Remove → Document

You're asking about a conventional library-lifecycle pattern: before deleting a public surface (flag, command alias, module shim), first ship a release that warns, keep it working across at least one minor bump, then delete it, and record both steps in the CHANGELOG.

The short answer for **this repo** is: the pattern is **partially implemented and largely undocumented**. Each phase can be located or shown to be absent from the observations.

## 1. Warn — present, but only passively

Only three code hits match the deprecation pattern, and none of them is a runtime warning:

| Location | What it is |
|---|---|
| `reasons/cli.py:3211` | `help="(deprecated alias for --domain-id)"` — an argparse help string |
| `reasons/cli.py:4027` | `p = sub.add_parser("research", help="Alias for 'repair' (deprecated)")` — an argparse help string on a subcommand |
| `reasons/api.py:4351` | `'outdated', 'deprecated', 'fragile', ...` — a keyword list, not a deprecation notice |

So both real deprecations (`--domain-id` alias, `research` → `repair` alias) are **advertised only in `--help` output**. There is **no** `warnings.warn(...)` or `raise DeprecationWarning` anywhere in the matched files. A user who never runs `--help` gets no signal, and programmatic callers get no signal at all. The standard pattern's first step is therefore done identically to a comment — it isn't enforced.

## 2. Wait one minor — no evidence at all

`find_one_minor_reference` searched for `one minor|next minor|minor version|deprecat` across the codebase and returned **0 matches**. Neither governance document states a cadence:

- `CONTRIBUTING.md` (45 lines total) — covers setup, `pytest`, PR mechanics, bug reporting, and CoC. No section on API stability or removal timing.
- `CLAUDE.md` (99 lines) — has a "Design Decisions" section (SQLite over markdown, no STALE status, retracted nodes retained, BFS propagation, entrenchment scoring, the `rms` → `reasons` rename motivation) but nothing about a deprecation window.

Current version is `0.18.0` (`CHANGELOG.md:7`). Because MAJOR is `0`, semver permits breaking changes on *any* minor bump — so "wait one minor" is a self-imposed policy that must be written down, and nothing writes it down today. There is no recorded target release (e.g., "removal no earlier than 0.19.0") next to either alias in `cli.py`.

## 3. Remove — not scheduled

There is no deprecation with a stated removal version. Two things in the current tree are live drop-candidates but have no removal contract:

- The `research` alias for `repair` (`reasons/cli.py:4027`).
- The `reasons_lib/` package — described in `CLAUDE.md` under "Project Structure" as a **"backwards-compat shim — re-exports from `reasons/`"**, i.e., a residual from the `0.3.0` `rms` → `reasons` rename. It survives 15 minor releases later with no published sunset.

The `0.3.0` rename itself was a **hard cut**, not a staged deprecation: `CHANGELOG.md` records it under `### Changed` only, with no prior `### Deprecated` entry and no compat shim release. So the repository has no historical example of the full four-step cycle being executed.

## 4. Document removal in CHANGELOG — format supports it; content doesn't

`CHANGELOG.md:5` states the file follows [Keep a Changelog 1.1.0], which defines `### Deprecated` and `### Removed` headings. Scanning the file (140 lines, entries `0.1.0` through `0.18.0`), the only headings in use are:

- `### Added`
- `### Changed`
- `### Fixed`

No release in the log contains a `### Deprecated` or `### Removed` section. So both the "warn" event and the "remove" event have no place they are being recorded, even though a slot exists.

## What full compliance would look like here

For the `research` alias:

1. **0.18.0** — keep the subparser at `reasons/cli.py:4027` but add `warnings.warn("'research' is deprecated; use 'repair'", DeprecationWarning, stacklevel=2)` in its handler, and add `### Deprecated` → `research` → `repair` to `CHANGELOG.md`.
2. **0.19.0** — still present, still warns; nothing changes.
3. **0.20.0 (or later)** — remove the subparser entirely; add `### Removed` → `research` to `CHANGELOG.md`.
4. Update `CLAUDE.md`'s "Commands" block to strike the alias, and note the cadence in `CONTRIBUTING.md`.

The identical recipe applies to `--domain-id` (`cli.py:3211`) and to `reasons_lib/`. None of steps 1–3 are visible in the current observations.

## What's missing from the observations

To assert more strongly than the above, we would need:

- The **body** of the argument parser and each command handler in `reasons/cli.py` (only the two help strings were sampled) — to confirm no `warnings.warn` fires at dispatch time.
- `reasons_lib/__init__.py` — to see whether the shim warns or is a silent re-export.
- Git history / release tags between `0.14.0` and `0.18.0`, to check whether any prior deprecation actually observed the one-minor gap or was dropped early.
- The `pyproject.toml` version and any `[tool.semver]`/stability declaration.

## Topics to Explore

- [file] `reasons/cli.py` — Holds both surviving deprecations (`--domain-id` alias at line 3211, `research` alias at line 4027); the handler bodies show whether any runtime warning exists or whether `help=` text is the only notice.
- [file] `reasons_lib/__init__.py` — The backwards-compat shim named in `CLAUDE.md`; check whether it emits a `DeprecationWarning` or is a silent re-export, since it is the longest-lived deprecation candidate.
- [file] `CHANGELOG.md` — Keep a Changelog is declared at line 5 but only Added/Changed/Fixed headings appear across 0.1.0–0.18.0; adding `Deprecated`/`Removed` entries is the missing documentation half of the pattern.
- [diff] `v0.14.0..v0.18.0` — Compare recent releases to see whether any removed surface ever had a preceding warning release, which would show whether the one-minor rule has been honored in practice.
- [general] `semver-0-x-removal-cadence` — Since the project is at `0.18.0`, minor bumps are legally breaking under semver; the "wait one minor" rule must be written into `CONTRIBUTING.md` rather than inferred from version numbers.

## Beliefs

- `deprecations-emit-help-text-only` — The only deprecation notices in the codebase are argparse `help=` strings at `reasons/cli.py:3211` and `reasons/cli.py:4027`; no `warnings.warn` or `DeprecationWarning` call appears in the matched files.
- `contributing-md-lacks-deprecation-policy` — `CONTRIBUTING.md` (45 lines) contains no guidance on deprecation, warning, or version-removal cadence.
- `changelog-lacks-deprecated-and-removed-sections` — `CHANGELOG.md` declares Keep a Changelog format at line 5 but uses only `Added`/`Changed`/`Fixed` headings across versions 0.1.0–0.18.0.
- `reasons-lib-is-unscheduled-legacy-shim` — `reasons_lib/` survives as a "backwards-compat shim — re-exports from `reasons/`" per `CLAUDE.md`, with no announced removal version despite the `0.3.0` rename.
- `minor-bumps-carry-breaking-changes-at-0-x` — Current version is `0.18.0` (`CHANGELOG.md:7`), so any "wait one minor" rule is a project convention not enforced by semver major-version protection.
