---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Investigate why `count_test_functions` returned 0 (class-based tests, async tests, or a scan-scope limitation) so the collector command is correct.

# Why `count_test_functions` Returned 0

## TL;DR

The 0 is a **structural false negative, not a bug**: this test suite is entirely class-based. `count_test_functions` evidently counted *module-level* `test_` functions, and there are essentially none to find — all 2,332 `def test_` definitions live inside 482 `Test*` classes as `self`-taking methods. Async tests are definitively ruled out (zero matches), and while the scan-scope hypothesis can't be fully audited, it isn't needed to explain the result. The correct collector command is:

```bash
pytest --collect-only -q          # run from repo root; testpaths handles the path
pytest --collect-only -q | tail -1   # just the "N tests collected" summary line
```

## Hypothesis Verdicts

| Hypothesis | Evidence | Verdict |
|---|---|---|
| Class-based tests | 482 `class Test*` declarations; all 30 sampled `def test_` matches take `self` | ✅ **Confirmed cause** |
| Async tests | 0 matches for `async def test_` | ❌ **Ruled out** |
| Scan-scope limitation | No trace of the scan's implementation or scope | ⚠️ **Unverifiable, but unnecessary as an explanation** |

## 1. `count_test_functions` is not a symbol in this repo

Both the definition lookup and the reference search returned **0 matches**. So `count_test_functions` is not a Python function anywhere in the codebase — it was the *name of a scan step* (a grep or AST query run during the investigation), not code. Its actual pattern and scope therefore can't be audited from the repo; we infer its semantics from what it must have measured. Two implementations both return 0 on this suite:

- A regex anchored to top level (e.g., `^def test_`) — fails because every `def test_` is indented inside a class.
- An AST walk collecting only module-level `FunctionDef` nodes named `test_*` — methods are nested inside `ClassDef` nodes, so a top-level-only walk finds nothing.

Either way, **0 was the correct answer to the wrong question.**

## 2. The confirmed cause: every test is a method of a `Test*` class

- **482 test classes** across `tests/` (e.g., `tests/test_access_tags.py:15 class TestInheritance:`, `tests/test_check_stale.py:98 class TestCheckStale:`).
- **2,332 `def test_` matches** — and every one of the 30 sampled matches is a method, evidenced by the `self` first parameter: `tests/test_access_tags.py:17 def test_derived_inherits_single_parent_tags(self):` sits directly under `class TestInheritance:` at line 15. Even fixture-using tests are methods: `tests/test_access_tags.py:114 def test_tags_persist_through_storage(self, db_path):` and `tests/test_access_tags.py:127 def test_list_nodes_filters_by_access(self, db_path):` (under `class TestVisibleTo:` at line 125).
- The ratio (~4.8 methods per class) is consistent with a uniformly class-organized suite.
- Note the classes declare **no base class** (`class TestInheritance:`, not `class TestInheritance(unittest.TestCase):`). These are plain pytest-style classes, and the use of the `db_path` fixture confirms it — `unittest.TestCase` methods can't take pytest fixtures. So pytest's default collection rules apply: collect `Test*` classes (without `__init__`) and their `test_*` methods.

## 3. Async tests: ruled out

Zero matches for `async def test_` across the suite. This is corroborated by `pyproject.toml`'s test extras — `test = ["pytest", "pytest-cov", "pyyaml"]` — which include no async plugin (e.g., `pytest-asyncio`). Even if `count_test_functions` had ignored `async def`, there would be nothing to miss. **This hypothesis can be closed.**

## 4. Scan-scope: can't be excluded, but isn't needed

We can't verify what paths the `count_test_functions` scan covered, because it left no trace in the repo. Two sub-cases worth noting:

- The sibling scans that *did* return hits were clearly scoped to `tests/`, so if `count_test_functions` shared that scope, the 0 is purely structural.
- A trivially wrong scope is plausible: `pyproject.toml` declares `packages = ["reasons", "reasons_lib"]` — a scanner restricted to packaged code would return 0 regardless of test style.
- One concrete gap: the searches report no scope metadata, and the repo contains `.claude/skills/reasons/SKILL.md`. Whether hidden directories like `.claude/` were included in the `count_test_functions` / `collect-only` reference searches is unknown.

But critically, **the class-based structure alone fully explains a 0** even with a perfectly scoped scan.

## 5. The correct collector command

`pyproject.toml`'s `[tool.pytest.ini_options]` (the file's final lines) sets only `testpaths = ["tests"]` — no `python_files`, `python_classes`, `python_functions`, or `addopts` overrides. So pytest's defaults align exactly with the observed naming (`test_*.py` files, `Test*` classes, `test_*` methods), and:

```bash
pytest --collect-only -q
```

run from the repo root requires **no path argument** and **no special flags** (no async plugin needed). Expect roughly `2332 tests collected`, with two known sources of divergence from the grep count:

1. **Parametrized fixtures** (e.g., `db_path`) — one `def` can expand to several collected tests.
2. **`Test*` classes that define `__init__`** — pytest silently skips these (with a warning). If `--collect-only` reports far fewer than ~2332, that's the first place to look.

Also relevant: `find_collector_command_usages` found **0 matches for "collect-only"** — the repo contains no existing script or doc invoking the collector, consistent with `count_test_functions` having been the previous, wrong-shaped counting attempt. This command is being introduced fresh.

## What the observations can't tell us

- The implementation and scope of the `count_test_functions` scan (no definition, no references).
- Whether *zero* module-level `def test_` exist — only 30 of 2,332 matches were sampled, and all were methods, but the tail wasn't verified. A quick `grep -rn '^def test_' tests/` would close this.
- Whether any `Test*` class defines `__init__` (affects the collected count).
- Whether the greps covered `.claude/` and other hidden paths.

---

## Topics to Explore

- [file] `.claude/skills/reasons/SKILL.md` — The only file in `.claude/skills/reasons/`; check whether it documents (or should document) the collector command, and whether earlier greps skipped hidden directories — the one open scan-scope question.
- [file] `pyproject.toml` — Verify the `[tool.pytest.ini_options]` block has no collection-rule overrides (`python_classes`, `python_functions`, `addopts`) that would change what `--collect-only` counts.
- [file] `tests/test_access_tags.py` — Densest exemplar of the class layout (3 classes, 30 methods); confirm no `Test*` class defines `__init__`, which would make pytest silently skip it.
- [repo] `tests/` — Search for any module-level `def test_` (e.g., `grep -rn '^def test_' tests/`) to confirm the structural explanation covers all 2,332 matches, not just the sampled 30.
- [general] `grep-count-vs-collected-count` — Why the 2,332 `def test_` matches are an approximation: parametrization, skipped classes, and matches in comments/strings all cause divergence from `pytest --collect-only -q` output.

## Beliefs

- `class-based-tests-cause-zero-function-count` — All tests live as methods inside 482 `Test*` classes (e.g., `tests/test_access_tags.py:17` under `class TestInheritance:` at line 15), so any module-level-function counter returns 0 on this suite.
- `count-test-functions-is-not-a-repo-symbol` — `count_test_functions` has 0 definitions and 0 references in the codebase; it names a scan step, and its pattern/scope cannot be audited from the repo.
- `tests-contain-no-async-defs` — `tests/` contains zero `async def test_` definitions, and the pytest test extras include no async plugin, ruling async collection out as a contributor to the 0.
- `pyproject-declares-only-testpaths` — `[tool.pytest.ini_options]` sets `testpaths = ["tests"]` and overrides nothing else, so default pytest collection rules govern and `pytest --collect-only -q` needs no path argument.
- `collect-only-produces-authoritative-count` — `pytest --collect-only -q` from the repo root yields the true test count (~2,332, modulo parametrization and skipped classes), whereas the grep match count is only an approximation.
