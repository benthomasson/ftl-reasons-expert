---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Inspect the installed `huggingface_hub` version’s `get_token` source to confirm the real order.

# Confirming the "Real" Token-Resolution Order

## The short version

The stated goal — **inspect the installed `huggingface_hub`'s `get_token` source** — was **not achieved by this observation set**. Every search and file read was scoped to the `ftl-reasons` repository itself; nothing came from `site-packages`. What the observations *do* confirm is the repo's own hand-rolled order in `reasons/hf.py:_resolve_token` (lines 14–24, 1-indexed below): **explicit `token` argument → `HF_TOKEN` env var → `~/.cache/huggingface/token` → `None`**. Confirming the library's order requires opening the installed package — commands at the end.

## What the observations establish about the repo

### The repo never touches `huggingface_hub`

Three independent observations agree:

- `locate_get_token_references`: **0 matches** for `get_token`.
- `find_huggingface_hub_version_pins`: **0 matches** for `huggingface_hub`.
- `read_pyproject_dependencies`: `pyproject.toml` line 12 is `dependencies = []` — zero runtime dependencies. The HF client is hand-rolled on `urllib.request` (`reasons/hf.py`, lines 3–7).

Consequence: there is **no project-pinned `huggingface_hub` version to inspect**. If one exists in the environment, it's transitive — the only extra that pulls it is `cluster` (`sentence-transformers>=2.2`, ~line 18) — or it's incidental to the developer's environment. "The installed version" is an environment fact, not a repo fact.

### The repo's own order: `reasons/hf.py:14–24`

```python
def _resolve_token(token: str | None = None) -> str | None:
    """Resolve HuggingFace token: explicit > HF_TOKEN env > cached file."""
    if token:                                                    # 1. explicit argument
        return token
    token = os.environ.get("HF_TOKEN")                           # 2. HF_TOKEN env var
    if token:
        return token
    token_path = Path.home() / ".cache" / "huggingface" / "token"  # 3. cached file
    if token_path.exists():
        return token_path.read_text().strip()
    return None
```

Details worth internalizing:

- The docstring (line 15) states the contract exactly: *explicit > HF_TOKEN env > cached file*.
- Only `HF_TOKEN` is consulted — the legacy `HUGGING_FACE_HUB_TOKEN` is **not**.
- The file path is **hardcoded** (line 21). It does not respect `HF_HOME`, which is how `huggingface_hub` locates the same file.
- The chain is used only by `download_network` (call at line 70). `create_repo` and `upload_file` take `token: str` as a **required** parameter with no fallback.
- `download_network` omits the `Authorization` header entirely when resolution yields `None` (lines 71–73), so anonymous reads of public repos work.
- `reasons_lib/hf.py` is a 3-line wildcard re-export of `reasons.hf`, so there is exactly one implementation.
- The "nothing resolves" branch is pinned by `TestPublishHf::test_no_token_raises` in `tests/test_hf_default_org.py`: it `monkeypatch.delenv("HF_TOKEN")`, patches `Path.home` to a nonexistent path, and asserts `api.publish_hf` raises `RuntimeError` matching `"token required"`.

### One observation is internally inconsistent — discount the searches

`find_env_token_variables` searched `HF_TOKEN|HUGGING_FACE_HUB_TOKEN|HfFolder|stored_tokens` and reported **0 matches** — yet `HF_TOKEN` plainly appears at `reasons/hf.py` lines 15 and 18, in the `download_network` docstring (line 62), and in the tests. The search tool's scope or index is broken for these files; the direct file reads supersede it. So while the `get_token` zero-match result is *consistent with* the files we directly read, "0 references repo-wide" is likely-but-unproven from these observations alone. No lock file (`requirements.txt`, `uv.lock`, etc.) was inspected either.

## What's missing, and how to close the gap

To actually inspect the installed library, run in the target environment:

```bash
python - <<'PY'
import huggingface_hub, inspect
print("version:", huggingface_hub.__version__)
print("location:", huggingface_hub.__file__)
from huggingface_hub.utils import get_token
print(inspect.getsource(get_token))
PY
```

`inspect.getsource` on the symbol is more robust than guessing a path, because `get_token` moved between releases — `huggingface_hub/utils.py` in older versions, `huggingface_hub/utils/_auth.py` after the ~0.20 refactor. If the import fails, that's your answer: there is no installed `huggingface_hub` for this project to agree or disagree with.

## What to expect when you read it (background — verify, don't trust)

The order inside `get_token` has drifted across releases, which is exactly why the *installed* source is ground truth. In recent versions the chain is roughly:

1. Google Colab userdata secret (newer versions; check where it sits)
2. `HF_TOKEN` env var
3. `HUGGING_FACE_HUB_TOKEN` env var (deprecated, still honored in many versions)
4. Token file at `$HF_HOME/token` (defaults to `~/.cache/huggingface/token` — the file this repo hardcodes, but overridable)
5. Legacy `~/.huggingface/token` via `HfFolder` (older versions only)

Two structural differences from `_resolve_token`:

- **Explicit tokens live elsewhere.** `get_token()` takes no arguments; an explicit `token=` on a hub API call outranks everything and is applied per call site. `_resolve_token` folds that into branch 1 of one function — same effective precedence, different shape.
- **The file path is derived, not hardcoded.** `huggingface_hub` computes `$HF_HOME/token`; `_resolve_token` pins `~/.cache/huggingface/token`.

| Fallback source | `_resolve_token` | `huggingface_hub.get_token` |
|---|---|---|
| Explicit token | 1st branch, same function | `token=` kwarg at call sites |
| `HF_TOKEN` env | ✅ | ✅ |
| `HUGGING_FACE_HUB_TOKEN` env | ❌ | ✅ (version-dependent) |
| `$HF_HOME`-aware token file | ❌ (hardcoded default path) | ✅ |
| Colab secrets | ❌ | ✅ (newer versions) |
| Legacy `~/.huggingface/token` | ❌ | ✅ (older versions) |

### Why this bites in practice

Both 401 handlers in `reasons/hf.py` (`download_network`, `create_repo`) tell users to *"Run 'huggingface-cli login'"*. That command writes the token to `$HF_HOME/token`; this repo reads it back from `~/.cache/huggingface/token`. Those are the same file **only when `HF_HOME` is unset/default** — so users with a customized `HF_HOME`, or with only the legacy env var exported, will authenticate fine with hub-based tooling and still get a 401 or `"token required"` here. Conversely, the headline order — explicit beats env beats file — **does** match the library, so the common case behaves consistently.

## Bottom line

- **Confirmed by the observations:** `ftl-reasons` implements *explicit > `HF_TOKEN` > `~/.cache/huggingface/token`* at `reasons/hf.py:14–24`, used only on the download path, with zero runtime dependencies and no `huggingface_hub` import anywhere in the directly-read code.
- **Not confirmed:** the installed `huggingface_hub`'s `get_token` order. It was never inspected, isn't pinned anywhere in the repo, and may not even be installed. Only the site-packages inspection above can settle "the real order" for a given environment.

---

## Topics to Explore

- [general] `installed-huggingface-hub-version` — Run `python -c "import huggingface_hub, inspect; print(huggingface_hub.__version__); print(inspect.getsource(huggingface_hub.utils.get_token))"` in the target environment; this is the missing observation the whole question hinges on, and the version determines which precedence chain applies.
- [function] `huggingface_hub/utils/_auth.py:get_token` — The canonical implementation (in `huggingface_hub/utils.py` for older releases) to diff against `_resolve_token`: env-var tiers, `$HF_HOME`-derived token path, and the Colab-secrets check.
- [function] `reasons/api.py:publish_hf` — Where the `"token required"` `RuntimeError` originates and how publish threads tokens; the tests exercise it but its source was never read.
- [general] `hf-home-portability` — Whether users with a custom `HF_HOME` (or only legacy `HUGGING_FACE_HUB_TOKEN` set) get 401s despite a successful `huggingface-cli login`, given the hardcoded fallback path at `reasons/hf.py:21`.
- [file] `tests/test_hf_default_org.py` — The visible tests pin only the "no token anywhere" branch; precedence between the env-var and cached-file tiers is never asserted, so the order is documented solely by the `_resolve_token` docstring.

## Beliefs

- `token-resolution-order-explicit-env-file` — `reasons/hf.py:_resolve_token` (lines 14–24) returns the first available of: explicit `token` argument, `HF_TOKEN` env var, then `~/.cache/huggingface/token`, else `None`.
- `ftl-reasons-has-zero-runtime-dependencies` — `pyproject.toml` line 12 declares `dependencies = []`, so `huggingface_hub` is never installed by this package and has no pinned version; any installed copy is transitive (e.g., via the `cluster` extra) or incidental.
- `cached-token-path-ignores-hf-home` — The file fallback at `reasons/hf.py:21` hardcodes `~/.cache/huggingface/token` and ignores `HF_HOME`, diverging from `huggingface_hub`'s `$HF_HOME`-derived token path.
- `download-network-enables-anonymous-reads` — `download_network` sends no `Authorization` header when no token resolves, while `create_repo` and `upload_file` require a token argument with no fallback.
- `env-token-search-is-false-negative` — The `find_env_token_variables` search returned 0 matches for `HF_TOKEN` despite its use at `reasons/hf.py:15,18`, so zero-match search results in this observation set cannot be trusted as proof of absence.
