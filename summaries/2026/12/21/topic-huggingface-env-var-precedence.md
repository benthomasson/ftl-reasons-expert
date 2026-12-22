---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Compare the proposed order against `huggingface_hub` constants (`HF_TOKEN`, `HF_TOKEN_PATH`, `HF_HOME`, legacy `HUGGING_FACE_HUB_TOKEN`) to avoid divergence.

# Comparing the token resolution order against `huggingface_hub`

**TL;DR:** The *precedence order* implemented in `reasons` (explicit arg → `HF_TOKEN` env → cached file) is consistent with upstream `huggingface_hub`. The divergence is in *which sources are consulted*: `reasons` is missing the legacy `HUGGING_FACE_HUB_TOKEN` tier and ignores both `HF_TOKEN_PATH` and `HF_HOME`, so the cached-file fallback only works when the token lives at the hard-coded default location. Since the repo doesn't depend on `huggingface_hub` at all, nothing enforces this parity — it has to be maintained by hand.

## The "proposed order" as it exists in the code

The order is documented in the docstring at `reasons/hf.py:15` and implemented in `_resolve_token` (`reasons/hf.py:14-24`):

1. **Explicit argument** — early return at lines 16–17
2. **`HF_TOKEN` env var** — `os.environ.get("HF_TOKEN")` at line 18
3. **Cached file** — hard-coded `Path.home() / ".cache" / "huggingface" / "token"` at line 21, read and `.strip()`ed at lines 22–23

Only `download_network` auto-resolves (its docstring at `reasons/hf.py:62` documents the fallback); `create_repo` and `upload_file` take a required `token: str`. The API layer documents the same fallback (`reasons/api.py:2428`) and raises when no token resolves (`reasons/api.py:2440`). The CLI surfaces exactly two fallback sources in its `--token` help text (`reasons/cli.py:3799`, `3806`, `3811`).

## What upstream `huggingface_hub` does

*Caveat: this comes from knowledge of the upstream library, not from the observations — the repo has no `huggingface_hub` dependency (0 matches in the dependency check), so there's no pinned version to verify against.*

Upstream `get_token()` / `constants.py` resolves in this order:

1. Explicit per-call token argument
2. `HF_TOKEN` env var (canonical)
3. `HUGGING_FACE_HUB_TOKEN` env var (legacy, still honored as a fallback)
4. Token file at `$HF_TOKEN_PATH` (env override), else `$HF_HOME/token`, where `HF_HOME` defaults to `~/.cache/huggingface`

One timing nuance: upstream computes `HF_TOKEN_PATH`/`HF_HOME` at *import time* as module constants, whereas `_resolve_token` computes everything at *call time*.

## Tier-by-tier comparison

| Tier | `huggingface_hub` | `reasons/hf.py:_resolve_token` | Verdict |
|---|---|---|---|
| Explicit token | ✓ per-call argument | ✓ lines 16–17 | Match |
| `HF_TOKEN` env | ✓ | ✓ line 18 | Match |
| Legacy `HUGGING_FACE_HUB_TOKEN` | ✓ checked when `HF_TOKEN` unset | ✗ (0 refs repo-wide) | **Diverges** |
| `HF_TOKEN_PATH` override | ✓ relocates the token file | ✗ ignored | **Diverges** |
| `HF_HOME` base | ✓ default base for the token file | ✗ ignored | **Diverges** |
| Final default path | `~/.cache/huggingface/token` | same (line 21) | Match |

The `HUGGINGFACE_HUB_CACHE` grep (also 0 matches) is out of scope here — it governs the hub download cache, not the token.

## Concrete failure scenarios

The divergence bites exactly the *configured* environments:

- **`HF_HOME` users (CI, containers, shared caches):** `huggingface-cli login` writes the token to `$HF_HOME/token`. Upstream tools authenticate; `reasons` looks only at `~/.cache/huggingface/token` and finds nothing. Worse, the error guidance at `reasons/api.py:2440` ("Run 'huggingface-cli login', set HF_TOKEN, or pass --token") and the 401 handler in `download_network` ("Run 'huggingface-cli login' or pass --token") tell the user to do something they've already done.
- **`HF_TOKEN_PATH` users:** identical failure mode.
- **Legacy-env users:** a CI job setting only `HUGGING_FACE_HUB_TOKEN` (common in setups from ~2022) works under `huggingface_hub`-based tooling but 401s under `reasons`.

The common case — default cache location or `HF_TOKEN` set — converges fine, which is why this hasn't surfaced in the existing tests.

## If you close the gap

A parity fix lands in one place (`_resolve_token`), roughly:

```python
token = os.environ.get("HF_TOKEN") or os.environ.get("HUGGING_FACE_HUB_TOKEN")
if token:
    return token
hf_home = os.environ.get("HF_HOME") or str(Path.home() / ".cache" / "huggingface")
token_path = Path(os.environ.get("HF_TOKEN_PATH") or str(Path(hf_home) / "token"))
```

Note: if you add the legacy tier, it goes **above** the file read — upstream treats it as env, not file. Knock-on effects to plan for:

- The `--token` help strings at `reasons/cli.py:3799/3806/3811` hard-code "~/.cache/huggingface/token" in prose and would need updating in lockstep.
- `tests/test_hf_default_org.py:181` (`test_no_token_raises`) simulates a tokenless machine by patching `reasons.hf.Path.home` — this works *only* because line 21 computes the path at call time. Keep call-time evaluation (don't mimic upstream's import-time constants) or rewrite that test to monkeypatch `HF_HOME`/`HF_TOKEN_PATH`.
- `tests/test_import_hf.py:64-81` already covers the `HF_TOKEN` tier; it needs new cases for the legacy var and relocated paths.
- `reasons_lib/hf.py` is an `import *` shim, so public functions (`download_network`) pick up the change automatically — but note `import *` does **not** re-export the underscore-prefixed `_resolve_token` itself.

## What the observations don't tell us

- **The proposal artifact itself.** I inferred the "proposed order" from the docstring at `reasons/hf.py:15` and the implementation. If a separate written proposal (PR, design doc) specifies a different order, this comparison must be redone against it.
- **`reasons/api.py` around lines 2420–2450.** We see a docstring line and an error-message fragment, but not the code that calls `_resolve_token` or raises "token required" — so we can't confirm resolution is fully centralized in `_resolve_token` vs. partially duplicated in the API layer. The test regex `match="token required"` (in `test_no_token_raises`) doesn't overlap with the visible message at line 2440, implying a multi-line message whose full text we haven't seen.
- **The dependency manifest contents.** The 0-match "huggingface" grep strongly implies no `huggingface_hub` dependency, but we can't see what *is* declared or which file was searched.
- **Full test bodies in `tests/test_import_hf.py`.** Only the env-manipulation lines are visible; the actual precedence assertions are unseen.

## Topics to Explore

- [file] `reasons/api.py` (around lines 2420–2450) — See how `publish_hf`/`import_hf` obtain their token: whether they delegate to `reasons.hf._resolve_token` as a single choke point or duplicate resolution logic, and where the "token required" raise actually lives.
- [function] `reasons/hf.py:_resolve_token` — The one place a parity fix would land; read alongside its callers to confirm each tier short-circuits correctly and that only `download_network` auto-resolves.
- [file] `tests/test_import_hf.py` — Existing precedence tests (env vs. cached file, lines 64–81) that any expansion of the resolution order must extend with legacy-env and `HF_HOME`/`HF_TOKEN_PATH` cases.
- [repo] `huggingface_hub` `constants.py` and `utils/_headers.py:get_token` — The authoritative upstream order (`HF_TOKEN` → legacy `HUGGING_FACE_HUB_TOKEN` → `HF_TOKEN_PATH` file); note upstream computes path constants at import time, unlike reasons' call-time evaluation.
- [general] `error-message-guidance` — The 401/no-token messages at `reasons/api.py:2440` and inside `download_network` direct users to `huggingface-cli login`; under `HF_HOME`/`HF_TOKEN_PATH` relocation that advice fails silently, so messaging must change together with resolution.

## Beliefs

- `token-resolution-order-is-explicit-env-file` — `_resolve_token` at `reasons/hf.py:14-24` resolves a token in exactly three tiers — explicit argument, `HF_TOKEN` env var, `~/.cache/huggingface/token` file — with each tier short-circuiting the rest.
- `reasons-ignores-hub-token-env-constants` — The codebase contains zero references to `HF_HOME`, `HF_TOKEN_PATH`, `HUGGING_FACE_HUB_TOKEN`, and `HUGGINGFACE_HUB_CACHE`, so tokens cached under a relocated `HF_HOME` or supplied via the legacy env var are invisible to reasons.
- `reasons-does-not-depend-on-huggingface-hub` — No huggingface dependency appears in the project manifest; `reasons/hf.py` implements hub HTTP calls directly with `urllib`, so parity with upstream token resolution can only be maintained manually.
- `token-path-is-computed-at-call-time` — The cached-token path is built inside `_resolve_token` (`reasons/hf.py:21`) at call time, which is what allows `tests/test_hf_default_org.py:181` to patch `reasons.hf.Path.home` to simulate a tokenless machine; import-time module constants would break that test.
- `reasons-lib-shim-excludes-private-resolver` — `reasons_lib/hf.py` re-exports via `from reasons.hf import *`, which does not propagate the underscore-prefixed `_resolve_token`; only the public `download_network`/`create_repo`/`upload_file` (and their internal use of the resolver) inherit changes through the shim.
