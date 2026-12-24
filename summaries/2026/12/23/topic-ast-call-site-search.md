---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Build an AST-based search over test files to find actual keyword arguments named `project`, `tenant`, `workspace`, or `scope`.

# AST-based tenancy-kwarg search over tests — what we're building, and what the codebase already tells us

**The task in one sentence:** write a small static-analysis module that parses every Python test file with the `ast` module and reports *only genuine keyword arguments* named `project`, `tenant`, `workspace`, or `scope` — i.e. `f(scope=...)` at a call site — with file and line, deliberately excluding everything a regex would wrongly flag.

## What the three empty greps establish

All three searches came back with zero matches, and each zero is informative:

1. **`find_existing_ast_usage` (0 matches)** — the repo contains no `import ast`, no `ast.parse`, no `ast.walk` anywhere. There is no existing static-analysis helper to extend. This module is greenfield code, and the only precedents for its shape are the two existing checkers.
2. **`find_tenancy_terms_usage` (0 matches)** — the words `tenant` and `workspace` do not occur at all in the searched scope. Whatever motivated those two names, it isn't this codebase.
3. **`grep_test_kwarg_usage` (0 matches)** — even the naive regex `(project|tenant|workspace|scope)\s*=` finds nothing in the test files. Two consequences:
   - The **expected output of the finished tool on the current tree is zero hits**. If it reports anything today, that's a bug in the tool.
   - The regex and the AST tool happen to agree *today* — which is exactly why the AST version is worth building. A regex's zero only means "no matching substrings"; it says nothing about precision. The AST tool's zero is a traversable proof: "no call site in the suite passes any of these kwargs," with every other occurrence of `project`/`scope` classified as an assignment, a default, a string, or a comparison.

This fits the repo's whole theme, by the way: `reasons/check_quotes.py` verifies that quotations in beliefs stand in their sources, and `reasons/check_stale.py` verifies sources haven't changed. A third checker that mechanically settles a claim about test files — "tests do (or don't) use tenancy kwargs" — is the same pattern applied to code instead of text.

## Why AST, not a better regex

The regex matches all of these; the AST search matches only the last:

| Source text | regex hits | `ast.keyword` hits | What it actually is |
|---|---|---|---|
| `scope = "x"` | ✔ | ✘ | `ast.Assign` |
| `def f(scope=None):` | ✔ | ✘ | `ast.arguments` default |
| `assert scope == x` | ✔ | ✘ | `ast.Compare` |
| `s = "tenant=2"` | ✔ | ✘ | `ast.Constant` |
| `f(scope=x)` | ✔ | ✔ | real kwarg |

The relationship also runs the other way: `f(**{"scope": v})` contains no `scope=` substring, so the regex *misses* it, while an AST pass can see the dict-literal keys inside the `**` unpacking. The AST tool is both more precise and more complete.

## Where it lives and what it should look like

The house style is set by two modules:

- `reasons/check_quotes.py` — a module docstring (lines 1–35) that *specifies* the semantics: pairing rules, matching rules, and a closed status vocabulary (`FOUND`, `FOUND ELSEWHERE`, `MISSING`, `UNRESOLVED`, declared as module constants right after the import block at lines ~37–45). Then small, pure, defensive helpers — `extract_quotations`, `parse_line_range` (returns `None` on malformed input rather than raising), `CollapsedText`.
- `reasons/check_stale.py` — the same shape: `hash_file`, `parse_pinned_lines` (`None` on malformed `"start-end"`), `locate_pinned_lines` returning `fresh`/`moved`/`changed`, and `resolve_source_path` (~line 139), which resolves `'repo-name/path'` strings via agent repo → `db_dir` → `repos` dict → `~/git/` fallback.

So the new module — call it `reasons/check_tenancy.py` — should follow suit: a docstring defining its statuses (e.g. `FOUND` / `CLEAN` / `UNPARSEABLE`, mirroring how `check_quotes.py` uses `UNRESOLVED` for sources it can't resolve), a constants block with the four names, and pure per-file functions. One deliberate deviation: both existing checkers take a `Network` as their subject (`check_stale(network, ...)`), but this tool's subject is a *directory of files*. Keep the walk local-first; `resolve_source_path` can stay as an optional hook if the audit ever needs to reach test files in other repos.

## The core algorithm

```python
import ast
from pathlib import Path

TENANCY_KWARGS = frozenset({"project", "tenant", "workspace", "scope"})

def find_tenancy_kwargs(path: Path) -> list[dict]:
    tree = ast.parse(path.read_text(encoding="utf-8"), filename=str(path))
    hits = []
    for node in ast.walk(tree):
        if not isinstance(node, ast.Call):
            continue
        for kw in node.keywords:
            if kw.arg in TENANCY_KWARGS:
                hits.append({"file": str(path), "line": kw.lineno,
                             "kwarg": kw.arg, "call": ast.unparse(node.func)})
            elif kw.arg is None and isinstance(kw.value, ast.Dict):
                for key in kw.value.keys:            # f(**{"scope": ...})
                    if (isinstance(key, ast.Constant) and isinstance(key.value, str)
                            and key.value in TENANCY_KWARGS):
                        hits.append({"file": str(path), "line": key.lineno,
                                     "kwarg": key.value, "call": ast.unparse(node.func)})
    return hits
```

Notes on the sketch:

- `kw.arg is None` is how `**expr` appears; with a dict literal we can still see the keys. With a name (`**kwargs`) we can't — that's the honest static limit, and the docstring should say so, the same way `check_quotes.py` documents that an unclosed opening mark "is ignored".
- `kw.lineno` and `ast.unparse` need Python ≥ 3.9 — safe here, because the codebase already requires ≥ 3.10: `check_quotes.py:parse_line_range` uses `str | None` annotations with no `from __future__ import annotations` in its import block, which is a `TypeError` at import time on 3.9.
- Include `ast.unparse(node.func)` in each record. `scope` and `project` are ordinary words; `reset(scope="session")` is a *real* kwarg that may not be a *tenancy* kwarg. The callee string is what lets a human adjudicate.
- Sort hits by line at the end — `ast.walk` yields roughly breadth-first, not source order.

Decisions to write down in the docstring:

- **Fixture parameters are excluded.** `def test_foo(project)` is an `ast.arguments` entry, not an `ast.keyword`. The task says "keyword arguments", so exclude them — but document it, because pytest fixtures *are* named dependencies and a reader may expect them.
- **The suite's real tenancy mechanism is invisible to this search, correctly.** `tests/conftest.py:pg_api` isolates PostgreSQL tests by passing a fresh UUID `domain_id` *positionally* to `PgApi(conninfo, domain_id)` (line 58) and cleaning the `rms_*` tables afterwards (lines 64–68). None of the four audited names appear anywhere.
- **Decorators:** `@pytest.mark.parametrize("project", [...])` passes `"project"` positionally — correctly invisible; `parametrize(argnames="project", ...)` would be a keyword — correctly caught.
- **Case-sensitive match:** `Project=` is not `project=`.
- **Unparseable files** become a status, not a crash (try/except `SyntaxError`), matching the defensive style of `parse_pinned_lines`.
- (Minor: calls inside f-string interpolations only appear in the AST on Python 3.12+, per PEP 701 — worth a one-line caveat.)

## Testing it — under conftest's constraints

The real corpus is empty (observation 3), so the tool's own tests must use **synthetic files in pytest's `tmp_path`**: positives like `api.list_nodes(scope="x")` and `f(**{"tenant": 1})`, and negatives the regex would have flagged (`project = 1`, `def f(scope=None):`, `s = "tenant=2"`). This isn't optional style — `tests/conftest.py` lines 13–15 state "A test must write into its temporary directory, never into the checkout," and `pytest_sessionfinish` (lines 30–41) fails the entire session with `ExitCode.TESTS_FAILED` if any new entry appears in the repo root. A cheap and valuable addition: a meta-test that runs the tool over the repo's own `tests/` and asserts zero, as a regression gate.

## What the observations leave open

- **The tails of both checkers.** We've seen only the first ~200 lines of each: `check_quotes.py` lines ~200–417 (`CollapsedText.find`, the top-level driver) and `check_stale.py` lines ~200–765 (the rest of `check_stale`, any CLI/`__main__` wiring). How a checker is *invoked and reports* is unknown, and the new module should match it.
- **The tests directory itself.** Only `tests/conftest.py` was read; we don't know which `test_*.py` files the walker will traverse.
- **Why these four names.** `tenant` and `workspace` appear nowhere in the code. They presumably come from a claim outside the observed files — perhaps a belief in the network, or `.claude/skills/reasons/SKILL.md` — and knowing that decides whether the tool walks local `tests/` or resolves cross-repo sources.
- **`reasons/network.py` and `reasons/pg.py` are unseen** — relevant if checker results are written back into the network.

---

## Topics to Explore

- [file] `reasons/check_quotes.py` — The unread tail (lines ~200–417) holds `CollapsedText.find` and the top-level driver that turns statuses into a report; it's the template for the new checker's output contract.
- [file] `reasons/check_stale.py` — Lines ~200–765 contain the rest of `check_stale()` and any CLI/entry-point wiring; this determines how checkers are invoked and how the new module should be run.
- [function] `tests/conftest.py:pg_api` — The suite's actual tenancy mechanism (unique positional `domain_id`, per-table cleanup of the `rms_*` tables); explains why the kwarg audit's expected result is empty and what pattern a tenancy API would displace.
- [general] `ast-keyword-vs-parameter-semantics` — The mechanics of `ast.keyword.arg` (`None` means `**` unpacking), `ast.arguments` for parameters/defaults, and keyword-node line numbers — the technical core of the search.
- [file] `.claude/skills/reasons/SKILL.md` — The repo's documented conventions for extending `reasons/`; likely records where the four tenancy names come from and how new check modules are expected to be added.

## Beliefs

- `reasons-has-no-ast-usage` — The repo contains zero occurrences of `import ast` or `ast.parse`/`ast.walk`/`ast.iter_child_nodes`; the tenancy-kwarg search will be its first AST-based module.
- `tests-contain-no-tenancy-kwarg-text` — No test file contains text matching `(project|tenant|workspace|scope)\s*=`, so a correct AST search must report zero keyword arguments on the current tree.
- `pgapi-tenancy-is-positional-domain-id` — PostgreSQL test isolation passes a fresh UUID `domain_id` as the second positional argument to `PgApi(conninfo, domain_id)` in `tests/conftest.py` (line 58), not via any of the four audited kwargs.
- `conftest-fails-sessions-that-dirty-repo-root` — `pytest_sessionfinish` (tests/conftest.py lines 30–41) fails the whole session with `ExitCode.TESTS_FAILED` when new entries appear in the repository root, so the search tool and its tests may write only to stdout or temp directories.
- `checkers-define-status-vocabularies` — Both checkers document a closed status vocabulary in their module docstrings (`FOUND`/`FOUND ELSEWHERE`/`MISSING`/`UNRESOLVED` in check_quotes.py lines 30–35; `fresh`/`moved`/`changed` in check_stale.py's `locate_pinned_lines`), a convention the new checker should mirror.
