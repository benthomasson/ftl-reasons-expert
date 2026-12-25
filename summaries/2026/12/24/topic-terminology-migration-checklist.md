---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Distill the CHANGELOG `[0.3.0]` entries into a repeatable pre-merge checklist for future rename tickets.

# Distilling `[0.3.0]` into a Rename Ticket Checklist

## What the changelog entry actually says

`CHANGELOG.md` lines 106–110:

> ### Changed
> - Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study
> - Published to PyPI as `ftl-reasons`

Two bullets, but they imply a lot once you unpack them against the current tree:

1. **A rename is N renames.** "CLI, library, package" means at least three distinct surfaces changed identity simultaneously.
2. **The decision was empirical, not aesthetic.** The 5pp figure comes from a tool-name ablation — the name is treated as an LLM-facing API surface. CLAUDE.md records the rationale twice: in "What This Is" ("rms" confuses LLMs because root mean square is far more common) and in Design Decisions.
3. **Distribution name ≠ import name ≠ CLI name.** PyPI got `ftl-reasons`, the import is `import reasons`, and the binary is `reasons`. Three namespaces, deliberately decoupled.

## What the rename left behind (evidence from the current tree)

The codebase at 0.59.0 is the *completed state* of that ticket, so every surviving artifact is checklist evidence:

- `pyproject.toml:6` — `name = "ftl-reasons"` (distribution)
- `pyproject.toml:27–28` — `[project.scripts]`: `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"` (CLI binaries; note there are already two)
- `pyproject.toml:31` — `packages = ["reasons", "reasons_lib"]` (what actually ships in the wheel)
- `reasons_lib/__init__.py:2` — `from reasons import *  # noqa: F401,F403` (backwards-compat shim)
- 72 `from reasons import` sites (`reasons/mcp_server.py:23` plus the test suite)
- `CLAUDE.md:24` and `:35` — the structure tree documents both the new package and the shim
- `.claude/skills/reasons/SKILL.md` — the agent-facing skill is named after the new tool name

One anachronism to keep in mind: at 0.3.0 there was **no CI** (added 0.13.0) and **no CLI test suite** (added 0.18.0, with the `--version` flag). The checklist below retrofits today's guardrails onto the 0.3.0 process — that's the point of distilling it.

## The repeatable pre-merge checklist

### Phase 0 — Justify (ticket can't start without this)
- [ ] Run a name ablation against the real consumer (here: LLM tool-use accuracy) and record the delta. 0.3.0 cites "5pp" — a rename without a number is a preference, not a decision.
- [ ] Collision-check every namespace the name will occupy: PyPI (hence the `ftl-` prefix), Python import namespace, shell `$PATH`, and the semantic ambiguity that motivated the change (`rms` → root mean square).

### Phase 1 — Inventory every naming surface
- [ ] Importable package (`import reasons`, dir `reasons/`)
- [ ] CLI script name(s) (`pyproject.toml:27–28` — count *all* entry points)
- [ ] Distribution name (`pyproject.toml:6`) — decide prefix policy; it need not equal the import name
- [ ] Wheel contents (`pyproject.toml:31`) — anything not in `packages` doesn't ship
- [ ] Agent-facing docs (`.claude/skills/reasons/SKILL.md`) — if the rename exists *for* LLMs, this is the primary rename target, not an afterthought

### Phase 2 — Mechanical rename + compatibility
- [ ] Rename the package directory; fix every import (current baseline: 72 sites).
- [ ] Ship a re-export shim for old consumers (`reasons_lib/__init__.py:2`) and register it in `packages` — an unregistered shim is invisible to installs.
- [ ] Keep the shim externally-only: the code grep for `reasons_lib` returns **zero** matches in `.py` files (only pyproject and docs mention it), so it can be deleted later without touching the repo.
- [ ] Keep the entry-point symbol stable: the *script name* changes, but `reasons.cli:main` must exist at the path `[project.scripts]` declares.

### Phase 3 — Documentation
- [ ] CHANGELOG entry under `### Changed` (never Added/Fixed): **all surfaces renamed with explicit old→new mapping per surface**, the measured rationale, and the PyPI name.
- [ ] CLAUDE.md in four places: "What This Is" note, structure tree (shim gets its own line), the `uv run reasons ...` command block, and a Design Decisions bullet.
- [ ] Rename the skill directory to match the new tool name.
- [ ] Don't rewrite historical changelog entries — see the ambiguity below.

### Phase 4 — Version + publish
- [ ] Minor version bump (pre-1.0 semver: minor carries breaking changes), keeping pyproject and CHANGELOG versions in lockstep. They have since drifted — `pyproject.toml:7` says 0.59.0 while the changelog tops out at `[0.18.0]` — which is exactly the failure mode this item prevents.
- [ ] Verify install semantics: `pip install ftl-reasons` must provide both `import reasons` and `import reasons_lib`.

### Phase 5 — Pre-merge gates
- [ ] `grep -ri "<old-name>" --include="*.py"` → zero hits. Old name permitted *only* in rationale prose (CHANGELOG, CLAUDE.md note).
- [ ] `uv run --extra test pytest tests/ -v` — full suite green (211 tests per CLAUDE.md).
- [ ] CI green on the PR (`.github/workflows/tests.yml`).
- [ ] CLI smoke: `uv run reasons --version`, `uv run reasons status` on a scratch DB.
- [ ] Fresh venv install test: new name, shim, and binary all resolve.

## What the observations can't confirm

- **We never grepped for `rms`.** The observations include greps for `reasons_lib` and `from reasons import` but not the old name, so zero-straggler status is unverifiable — which is precisely why the Phase 5 grep must be a gate rather than an assumption.
- **The old→new mapping is ambiguous.** The 0.3.0 bullet says `rms` → `reasons` for "CLI, library, package," but the surviving shim is `reasons_lib` (which preserves no `rms` imports at all), and the `[0.1.0]` entry (`CHANGELOG.md:136`) already refers to `reasons_lib.api` — *before* the rename. Most consistent reading: the CLI was `rms`, the library was `reasons_lib`, and 0.3.0 unified both to `reasons`. But the entry doesn't say that precisely, and only git history can settle it. This ambiguity is the strongest evidence for the "record per-surface mapping" and "don't rewrite old entries" checklist items.
- **Unobserved files:** README.md, the contents of `tests.yml`, `SKILL.md`, and `reasons_lib/` beyond line 2. Checklist items referencing them are inferred from names and metadata only.

## Topics to Explore

- [file] `.claude/skills/reasons/SKILL.md` — The rename's entire rationale is LLM comprehension; this file is where the tool name meets the LLM, so check it uses `reasons` consistently and encodes the naming decision.
- [file] `reasons_lib/__init__.py` — Full shim contents; determine what it re-exports, whether it predates the 0.3.0 rename (given the `CHANGELOG.md:136` reference), and what its deprecation path looks like.
- [function] `reasons/cli.py:main` — The symbol `[project.scripts]` binds the `reasons` binary to; renames must keep this module path intact while everything around it changes names.
- [file] `.github/workflows/tests.yml` — The PR gate that now enforces the verification phase; added in 0.13.0, it guards exactly the kind of ticket that predates it.
- [general] `rename-git-history` — Use `git log --follow` on `reasons/__init__.py` and `reasons_lib/__init__.py` to resolve the three-name (`rms`/`reasons_lib`/`reasons`) sequencing the changelog leaves ambiguous.

## Beliefs

- `distribution-name-differs-from-import-name` — `pip install ftl-reasons` provides `import reasons`; the PyPI distribution name (`pyproject.toml:6`) and the importable package name are deliberately decoupled.
- `reasons-lib-reexports-reasons` — `reasons_lib/__init__.py:2` executes `from reasons import *`, making `import reasons_lib` a drop-in alias maintained for backwards compatibility (documented at CLAUDE.md:24 and :35).
- `shim-has-no-internal-imports` — No `.py` file in the repo contains the string `reasons_lib`; the shim is referenced only by `pyproject.toml:31` and docs, so removing it would affect external consumers only.
- `rename-justified-by-llm-ablation` — The `reasons` name was chosen over `rms` because a tool-name ablation measured a 5pp LLM accuracy improvement, a rationale recorded in both CHANGELOG `[0.3.0]` and CLAUDE.md.
- `changelog-lags-pyproject-version` — CHANGELOG.md's newest entry is `[0.18.0]` (2026-04-25) while `pyproject.toml:7` declares 0.59.0, so roughly 41 releases are undocumented in the changelog.
