---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Understand the precise difference: `spec=` restricts membership only; `create_autospec` also enforces signatures on the class, methods, and callable attributes.

# `spec=` vs `create_autospec`: the precise difference

**The one-sentence version:** `spec=` asks a single question — *"does this name exist on the spec object?"* — once per attribute access. `create_autospec` asks that question **and** a second one — *"can this be called with these arguments?"* — for the class constructor, every method, and every callable attribute, recursively.

Consequence: `spec=` violations surface at **attribute access** as `AttributeError`; `create_autospec` violations *also* surface at **call time** as `TypeError`, shaped exactly like the error the real object would have raised.

## What `spec=` actually enforces

Given `m = MagicMock(spec=PgApi)`:

1. **A membership gate on reads.** `m.init_dbee` → `AttributeError` because the name isn't in `dir(PgApi)`. This is the entire guarantee. It gates *reads* only — you can still *assign* unknown attributes unless you use `spec_set=True`.
2. **`isinstance` spoofing.** The mock's `__class__` is set to the spec, so `isinstance(m, PgApi)` is `True`.
3. **One narrow signature exception:** if the spec object is itself a plain callable (a function), direct calls of the mock *are* signature-checked. This never applies to a *class* spec — `MagicMock(spec=PgApi)` accepts any constructor arguments, even though the real constructor is `PgApi(conninfo, domain_id)` (`tests/conftest.py:58`).
4. **Children are never specced.** `m.init_db` is a plain child `MagicMock`: it accepts any arguments, and even non-callable real attributes come back as callable mocks. (One 3.8+ wrinkle: attributes that are coroutine functions come back as `AsyncMock` — but still without signature checks.)

So `spec=` is a typo-and-API-drift detector at the *name* level, and nothing more.

## What `create_autospec` adds

`create_autospec(PgApi)` walks the spec recursively and produces a mock where:

1. **The constructor is signature-checked.** `create_autospec(PgApi)()` → `TypeError` (missing `conninfo`/`domain_id`, assuming they're required as the call site at `tests/conftest.py:58` suggests).
2. **Every method is signature-checked at call time**, with `self` correctly stripped: `mock.init_db(1, 2, 3)` → `TypeError`, matching the real zero-arg `init_db()` (`tests/conftest.py:59`). Callable attributes (staticmethods, classmethods, nested functions) get the same treatment.
3. **Calling the class mock returns an autospecced "instance"** (`return_value`), so `mock(...).init_db(bad_args)` is also caught — the same thing `create_autospec(PgApi, instance=True)` gives directly.
4. **Non-callable attributes become non-callable mocks** (`NonCallableMagicMock`): `mock.timeout()` → `TypeError`, whereas under `spec=` it "works".
5. **Signature-aware call matching.** Calls are recorded and compared after binding arguments to parameter names, so `assert_called_with(x=1)` matches a production call `f(1)`. Unspecced mocks compare structurally and produce spurious assertion failures.

The trade-off: `create_autospec` is eager and recursive — it builds a specced child per attribute at creation time — so it's slower and occasionally trips on exotic objects. Neither mechanism validates *behavior* (return values, side effects); both are interface guards.

| Violation | `MagicMock(spec=PgApi)` | `create_autospec(PgApi)` |
|---|---|---|
| Unknown attribute read (`m.init_dbee`) | ✅ `AttributeError` | ✅ `AttributeError` |
| Wrong constructor args (`m(1)`) | passes silently | ✅ `TypeError` |
| Method called with wrong arity | passes silently | ✅ `TypeError` |
| Calling a non-callable attribute | passes silently | ✅ `TypeError` |
| `m(...).method(bad)` (instance path) | passes silently | ✅ `TypeError` |
| `assert_called_with(x=1)` vs call `(1,)` | spurious failure | matches |

## Worked example against this repo's `PgApi`

```python
from unittest.mock import MagicMock, create_autospec
from reasons.pg import PgApi          # real class, cf. tests/conftest.py:54

m = MagicMock(spec=PgApi)
m.init_db()                # fine — name exists
m.init_db(1, 2, 3)         # ALSO fine — real init_db() takes no args (conftest.py:59)
m.init_dbee()              # AttributeError — everything spec= guarantees
m("whatever")              # fine — real ctor needs (conninfo, domain_id) (conftest.py:58)

a = create_autospec(PgApi)
a()                        # TypeError: missing 'conninfo'/'domain_id'
a(conninfo, domain_id)     # ok — returns an autospecced "instance"
a.init_db(1, 2, 3)         # TypeError: too many positional arguments
a.init_dbee()              # AttributeError — same membership gate as spec=
```

The `patch()` equivalents: `patch("mod.PgApi", spec=True)` gives membership only — and notably leaves `M.return_value` an *unspecced* MagicMock, so all instance-method calls slip through unchecked. `patch("mod.PgApi", autospec=True)` is `create_autospec` on the target: constructor, methods, and `return_value` are all enforced. That `return_value` gap is the classic source of false confidence with `spec=True`.

## What the observations show — and what's missing

The honest finding: **this repository contains no code illustrating either mechanism.** All four searches returned `total_count: 0` — no `create_autospec`, no `spec=`, no `Mock(`/`MagicMock(`/`patch(`, no `unittest.mock` imports anywhere searched. The 211-test suite (CLAUDE.md) does not mock at all.

`tests/conftest.py` shows the deliberate alternative: the `pg_api` fixture (lines 48–70) instantiates a **real** `PgApi(conninfo, domain_id)` (line 58) against real PostgreSQL, isolates each test with a fresh `uuid4` `domain_id` (line 57), and tears down with real `DELETE`s scoped to that domain (lines 64–69). Missing infrastructure produces **skips, not fakes** (`pg_available` line 44, `skip_no_pg` line 45, in-fixture `pytest.skip` lines 51–52). Consistent with CLAUDE.md's design decision "SQLite (not markdown) for ACID transactions during propagation cascades" — persistence is the thing under test, not something to stub.

So the question is moot here *today*. It becomes live only if someone mocks `PgApi` (e.g., to test the CLI/API layers without PostgreSQL) — at which point the two-argument constructor (conftest.py:58) and zero-arg `init_db()` (line 59) are exactly the constraints `create_autospec` enforces and `spec=` silently ignores.

**What's missing from the observations:**
1. The actual test modules (`tests/test_storage.py`, `tests/test_api.py`, …) — only `conftest.py` and `CLAUDE.md` were read; the zero-match searches imply no mocks, but reading one module would confirm how SQLite isolation is achieved.
2. `reasons/pg.py` — imported at `tests/conftest.py:54` but absent from CLAUDE.md's structure. Without it we can't verify `PgApi`'s attribute surface (is `conn` a property or assigned in `__init__`?) — which is precisely what determines what either mechanism would expose, since both see `dir(PgApi)` (the class), not instance state.
3. Which module consumes `pg_api`/`skip_no_pg` — CLAUDE.md lists no pg test, yet conftest registers the `pg` marker (line 10); documentation drift worth confirming.

## Topics to Explore

- [file] `reasons/pg.py` — The `PgApi` class imported at `tests/conftest.py:54` but missing from CLAUDE.md's structure; its attribute surface (property vs `__init__`-assigned `conn`) determines exactly what `spec=` and `create_autospec` would expose.
- [file] `tests/test_storage.py` — Confirm how the SQLite persistence layer is tested without mocks (temp-file databases?) and whether the zero-mock finding holds module by module.
- [function] `tests/conftest.py:pg_api` — The fixture that replaces mocking entirely: real PostgreSQL, uuid-scoped data, rollback-then-delete teardown (lines 48–70) — the repo's answer to interface fidelity.
- [general] `mock-internals` — CPython's `Lib/unittest/mock.py` (`create_autospec`, `_mock_add_spec`, `_call_matcher`): where recursive signature enforcement lives, and exactly where plain `spec=` stops.
- [general] `patch-spec-vs-autospec-gotcha` — `patch(..., spec=True)` leaves `return_value` unspecced while `patch(..., autospec=True)` autospecs instances; the classic false-confidence trap when mocking classes.

## Beliefs

- `testsuite-contains-no-unittest-mock` — Repo-wide searches for `create_autospec`, `spec\s*=`, `Mock(`/`MagicMock(`/`patch(`, and `unittest.mock` imports all returned zero matches; no test substitutes a mock for a real dependency.
- `pg-api-fixture-skips-without-database-url` — `pg_api` (tests/conftest.py:48) calls `pytest.skip` when `DATABASE_URL` is unset (lines 51–52), so missing PostgreSQL degrades tests to skips rather than failures or fakes.
- `pg-api-fixture-isolates-via-uuid-domain-id` — Each `pg_api` test tags its rows with a fresh `uuid4()` `domain_id` (conftest.py:57) and teardown deletes that domain's rows from all five `rms_*` tables (conftest.py:64–69), isolating tests against a shared real database.
- `conftest-imports-undocumented-pg-module` — `tests/conftest.py:54` imports `reasons.pg.PgApi`, but `reasons/pg.py` does not appear in CLAUDE.md's project-structure listing — the PostgreSQL backend is undocumented there.
- `sessionfinish-fails-tests-on-repo-root-pollution` — `pytest_sessionfinish` (tests/conftest.py:30–41) forces `ExitCode.TESTS_FAILED` when tests leave new entries in the repository root, so artefact leakage fails the run.
