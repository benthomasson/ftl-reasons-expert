---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Explore how PEP 621 `[project.scripts]` is normalized into wheel `[console_scripts]` metadata by setuptools.

# How `[project.scripts]` Becomes Wheel `[console_scripts]` in This Project

## The headline finding

Grep this repo for `console_scripts` or `entry_points` and you get **zero matches** (see `find_console_scripts_refs` and `find_entry_points_refs`, both `total_count: 0`). That's not missing evidence — it *is* the answer. This project is a purely declarative consumer of the mechanism: it writes two TOML lines, and the pinned build backend (`setuptools>=68.0`, `pyproject.toml` line 2; backend `setuptools.build_meta`, line 3) performs 100% of the normalization. There is no `setup.py`, no custom build hook, and no entry-point handling code anywhere in-tree.

> ⚠️ One search-tool caveat: `find_project_scripts_mentions` also returned 0 matches even though `pyproject.toml` line 26 literally contains `[project.scripts]` — while `find_setuptools_refs` *did* match `pyproject.toml`. The search tools evidently had inconsistent scopes or escaping, so treat "0 matches" results with mild suspicion and prefer direct file reads, as `read_pyproject_toml` did.

## What the project declares

`pyproject.toml` lines 26–28:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

PEP 621 semantics: key = command name that lands on `PATH`; value = a `module:object.attr` import target. Note the deliberately restricted grammar — PEP 621 forbids the legacy extras/markers syntax (`mod:func [extra]`) in `[project.scripts]`, which is one of the "normalizations" setuptools enforces at validation time.

These targets are only viable because `[tool.setuptools] packages = ["reasons", "reasons_lib"]` (lines 30–31) ships the `reasons` package into the wheel — `reasons.cli` and `reasons.mcp_server` must be importable at runtime.

## The normalization pipeline (all inside setuptools, not this repo)

Since the observations contain no setuptools source, this section is standard setuptools ≥61 internals knowledge — verify it in your build environment's site-packages (see Topics below):

1. **Parse & validate** — `setuptools/config/pyprojecttoml.py:read_configuration` loads the TOML and validates it against the PEP 621 schema; every `project.scripts` value must match `module[:object[.attr]]`.
2. **Group rename** — the same module maps the table to the legacy entry-point group: `scripts` → `console_scripts`, `gui-scripts` → `gui_scripts`, `project.entry-points.<group>` → `<group>` (and rejects `<group>` values of `console_scripts`/`gui_scripts`). This literal rename is the core of the answer: **`[project.scripts]` is a PEP 621 alias for the `console_scripts` entry-point group**.
3. **Expansion into setup-keyword form** — `expand_configuration` re-serializes it as `entry_points={"console_scripts": ["reasons = reasons.cli:main", "reasons-mcp = reasons.mcp_server:main"]}` and feeds it to `setuptools.dist.Distribution`, which parses each `name = target` pair into `dist.entry_points`.
4. **Metadata emission** — during `build_wheel`, `egg_info`/`bdist_wheel` writes `ftl_reasons-0.59.0.dist-info/entry_points.txt` (distribution name normalized `ftl-reasons` → `ftl_reasons`):

   ```ini
   [console_scripts]
   reasons = reasons.cli:main
   reasons-mcp = reasons.mcp_server:main
   ```

5. **Install time (pip's half)** — pip scans `entry_points.txt` for the `[console_scripts]` group and generates `bin/reasons` / `Scripts\reasons.exe` wrappers that effectively do `from reasons.cli import main; sys.exit(main())`. So the function deep inside the 4,468-line `reasons/cli.py` — whose visible first 100 lines are thin `cmd_*` handlers (`cmd_init`, `cmd_add`, `cmd_add_justification`, …) around `reasons.api` — is what actually lands on your `PATH`.

Two consequences worth internalizing:

- **Build-time vs runtime validation**: setuptools never imports `reasons.cli` to verify `main` exists. A typo like `reasons.cli:mina` builds a perfectly valid wheel and only explodes with `AttributeError` the first time the installed script is run.
- **The shim is bypassed**: `reasons_lib/cli.py` (3 lines) re-exports `reasons.cli` for backwards-compatible *imports*, but no console script targets it — the `reasons` command always resolves to `reasons.cli.main` directly.

## What the observations do not establish

- `main` was **not visible** in the excerpt of `reasons/cli.py` (only lines 1–100 of 4,468) — the entry-point target is unconfirmed.
- `reasons/mcp_server.py` was never read, so `reasons.mcp_server:main` is unverified.
- No built wheel or `.dist-info` was inspected — the `entry_points.txt` above is a prediction from setuptools' documented behavior, not an observed artifact.
- `.github/workflows/tests.yml` exists but its content is unknown; we can't tell whether CI installs the package (which would exercise the console scripts) or runs pytest straight from source.

---

## Topics to Explore

- [function] `reasons/cli.py:main` — Confirm the `reasons` entry-point target actually exists; the observations only cover the first 100 of 4,468 lines (thin `cmd_*` wrappers), so the argparse wiring and `main` are still unseen.
- [file] `reasons/mcp_server.py` — The `reasons-mcp` console script targets `reasons.mcp_server:main`; this file was never read, so the second entry point is completely unverified.
- [general] `setuptools-entry-point-mapping` — Read `setuptools/config/pyprojecttoml.py` and `setuptools/command/egg_info.py` in the build environment's site-packages to see the code that renames `scripts` → `console_scripts` and writes `entry_points.txt`.
- [general] `wheel-entry-points-inspection` — Run `python -m build`, then inspect `*.dist-info/entry_points.txt` and pip's generated `bin/reasons` wrapper to observe the normalized output end-to-end.
- [file] `.github/workflows/tests.yml` — Check whether CI installs the wheel (exercising the console scripts) or runs tests from source, which determines whether a broken entry point would ever be caught before release.

## Beliefs

- `project-scripts-maps-to-console-scripts` — The two `[project.scripts]` entries (`pyproject.toml` lines 27–28) are emitted verbatim into the wheel's `entry_points.txt` under the `[console_scripts]` group as `name = module:attr` pairs, with the rename performed entirely by setuptools ≥61 internals.
- `pyproject-toml-is-sole-entry-point-source` — No legacy `setup.py`/`setup.cfg` `entry_points` declarations exist in this repo, making `pyproject.toml` the only input to entry-point metadata.
- `console-scripts-require-packaged-modules` — Both script targets (`reasons.cli:main`, `reasons.mcp_server:main`) depend on the `reasons` package being listed in `[tool.setuptools] packages` (line 31); removing it would break both commands at runtime while the wheel still builds.
- `reasons-lib-shim-unused-by-scripts` — `reasons_lib/cli.py` re-exports `reasons.cli` for import-level backwards compatibility, but no `[project.scripts]` entry references it, so the `reasons` command never goes through the shim.
- `script-targets-unvalidated-at-build-time` — Setuptools does not import or verify the `module:attr` target when building the wheel, so an incorrect target only surfaces as an `ImportError`/`AttributeError` when the installed console script is first executed.
