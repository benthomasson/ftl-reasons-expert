---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Trace the 0.3.0 `rms`→`reasons` rename (library, CLI, PyPI name, compat shim) as the template for scoping any new terminology ticket

# Tracing the 0.3.0 `rms`→`reasons` Rename as a Terminology-Ticket Template

The 0.3.0 rename is a clean, self-contained precedent for how a terminology change should be scoped. It touched **four surfaces**, added a **deliberate backwards-compat layer**, recorded **why** the change was made, and left a **verifiable absence** of the old name. That combination is what makes it a useful template.

## 1. The Four Surfaces

A rename is not one file — it's four named things that each behave differently:

| Surface | Current value | Where it lives |
|---|---|---|
| PyPI distribution name | `ftl-reasons` | `pyproject.toml:6` (`name = "ftl-reasons"`) |
| Importable package | `reasons` (plus the `reasons_lib` shim) | `pyproject.toml:30` (`packages = ["reasons", "reasons_lib"]`) |
| Console scripts | `reasons`, `reasons-mcp` | `pyproject.toml:26-27` (`[project.scripts]`) |
| Domain vocabulary | "Reason Maintenance System" (TMS) | `reasons/__init__.py:1` docstring |

Public types live in the new package: `Justification` (`reasons/__init__.py:6-7`), `Node` (`reasons/__init__.py:26-27`), `Nogood` (`reasons/__init__.py:52-53`).

The template lesson: **enumerate every surface before scoping**. A "rename the library" ticket that forgets `pyproject.toml:26` leaves the CLI still calling itself `rms`.

## 2. The Compat Shim Is Import-Only

Only two shim files exist, and both are **pure re-exports**:

- `reasons_lib/__init__.py:3` — `from reasons import *`
- `reasons_lib/cli.py:3` — `from reasons.cli import *`

Both are declared as first-class packages in `pyproject.toml:30`, so the shim *ships in the same wheel* rather than relying on a `.pth` hack. `import reasons_lib` and `from reasons_lib.cli import main` keep working.

Crucially, the **CLI entry point was not preserved**. There is no `rms = "..."` alias in `[project.scripts]` (`pyproject.toml:26-27` only lists `reasons` and `reasons-mcp`), and `grep -w rms` across the repo returns **0 matches**. So the compat contract was:

- **Library imports**: backwards-compatible via shim.
- **CLI invocations**: breaking change — users had to type `reasons` instead of `rms`.

A new terminology ticket must make this same choice explicitly: *"which surfaces get a shim, which are hard-switched?"* The 0.3.0 example answers it: shim the importable API, break the command name.

## 3. Verification Is Executable

Two tests pin the new name in place:

- `tests/test_cli.py:10` — `from reasons.cli import main` (import path)
- `tests/test_cli.py:20` — `argv = ["reasons"]` (script name in every CLI test harness)

Because the harness is hardcoded, any regression to `rms` in the CLI entry point fails the suite immediately. Combined with the zero-match grep, the rename has both a **static check** (grep) and a **dynamic check** (test harness).

## 4. Rationale and Sequencing

The `[0.3.0]` entry in `CHANGELOG.md` (around lines 105–109) is the whole record:

> - Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study
> - Published to PyPI as `ftl-reasons`

Two scoping signals here:

1. **Objective justification.** The rename was motivated by a measured 5-point accuracy gain in an ablation — not "cleaner naming." A new terminology ticket should carry a testable rationale, or at least a written one in the changelog.
2. **Sequencing matters.** `[0.2.0]` (same day, 2026-03-23) *added* PyPI packaging; `[0.3.0]` immediately renamed it. `0.1.0` is also dated 2026-03-23 — the entire project was still pre-`1.0`, so a minor version bump legally absorbed the break. Post-`1.0`, the same ticket would need aliasing for the CLI too.

## 5. What the Observations Don't Show

If you want to scope a *new* ticket from this template, note the gaps:

- **No diff of the rename commit** — we see the destination, not the intermediate state.
- **No test asserting the shim works** — `import reasons_lib` is not visibly exercised in the returned slice of `tests/test_cli.py`.
- **No confirmation of env-var renames** — README documents `REASONS_EMBED_URL` (see "Semantic search"), but we don't know if the old prefix was `RMS_EMBED_URL` or never existed.
- **No migration note for CLI users in README** — migration guidance lives only in `CHANGELOG.md`; README shows only the post-rename world.

## 6. Template Checklist for a New Terminology Ticket

Reuse the 0.3.0 shape:

1. **List surfaces**: PyPI name (`pyproject.toml:6`), packages (`pyproject.toml:30`), console scripts (`pyproject.toml:26-27`), env vars, error strings, docs.
2. **Decide shim vs. break** per surface (imports: shim; commands: break — per `reasons_lib/` convention).
3. **Ship the shim as a real package** (add it to `[tool.setuptools] packages`).
4. **Add a CHANGELOG entry** with an objective rationale (like the 5pp ablation).
5. **Pin the new name in tests** — a hardcoded `argv = ["reasons"]`-style assertion in the harness.
6. **Grep for the old token** as an acceptance check (`grep -w <oldname>` must be zero).
7. **Pick the version boundary** — early (pre-`1.0`) minor bump, as 0.3.0 did on 2026-03-23.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirm the star-import shim actually resolves submodules (star-imports of packages don't always follow `__all__`).
- [function] `reasons/cli.py:main` — Inspect help text and error messages for any leftover `rms` vocabulary that grep with word boundaries would miss (e.g. `rms_`).
- [file] `tests/test_cli.py` — See whether any test imports `reasons_lib` to protect the shim, or whether it's only covered transitively.
- [general] `terminology-migration-checklist` — Distill the CHANGELOG `[0.3.0]` entries into a repeatable pre-merge checklist for future rename tickets.
- [general] `environment-variable-prefix` — README documents `REASONS_EMBED_URL`; check whether an `RMS_*` prefix ever existed and if it survived.

## Beliefs

- `reasons-lib-is-compat-shim` — `reasons_lib/__init__.py:3` and `reasons_lib/cli.py:3` are pure re-export shims (`from reasons import *`, `from reasons.cli import *`) shipped as a real package via `pyproject.toml:30`.
- `cli-entry-points-are-reasons-only` — `pyproject.toml:26-27` declares only `reasons` and `reasons-mcp` scripts; no `rms` alias is preserved, and `grep -w rms` returns 0 matches.
- `rename-preceded-pypi-publication` — `[0.2.0]` added PyPI packaging and `[0.3.0]` published as `ftl-reasons`, both dated 2026-03-23, so the distribution was first published under its final name.
- `test-harness-enforces-reasons-command` — `tests/test_cli.py:20` hardcodes `argv = ["reasons"]`, so every CLI test fails if the console-script name regresses to `rms`.
- `compat-shim-covers-imports-not-commands` — The 0.3.0 shim preserves `import reasons_lib` / `from reasons_lib.cli import ...` but not `rms <command>`; library imports were backwards-compatible, CLI invocations were not.
- `domain-vocabulary-preserved-in-docstring` — `reasons/__init__.py:1` retains "Reason Maintenance System" as the domain description while the package and CLI use the product name `reasons`, i.e. the rename changed surface names without erasing the underlying TMS vocabulary.
