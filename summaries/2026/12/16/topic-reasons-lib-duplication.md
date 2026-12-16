---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Determine why `reasons/` and `reasons_lib/` both exist, which is canonical, and whether `reasons_lib/merkle.py` absence is intentional or drift. This is the highest-leverage ambiguity in the repo.

## Conclusion

`reasons/` is canonical. `reasons_lib/` is a backward-compatibility shim for the old import path, not a second implementation.

Evidence:

- `reasons_lib/__init__.py` explicitly says: `"""Backwards-compatibility shim — use ``import reasons`` instead."""` and then re-exports with `from reasons import *`.
- `CLAUDE.md` line 24 says `reasons/` is importable as `import reasons` and is “also aliased as reasons_lib for backwards compat.”
- `CLAUDE.md` line 35 says `reasons_lib/` is a “backwards-compat shim — re-exports from reasons/.”
- `pyproject.toml` entry points target `reasons.cli:main` and `reasons.mcp_server:main`, not `reasons_lib`.
- All active Merkle references point at `reasons.merkle`: `reasons/network.py` lines 130, 514, 516; `reasons/api.py` lines 2903, 2917; `tests/test_merkle.py` line 7.
- The Python reference scan found zero internal `reasons_lib` imports, so `reasons_lib` has no internal consumers and is purely an external compatibility surface.

So the architecture is:

- `reasons/` = source of truth
- `reasons_lib/` = legacy import alias/shim
- `reasons_lib/api.py` = example of a submodule-level shim: `from reasons.api import *`

## Is `reasons_lib/merkle.py` absence intentional or drift?

Most likely it is a compatibility gap, but the observations are not sufficient to prove whether it is intentional or accidental drift.

Why it looks like a gap:

- `reasons_lib/api.py` exists specifically to preserve an old submodule import path. That shows the repo does shim selected `reasons_lib.*` submodules.
- `reasons/merkle.py` is a real canonical module with public functions such as `compute_merkle_hash` at line 52, `compute_text_hash`, `compute_content_hash`, `verify_all`, and `backfill_hashes`.
- `tests/test_merkle.py` imports directly from `reasons.merkle`, not `reasons_lib.merkle`, so a missing shim would not be caught by repo tests.
- `from reasons import *` in `reasons_lib/__init__.py` cannot create a `reasons_lib.merkle` submodule. Python submodule imports require a real `reasons_lib/merkle.py` file or an explicit `sys.modules` alias. Therefore, `from reasons_lib.merkle import compute_text_hash` would fail if old consumers used that path.

Why it might be intentional:

- `CHANGELOG.md` line 136 only mentions the old `reasons_lib.api` surface, not `reasons_lib.merkle`.
- If Merkle hashing was added after the rename to `reasons`, then old consumers never had `reasons_lib.merkle`, and the absence is intentional.
- The compatibility contract may be “top-level names and selected old API submodules only,” not “every submodule under `reasons` must exist under `reasons_lib`.”

The highest-leverage ambiguity is this: **the repo has no compatibility test for `reasons_lib.merkle` and no history in the observations showing whether that path ever existed.** If it did exist historically, the absence is drift. If it did not, the absence is intentional.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirms the shim’s stated intent and the limits of `from reasons import *`.
- [file] `reasons_lib/api.py` — Shows the existing submodule-shim pattern; compare it with the missing Merkle shim.
- [file] `reasons/merkle.py` — Canonical Merkle implementation; identify the public symbols that a compatibility shim would need to re-export.
- [diff] `git history of reasons_lib and reasons/merkle.py` — Determine whether `reasons_lib.merkle` ever shipped before or after the rename.
- [general] `submodule-backward-compatibility-policy` — Decide whether `reasons_lib` must alias every `reasons` submodule or only top-level names and `api`.

## Beliefs

- `reasons-is-canonical-package` — All internal imports, tests, CLI/MCP entry points, and Merkle references target `reasons`, not `reasons_lib`.
- `reasons-lib-is-backward-compat-shim` — `reasons_lib/__init__.py` explicitly says to use `import reasons` and re-exports `reasons` via `from reasons import *`.
- `reasons-lib-api-is-a-submodule-shim` — `reasons_lib/api.py` re-exports `reasons.api`, proving selected submodule compatibility is part of the legacy shim design.
- `reasons-lib-merkle-import-would-fail` — No `reasons_lib/merkle.py` exists in the observations, and `from reasons import *` cannot create a `reasons_lib.merkle` submodule.
- `reasons-lib-has-no-internal-consumers` — The Python reference scan found zero `reasons_lib` imports, so repository tests do not exercise legacy compatibility imports.
