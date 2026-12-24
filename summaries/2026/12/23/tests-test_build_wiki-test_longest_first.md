---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Function: test_longest_first in tests/test_build_wiki.py

# `test_longest_first` — `tests/test_build_wiki.py` (`TestLinkify`)

A four-line regression test that pins down how `_linkify` (from `reasons/build_wiki.py`) disambiguates node IDs that are prefixes of each other. Small test, subtle bug class.

## 1. Purpose

`_linkify` converts plain-text mentions of belief-node IDs in wiki page content into Markdown cross-links (`[id](page.md#id)`). This test guards against a **substring-collision bug**: when one node ID is a strict prefix of another (`node-alpha` ⊂ `node-alpha-extended`), a naive implementation that considers candidates in an arbitrary order can match the shorter ID first, shattering the longer one:

```
about node-alpha-extended
→ about [node-alpha](a.md#node-alpha)-extended      # ← the bug this test prevents
```

At that point the longer ID no longer exists as contiguous text, so it can never be linked to its correct page (`b.md`). The test asserts the whole `node-alpha-extended` is linkified as a unit.

Note the test's deliberately adversarial construction: the dict lists the **shorter key first**, so `node_to_page.keys()` iterates short-first. An implementation that naively iterates the supplied names — or sorts them ascending lexicographically, which for a prefix pair is also short-first — fails. Only orderings that put the longer name first (length-descending, maximal-munch matching, etc.) pass.

## 2. Contract

**Preconditions**
- `content` is a plain `str` containing `node-alpha-extended` (and therefore `node-alpha` as a substring).
- Both candidate IDs map to pages *other than* the current page (`a.md`/`b.md` vs. current `c.md`), so the same-page skip (see `test_skips_same_page`) can't mask the ordering behavior under test.
- `_linkify` receives candidates in an order that would produce the wrong result if it trusted the caller.

**Postconditions asserted**
- The result contains the exact link `[node-alpha-extended](b.md#node-alpha-extended)`.
- **Implicitly:** the substitution is atomic/single-pass. The emitted link itself contains `node-alpha` as a substring (in both the link text and the anchor); if `_linkify` re-scanned its own output, that embedded occurrence would be rewritten and the asserted substring would no longer appear verbatim.

**Invariants protected**
- Longest-match-wins for overlapping IDs.
- Replacement text is never re-processed (also independently required by `test_skips_already_linked`).

**Assumptions not enforced by the type system**
- Node IDs appear verbatim in prose (no casing/aliasing).
- IDs are regex-literal or internally escaped — the hyphenated IDs here contain no metacharacters, so this test would *not* catch a missing `re.escape`.
- Candidates are a subset of `node_to_page` keys (a name with no page presumably can't be linked; untested).
- `_linkify` is deterministic and pure; dict insertion order must be ignored.

## 3. Parameters

The test method takes only `self` (plain pytest-collected class, not `unittest.TestCase`; no fixtures used).

The interesting parameters are `_linkify`'s, as exercised:

| Argument | Value in test | Role |
|---|---|---|
| `content` | `"about node-alpha-extended"` | Prose under test; `"about"` is filler |
| current page | `"c.md"` | Distinct third page, so both candidates are cross-page and eligible |
| `node_to_page` | `{"node-alpha": "a.md", "node-alpha-extended": "b.md"}` | ID → page-file map; **shorter key listed first** on purpose |
| names | `node_to_page.keys()` | Candidate names; a dict-keys view whose iteration order mirrors the adversarial insertion order |

The separate existence of the 4th parameter isn't distinguishable from these tests (every `TestLinkify` call passes `node_to_page.keys()`); it presumably allows a subset or differently-ordered candidate list — which is exactly why the test verifies order-independence.

## 4. Return Value

`_linkify` returns the transformed string; the expected full output is `"about [node-alpha-extended](b.md#node-alpha-extended)"`. The test asserts **membership** (`in result`) rather than equality, so it tolerates unrelated changes in surrounding output while being exact about link text, target page, and anchor. No sentinel/error values; the caller (the wiki builder) treats the return as final page content.

## 5. Algorithm

The test itself: build inputs → call → assert substring. The interesting part is the behavioral spec it induces on `_linkify`:

1. **Order candidates longest-first**, e.g. the idiomatic `re.compile("|".join(sorted(map(re.escape, names), key=len, reverse=True)))`. Python's `re` tries alternation alternatives left-to-right at each position, so `node-alpha-extended` wins over `node-alpha` at the same offset. (Word boundaries alone don't help: `\b` between `alpha` and `-` matches, since `-` is a non-word character.)
2. **Look up the target page** in `node_to_page`; skip if it equals the current page.
3. **Emit `[name](page#name)` and keep scanning without re-scanning inserted text** — `re.sub` naturally never rescans its replacement, which is what keeps the embedded `node-alpha` substrings safe.

Failure walkthrough:

| Implementation | Output | Test |
|---|---|---|
| Iterates supplied order / ascending lex | `about [node-alpha](a.md#node-alpha)-extended` | fails |
| Longest-first but rescans output | `about [[node-alpha](a.md#node-alpha)-extended](b.md#[node-alpha](a.md#node-alpha)-extended)` | fails |
| Single-pass, longest-first | `about [node-alpha-extended](b.md#node-alpha-extended)` | passes |

(Reverse-alphabetical sorting would also coincidentally pass *this* pair, since a prefix always sorts below its extension — the test name documents length-ordering as the intended, general fix.)

## 6. Side Effects

None. No `tmp_path`, no DB fixture, no mocks, no filesystem or network. `_linkify` is exercised as a pure function. This is the cheap, focused tier of the file's test suite; the DB/API/CLI classes above cover the I/O-heavy paths.

## 7. Error Handling

Nothing is expected to raise; the test fails only via `AssertionError` on regression. If `_linkify` raised (e.g., mishandling the `dict_keys` view, or a regex error), pytest reports it as an error rather than a failure. The test does not exercise any exceptional-input paths of `_linkify`.

## 8. Usage Patterns

- Production call sites follow this shape: page body text (free-form prose such as node `text` fields or LLM-generated content), the page being written, and the ID→page map built by `build_wiki` from topic groups.
- Node IDs are hyphenated slugs matching the `### <id>` headings `_format_node` emits — that's what makes the `#node-alpha-extended` anchor resolve on `b.md`.
- One behavior per test is the convention in `TestLinkify`: cross-page linking, same-page skip, already-linked skip, and (here) longest-first matching.
- Architectural asymmetry worth knowing: `_format_node` has no current-page parameter and emits full `page.md#id` links *even for same-page nodes*, while `_linkify` knows the current page and skips same-page mentions entirely.

## 9. Dependencies

- `reasons.build_wiki._linkify` — the module under test (imported at file top).
- pytest for class-based collection; the file's other imports (`mock`, `api`, fixtures) are unused here.
- No runtime state, no external modules.

---

## Topics to Explore

- [function] `reasons/build_wiki.py:_linkify` — Read the implementation to confirm the match-ordering mechanism (length-sorted regex alternation vs. sorted iteration with link-aware guards) and how inserted links avoid re-scanning.
- [file] `reasons/build_wiki.py` — Trace where `_linkify` sits in the build pipeline and how `node_to_page` is assembled from topic groups, including slug-collision handling (`index-topic.md`).
- [function] `reasons/build_wiki.py:_format_node` — The structured counterpart: emits `**Depends on:**`/`**Supports:**` links including same-page `page.md#id` anchors, without knowing the current page.
- [function] `tests/test_build_wiki.py:TestProvenanceApi.test_multi_justification_node_and_cross_page_links` — End-to-end link-integrity check: every `page.md#anchor` emitted anywhere must resolve to an existing file and `### heading`.
- [general] `regex-alternation-ordering` — Why Python `re`'s left-to-right alternation makes longest-first sorted patterns the standard fix for prefix collisions (same principle as maximal-munch lexing).

## Beliefs

- `linkify-matches-longest-name-first` — When one node ID is a prefix of another, `_linkify` must match the longer ID as a unit; matching the shorter first shatters the longer ID's text and fails this test.
- `linkify-does-not-rescan-inserted-links` — The emitted `[node-alpha-extended](b.md#node-alpha-extended)` contains `node-alpha` as a substring in both link text and anchor, so replacement must be single-pass or link-aware to pass.
- `linkify-derives-order-from-name-length` — The test lists the shorter key first in `node_to_page`, so `_linkify` cannot trust the supplied iteration order; it must reorder candidates by length (or equivalent maximal-munch logic).
- `linkify-skips-same-page-mentions` — `_linkify` leaves mentions of nodes located on the current page unlinked; this test uses a distinct third page (`c.md`) so both candidates stay eligible and the ordering behavior is isolated.
- `linkify-anchor-maps-to-heading` — The emitted anchor equals the node ID, which matches the `### <id>` heading `_format_node` writes on target pages — the cross-component invariant that makes every generated link resolve.
