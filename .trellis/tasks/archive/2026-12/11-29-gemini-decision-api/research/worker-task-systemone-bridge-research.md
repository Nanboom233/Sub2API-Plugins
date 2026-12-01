# Read-Only Research: Routing `POST /v1/systemone` to Gemini Decisions

You are conducting a READ-ONLY codebase research audit. Do NOT modify any repository files or plugins. Only write your report to:
`.trellis/tasks/11-29-gemini-decision-api/research/systemone-to-gemini-decisions-research.md`.

## Goal

Understand every upstream Sub2API `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`) detail needed to route `POST /v1/systemone` requests to Gemini Decisions (`POST /v1beta/decisions`, `gemini-decision-1`) inside `plugins/gemini-decisions` with minimal, clean architecture and zero overlap with existing plugins.

## Tasks

1. Clone pristine `Wei-Shaw/sub2api` at tag `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`) into a temporary directory under `/tmp` using unauthenticated HTTPS (`git -c credential.helper= clone`). Do NOT use `gh` or authenticated Git.
2. Read and document verbatim (with exact file:line anchors and key struct/function definitions):
   - `backend/internal/pkg/typesafe/systemone.go`, `client.go`, `systemone_test.go`, `client_test.go` — EVERY detail of System One request validation, request JSON schema (`model`, `state`, `questions`, `instructions`, `noul`, `choice`, `score`, `criteria`, `stream`, media/parts if any), and System One response JSON schema (`answers`, `usage`, `model`, error envelope, 4 MiB limit, etc.).
   - `backend/internal/handler/gateway_systemone.go` and `gateway_systemone_test.go` — exact auth, group/platform gate, Composite group handling, body read, validation, moderation/audit, channel mapping, concurrency, billing eligibility, inflight reservation, selection loop, forwarding dispatch, response writing, error formatting, and usage recording (`recordSystemOneUsage`).
   - `backend/internal/service/gateway_systemone.go` and `gateway_systemone_test.go` — exact `ForwardSystemOne`, error handling, `IsSystemOneRequestErrorStatus`, `SystemOneForwardResult`, `SystemOneUpstreamError`.
   - `backend/internal/server/routes/gateway.go` — exact `/v1/systemone` registration and `/v1` middleware chain (`textBodyRoutes` body limit, `APIKeyAuthWithSubscription`, `groupModelAllowlist`, `rejectConflictingFields`, `compositeTargetPlatformMiddleware`, `requireGroup`), especially how `compositeTargetPlatformMiddleware` works on `/v1/systemone`!
   - `backend/internal/service/composite_platform.go` and `composite_route_resolver.go` — can a Composite group currently route `/v1/systemone` (`jev-latest` or another model) to `PlatformGemini`? How does `composite_platform.go` resolve target platform & upstream model on `/v1/systemone`? Does a direct `PlatformGemini` group work on `/v1/systemone` today?
   - `backend/internal/handler/endpoint.go`, `backend/internal/service/billing_service.go`, `backend/internal/service/gateway_usage_billing.go`, `backend/internal/service/content_moderation_input.go`, `backend/internal/securityaudit/prompt_snapshot.go` — how inbound endpoint `/v1/systemone`, upstream endpoint (`/v1beta/decisions` vs `/v1/systemone`), billing model, and quota platform interact when `/v1/systemone` is served by a Gemini account!
3. Also read the current `plugins/gemini-decisions/patches/gemini-decisions.patch` so you can analyze how to share logic cleanly between native `POST /v1beta/decisions` and bridged `POST /v1/systemone -> Gemini Decisions` without duplicating forwarding, eligibility, or handler boilerplate.
4. Check overlap with the existing 3 active plugins (`codex-candy-eval`, `gemini-signature-rectifier`, `sub2api-quota-extension`) for every file you propose touching. Confirm whether `gateway_systemone.go` (handler or service) or `pkg/typesafe/*` is touched by any existing plugin.
5. Check public unauthenticated GitHub metadata for `Wei-Shaw/sub2api` PR #7948 (`curl -q -s https://api.github.com/repos/Wei-Shaw/sub2api/pulls/7948` and `/files`) if reachable, purely as secondary reference on System One <-> Decisions translation edge cases (do NOT use `gh` or auth headers).
6. Move the temporary `/tmp` clone to `~/.Trash` when done.

## Report Requirements

Write `.trellis/tasks/11-29-gemini-decision-api/research/systemone-to-gemini-decisions-research.md` covering:
1. Exact System One (`v0.2.26`) request & response schema vs Google Gemini Decisions API schema (field-by-field comparison table, including every incompatibility / unrepresentable feature!).
2. How `/v1/systemone` currently handles routing, groups, platforms, Composite routing, allowlist, model names (`jev-latest` vs `gemini-decision-1` vs custom/mapped), and auth (`Authorization: Bearer` vs `x-api-key`).
3. Concrete routing trigger options (e.g., pure `PlatformGemini` group calling `/v1/systemone`, Composite group resolving `/v1/systemone` to `PlatformGemini`, model allowlist / `jev-latest` validation gate) — exact pros, cons, and minimal seams.
4. Exact billing, endpoint metadata (`InboundEndpoint: /v1/systemone`, `UpstreamEndpoint: /v1beta/decisions`?), moderation/audit, and error-envelope behavior when `/v1/systemone` is served by Gemini Decisions.
5. Reuse & anti-bloat analysis: how to share `ForwardDecisions`, `IsGeminiDecisionsAccount`, `GeminiDecisionsExclusions`, and `geminidecisions` helpers cleanly with zero overlap on existing 3 plugins.
6. Explicit open product questions that need the user's decision before editing `prd.md`/`design.md` or writing code.

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
