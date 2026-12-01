# DeepSeek Independent Audit: Routing `POST /v1/systemone` to Gemini Decisions

Read-only independent cross-check. I did not read `research/systemone-bridge-glm.md`.

## 0. Method and provenance

- Cloned pristine `Wei-Shaw/sub2api` with unauthenticated HTTPS, tag `v0.2.26`; `git rev-parse HEAD` returned `9494105c7e350937a61bd78b3f913a5a10867f58`.
- Read every upstream file required by the task in full, plus tests, route middleware, pricing, and text-control helpers.
- Read our patch `plugins/gemini-decisions/patches/gemini-decisions.patch`, `research/google-decisions-api-spec.md`, and `.trellis/spec/backend/gemini-decisions.md`.
- Fetched the live primary docs on 2026-11-30 because the repo spec is incomplete: `https://aistudio.google.com/api-reference/decisions`, `https://aistudio.google.com/api-reference/decisions/create-decision`, `https://codelabs.developers.google.com/getting-started-with-gemini-decisions-api`, and TypeSafe `https://api.typesafe.ai/openapi.json` (OpenAPI `0.2.0`, `info.version` `0.2.0`).

Two evidence deltas matter for this design:

1. `research/google-decisions-api-spec.md:20-28` shows answers as `{type, confidence}` only. The live reference and codelab prove the real answer objects are `NoulAnswer{noul,confidence}`, `ChoiceAnswer{choice,probabilities,confidence}`, `ScoreAnswer{score,probabilities,legend,confidence}`. The repo spec must be amended.
2. `AI_STUDIO`'s live reference requires `instructions` on all three question types, requires 2–255 `choice` options, and requires 2–255 `score` levels; TypeSafe allows omitted/null instructions, empty choice criteria, and one score level. The destination is strictly narrower. A faithful bridge cannot be a pure field rename.

## 1. Exact `v0.2.26` System One schema and validation

### 1.1 Wire contract (resolved against the TypeSafe OpenAPI)

From `https://api.typesafe.ai/openapi.json` (`SystemOneRequest`, `Question`, `NoulQuestion`, `ChoiceQuestion`, `ScoreQuestion`):

| Field | TypeSafe `v0.2.26` reality | Notes |
| --- | --- | --- |
| `model` | required string; examples `jev-latest` | The gateway validator additionally pins it to `jev-latest` |
| `state` | required `string \| object \| array` | "The content all questions in this request refer to" |
| `questions` | required object, `minProperties: 1`, values are one of `noul` / `choice` / `score` / `box` | Map key = caller-chosen answer name |
| `assets` | optional object, image placeholders | Unknown to the Go validator, therefore accepted and forwarded |
| `noul.instructions` | optional, nullable `string \| object \| array` | Not required |
| `noul.criteria` | nullable `{true?: string\|object\|array\|null, false?: ...}` | Extra keys allowed |
| `choice.instructions` | optional, nullable | Not required |
| `choice.criteria` | required object, 1..255 entries, each value `string\|object\|array\|null` | Go validator accepts an empty object |
| `score.instructions` | optional, nullable | Not required |
| `score.criteria` | required array, 1..10 entries, each `string\|object\|array` | Go validator has no upper bound |

`SystemOneResponse`: required `model` (the model that answered, may differ from the alias), required `answers` (`minProperties: 1`, keyed by question name, discriminated by `type`), required `usage` with required `input_tokens` and `output_tokens`.

### 1.2 Validation algorithm, in order

`backend/internal/pkg/typesafe/systemone.go:25-70`:

1. `json.Unmarshal` into `systemOneEnvelope{model,state,questions,stream}` (`:13-18`). Any invalid JSON → `invalid JSON request` (`:26-29`).
2. `checkSystemOneObjectKeys(body, "request", {model,state,questions,stream})` (`:33-35`). This rejects any duplicate key at the request level and any non-canonical case spelling of a known field (`:173-202`). Example: `{"model":"jev-pro","MODEL":"jev-latest",...}` is rejected even though `encoding/json` would silently prefer the last value.
3. `model` must be a JSON string whose trimmed value is non-empty (`:37-40`, `:144-150`). It is not trimmed before comparison, so `" jev-latest "` fails.
4. `model` must equal exactly `"jev-latest"`; anything else returns `model must be jev-latest` (`:41-43`).
5. `state` must be present and a JSON string, object, or array (`:44-46`, `:152-166`). `null`, numbers, and booleans fail with `state is required` / `state must be a string, object, or array`.
6. `questions` must parse as a non-empty object whose first byte is `{` (`:47-51`). `null`, `[]`, and `{}` fail with `questions must be a non-empty object`.
7. The `questions` map itself is key-checked for duplicates only (`canonical == nil`, `:52-54`). Question IDs are arbitrary strings; case variants are distinct IDs.
8. `stream`: absent or `null` accepted; otherwise must unmarshal as a boolean; `true` returns `ErrStreamingUnsupported` (`:55-63`, `:11`). `false` is accepted.
9. Every question is validated (`:64-68`).

`validateQuestion` (`:72-134`):

1. Must be a JSON object (`:79-81`).
2. Only canonical keys `type`, `instructions`, `criteria` are allowed (case variants and duplicates rejected) (`:82-84`, `:20-23`).
3. `type` is a required non-empty string (`:85-88`); it is not trimmed, so `" noul "` fails the switch.
4. `instructions`: absent or `null` accepted; otherwise must be string/object/array (`:89-93`, `:136-142`).
5. `noul` (`:96-109`): absent or `null` criteria accepted. Otherwise criteria must be an object. Only `true` and `false` values are validated; each must be string/object/array via `validateOptionalDescription`, so `null` is allowed. Other keys (e.g. `"extension": 42`) are ignored and therefore accepted/forwarded.
6. `choice` (`:110-119`): criteria must be an object. `null` fails (`criteria == nil`); `[]` fails; `{}` is accepted. Every value must be string/object/array/null.
7. `score` (`:120-129`): criteria must be an array with at least one item. Zero items, a map, `null`, and any non-string/object/array item fail.
8. Any other type → `unsupported type` (`:130-132`). `box` is rejected by the gateway even though TypeSafe defines it.

No duplicate-key or case-variant check is applied inside `noul.criteria`. `{"true": ..., "TRUE": ...}` is accepted and forwarded; upstream may read it differently. This is a pre-existing native risk, not a bridge-specific one.

### 1.3 Response decoding and native relay

- `backend/internal/pkg/typesafe/client.go:64-67`: bounded at 4 MiB; `ErrSystemOneResponseTooLarge`.
- `:69-99`: reads at most 4 MiB + 1, rejects invalid JSON and non-object bodies (`null` included), tolerates a missing/non-string `model`, tolerates any `usage` shape, and returns the body bytes verbatim.
- `:101-129`: usage counts accept integers, floats, numeric strings; `<= 0` or non-numeric → 0; values are rounded and capped at `1<<40`.
- The gateway route does not use `Evaluate` (`:131-173`); `Evaluate` is the content-moderation client and only understands `noul`. The route uses `ForwardSystemOne`, a raw relay.

### 1.4 Native forwarding and error behavior (baseline the bridge must match or deliberately diverge from)

`backend/internal/handler/gateway_systemone.go:39-250`:

| Stage | Lines | Behavior |
| --- | --- | --- |
| Auth / subject | `:41-50` | Anthropic-style `h.errorResponse` 401/500 |
| Body | `:57-65` | `readLenientJSONRequestBodyWithPrealloc`; native 408/503 via `handleRequestBodyReadError`, else 400 |
| Validation | `:66-70` | `typesafe.ValidateSystemOneRequest`; 400 `invalid_request_error` |
| Composite platform | `:71-76` | only `PlatformTypeSafe`, or `PlatformComposite` resolving to TypeSafe; else 404 `not_found_error` `"System One is only available for TypeSafe and compatible Composite groups"` |
| Text controls | `:77-80` | `checkSecurityAudit(... ContentModerationProtocolTypeSafeSystemOne ...)`, `anthropicSecurityAuditError` |
| Pricing/channel | `:82-88` | freeze pricing time; channel mapping on `model` |
| Slots/billing | `:91-122` | user slot, billing eligibility, inflight reservation |
| Selection | `:124-197` | stateless, exclusions = failed IDs only, profit veto |
| Forward | `:200-204` | one attempt per account |
| Upstream error | `:228-235` | 400/413/422 keep the upstream status; every other status becomes 502; message is the fixed `"TypeSafe rejected the request"`; the upstream body is not relayed |
| Response too large | `:238-240` | 502 fixed message |
| Success | `:246` | `c.Data(status, result.ContentType, result.Body)`; `Content-Type` sanitized by `service/gateway_systemone.go:185-194` |

`backend/internal/service/gateway_systemone.go:34-113`:

- Account must be TypeSafe and `AccountTypeAPIKey` (`:36-38`).
- `api_key` credential required (`:39-42`); base URL validated (`:43-46`).
- `mappedModel := firstNonEmpty(account.GetMappedModel("jev-latest"), "jev-latest")` (`:47`); the body is rewritten only when mapped != `jev-latest` (`:48-55`).
- `result.Model` is always `typesafe.JevLatestModel`, even for a mapped upstream (`:104`). This is the precedent for "client model stays jev-latest".
- `result.UpstreamModel` is populated only when a mapping applied; otherwise it is `""` (`:49-55`, `:105`).
- Non-2xx policy: 400/413/422 → `SystemOneUpstreamError` with no account-state mutation (`:117-124`, `:151-154`); all others call `RateLimitService.HandleUpstreamError` once and fail over when retryable or the policy disabled the account (`:156-179`). 401 is tagged `typesafe_api_key_rejected` (`:173-177`).

## 2. Field-by-field translation matrix

### 2.1 Request: System One -> Gemini Decisions

Decision IDs below are references for Section 6; the recommendation is marked.

| # | System One field | Decisions field | Required translation | Source |
| --- | --- | --- | --- | --- |
| R1 | `model` (`"jev-latest"`) | `model` (required string) | Always rewrite to the effective decisions model (default `gemini-decision-1`; channel/account mapping may override). Never forward `jev-latest` to Google. | `systemone.go:41-43`; live `create-decision` `model` |
| R2 | `state` string | `input` string | Copy verbatim. | TypeSafe OpenAPI `SystemOneRequest.state`; Decisions `input` string |
| R3 | `state` object/array | `input` string or content blocks | Not representable as-is: Google content blocks require `type` (`text`, `image`, `audio`, `video`, `document`). Recommended: compact-JSON-encode objects/arrays to one `input` string, lossless for text semantics; reject if `assets` is present or if the state contains a TypeSafe asset placeholder. Alternative: reject all non-string states. | live `create-decision` `DecisionInputContent` (every block has required `type`); TypeSafe `state` arbitrary object/array |
| R4 | `questions` map | `questions` map | Copy keys; enforce 1..1000 (Google max). Google allows only `noul`, `choice`, `score`; `box` is already rejected natively. | TypeSafe OpenAPI `minProperties:1`; live `questions` "at least 1 question"; repo spec 1–1,000 |
| R5 | `type` | `type` | Identity. | both schemas |
| R6 | `instructions` absent/`null` | required | Must reject locally with 400: Google requires at least one instruction content block for `noul`, `choice`, and `score`. | `systemone.go:89-93`; live `NoulQuestion`/`ChoiceQuestion`/`ScoreQuestion` `instructions` required |
| R7 | `instructions` string | string | Copy verbatim. | both |
| R8 | `instructions` object/array | `DecisionInstructionContent` or array | Only representable if each block is `{type:"text", text:"..."}`. Recommended: accept that shape; reject any other object/array (do not guess). | live `DecisionInstructionContent` |
| R9 | `noul.criteria` absent/`null` | absent | Drop. | both |
| R10 | `noul.criteria.true` / `.false` | `criteria.true_description` / `false_description` | Rename keys. Google values are `string` only; reject non-string descriptions (or JSON-stringify, but that changes the rubric semantics). Extra keys (e.g. `extension`) are not representable; reject or drop. | `systemone.go:105-109`; live `NoulQuestion.criteria` `Criteria{true_description,false_description}` |
| R11 | `choice.criteria` | `choice.criteria` | Google requires 2–255 options with non-empty IDs, values optional descriptions. TypeSafe allows `{}` and 1 option; reject `<2`. Non-string description values: reject (Google documents descriptions as strings). | `systemone.go:110-119`; live `ChoiceQuestion.criteria` "between 2 and 255 options" |
| R12 | `score.criteria` | `score.criteria` | Google requires a `string array` with 2–255 non-empty levels. TypeSafe allows 1..10 and object/array levels; reject `<2`, `>255`, and every non-string level (or JSON-stringify; recommend reject). | `systemone.go:120-129`; live `ScoreQuestion.criteria` |
| R13 | `stream` | absent | Google has no `stream`. `true` is already rejected by the native validator; `false`/`null` must be dropped from the outbound body (unknown fields are not part of the Decisions schema). | `systemone.go:55-63` |
| R14 | `assets` | none | Reject 400. TypeSafe image placeholders have no Decisions equivalent; Google expects inline media content blocks. The native gateway already drops `TypeSafe-Danger-Zone-*` headers, so assets are not usable through Sub2API anyway. | TypeSafe OpenAPI `Asset`; `service/gateway_systemone.go:50-62` (only Authorization/Content-Type are set) |
| R15 | unknown top-level/question fields | none | Google's schema has no extension mechanism. Recommended: reject locally with a clear 400 ("field not representable by Decisions") rather than silently stripping client intent. At minimum never forward them. | `systemone.go:173-202` (extensions deliberately allowed upstream) |
| R16 | `model` alias `gemini-decision-1` / `models/gemini-decision-1` | n/a | Today both fail the native validator (`model must be jev-latest`). The bridge should continue to accept only `jev-latest` (Decision D1). | `systemone.go:41-43`; `handler/gateway_systemone.go:66-70` |

Translation mechanics: use a decoded `map[string]json.RawMessage` tree and re-marshal, like `geminidecisions.RewriteModel` does (`plugins/gemini-decisions/patches/gemini-decisions.patch:301-313`), so exact JSON numbers in `state`/criteria are preserved. Do not decode into `any` and re-encode floats.

### 2.2 Response: Gemini Decisions -> System One

| # | Decisions response | System One response | Rule |
| --- | --- | --- | --- |
| S1 | `answers` map keyed by question ID | `answers` map, same keys | Copy keys verbatim. Both APIs key by caller-defined ID. |
| S2 | `NoulAnswer{noul, confidence}` | `NoulAnswer{noul}` | Copy `noul` exactly. `confidence` is extra; TypeSafe's schema does not set `additionalProperties:false`, so keeping it is tolerated. If strictness is required, drop `confidence` for `noul` only. |
| S3 | `ChoiceAnswer{choice, probabilities, confidence}` | `ChoiceAnswer{choice, confidence, probabilities}` | Copy verbatim; field sets match. |
| S4 | `ScoreAnswer{score, probabilities, legend, confidence}` | `ScoreAnswer{score, confidence, legend, probabilities}` | Copy verbatim; field sets match. |
| S5 | no top-level `model` | required `model` | Synthesize. Recommended: the concrete upstream model that answered (`gemini-decision-1`, or the account-mapped relay model). System One defines `model` as "name of the model that answered", and native TypeSafe returns its real model (e.g. `jev-1.13.0`), not the alias. |
| S6 | `usage.total_input_tokens` | `usage.input_tokens` | Recommended: `total_input_tokens` (Google bills the full prompt at one rate). Do not subtract `total_cached_tokens` for the client-facing count. Cached tokens are expected to be 0 for Decisions (no context caching). |
| S7 | `usage.total_output_tokens`, `total_thought_tokens` | `usage.output_tokens` | Recommended: `total_output_tokens + total_thought_tokens` (0 today), matching the gateway billing projection in `geminidecisions.ParseUsage` (`patch:315-330`). |
| S8 | `prompt_feedback.block_reason` with empty `answers` | no equivalent | Must not emit a 200 with empty answers: `answers` requires at least one entry. Convert to an error (400/422; Decision D9) with the System One envelope. |
| S9 | extra top-level fields | none | Drop. |
| S10 | missing answer for a requested ID, or answer `type` mismatch | n/a | Recommended: 502 (upstream produced a response the bridge cannot faithfully represent). `typesafe.Evaluate` treats any missing `noul` answer as invalid (`client.go:164-171`), so lenient passthrough would break strict clients. |

Mechanics: decode the response into `map[string]json.RawMessage`; build `{"model": <synthesized>, "answers": <decoded map>, "usage": {...}}` with `json.RawMessage` for each answer so numbers stay exact. This mirrors `RewriteModel`.

### 2.3 Error envelope translation

| Source | Shape | Bridge recommendation |
| --- | --- | --- |
| System One / Anthropic gateway | `{"type":"error","error":{"type":"...","message":"..."}}` (`handler/gateway_handler.go:2160-2174`) | All local admission, billing, concurrency, audit, and selection errors must use this shape. Reuse `h.errorResponse`, `h.handleConcurrencyError`, `h.anthropicSecurityAuditError`. |
| TypeSafe upstream | `{"detail": "..."}` for 400, `{"detail":[{loc,msg,type}]}` for 422 (TypeSafe OpenAPI `HTTPBadRequestError`, `HTTPValidationError`) | Not seen by clients on the native route: `gateway_systemone.go:228-235` masks all upstream errors. |
| Google upstream | standard `{"error":{"code":<int>,"message":"...","status":"..."}}` (repo spec `google-decisions-api-spec.md:47`; Google API convention) | Never relay the Google envelope to a System One client. Recommended mapping: 400/413/422 preserve status with `type:"invalid_request_error"` and the sanitized Google `message`; 401/403/429/5xx → 502 `upstream_error` with a fixed message, matching native System One's masking policy. Record the real upstream status via `service.SetOpsUpstreamError` before masking. |
| Native Decisions route today | writes the Google status + body verbatim (`patch:222-227` for `GeminiDecisionsUpstreamError`, `patch:201-227`) | Do not reuse this policy for the bridge; it is correct for `/v1beta`, wrong for `/v1/systemone`. |

## 3. Routing and trigger analysis on `POST /v1/systemone`

### 3.1 The `/v1` chain, exactly

`backend/internal/server/routes/gateway.go:199-209`:

1. `groupBodyLimit` (`:42-48`): `textBodyRoutes` contains `"/v1/systemone"` (`:36-41`), so the request gets `textBodyLimit` = `cfg.Gateway.TextMaxBodySize`, default 32 MiB (`config/config_test.go:240`). All other `/v1` routes get `bodyLimit`.
2. `clientRequestID`
3. `opsErrorLogger`
4. `endpointNorm` → `GetInboundEndpoint` = `/v1/systemone` (`handler/endpoint.go:100-101`).
5. generic API-key auth (`gin.HandlerFunc(apiKeyAuth)` at `:204`); this is the non-Google middleware, so a Gemini group is authenticated exactly like `/v1/messages`.
6. `GET /sub2api/billing` is registered after auth (`:205`), then `groupModelAllowlist` (`:206`).
7. `rejectConflictingFields` (`:207`).
8. `compositeTarget` (`:208`) — the generic composite middleware, not `compositeGeminiTarget`.
9. `requireGroupAnthropic` (`:209`) — only checks group assignment; it does not reject non-Anthropic platforms (`server/middleware/middleware.go:143-159`). Its Anthropic writer fires only for ungrouped keys.
10. `gateway.POST("/systemone", h.Gateway.SystemOne)` (`:220`).

Notes that matter:

- `groupModelAllowlist` reads every body `model` candidate (case variants and duplicates) and checks the group allowlist against the client-written model (`server/middleware/group_model_allowlist.go:31-88`, `:112-123`). A bridged client therefore must be allowlisted under `jev-latest`, not `gemini-decision-1`. On `/v1/systemone` its rejection writer is the OpenAI writer (`:146-158`: not `/v1beta`, not `/messages`), a pre-existing envelope quirk.
- `compositeTarget` resolves with endpoint `compositeRouteEndpointForPath("/v1/systemone")` = `"any"` (`gateway.go:689-710` default branch; `service/composite_model_route.go:15-22` has no `systemone` endpoint class).
- **Composite body rewrite trap**: when a composite route matches and `decision.UpstreamModel != model`, `compositeTarget` rewrites the top-level `model` in the request body (`gateway.go:615-621`). A route `jev-latest -> gemini-decision-1` therefore delivers `{"model":"gemini-decision-1", ...}` to the System One handler, and `ValidateSystemOneRequest` rejects it at `gateway_systemone.go:66-70`. This is incompatible with the "accept jev-latest only" policy unless the composite route keeps `UpstreamModel` empty or equal to the public model.
- Composite route matching requires the route endpoint to equal the request endpoint or be `any` (`service/composite_route_resolver.go:182-230`). A route stored with endpoint `gemini` will not match `/v1/systemone`; an `any` route (or empty endpoint, normalized to `any` at `composite_model_route.go:102-118`) will.
- `getGroupPlatform` (`gateway.go:559-570`) returns the resolved composite target platform when set, otherwise the group platform. This is the correct dispatch predicate.

### 3.2 Behavior matrix today (pristine v0.2.26)

| Group | Body `model` | What happens today |
| --- | --- | --- |
| `PlatformTypeSafe` | `jev-latest` | Valid; forwarded to `/v1/systemone`; native path. |
| `PlatformTypeSafe` | `gemini-decision-1` or `models/gemini-decision-1` | 400 `model must be jev-latest` (`gateway_systemone.go:66-70`). |
| `PlatformTypeSafe` | account-mapped custom upstream (`decision-model-preview`) | Body must still say `jev-latest`; the account mapping rewrites only the outbound body (`service/gateway_systemone.go:47-55`). |
| `PlatformGemini` | `jev-latest` | 404 `not_found_error` `"System One is only available for TypeSafe and compatible Composite groups"` (`gateway_systemone.go:71-76`). |
| `PlatformGemini` | `gemini-decision-1` | 400 before the platform gate (validator fails first). |
| `PlatformComposite` resolving TypeSafe (detector or explicit route) | `jev-latest` | Native path succeeds. |
| `PlatformComposite` resolving Gemini | `jev-latest` | 404 (the gate only allows TypeSafe or Composite→TypeSafe). |
| `PlatformComposite` resolving Gemini | `gemini-decision-1` | 400 at the validator. |
| `PlatformComposite` with `UpstreamModel=gemini-decision-1` on the route | `jev-latest` (rewritten to `gemini-decision-1`) | 400 at the validator. |
| `PlatformAnthropic`/OpenAI/etc. | any | 404 (platform gate) if the body is valid; 400 otherwise. |

`model` semantics: `models/gemini-decision-1` is not normalized on this route; there is no `ExtractModel`/`TrimPrefix` step in the native System One handler, unlike `/v1beta/decisions` (`patch:74-75`). Custom mapped models only exist as account credential mappings keyed by `jev-latest`; the client model never changes.

### 3.3 Proposed trigger (one dispatch, no native edits)

Replace the route registration with a wrapper:

```go
gateway.POST("/systemone", func(c *gin.Context) {
    if getGroupPlatform(c) == service.PlatformGemini {
        h.Gateway.SystemOneDecisions(c)
        return
    }
    h.Gateway.SystemOne(c)
})
```

- `PlatformTypeSafe` groups → native handler, byte-for-byte unchanged. No edit to `handler/gateway_systemone.go`, `service/gateway_systemone.go`, or `pkg/typesafe`.
- `PlatformGemini` groups → bridge.
- `PlatformComposite` → whichever platform the existing composite resolver picked. `jev-latest` with no explicit route resolves to TypeSafe via `DetectModelPlatform` (`service/composite_platform.go:203-204`), so native behavior is preserved automatically. A bridge requires an explicit `any`-endpoint route whose public model is `jev-latest`, target `gemini`, and upstream model empty/`jev-latest` (see the rewrite trap). `gemini-decision-1` resolves to Gemini (`composite_platform.go:183-185`) but is then rejected by the validator, so it cannot be used to force the bridge on this route.
- Other platforms → unchanged native 404.

Defense in depth inside the bridge: re-check `effectiveAPIKeyPlatform(c, apiKey) == service.PlatformGemini` (`handler/composite_platform.go:51-61`) after reading the body and return the native 404 message otherwise.

## 4. Billing, endpoint metadata, and controls

### 4.1 Endpoint metadata

| Field | Bridge value | Evidence |
| --- | --- | --- |
| `InboundEndpoint` | `/v1/systemone` | `endpoint.go:100-101`; `InboundEndpointMiddleware` (`:282-294`) |
| `UpstreamEndpoint` | `/v1beta/decisions` | `GetUpstreamEndpoint` prefers the gin-context actual endpoint (`endpoint.go:339-345`). Call `setActualUpstreamEndpoint(c, EndpointGeminiV1BetaDecisions)` in the bridge handler; no edit to `DeriveUpstreamEndpoint` is needed. The existing patch constant is `patch:10-11`. |
| Response `Content-Type` | `application/json` only | Same reason as native Decisions: never relay an upstream label (`patch` spec §3). |

If the upstream endpoint were left to derivation, `DeriveUpstreamEndpoint(inbound="/v1/systemone", platform=Gemini)` returns `/v1beta/models` (`endpoint.go:236-240`), mislabeling usage. The actual-endpoint override is the minimal fix.

### 4.2 Quota platform

`service.QuotaPlatform` (`service/gateway_usage_billing.go:76-90`): ForcePlatform → resolved composite target → group platform; a Composite group with no resolution returns `""`. For the bridge:

- Gemini group → `gemini`.
- Composite resolving Gemini → `gemini` (the composite resolver sets `ResolvedTargetPlatform`).
- Never `typesafe` for a bridged request; that would charge the wrong user×platform quota.

`recordUsageCore` falls back to `PlatformFromAPIKey` only when the handler-supplied `QuotaPlatform` is empty (`:870-879`), and a Composite fallback uses `account.Platform` (`:876-878`) — also `gemini`. So explicit supply is correct but not strictly required for Gemini groups.

### 4.3 Billing model selection (the exact trap)

`recordUsageCore` (`gateway_usage_billing.go:776-903`):

1. `billingModel := s.recordUsageBillingModel(ctx, apiKey, result, input.ChannelUsageFields)` (`:803`).
2. `recordUsageBillingModel` (`:927-946`):
   - `concreteBillingModel = forwardResultBillingModel(result.Model, result.UpstreamModel)`.
   - `forwardResultBillingModel` returns `result.Model` whenever it is non-empty (`service/usage_log_helpers.go:32-37`). **`result.UpstreamModel` is only used when `result.Model` is empty.**
   - Channel overrides: `channel_mapped` → `ChannelMappedModel`; `requested` → `OriginalModel` (`:930-935`).
   - Composite alias guard: if the billing model is a public alias with no explicit channel price, fall back to the concrete model (`:940-942`, `:1108-1117`).
   - Unpriced fallback: only if the chosen model resolves no token price at all (`:943-945`, `:1122-1137`).
3. Cost: `calculateRecordUsageCost` → `calculateTokenCost` → `BillingService.CalculateTokenCostForRequest` (`:1290-1323`). A pricing lookup error logs and returns `&CostBreakdown{ActualCost: 0}` (`:1318-1321`) — silent $0.
4. Usage log: `Model = result.Model`; `RequestedModel = result.Model`, overridden by `input.OriginalModel` when non-empty (`:807-810`, `:1360-1361`).

Consequence: a bridge that sets `result.Model = "jev-latest"` and `result.UpstreamModel = "gemini-decision-1"` bills **jev-latest**, not the decisions model. Setting only `UpstreamModel` never changes the bill. To bill the real upstream you must either set `result.Model` to the concrete decisions model or configure an explicit channel price.

Recommended bridge mapping:

- `ForwardDecisions` is called with `model = effective decisions model` (`gemini-decision-1` or the composite/channel-mapped model), so `result.Model = gemini-decision-1`.
- `clientRequestedUsageFields(c, channelMapping, clientModel="jev-latest", result.UpstreamModel)` supplies `OriginalModel = jev-latest`; `UsageLog.RequestedModel` becomes `jev-latest`, `UsageLog.Model` becomes `gemini-decision-1`.
- `inflight` estimation must also use `gemini-decision-1` (`handler/gateway_inflight_reservation.go:26-34`), otherwise the reserve is 42% of the real cost.

### 4.4 Pricing, exact behavior

| Model | Fallback input | Fallback cache-read | Fallback output | Source |
| --- | --- | --- | --- | --- |
| `jev-latest` | $0.042 / 1M | unset (0) | $0 | `service/billing_service.go:797-801`; exact branch `:1167-1169` |
| `gemini-decision-1` | $0.10 / 1M | $0.10 / 1M | $0 | patch `:444-449`; exact branch `:456-459` |
| any other `gemini-*` | no family match; `ErrModelPricingUnavailable` → $0 cost | — | — | `billing_service.go:1228-1251` only matches 3.1-pro/3.6/3.7/3.8-flash/4-carbon/4-argon/4-hydrogen; `gateway_usage_billing.go:1318-1321` |

- The exact-name branch is mandatory: without it, an unknown `gemini-decision-1` falls through to `ErrModelPricingUnavailable` and bills $0. The patch's branch is correct.
- Priority: LiteLLM/dynamic pricing (`billing_service.go:1563-1605`), then channel/group pricing (`resolveChannelPricing`, `gateway_usage_billing.go:1170-1182`), then the fallback. Group/channel overrides remain higher priority, as required.
- Cache: the patch sets `CacheReadPricePerToken = 0.10/1M` because Google bills cached and uncached input at the same rate; with `ParseUsage` subtracting cache from `InputTokens`, total cost stays `$0.10 × total_input_tokens`.
- `upstreamPriceFactor` applies only when no channel price exists (`gateway_usage_billing.go:1013-1017`), so a configured channel price is final.
- Recommendation: bill the concrete upstream model. Billing `jev-latest` undercharges 58% ($0.042 vs $0.10 per 1M). If product wants the TypeSafe list price to be the customer price, that is a deliberate margin decision, not a technical default — see D2.

### 4.5 Content moderation and prompt audit

Bridged inbound bodies are System One bodies. Reuse the existing native protocol, `service.ContentModerationProtocolTypeSafeSystemOne` (`service/content_moderation.go:59`), for both moderation and prompt audit:

- `content_moderation_input.go:49-52` → `collectSystemOneInput`, which moderates question IDs, every question field except `type`, unknown top-level extension fields, and the `state` (`:68-100`+).
- `securityaudit/prompt_snapshot.go:109-110` → `extractSystemOneSegments`, which collects question IDs, instructions/criteria/other question fields in sorted order, unknown top-level fields, and `state` last (`:125-168`).
- `buildContentModerationInput` (`handler/content_moderation_helper.go:83-117`) records `Endpoint=/v1/systemone`, `Provider=gemini` (resolved composite target overrides the group platform at `:93-95`), `Model=jev-latest` (client-requested model), `Protocol=typesafe_systemone`.

This requires **zero** new moderation/audit code and avoids a second extractor. Do not audit the translated Decisions body: auditing the exact client body is more faithful, and the bridge translation is deterministic.

Consequence of the `assets` rejection (R14): native `collectSystemOneInput` and `extractSystemOneSegments` walk unknown top-level fields, so a native TypeSafe request with `assets.data_base64` can push base64 text into moderation/audit. Rejecting `assets` on the bridge prevents that leak for bridged traffic. (The native path keeps its pre-existing behavior; out of scope.)

## 5. Minimal anti-bloat architecture and overlap audit

### 5.1 Reuse, do not duplicate

| Existing symbol | Reuse in the bridge | Rationale |
| --- | --- | --- |
| `(s *GeminiMessagesCompatService) ForwardDecisions` (`patch:558-...`) | Yes, unchanged | Owns URL construction, `x-goog-api-key`, proxy, header overrides, one attempt per account, 400/413/422 policy, failover classification, 4 MiB bounded read, `ParseUsage`, and non-replay. A bridge forwarder would copy ~180 lines. |
| `IsGeminiDecisionsAccount` (`patch:532-535`) | Yes | Same account predicate: `PlatformGemini && AccountTypeAPIKey`. |
| `(s *GatewayService) GeminiDecisionsExclusions` (`patch:537-556`) | Yes | Same pre-selection filtering of Vertex/OAuth/Antigravity accounts. |
| `geminidecisions.ParseUsage` (`patch:315-330`) | Yes, transitively through `ForwardDecisions` | Same snake_case usage projection and cache split. |
| `geminidecisions.RewriteModel` (`patch:301-313`) | Yes, transitively | Account mapping of the outbound model. |
| `mergeAccountIDSets` (`handler/gemini_cached_contents_handler.go:831-840`) | Yes | Same exclusion merge. |
| `typesafe.ValidateSystemOneRequest` | Yes, for the bridge's client-model contract | No fork: `jev-latest` is exactly the System One contract. |
| `typesafe_systemone` moderation/audit protocol | Yes | Section 4.5. |
| Existing `gemini-decision-1` price card | Yes | Section 4.4. |
| `EndpointGeminiV1BetaDecisions` | Yes | `patch:10-11`. |

### 5.2 One handler loop, two wire profiles

The current `GeminiV1BetaDecisions` loop is ~180 lines (`patch:51-227`). Copying it for System One would duplicate selection, slots, billing, inflight, profit veto, failover, usage snapshot, and non-replay. Instead extract one core in the plugin-owned handler file:

```go
type decisionsEnvelope uint8 // google | systemone

type decisionsWire struct {
    protocol        string
    envelope        decisionsEnvelope
    normalize       func(body []byte) (clientModel, baseModel string, wireBody []byte, err error)
    projectResponse func(requestBody, responseBody []byte, clientModel, upstreamModel string) ([]byte, error)
    projectError    func(status int, body []byte) (int, []byte)
    upstreamEndpoint string
}

func (h *GatewayHandler) serveDecisions(c *gin.Context, wire decisionsWire)
```

The core owns: body read, `normalize`, platform admission, audit on the **client** body, pricing freeze, channel mapping on `baseModel`, slots, billing eligibility, inflight (`baseModel`), exclusions, selection (`model = baseModel`), eligibility recheck, `ForwardDecisions(..., effectiveModel, wireModel, wireBody)`, success/error projection, `setActualUpstreamEndpoint`, usage recording with `HashUsageRequestPayload(clientBody)` and `clientRequestedUsageFields(..., clientModel, result.UpstreamModel)`.

The envelope switch exists once, for the four places where output shape differs:

| Concern | Google envelope (native `/v1beta`) | System One envelope (bridge) |
| --- | --- | --- |
| Admission/billing/selection error | `googleError` / `googleErrorWithType` | `h.errorResponse` / `h.errorResponseWithCode` |
| Concurrency | `googleConcurrencyError` (`handler/gemini_v1beta_handler.go:987-990`) | `h.handleConcurrencyError(c, err, slot, false)` |
| Audit | `googleSecurityAuditError` (`handler/security_audit_errors.go:98-...`) | `h.anthropicSecurityAuditError` (`:64-...`) |
| Failover exhausted | `h.handleGeminiFailoverExhausted` (`handler/gemini_v1beta_handler.go:881-921`) | `h.handleFailoverExhausted(c, err, account.Platform, false)` (`handler/gateway_handler.go:1961-2001`) |
| Terminal upstream error | passthrough status + body (`patch:222-227`) | `projectError`: System One envelope, Section 2.3 |

Two bodies must be kept distinct in the core: `clientBody` (audit + `HashUsageRequestPayload`) and `wireBody` (forwarded). The native profile returns the same slice for both; the bridge returns the translated body only as `wireBody`. Do not hash the translated body or the bridge will not deduplicate retries of the same client request.

### 5.3 Exact file plan

| File | Status | Change |
| --- | --- | --- |
| `backend/internal/server/routes/gateway.go` | already patched by this plugin (`patch:413`, `:421`) | 5-line dispatch wrapper at `/systemone`; nothing else |
| `backend/internal/handler/gemini_decisions_handler.go` | plugin-owned new file | extract `serveDecisions` + `decisionsWire`; keep `GeminiV1BetaDecisions` as a thin native profile |
| `backend/internal/handler/systemone_decisions_handler.go` | new | `SystemOneDecisions` + bridge profile + System One envelope helpers |
| `backend/internal/pkg/geminidecisions/systemone_bridge.go` | new | `SystemOneToDecisions`, `DecisionsToSystemOne`, representability errors |
| `backend/internal/pkg/geminidecisions/decisions.go` | plugin-owned new file | unchanged (optionally share a response-usage struct) |
| `backend/internal/service/gemini_decisions_service.go` | plugin-owned new file | unchanged |
| `backend/internal/service/billing_service.go` | already patched | unchanged |
| `backend/internal/handler/endpoint.go` | already patched | unchanged (reuse `EndpointGeminiV1BetaDecisions`) |
| `backend/internal/service/content_moderation_input.go`, `securityaudit/prompt_snapshot.go` | already patched | unchanged |
| `pkg/typesafe/*`, `handler/gateway_systemone.go`, `service/gateway_systemone.go` | untouched | native routing stays byte-for-byte identical |

The patch grows by roughly 5 upstream lines (the dispatch wrapper), two new files, and the internal refactor of the plugin's own handler. No new upstream-owned file is edited.

### 5.4 Overlap audit (exact)

Existing patch file sets:

- `codex-candy-eval`: `backend/internal/codexeval/*`, `handler/admin/account_codex_eval_handler.go`, `repository/http_upstream.go`, `service/account_codex_eval_service.go`, `service/http_upstream_port.go`, `cmd/server/main.go`, `server/router.go`, `routes/admin.go`, `service/admin_account.go`, `web/embed_on.go`, frontend files.
- `gemini-signature-rectifier`: `handler/admin/setting_handler_runtime.go`, `handler/dto/settings.go`, `service/gemini_messages_compat_service.go`, `service/gemini_native_signature_cleaner.go`, `service/setting_features.go`, `service/settings_view.go`, frontend settings files.
- `sub2api-quota-extension`: `cmd/server/wire_gen.go`, `go.mod`/`go.sum`, `handler/admin/account_quota_script_handler.go`, `repository/account_repo*.go`, `repository/scheduler_cache.go`, `routes/admin.go`, `service/account*.go`, `service/wire.go`, frontend account files.

Proposed bridge set: `server/routes/gateway.go`, `handler/gemini_decisions_handler.go`, `handler/systemone_decisions_handler.go`, `pkg/geminidecisions/systemone_bridge.go`, `pkg/geminidecisions/decisions.go`, `service/gemini_decisions_service.go`, `service/billing_service.go`, `handler/endpoint.go`, `service/content_moderation_input.go`, `securityaudit/prompt_snapshot.go`.

Intersection with all three existing plugins: **0 files**. The only shared existing owner is this plugin's own `routes/gateway.go` hunk, which is already composed.

### 5.5 Tests required (plugin `tests/`, flat)

1. Protocol (new `test_gemini_decisions_systemone_bridge_test.go` in `internal/pkg/geminidecisions`): table-driven request translation (R1–R16), response translation (S1–S10), exact-number preservation, `stream` removal, `assets` rejection, instructions/criteria representability errors, prompt_feedback block rejection, missing-answer rejection.
2. Handler (extend `test_gemini_decisions_handler_test.go`): TypeSafe group still uses the native handler and never calls `ForwardDecisions`; Gemini group bridges; wrong platform 404; model `gemini-decision-1` rejected 400 on `/v1/systemone`; Gemini usage translation; billing model `gemini-decision-1`; endpoint metadata `/v1/systemone` + `/v1beta/decisions`; upstream 400 preserved as System One envelope; 429 failover then success; no replay after a 2xx with unrepresentable answers; usage still recorded for a 2xx whose translation fails (if D12 chooses yes).
3. Routes (`test_gemini_decisions_routes_test.go`): `/v1/systemone` dispatch, body allowlist with `jev-latest`, composite route constraints, native TypeSafe path unchanged.
4. Service: no new service code; the existing `ForwardDecisions` suite covers the reused forwarder. Add one assertion that the bridge passes `model=gemini-decision-1` and `bodyModel` = the translated wire model.
5. Run `go test -tags=unit` and `go vet -tags=unit` on the five existing business packages plus the new translation package.

## 6. Open product decisions

1. **D1 Client model policy.** Accept only `jev-latest` on `/v1/systemone` (recommended; zero validator fork, existing System One clients work), or also accept `gemini-decision-1` / `models/gemini-decision-1` (requires splitting the model check in `pkg/typesafe/systemone.go` or a bridge-only validator). `models/` has no meaning on this route today.
2. **D2 Billing price.** Bill the concrete upstream `gemini-decision-1` at $0.10/1M (recommended; cost recovery) or bill the client model `jev-latest` at $0.042/1M (58% loss, but matches the TypeSafe list price the customer sees). Channel/group prices override either way.
3. **D3 Usage record fields.** Confirm `UsageLog.Model = gemini-decision-1`, `RequestedModel = jev-latest`, `ModelMappingChain` shows `jev-latest→gemini-decision-1`. This requires setting `result.Model` to the decisions model (Section 4.3).
4. **D4 Response `model`.** Return the concrete upstream model (`gemini-decision-1` / mapped relay model) — recommended, matches System One's "model that answered" semantics — or the client alias `jev-latest`.
5. **D5 Response `usage`.** Confirm `input_tokens = total_input_tokens` and `output_tokens = total_output_tokens + total_thought_tokens`. Alternative: subtract cached tokens to mirror the gateway's billing split.
6. **D6 Non-string `state`.** JSON-encode object/array states to one `input` string (recommended for compatibility) or reject all non-string states. Reject `assets` in either case.
7. **D7 Non-string instructions/criteria values.** Reject as unrepresentable (recommended, per Issue #7929's local-rejection requirement) or JSON-stringify. Rejecting is stricter than native TypeSafe and may surprise existing clients.
8. **D8 Count constraints.** Enforce Google's minimums locally (`choice` ≥2, `score` 2–255, questions ≤1,000) with 400 before scheduling, or forward and let Google return 400. Local enforcement avoids paying for a call Google rejects; it duplicates a small part of Google's schema.
9. **D9 `prompt_feedback` block.** Choose status and envelope: 400 `invalid_request_error`, 422, or a 200 with a synthesized empty answer set (not schema-valid — not recommended). Suggested message: sanitized `block_reason_message` or a fixed policy message.
10. **D10 Upstream error shape.** Mask with the native System One policy (400/413/422 preserve status with sanitized Google message; all else 502 fixed) — recommended — or relay the Google body verbatim.
11. **D11 Missing/extra answers.** Strict 502 when a requested ID is absent or its `type` mismatches (recommended) or lenient passthrough.
12. **D12 Usage on translation failure.** If the upstream 2xx is charged but the response cannot be converted, record usage from the parsed `ForwardResult` (recommended for cost accuracy) or skip usage like the native System One success-only path.
13. **D13 Composite exposure.** Require an explicit `any`-endpoint route with public `jev-latest`, target `gemini`, upstream model empty/`jev-latest` (recommended, no middleware changes), or add a `systemone` composite endpoint class (schema/UI work) or accept the composite-rewritten `gemini-decision-1` model (validator change).
14. **D14 Audit protocol.** Record `typesafe_systemone` with provider `gemini` (recommended, zero new code) or add a distinct `systemone_decisions` protocol for analytics (new extractor case in two files).
15. **D15 Enablement.** Implicit by group platform (`PlatformGemini` or Composite resolving Gemini) with no per-group/account toggle (recommended), or require an explicit setting/credential flag. Note that this changes current behavior for every Gemini group calling `/v1/systemone` from 404 to a bridge.
16. **D16 PRD/spec update.** `prd.md` currently lists "TypeSafe `/v1/systemone` bridging (Issue #7929 / PR #7948)" as out of scope, and `.trellis/spec/backend/gemini-decisions.md` documents no bridge. Both need amendment before coding.

## 7. Verification and cleanup

- No repository files were modified except this report.
- The pristine clone is moved to `~/.Trash/sub2api-v026-bridge-ds-20261130` after the report write.
- No `hc send` was executed by any subagent; there were no subagents.
