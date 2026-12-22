---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Whether `_resolve_token` should be upgraded to honor `HF_HOME`/`HF_TOKEN_PATH` to match modern `huggingface_hub`.

# Should `_resolve_token` honor `HF_HOME`/`HF_TOKEN_PATH`?

## Verdict

**Yes — but narrowly.** The upgrade is justified, cheap, and backward-compatible, but the scope should be limited to the *file-lookup* step of token resolution. The env-var half of the chain already matches modern `huggingface_hub`, and the zero-dependency design of `reasons/hf.py` means "matching" must be hand-rolled, not delegated to the library.

## What `_resolve_token` does today

`reasons/hf.py:14-24` resolves a token in this order:

1. Explicit `token` argument (line 16)
2. `HF_TOKEN` environment variable (line 18)
3. A hardcoded file: `Path.home() / ".cache" / "huggingface" / "token"` (line 21)
4. `None`

Resolution is centralized — two call sites share it: `download_network` (`reasons/hf.py:70`) and the API import flow (`reasons/api.py:2436`, which also imports `create_repo` and `upload_file` at line 2434). `create_repo` and `upload_file` take a required `token: str`, so a change to `_resolve_token` automatically propagates to both the download and publish paths.

## Where it diverges from modern `huggingface_hub`

| Token source | Modern `huggingface_hub` | `reasons/hf.py` today |
|---|---|---|
| Explicit argument | ✅ | ✅ (line 16) |
| `HF_TOKEN` env var | ✅ (preferred) | ✅ (line 18) |
| `HUGGING_FACE_HUB_TOKEN` env var | Legacy; deprecated in recent versions | ❌ (arguably fine to keep skipping) |
| `HF_TOKEN_PATH` env var (token file location override) | ✅ | ❌ |
| `HF_HOME` env var (token at `$HF_HOME/token`) | ✅ | ❌ |
| `XDG_CACHE_HOME` env var (default cache root) | ✅ | ❌ |
| Default file path | `${XDG_CACHE_HOME:-~/.cache}/huggingface/token` | Hardcoded `~/.cache/huggingface/token` (line 21) |

The good news: the highest-priority sources (explicit arg, `HF_TOKEN`) already match. The divergence is entirely in step 3 — and it's a *three-way* divergence (`HF_HOME`, `HF_TOKEN_PATH`, `XDG_CACHE_HOME`), not just the two named in the question.

## Why the gap matters in practice

This isn't speculative feature-matching. The 401 handler in `download_network` (`reasons/hf.py:80-84`) raises:

> `"Authentication required for {parsed_id}. Run 'huggingface-cli login' or pass --token."`

`huggingface-cli login` (now `hf auth login`) writes the token to `HF_TOKEN_PATH`, which defaults to `$HF_HOME/token`. In containers, CI runners, and shared caches — exactly the environments where `HF_HOME` is commonly set — the user follows the advice, login succeeds, the token lands at e.g. `/hf-cache/token`, and `_resolve_token` still looks at `~/.cache/huggingface/token`, finds nothing, returns `None`, and the download 401s again. **The module's own error message creates a parity contract its resolution logic doesn't honor.** That's the strongest argument for the upgrade: it makes the error guidance truthful.

## Constraints that shape the fix

- **No `huggingface_hub` dependency, by design.** `pyproject.toml` declares `dependencies = []`, and there is no `huggingface_hub` import anywhere in the codebase — `reasons/hf.py` is a hand-rolled `urllib.request` client. So "matching modern `huggingface_hub`" means mirroring ~10 lines of lookup logic yourself. Do **not** import the library just for this.
- **Backward-compatible by construction.** With `HF_HOME`, `HF_TOKEN_PATH`, and `XDG_CACHE_HOME` all unset, the resolved path is byte-identical to today's default.
- **Single implementation point.** `reasons_lib/hf.py` is a star-import shim re-exporting `reasons.hf`, so there's exactly one function to change.

## The real cost: test hermeticity

The main engineering cost is in `tests/test_import_hf.py`, not `reasons/hf.py`:

- `test_cached_file` (line 67) and `test_no_token_returns_none` (line 75) patch `reasons.hf.Path.home` (lines 72 and 77) and clear only `HF_TOKEN`. After the upgrade, these tests become **environment-sensitive**: on a machine with `HF_HOME` set, `test_no_token_returns_none` could read a real token file (failing the `is None` assert), and `test_cached_file` would look in `$HF_HOME` instead of the patched home directory. Both need `monkeypatch.delenv("HF_HOME"/"HF_TOKEN_PATH"/"XDG_CACHE_HOME", raising=False)`.
- New tests are needed: `HF_HOME` honored, `HF_TOKEN_PATH` honored, and `HF_TOKEN_PATH` > `HF_HOME` precedence (mirroring upstream's `os.getenv("HF_TOKEN_PATH", $HF_HOME/token)` construction).
- Keep using `Path.home()` in the default branch so the existing patches continue to work.

## Suggested shape

```python
def _resolve_token(token: str | None = None) -> str | None:
    """Resolve HuggingFace token: explicit > HF_TOKEN env > stored token file.

    Mirrors huggingface_hub.get_token(): the file is read from $HF_TOKEN_PATH,
    else $HF_HOME/token, else ${XDG_CACHE_HOME:-~/.cache}/huggingface/token.
    """
    if token:
        return token
    token = os.environ.get("HF_TOKEN")
    if token:
        return token
    token_file = os.environ.get("HF_TOKEN_PATH")
    if not token_file:
        hf_home = os.environ.get("HF_HOME")
        if not hf_home:
            xdg = os.environ.get("XDG_CACHE_HOME")
            hf_home = str((Path(xdg) if xdg else Path.home() / ".cache") / "huggingface")
        token_file = str(Path(hf_home) / "token")
    p = Path(token_file)
    return p.read_text().strip() if p.exists() else None
```

Design decisions to make explicitly:

- **Strict parity vs. lenient fallback.** Check *one* path (like upstream), not both `$HF_HOME/token` and the legacy `~/.cache` location. Leniency can resurrect stale tokens.
- **Skip `HUGGING_FACE_HUB_TOKEN`.** It's deprecated upstream; "modern" parity argues for `HF_TOKEN` only, which is already implemented.
- **Cosmetic:** update the docstring (line 15) and consider `hf auth login` in the error text, since `huggingface-cli` is deprecated upstream.

## What the observations can't tell us

- **The env-var grep is a false negative.** It reported 0 matches for `HF_TOKEN|HF_HOME|...`, yet `HF_TOKEN` is read at `reasons/hf.py:18` and set in the tests. So we *cannot* conclude from grep that `HF_HOME`/`HF_TOKEN_PATH` are unreferenced elsewhere (CLI, docs, CI configs). The fully-read files (`reasons/hf.py`, `reasons_lib/hf.py`, `tests/test_import_hf.py`, `pyproject.toml`) contain none, but the rest of the repo is unverified.
- **The publish flow is unseen.** We know `reasons/api.py:2434` imports `create_repo`/`upload_file` and line 2436 calls `_resolve_token(token)`, but not how publish handles a `None` token or whether it resolves tokens identically.
- **No publish-side tests** appear in `tests/test_import_hf.py` — coverage of the token path on the upload side is unknown.
- **Which upstream version to mirror.** `huggingface_hub`'s exact precedence (e.g., handling of the deprecated `HUGGING_FACE_HUB_TOKEN`) has shifted across versions; pin the semantics you're mirroring and encode them in tests.

## Topics to Explore

- [file] `reasons/api.py` — The import/publish flow around lines 2434-2436; confirm how `resolved_token` is threaded into `create_repo`/`upload_file` and what the publish path does when resolution returns `None`.
- [file] `reasons/cli.py` — The CLI's `--token` flags and error messages; the env-var grep was a false negative (it missed `HF_TOKEN` at `reasons/hf.py:18`), so CLI references to `HF_HOME` cannot be ruled out from these observations.
- [function] `tests/test_import_hf.py:TestResolveToken` — The `Path.home` patching strategy (lines 72, 77) and the `monkeypatch.delenv` calls needed to keep the suite hermetic after `HF_HOME`/`HF_TOKEN_PATH` support is added.
- [general] `huggingface_hub-token-resolution` — The upstream `get_token()` precedence across versions (`HF_TOKEN`, deprecated `HUGGING_FACE_HUB_TOKEN`, `HF_TOKEN_PATH`, `HF_HOME`, `XDG_CACHE_HOME`) to pin exactly which semantics to mirror.
- [file] `reasons_lib/hf.py` — The star-import shim; note that `from reasons.hf import *` silently drops `_resolve_token` (underscore-prefixed, no `__all__`), so consumers must import from `reasons.hf` directly.

## Beliefs

- `resolve-token-hardcodes-token-file-path` — `_resolve_token` reads the cached token only from `Path.home()/.cache/huggingface/token` (`reasons/hf.py:21`), ignoring `HF_HOME`, `HF_TOKEN_PATH`, and `XDG_CACHE_HOME`, all of which modern `huggingface_hub` honors.
- `resolve-token-priority-explicit-env-file` — Token resolution order is explicit argument > `HF_TOKEN` env var > cached file > `None` (`reasons/hf.py:14-24`), and the env-var step already matches modern `huggingface_hub`'s preferred variable.
- `hf-module-avoids-huggingface-hub-dependency` — `reasons/hf.py` implements all HuggingFace HTTP calls with raw `urllib.request`, `pyproject.toml` declares zero runtime dependencies, and no `huggingface_hub` import exists in the codebase.
- `token-resolution-shared-by-download-and-api-flows` — `_resolve_token` is called from `download_network` (`reasons/hf.py:70`) and the API import flow (`reasons/api.py:2436`), so a single change updates both download and publish paths.
- `token-tests-are-environment-sensitive` — `TestResolveToken` patches `reasons.hf.Path.home` (`tests/test_import_hf.py:72,77`) but clears only `HF_TOKEN`, so honoring `HF_HOME`/`HF_TOKEN_PATH` would make `test_cached_file` and `test_no_token_returns_none` read the developer's real environment unless those vars are also deleted.
