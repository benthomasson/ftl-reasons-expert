---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Function: HAS_CLUSTER_DEPS in reasons/cluster.py

## `HAS_CLUSTER_DEPS`

`HAS_CLUSTER_DEPS` is a module-level boolean sentinel in `reasons/cluster.py`. It records whether the optional clustering dependencies were importable when the module was first imported. It is not a function or class, so it has no parameters and no return value in the callable sense.

### 1. Purpose

The symbol exists to make the clustering dependencies optional:

- `sentence-transformers`
- `numpy`
- `scikit-learn`

The base package can be imported without these heavy/optional libraries. If they are present, `HAS_CLUSTER_DEPS` becomes `True`. If any required import fails with `ImportError`, the module still loads, but cluster features are gated behind `_require_cluster_deps()` and raise a user-facing `ImportError` explaining how to install the extra.

### 2. Contract

Preconditions:

- The module import machinery has executed `reasons/cluster.py`.
- The optional dependencies may or may not be installed.

Postconditions:

- `HAS_CLUSTER_DEPS is True` iff all three imports in the `try` block complete successfully:
  - `from sentence_transformers import SentenceTransformer`
  - `import numpy as np`
  - `from sklearn.cluster import KMeans`
- `HAS_CLUSTER_DEPS is False` iff one of those imports raises `ImportError`.
- In the `False` branch, the module explicitly sets:
  - `SentenceTransformer = None`
  - `np = None`
  - `KMeans = None`

Invariants / caller obligations:

- Code that uses `SentenceTransformer`, `np`, or `KMeans` should first call `_require_cluster_deps()` or otherwise check `HAS_CLUSTER_DEPS`.
- If `HAS_CLUSTER_DEPS` is `False`, those three names are expected to be `None`.
- The flag is computed once at import time. Installing dependencies later in the same Python process will not update it unless the module is reloaded.

Important assumptions not enforced by the type system:

- Import success is treated as sufficient proof that clustering will work.
- It does not verify package versions, binary compatibility, model availability, or network access for model download.
- It does not distinguish which dependency is missing.
- It can be monkeypatched independently of the `SentenceTransformer`/`np`/`KMeans` globals, potentially creating an inconsistent state.
- It only catches `ImportError`; other import-time exceptions propagate.

### 3. Parameters

`HAS_CLUSTER_DEPS` has no parameters because it is a constant-like variable.

Its value is determined by:

- the Python environment,
- installed packages,
- import-time behavior of those packages,
- and whether the module has already been imported/reloaded.

Edge cases:

- `ModuleNotFoundError` is a subclass of `ImportError`, so missing packages are caught.
- If `sentence_transformers` imports successfully but `numpy` or `sklearn` fails, the `except` block resets all three names to `None`, including the already-successful `SentenceTransformer`.
- If an optional package raises a non-`ImportError` during import, e.g. `OSError` from a missing shared library, the whole module import fails rather than setting the flag to `False`.

### 4. Return Value

There is no function return value. As an expression, `HAS_CLUSTER_DEPS` evaluates to a `bool`.

Callers must handle:

- `True`: the optional packages imported successfully at module import time.
- `False`: cluster mode should be treated as unavailable until dependencies are installed and the module is reloaded in a fresh process.

`False` is translated into a user-facing error by `_require_cluster_deps()`:

```python
raise ImportError(
    "sentence-transformers and scikit-learn are required for --cluster mode. "
    "Install them with: pip install 'ftl-reasons[cluster]'"
)
```

### 5. Algorithm

At module import time:

1. Import standard-library dependencies such as `random` and `sha256`.
2. Enter a `try` block.
3. Attempt to import `SentenceTransformer` from `sentence_transformers`.
4. Attempt to import `numpy` as `np`.
5. Attempt to import `KMeans` from `sklearn.cluster`.
6. If all three imports succeed, set `HAS_CLUSTER_DEPS = True`.
7. If any import raises `ImportError`, enter the `except` block.
8. In the `except` block, set `SentenceTransformer`, `np`, and `KMeans` to `None`.
9. Set `HAS_CLUSTER_DEPS = False`.
10. Continue defining the rest of the module, including `DEFAULT_MODEL`, `_require_cluster_deps`, `ClusterCache`, and the clustering functions.

Because the rest of the module is defined regardless of the flag, importers can inspect the module and call `_require_cluster_deps()` to get a controlled error instead of a `NameError`.

### 6. Side Effects

- Attempts to import heavy optional packages at module import time.
- Binds module globals `SentenceTransformer`, `np`, and `KMeans`.
- On failure, overwrites those globals with `None`.
- Does not log or print warnings.
- Does not perform explicit file I/O or network I/O itself, though imported libraries may have their own import-time side effects.
- Does not mutate external state directly.
- The flag remains static for the lifetime of the imported module unless reloaded or monkeypatched.

### 7. Error Handling

- Catches `ImportError`, including `ModuleNotFoundError`.
- Swallows the original import error details.
- Defers the user-facing failure until a clustering API is used.
- `_require_cluster_deps()` raises `ImportError` with install instructions when `HAS_CLUSTER_DEPS` is `False`.
- `ClusterCache.__init__()` calls `_require_cluster_deps()`, so constructing a cache without dependencies raises the same error.
- Clustering functions call `_require_cluster_deps()` at the beginning, even in branches that might otherwise return early for small belief sets.
- A `True` flag does not guarantee that `SentenceTransformer(model_name)` succeeds; model loading can still fail due to missing model files, network problems, or incompatible package versions.
- A `True` flag also does not guarantee that `KMeans.fit_predict()` will succeed for all inputs.

### 8. Usage Patterns

Typical usage patterns:

- Feature detection: import the module and check `HAS_CLUSTER_DEPS` before enabling `--cluster` behavior.
- Runtime gating: call clustering functions and catch the `ImportError` from `_require_cluster_deps()`.
- Cache creation: `ClusterCache(...)` will raise early if dependencies are missing.
- Tests may monkeypatch `HAS_CLUSTER_DEPS` and the dependency globals to simulate missing dependencies.

Caller obligations:

- Do not call `ClusterCache`, `cluster_beliefs`, `cluster_beliefs_intra`, or `list_clusters` without handling the missing-dependency `ImportError`.
- Do not treat `HAS_CLUSTER_DEPS is True` as proof that model download or encoding will work.
- If testing monkeypatches the flag, also update `SentenceTransformer`, `np`, and `KMeans` consistently.

Subtle behavior: clustering functions call `_require_cluster_deps()` before their small-input early-return checks. Therefore, even if `len(beliefs) <= budget`, cluster mode still requires the optional dependencies to be installed.

### 9. Dependencies

External optional dependencies:

- `sentence_transformers.SentenceTransformer`
- `numpy`
- `sklearn.cluster.KMeans`

Internal consumers:

- `_require_cluster_deps()` reads `HAS_CLUSTER_DEPS` and raises the install-instruction error.
- `ClusterCache.__init__()` calls `_require_cluster_deps()` before constructing `SentenceTransformer`.
- `cluster_beliefs`, `cluster_beliefs_intra`, and `list_clusters` call `_require_cluster_deps()` before using `KMeans` or embeddings.

The flag itself relies only on Python import semantics, specifically that missing optional packages raise `ImportError`/`ModuleNotFoundError`.

## Topics to Explore

- [file] `reasons/cluster.py` — Full clustering pipeline and all places where `HAS_CLUSTER_DEPS` is consumed.
- [function] `reasons/cluster.py:_require_cluster_deps` — Converts the `False` flag into a user-facing `ImportError` with install instructions.
- [function] `reasons/cluster.py:ClusterCache` — Initializes the sentence-transformer model and reuses embeddings across rounds.
- [general] `optional-dependency-feature-gating` — Patterns for keeping optional extras importable without making them mandatory for the base package.
- [file] `tests/test_cluster.py` — Tests around missing dependencies, mocked clustering behavior, and cluster selection logic.

## Beliefs

- `has-cluster-deps-is-module-level-boolean` — `HAS_CLUSTER_DEPS` is set once at module import time to indicate whether all optional clustering imports succeeded.
- `has-cluster-deps-requires-sentence-transformers-numpy-and-scikit-learn` — The flag is `True` only when `SentenceTransformer`, `numpy`, and `KMeans` all import successfully.
- `has-cluster-deps-false-sets-dependency-globals-to-none` — On `ImportError`, the module sets `SentenceTransformer`, `np`, and `KMeans` to `None`.
- `has-cluster-deps-enables-require-cluster-deps-error` — `_require_cluster_deps` uses the flag to raise an `ImportError` with install instructions when clustering is unavailable.
- `has-cluster-deps-does-not-validate-runtime-model-loading` — A `True` flag does not guarantee that sentence-transformer model loading, embedding, or KMeans execution will succeed.
