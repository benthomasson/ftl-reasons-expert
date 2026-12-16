---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: A hypothetical `PACKAGE_MANIFEST` used by tooling to map `ftl-reasons ↔ reasons ↔ reasons_lib` in one place, replacing `pyproject.toml:7` + `[tool.setuptools]` + the shim tree with a single source of truth.

# `PACKAGE_MANIFEST`: a single-source-of-truth for the three-name mapping

## What the manifest would actually be for

The repo has **three names for the same thing**, currently expressed in three different mechanisms:

| Name | Role | Currently defined in |
|---|---|---|
| `ftl-reasons` | distribution name (what you `pip install`) | `pyproject.toml:7` (`name = "ftl-reasons"`) |
| `reasons` | primary import package (real code) | filesystem: `reasons/__init__.py` (dataclasses `Justification`, `Node`, `Nogood`, lines 5–59) + `[tool.setuptools] packages` at `pyproject.toml:31` |
| `reasons_lib` | **compatibility import alias** (shim tree) | filesystem: `reasons_lib/__init__.py:1` and `reasons_lib/api.py:1`, each just `from reasons.X import *`; `[tool.setuptools] packages` at `pyproject.toml:31` |

A hypothetical `PACKAGE_MANIFEST` is a declarative file (YAML/TOML/JSON) whose **only** job is to state that mapping once, so that tooling *generates* `pyproject.toml`'s packaging bits and the `reasons_lib/` shim tree instead of having humans keep three artifacts in sync.

## What it would replace (exactly)

1. **`pyproject.toml:7`** — the literal `name = "ftl-reasons"` distribution name. Today that string also leaks out into `.git/config:7` (`url = git@github.com:benthomasson/ftl-reasons.git`) and 149 total references across git metadata + remote URLs (from `search_ftl_reasons_name_usage`). A manifest would make it *the* string that consumers like README badges, CI, and packaging scripts read, instead of being re-typed.
2. **`pyproject.toml:30–31`** — the `[tool.setuptools]` block whose body is just `packages = ["reasons", "reasons_lib"]`. That line is the current authoritative "which import names exist" statement. In a manifest, this would be derivable from a `packages:` list where `reasons_lib` is explicitly tagged as an *alias of* `reasons`.
3. **The `reasons_lib/` shim tree** — currently hand-maintained star-import re-export files. `reasons_lib/__init__.py:1` is `from reasons import *  # noqa: F401,F403`, and `reasons_lib/api.py:1` is `from reasons.api import *  # noqa: F401,F403`. The manifest says "`reasons_lib` mirrors `reasons` submodule-for-submodule as a star re-export shim" and tooling regenerates those files (and the `# noqa` comments) mechanically.

## Sketch of the manifest

```yaml
# PACKAGE_MANIFEST (hypothetical — no such file exists yet)
distribution:
  name: ftl-reasons            # replaces pyproject.toml:7
  version_file: pyproject.toml # or: kept as single source alongside

packages:
  - import: reasons            # real implementation
    path: reasons/
    kind: primary
    exports: [Justification, Node, Nogood]   # from reasons/__init__.py:5-59
  - import: reasons_lib        # shim tree
    path: reasons_lib/
    kind: alias
    aliases: reasons           # generate "from reasons.<sub> import *" per submodule

entry_points:                  # generated from the same package nodes
  - script: reasons
    target: reasons.cli:main           # pyproject.toml:27
  - script: reasons-mcp
    target: reasons.mcp_server:main    # pyproject.toml:28
```

Two things this manifest makes **explicit** that today are only implicit:

- `reasons_lib` is not an independent package — it's a *derived alias* of `reasons`. Note that `search_reasons_lib_usage` returned **zero** matches, so no code inside this repo imports `reasons_lib`. It exists solely for external backwards-compatibility.
- Both entry points at `pyproject.toml:27–28` target `reasons.*`, never `reasons_lib.*` — confirming the alias is import-only, not an entry-point surface.

## What it should *not* replace

- `[project.optional-dependencies]` (`pyproject.toml:14–24`: `test`, `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) — those are dependency metadata, orthogonal to the name-mapping problem the manifest solves. They can stay in `pyproject.toml`.
- `[project.scripts]` **semantics** (line 26–28) — the manifest merely *generates* this section; it shouldn't own the CLI functions (`reasons.cli:main`).
- `build-system` at `pyproject.toml:2–3` (`setuptools>=68.0` / `setuptools.build_meta`) — still needed to build, but no longer the source of truth for *what* gets packaged.

## Gaps in the observations

- **Only 2 of N shim files are visible.** `reasons_lib/__init__.py` and `reasons_lib/api.py` are shown, but the `reasons/` package is clearly multi-module (it exposes `reasons.api`, `reasons.cli`, `reasons.mcp_server`, plus things importing dataclasses). The complete shim inventory is missing, so the exact "mirror all submodules" rule can't be fully verified.
- **The tooling that consumes the manifest doesn't exist yet** — the prompt calls it "hypothetical," and no `tools/`, `scripts/`, or CMake-style generator appears in the search results.
- **External consumers of `reasons_lib`** are unknown. Internal search returns 0, but the whole point of an alias package is that *somebody outside the repo* still imports it. Without that list, the deprecation/removal policy on `reasons_lib` can't be designed.
- **The `ftl-reasons` reference audit is incomplete** — 149 matches exist but only git-metadata/URL samples were returned. `README.md`, CI configs, and Dockerfiles could each hard-code the distribution name.
- **No schema is specified** for the manifest format (YAML? TOML with a `[package-manifest]` table? JSON?), nor where setuptools would read it during `build_meta` — likely a custom backend hook or a pre-commit/`make` step.

## Topics to Explore

- [file] `pyproject.toml` — Full metadata is only 35 lines; lines 14–24 (optional-dependencies) are the largest block and must survive independently of the manifest.
- [general] `ftl-reasons-reference-audit` — 149 matches for the distribution name; audit non-git ones to know the full replacement blast radius for `pyproject.toml:7`.
- [general] `reasons-lib-shim-inventory` — Only `__init__.py` and `api.py` are visible; enumerate all `reasons_lib/*.py` to learn the mirroring rule.
- [function] `reasons/cli.py:main` and `reasons/mcp_server.py:main` — The two entry-point targets from `pyproject.toml:27–28` that the manifest must reference.
- [general] `manifest-generator-design` — No consuming tool exists in the repo; this is the piece that must translate the manifest into `[tool.setuptools]` and the shim files.

## Beliefs

- `distribution-name-differs-from-import-name` — The package is distributed as `ftl-reasons` (`pyproject.toml:7`) but imported as `reasons` or `reasons_lib` (`pyproject.toml:31`).
- `reasons-lib-is-a-thin-alias-of-reasons` — Every visible `reasons_lib` file is a single `from reasons.<x> import *` re-export (`reasons_lib/__init__.py:1`, `reasons_lib/api.py:1`).
- `reasons-lib-has-no-internal-consumers` — `search_reasons_lib_usage` returned 0 matches, so the alias exists purely for external importers.
- `reasons-is-primary-implementation-defining-justification-node-nogood` — `reasons/__init__.py:5–59` defines the `Justification`, `Node`, and `Nogood` dataclasses that everything else re-exports.
- `entry-points-target-reasons-not-reasons-lib` — Both `[project.scripts]` targets (`pyproject.toml:27–28`) point at `reasons.*`, confirming `reasons_lib` is not a CLI/entry surface.
- `setuptools-package-list-is-explicit-not-discovered` — `pyproject.toml:31` hard-lists exactly `["reasons", "reasons_lib"]`; there is no `packages.find` or `package-dir` remapping, so the two packages live at repo root.
