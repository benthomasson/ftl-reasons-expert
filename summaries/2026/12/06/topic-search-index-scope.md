---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: How the code-search tooling decides what "in lib" means, and whether shim re-exports are followed; this determines when zero-match results are trustworthy.

## What the observations establish

The provided observations do **not** include the code-search tool implementation. A grep for tooling-like names returned no matches:

- `grep_code_search_tooling` searched for `code[ _-]?search|search_code|code_search|zero[ _-]?match|no matches` and got `total_count: 0`.
- `.claude/skills` contains only the `reasons` skill (`list_skills_directory`), not a code-search skill.

So we cannot determine from these observations how the search tool parses a query like “in lib,” what path filters it applies, or whether it resolves Python imports. The only search evidence shown is grep-like content matching.

There are two distinct “lib” concepts in the repo:

1. **Canonical library package: `reasons/`**
   - `CLAUDE.md:24` documents `reasons/` as “importable as `import reasons` (also aliased as reasons_lib for backwards compat).”

2. **Backwards-compatibility shim package: `reasons_lib/`**
   - `CLAUDE.md:35` documents `reasons_lib/` as a “backwards-compat shim — re-exports from reasons/”.
   - The displayed shim files are docstring + star import:
     - `reasons_lib/__init__.py:1-2`: docstring, then `from reasons import *`
     - `reasons_lib/api.py:1-2`: docstring, then `from reasons.api import *`
     - Same pattern in `reasons_lib/ask.py`, `build_wiki.py`, `check_stale.py`, etc.

The phrase search for `in[ _-]?lib|inside[ _-]?lib|lib/` matched only `CLAUDE.md:35`, where `reasons_lib/` appears in prose. That pattern is a **content regex**, not a path filter; it does not inspect filenames. So it does not tell us that the tooling treats `reasons_lib/` as “in lib.” It only tells us that this substring appears in one searched file’s content.

## Whether shim re-exports are followed

There is no evidence in the observations that any code-search tooling follows shim re-exports.

The shim files are star-import wrappers. For example, `reasons_lib/api.py:2` is:

```python
from reasons.api import *
```

A plain text/grep search over `reasons_lib/api.py` will not find symbols that are only exported through that star import. For example, `reasons/api.py:31` defines `DEFAULT_DB = "reasons.db"`. A literal search for `DEFAULT_DB` in `reasons_lib/api.py` would return zero even though `reasons_lib.api.DEFAULT_DB` may be importable via the star import, subject to any `__all__` rules.

A Python-aware indexer or LSP could follow that import and resolve exports. But the observations do not show such a tool. They show only grep-like matches.

Internal `reasons/` code also does not appear to import `reasons_lib` in the provided matches. It imports the canonical package instead:

- `reasons/mcp_server.py:23`: `from reasons import api`
- `reasons/pg.py:943`: `from reasons.api import _STOP_WORDS`
- `reasons/pg.py:1324`: `from reasons.api import _TOPIC_STOP_WORDS`

`CHANGELOG.md:136` mentions `reasons_lib.api`, and `CLAUDE.md` documents the shim, but the displayed source-code matches use `reasons`, not `reasons_lib`. This suggests `reasons_lib` exists primarily for external backwards compatibility, not internal use.

## When zero-match results are trustworthy

Zero-match trustworthiness depends entirely on the search scope and whether the tool is import-aware.

| Search target | What a literal zero-match means | Trustworthy for public API? |
|---|---|---|
| `reasons_lib/` | No literal occurrence in shim files | **No**, because shims star-import symbols from `reasons/` |
| `reasons/` | No literal occurrence in canonical implementation | **More trustworthy** for literal code search, but still not proof of runtime/import-level absence |
| Repo search excluding `reasons_lib/` | No canonical occurrence | Trustworthy only if canonical implementation is the intended definition of “in lib” |
| Import-aware index over `reasons` and `reasons_lib` | No resolved symbol | Potentially trustworthy if configured correctly, but not verifiable from these observations |

Practical rule:

- If “in lib” means **the canonical implementation**, search `reasons/`. A zero-match there is more meaningful.
- If “in lib” means **the public backwards-compatible surface**, searching `reasons_lib/` literally is misleading. The tool must either search `reasons/` as the source of truth or resolve `from reasons.X import *` and any `__all__`.
- If “in lib” means **a literal substring in file contents**, the provided grep found only `CLAUDE.md:35`; that is not a scope definition.

## Missing information

To answer the question definitively, we would need:

- The code-search tool source or configuration.
- Its include/exclude/ignore rules.
- Whether it uses plain grep/ripgrep or an AST/LSP/Python import resolver.
- Whether it follows `from ... import *`, explicit re-exports, and `__all__`.
- Whether `reasons_lib/` is in scope when the user says “lib.”

Without those, the safe conclusion is: **the repo documents the shim, but the observations do not show that the search tooling understands the shim. A zero-match inside `reasons_lib/` should not be trusted as evidence that a symbol is absent from the library.**

## Topics to Explore

- [file] `CLAUDE.md` — Documents the canonical `reasons/` package and the `reasons_lib/` shim at lines 24 and 35.
- [file] `reasons_lib/api.py` — Example shim; verify it only star-imports from `reasons.api` rather than defining symbols locally.
- [file] `reasons/api.py` — Canonical source for symbols re-exported by `reasons_lib.api`; check definitions such as `DEFAULT_DB` at line 31 and any `__all__`.
- [general] `code-search-tooling-config` — Locate the actual search tool/config to determine path scope and whether Python imports are resolved.
- [general] `python-star-import-semantics` — Understand how `from module import *` and `__all__` determine what `reasons_lib.*` actually exports.

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — `reasons_lib` is documented and implemented as a backwards-compatibility shim that re-exports from `reasons` (`CLAUDE.md:35`; `reasons_lib/__init__.py:1-2`).
- `reasons-lib-shims-use-star-imports` — Displayed `reasons_lib` modules re-export names via `from reasons.<module> import *` instead of local definitions (`reasons_lib/api.py:2`, `ask.py:2`, etc.).
- `reasons-source-imports-canonical-package` — In the provided matches, `reasons/` code imports `reasons`/`reasons.api`, not `reasons_lib` (`reasons/mcp_server.py:23`; `reasons/pg.py:943`; `reasons/pg.py:1324`).
- `code-search-tooling-not-in-observed-repo` — A content grep for code-search tooling identifiers returned zero matches.
- `in-lib-phrase-only-matches-claude-md` — The content regex for `in lib`/`inside lib`/`lib/` matched only `CLAUDE.md:35` in the provided observations.
