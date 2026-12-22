---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: How upstream `huggingface_hub.constants` computes `HF_HOME` / `HF_TOKEN_PATH` / `HF_HUB_CACHE`; this hand-rolled resolver is missing that logic.

# How upstream `huggingface_hub.constants` computes the HF path constants — and what `reasons/hf.py` is missing

*(Line numbers below follow the observation tool's 0-based indexing; add 1 if your editor is 1-based. Note that the observations only cover this repo — the upstream behavior described here comes from my knowledge of `huggingface_hub`'s source, not from the gathered data. Verify against the installed version, since details shift across releases.)*

## What the hand-rolled resolver does today

`reasons/hf.py` is a **stdlib-only** Hub client: the grep for `huggingface_hub|HfApi|hf_hub_download|snapshot_download` returns zero matches, and the file imports only `json`, `os`, `pathlib`, and `urllib`. Because `huggingface_hub` is never imported, none of its constant-resolution logic happens implicitly — everything is reimplemented:

- `_resolve_token` (lines 13–23): explicit `token` arg → `HF_TOKEN` env var (line 17) → **hardcoded** `Path.home() / ".cache" / "huggingface" / "token"` (line 20).
- `HF_BASE = "https://huggingface.co"` (line 9) — hardcoded endpoint.
- `download_network` (lines ~56–88) streams via `urlopen` and returns the raw JSON string. There is **no local cache directory at all**, so `HF_HUB_CACHE` isn't just unresolved — the concept doesn't exist here.

By coincidence, the hardcoded path matches upstream's *default* layout. What's missing is upstream's **override machinery**.

## How upstream computes the three constants

From `src/huggingface_hub/constants.py` (accurate for roughly v0.19–0.35; computed at module import time):

```python
default_cache_path = os.path.join(str(Path.home()), ".cache")   # ~/.cache

# 1. HF_HOME — the root of all HF state
HF_HOME = os.path.expanduser(
    os.getenv("HF_HOME", os.path.join(default_cache_path, "huggingface"))
)                                                                # → ~/.cache/huggingface

# 2. Hub cache — note default_cache_path is REBOUND to sit under HF_HOME
default_cache_path = os.path.join(HF_HOME, "hub")                # → $HF_HOME/hub
HUGGINGFACE_HUB_CACHE = os.getenv("HUGGINGFACE_HUB_CACHE", default_cache_path)  # legacy var
HF_HUB_CACHE = os.getenv("HF_HUB_CACHE", HUGGINGFACE_HUB_CACHE)  # new var wins over legacy

# 3. Token file — separately overridable, defaults under HF_HOME
default_token_path = os.path.join(HF_HOME, "token")              # → $HF_HOME/token
HF_TOKEN_PATH = os.path.expanduser(os.getenv("HF_TOKEN_PATH", default_token_path))
```

Three things to internalize:

1. **Everything cascades from `HF_HOME`.** Setting `HF_HOME=/nfs/hf` relocates the token file, the hub cache, and sibling libraries' caches in one shot.
2. **The hub cache has a two-level override:** `HF_HUB_CACHE` (new) takes precedence over `HUGGINGFACE_HUB_CACHE` (deprecated but still honored), which takes precedence over `$HF_HOME/hub`.
3. **The token file's location is independently overridable** via `HF_TOKEN_PATH`.

Token *lookup* lives in `huggingface_hub.utils._tokens.get_token()`:

```python
token = os.environ.get("HF_TOKEN")               # canonical env var
if token: return token
token = os.environ.get("HUGGING_FACE_HUB_TOKEN") # legacy, deprecated, warns
if token: return token
path = Path(HF_TOKEN_PATH)                       # $HF_HOME/token by default
...read + strip
```

Upstream constants also include `ENDPOINT = os.getenv("HF_ENDPOINT") or "https://huggingface.co"` and `HF_HUB_OFFLINE`, which gates all network access. (Very old setups may additionally have a token at `~/.huggingface/token` — the pre-hub transformers location — which some upstream versions read with a deprecation warning.)

## The gap, concretely

| Setting | Upstream effect | `reasons/hf.py` |
|---|---|---|
| `HF_HOME=/nfs/hf` | token → `/nfs/hf/token`, cache → `/nfs/hf/hub` | ignored; still reads `~/.cache/huggingface/token` |
| `HF_TOKEN_PATH=...` | token read from that file | ignored |
| `HUGGING_FACE_HUB_TOKEN` | honored (with deprecation warning) | never read |
| `HF_HUB_CACHE` / `HUGGINGFACE_HUB_CACHE` | snapshot cache location | N/A — no cache layer exists |
| `HF_ENDPOINT=https://hf-mirror.com` | all requests redirected | ignored; `HF_BASE` hardcoded at line 9 |
| `HF_HUB_OFFLINE=1` | serve from cache, no network | N/A — every call hits the network |

**Failure scenario:** a teammate on shared compute sets `HF_HOME=/nfs/hf`, runs `huggingface-cli login` (token lands at `/nfs/hf/token`), then runs `publish-hf` without `--token`. `_resolve_token` finds nothing at `~/.cache/huggingface/token`, returns `None`, and the 401 handlers (lines ~79–83 in `download_network` and ~121–124 in `create_repo`) tell them to *"Run 'huggingface-cli login'"* — which they already did. The error-message advice implicitly promises "we read the token where the CLI writes it," but that contract only holds in default-layout environments.

## Suggested fix (still stdlib-only)

```python
def _hf_home() -> Path:
    return Path(os.path.expanduser(
        os.environ.get("HF_HOME", str(Path.home() / ".cache" / "huggingface"))
    ))

def _resolve_token(token: str | None = None) -> str | None:
    if token:
        return token
    env = os.environ.get("HF_TOKEN") or os.environ.get("HUGGING_FACE_HUB_TOKEN")
    if env:
        return env
    token_path = Path(os.path.expanduser(
        os.environ.get("HF_TOKEN_PATH", str(_hf_home() / "token"))
    ))
    if token_path.exists():
        return token_path.read_text().strip()
    return None
```

Note the test coupling: `TestResolveToken::test_cached_file` in `tests/test_import_hf.py` pins the current behavior by patching `reasons.hf.Path.home` and creating `<tmp>/.cache/huggingface/token`. Any fix needs new cases monkeypatching `HF_HOME`/`HF_TOKEN_PATH` — and the existing tests should `monkeypatch.delenv` them so a developer shell with those vars set can't produce false failures.

## Caveats on the observations

- **The `grep_hf_env_vars` result is unreliable**: it claims zero matches even for `HF_TOKEN`, yet line 17 of `reasons/hf.py` plainly calls `os.environ.get("HF_TOKEN")`. The full-file read is the trustworthy source; it confirms `HF_HOME`, `HF_TOKEN_PATH`, `HF_HUB_CACHE`, `HUGGINGFACE_HUB_CACHE`, and `HF_HUB_OFFLINE` appear nowhere in the module.
- **What's missing from the observations:** the pinned/installed `huggingface_hub` version (no `pyproject.toml`/`requirements.txt` was read) and the upstream `constants.py` source itself. The defaults above are accurate for recent versions, but older releases differ — if exactness matters, read `site-packages/huggingface_hub/constants.py` for your installed version.

## Topics to Explore

- [file] `src/huggingface_hub/constants.py` — The upstream env-var cascade for your installed version; confirm the `HF_HUB_CACHE` → `HUGGINGFACE_HUB_CACHE` → `$HF_HOME/hub` precedence and import-time evaluation.
- [function] `huggingface_hub/utils/_tokens.py:get_token` — The canonical token precedence chain, including the deprecated `HUGGING_FACE_HUB_TOKEN` handling and what error is raised when the token file is invalid.
- [function] `reasons/hf.py:_resolve_token` — The single choke point for token resolution; this is where the `HF_HOME`/`HF_TOKEN_PATH` cascade should be added.
- [file] `tests/test_import_hf.py` — `TestResolveToken` pins the `Path.home`-based token lookup via patching; these tests must evolve alongside any env-var fix.
- [general] `hf-endpoint-and-offline-semantics` — `HF_BASE` (line 9) is hardcoded and `HF_HUB_OFFLINE` is unsupported; decide whether mirror endpoints (`HF_ENDPOINT`) and offline/cache behavior are in scope for this client.

## Beliefs

- `token-file-path-is-hardcoded` — `reasons/hf.py:_resolve_token` reads the token file only from `Path.home()/.cache/huggingface/token` (line 20); `HF_HOME` and `HF_TOKEN_PATH` are never consulted.
- `token-resolution-order-explicit-env-file` — Token precedence in `reasons/hf.py` is explicit argument → `HF_TOKEN` env var → token file → `None`, and the upstream-legacy `HUGGING_FACE_HUB_TOKEN` env var is never read.
- `download-network-bypasses-hf-hub-cache` — `download_network` issues a fresh HTTP request on every call and returns the response body as a string; nothing is written to or read from `HF_HUB_CACHE`, so `HF_HUB_OFFLINE=1` cannot make it succeed.
- `hf-base-constant-ignores-hf-endpoint` — `HF_BASE = "https://huggingface.co"` (line 9) is a module constant with no `HF_ENDPOINT` override, unlike upstream's `ENDPOINT` constant.
- `tests-pin-hardcoded-token-layout` — `tests/test_import_hf.py::TestResolveToken::test_cached_file` pins the hardcoded layout by patching `reasons.hf.Path.home`, so the current path is a tested contract that must be updated together with any resolver change.
