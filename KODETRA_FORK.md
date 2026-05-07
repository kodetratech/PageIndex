# Kodetra Fork Notes

This branch (`kodetra-main`) is a Kodetra fork of [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex).

## Why a fork

Upstream migrated `pageindex/utils.py` to [`litellm`](https://github.com/BerriAI/litellm). This fork deliberately stays on the raw `openai` SDK because:

- The Kodetra deployment lazy-loads `OPENAI_API_KEY` from Infisical *after* import time. The fork's `_get_api_key()` (`pageindex/utils.py:20`) re-reads the env var on every call; the upstream `litellm` path captures the key at import.
- Smaller dependency surface — no `litellm` chain.

## Local divergence vs upstream

| File | Change |
|---|---|
| `pageindex/__init__.py` | Drops re-exports of `retrieve` and `client` (Kodetra only uses `md_to_tree`). |
| `pageindex/config.yaml` | Removes `retrieve_model` (unused). |
| `pageindex/utils.py` | Stays on `openai` SDK. Adds `_get_api_key()` lazy lookup. Defines `ChatGPT_API`, `ChatGPT_API_async`, `ChatGPT_API_with_finish_reason` (replaces upstream's `litellm`-based wrappers). |
| `pageindex/page_index.py` | Call sites updated to match the fork's wrapper names. |
| `pageindex/page_index_md.py` | Drops `line_count` field; reorders `format_structure` keys. |

## Usage

Installable from this branch:

```
pip install git+https://github.com/kodetratech/PageIndex@<sha>
```

The pinned SHA lives in `pageindex-chat/backend/requirements.txt`.

## Upstream sync

Cherry-pick upstream fixes from `upstream/main` quarterly:

```
git remote add upstream https://github.com/VectifyAI/PageIndex.git
git fetch upstream
git cherry-pick <sha>   # avoid changes to utils.py / page_index_md.py — those are deliberately forked
```
