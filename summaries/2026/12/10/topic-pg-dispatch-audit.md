---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Build an AST-based comparison of dispatch method names in `reasons/api.py` against `PgApi` method definitions in `reasons/pg.py`.

# Building an AST-based dispatch/method checker

## Goal

Catch, at CI time, any `_pg_dispatch(..., "<method_name>", ...)` call in `reasons/api.py` that names a method which does not exist on `PgApi` in `reasons/pg.py` (and, symmetrically, report `PgApi` methods that no dispatch call ever reaches).

Because `_pg_dispatch` does a runtime `getattr(pg, method_name)(**kwargs)` (`reasons/api.py`, function `_pg_dispatch`, inside the first 500 lines shown), a mismatch silently type-checks and only fails when that code path is executed against PostgreSQL. An AST scan turns that into a static, deterministic guard.

## Where the data lives

- **Dispatch surface** — `reasons/api.py` defines `_pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)`. It does:
  ```python
  from .pg import PgApi
  with PgApi(pg_conninfo, domain_id) as pg:
      return getattr(pg, method_name)(**kwargs)
  ```
  Every PostgreSQL-facing API function (e.g. `init_db`, `ensure_namespace`, `list_namespaces`, `add_node`, `add_justification`, `retract_node` in the visible first 500 lines) calls this helper with a **string literal** as the third positional argument. That is exactly what the AST scan should extract.

- **Target surface** — `reasons/pg.py:98` is `class PgApi:`. The visible first 400 lines already show `init_db`, `add_node`, `add_justification`, `retract_node`, plus internal helpers (`_add_node_raw`, `_compute_truth`, `_parse_justifications`, `_validate_refs`, `_inherit_access_tags`, `_propagate`, `_log`) and dunders. The class has no explicit base class in the shown portion, so no MRO resolution is required — methods are those directly in the class body.

- **Test coverage** — `tests/test_pg_dispatch.py` mocks `PgApi` and asserts calls to `get_status`, `show_node`, `import_json`, `import_beliefs`, `import_agent` (and imports top-level functions such as `export_markdown`, `sync_agent`, `hash_sources`, `check_stale`, `lookup`, `add_repo`, `list_repos`, `list_negative`, which all dispatch through `_pg_dispatch` in the unshown 6200 lines). These are the names the scan must catch in the file, not in the tests.

## Plan

### 1. Extract dispatch method names from `reasons/api.py`

Walk the whole module AST and collect every `Call` node whose `func` is a `Name` with `id == "_pg_dispatch"`.

```python
import ast

def dispatch_calls(api_path):
    src = open(api_path, encoding="utf-8").read()
    tree = ast.parse(src, filename=api_path)
    found = {}          # name -> first lineno
    dynamic = []        # non-literal method_name args
    for node in ast.walk(tree):
        if not isinstance(node, ast.Call):
            continue
        f = node.func
        if not (isinstance(f, ast.Name) and f.id == "_pg_dispatch"):
            continue
        kw = {k.arg: k.value for k in node.keywords if k.arg}
        arg = node.args[2] if len(node.args) >= 3 else kw.get("method_name")
        if isinstance(arg, ast.Constant) and isinstance(arg.value, str):
            found.setdefault(arg.value, node.lineno)
        else:
            dynamic.append((node.lineno, ast.unparse(arg) if arg else "<missing>"))
    return found, dynamic
```

Notes on robustness:

- The third positional arg corresponds to `method_name` in `_pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)`. Match by position, but also accept `method_name=` in case any caller switches to keyword form.
- Do **not** call `ast.literal_eval` on the whole call; just inspect that one argument so that a `pg_conninfo` variable in the first slot doesn't break the scan.
- Anything the caller passes as a variable (e.g. `_pg_dispatch(..., fn_name)`) must **not** be silently dropped — record it in the `dynamic` list and fail/report on it, because it defeats static checking. This is the main class of false negatives.

### 2. Extract method definitions from `PgApi` in `reasons/pg.py`

```python
def pgapi_methods(pg_path, class_name="PgApi"):
    tree = ast.parse(open(pg_path, encoding="utf-8").read(),
                     filename=pg_path)
    for node in tree.body:
        if isinstance(node, ast.ClassDef) and node.name == class_name:
            out = {}
            for item in node.body:
                if isinstance(item, (ast.FunctionDef, ast.AsyncFunctionDef)):
                    out[item.name] = item.lineno
            return out
    return {}
```

Filter that result before comparison:

- Drop dunders (`__init__`, `__enter__`, `__exit__`).
- Tag (but keep) `_`-prefixed helpers (`_add_node_raw`, `_compute_truth`, `_parse_justifications`, `_validate_refs`, `_inherit_access_tags`, `_propagate`, `_log`). They are real attributes but callers should not dispatch to them; treat them as private and skip them from the "missing" set, or report separately.
- Include `close` and `init_db` even though they are also used via `__enter__`/`__exit__` — they are legitimate dispatch targets in the current tests.
- Because `PgApi` has no base class in the shown code, MRO traversal is unnecessary. If a base is later added, walk `node.bases`.

### 3. Compare and report

```python
api, dynamic = dispatch_calls("reasons/api.py")
pg = pgapi_methods("reasons/pg.py")

public_pg = {k: v for k, v in pg.items()
             if not k.startswith("_") and not (k.startswith("__") and k.endswith("__"))}

missing_in_pg   = {k: api[k] for k in api if k not in public_pg}
unused_in_api   = {k: public_pg[k] for k in public_pg if k not in api}
```

- **`missing_in_pg`** — real bugs: the dispatch string in `api.py` would raise `AttributeError` on a real `PgApi` instance. Report `file:line → method_name`. The test file only exercises a handful of these; e.g. `get_status` and `show_node` are only proven by tests, not by the API module surface — the scan would confirm they exist in `pg.py` when the full file is walked.
- **`unused_in_api`** — dead surface in `PgApi` from the SQLite-dispatch perspective. Likely candidates are helper methods used only inside other `PgApi` methods (e.g. `_add_node_raw` if not pre-filtered) and any newer methods not yet wired up. Report but do not fail CI on this by default; some methods may be intentionally used only by tests or by `reasons/cli.py`.
- **`dynamic`** — must be non-empty in violation: if any dispatch call does not carry a string literal here, print `api.py:<lineno>` and exit non-zero, because the comparison is not provably complete. This is the single most important guardrail.

### 4. Wire it into CI

- Put the scan in a small module, e.g. `tools/check_pg_dispatch.py`, with `main()` that exits `1` if `missing_in_pg` is non-empty or `dynamic` is non-empty.
- Add a pytest wrapper in `tests/test_pg_dispatch.py` so it runs with the rest of the suite:
  ```python
  def test_pgapi_covers_all_dispatched_methods():
      from tools.check_pg_dispatch import build_diff
      diff = build_diff("reasons/api.py", "reasons/pg.py")
      assert diff.missing_in_pg == {}
      assert diff.dynamic == []
  ```
- This complements, and does not replace, `TestPgDispatch` (which proves kwargs forwarding at runtime) — the AST check covers names that unit tests never touch.

### 5. Assumptions and failure modes worth knowing

- **Name-only comparison does not catch signature drift.** `_pg_dispatch` forwards `**kwargs`, so an `add_node(..., example=...)` call would still break if `PgApi.add_node` stopped accepting `example`. Extending the scan to compare `ast.arguments` (positional + keyword-only names) between each dispatch's `kwargs` keys and each method's `args`/`kwonlyargs` catches that. Recommended as a second pass.
- **Aliased dispatch targets are invisible.** If `api.py` ever does `method_name = "add_node"; _pg_dispatch(..., method_name)`, the literal scan misses it. That's why treating non-literals as hard errors is the right default.
- **Cross-file aliasing.** If `_pg_dispatch` is re-exported or imported elsewhere (e.g. from `reasons/cli.py`), a scan of `api.py` alone under-counts. Walk `reasons/` broadly if the dispatch helper is used outside `api.py`.
- **No base class today, but design for it.** Once `PgApi` inherits (or is monkey-patched in tests with extra methods), name-set comparison must resolve the MRO; the current single-class walk is correct only for the class as observed at line 98.

## What the observations do not yet give us

- The **first 500 of 6702 lines** of `api.py` and the **first 400 of 3738 lines** of `pg.py` are visible. The full dispatched-method set and the full `PgApi` method set are therefore incomplete; the real diff must be computed by reading both files to EOF.
- `grep_dispatch_in_api` and `grep_pgapi_definitions` returned `total_count: 0`, which contradicts `_pg_dispatch` being present in the shown source and `class PgApi:` being found by the symbol finder. The grep patterns likely need to be re-run — either the tool escaped `|` incorrectly or was scoped to a subset. **Do not trust those zero counts**; the AST scan is the authoritative source.
- We do not know whether any dispatch call passes a **non-literal** third argument, or whether `_pg_dispatch` is used **outside `api.py`** (e.g. `cli.py`). Both must be verified before the check is trusted.

## Topics to Explore

- [file] `reasons/pg.py` — Read the full 3738-line file to obtain every `def` inside `PgApi`, then close the comparison with a complete set rather than the 400-line sample.
- [function] `reasons/api.py:_pg_dispatch` — The single choke point; adding a `logging.debug` or `unittest`-visible counter here makes the AST check observable at test time too.
- [file] `tests/test_pg_dispatch.py` — Shows which dispatch names are already exercised (e.g. `get_status`, `show_node`, `import_json`, `import_beliefs`, `import_agent`) and which are only smoke-tested.
- [general] `signature-comparison` — Extend the scan from method *names* to parameter *names* (`ast.arguments`), since `_pg_dispatch` forwards `**kwargs` and name-only checks miss signature drift.
- [general] `dynamic-dispatch-detection` — Policy for non-literal `method_name` arguments (hard-fail vs. warn); currently uncertain whether any exist.

## Beliefs

- `dispatch-is-centralized-in-_pg_dispatch` — Every PG call from `api.py` is routed through the local helper `_pg_dispatch`, defined in the first 500 lines shown, which wraps `with PgApi(pg_conninfo, domain_id) as pg:`.
- `dispatch-uses-getattr-on-method-name` — `_pg_dispatch` resolves the target via `getattr(pg, method_name)(**kwargs)`, so a missing method fails at runtime with `AttributeError` rather than at import time.
- `pgapi-class-is-at-reasons-pg-py-line-98` — `PgApi` is defined exactly once, at `reasons/pg.py:98`, and has no explicit base class in the observed source, so method discovery is a single-class AST walk.
- `pgapi-has-private-helpers-not-for-dispatch` — `PgApi` contains internal helpers such as `_add_node_raw`, `_compute_truth`, `_parse_justifications`, `_validate_refs`, `_inherit_access_tags`, `_propagate`, and `_log` that are not intended dispatch targets.
- `pgapi-covers-visible-dispatch-sites` — All dispatch names visible in the first 500 lines of `api.py` (`init_db`, `ensure_namespace`, `list_namespaces`, `add_node`, `add_justification`, `retract_node`) also appear as method definitions in the first 400 lines of `pg.py`, so the visible subset is consistent; the unshown remainder is what the check must verify.
- `dispatch-requires-method-existence` — A dispatch string with no matching `PgApi` method produces a runtime `AttributeError` inside `_pg_dispatch`, making the AST comparison a correctness guard, not a stylistic one.
