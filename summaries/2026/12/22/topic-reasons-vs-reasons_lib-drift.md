---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Why two nearly-identical packages exist, how they diverge (`check_quotes.py`, `merkle.py`), and what breaks if only one is updated.

# `reasons` vs `reasons_lib`: one real library, one compatibility veneer

## The short version

`reasons_lib` is not a copy of `reasons` — it's a **compatibility shim package** left behind by a rename. Every file in it is two or three lines: a docstring pointing at the canonical module, plus a star-import (e.g. `reasons_lib/check_stale.py:2` is nothing but `from reasons.check_stale import *  # noqa: F401,F403`, re-exporting the 765-line `reasons/check_stale.py`). The "nearly identical" impression comes from directory listings: same module *names*, radically different files. The two packages diverge in exactly two structural ways — **which modules have shims at all** (`check_quotes.py` has none) and **which names survive the star-import** (private helpers like merkle's `_fresh_merkle_hash` never do). Because shims are live re-exports, updating `reasons/` alone is safe by construction; updating `reasons_lib/` alone is either a no-op or a silent fork that nothing in this repo can detect.

## Why two packages exist

CLAUDE.md's opening explains the trigger: the project was previously called **"rms"**, and a tool-name ablation showed "rms" cost LLMs 5 points of accuracy (root-mean-square drowns out reason-maintenance-system). Renaming a *tool* is cheap; renaming an *importable library* is not — every external `import <old-name>` would break. The compromise, stated in CLAUDE.md's structure comment ("backwards-compat shim — re-exports from reasons/") and in each shim's docstring ("use `from reasons.check_stale` instead"):

- The canonical package becomes `reasons/`.
- `reasons_lib/` keeps shipping as pure re-export shims, so pre-rename import paths keep working.
- `pyproject.toml:31` ships both: `packages = ["reasons", "reasons_lib"]` in the single `ftl-reasons` distribution.
- `reasons_lib/__init__.py:2` does `from reasons import *`, so the dataclasses (`Node`, `Justification`, `Nogood`) flow through too.

Note that CLAUDE.md documents the *tool* rename (`rms` → `reasons`); it never explicitly says the library was importable as `reasons_lib` before. The shim docstrings ("use `from reasons.X` instead") imply old code did `from reasons_lib.X import ...`, but only git history would confirm the exact lineage.

**The decisive fact: nothing inside this repo uses the shim.** The grep for `reasons_lib` across the code returns **zero matches** — no module imports it, and both console scripts (`pyproject.toml:27–28`: `reasons = "reasons.cli:main"`, `reasons-mcp = "reasons.mcp_server:main"`) resolve into `reasons/`. The 211-test suite exercises `reasons.*`. `reasons_lib` executes *only* for external consumers.

## How they diverge

### 1. Module inventory — the `check_quotes.py` case

The shim set is a **frozen snapshot** of the module list, and `check_quotes.py` proves it postdates the freeze:

- `reasons/check_quotes.py` exists — 417 lines of literal quotation verification.
- `reasons_lib/check_quotes.py` **does not exist**. The grep results list `reasons_lib/` files alphabetically — `api, ask, build_wiki, check_stale, cli, cluster, compact, contradictions, derive, export_card, export_markdown, hf, import_agent, …` — and `check_quotes` would sort between `build_wiki` and `check_stale`. It's missing, and since every shim contains the literal text `from reasons`, an existing shim would have matched.
- Corroborating drift: CLAUDE.md's structure block lists `merkle.py` but not `check_quotes.py`; the command list has `check-integrity`/`backfill-hashes` (merkle) but no quote-checking command; the test list has `test_merkle.py` but no `test_check_quotes.py`. `check_quotes.py` is the newest module — added after both the shim freeze and the last CLAUDE.md update, and it's absent from all three lists.

(Conversely, the shim set covers modules CLAUDE.md doesn't even document — `ask.py`, `build_wiki.py`, `cluster.py`, `contradictions.py`, `derive.py`, `export_card.py`, `hf.py`, `import_agent.py` — so `reasons/` is larger than CLAUDE.md admits, and the shims were cut against that larger surface.)

### 2. Name filtering — the `merkle.py` case

Whether `reasons_lib/merkle.py` exists **cannot be determined from these observations**: the grep found 299 matches but displayed only the first 30, truncating at `reasons_lib/import_agent.py` — alphabetically *before* `merkle`. This is the main gap; a directory listing settles it.

Two things hold regardless:

1. **Star-import drops underscore names.** `reasons/merkle.py` defines seven public functions (`compute_text_hash` at line 12, `compute_merkle_hash`, `compute_content_hash`, `verify_node`, `verify_justification`, `verify_all`, `backfill_hashes`) plus two private ones (`_fresh_merkle_hash` at line 17, `_fresh_content_hash` at line 41). None of the observed modules defines `__all__`, so a shim re-exports only non-underscore names — the private recursion helpers are reachable solely as `reasons.merkle._fresh_merkle_hash`. Same filter hides `check_stale`'s `_text_lines`, `_hash_slice`, `_range_hash`, `_pinned_result`.
2. **Star-import also leaks the module's own imports** (`hashlib`, `re`, `subprocess`, `date`, `Path`, `Network`), so `from reasons_lib.check_stale import Path` "works" — an accident of the mechanism, not a contract.

### 3. The dependency is strictly one-way

`reasons_lib → reasons`, never the reverse. Even intra-package wiring bypasses the shim: `reasons/check_quotes.py:41` does `from .check_stale import resolve_source_path` — a relative import inside the canonical package.

## What breaks if only one is updated

### Case A — you update `reasons/` only: safe by construction, four sharp edges

Because every shim star-imports at import time, a fix in `reasons/check_stale.py` automatically governs `reasons_lib.check_stale` on the next import. The packages *cannot* drift while the shim's one import line is intact. The edges:

1. **Renaming/removing a public name** breaks external consumers: `from reasons_lib.check_stale import old_name` raises `ImportError` at *their* import time. The shim has no deprecation layer — its surface is exactly what `reasons.check_stale` publicly defines right now.
2. **Shared-helper signature changes** break intra-package callers: `check_quotes()` calls `resolve_source_path(path_part, repos, db_dir, agent=agent)` — twice — in its source-resolution loop. Change that signature in `check_stale.py` and `check_quotes.py` breaks (nothing to do with shims; pure internal coupling).
3. **A merkle algorithm change is a data-compatibility break.** `verify_node` compares `node.text_hash` against `compute_text_hash(node.text)`; `verify_justification` compares `j.content_hash` against a recomputation through `_fresh_content_hash` (`sha256(text_hash + "|" + "|".join(sorted(ant_hashes)))`). Those hashes are *persisted*. Change the composition and every previously stored hash mismatches: `reasons check-integrity` (`verify_all`) reports `text_mutation`/`chain_mutation` findings for data nobody touched. And there's no built-in repair — `backfill_hashes` only fills *missing* hashes; unlike `check_stale.hash_sources(force=True)`, it has no force mode.
4. **A new module added to `reasons/` alone** leaves the gap open. This is the `check_quotes.py` precedent: setuptools happily ships both declared packages, nothing validates shim completeness, and external `reasons_lib` users hit `ModuleNotFoundError` — invisible to this repo's CI because nothing here imports `reasons_lib`.

### Case B — you update `reasons_lib/` only: a no-op or a silent fork

There is nothing in `reasons_lib/` to update — three-line files, zero logic. So "updating only the shim" means one of:

- Editing a docstring: no behavioral change, ever.
- Adding logic alongside the star-import: a **fork**. The CLI, MCP server, API, and all 211 tests execute `reasons.*`, so your change runs for nobody internally, no test fails, and external `reasons_lib` users now diverge from every internal consumer. With zero internal references to `reasons_lib`, no test, lint, or import graph can catch it.
- Replacing the star-import with copied code: the classic mistake that turns the veneer into true duplication, at which point the packages drift for real. (Tellingly, a *copied* `check_quotes.py` in `reasons_lib/` would resolve its relative `from .check_stale import ...` against the shim — working only by accident.)

| Action | Internal (`reasons.*`) | External (`reasons_lib.*`) | Detected by CI? |
|---|---|---|---|
| Fix `reasons/check_stale.py` | ✅ fixed | ✅ fixed automatically | Yes |
| Rename public fn in `reasons/check_stale.py` | ✅ (tests catch) | ❌ ImportError | No — external only |
| Add logic to `reasons_lib/check_stale.py` | ❌ unfixed | ⚠️ divergent behavior | No |
| Add `reasons/check_quotes.py`, no shim | ✅ works | ❌ ModuleNotFoundError | No |
| Change merkle hash scheme | ✅ but stored hashes all fail `verify_all` | same | Only via integrity checks |

## What the observations can't tell us

- Whether `reasons_lib/merkle.py` (or shims for `network`, `storage`, `mcp_server`, `pg`, …) exists — the grep truncated at 30 of 299 matches.
- The exact pre-rename import name — CLAUDE.md documents the tool rename (`rms` → `reasons`), not the library package history.
- Whether `check_quotes.py` is wired into `cli.py`/`api.py`/`mcp_server.py` — no command for it appears in CLAUDE.md, so its entry point is unknown.
- Whether any unobserved module defines `__all__`, which would change what the shims re-export.

## Topics to Explore

- [file] `reasons_lib/merkle.py` — The single biggest open question: does this shim exist, and is it the standard two-line re-export? The grep listing truncated after `import_agent.py`, so merkle's status is unverified.
- [general] `shim-inventory` — Enumerate all of `reasons_lib/` and diff the module list against `reasons/` to find every module that, like `check_quotes.py`, silently lacks a shim — and whether a test could enforce completeness.
- [function] `reasons/check_stale.py:resolve_source_path` — The shared path-resolution contract (source, repos, db_dir, agent) that `check_quotes.py:41` depends on; its signature is the coupling point most likely to cause internal breakage.
- [file] `tests/test_merkle.py` — Confirm which package the 211-test suite imports; if tests target `reasons.*` exclusively (as the zero-match `reasons_lib` grep implies), the entire shim layer is untested.
- [general] `rms-rename-history` — Git archaeology around the rename commit to establish the original importable package name and the exact module list when the shims were cut.

## Beliefs

- `reasons-lib-is-pure-reexport-shim` — Every `reasons_lib` module is at most three lines: a docstring plus `from reasons.<module> import *`; no shim contains any logic of its own.
- `reasons-lib-has-no-internal-callers` — No Python file in the repo imports `reasons_lib` (grep: zero matches), and both `pyproject.toml` console scripts resolve into `reasons/`, so the shims execute only for external consumers.
- `canonical-edits-propagate-to-shims` — Because each shim star-imports at import time, a change to `reasons/check_stale.py` automatically governs `reasons_lib.check_stale`; drift is possible only through missing shims, name filtering, or edits to the shim files themselves.
- `check-quotes-lacks-shim` — `reasons_lib.check_quotes` does not exist — it is absent from the alphabetically ordered grep listing where it would fall between `build_wiki` and `check_stale` — and `check_quotes.py` is also missing from CLAUDE.md's structure, command, and test lists.
- `merkle-scheme-change-falsifies-integrity` — Changing `compute_text_hash` or the antecedent-hash composition in `_fresh_content_hash` makes `verify_all` report `text_mutation`/`chain_mutation` for every previously hashed node, with no repair path since `backfill_hashes` only fills missing hashes.
