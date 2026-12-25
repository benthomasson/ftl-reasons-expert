---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Extend the scan from method *names* to parameter *names* (`ast.arguments`), since `_pg_dispatch` forwards `**kwargs` and name-only checks miss signature drift.

# Extending the dispatch scan from method names to parameter names

**Short version:** `_pg_dispatch` (reasons/api.py:184) is a string-keyed, `**kwargs`-forwarding bridge to `PgApi`, and 29 call sites depend on it. A scan that only verifies the method-name strings exist on `PgApi` catches deletions and typos but is structurally blind to signature drift — renamed parameters, newly required parameters, positional-only parameters. The fix is to read each target method's `ast.arguments` and compare it against the keyword names each call site forwards.

**One thing to know up front:** the observations never located the scanner itself. The search for `ast.(parse|walk|FunctionDef|AsyncFunctionDef|arg)` returned **zero matches** — nothing in the gathered files uses the `ast` module at all. So what follows reconstructs the design from the dispatch pattern and its tests, and the end of this explanation lists exactly what's missing.

## 1. The seam: a dynamic dispatcher with no static linkage

```python
def _pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs):   # reasons/api.py:184
```

Every call site follows the same shape — method name as a string literal in third position, payload as keywords on continuation lines:

```python
return _pg_dispatch(pg_conninfo, domain_id, "add_node",    # api.py:315
                    node_id=..., text=..., ...)            # not captured in the observations
```

The 29 call sites (api.py lines 204–1893) dispatch to 29 distinct `PgApi` methods: `init_db`, `ensure_namespace`, `list_namespaces`, `add_node`, `add_justification`, `retract_node`, `what_if_retract`, `what_if_assert`, `what_if_supersede`, `assert_node`, `propagate`, `get_status`, `get_stats`, `show_node`, `explain_node`, `trace_assumptions`, `trace_access_tags`, `find_culprits`, `convert_to_premise`, `remove_justification`, `summarize`, `supersede`, `set_metadata`, `challenge`, `defend`, `add_nogood`, `get_belief_set`, `get_log`, `export_network`.

The forwarding is verbatim, per `TestPgDispatch.test_dispatch_passes_kwargs` in tests/test_pg_dispatch.py:

```python
result = _pg_dispatch("postgresql://...", "proj-1", "show_node", node_id="a")
...
mock_pg.show_node.assert_called_once_with(node_id="a")
```

So `_pg_dispatch` is effectively `getattr(PgApi(conninfo, domain_id), method_name)(**kwargs)`. The method name is *data*, the kwargs are the *payload*, and nothing in api.py statically references `reasons/pg.py`.

Why the seam exists: api.py presents one public surface over two backends (sqlite `Network` vs. PG `PgApi`). Which one you get is decided in `reasons/cli.py:_backend_kwargs` — the default is `{"db_path": "reasons.db"}`; `pg_conninfo`/`domain_id` only appear with `--pg` or `REASONS_PG_CONNINFO` (see `TestBackendKwargs`). Remember that: it's why drift escapes ordinary CI.

## 2. What a name-only scan catches — and what slips through

A name-only scan answers: *does `PgApi` have an attribute named by each string literal?* That catches typos and method renames/removals. It misses **signature drift**: the method still exists, the name check stays green, but its parameter list changed so the forwarded kwargs no longer fit.

Concretely, from the visible portion of reasons/pg.py:

```python
def add_node(self, node_id, text, sl="", cp="", unless="", label="",
             source="", source_url="", access_tags=None,
             namespace=None, example=None):
```

Now suppose pg.py renames `unless` → `unless_antecedents`:

1. **SQLite path:** unaffected — different implementation.
2. **Dispatch unit tests:** still green — tests/test_pg_dispatch.py replaces `PgApi` with `MagicMock`, and a MagicMock accepts any kwargs.
3. **Name scan:** still green — `"add_node"` exists.
4. **A `--pg` user runs the add command:** `TypeError: add_node() got an unexpected keyword argument 'unless'` — at runtime, in production, on that one command.

The quieter variant is worse: a new *defaulted* parameter added to a `PgApi` method that no call site forwards — no error anywhere, the two backends just silently diverge in behavior.

The root cause is visible in `_pg_dispatch`'s own signature: its `ast.arguments` holds three named parameters and a `kwarg` (`**kwargs`) and nothing else. The parameter names at each call site are load-bearing protocol data, and the only place their contract is written down is pg.py's method signatures. A scan that stops at method names validates the part of the protocol that changes *least* and ignores the part that changes *most*.

## 3. What the extension does, mechanically

**Call side** — parse reasons/api.py and find every dispatch call:

```python
tree = ast.parse(Path("reasons/api.py").read_text())
for call in ast.walk(tree):
    if (isinstance(call, ast.Call)
            and isinstance(call.func, ast.Name)
            and call.func.id == "_pg_dispatch"):
        method = call.args[2].value                    # ast.Constant str — what the name scan reads
        forwarded = [kw.arg for kw in call.keywords]   # kw.arg is None for **expansion
```

**Target side** — parse reasons/pg.py and map each method to its `ast.arguments`:

```python
pg_tree = ast.parse(Path("reasons/pg.py").read_text())
for cls in (n for n in ast.walk(pg_tree) if isinstance(n, ast.ClassDef)):
    if cls.name == "PgApi":
        signatures = {fn.name: fn.args                       # the ast.arguments node
                      for fn in cls.body
                      if isinstance(fn, (ast.FunctionDef, ast.AsyncFunctionDef))}
```

Then compare `forwarded` against `signatures[method]`:

| `ast.arguments` field | Rule the scan enforces |
|---|---|
| `args` | accepted-by-keyword set (minus `self`) |
| `posonlyargs` | a forwarded name matching these is a *guaranteed* TypeError — `**kwargs` cannot fill a positional-only slot |
| `kwonlyargs` | part of the accepted set |
| `defaults` | aligns to the tail of `posonlyargs + args`; params before that alignment are **required** and must appear in `forwarded` |
| `kw_defaults` | aligns 1:1 with `kwonlyargs`; `None` entries are required |
| `vararg` (`*args`) | irrelevant to keyword passing |
| `kwarg` (`**kwargs`) | if the target itself takes `**kwargs`, extra forwarded names can't be validated — downgrade to informational |

This newly catches two failure classes:

- **Forwarded-but-unaccepted** — a kwarg at a call site with no matching parameter and no target `**kwargs` (the `unless` rename above).
- **Required-but-not-forwarded** — a target parameter with no default that the call site never sends. This matters for the zero-kwarg call sites: `"list_namespaces"` (api.py:252), `"propagate"` (776), `"get_stats"` (881), `"get_belief_set"` (1864) — the name scan says nothing about whether those methods grew required parameters.

One subtlety the scan must respect: the api-level wrapper's parameters are **not** the PgApi method's parameters. `import_json` reads a file and dispatches `data=`; `import_agent` dispatches `agent_name=`/`claims=` (see `TestImportJsonDispatch`: `mock_pg.import_json.assert_called_once_with(data=data)`). So the comparison anchors on the `_pg_dispatch` `ast.Call` node — its third argument and its `keywords` — not on the surrounding `def`.

Two more reasons `ast` (rather than `inspect.signature`) fits here: the scan works from source text with nothing imported, which matters because psycopg is an optional dependency (pg.py wraps `import psycopg` in try/except; only `PgApi.__init__` calls `_require_psycopg()`). And it matches the repo's stated checker philosophy in check_quotes.py: *"A literal check, with no model."* Note also that every observed call is multi-line (each gathered line ends in a comma) and the call-site search reported 58 raw matches while listing 30 — a nice demonstration of why text matching is the wrong tool and structural parsing is the right one.

## 4. What the observations don't show

Being straight about the gaps:

1. **The scan itself wasn't found.** Zero matches for `ast.(parse|walk|FunctionDef|arg)`. Either the current name-only check is regex/string-based, lives in a file that wasn't gathered (CI script, a test outside the searched scope), or it doesn't exist yet and the sentence is a work order. The two scanners that *were* gathered — check_quotes.py and check_stale.py — validate belief quotations and source-file hashes; they are not the scan in question.
2. **The forwarded kwargs aren't visible.** Every gathered call-site line ends with a comma; the actual keyword names sit on continuation lines that weren't captured. An AST walk would extract them mechanically, but they're needed to write or verify the check.
3. **Only 4 of 29 target signatures are known.** pg.py is 3,738 lines and the observations cover the first 400: `init_db`, `add_node`, `add_justification`, `retract_node` (plus the private `_add_node_raw`, which is *not* dispatched). The other ~25 signatures are exactly what the scan needs.
4. **`_pg_dispatch`'s own body** (api.py:184ff) wasn't read. The tests strongly imply verbatim getattr-forwarding, but if it special-cases any methods (the import functions are candidates), those call sites need scan exemptions.
5. The 58-vs-30 match discrepancy in the call-site search is unaccounted for — the authoritative call-site count should be re-derived structurally, not from a text search.

## Topics to Explore

- [general] `locate-the-name-scan` — The `ast.(parse|walk|FunctionDef|arg)` search returned zero matches, so the existing method-name check must be found (regex-based test? CI script? unmerged branch?) before it can be extended.
- [function] `reasons/api.py:_pg_dispatch` — Read the body at line 184 to confirm the getattr-plus-`**kwargs` forwarding and spot any special-cased methods that would need scan exemptions.
- [file] `reasons/pg.py` — The unread ~3,300 lines hold ~25 of the 29 dispatched `PgApi` signatures the extended scan must validate.
- [file] `tests/test_pg_dispatch.py` — Shows why MagicMock-based dispatch tests are blind to signature drift, and where an AST-based scan test would sit alongside them.
- [general] `ast-arguments-anatomy` — The fields of `ast.arguments` (posonlyargs, args, vararg, kwonlyargs, kw_defaults, kwarg, defaults) and which drift rule each one encodes.

## Beliefs

- `pg-dispatch-forwards-kwargs` — `_pg_dispatch` (reasons/api.py:184) forwards its `**kwargs` verbatim to the `PgApi` method named by its third argument, per `mock_pg.show_node.assert_called_once_with(node_id="a")` in tests/test_pg_dispatch.py.
- `api-dispatches-29-pgapi-methods` — reasons/api.py contains 29 `_pg_dispatch` call sites (lines 204–1893), each passing a distinct `PgApi` method name as a string-literal third argument.
- `dispatch-tests-mask-signature-drift` — tests/test_pg_dispatch.py replaces `reasons.pg.PgApi` with MagicMock, which accepts any keyword arguments, so those tests pass regardless of real `PgApi` signatures.
- `pg-backend-is-opt-in` — `reasons/cli.py:_backend_kwargs` returns `{"db_path": ...}` by default and includes `pg_conninfo`/`domain_id` only when `--pg` or `REASONS_PG_CONNINFO` is set, so dispatch signature failures surface only in opted-in PG deployments.
- `scanned-code-has-no-ast-usage` — The codebase search for `ast.(parse|walk|FunctionDef|AsyncFunctionDef|arg)` returned zero matches, so the "name-only scan" referenced by this task is not present in the gathered files.
