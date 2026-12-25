---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Compare optional `api_client` parameters against constructor injection for command-level test seams.

# Optional `api_client` parameters vs. constructor injection for command-level test seams

*(All line numbers below are 0-indexed, matching the read-tool output. `≈` marks positions I counted from the returned excerpts; treat those as accurate to within a couple of lines.)*

## The headline: neither seam exists at the command layer today

Two of the observations are negative results that frame the whole comparison:

- `locate_all_api_client_usages` → **0 matches**. No function in the repo takes an `api_client` parameter.
- `find_docs_mentioning_api_client_pattern` → **0 matches**. It's not a documented convention either.

`find_constructor_injection_candidates` also reported 0 matches for `def __init__`, but that result is demonstrably incomplete: `_Ctx.__init__` is plainly visible inside `_with_network` (`reasons/api.py` ≈ line 121), and `PgApi(conninfo, domain_id)` is constructed at two call sites. Treat that search as scope-limited, not proof of absence. What *is* true is that **no CLI command is a class** — every `cmd_*` function in `reasons/cli.py` is a plain function over an argparse `args` Namespace.

So the question is prospective: *if* we want a command-level test seam, which shape fits this codebase? The observations contain enough evidence to answer.

## What the command layer looks like now

`reasons/cli.py` (4,468 lines) states its contract in the module docstring (lines 0–4): *"Thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output."* The only dependency binding is:

```python
from . import api   # reasons/cli.py, line 14
```

`cmd_add` (≈ lines 41–67) is representative of what a seam would need to isolate:

```python
def cmd_add(args):                                    # ≈ line 41
    access_tags = None
    if getattr(args, "access_tags", None):            # ≈ line 43 — arg massaging
        access_tags = [t.strip() for t in args.access_tags.split(",") if t.strip()]
    try:
        result = api.add_node(                        # ≈ line 46 — hard-wired call
            node_id=args.node_id, ...,
            **_backend_kwargs(args),                  # ≈ line 61 — backend seam
        )
        print(f"Added {result['node_id']} ...")       # ≈ line 63 — formatting
        _warn_multi_premise(...)
    except ValueError as e:
        print(f"Error: {e}", file=sys.stderr)
        sys.exit(1)                                   # ≈ line 67 — error contract
```

A command-level seam would let you test three things without a database: argument massaging, output formatting, and the stderr + `sys.exit(1)` error contract.

**Current seam inventory** (what tests must use today):

1. **Module-attribute monkeypatching.** Because the import is `from . import api` (not `from .api import add_node`), commands resolve `api.add_node` at call time, so `monkeypatch.setattr(reasons.cli, "api", fake)` works. It's a real seam — but implicit, invisible in any signature, shared across the whole module, and easy to leak between tests.
2. **Real databases.** Run against a temp `db_path`; the conftest hygiene guards (`tests/conftest.py` lines 12–40) show tests are expected to write to temp dirs, suggesting end-to-end CLI testing is the norm.
3. **Environment variables.** `cmd_mark_duplicate` (≈ line 155) — and `cmd_mark_superseded`, `cmd_defeat_justification`, `cmd_defeat_with_scope` — sniff `os.environ.get("REASONS_PG_CONNINFO")` *inside the command body*. This is an env-based seam that **neither candidate pattern removes**.

Note also that `reasons/ask.py` repeats the pattern with a second hard-wired dependency: `from .llm import invoke_model` (line 14), wrapped by `_invoke_claude` (≈ line 187). Any decision made for the api seam has an analog for the LLM seam.

## Option A — optional `api_client` parameter

```python
# reasons/cli.py — commands stay plain functions
def cmd_add(args, api_client=None):
    client = api_client or api          # default resolution, one line
    try:
        result = client.add_node(node_id=args.node_id, ..., **_backend_kwargs(args))
        ...

# test — no monkeypatch, no database
def test_cmd_add_formats_output(capsys):
    class FakeApi:
        def add_node(self, **kw):
            return {"node_id": "p1", "truth_value": "IN", "type": "premise",
                    "premise_count": 2}
    cmd_add(make_args(node_id="p1", text="t"), api_client=FakeApi())
    assert "Added p1 [IN] (premise)" in capsys.readouterr().out
```

**Pros**
- **Backward-compatible arity.** argparse dispatch (presumably `args.func(args)`) is untouched — the parameter is invisible to the parser, and `cmd_add(args)` still works in production.
- **Matches the repo's existing idiom one level up.** The api layer already exposes its backend seam as *optional keyword parameters*: `init_db(db_path=..., force=..., pg_conninfo=None, domain_id=None)` (`reasons/api.py` ≈ lines 188–190). An `api_client=None` parameter is the same convention applied at the CLI boundary.
- **Per-command, incremental migration.** Convert `cmd_add` today, `cmd_retract` next quarter; each change is independent and small in a 4,468-line file.
- **Can unify backend selection.** Done thoroughly, an injected client subsumes the three currently-scattered mechanisms: `**_backend_kwargs(args)` splatting (`cmd_add` ≈ line 61), direct `db_path=args.db` (`cmd_mark_duplicate` ≈ line 162), and per-call `_pg_dispatch` inside api functions (`reasons/api.py` ≈ line 181). If `PgApi` duck-types the `api` function names, a `PgApi` instance could be injected directly.

**Cons**
- `api_client or api` repeated across dozens of commands (mitigate with a `_client(api_client)` helper).
- Nothing forces new commands to add the parameter — the seam can silently rot while the implicit monkeypatch seam keeps tests passing.
- The default still binds to the module global, so the hidden seam remains available and can mask a missing explicit one.

## Option B — constructor injection

```python
class AddCommand:
    def __init__(self, api_client=None):
        self.api = api_client or reasons.api
    def __call__(self, args):
        result = self.api.add_node(...)

# parser wiring must change somewhere:
parser.set_defaults(func=AddCommand())   # or AddCommand(api_client=client)
```

**Pros**
- **One wiring point.** `main()` constructs all commands once — a natural place to decide sqlite vs. pg centrally.
- **A home for cross-cutting concerns.** The strongest concrete argument *for* classes here is the verbatim-duplicated pg-guard — `if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO"):` at the top of four commands (starting at `cmd_mark_duplicate` ≈ line 155). A base class or decorator is a natural home for it. (Though a function decorator achieves the same without constructors.)
- **Precedent exists at the storage layer.** `PgApi(conninfo, domain_id)` is constructor injection, exercised per-test by the `pg_api` fixture (`tests/conftest.py` ≈ line 57) and per-call by `_pg_dispatch` (≈ line 184).

**Cons**
- **Wholesale rewrite.** All 4,468 lines of dispatch would change, or you live with a hybrid of functions and classes. We've only seen the first 250 lines — the argparse wiring and `main()` were not observed — so the true cost is unknown.
- **Conflicts with module state design.** The api layer assumes *per-call* resolution with an mtime-keyed `_network_cache` (`reasons/api.py` ≈ line 32, cache logic ≈ lines 113–166) and pubsub diffing in `_with_network.__enter__/__exit__`. Long-lived command objects holding a client invite stale `Network` references across writes; the codebase already needs `clear_network_cache` (≈ line 169) as an escape hatch.
- **Object lifetime is unnecessary.** Constructors earn their keep when lifecycle exists — `PgApi` is used as a context manager (`with PgApi(...) as pg`, ≈ line 184) and `Storage` is opened/closed per call (`_with_network.__exit__`, ≈ lines 156–157). CLI commands have no lifecycle; they're formatting shims.

## Side by side

| Dimension | Optional `api_client` param | Constructor injection |
|---|---|---|
| Change surface | Per-function, incremental | Whole-file dispatch rewrite |
| argparse integration | None — `func(args)` unchanged | `set_defaults`/dispatch must change |
| Fit with architecture | Extends the existing optional-kwarg idiom (`pg_conninfo=None`) | Introduces a style absent above the storage layer |
| Test ergonomics | `cmd_add(args, api_client=fake)` — no patching | `AddCommand(api_client=fake)(args)` — equal, plus central factory |
| Cross-cutting concerns | Needs decorators/helpers | Natural home in base class |
| State risk | Low — functions stay stateless | Real — vs. mtime-keyed `_network_cache` design |
| Precedent in repo | api layer's optional kwargs | `PgApi`/`Storage` only, at backend layer |

## Verdict for this codebase

The repo has already answered this question implicitly with a consistent convention: **functional surface, constructor-injected core, per-call object lifetime.** Dependencies flow downward as optional keyword parameters (`db_path`, `pg_conninfo`, `domain_id`, `timeout`, `model`), and objects with constructors (`Storage`, `PgApi`) are created and destroyed *inside* a single call. The api module docstring (`reasons/api.py` lines 2–4) is explicit: *"standalone functions that any Python caller can use … without dealing with Storage lifecycle."*

An optional `api_client` parameter extends that convention one level up; command classes would introduce a third style the codebase doesn't have anywhere above storage. If central wiring is desired, there's a cheap hybrid that gets Option B's wiring with Option A's shape:

```python
parser.set_defaults(func=partial(cmd_add, api_client=client))
```

And if the pg-guard duplication (×4 commands) keeps growing, reach for a function decorator before reaching for a class hierarchy.

One caveat either way: `sys.exit(1)` in every error path (e.g., `cmd_add` ≈ lines 65–67) means tests at this seam must expect `SystemExit`, and the env-var sniffing (≈ line 155) remains a seam neither pattern replaces.

## Gaps in the observations

- **`reasons/cli.py` lines 250–4468 were not read.** The argparse parser construction, `main()` dispatch, and the definition of `_backend_kwargs` are all unseen — and they determine exactly how either seam would integrate.
- **No CLI test files were observed.** `tests/conftest.py` shows only the `pg_api` fixture and repo-hygiene guards; we can't confirm which seams tests actually use today.
- **`reasons/pg.py` was not read.** Whether `PgApi`'s method names duck-type `reasons.api`'s functions decides whether it can be injected directly as an `api_client`.
- **`reasons/llm.py` was not read.** `invoke_model`'s signature is needed to design the analogous `model_client` seam for `ask.py`.
- The `def __init__` search returning 0 despite the visible `_Ctx.__init__` means **zero-match search results in these observations should not be trusted as proof of absence**.

## Topics to Explore

- [file] `reasons/cli.py` — The unread ~4,200 lines contain the argparse parser construction and `main()` dispatch; how `func` is bound to commands determines how either seam integrates (`set_defaults(func=...)` vs. instances vs. `functools.partial`).
- [function] `reasons/cli.py:_backend_kwargs` — The existing backend-selection seam splatted into every api call (`cmd_add` ≈ line 61); an `api_client` parameter would subsume or duplicate it, so its definition matters.
- [file] `reasons/pg.py` — `PgApi` is the repo's only constructor-injection seam; checking whether its methods duck-type `reasons.api` function names tells you if a `PgApi` instance can serve directly as an injected `api_client`.
- [repo] `tests/` — conftest.py shows only the `pg_api` fixture and hygiene guards; locating CLI tests would reveal which seams (monkeypatch, env vars, real sqlite) are used in practice today.
- [general] `monkeypatch-vs-explicit-seams` — The `from . import api` import style (cli.py line 14) is what makes module-attribute patching possible; weigh that implicit seam against explicit parameters before adding any.

## Beliefs

- `api-client-parameter-is-absent-from-codebase` — No function or document in the repo mentions `api_client` (both code and doc searches returned total_count 0); the seam is prospective, not existing.
- `cli-commands-call-api-through-module-global` — Every observed `cmd_*` function in `reasons/cli.py` invokes the backend via the module global imported `from . import api` (line 14), with backend selection threaded as `**_backend_kwargs(args)`.
- `pgapi-implements-constructor-injection-at-backend-layer` — Constructor injection exists only at the storage layer — `PgApi(conninfo, domain_id)` in `_pg_dispatch` (`reasons/api.py` ≈ line 184) and the `pg_api` fixture (`tests/conftest.py` ≈ line 57) — never at the CLI command layer.
- `pg-guard-commands-read-env-vars-directly` — `cmd_mark_duplicate` (≈ line 155) and three sibling commands read `REASONS_PG_CONNINFO` from `os.environ` inside the command body, a seam unaffected by either injection pattern.
- `cmd-functions-signal-failure-via-sys-exit` — Command functions report api errors by printing to stderr and calling `sys.exit(1)` (e.g., `cmd_add` ≈ lines 65–67), so tests at this seam must expect `SystemExit` rather than raised exceptions.
