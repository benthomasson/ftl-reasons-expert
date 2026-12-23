---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Triangulate `grep` vs `find_symbol` vs file-render when they disagree; decide which is authoritative and why

# Triangulating `grep` vs `find_symbol` vs File-Render

## The core insight: they answer different questions

Before ranking anything, notice that the three tools don't make the same *kind* of claim:

- **`grep`** answers *"which lines of text contain this substring, within some scope?"* — a content query. It knows nothing about Python structure; it matches comments, strings, and docstrings as happily as code. Critically, its **scope is often implicit and unrecorded**.
- **`find_symbol`** answers *"where is this name declared?"* — a structural query backed by parsing. Immune to textual false positives, but blind to anything that isn't a literal declaration site: star re-exports, dynamic bindings, entry-point registrations in `pyproject.toml`.
- **File-render** answers *"what are the actual bytes at file X, lines N–M?"* — direct observation. Most authoritative at a location, but it can't search, and it's usually a window, not the whole file.

Most "disagreements" are category errors — the tools were asked different questions. Triangulation means translating each output back to its real claim before treating them as competing assertions.

## Case 1 — Convergence: locating `ask`

`grep "def ask"` and `find_symbol "ask"` both return exactly one hit: `reasons/ask.py:398`, `def ask(question, db_path="reasons.db", timeout=300, no_synth=False, format=None,`. Two independent methods, same answer → high confidence; no render needed to establish the location.

But note what agreement *doesn't* give you:

1. **Both results are single-line.** The matched line ends in a trailing comma — the signature continues past line 398. Neither tool captures the full logical unit; only a multi-line render would.
2. **The render we have is silent on line 398.** `read_reasons_ask_head` covers lines 1–80 of 585. It corroborates the module's purpose (FTS5 retrieval + LLM synthesis with a tool loop, per the docstring and `ASK_PROMPT`) and makes line 398 *plausible* (398 < 585), but it doesn't contain the definition. **Agreement between two independent tools is what licenses trusting a location you haven't rendered.**

## Case 2 — Genuine disagreement: `reasons_lib` "doesn't exist" per grep

This is the sharpest conflict in the observations:

- `grep "reasons_lib"`: **0 matches**.
- Render of `reasons_lib/ask.py`: the file exists — 3 lines, `from reasons.ask import *  # noqa: F401,F403` (line 1).
- Render of `pyproject.toml:30`: `packages = ["reasons", "reasons_lib"]` — the literal string sits right there.
- Render of CLAUDE.md: contains the string multiple times ("aliased as reasons_lib for backwards compat").

The string demonstrably appears in at least two rendered files, so **grep's zero is a fact about its scope, not about the repo**. The observations don't record what paths/globs that grep covered — a genuine gap. The most charitable reconciliation: the grep was scoped to the `reasons/` package, and the true finding is architectural — *nothing inside `reasons/` imports `reasons_lib`*. The dependency arrow points one way: shim → core, never core → shim.

**Verdict: renders are authoritative.** And the practical consequence matters — you cannot delete `reasons_lib/` on grep evidence. It ships (`pyproject.toml:30` declares it as a package at v0.59.0), and its consumers are *external*: callers outside the repo may still `import reasons_lib`. A repo-scoped grep is structurally incapable of seeing them.

One more subtlety: even a repo-wide *content* grep would miss `reasons_lib/ask.py` itself — the package name lives in the **path**, and the file's content (`from reasons.ask import *`) never mentions it. Existence-by-path can only be established by listing or rendering.

## Case 3 — `find_symbol`'s blind spot: the re-export shim

`find_symbol "ask"` reports one definition. But the name `ask` is *also* provided by `reasons_lib/ask.py:1` via star re-export, and it's importable because pyproject ships the package. If your question was "from where can I import `ask`?", `find_symbol` under-reports by design — there's no `def` in the shim. `grep "def ask"` has the identical blind spot. The correct probe for shims is `grep "import \*"` or rendering the package's `__init__.py`.

## Case 4 — Docs vs code: CLAUDE.md is stale

CLAUDE.md's Project Structure lists ten modules in `reasons/` — and omits `ask.py` (585 lines!), `llm.py` (imported in the `ask.py` head: `from .llm import invoke_model`), and `mcp_server.py` (declared as an entry point at `pyproject.toml:27`: `reasons-mcp = "reasons.mcp_server:main"`). Here pyproject.toml and the file render *agree with each other* while CLAUDE.md disagrees. **Code artifacts win**: CLAUDE.md describes a repo older than v0.59.0. But the doc isn't worthless — the drift is the signal. It tells you the ask/LLM/MCP layers grew without guidance being updated.

## The authority ranking

For contested claims about *what the code is right now*:

1. **File-render** — direct observation. Failure modes: truncation (the schema makes this visible — check `start_line`/`lines_returned`/`total_lines`: the ask head is 80 of 585 lines, the shim render is 2 of 3), staleness if cached, and selection bias (you must already know where to look).
2. **`find_symbol`** — precise for declarations; blind to re-exports and non-code registrations; potentially index-stale.
3. **`grep`** — exhaustive *within a scope that is often unrecorded*; zero-results are ambiguous between "absent" and "wrong scope"; false positives on comments/strings.
4. **Docs (CLAUDE.md, `.claude/skills/reasons/SKILL.md`)** — descriptions, not observations. Rank last as fact, first as intent.

The ranking inverts per domain: for "where does this pattern appear anywhere?", only grep (with a known scope) can answer — renders can't search. For "where is this declared without docstring false positives?", `find_symbol` beats grep. The absolute rules are only two:

- **When tools genuinely compete on the same proposition, the render of the disputed location is the tie-breaker — bytes on disk win.**
- **Convergence across independent tools lets you skip the render; divergence forces one.**

## What these observations can't settle

- **The grep's scope** for `reasons_lib` is unrecorded, so "0 matches" is currently uninterpretable. A grep observation should always carry paths/globs/exclusions — without them, a zero count is meaningless.
- **No render of `reasons/ask.py` around line 398** — the full signature (past the trailing comma) is unverified.
- **`reasons_lib/__init__.py` is unrendered** — we don't know whether the shim re-exports the whole API or `ask.py` is the only shimmed module.
- **Freshness of grep/find_symbol** — if either is index-backed, cited line numbers could lag the working tree; cross-check cited lines against render `total_lines` to detect it.

## Topics to Explore

- [function] `reasons/ask.py:ask` — Render lines ~390–450 to capture the full multi-line signature (the grep match ends mid-parameter-list with a trailing comma) and the FTS5 + LLM tool loop it drives; the current render stops at line 80 of 585.
- [file] `reasons_lib/__init__.py` — Determine whether the shim re-exports the entire `reasons` API or `ask.py` is the only shimmed module; star re-exports are invisible to `find_symbol`, so a render is the only reliable probe.
- [general] `grep-scope-contract` — The zero-match `reasons_lib` grep has no recorded scope; establish what paths/globs/exclusions a grep observation must report before a zero count can mean absence rather than wrong scope.
- [file] `.claude/skills/reasons/SKILL.md` — The only other guidance artifact observed; check whether it also omits `ask.py`/`llm.py`/`mcp_server.py` and quantify doc drift across guidance layers.
- [repo] `module-inventory-vs-claude-md` — Enumerate the actual contents of `reasons/` and `reasons_lib/` and diff against CLAUDE.md's structure list to measure documentation staleness at v0.59.0.

## Beliefs

- `reasons-lib-ask-reexports-reasons-ask` — `reasons_lib/ask.py` consists solely of `from reasons.ask import *`, so it re-exports rather than defines `ask`, making it invisible to `"def ask"` greps and definition-based symbol lookups by construction.
- `pyproject-ships-reasons-lib` — `pyproject.toml:30` declares `packages = ["reasons", "reasons_lib"]`, so the zero-reference shim still ships in the v0.59.0 distribution and cannot be deleted on internal grep evidence alone.
- `ask-has-single-declaration-site` — `grep "def ask"` and `find_symbol "ask"` converge on exactly one declaration, `reasons/ask.py:398`; the `reasons_lib` shim provides the name only via star re-export.
- `ask-signature-continues-past-line-398` — The matched definition line ends with `format=None,` (a trailing comma), so `ask`'s parameter list spans multiple lines and no single-line search result captures the full signature.
- `claude-md-lags-code-at-v0-59` — CLAUDE.md's project structure omits `ask.py`, `llm.py`, and `mcp_server.py`, all of which exist per `pyproject.toml:27` (`reasons-mcp` entry point) and `reasons/ask.py`'s `from .llm import invoke_model` import.
