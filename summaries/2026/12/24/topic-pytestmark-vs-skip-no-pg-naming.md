---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Confirm whether the intended search term was `pytestmark_skips`, `pytestmark`, or `skip_no_pg`.

## Verdict

The intended search term is **`skip_no_pg`** — it's the only one of the three that names a symbol this project actually defines. `pytestmark` is real, but it's pytest's built-in mechanism, not a project identifier. `pytestmark_skips` does not exist anywhere in this repo.

## Evidence, term by term

**`pytestmark_skips` — 0 matches.** Nothing in the code contains it, and the docs search (`find_terms_in_docs`, pattern `pytestmark|skip_no_pg`) also returned zero — so the repo's documentation never mentions even the *real* terms. `pytestmark_skips` looks like a conflation of the two genuine names below: plausible-sounding, but not a symbol in this codebase.

**`pytestmark` — 1 match.** `tests/test_pg.py:9`:

```python
pytestmark = [pytest.mark.pg, skip_no_pg]
```

This is pytest's *reserved* module-level variable, not something this project invented. When pytest collects `test_pg.py`, it attaches every mark in that list to all tests in the module. The single hit also tells us `test_pg.py` is the **only** module using this mechanism — the PG-skip pattern is localized, not repo-wide. (Note the full `conftest.py` content is consistent with this: it uses hooks like `pytest_configure` and `pytest_sessionfinish`, none of which contain the substring `pytestmark`.)

**`skip_no_pg` — 3 matches, forming a complete define → import → apply chain:**

| Step | Location | Code |
|---|---|---|
| Define | `tests/conftest.py:45` | `skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")` |
| Import | `tests/test_pg.py:7` | `from tests.conftest import skip_no_pg` |
| Apply | `tests/test_pg.py:9` | `pytestmark = [pytest.mark.pg, skip_no_pg]` |

## How the pieces fit

1. `tests/conftest.py:44` computes `pg_available = bool(os.environ.get("DATABASE_URL"))` — evaluated **once at conftest import time**, so the skip decision is fixed at collection time and can't change mid-session.
2. Line 45 builds the `skip_no_pg` marker from that flag; line 7 of `test_pg.py` imports it; line 9 applies it module-wide via `pytestmark`, alongside `pytest.mark.pg` (a custom marker registered in `pytest_configure` at the top of conftest via `addinivalue_line`).
3. There's defense in depth: the `pg_api` fixture further down in conftest independently calls `pytest.skip("DATABASE_URL not set")` when `pg_available` is false — so even a test that somehow bypassed the module-level marker would skip cleanly rather than fail on a missing database.

So the practical rule: if you're looking for "the skip logic for PG tests," search `skip_no_pg` (it finds definition, import, and use). If you're looking for "where markers are applied wholesale," search `pytestmark` (one site). Treat `pytestmark_skips` as a typo or mashup of the two.

## What the observations can't tell us

- **The origin of `pytestmark_skips`.** Zero hits in code and docs means it didn't come from the repo's current state. If you encountered it in a commit message, PR description, or external conversation, that provenance isn't captured here — a `git log -S pytestmark_skips` would settle whether it ever existed historically (e.g., a since-renamed variable).
- **The rest of `tests/test_pg.py`.** Only lines 7 and 9 were surfaced. We can't see which tests inherit the markers or whether any test bypasses the `pg_api` fixture — though the three matches make the wiring itself unambiguous.

## Topics to Explore

- [general] `pytestmark-collection-semantics` — How pytest's reserved module-level `pytestmark` variable attaches a list of marks to every test in a module at collection time, and why it's a framework convention rather than a project symbol.
- [file] `tests/test_pg.py` — The only consumer of `skip_no_pg`; beyond lines 7 and 9 it shows which tests inherit both markers and how they exercise the `pg_api` fixture.
- [function] `tests/conftest.py:pg_api` — The fixture behind the marker: runtime skip guard, `init_db` setup, and the rollback/DELETE-per-table teardown that keeps test data out of the shared database.
- [function] `tests/conftest.py:pytest_configure` — Registers the custom `pg` marker via `addinivalue_line`, preventing unknown-marker warnings (and keeping `--strict-markers` runs clean).
- [repo] `git log -S pytestmark_skips` — Verify the phantom term never existed in the repo's history (renames, deletions, commit messages) and trace where the ambiguity originated.

## Beliefs

- `pytestmark-skips-appears-nowhere-in-repo` — The string `pytestmark_skips` has zero occurrences across code and docs; it is not a real identifier in this codebase.
- `skip-no-pg-is-a-skipif-marker` — `tests/conftest.py:45` defines `skip_no_pg` as a `pytest.mark.skipif` marker whose skip reason is "DATABASE_URL not set".
- `pytestmark-contains-pg-and-skip-no-pg` — `tests/test_pg.py:9` sets `pytestmark = [pytest.mark.pg, skip_no_pg]`, so both markers apply to every test collected in that module.
- `pg-available-evaluated-at-import-time` — `pg_available` (`tests/conftest.py:44`) is computed from `DATABASE_URL` once at conftest import, so the skip decision is fixed before any test runs.
- `pg-api-fixture-skips-without-database-url` — The `pg_api` fixture independently calls `pytest.skip` when `DATABASE_URL` is unset, providing a second guard beyond the module-level marker.
