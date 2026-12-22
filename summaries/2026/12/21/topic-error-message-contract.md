---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Decide whether 401 exceptions should carry structured context (searched paths, whether a header was sent) instead of a single free-form string.

# Should 401 exceptions carry structured context?

**Short answer: yes — and the argument is stronger than "nicer error messages." The current free-form strings are actively *wrong* in one common failure case, because the information needed to give correct remediation advice is computed inside `_resolve_token()` and then discarded before the raise.** But the structure should be minimal and backward-compatible, and one unread file (`reasons/mind_service.py`) should be checked before committing to a design.

## What the code does today

Filtering out noise from the grep: 39 of the 44 matches for `401` are `# noqa: F401,F403` flake8 suppressions in the `reasons_lib/*` re-export shims. Only **five** real HTTP-401 handlers exist:

- `reasons/hf.py:80` — `download_network()`
- `reasons/hf.py:122` — `create_repo()`
- `reasons/hf.py:160` — `upload_file()`
- `reasons/mind_service.py:40` and `:77` — **not read; content unknown**

All three hf.py sites raise bare `RuntimeError` with hand-rolled strings (the grep for `Unauthorized|AuthError|AuthenticationError|PermissionError` returns nothing, and the hf.py source confirms it only ever raises `RuntimeError` and `ValueError`). The messages already drift:

- `download_network` (hf.py:81–84): `"Authentication required for {parsed_id}. Run 'huggingface-cli login' or pass --token."` — includes the repo id, says "required."
- `create_repo` (hf.py:123–125) and `upload_file` (hf.py:161–163): `"Authentication failed. Run 'huggingface-cli login' or pass --token."` — no repo id, says "failed."

Even the wrapping policy is inconsistent: `download_network` re-raises unknown status codes as raw `HTTPError` (line 89), while `create_repo`/`upload_file` wrap everything in `RuntimeError` (lines 127–129, 164–165). This per-site hand-rolling is itself an argument for one shared type. Note also that since no custom exception class exists anywhere, no caller can be catching typed auth errors today — introducing one is purely additive.

## The free-form string is a correctness problem, not a style problem

`download_network` has two genuinely different 401 failure modes that produce an identical error:

1. **No credentials sent.** `_resolve_token()` (hf.py:14–24) checks three places — explicit `token` arg, `$HF_TOKEN`, `~/.cache/huggingface/token` — and can return `None`, in which case `headers` stays empty (hf.py:70–73) and the request is anonymous. A 401 then means "repo is private/gated," and the current advice is correct.

2. **Credentials sent and rejected.** Here the advice can be actively harmful. Resolution order is explicit arg → `$HF_TOKEN` → cache file (lines 16–23). If `$HF_TOKEN` holds a stale token, the user follows the error's advice and runs `huggingface-cli login` — which writes the **cache file**, checked **after** the env var. The stale env var keeps winning and the user loops forever. The one fact that would break the loop — *which source the rejected token came from* — is computed inside `_resolve_token` and thrown away, because the function returns only the string.

So "searched paths / whether a header was sent" isn't speculative metadata; it's runtime information the code already has and destroys.

For contrast, `create_repo` (hf.py:92) and `upload_file` (hf.py:134) take `token: str` as a **required** parameter — the header is always sent, so their 401 unambiguously means "rejected credentials." But they don't know *which* token was rejected either: their callers (a publish flow not visible in these observations) resolve the token upstream, and that context is lost at the function boundary.

## What structured context should look like

Minimum viable change:

```python
class HFAuthError(RuntimeError):   # subclass => existing except RuntimeError keeps working
    def __init__(self, operation, repo_id, token_source, status_code=401):
        self.operation = operation        # "download" | "create_repo" | "upload"
        self.repo_id = repo_id
        self.token_source = token_source  # "explicit" | "env" | "cache" | None
        self.status_code = status_code
        super().__init__(self._render())
```

with `_resolve_token` returning the source alongside the token (`return token, "env"` etc.), and each site passing in what it knows. Design properties worth insisting on:

- **Subclass `RuntimeError`** so existing handlers keep firing; `str(exc)` remains a human-readable message (CLI users see no regression); the existing `raise ... from e` chaining keeps the `HTTPError` — status code and unread response body — on `__cause__`.
- **Fields drive a better rendered message; they don't replace messaging.** The codebase already invests in actionable prose (e.g., `resolve_model_cmd` in llm.py raises `ValueError` with an "Available: [...]" list); this extends that habit rather than fighting it.
- **Don't over-generalize.** 403 (gated repos with a *valid* token) isn't handled today at all; `status_code` future-proofs for free, but don't build for it.

## What the observations can't tell you — including a data-quality red flag

1. **`reasons/mind_service.py` is unread.** Its two 401 sites (lines 40, 77) might be HF auth or a completely different auth domain (a service API key). Until read, we can't say whether one exception type serves all five sites.
2. **Consumers are unread.** The `reasons_lib` shims prove `cli.py`, `api.py`, and `mcp_server.py` exist in the package surface — and an MCP tool that can catch `HFAuthError` and return `token_source` to a calling agent is the strongest consumer-side justification for structure — but no consumer was actually examined. This is inference from module names, not evidence.
3. **Callers of `create_repo`/`upload_file` are unknown** — that's where their `token_source` would originate.
4. **Tests are unknown.** If any assert on the current message strings, both the typed fix and a message-only fix will break them.
5. **Two greps are provably wrong.** `Authorization|Bearer ` and `HF_TOKEN|HUGGING|...` both returned "0 matches," yet the hf.py read shows both patterns in the file (lines 18, 21, 72–73, 110–113, 150–153). Those searches were mis-scoped or mis-tooled; treat their zeros as "unknown" and re-run them before concluding hf.py is the only place auth headers are built.

## Verdict

Introduce structured context — one exception type plus a source-returning `_resolve_token` — because the current strings give wrong advice in a real, reproducible case, and the fix is cheap and backward-compatible. But sequence it: read `mind_service.py` and the consumers first. If every consumer turns out to be a human at a CLI and mind_service is an unrelated auth domain, the fallback — branching the message on `header_sent`/token source inside `download_network` — still fixes the correctness bug at minimal cost.

## Topics to Explore

- [file] `reasons/mind_service.py` — Contains the two unread 401 handlers (lines 40, 77); its auth semantics decide whether one exception type can cover all five sites or whether HF needs its own.
- [function] `reasons/hf.py:_resolve_token` — The three-source token chain (explicit → `$HF_TOKEN` → `~/.cache/huggingface/token`) that discards which source matched; changing its return to `(token, source)` is the prerequisite for structured 401 context.
- [file] `reasons/cli.py` — Known only via the `reasons_lib/cli.py` re-export shim; check how it surfaces hf.py's RuntimeErrors, whether anything string-matches "Authentication", and which command calls `create_repo`/`upload_file` with their required token.
- [file] `reasons/mcp_server.py` — If MCP tools wrap these calls, a typed auth error with `token_source`/`header_sent` becomes a machine-readable tool result — the strongest consumer argument for structure over prose.
- [general] `auth-surface-rescan` — The `Authorization|Bearer` and `HF_TOKEN` greps returned zero despite matching content in hf.py; re-run them correctly repo-wide to enumerate every auth-header construction site before changing any signatures.

## Beliefs

- `hf-401-handlers-raise-runtimeerror` — All three HTTP-401 handlers in reasons/hf.py (lines 80, 122, 160) raise bare RuntimeError with free-form message strings; the module defines no custom exception class.
- `resolve-token-discards-source` — `_resolve_token` (reasons/hf.py:14–24) checks exactly three token sources in precedence order — explicit argument, `HF_TOKEN` env var, `~/.cache/huggingface/token` — but returns only the token string, discarding which source matched.
- `download-network-401-conflates-failure-modes` — The 401 RuntimeError raised in `download_network` (hf.py:80–84) is identical whether no Authorization header was sent (token unresolved, hf.py:70–73) or a sent token was rejected.
- `env-token-shadows-cache-token` — `HF_TOKEN` (checked at hf.py:18) takes precedence over `~/.cache/huggingface/token` (hf.py:21), so the remediation in every 401 message ("Run 'huggingface-cli login'") cannot fix a stale `HF_TOKEN`.
- `noqa-comments-inflate-401-grep` — 39 of the 44 matches for "401" are `# noqa: F401` flake8 suppressions in reasons_lib re-export shims; only five genuine HTTP-401 handlers exist (hf.py:80, 122, 160; mind_service.py:40, 77).
