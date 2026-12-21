---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Survey other modules (`derive.py`, `import_agent.py`) for other prompt blocks that repeat module-level lists verbatim

# Survey Results: `derive.py` and `import_agent.py`

## Bottom line

The survey came back clean: **no instances of the "prompt block repeats a module-level list verbatim" pattern were found in either module**. Three independent probes returned zero matches, and the import profiles of both modules suggest neither is prompt-bearing in the first place. However, the negative result rests on narrow regexes and on files whose bodies were never actually read — so treat it as "no evidence found" rather than "proven absent."

## 1. The `reasons_lib` modules are shims — the real code lives in `reasons/`

Both survey targets under `reasons_lib/` turned out to be 3-line backwards-compatibility shims:

- `reasons_lib/derive.py:1-2` — docstring (`"""Backwards-compatibility shim — use ``from reasons.derive`` instead."""`) followed by `from reasons.derive import *`
- `reasons_lib/import_agent.py:1-2` — same structure, re-exporting from `reasons.import_agent`

This trivially explains the zero matches from `find_prompt_enumeration_phrases_lib`: there is no prompt text in `reasons_lib/` to find. The effective survey targets are therefore `reasons/derive.py` and `reasons/import_agent.py`.

## 2. The probes and their results

| Observation | Pattern | Result |
|---|---|---|
| `inventory_module_level_sequence_constants` | `^[A-Z][A-Z_0-9]* *(:[^=]*)?= *[\[(]` | 0 matches |
| `find_prompt_enumeration_phrases_reasons_pkg` | `one of \|You are \|Respond with \|Return only \|valid values` | 0 matches |
| `find_programmatic_join_interpolation` | `\.join\(` | 0 matches |

The pattern we're hunting requires two things: (a) a module-level list/tuple constant, and (b) a string enumerating its items verbatim. Probe 1 found **no ALL_CAPS module-level sequence constants at all** — so in these modules there is nothing to duplicate. Probes 2 and 3 found neither hardcoded enumeration phrasing nor programmatic construction via `", ".join(...)`. Note that the `.join(` zero-match also means the *remediation* pattern (single source of truth interpolated into the prompt) is absent too — these modules simply don't do list-to-text enumeration by any mechanism the probes could detect.

## 3. Import profiles support the "not prompt modules" reading

- **`reasons/derive.py`** imports `random`, `re`, `subprocess`, `sys`, `defaultdict`, `Path`, and a package-relative module `api` (recorded with an empty module name). No HTTP/LLM client anywhere. `subprocess` + `re` is the classic signature of "shell out to an external tool and parse its output with regexes."
- **`reasons/import_agent.py`** imports `Path`, relative `Justification`/`Nogood` types, `parse_beliefs`/`parse_nogoods` from `import_beliefs`, and `Network` from `network` — a file-parsing/ingestion pipeline (the `Nogood`/`Belief` vocabulary suggests an ASP/argumentation domain), again with no LLM-client imports.

The one live thread: `derive.py`'s relative import of `api`. If prompt construction happens anywhere on the derive path, it most plausibly lives inside that `api` module (transitively), not in `derive.py` itself.

## 4. How far to trust the negative — what's missing

1. **The file bodies were never read.** The observations provide imports and grep results for `reasons/derive.py` and `reasons/import_agent.py`, but not their contents, lengths, or line numbers. Every conclusion above is inferential.
2. **The constant regex only catches ALL_CAPS names** assigned an inline `[`/`(` at line start — it misses lowercase constants (`valid_kinds = [...]`), indented (function/class-scope) constants, `list(...)` constructions, and multi-line assignments.
3. **The phrase regex is a five-phrase vocabulary.** "Allowed:", "Choose from", "must match", "Options:" would all slip through. Worse, if the keyed scope `reasons_pkg` means the whole `reasons/` package and the *known* offending prompt block lives there, then even that block failed to match — which would indict the regex, not exonerate the package.
4. **The scopes of two probes are unstated** (`inventory_module_level_sequence_constants` and `find_programmatic_join_interpolation` don't record which files they covered), so we can't confirm both target files were actually scanned.
5. **`reasons/api.py` and `reasons/import_beliefs.py` are unexamined** — the most likely homes of any prompt or validation-list text on these code paths.

Practical takeaway: the fix for the known verbatim-duplication instance does not appear to need extending into these two modules — pending a direct read of both files to confirm.

## Topics to Explore

- [file] `reasons/derive.py` — Full source was never read; confirm how `subprocess`/`re` are used and verify no inline enumeration text in string literals
- [file] `reasons/import_agent.py` — Full source; verify it's a pure parsing/ingestion module with no prompt strings, as its imports suggest
- [file] `reasons/api.py` — The package-relative `api` module that `derive.py` binds; the likeliest home of prompt construction (and possibly a verbatim-list block) on the derive path
- [function] `reasons/import_beliefs.py:parse_beliefs` — Parsers often repeat valid-kind lists in error messages; check whether validation enumerations duplicate lists defined elsewhere
- [general] `enumeration-detection-broadening` — Widen the constant regex (lowercase names, indented assignments) and phrase vocabulary — or switch to AST-based scanning for list literals whose items also appear in string constants

## Beliefs

- `reasons-lib-contains-only-backcompat-shims` — Both `reasons_lib/derive.py` and `reasons_lib/import_agent.py` are 3-line files whose only executable statement is a star-import from the corresponding module in the `reasons` package.
- `surveyed-modules-lack-module-level-list-constants` — The scan for ALL_CAPS module-level list/tuple constants returned zero matches in the surveyed scope, so the precondition for verbatim prompt duplication is absent there.
- `derive-imports-subprocess-and-relative-api` — `reasons/derive.py` imports `subprocess` and `re` alongside a package-relative `api` module, indicating external-process invocation with regex parsing rather than an in-process LLM client.
- `import-agent-requires-import-beliefs-parsers` — `reasons/import_agent.py` depends on `parse_beliefs`/`parse_nogoods` from `import_beliefs`, `Network` from `network`, and relative `Justification`/`Nogood` types, composing an ingestion pipeline with no direct LLM-client import.
- `enumeration-phrase-grep-covers-only-five-phrases` — The prompt-enumeration probe matches only "one of", "You are", "Respond with", "Return only", and "valid values", so a zero-match result cannot exclude differently-phrased enumerations.
