---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: The missing decision for scheme, host/netloc, default port, trailing slash, and path case.

# The Missing URL Normalization Decision

## TL;DR

This codebase stores citation URLs (`Node.source_url`) as **opaque, unvalidated strings** — and the five decisions required to compare or hash them meaningfully were never made. Every probe for URL handling came back empty: there is no scheme normalization, no host/netloc canonicalization, no default-port handling, no trailing-slash policy, and no path-case policy, anywhere in the repo. The decision wasn't made badly; it was never made at all. All line numbers below follow the tool's 0-indexed excerpt of `reasons/network.py` (`start_line: 0`).

## What the five empty searches actually prove

Each search was aimed at a different layer of URL handling, and all returned `total_count: 0`:

- **`urlparse` (0 matches)** — Nothing ever decomposes a URL into components. No code anywhere has scheme, host, port, or path as separate values; URLs exist only as whole strings.
- **`netloc|scheme` (0 matches)** — The *vocabulary* of URL structure doesn't appear anywhere, not even in comments or variable names.
- **`trailing|rstrip` (0 matches)** — Not even a generic string-cleanup pass exists. There's no `rstrip("/")`, no trailing-whitespace strip — this isn't a case of "normalization lives elsewhere."
- **`normaliz|canonical` (0 matches)** — The concept of canonicalization doesn't exist in any module, URL-related or otherwise.
- **`:443|:80|default_port|DEFAULT_PORT` (0 matches)** — Port handling is absent even as a literal string.

Together these make a strong negative claim: URL strings flow through the system byte-for-byte untouched.

## Where URLs enter and flow

The only URL-adjacent surface in the observations is in `reasons/network.py`:

- `Network.add_node(..., source_url: str = "", ...)` at **line 76** — a free-form string, defaulted empty, typed only as `str`.
- It's passed **verbatim** into the `Node` constructor at **line 104** (`source_url=source_url`).
- Lines **127–133** then compute Merkle hashes: `compute_text_hash(node.text)` and, per justification, `compute_content_hash(node, j, self)`. Critically, `compute_content_hash` receives the **entire node object** — so `source_url` is in the hash function's scope.
- Note the asymmetry: node *IDs* get identity enforcement (`raise ValueError` on duplicates, line 91), while `source_url` gets nothing — no duplicate check, no format check, no canonical form.

Note also that `source` (line 75) appears to be a local file path while `source_url` is its remote counterpart. The node model distinguishes the two but treats both as raw strings.

## The five decisions that were never made

| # | Dimension | The undecided question | Spellings that currently compare unequal |
|---|---|---|---|
| 1 | **Scheme** | Schemes are case-insensitive (RFC 3986 §6.2.2). And does `http://a/x` mean the same source as `https://a/x` after a site's redirect? | `https://…` vs `HTTPS://…` vs `http://…` |
| 2 | **Host/netloc** | Hostnames are case-insensitive (DNS). Lowercase? Strip `user@` userinfo? Convert IDN to punycode? Treat `www.` as equivalent? | `Example.COM/d` vs `example.com/d` |
| 3 | **Default port** | `:443` is implied by `https`, `:80` by `http`. Strip explicit defaults before comparing/hashing? | `https://a:443/x` vs `https://a/x` |
| 4 | **Trailing slash** | Servers usually serve `/docs` and `/docs/` as the same resource (often via redirect). Treat as equal? | `…/docs` vs `…/docs/` |
| 5 | **Path case** | Unlike the host, the path is **case-sensitive** per RFC. Lowercasing creates false merges; preserving case keeps near-duplicates distinct. Which do we want? | `…/Docs` vs `…/docs` |

Items 1–3 have spec-backed answers — they're safe to normalize and the code simply doesn't. Items 4–5 are genuinely ambiguous and server-dependent; they *require* an explicit product decision: aggressive dedup (risking false equivalence) vs. strict comparison (risking missed equivalences).

## Why it matters in this system specifically

Per `CLAUDE.md`, this is a truth maintenance system: **"No STALE status — uses IN/OUT only; staleness triggers retraction."** That turns URL comparison from cosmetic into correctness-relevant:

1. **Merkle hash instability (confirmed risk, unconfirmed severity).** Because `compute_content_hash(node, j, self)` at line 133 sees the whole node, "fixing" a URL from `http` to `https` — semantically a no-op — could change content hashes, making `check-integrity` report "mutations" that are cosmetic respellings. Whether this happens depends on `reasons/merkle.py`, which we haven't read.
2. **No source-level dedup.** "Which beliefs rest on this document?" is unanswerable if one document can appear under N spellings.
3. **Staleness correctness (conditional risk).** `check_stale.py` does "Source hash comparison" per `CLAUDE.md` — if it matches sources via `source` path + `source_hash`, URL drift is harmless *today*. But if it ever keys off `source_url` (or fetches URLs to hash them), a spelling mismatch either **misses a genuinely changed source** (stale beliefs stay IN) or **falsely flags one** (retraction cascades through `_propagate`, wrongly taking out dependent beliefs).
4. **No tests pin the current behavior.** The 13 test files listed in `CLAUDE.md` (211 tests) include nothing URL-related — even though the team demonstrably tests infrastructure decisions thoroughly (see `tests/test_network_cache.py`, which covers mtime-based cache invalidation and exception-poisoning). The team tests what they've decided; URL semantics were never decided.

## What the observations cannot tell us

To size the blast radius, we'd need files not included in the observations:

- **`reasons/check_stale.py`** — does source matching key off `source_url`, `source` path, or `source_hash`? This decides whether risk #3 is real or hypothetical.
- **`reasons/merkle.py`** — is `source_url` serialized into the content hash? Decides risk #1.
- **`reasons/__init__.py`** — the `Node` dataclass; any `__post_init__` validation would be the natural home for normalization.
- **`reasons/api.py` / `reasons/cli.py`** — entry points supplying `source_url`; each is a normalization boundary that currently doesn't exist.
- **`reasons/import_beliefs.py`** — markdown import is likely where spelling drift enters (human authors aren't consistent).

## What making the decision would look like

A single `normalize_source_url()` implementing the RFC 3986 §6.2.2 safe subset (lowercase scheme + host, strip default ports, resolve dot-segments), an explicitly documented trailing-slash policy, and *preserved* path case — called at every write boundary (`add_node`, importers, `hash-sources`), with the raw string retained alongside for provenance. The result belongs in `CLAUDE.md`'s Design Decisions section, which currently has no URL entry.

---

## Topics to Explore

- [file] `reasons/check_stale.py` — The primary consumer of source metadata; determines whether staleness matching is URL-string-based, and thus whether URL spelling drift causes missed staleness or false retraction cascades.
- [file] `reasons/merkle.py` — Read `compute_content_hash` to check whether `source_url` is serialized into the justification hash; this decides whether URL respelling breaks `check-integrity`.
- [function] `reasons/api.py:add_node` — The functional API entry point; verify whether `source_url` is validated or transformed here, or passed through raw to `Network.add_node`.
- [file] `reasons/import_beliefs.py` — The likely path where human-authored URLs enter the system; inspect how source references are extracted and whether spelling is preserved verbatim.
- [general] `url-normalization-policy` — RFC 3986 §6.2 normalization (scheme/host case-insensitivity, default-port elision) vs. aggressive dedup — the actual design decision that needs to be made and documented.

## Beliefs

- `source-url-persists-without-normalization` — `Network.add_node` stores `source_url` verbatim from parameter (reasons/network.py:76) into the `Node` field (line 104) with no parsing, validation, or canonicalization in between.
- `codebase-contains-no-url-parsing` — All five structural greps (`urlparse`, `netloc|scheme`, `trailing|rstrip`, `normaliz|canonical`, `:443|:80|default_port`) return zero matches, so no code anywhere decomposes, normalizes, or cleans URL strings.
- `content-hash-receives-whole-node` — `add_node` invokes `compute_content_hash(node, j, self)` for every justification lacking a content hash (reasons/network.py:127–133), placing `source_url` inside the hash function's input scope.
- `staleness-causes-retraction` — Per CLAUDE.md design decisions, the system has no STALE truth value; detected source staleness triggers retraction, so source-identification errors cascade into dependent beliefs' truth values rather than a separate state.
- `test-suite-excludes-url-semantics` — None of the 13 test files / 211 tests listed in CLAUDE.md exercise URL handling, so the current raw-string behavior is unpinned by the test suite.
