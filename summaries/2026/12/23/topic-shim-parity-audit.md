---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Script that compares public names and signatures between `reasons_lib.api` and `reasons.api`.

# The `reasons_lib.api` ⇄ `reasons.api` Parity Script

## Headline: the script itself wasn't found in the searched scope

Before explaining it, an honest caveat. Two targeted searches both came back empty:

- **References to `reasons_lib\.api`: 0 matches.** The only mentions of `reasons_lib` anywhere are documentation — `CLAUDE.md:24`, `CLAUDE.md:35`, and `CHANGELOG.md:136`. Note that `CHANGELOG.md:136` literally contains the string `reasons_lib.api` ("Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers"), yet the zero-match search didn't find it — so that search was evidently scoped to code files, and "0 matches" means **zero code references**, not zero references overall.
- **Signature-introspection code (`inspect.signature` / `inspect.getmembers`): 0 matches.**

Two pattern caveats keep this from being conclusive: an import written as `from reasons_lib import api` would *not* match the regex `reasons_lib\.api`, and introspection could be done via `inspect.getfullargspec`, `dir()`, or `__all__` directly. But based on these observations, **no such script currently exists in the repo** — it's either planned, or lives outside the searched scope. Everything below explains what it verifies and how, grounded in the two modules it targets.

## The mirror relationship it validates

The script exists to prove one thing: that a 3-line shim faithfully mirrors a 6,704-line module.

- **`reasons/api.py`** is the real implementation — the "Functional Python API for the Reason Maintenance System" (docstring, lines 1–8) whose standalone functions are consumed by the CLI, LangGraph tools, and scripts. Its first 120 lines show stdlib imports (lines 10–20), package imports (`Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage` — lines 22–26), public constants (`DEFAULT_DB`, line 31), and private helpers (`_network_cache` line 33, `_is_visible` line 36, `_get_node_tags` line 49, `_filter_by_tags` line 71, `_resolve_namespace` line 105, `_with_network` line 116).
- **`reasons_lib/api.py`** is the *entire* module in three lines: a docstring on line 1 ("Backwards-compatibility shim — use `from reasons.api` instead") and `from reasons.api import *  # noqa: F401,F403` on line 2.

`CLAUDE.md:35` describes `reasons_lib/` as a "backwards-compat shim — re-exports from reasons/", and `CHANGELOG.md:136` still calls the API layer by its old name — evidence the module was moved/renamed and the shim preserves the legacy import path. Critically, **nothing in the repo imports the shim**: no test, no CLI, no tool. It exists purely for out-of-repo consumers pinned to the old path.

## What the script does

1. **Enumerate public names** of both modules.
2. **Diff the sets** — names in `reasons.api` missing from the shim, and vice versa.
3. **Compare `inspect.signature()`** for every callable present in both.

Sketch of the canonical shape:

```python
import inspect
import reasons.api as real
import reasons_lib.api as shim

def public_names(mod):
    if hasattr(mod, "__all__"):
        return set(mod.__all__)                              # explicit contract
    return {n for n in vars(mod) if not n.startswith("_")}  # star-import rule

real_names, shim_names = public_names(real), public_names(shim)
missing = real_names - shim_names   # drift: added to real, not re-exported
extra   = shim_names - real_names
assert not missing and not extra

for name in real_names & shim_names:
    a, b = getattr(real, name), getattr(shim, name)
    if callable(a):
        assert a is b or inspect.signature(a) == inspect.signature(b), name
```

Note that the very first act — `import reasons_lib.api` — is itself a meaningful check: nothing else in the repo imports the shim, so even a loudly-broken shim would go unnoticed in CI without this script.

## The subtleties that make it non-trivial

**1. `__all__` is the pivotal unknown.** Only lines 1–120 of `reasons/api.py` were observed; whether it defines `__all__` is unknown, and it changes the failure modes:

- *With `__all__`:* star-import re-exports exactly the listed names. Forgetting to add a new function to `__all__` makes it **silently vanish** from the shim — the #1 drift this script catches. (Conversely, listing a nonexistent name makes the shim's import crash loudly — but only this script would notice, since nothing else imports it.)
- *Without `__all__`:* star-import takes every non-underscore global — including the stdlib and package imports at `reasons/api.py:10–26` (`json`, `os`, `re`, `sqlite3`, `Path`, `Network`, `Storage`, ...) and even `logger` (line 29). Those leak into both namespaces and cancel out in the diff; a stricter script filters to callables with `__module__ == "reasons.api"`.

**2. Signature comparison is nearly tautonical today.** Star-import binds the *same objects*, so `reasons_lib.api.add_node is reasons.api.add_node`, and signatures are identical by construction. The sharper assertion right now is identity (`a is b`). The signature check becomes load-bearing only if the shim ever grows wrappers — a plausible future, since its own docstring (line 1) is actively telling callers to migrate, and deprecation wrappers are the natural next step. A hand-rolled wrapper that doesn't copy `__signature__` would be caught here.

**3. Expected asymmetries are not failures.** The underscore-prefixed helpers listed above (`_with_network` at `reasons/api.py:116` is the load/operate/save context manager every public function presumably uses) are *excluded* by `import *`. The script should assert they're absent from the shim, not present.

## Why it matters: the coverage gap

`tests/test_api.py` (2,441 lines) pins the behavior of `reasons.api` exhaustively — `TestInitDb`, `TestAddNode`, `TestRetractNode`, `TestPropagate`, `TestExplainNode` (including circular-dependency and diamond cases), `TestEndToEnd`, etc. — via `from reasons import api` at **line 7**. Not one test imports `reasons_lib.api`. If someone edits the shim, or adds a function to `reasons/api.py` and forgets `__all__`, no existing test fails. The parity script (or a `tests/test_shim_parity.py`) is the only tripwire.

## What the observations cannot establish

- Whether `reasons/api.py` defines `__all__` (6,584 of 6,704 lines unread) — this decides the script's oracle.
- The contents of `reasons_lib/__init__.py` — `CLAUDE.md:24` says `reasons/` is "also aliased as reasons_lib"; if that's a `sys.modules` alias rather than mirrored shims, the comparison is structurally guaranteed and the script only matters for the `api` submodule.
- The contents of `.claude/skills/reasons/SKILL.md` — the one artifact that might document this script or the legacy import path for agent tooling.
- Whether any downstream consumers of `reasons_lib.api` actually exist (unknowable from within this repo).

## Topics to Explore

- [file] `reasons/api.py` — Search the unread ~6,580 lines for `__all__`; its presence or absence defines what "public name" means for the parity check and which drift modes are even possible.
- [file] `reasons_lib/__init__.py` — Determine how the package-level alias works: a mirrored star-import shim, or `sys.modules` aliasing as hinted by `CLAUDE.md:24`.
- [file] `.claude/skills/reasons/SKILL.md` — The only unexamined artifact that might document the comparison script itself, or legacy-path usage by agent tooling.
- [file] `tests/test_api.py` — The 2,441-line suite that pins `reasons.api` behavior (line 7 import); the natural home for a shim-parity test that imports `reasons_lib.api` the way external consumers do.
- [general] `star-import-semantics` — Python's `import *` rules (`__all__` vs underscore filtering, same-object binding, loud vs silent failure modes) determine exactly what this script can and must check.

## Beliefs

- `reasons-lib-api-mirrors-reasons-api` — `reasons_lib/api.py` line 2 star-imports `reasons.api`, binding every re-exportable name to the identical object from the 6,704-line real module.
- `star-import-reexport-preserves-signatures` — For any name the star-import re-exports, `inspect.signature` of `reasons_lib.api.<name>` equals that of `reasons.api.<name>` because both lookups return the same object; only a rewritten or wrapper-based shim could break this.
- `underscore-prefixing-prevents-shim-reexport` — The underscore-prefixed globals in `reasons/api.py` (`_network_cache` line 33, `_is_visible` line 36, `_get_node_tags` line 49, `_filter_by_tags` line 71, `_resolve_namespace` line 105, `_with_network` line 116) are excluded by `import *` and absent from `reasons_lib.api`.
- `test-suite-skips-reasons-lib-shim` — `tests/test_api.py` imports `from reasons import api` (line 7) and no code anywhere in the repo references `reasons_lib.api`, so shim breakage would go undetected by CI without a dedicated parity check.
- `reasons-lib-api-has-no-internal-consumers` — The only mentions of `reasons_lib.api` are documentation (`CHANGELOG.md:136`; `CLAUDE.md:24` and `:35`), so the shim exists solely for out-of-repo importers pinned to the legacy path.
