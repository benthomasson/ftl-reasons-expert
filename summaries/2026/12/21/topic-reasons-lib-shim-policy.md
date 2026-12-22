---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Whether `reasons_lib` is a curated subset (public API only) or a mechanical 1:1 mirror; this determines whether the missing `merkle.py` is a bug or by design

# `reasons_lib`: Shim, Not Subset — and Why That Makes `merkle.py` Ambiguous

## Verdict

**`reasons_lib` is not a curated public API, and it is demonstrably not a 1:1 mirror of the current `reasons/` layout.** It's a mechanically-implemented backwards-compat shim whose coverage most plausibly reflects the package's *historical* import surface at rename time, frozen since. Under that reading, the missing `merkle.py` is by design (or at minimum completely inert). But the observations cannot prove this — the decisive evidence, a full directory listing of `reasons_lib/`, is missing. Details below.

## What the evidence establishes

**1. The mechanism is mechanical, not curated.**

`reasons_lib/__init__.py` is 3 lines total — a docstring and:

```python
from reasons import *  # noqa: F401,F403
```

`reasons_lib/storage.py`'s only import is `from reasons.storage import *`. Curation would look like explicit named re-exports or an `__all__` whitelist. Star-imports are the opposite: they forward the entire source namespace (minus underscore names, unless `reasons/__init__.py` defines `__all__` — unobserved). The docstring also actively redirects users: *"use ``import reasons`` instead"* — a maintained public API doesn't tell its consumers to go away.

**2. It is not a mirror of the *current* `reasons/` layout.**

`grep merkle` scoped to `reasons_lib/` returns **0 matches**. Meanwhile `reasons/merkle.py` exists (CLAUDE.md Project Structure: "Per-justification Merkle hashes for mutation detection") and `tests/test_merkle.py` imports five named symbols from it: `compute_text_hash`, `compute_merkle_hash`, `compute_content_hash`, `verify_all`, `backfill_hashes`. Whatever `reasons_lib` mirrors, it isn't `reasons/` module-for-module as of today. Note also: no star-import in `__init__.py` can fix this — submodules require actual files, which is exactly why `storage.py` exists as a file in the first place.

**3. Nothing in the repo depends on `reasons_lib`.**

- `grep reasons_lib` → 0 matches in code.
- Both console scripts (`pyproject.toml:26–27`) point at `reasons.cli:main` and `reasons.mcp_server:main`.
- `tests/test_merkle.py` imports `from reasons.merkle import ...` and `from reasons import api` — never `reasons_lib`.

**Consequence:** the missing `reasons_lib/merkle.py` has zero internal blast radius. No test, CLI command, or MCP endpoint can fail because of it. The only failure mode is an external consumer writing `from reasons_lib.merkle import compute_merkle_hash` → `ModuleNotFoundError`.

## Ruling out "curated public API subset"

The one per-module shim we've observed is `storage.py` — SQLite persistence *internals*. A curated public API that includes persistence internals while (as far as observed) omitting `api.py` — the module CLAUDE.md literally labels "Functional Python API" — is incoherent. If anything were curated, it would be `api.py`. The presence of `storage.py` is better explained as preserving a *legacy import path* from the pre-rename package (CLAUDE.md: the project "was previously called 'rms'", and `reasons` is "also aliased as reasons_lib for backwards compat").

## Bug vs. design: the two live hypotheses

| Hypothesis | Prediction | Status |
|---|---|---|
| **A: Frozen historical snapshot** — shim mirrors the old package surface at rename time; `merkle.py` postdates it | `reasons_lib/` contains only a sparse set of shims (old surface) | **Leaning yes** |
| **B: Intended mirror with a hole** — someone tried to mirror `reasons/` and missed one | `reasons_lib/` contains shims for all 7 other modules, missing only `merkle.py` | Unverifiable — no full listing |

The discriminator is a single `ls reasons_lib/`, and we don't have it. The observations sampled exactly two files from the package. CLAUDE.md can't settle it either: its structure block lists `reasons_lib/` with *no files enumerated*, and the same block omits `reasons/mcp_server.py` despite `pyproject.toml:27` referencing it — the doc's inventory is already known-incomplete.

**Why I lean A:** the self-deprecating docstring, zero internal consumers, no parity test anywhere (nothing imports `reasons_lib`, so no test could have caught an omission — mirror parity was never an enforced invariant), and the implausibility of "curating" `storage.py`. Under A, the missing `merkle.py` is by design — or more precisely, *by indifference*: new modules are added under `reasons` only, and the shim is never retro-updated.

## Caveats on the negative grep evidence

- The pattern `from reasons\.|import reasons\.` returned 0 matches, yet `reasons_lib/storage.py` demonstrably contains `from reasons.storage import *`. That grep's escaping or scope is broken — **do not trust its negative result**.
- The `reasons_lib` grep also returned 0 matches despite `pyproject.toml:30` containing the literal `packages = ["reasons", "reasons_lib"]` — so these greps are scoped to Python source at minimum. Fine for "no code imports reasons_lib"; says nothing about docs or packaging.
- The plain-substring `merkle` grep within `reasons_lib` is the trustworthy, load-bearing one. One subtlety it doesn't settle: `import reasons_lib` could still expose merkle *symbols* at top level if `reasons/__init__.py` re-exported them (star-import forwarding is invisible to a grep of `reasons_lib`). CLAUDE.md says `__init__.py` holds only "Node, Justification, Nogood dataclasses", but we haven't read it. Unambiguous either way: `import reasons_lib.merkle` fails — the submodule file doesn't exist.

## What's missing to settle it conclusively

1. **Full directory listing of `reasons_lib/`** — one command resolves hypothesis A vs. B.
2. **Git history**: commit date of `reasons/merkle.py` vs. the commit creating the `reasons_lib` shims.
3. **`reasons/__init__.py` contents** — whether `__all__` is defined; whether merkle names leak top-level.
4. **External contract evidence**: CHANGELOG, README, or published releases documenting `reasons_lib`'s promised surface.

## Topics to Explore

- [repo] `reasons_lib/` — Full directory listing is the single decisive observation: seven more module shims means "mirror with a hole" (bug); two or three means "frozen historical snapshot" (design).
- [diff] `reasons/merkle.py` — Git history: if merkle.py was added after the rename that created reasons_lib, its absence from the shim is chronology, not oversight.
- [file] `reasons/__init__.py` — Whether `__all__` is defined determines exactly what `from reasons import *` forwards into reasons_lib, and whether merkle symbols reach its top level despite the missing submodule.
- [file] `tests/test_merkle.py` — Canonical import surface for the five merkle symbols; confirms the project's own contract routes through `reasons.merkle`, never `reasons_lib`.
- [general] `shim-parity-policy` — Whether backwards-compat shims should track the primary package mechanically (CI-enforced) or stay frozen at rename time; the process-level version of the bug-vs-design question.

## Beliefs

- `reasons-lib-reexports-reasons` — `reasons_lib/__init__.py` is a 3-line file whose only statement is `from reasons import *`; it defines no symbols of its own.
- `reasons-lib-shims-storage-module` — `reasons_lib/storage.py` exists solely to star-import `reasons.storage`, preserving the legacy `reasons_lib.storage` import path.
- `reasons-lib-omits-merkle` — `reasons_lib` contains zero references to "merkle", so `from reasons_lib.merkle import compute_merkle_hash` raises ModuleNotFoundError while the same import from `reasons.merkle` succeeds.
- `reasons-lib-has-no-internal-consumers` — No code in the repo imports `reasons_lib`; console scripts (pyproject.toml:26–27) and all tests target `reasons.*` directly, so the missing shim breaks nothing internally.
- `merkle-tests-use-reasons-merkle` — `tests/test_merkle.py` imports `compute_text_hash`, `compute_merkle_hash`, `compute_content_hash`, `verify_all`, and `backfill_hashes` from `reasons.merkle`, establishing it as the canonical import path for merkle functionality.
