---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Search for aliased or dynamic `string.Template` usage to close the static-analysis caveat.

## Closing the `string.Template` static-analysis caveat

### What the caveat actually is

A static-analysis claim like "this codebase doesn't use `string.Template`" — if based only on looking for the literal text `string.Template` — has a well-known blind spot. Python lets you reach `string.Template` without ever writing those two words adjacent to each other:

- `from string import Template as T` (aliased import)
- `from string import *`
- `importlib.import_module("string")`
- `__import__("string")`
- `getattr(some_module, "Template")`
- `globals()["Template"]` / `locals()`
- references assembled via `eval(...)`

The observation set ran a five-pattern battery designed to close each of these vectors, then confirmed the negative. Every pattern returned `total_count: 0` with an empty match list — note that there are **no line numbers to cite for matches, because there are no matches**. The absence is the finding.

### The search battery, layer by layer

**1. Import sites — `find_template_import_sites`** (`string\.Template|from string import|^import string|\bimport string\b`)

The alternation is doing deliberate work. `from string import` is a *prefix* match, so it catches `from string import Template as T` and `from string import *`, not just the canonical form. `\bimport string\b` catches `import string as s` (word boundary holds before the trailing space) and `import string.Template` (boundary holds before the dot); the `^import string` alternative is largely redundant with it. `string\.Template` catches qualified attribute access. **Result: 0 matches.**

**2. Instantiation — `find_template_instantiations`** (`Template\(`)

Catches constructor calls regardless of how the name got bound. Because it's an unanchored substring regex, `MyTemplate(` matches — but note the shape: `class Foo(Template):` (base-class position, paren *before* the name) would **not** match. That's acceptable in context, because subclassing requires naming `Template` in the class header, which requires an import that search 1 catches — or dynamic acquisition that search 4 catches. **Result: 0 matches.**

**3. Usage — `find_substitute_call_sites`** (`substitute\(`)

The behavioral fingerprint of `Template` is `.substitute()` / `.safe_substitute()`. Substring semantics help here: `substitute\(` matches inside `safe_substitute(`, so one pattern covers both methods. It would *not* catch a bare reference like `t.substitute` passed as a callback (no call parens), but with zero instantiations from search 2 there is no receiver to reference. **Result: 0 matches.**

**4. Dynamic access — `find_dynamic_or_aliased_access`** (`importlib|__import__|getattr\(|globals\(\)|locals\(\)|eval\(`)

This is the linchpin and the strongest result. It targets the *mechanisms* by which any dynamic reference could be created, at the point of creation. Zero matches doesn't just mean "no dynamic access to `string.Template`" — it means the searched code contains **no `getattr(`, no `eval(`, no `importlib`, no `__import__`, no `globals()`/`locals()` anywhere at all**. For a codebase of this shape that's plausible: CLAUDE.md's structure section describes plain modules — dataclasses in `reasons/__init__.py`, the `Network` class in `reasons/network.py`, a functional API in `reasons/api.py`, SQLite persistence in `reasons/storage.py` — none of which typically need reflective machinery. It also makes the codebase unusually friendly to exactly this kind of grep-based reasoning. **Result: 0 matches.**

**5. The caveat itself — `find_caveat_documentation`** (`Template|static.analysis|caveat`)

Checks whether the repo mentions `Template`, "static analysis" (the `.` is regex any-char, so it also matches "static-analysis"), or "caveat". Zero matches — corroborated by direct inspection: CLAUDE.md was read essentially in full (99 total lines, lines 1–98 returned) and contains none of those strings. The caveat was never written into the repo; it lived in the analysis conversation. **Result: 0 matches.**

### Interpretation: is the caveat closed?

Within the searched scope, yes. The layers are arranged so any realistic use path must trip at least one:

| Path to usage | Caught by |
|---|---|
| `from string import Template as T` | search 1 (prefix match) |
| `import string` + attribute access | search 1 |
| Dynamic import (`importlib` / `__import__`) | search 4 |
| Dynamic reference (`getattr` / `eval` / `globals()`) | search 4 |
| Subclassing `class Foo(Template)` | search 1 (the import is unavoidable) |
| Any `.substitute(` / `.safe_substitute(` call | search 3 |

### What the observations don't establish

A negative result is only as strong as its scope, and the observations have real gaps:

1. **Scope is unstated.** No search result records *which files* were searched — no match lists, no paths, no file counts. `list_skills_directory` shows `.claude/skills/` contains exactly one file, `.claude/skills/reasons/SKILL.md`, but its content was never read, so we can't confirm it was in scope or that it's clean. Same question for `tests/`, the `reasons_lib/` shim, and hidden files generally.
2. **Case sensitivity.** The patterns read as case-sensitive regexes; lowercase `template(` would slip past `Template\(`.
3. **Unsearched dynamic vectors:** `exec(`, `compile(`, `sys.modules` manipulation, `vars()`, `setattr`-based rebinding, `__dict__` access.
4. **Third-party code.** The project runs under `uv`; dependencies live outside the repo and are almost certainly outside a repo grep. If the caveat concerns shipped software rather than first-party source, an SBOM-level check is still open.
5. **Adjacent interpolation risk.** `string.Template` is one interpolation mechanism among many. CLAUDE.md's structure flags `reasons/export_markdown.py` (generates beliefs.md), `reasons/import_beliefs.py` (parses markdown), and `reasons/compact.py` (token-budgeted summaries) as the text-heavy modules; zero `Template(` matches means they interpolate some other way (f-strings, `str.join`, etc.), but that mechanism itself hasn't been audited. Similarly, `reasons/storage.py` uses SQLite — parameterized-query discipline is a separate question this battery doesn't touch.

**Bottom line:** the caveat is closed for first-party code under the searched scope — `string.Template` is neither imported (directly or aliased), instantiated, called, nor reachable dynamically, because the dynamic-access mechanisms themselves don't exist in this codebase. What remains is a short, enumerable checklist: confirm scope, grep the missing vectors, read the SKILL.md, and go one level up to the dependency tree if the claim needs to cover third-party code.

## Topics to Explore

- [file] `.claude/skills/reasons/SKILL.md` — The only file in `.claude/skills/`; its content was never read, making it the one repo artifact whose freedom from `Template`/dynamic-access patterns is unverified.
- [file] `reasons/export_markdown.py` — The natural home for string templating (generates beliefs.md output); zero `Template(` matches mean it interpolates some other way — confirm which mechanism and whether it's injection-safe.
- [general] `search-scope-audit` — Establish which paths the five regexes actually covered (tests/, reasons_lib/, hidden files); the negative result's strength is exactly the scope's breadth.
- [general] `residual-dynamic-vectors` — Enumerate and grep the vectors missing from `find_dynamic_or_aliased_access`: `exec(`, `compile(`, `sys.modules`, `vars()`, case-insensitive `template`, and bare `substitute` references without call parens.
- [repo] `git log -S "Template"` — Search history for any past `Template` usage or caveat discussion; establishes whether the caveat originated from a real removal or was purely hypothetical.

## Beliefs

- `template-search-battery-returns-zero` — All five regex searches (import sites, instantiations, substitute call sites, dynamic access, caveat documentation) returned zero matches, so the searched scope contains no `string.Template` import, instantiation, or call site.
- `substitute-pattern-subsumes-safe-substitute` — Because `substitute\(` is an unanchored substring match, the zero result simultaneously rules out both `Template.substitute(` and `Template.safe_substitute(` call sites.
- `codebase-contains-no-dynamic-access-machinery` — The pattern `importlib|__import__|getattr\(|globals\(\)|locals\(\)|eval\(` matched nothing, so the searched code contains no dynamic-import or dynamic-attribute mechanisms at all, not merely none targeting `string.Template`.
- `negative-result-requires-scope-verification` — The observations record no file lists or paths for the searches, so the "no Template usage" conclusion cannot yet be extended to `.claude/skills/reasons/SKILL.md` contents, untracked files, or uv-managed dependencies.
- `dynamic-vector-search-excludes-exec` — The dynamic-access pattern omits `exec(`, `compile(`, `sys.modules`, and `vars()`, so those evasion vectors remain formally unverified even after the battery ran clean.
