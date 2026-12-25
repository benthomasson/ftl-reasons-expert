---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Policy for non-literal `method_name` arguments (hard-fail vs. warn); currently uncertain whether any exist.

# Policy for non-literal `method_name` arguments

## Short answer

**No explicit policy — hard-fail or warn — exists anywhere in this codebase.** Three targeted greps came back empty: zero mentions of "non-literal"/"dynamic name" handling, zero mentions of "hard-fail"/"warn instead", and zero documentation references to `method_name` at all. The only place a `method_name` argument is actually *consumed* is `_pg_dispatch` in `reasons/api.py`, and its de facto behavior is an **implicit hard-fail via `AttributeError`** — Python's default semantics, not a designed choice.

## Where `method_name` actually appears

Of the three occurrences in the codebase, only two belong to the same function, and one is a red herring:

| Location | What it is |
|---|---|
| `reasons/api.py:184` | `def _pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs):` — the sole function accepting a `method_name` parameter |
| `reasons/api.py:188` | `return getattr(pg, method_name)(**kwargs)` — the sole consumer: dynamic dispatch onto `pg` |
| `tests/test_topics.py:71` | **Red herring.** `api.add_node("module.class:method_name", "A method", db_path=db)` — here `method_name` is text inside a node-ID *string literal*, not an argument. This test exercises `add_node`, not dispatch. |

## The de facto behavior (implicit, not designed)

Given the observed body of `_pg_dispatch`, the failure semantics are:

- **Name that doesn't resolve on `pg`** → `getattr` raises `AttributeError` at `reasons/api.py:188`. Nothing observed catches it. That's a hard-fail, but an *inherited* one.
- **Name that resolves to a non-callable** (module constant, submodule, dunder) → `TypeError` at the call site.
- **No allowlist** — nothing visible restricts `method_name` to a public API surface, so a non-literal value could dispatch to private helpers or dunders on `pg`.
- **No warn tier** — there is no log-and-continue path, no fallback, no logging around the dispatch.

So: hard-fail exists *incidentally*; a warn path does not exist at all.

## Why "uncertain whether any exist" is justified — and what's missing

The observations cannot answer whether non-literal `method_name` values ever occur in practice, for four reasons:

1. **Lines 185–187 of `_pg_dispatch` are unobserved.** The grep jumps from the signature (184) straight to the dispatch (188). A guard — an allowlist check, name normalization, logging — could live in that blind spot. Reading the full function is step one.
2. **No call sites of `_pg_dispatch` were captured.** If every caller passes a literal string, non-literal arguments never occur and the policy question is moot; if any caller interpolates user input, it's load-bearing. Nothing in the observations tells us which.
3. **`pg` is unidentified.** We don't know whether it's a module, a class, or a connection object, which determines what `getattr` can actually reach.
4. **Docs can't be used to infer intent.** `CLAUDE.md` (99 lines) describes storage as SQLite-only (`storage.py`, "SQLite (not markdown) for ACID transactions during propagation cascades") and describes `api.py` as "Functional Python API (returns dicts, for CLI + LangGraph)" — no mention of `_pg_dispatch`, `pg_conninfo`, `domain_id`, or any Postgres layer. `tests/test_topics.py` is also absent from the 13-file test inventory (CLAUDE.md claims 211 tests across the listed files). The doc lags the code, so its silence isn't proof of absence — but combined with the zero-match greps, it's strong evidence no policy is *written down*.

**Data-quality caveat:** the repo-wide grep for `getattr\(|__getattr__` returned **zero matches**, yet another grep shows `getattr(pg, method_name)` sitting at `reasons/api.py:188`. That negative result is unreliable (scoping or escaping issue), so you cannot conclude this is the *only* dynamic-dispatch site in the repo — other non-literal dispatch paths may exist but were missed.

## Bottom line

- **Policy**: none exists explicitly. Code, comments, and docs are all silent (three separate zero-match greps).
- **Effective behavior**: hard-fail via uncaught `AttributeError` at `reasons/api.py:188`, with no warn path and no visible allowlist.
- **Whether non-literal arguments occur in practice**: undetermined — no callers of `_pg_dispatch` were observed, so the question "do any exist" stays open until call sites are found.

## Topics to Explore

- [function] `reasons/api.py:_pg_dispatch` — Read the full function body, especially the unobserved lines 185–187 between the signature (184) and the `getattr` dispatch (188); any allowlist, guard, or logging that would constitute a real policy must live there.
- [file] `reasons/api.py` — Find every caller of `_pg_dispatch` and the import/definition of `pg` to determine whether `method_name` is ever non-literal (interpolated, user-supplied) versus always a static string — this directly answers "do any exist."
- [file] `tests/test_topics.py` — Absent from CLAUDE.md's test inventory; explore what "topics" are and whether the `"module.class:method_name"` node-ID convention ties method-level beliefs to the dispatch layer.
- [diff] `reasons/api.py` — Check git history against CLAUDE.md to see when the `pg`/Postgres dispatch layer was added; CLAUDE.md documents SQLite-only storage and doesn't list `test_topics.py`, so it likely lags the code.
- [general] `dispatch-hardening` — Evaluate whether `getattr`-based dispatch needs an explicit allowlist of public `pg` methods, converting the incidental `AttributeError` hard-fail into a deliberate policy with a defined warn tier.

## Beliefs

- `unknown-method-name-causes-attributeerror` — A `method_name` that doesn't resolve on `pg` causes `getattr` at `reasons/api.py:188` to raise an uncaught `AttributeError` — an implicit hard-fail with no warn path.
- `no-explicit-non-literal-method-name-policy` — No code, comment, or documentation in the repo mentions non-literal `method_name` handling or a hard-fail-vs-warn policy (zero matches across three greps and the docs).
- `test-topics-match-is-node-id-literal` — The `method_name` occurrence at `tests/test_topics.py:71` is a substring of the node-ID string literal `"module.class:method_name"`, not a dispatch argument, so it imposes no policy.
- `pg-dispatch-undocumented-in-claude-md` — CLAUDE.md documents SQLite as the sole storage layer and lists neither `_pg_dispatch`, `pg_conninfo`, `domain_id`, nor `tests/test_topics.py`, so the Postgres dispatch path and its tests are undocumented.
- `getattr-grep-missed-api-py-188` — The grep for `getattr\(|__getattr__` returned zero matches despite `getattr(` appearing at `reasons/api.py:188`, so its negative result — and any claim that this is the only dynamic-dispatch site — is unreliable.
