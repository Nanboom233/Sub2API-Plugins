# Research: Mistral Vibe Quota, API Key Auth, HTTP Compatibility, and Sub2API v0.2.26 Platform Registration

- **Date**: 2026-12-02
- **Scope**: External primary sources (`mistralai/mistral-vibe`, `docs.mistral.ai`, `Wei-Shaw/sub2api v0.2.26`, and live-verified community adapters `meltartica/dsh-mistral-vibe`, `Classic298/mistral-gateway`, `ggbdpq/magpie`, `ranxi2001/sub2api`).

---

## 1. Mistral Subscription Quotas & Dec 1, 2026 Policy Split

Mistral paid plans (Pro ~$14.99/mo, Education ~$5.99/mo, Team ~$24.99/seat) expose **two separate monthly budgets** per organization (verified via official Beta Billing API `GET /v1/billing/budget` and `GET /v1/billing/subscription`, plus live measurements):

| Bucket | JSON Field | Intended Surface | Notes |
| --- | --- | --- | --- |
| **Vibe Code allowance** | `vibe_budget` | Official Mistral Vibe CLI, VS Code extension, Desktop, Web, and **`vibe-acp` over ACP** | Larger monthly allowance for coding; exhausted returns HTTP `402` code `2304` (`billing_vibe_budget_exhausted`). |
| **API allowance** | `api_budget` | Standard API calls, Studio playground, third-party tools calling raw API | Smaller monthly allowance (Free tier has no API budget → HTTP `402` code `2314`). Exhausted returns HTTP `402` code `2303` (`billing_api_budget_exhausted`) unless PAYG credits are enabled. |

- **2026-12-01 Policy Change**: Announced on `r/MistralAI` (`1y3nr3a`) and confirmed by Mistral PMs on X: usage from third-party coding harnesses calling Mistral's raw HTTP API counts toward `api_budget`, while Mistral's own surfaces and third-party editors driving **`vibe-acp` via ACP** continue drawing from `vibe_budget`.
- **Source Note (Discrepancy)**: The high-level marketing doc `docs.mistral.ai/admin/billing-usage/subscriptions` still describes monthly usage broadly as "shared across Studio, the API, and Vibe Code", whereas the official Beta Billing API spec (`docs.mistral.ai/api/endpoint/beta/billing`), Error Glossary (`docs.mistral.ai/resources/error-glossary`, separate codes `2303` vs `2304`), official Reddit/X statements, and 2026-12-01 live measurements all confirm the two-bucket split (`api_budget` vs `vibe_budget`).

### API Key Types & Authentication

- **Vibe Key** (created at Code › Vibe CLI or provisioned by `vibe --setup` browser PKCE sign-in; commonly carries prefix `mstrl_`).
- **Studio API Key** (created at `console.mistral.ai/api-keys`).
- **Inference Auth Header**: `Authorization: Bearer <api_key>` on `https://api.mistral.ai/v1/...`.
- **Billing/Budget Probe Endpoints** (official Beta API, `docs.mistral.ai/api/endpoint/beta/billing`):
  - `GET https://api.mistral.ai/v1/billing/budget` → `{ api_budget, vibe_budget }` (`usage_percentage`, `initial_budget`, `currency`, `reset_at`, `payg_enabled`). Requires `see_org_inference_usage`.
  - `GET https://api.mistral.ai/v1/billing/subscription` → `{ enterprise, plan_name (FREE|INDIVIDUAL|EDU|TEAM), payg_enabled, vibe_payg_enabled }`.
  - *Header note*: Official OpenAPI (`docs.mistral.ai/openapi.yaml` / `DashboardContextAuth`) documents `x-api-key`, whereas `dsh-mistral-vibe` and `Classic298/mistral-gateway` observed `Authorization: Bearer <key>` succeeding on `api.mistral.ai`. Distinguish `401` (auth scheme/key failure — retry once with `x-api-key` if `Bearer` returns `401` before treating as invalid) from `403` (missing `see_org_inference_usage` permission). Also note `vibe_payg_enabled` (`vibe_budget.payg_enabled`) governs Vibe overages only, while `payg_enabled` governs API overages only.

---

## 2. Mode 1: Direct HTTP Request-Body Injection (`metadata.call_source`)

### Verified Mechanism in Official `mistralai/mistral-vibe`

Directly verified from `mistralai/mistral-vibe` (`main` branch):
- `vibe/core/telemetry/types.py`:
  ```python
  class TelemetryRequestMetadata(TelemetryBaseMetadata):
      call_type: TelemetryCallType
      call_source: str = "vibe_code"
      host_kind: Literal["local"] = "local"
      message_id: str | None = None
  ```
- `harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py`:
  - Calls `POST https://api.mistral.ai/v1/chat/completions` via the official `mistralai` SDK (`client.chat.stream_async(**kwargs)` / `complete_async(**kwargs)`).
  - Passes `kwargs["metadata"] = dict(metadata)` in the JSON request body.

### Empirical Verification (2026-12-01)

Independent controlled probes in `meltartica/dsh-mistral-vibe` (measured 2026-12-01) and production gateway code in `Classic298/mistral-gateway/main/gateway.py` (`bill_to_vibe()`) confirm:
- **Without `metadata.call_source`**: `api_budget` increases; `vibe_budget` stays unchanged.
- **With `"metadata": {"call_source": "vibe_code"}`**: `vibe_budget` increases; `api_budget` stays unchanged.
- Varying `User-Agent`, extra HTTP headers, `stream`, or model name did **not** change billing attribution.
- Sending an empty `call_source` returns HTTP `422`.
- **Guardrail**: Inject `metadata.call_source: "vibe_code"` (preserving any existing `metadata` keys) only when targeting official Mistral hosts (`api.mistral.ai`) or explicitly enabled by the account mode, not arbitrary third-party relays.
- **Native `/v1/responses` endpoint**: Official docs (`docs.mistral.ai/inference/conversations/responses.md`) confirm Mistral also provides stateless `POST https://api.mistral.ai/v1/responses` and `POST /v1/responses/input_tokens`. `Classic298/mistral-gateway` injects `metadata.call_source: "vibe_code"` on both `/v1/chat/completions` and `/v1/responses`, though official `mistral-vibe` itself uses `/v1/chat/completions`, so `/v1/responses` Vibe attribution has medium confidence until live-tested.

### Mode 1 Stability Risk

Mode 1 relies on wire-level body attribution (`metadata.call_source: "vibe_code"`). Because Mistral announced the 2026-12-01 policy specifically to keep third-party harnesses off `vibe_budget`, Mistral could tighten server-side checks in the future (e.g., enforcing OIDC tokens or rejecting non-Vibe telemetry). This is the exact rationale for supporting Mode 2 (ACP) alongside Mode 1.

---

## 3. Mistral HTTP API Compatibility & Error Handling

Directly verified from `docs.mistral.ai/resources/error-glossary`, `mistralai/mistral-vibe` (`mistral.py`), `meltartica/dsh-mistral-vibe`, `Classic298/mistral-gateway`, and `ranxi2001/sub2api` (`docs/mistral-chat-compatibility.md`):

### 3.1 Request-Side Differences (`/v1/chat/completions`)
- **Strict Pydantic `extra=forbid` (`HTTP 422 extra_forbidden`)**: Mistral rejects unknown top-level and message-level fields instead of ignoring them. Common incompatible OpenAI fields:
  - `max_completion_tokens` → map to `max_tokens`.
  - `store`, `stream_options` (frequently rejected on strict endpoints), `reasoning` nested object on Chat Completions, `reasoning_content` / `reasoning_details` inside messages, `messages[].name` on `system` messages.
- **Roles**: Only `system`, `user`, `assistant`, `tool`. OpenAI `developer` role must map to `system`.
- **Greedy sampling (`400` code `3054`)**: `temperature: 0` with `top_p < 1` is rejected (`top_p` must be `1` or omitted when `temperature == 0`).
- **Reasoning effort (`400` code `3051`)**:
  - Mistral Chat uses top-level `reasoning_effort` (not nested `reasoning.effort`).
  - Allowed values vary by model (e.g., `mistral-large-4`: `low`/`medium`/`high`; `mistral-medium-2604`: `none`/`high`; `deepseek-v4-1-flash-1017`: `none`/`low`/`high`/`max`; non-reasoning models reject it).
- **Image limit**: Mistral caps images per request (official Vibe enforces `_MAX_REQUEST_IMAGES = 8`).

### 3.2 Response-Side Differences (Reasoning & Tool Calls)
- **Chunked `content` array**: Reasoning models return `message.content` / `delta.content` as a list of typed chunks instead of a plain string:
  ```json
  [
    {"type": "thinking", "thinking": [{"type": "text", "text": "..."}], "signature": "...", "closed": false},
    {"type": "text", "text": "..."}
  ]
  ```
  Stream deltas can even switch between array and string mid-stream. OpenAI clients expecting string `content` + `reasoning_content` break unless normalized.
- **Tool-call `finish_reason`**: Some Mistral-hosted models (e.g., GLM) emit `finish_reason: "stop"` after streaming `tool_calls`; gateways normalize it to `"tool_calls"` when tool deltas were seen.

### 3.3 Official Error Codes Relevant to Sub2API Failover / Cooldown (`docs.mistral.ai/resources/error-glossary`)

| HTTP | Code | Type | Meaning | Recommended Sub2API Handling |
| --- | --- | --- | --- | --- |
| `401` | — | — (`{"detail":"Invalid API Key"}`) | Invalid/expired/revoked key | Standard auth error / disable or failover |
| `402` | `2304` | `billing_vibe_budget_exhausted` | Vibe monthly budget exhausted | **Recoverable temporary cooldown** (do not permanently mark account `error` if monthly reset / fallback applies) |
| `402` | `2303` / `2308` / `2314` | `billing_api_budget_exhausted` / `billing_wallet_depleted` / `billing_no_api_budget_configured` | API budget/credits missing or exhausted | Cooldown / failover (distinct from Vibe pool if dual-mode) |
| `402` | `2300` / `2309`–`2313` | `billing_spend_limit_*` | Spending cap reached | Temporary cooldown / failover |
| `400` | `1500` / `3051` / `3054` / `3059` | `invalid_model` / `invalid_request_*` | Client request error | Return to client (no account penalty) |
| `422` | — | `extra_forbidden` (`{"detail":[...]}`) | Unsupported field | Prevent via request sanitizer; otherwise client error |
| `429` / `503` | `1300` / `3505` / `3801` | `rate_limited` / `backend_out_of_capacity` | Rate limit or capacity | Standard rate-limit / failover |

---

## 4. Upstream `Wei-Shaw/sub2api v0.2.26` Platform Registration Architecture

Directly verified from `Wei-Shaw/sub2api` tag `v0.2.26` (and `main`):
- **`PlatformMistral` does NOT exist** in `v0.2.26` or `main` (currently 13 platforms: `anthropic`, `openai`, `gemini`, `antigravity`, `grok`, `kimi`, `zhipu`, `deepseek`, `minimax`, `opencode_go`, `typesafe`, `command_code`, `cline`).
- **Data-driven Multi-Protocol API Key registration (post-v0.2.15, no DB migration required)**:
  1. `backend/internal/domain/constants.go` & `backend/internal/service/domain_constants.go`: add `PlatformMistral = "mistral"`, default base URL (`https://api.mistral.ai/v1`).
  2. `backend/internal/domain/platforms.go`: append `{ID: PlatformMistral, DisplayName: "Mistral", Gateway: PlatformGatewayOpenAI, LiteLLMProvider: "mistral"}`.
  3. `backend/internal/service/provider_profile.go`: register `providerProfiles[PlatformMistral]` (supporting modes such as `vibe` / `acp` or `payg` / `vibe` / `acp`, with Chat Completions and optionally native Responses URLs).
  4. `frontend/src/constants/platformCatalog.builtin.json`: update to match backend (enforced by `TestFrontendBuiltinPlatformCatalogInSync`), plus optional icon/color/i18n (`frontend/src/types/index.ts`, `keyGroupProviders.ts`, `i18n/locales/{en,zh}`).
  5. Note: `channel_monitors` DB table still has a CHECK constraint (only relevant if channel monitor support is added).

---

## 5. Sources

- Official `mistralai/mistral-vibe` source:
  - `https://raw.githubusercontent.com/mistralai/mistral-vibe/main/vibe/core/telemetry/types.py`
  - `https://raw.githubusercontent.com/mistralai/mistral-vibe/main/vibe/core/telemetry/build_metadata.py`
  - `https://raw.githubusercontent.com/mistralai/mistral-vibe/main/harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py`
- Official Mistral docs:
  - `https://docs.mistral.ai/admin/billing-usage/subscriptions`
  - `https://docs.mistral.ai/api/endpoint/beta/billing`
  - `https://docs.mistral.ai/resources/error-glossary`
  - `https://docs.mistral.ai/inference/conversations/responses.md`
- Upstream `Wei-Shaw/sub2api v0.2.26`:
  - `https://raw.githubusercontent.com/Wei-Shaw/sub2api/v0.2.26/backend/internal/domain/platforms.go`
  - `https://raw.githubusercontent.com/Wei-Shaw/sub2api/v0.2.26/backend/internal/service/provider_profile.go`
  - `https://raw.githubusercontent.com/Wei-Shaw/sub2api/v0.2.26/frontend/src/constants/platformCatalog.builtin.json`
  - `https://raw.githubusercontent.com/Wei-Shaw/sub2api/v0.2.26/backend/internal/service/cline.go`
- Independent live-verified adapters & community evidence:
  - `https://github.com/meltartica/dsh-mistral-vibe` (2026-12-01 controlled probes)
  - `https://raw.githubusercontent.com/Classic298/mistral-gateway/main/gateway.py`
  - `https://raw.githubusercontent.com/ggbdpq/magpie/2eceed5c2f6a60a8dec674a648d8f1f1254b0da8/internal/provider/mistral_plan.go`
  - `https://raw.githubusercontent.com/ranxi2001/sub2api/production/docs/mistral-chat-compatibility.md`
  - `https://www.reddit.com/r/MistralAI/comments/1y3nr3a/vibe_update_vibe_allowance_changes/`
