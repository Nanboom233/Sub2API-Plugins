# Research: Mistral AI & Mistral Vibe Complete Model Catalog (2026-12) & Sub2API `v0.2.27` Owners

- **Date**: 2026-12-03
- **Sources Cross-Verified (>=3 Independent Primary Sources)**:
  1. Official Mistral Docs (`https://docs.mistral.ai/getting-started/models/models_overview`, `inference/pricing`, `inference/model-lifecycle`, `inference/conversations/reasoning.md`, `resources/release-notes`) — **High confidence**
  2. Official `mistralai/mistral-vibe` (`main`, `v3.2.0` rev `4f1f29be`: `vibe/core/config/vibe_schema.py`, `harness/.../completion_profile/{known_models.py,catalogue.py,reasoning.py}`) — **High confidence**
  3. Live-probed `anomalyco/models.dev` (`providers/mistral/models/*.toml`, probed 2026-11-12..2026-11-30) & `meltartica/dsh-mistral-vibe` (`scripts/sync-models.mjs`) — **High confidence**
  4. Upstream `Wei-Shaw/sub2api v0.2.27` (`4f41f253`: `useModelWhitelist.ts`, `ModelIcon.vue`, `upstream_models.go`, `account_handler.go`, `composite_platform.go`, `billing_service.go`) — **High confidence**

---

## 1. Complete Active Mistral & Vibe Model Catalog (As of 2026-12-02)

### 1.1 Active Chat, Coding, Reasoning, & Multimodal Models (Preset Whitelist Order)

Prices in USD per `1M` tokens (`Input / Cached Input / Output`).

| Display Name | Canonical & Alias IDs | Context / Max Out | Modalities | Wire `reasoning_effort` Contract (`vibe` v3.2.0 + API) | Pricing (`$/1M` In / Cache / Out) |
| --- | --- | --- | --- | --- | --- |
| **Mistral Large 4** (GA 2026-11-05) | `mistral-large-latest`, `mistral-large-4`, `mistral-large-4-0` | `1,048,576` / `262,144` | `text`, `image`, `pdf` | `["low", "medium", "high"]` (default `high`; `can_turn_off=false` — **`none`/`minimal`/`xhigh`/`max` return HTTP 400**; coerce `none`/`minimal`→`low`, `xhigh`/`max`→`high`) | `$0.70` / `$0.07` / `$2.10` |
| **Mistral Small 4** (GA 2026-03-16) | `mistral-small-latest`, `mistral-small-2603` | `262,144` / `256,000` | `text`, `image`, `pdf` | `["none", "high"]` (default `none`; coerce `minimal`→`none`, `low`/`medium`/`xhigh`/`max`→`high`) | `$0.15` / `$0.015` / `$0.60` |
| **Ministral 3 14B** | `ministral-14b-latest`, `ministral-14b-2512` | `262,144` / `262,144` | `text`, `image`, `pdf` | `NO_REASONING` (strip `reasoning_effort`) | `$0.20` / `$0.02` / `$0.20` |
| **Ministral 3 8B** | `ministral-8b-latest`, `ministral-8b-2512` | `262,144` / `262,144` | `text`, `image`, `pdf` | `NO_REASONING` (strip `reasoning_effort`) | `$0.15` / `$0.015` / `$0.15` |
| **Ministral 3 3B** | `ministral-3b-latest`, `ministral-3b-2512` | `131,072` / `131,072` | `text`, `image`, `pdf` | `NO_REASONING` (strip `reasoning_effort`) | `$0.10` / `$0.01` / `$0.10` |
| **Z.ai GLM 5.3** (Mistral-hosted GA) | `zai-glm-latest`, `zai-glm-5-3`, `zai-glm-5` | `1,048,576` / `128,000` | **`text` ONLY** | `["low", "high", "max"]` (`can_turn_off=false` — `none` returns `400`; coerce `none`/`minimal`→`low`, `medium`→`high`, `xhigh`→`max`) | `$1.40` / `$0.14` / `$4.40` |
| **Z.ai GLM 5.3 Flash** (Mistral-hosted GA) | `zai-glm-5-3-flash`, `zai-glm-5-3-flash-eu` | `1,048,576` / `128,000` | `text`, `image`, `pdf` | `["low", "high", "max"]` (`can_turn_off=false`; same coercion as GLM 5.3) | `$0.15` / `$0.03` / `$0.50` |
| **DeepSeek V4.1 Flash** (Mistral-hosted Preview) | `deepseek-v4-1-flash-1017` | `1,048,576` / `128,000` | `text`, `image` | `["none", "low", "high", "xhigh", "max"]` (default `none`; **`medium` returns HTTP 400** — coerce `minimal`→`low`, `medium`→`high`) | `$0.30` / `$0.007` / `$1.20` |
| **Mistral Vibe CLI / Medium 3.5** *(retires 2027-04-30)* | `mistral-vibe-cli-latest`, `mistral-vibe-cli-with-tools`, `mistral-medium-latest`, `mistral-medium-3-5`, `mistral-medium-2604`, `magistral-medium-latest` | `262,144` / `262,144` | `text`, `image`, `pdf` | `["none", "high"]` (Vibe default `high`, API default `none`; coerce `minimal`→`none`, `low`/`medium`/`xhigh`/`max`→`high`) | `$1.50` / `$0.15` / `$7.50` |
| **Mistral Large 3** *(retires 2027-04-30)* | `mistral-large-2512` | `262,144` / `262,144` | `text`, `image`, `pdf` | `NO_REASONING` (strip `reasoning_effort`) | `$0.50` / `$0.05` / `$1.50` |
| **Codestral 25.08** *(retires 2026-12-31)* | `codestral-latest`, `codestral-2508` | `256,000` / `8,192` | `text`, `pdf`, FIM | `NO_REASONING` (strip `reasoning_effort`) | `$0.30` / `$0.03` / `$0.90` |

### 1.2 Active Audio, OCR, Embedding, & Moderation Specialist Models

- **Audio Chat / STT / TTS**: `voxtral-small-latest`, `voxtral-small-2507`, `voxtral-mini-transcribe-latest`, `voxtral-mini-transcribe-3-0`, `voxtral-small-transcribe-3-0`, `voxtral-mini-transcribe-realtime-3-0`, `voxtral-mini-tts-3-0`, `voxtral-mini-tts-latest`.
- **OCR**: `mistral-ocr-latest`, `mistral-ocr-4-1`, `mistral-ocr-2512`.
- **Embeddings & Moderation**: `codestral-embed` (`$0.15/$0.015`), `mistral-embed` (`$0.10/$0.01`), `mistral-moderation-2603` (Free).

### 1.3 Live `/v1/models` Verification Note (Updated 2026-12-06 — Do NOT Filter Active Legacy IDs)

Live verification against `GET https://api.mistral.ai/v1/models` (`2026-12-06`) confirmed that Mistral's official endpoint continues to return and serve `open-mistral-7b`, `open-mixtral-8x7b`, `open-mixtral-8x22b`, `open-mistral-nemo`, `pixtral-12b-2409`, `pixtral-large-latest`, `devstral-2512`, `magistral-small-2509`, `codestral-2508`, `ministral-*-2512`, `mistral-large-2512`, and `mistral-medium-2604`. Keep all of these official `/v1/models` IDs in `DefaultMistralModelIDs()` and `useModelWhitelist.ts` (do NOT add a `Retired` filter; only non-chat specialist endpoints such as OCR/STT/TTS/embedding/moderation are excluded from chat-only model selectors, and obsolete IDs never returned by live `/v1/models` like `codestral-mamba`/`zai-glm-5-2` remain absent).

---

## 2. Sub2API `v0.2.27` Model-Catalog Owners Requiring Updates

1. **`frontend/src/composables/useModelWhitelist.ts`**:
   - Replace stale `mistralModels` (`L166-171`) with the complete active 2026-12 official `/v1/models` chat/vision/coding list (matched with `DefaultMistralModelIDs()`, excluding specialist non-chat OCR/STT/TTS/embedding/moderation IDs).
   - Add `mistralPresetMappings` and `case 'mistral': return mistralPresetMappings` inside `getPresetMappingsByPlatform` (`L529-536`, which otherwise falls through to `anthropicPresetMappings`), defining the **6 exact preset pairs**:
     1. `claude-opus-4-6` → `mistral-large-latest`
     2. `claude-sonnet-4-6` → `mistral-large-latest`
     3. `claude-haiku-4-5` → `mistral-small-latest`
     4. `gpt-5` → `mistral-large-latest`
     5. `gpt-5-mini` → `mistral-small-latest`
     6. `mistral-vibe-cli-latest` → `mistral-large-4`
2. **`frontend/src/components/common/ModelIcon.vue`**:
   - Extend `'mistral'` matcher (`L1092-1099`) to include `'ministral'`, `'devstral'`, `'shieldstral'`, `'timestral'`, `'clipstral'` alongside `mistral`, `mixtral`, `codestral`, `pixtral`, `voxtral`, `magistral` (`zai-glm-*` and `deepseek-*` already match Zhipu/DeepSeek icons).
3. **`backend/internal/service/upstream_models.go` & `backend/internal/handler/admin/account_handler.go`**:
   - In `extractUpstreamModelCatalog` (`upstream_models.go:733,1510`), parse Mistral's native `/v1/models` fields (`max_context_length` and `capabilities.{vision,reasoning}`) directly, and add `api.mistral.ai`, `api.eu.mistral.ai`, `api.us.mistral.ai` → `"mistral"` in `matchModelsDevProviderByKnownHost`.
   - In `AccountHandler.respondAvailableModels` (`account_handler.go:2825`), return Mistral's selectable chat/reasoning/multimodal model list (excluding specialist OCR/STT/TTS/embedding/moderation IDs) for `PlatformMistral` instead of falling through to `claude.DefaultModels`.
4. **`backend/internal/service/composite_platform.go`**:
   - Route `mistral/` provider prefix and bare `mistral-*`, `ministral-*`, `codestral*`, `magistral*`, `voxtral*`, `zai-glm-*` prefixes to `PlatformMistral` (`zai-glm-*` does not collide with Zhipu's `glm-*`; bare `deepseek-*` stays with `PlatformDeepseek` unless prefixed `mistral/deepseek-v4-1-flash-1017` or routed by group precedence).
5. **`backend/internal/service/billing_service.go`**:
   - Register only **officially confirmed** 2026-12 fallback pricing (`docs.mistral.ai/inference/pricing`) for active Mistral & Mistral-hosted Vibe models (leaving any unlisted cached-input rate unset rather than guessing).
6. **`backend/internal/service/{mistral,mistral_http,mistral_acp}.go` & `backend/internal/pkg/mistralacp/runtime.go`**:
   - Enforce one single-owner `MistralModelCapabilities` / `reasoning_effort` coercion table from §1.1 (avoiding HTTP `400` code `3051` on `mistral-large-4` `none`/`max`, `deepseek-v4-1-flash-1017` `medium`, `zai-glm-5-3` `none`, and `NO_REASONING` models), mark `zai-glm-5-3` `supports_images = false`, and forward `x-affinity: <sessionHash>` on official `*.mistral.ai` HTTP requests when absent to preserve prefix caching.
