---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Would need external HF API docs or live integration tests to determine actual stale-token status

# Why "actual stale-token status" is undeterminable from this code alone

The phrase under discussion is a statement about the **limits of static analysis** for this codebase. It's accurate, and the observations themselves demonstrate why. Here's the breakdown.

## "Stale" and "token" are both overloaded — and their intersection doesn't exist here

The codebase has a precise, homegrown definition of "stale," and it has nothing to do with credentials. From the module docstring of `reasons/check_stale.py`:

> "A node is stale when the file it was sourced from has changed since the node was created. This is detected by comparing the stored source_hash against the current SHA-256 hash of the source file."

All 364 grep hits for "stale" follow this meaning: `stale_reason` metadata (`reasons/compact.py:100`, `reasons/export_markdown.py:103`), the `stale_only` filter (`reasons/mcp_server.py:269`), the `"stale"` proposal status (`reasons/propose_update.py:21`), and the `check_stale` API surface (`reasons/api.py:2752`). Nothing in that machinery touches auth state.

"Token" is similarly overloaded: `reasons/compact.py:13` (`estimate_tokens`) is a chars/4 BPE approximation for LLM budgets, and `reasons/derive.py:593` (`_tokenize_id`) splits belief IDs for Jaccard similarity. Only the hits in `reasons/hf.py` are auth tokens.

So "stale token" — a HuggingFace credential that has expired or been revoked — is a concept **imported from outside the codebase**. No code path evaluates it.

## What the code *does* tell us about tokens

From the grep fragments of `reasons/hf.py`:

- `_resolve_token` (line 14) implements a fixed fallback chain: explicit argument → `HF_TOKEN` env var (line 18) → `~/.cache/huggingface/token` cache file (lines 21–23). Whatever it finds is returned verbatim via `read_text().strip()` — no expiry parsing, no revocation check, no `whoami` ping.
- `download_network` (line 57) treats auth as **optional**: the `Authorization: Bearer …` header is set only when `_resolve_token` yields something (lines 70–73). Anonymous requests are possible.
- Line 83 holds the error string `"Run 'huggingface-cli login' or pass --token."` — evidence of an auth-failure branch, but the fragments don't show which condition triggers it (token resolved to `None`? an HTTP 401? 403?).
- `create_repo` (line 92) is the strict sibling: `token: str` is a required parameter with no default, and it goes straight into the headers at line 111.

The key static fact: the code can distinguish **token absent** (resolution returns `None`), but — as far as the observed lines show — has no first-class concept of **token present but rejected**. A stale cached token flows through `_resolve_token` identically to a fresh one, all the way to the HTTP request.

## Why the observations can't close the gap

1. **The real module was never read.** `read_hf_module` fetched `reasons_lib/hf.py`, which is a 3-line shim (`from reasons.hf import *`). The observation pipeline hit the same trap for `check_stale` (`read_stale_checker_impl` got the shim) but corrected it with `read_stale_wrapper` on `reasons/check_stale.py` (200 of 765 lines). **No equivalent follow-up read of `reasons/hf.py` happened** — we have grep fragments only, so its HTTP status handling is unknown.
2. **The dedicated HF search contradicts itself.** `find_hf_api_calls` (pattern `huggingface|HfApi|hf_hub|HF_TOKEN`) returned **zero matches**, yet `find_token_usage` shows `HF_TOKEN` at `reasons/hf.py:18` and the literal `"huggingface"` path component at line 21. The search was likely scoped to `reasons_lib/` (whose shim contains none of those strings) — meaning we cannot conclude whether the module uses the `huggingface_hub` SDK or raw HTTP, which changes what error semantics even apply.
3. **No tests exercise HF auth.** The surfaced test files — `tests/test_check_stale_issue25.py` and `tests/test_check_stale_pinned_lines.py` — cover source staleness exclusively (`source_deleted`, `content_changed`, `lines_moved`, pinned-line hashes). Nothing tests `download_network` against a revoked token.
4. **Token validity is server-side state.** Node staleness is fully decidable client-side: hash the local file, compare to `source_hash` (that's exactly what `check_stale`, `hash_file`, and `hash_lines` do). A token's validity lives in HuggingFace's backend, and the cache file holds a bare string with no embedded expiry — so the `check_stale` pattern fundamentally cannot be transplanted onto tokens.

## What would settle it

- **External HF API docs**: which status codes separate an invalid/expired token (401) from a fine-grained token lacking scope (403) vs. a missing repo (404); whether classic vs. fine-grained tokens differ in expiry; what `/api/whoami-v2` returns for a dead token. With that, the unread error path behind `reasons/hf.py:83` becomes interpretable.
- **Live integration tests**: run `download_network` with (a) no token, (b) a revoked token, (c) an expired fine-grained token, and (d) a valid one, plus `create_repo` with the same matrix. That's the only way to observe how the code behaves when `~/.cache/huggingface/token` holds a stale credential — statically, stale and fresh tokens are indistinguishable.

**Bottom line:** the statement is correct. The codebase defines staleness for *sources*, not *credentials*; `_resolve_token` passes stale tokens through unvalidated; and the observation set — a shim instead of the module, a self-contradicting HF search, zero auth tests — leaves the failure semantics of `reasons/hf.py` unknown. Only HF's documented API behavior or a live call can reveal actual stale-token status.

## Topics to Explore

- [file] `reasons/hf.py` — The real implementation was never read (only the `reasons_lib/hf.py` shim); read it to see the HTTP status-code handling behind the line-83 error message.
- [function] `reasons/hf.py:_resolve_token` — Trace the fallback chain and confirm no validation exists; this is where a stale cached token silently enters every authenticated request.
- [general] `huggingface-auth-semantics` — External docs on token types (classic vs. fine-grained), expiry rules, 401/403 response meanings, and the `/api/whoami-v2` validation endpoint.
- [function] `reasons/check_stale.py:check_stale` — The codebase's own staleness machinery (hash comparison, pinned lines, git-aware mode); a useful contrast for why source staleness is statically decidable while token staleness isn't.
- [diff] `reasons/hf.py` — The commit history around the line-83 error string may reveal which failure modes (missing vs. rejected token) motivated it.

## Beliefs

- `node-staleness-is-hash-based-not-token-based` — All `stale` logic in this codebase compares stored `source_hash` against a current SHA-256 of a source file via `reasons/check_stale.py`; no code path evaluates HuggingFace auth-token freshness.
- `hf-token-resolution-order-is-explicit-env-cache` — `reasons/hf.py:_resolve_token` returns the first non-empty of: explicit argument, `HF_TOKEN` env var, then `~/.cache/huggingface/token` file contents.
- `cached-hf-token-bypasses-validation` — The cached token file is read verbatim (`read_text().strip()` at `reasons/hf.py:23`) with no expiry or revocation check, so a stale token is indistinguishable from a valid one before the HTTP call.
- `download-network-auth-is-optional` — `reasons/hf.py:download_network` sets the `Authorization: Bearer` header only when `_resolve_token` returns a token (lines 70–73); without one, requests are sent unauthenticated, unlike `create_repo` whose `token` parameter is required.
- `reasons-lib-hf-is-a-shim-re-exporting-reasons-hf` — `reasons_lib/hf.py` contains only a docstring and `from reasons.hf import *`; all HuggingFace logic lives in `reasons/hf.py`, which the observation pipeline never read in full.
