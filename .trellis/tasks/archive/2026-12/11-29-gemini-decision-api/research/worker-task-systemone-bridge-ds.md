# Read-Only Independent Research (DeepSeek): Routing `POST /v1/systemone` to Gemini Decisions

You are conducting a READ-ONLY independent research audit. Do NOT modify any repository files or plugins.
Do NOT read `research/systemone-bridge-glm.md` if it exists (this is an independent cross-check).
Write your complete report ONLY to:
`.trellis/tasks/11-29-gemini-decision-api/research/systemone-bridge-deepseek.md`.

## Goal

Audit pristine Sub2API `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`) and our existing `plugins/gemini-decisions` patch to design the cleanest, lowest-bloat architecture for routing `POST /v1/systemone` requests to Gemini Decisions (`POST /v1beta/decisions`, `gemini-decision-1`).

## Mandatory Steps

1. Clone pristine `Wei-Shaw/sub2api` at tag `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`) into `/tmp/sub2api-v026-bridge-ds` using unauthenticated HTTPS (`git -c credential.helper= clone --depth 1 --branch v0.2.26 https://github.com/Wei-Shaw/sub2api.git /tmp/sub2api-v026-bridge-ds`). Verify `git rev-parse HEAD` equals `9494105c7e350937a61bd78b3f913a5a10867f58`. Do NOT use `gh` or authenticated Git.
2. Read these pristine upstream files in full (cite exact file:line for every claim):
   - `backend/internal/pkg/typesafe/systemone.go`, `client.go`, `systemone_test.go`, `client_test.go`
   - `backend/internal/handler/gateway_systemone.go`, `gateway_systemone_test.go`
   - `backend/internal/service/gateway_systemone.go`, `gateway_systemone_test.go`
   - `backend/internal/server/routes/gateway.go` (around `/v1`, `/v1/systemone`, `textBodyRoutes`, `compositeTargetPlatformMiddleware`, `groupModelAllowlist`)
   - `backend/internal/service/composite_platform.go` and `composite_route_resolver.go`
   - `backend/internal/handler/endpoint.go`, `backend/internal/service/content_moderation_input.go`, `backend/internal/securityaudit/prompt_snapshot.go`, `backend/internal/service/gateway_usage_billing.go` (billing model, endpoint, quota platform)
3. Read our current `plugins/gemini-decisions/patches/gemini-decisions.patch`, `.trellis/tasks/11-29-gemini-decision-api/research/google-decisions-api-spec.md`, and `.trellis/spec/backend/gemini-decisions.md`.
4. Check file-set overlap against all three existing plugins (`plugins/codex-candy-eval/patches/`, `plugins/gemini-signature-rectifier/patches/`, `plugins/sub2api-quota-extension/patches/`) for every upstream file that would be touched.
5. Move `/tmp/sub2api-v026-bridge-ds` to `~/.Trash/sub2api-v026-bridge-ds-20261130` when done.

## Required Report Sections

1. **Exact `v0.2.26` System One Schema & Validation**: Every field, rule, and edge case in `pkg/typesafe/systemone.go` and `client.go` (model check, `state` types, `questions` map, `noul`/`choice`/`score` criteria shapes, `instructions` null/object/array rules, `stream`, unknown fields, response decoding, error envelope).
2. **Exact Field-by-Field Translation Matrix (`System One` -> `Gemini Decisions` -> `System One`)**:
   - Request translation (`model`, `state` -> `input`, `questions`, `noul.criteria`, `choice.criteria`, `score.criteria`, `instructions`, unrepresentable fields/rejections).
   - Response translation (`answers`, `noul`/`choice`/`score` fields, `confidence`/`legend`/`probabilities`, `prompt_feedback` blocked input handling, top-level `model`, `usage` snake_case -> `input_tokens`/`output_tokens`).
   - Error envelope translation (Google error vs System One error format).
3. **Routing & Trigger Analysis on `POST /v1/systemone`**:
   - How `/v1` middleware (`textBodyRoutes` 32 MiB limit, `APIKeyAuthWithSubscription`, `groupModelAllowlist`, `compositeTargetPlatformMiddleware`, `requireGroup`) behaves today when a `PlatformGemini` group OR a `PlatformComposite` group targeting `PlatformGemini` calls `POST /v1/systemone`.
   - What happens with `model`: `jev-latest` vs `gemini-decision-1` vs `models/gemini-decision-1` vs custom mapped model.
   - How native `PlatformTypeSafe` routing stays 100% untouched.
4. **Billing, Endpoint Metadata & Controls**:
   - `InboundEndpoint` (`/v1/systemone`) vs `UpstreamEndpoint` (`/v1beta/decisions`), `QuotaPlatform`, billing model & price (`$0.042/1M` jev-latest vs `$0.10/1M` gemini-decision-1 vs channel/group override — analyze the exact behavior in `gateway_usage_billing.go`!).
   - Content moderation & prompt audit on bridged requests.
5. **Minimal Anti-Bloat Architecture & Overlap Audit**:
   - Exact files to add/edit inside `plugins/gemini-decisions/patches/gemini-decisions.patch`, how to share `ForwardDecisions`, `IsGeminiDecisionsAccount`, `GeminiDecisionsExclusions`, and `geminidecisions` without duplicating handler/service loops, and exact overlap count with the other 3 plugins (target: 0).
6. **Open Product Decisions**: Concrete concise list of decisions needing user sign-off before updating PRD/design or coding.

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
