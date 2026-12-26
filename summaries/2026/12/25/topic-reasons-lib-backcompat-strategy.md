---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Whether `reasons_lib` should mirror every `reasons` submodule or only the current `__init__`, `cli`, and `api` shims.

# Should `reasons_lib` mirror every `reasons` submodule?

**Short answer: no.** `reasons_lib` should stay a minimal, frozen compatibility layer — its current three-shim scope (top-level, `cli`, `api`) is the right shape. But there's a caveat: the observations include search results that are demonstrably broken, so *whether three shims are sufficient* (as opposed to whether mirroring everything is right) can't be fully confirmed from this data. Mirroring everything is wrong regardless; the open question is only whether the minimal set is complete.

## What the shim actually is, mechanically

The two shims we observed are one-line star-imports:

- `reasons_lib/__init__.py:1` — `from reasons import *  # noqa: F401,F403`
- `reasons_lib/cli.py:1` — `from reasons.cli import *  # noqa: F401,F403`
- `reasons_lib/api.py` — asserted by your framing, but **never read** in these observations. Presumably `from reasons.api import *`.

Three mechanical facts drive the whole decision:

1. **Star-imports copy names, not module structure.** `import reasons_lib.network` raises `ModuleNotFoundError` today, no matter what `reasons/__init__.py` exports. A shim file exists only to keep an *import path* alive, not to propagate functionality.
2. **The top-level shim auto-tracks the real package.** `from reasons import *` re-exports whatever `reasons/__init__.py` exposes — currently `Justification` (`reasons/__init__.py:6`), `Node` (:26), and `Nogood` (:52). If that surface ever grows, the shim picks it up for free. Submodule shims (`cli`, `api`) are frozen snapshots that must be maintained by hand. This asymmetry is the core argument for keeping the submodule-shim set as small as possible.
3. **Shims alias, they don't copy.** `reasons_lib.Node is reasons.Node` is `True`, and `Node.__module__` is `"reasons"`. Mixed imports across both names don't break `isinstance` or pickling.

One wart worth noting: `reasons/__init__.py` defines no `__all__` anywhere in its 58 observed lines, and its only import is `from dataclasses import dataclass, field` (line 2). So `from reasons import *` at `reasons_lib/__init__.py:1` **leaks `dataclass` and `field`** into the `reasons_lib` namespace. Every additional star-import shim would multiply this kind of accidental export.

## Why "mirror every submodule" is the wrong principle

**A compat shim's scope is defined by evidence of legacy usage, not by symmetry with the new package.** CLAUDE.md:34 labels `reasons_lib/` as "backwards-compat shim — re-exports from reasons/", and CLAUDE.md:23 notes `reasons` is "also aliased as reasons_lib for backwards compat." The shim exists to keep *old import paths* working — it should contain exactly the paths legacy external code actually used, and nothing else.

The current three shims map cleanly onto the three documented public surfaces: the dataclasses (`__init__`), the CLI (`cli`), and the functional API (`api` — described at CLAUDE.md:26 as "returns dicts, for CLI + LangGraph," i.e., the integration surface). `network.py`, `storage.py`, `merkle.py`, etc. are internal engine parts; integrators were pointed at `api.py`.

Concrete arguments against a full mirror:

1. **Nothing internal consumes the shim.** Both console scripts (`pyproject.toml:26–27`: `reasons = "reasons.cli:main"`, `reasons-mcp = "reasons.mcp_server:main"`) target `reasons.*` directly, and the search for `reasons_lib` references inside `reasons/` reported zero matches. The shim serves only hypothetical external legacy users.
2. **A full mirror is a forever-contract.** Every future `reasons/X.py` would need a matching `reasons_lib/X.py` or the mirror is silently incomplete. Note that `reasons/mcp_server.py` already exists *without* a shim — it's referenced by the `reasons-mcp` entry point (pyproject.toml:27) and the `mcp` extra (:18), yet it's missing from CLAUDE.md's structure tree. That's correct behavior (new modules get no shims) and also proof the documented tree is stale.
3. **It would undo the rename's purpose.** CLAUDE.md:4 records that the tool was renamed from "rms" because the old name cost 5pp of LLM accuracy. A full parallel package tree reinstates exactly the two-canonical-names ambiguity the rename was meant to eliminate.
4. **It contradicts the real package's own design.** `reasons/__init__.py` deliberately does *not* import its submodules — the top-level surface is three dataclasses. The shim shouldn't be broader than the package's own eager surface.
5. **Packaging cost.** `[tool.setuptools] packages = ["reasons", "reasons_lib"]` (pyproject.toml:29–30) ships the shim in every wheel of `ftl-reasons` 0.59.0. Growing it grows the published surface you must keep stable and eventually deprecate.

## When you *would* add another shim file

Only on evidence: a legacy consumer doing `from reasons_lib.network import Network`, or — the one case where partial shims break silently — dynamic importers building paths like `importlib.import_module("reasons_lib." + name)`. None is observed here, but see the next section.

## What the observations fail to establish

Three of the gathered searches returned results contradicted by the directly-read files, so treat all their zero counts as unverified:

- `lib_dependencies_on_reasons_package` (pattern `import reasons\b|from reasons[. ]`) reports **0 matches**, yet `reasons_lib/__init__.py:1` and `reasons_lib/cli.py:1` literally contain text matching that pattern. The search was mis-scoped or broken.
- `tests_import_surface` reports **0 matches** for `import reasons|from reasons` across a `tests/` directory that CLAUDE.md says contains 13 test modules for `reasons` internals — impossible on its face (the pattern would even substring-match `import reasons_lib`). Consequence: **we have no reliable data on whether anything imports `reasons_lib` versus `reasons`**, which is the single most decision-relevant fact.
- `reasons_lib/api.py` was never read, and no directory listing of `reasons_lib/` was taken — "three shims" is your premise, not an observation.
- There's no rename history (tags, changelog, pre-rename layout). If the pre-rename `reasons_lib` package ever had `network.py`/`storage.py` at its top level, external deep imports once worked and the current shim silently breaks them. If the old public surface was only `__init__`/`cli`/`api`, the current set is complete.

## Recommendation

- Keep the shim at its current scope; do not mirror `reasons/` module-by-module. Treat `reasons_lib` as frozen — new modules (`mcp_server` and everything after) never get shims.
- Harden what's there: add `__all__ = ["Justification", "Node", "Nogood"]` to `reasons/__init__.py` (this kills the `dataclass`/`field` leak through the shim), consider a `DeprecationWarning` in the shims with a removal version, and document the shim's intended scope in CLAUDE.md.
- Before freezing, re-run the consumer search with working tooling (in-repo plus dependent repos/LangGraph integrations) and check the rename commit history to enumerate which legacy import paths ever existed.

## Topics to Explore

- [repo] `ftl-reasons` — Trace tag/commit history around the renames (rms → reasons_lib → reasons, if that's the chain) to enumerate which import paths ever shipped publicly; the legitimate shim scope is exactly that set of legacy paths.
- [file] `reasons_lib/api.py` — Confirm the third shim's contents (presumably `from reasons.api import *`) and whether the functional API it re-exports is the complete integration surface for LangGraph consumers.
- [function] `reasons/cli.py:main` — Verify `main` is a top-level, star-exportable function (no `__all__` restrictions in `reasons/cli.py`) so legacy `reasons_lib.cli:main` invocations still resolve.
- [general] `external-consumers-of-reasons-lib` — Re-run the broken import searches against in-repo tests and dependent repos, including dynamic `importlib.import_module` usage, to establish whether anything still imports `reasons_lib` and at what depth.
- [general] `deprecation-strategy` — Decide whether the shims should emit DeprecationWarning with a scheduled removal, and compare star-import shims vs `sys.modules` aliasing for module-identity and dynamic-import behavior.

## Beliefs

- `console-scripts-bypass-reasons-lib` — Both `[project.scripts]` entry points (pyproject.toml:26–27) resolve into the `reasons` package (`reasons.cli:main`, `reasons.mcp_server:main`); no shipped entry point routes through `reasons_lib`.
- `reasons-lib-shim-reexports-identical-objects` — `reasons_lib.Node is reasons.Node` evaluates `True` and `Node.__module__ == "reasons"`, because the shims star-import rather than redefine classes.
- `reasons-lib-leaks-dataclass-and-field` — With no `__all__` in the 58 observed lines of `reasons/__init__.py`, `from reasons import *` at `reasons_lib/__init__.py:1` also re-exports the `dataclass` and `field` names imported at `reasons/__init__.py:2`.
- `reasons-lib-lacks-submodule-shims` — `import reasons_lib.network` raises `ModuleNotFoundError` today; star-import shims re-export names only, so only paths backed by real files (`reasons_lib/__init__.py`, `reasons_lib/cli.py`, reportedly `reasons_lib/api.py`) are importable.
- `claude-md-tree-omits-mcp-server` — CLAUDE.md's project-structure listing omits `reasons/mcp_server.py` despite pyproject.toml:27 routing the `reasons-mcp` script to `reasons.mcp_server:main`, so the documented tree cannot be used to enumerate `reasons` submodules.
