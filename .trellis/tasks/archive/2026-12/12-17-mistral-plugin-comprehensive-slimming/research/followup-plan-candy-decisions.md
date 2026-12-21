# Research: Candy and Decisions Follow-Up Plan

- Query: Plan accepted items 2, 5, 6, and 7 before implementation.
- Scope: Sub2API v0.2.29 and v0.2.30, Candy, Decisions, and the combined plugin composition.
- Date: 2026-12-19.

## Source key and verification

`P:` means the current plugin repository. `U29:` and `U30:` mean clean upstream tags.
`C:` means v0.2.30 with the active patches applied in build order.
The source trees were `<tmp>/v0229`, `<tmp>/v0230`, and `<tmp>/composed`.
The tag check matched both commits named in the assignment.
The build script has no local source cache. See `P:scripts/build.py:61` and `P:scripts/build.py:191`.

All 16 current patches applied to `C:` in build order.
The seven Candy patches and the Decisions patch also applied to separate clean v0.2.30 trees.
These checks cover the current patches, not the proposed changes.
No Go build, Go test, Go vet, Go run, or build script ran during this research.

## Findings

### Item 2: Preserve the shared embedded URL contract

**Recommendation: option 2B, an explicit root-relative opt-in.**
It preserves the original five-argument contract for existing callers.
The only production callers in v0.2.30 plus patches are the custom page and Candy iframe.
The comment about a purchase view in `U30:frontend/src/utils/embedded-url.ts:2` is stale.
The purchase route now loads `PaymentView.vue` at `C:frontend/src/router/index.ts:328`.
That view does not call `buildEmbeddedUrl`.

The custom page sends its stored menu URL, user ID, token, theme, and locale to the helper.
Its iframe and open button use the result. It accepts only results that start with HTTP or HTTPS.
See `C:frontend/src/views/user/CustomPageView.vue:96` and `C:frontend/src/views/user/CustomPageView.vue:245`.
The helper retains existing query parameters and adds the optional user ID, token, locale, theme, embedded mode, and browser source values.
See `C:frontend/src/utils/embedded-url.ts:16`.
Candy sends the literal `/codex-eval` with the current theme and locale and no user ID or token.
Its observer updates the theme. See `C:frontend/src/views/admin/CodexEvalView.vue:20`.

The upstream constructor accepts absolute URLs without a base and returns invalid input unchanged.
Candy changed it to supply the browser origin when `window` exists. See `U30:frontend/src/utils/embedded-url.ts:25` and `P:plugins/codex-candy-eval/patches/0007-sub2api-integration.patch:172`.
That change turns `not a url` into a relative URL and breaks `U30:frontend/src/utils/__tests__/embedded-url.spec.ts:59`.
An empty string still returns immediately.
Without `window`, a relative path still returns unchanged.
The original test also checks existing query values, optional values, source values, and dark theme at `U30:frontend/src/utils/__tests__/embedded-url.spec.ts:28`.
The recommended change leaves those paths intact by construction. The test has not run.

Option 2A would add root-relative support for every caller.
That changes the upstream result for previously invalid custom-menu values such as `/local`.
It also requires an origin check beyond the proposed prefix check.
The URL parser treats a slash followed by a backslash, or a slash followed by a newline and slash, as an authority separator.
A direct Node URL check confirmed both cases can resolve to a different origin.
Option 2B confines the new behavior to the Candy call and keeps the interface backward compatible.

**Exact edit plan.**

1. In `P:plugins/codex-candy-eval/patches/0007-sub2api-integration.patch:172`, add an optional sixth boolean parameter such as `allowRootRelative = false` to `C:frontend/src/utils/embedded-url.ts:16`.
2. At `C:frontend/src/utils/embedded-url.ts:25`, use the browser origin only when the flag is true, `window` exists, the input starts with `/`, and it does not start with `//`.
3. After resolving an opted-in path, compare its parsed origin with `window.location.origin`. Return the original input on an origin mismatch. Use `new URL(baseUrl)` for all other inputs.
4. In `P:plugins/codex-candy-eval/patches/0006-evaluation-ui.patch:2974`, pass `true` as the sixth argument. Keep the theme observer and locale arguments.
5. Keep `P:.trellis/spec/frontend/hook-guidelines.md:23` unchanged. Replace the sentence at `P:.trellis/spec/backend/runtime-installation.md:200` with:

> Pass `/codex-eval` with the root-relative opt-in to `buildEmbeddedUrl`. Resolve it against the browser origin, including its port. Preserve the existing absolute URL and invalid-input behavior. Reject a resolved path whose origin differs from the browser origin. Keep theme, language, and embedded parameters.

**Tests.** Add `P:plugins/codex-candy-eval/tests/test_embedded_url.test.ts`.
Import the upstream `../utils/__tests__/embedded-url.spec` suite from the injected test directory.
Add assertions for the Candy opt-in, theme and locale changes, an origin with port 8080, absolute URLs, an empty value, `not a url`, a root-relative custom-menu value without the flag, protocol-relative input, backslash and newline authority escapes, and no `window`.
Assert the encoded iframe URL remains same-origin and retains its source and embedded parameters.
The imported upstream suite checks all its original assertions without duplicating them.
`P:tests/support.py:15` and `P:tests/support.py:32` discover plugin `.test.ts` files and run them with Vitest.
The frontend build runs its i18n test, type check, and Vite build, but does not run the upstream embedded URL suite. See `U30:frontend/package.json:5` and `P:scripts/build.py:234`.
`P:plugins/codex-candy-eval/tests/test_ui.cjs:5` exercises the embedded JavaScript page, not this TypeScript helper.
After implementation, run the plugin Vitest suite through the build harness and run `corepack pnpm@12.16.1 exec vitest run src/utils/__tests__/embedded-url.spec.ts` in the patched frontend.

### Item 5: Reuse the upstream subsecond parser after policy gates

**Recommendation: extend the existing generic 429 branch.**
Do not call the native 429 handler before or after the generic handler.
That would repeat account writes or let the generic fallback overwrite the parsed deadline.

The new parser is package-private, but both Decisions and the parser belong to `package service`.
It reads `error.message`, accepts positive `ms`, `us`, `µs`, `μs`, and `ns` durations, caps the delay at 15 minutes, and rounds the deadline up to a Unix second.
See `C:backend/internal/service/gemini_messages_compat_service.go:1971` and `C:backend/internal/service/gemini_messages_compat_service.go:3504`.
The v0.2.29 file lacks this parser and call.

Native Gemini first respects custom error codes and the pool-mode exception.
A third-party Gemini API key takes a separate branch before the subsecond parser.
For a remaining Gemini API key 429, the native handler tries `ParseGeminiRateLimitResetTime` first and the new parser only when that returns nil.
It then writes one rate-limit deadline. See `C:backend/internal/service/gemini_messages_compat_service.go:3375`.
This native 429 path does not call `HandleUpstreamError` first.

Decisions reads and closes the bounded error body, checks the original context, records status, and calls `HandleUpstreamError` once.
It bypasses that call for 400, 413, and 422. It then selects failover or terminal behavior and records one ops event.
See `C:backend/internal/service/gemini_decisions_service.go:166`.
The generic handler first applies pool mode, custom error codes, and temporary unschedulable rules.
The 429 case then calls `handle429`. See `C:backend/internal/service/ratelimit_service.go:331` and `C:backend/internal/service/ratelimit_service.go:595`.
Headers and existing structured or daily reset hints take priority over the configurable fallback.
The fallback defaults to five seconds and can be disabled. See `C:backend/internal/service/ratelimit_service.go:1333` and `C:backend/internal/service/ratelimit_service.go:1410`.

**Exact edit plan.** Add a hunk for `backend/internal/service/ratelimit_service.go` to `P:plugins/gemini-decisions/patches/gemini-decisions.patch`.
At `C:backend/internal/service/ratelimit_service.go:1351`, assign `resetAt := ParseGeminiRateLimitResetTime(responseBody)`.
When it is nil and the account is a Gemini API key that is not `IsGeminiThirdPartyAPIKey`, assign `parseGeminiSubsecondRetryResetTime(responseBody)`.
Keep the existing `resetAt != nil` notification and one `SetRateLimited` block.
Do not alter the caller, the 400/413/422 exemption, `ctx.Err()`, failover classification, or ops events.
This also improves the same eligible generic 429 path for other callers. The native eligibility and precedence stay the same.
`P:plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch:909` also edits this file, so combined patch application is required.

Replace the matrix cell at `P:.trellis/spec/backend/gemini-decisions.md:262` with:

> Read the bounded body and check `ctx.Err()`. Then call `RateLimitService.HandleUpstreamError` once. After its policy gates, an official Gemini API-key 429 uses the upstream subsecond parser only when the existing reset parser has no result.

In `P:plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:49`, extend the repository fixture to capture rate-limit calls and deadlines.
Add `TestGeminiDecisionsSubsecond429Policy` with an official account and a positive fractional millisecond hint.
Assert one rounded future deadline, one upstream call, one failover event, and no response write.
Cover structured positive delay, daily quota, zero and invalid hints, enabled and disabled fallback, third-party relay, pool mode, matching and nonmatching custom codes, and matching temporary rules.
Keep the current 400/413/422, cancellation, terminal, and failover assertions at `P:plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:159` and `P:plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:348`. Do not add extra Go wrapper tests that invoke upstream `TestHandleGeminiUpstreamError_APIKeySubsecondRetryHint` directly.

### Item 6: Drain the in-flight Decisions request and retain slots

**Recommendation: reuse the existing handler tracker and service context helper.**
The handler helper attaches a policy to the original request context and returns a separate slot context.
It does not detach the upstream request itself. See `C:backend/internal/handler/gateway_nonstream_drain.go:35`.
The service must call `detachStreamUpstreamContext(ctx, false)` before it constructs the outbound request.
The transport then creates the per-attempt timer and releases it on body close. See `C:backend/internal/service/gateway_usage_billing.go:602`, `C:backend/internal/pkg/httputil/upstream_drain.go:21`, and `C:backend/internal/repository/http_upstream.go:309`.
Using only `context.WithoutCancel` would lose the bounded drain timer.

Both native Decisions and the System One bridge enter `serveDecisions` after their own validation and audit.
The core fixes pricing and bridge context, acquires a user slot, checks billing, reserves inflight balance, selects an account, checks moderation and profit admission, and acquires an account slot.
See `C:backend/internal/handler/gemini_decisions_handler.go:36`, `C:backend/internal/handler/gemini_decisions_handler.go:90`, and `C:backend/internal/handler/gemini_decisions_handler.go:146`.
Today both slot releases use the cancellable request context and `ForwardDecisions` also uses it directly.
See `C:backend/internal/handler/gemini_decisions_handler.go:170`, `C:backend/internal/handler/gemini_decisions_handler.go:274`, and `C:backend/internal/service/gemini_decisions_service.go:110`.

The native Messages, Chat Completions, and Responses handlers prepare the tracker before their first release wrapper.
They use `slotCtx`, call `noteForward`, and log billing. See `C:backend/internal/handler/gateway_handler.go:260`, `C:backend/internal/handler/gateway_handler_chat_completions.go:142`, and `C:backend/internal/handler/gateway_handler_responses.go:165`.
Native Gemini v1beta and native System One do not call this helper.
The native System One handler is a separate route and service path. It does not share `serveDecisions`.
See `C:backend/internal/handler/gemini_v1beta_handler.go:754` and `C:backend/internal/handler/gateway_systemone.go:39`.
This plan extends Decisions only.

**Exact edit plan.**

1. In `P:plugins/gemini-decisions/patches/gemini-decisions.patch:26`, pass the existing entry-specific `reqLog` into `serveDecisions` from both entry handlers.
2. Before user-slot acquisition at `C:backend/internal/handler/gemini_decisions_handler.go:169`, call `prepareNonStreamDisconnectDrain(c, reqLog, false)` and defer its cleanup.
3. Use its `slotCtx` in both `wrapReleaseOnDone` calls at `C:backend/internal/handler/gemini_decisions_handler.go:180` and `C:backend/internal/handler/gemini_decisions_handler.go:274`. Keep existing explicit release and defer calls. `wrapReleaseOnDone` uses `sync.Once` at `C:backend/internal/handler/gateway_helper.go:185`.
4. In the service at `C:backend/internal/service/gemini_decisions_service.go:110`, derive the upstream context with `detachStreamUpstreamContext(ctx, false)`. Use it only for the HTTP request. Keep the original `ctx` for policy and cancellation checks.
5. Immediately after forwarding, pass a nil `*service.ForwardResult` or `&result.ForwardResult` to `nonStreamDrain.noteForward`. Keep latency and account release handling.
6. If the client has disconnected, stop before any new selection or failover. Existing checks at `C:backend/internal/handler/gemini_decisions_handler.go:214` and `C:backend/internal/handler/failover_loop.go:297` use the original cancellable context.
7. For non-2xx responses received after disconnect, record only the known upstream status with `setOpsUpstreamError(c, resp.StatusCode, "", "")` before the existing `ctx.Err()` return. Do not apply account policy after cancellation. The tracker can then report `upstream_status` accurately.
8. On a complete 2xx result, call `logNonStreamDisconnectBilling` and submit the existing mandatory usage task once. Keep the copied `ForwardResult`, pricing time, request hash, and all usage fields.
9. For the native response, call `failoverClientGone(c)` after submission and before `c.Data`. For the bridge, retain translation and ops classification, then guard each response write with `failoverClientGone(c)`. This retains prompt-block and projection-error events when the client has gone.
10. Preserve response error recording for malformed, oversized, unreadable, null, or transport-error 2xx responses. They do not produce a billable result or a replay.

The helper holds both slots during the bounded wait and cleanup releases any remaining wrapper once.
On cancellation with a complete body, usage is submitted before any projection or write. A disconnected response is not written and an uncommitted response gets status 499.
When no result is billable, the existing tracker can emit the unbilled warning with the known status or timeout reason.
Its disconnect timestamp is set by an asynchronous callback, so a very fast return can precede that timestamp.
The upstream tracker can then omit the disconnect log. Billing does not depend on that log.
See `C:backend/internal/service/nonstream_client_disconnect.go:33` and `C:backend/internal/handler/gateway_nonstream_drain.go:84`.
An unreadable 2xx response can record upstream status 200 before the tracker classifies the failure.
The native classifier gives that status priority over the timeout reason at `C:backend/internal/handler/gateway_nonstream_drain.go:129`.
The timeout is a configuration value in seconds, with default 1800 and valid nonzero range 30 through 3600.
Zero disables the feature. See `C:backend/internal/config/config.go:1177`, `C:backend/internal/config/config.go:2696`, and `C:backend/internal/config/config.go:3609`.
`C:backend/internal/service/setting_gateway_runtime.go:1` has no corresponding runtime setting.
Do not patch `backend/internal/config/config.go:1177` in the Decisions patch (excluded to avoid needless file overlap with `M1:1`).

In `P:.trellis/spec/backend/gemini-decisions.md:136`, add:

> For both Decisions entry protocols, prepare the native non-stream disconnect tracker before wrapping user and account slot releases. Hold each acquired slot until the attempt or handler ends. Release each slot once.

Replace the matrix cell at `P:.trellis/spec/backend/gemini-decisions.md:267` with:

> When non-stream drain is enabled, a client disconnect starts the configured bounded wait for the current upstream attempt. A complete 2xx body produces one mandatory usage task. Do not start another attempt or write a disconnected response. Record status 499 when the response is uncommitted.

Add after `P:.trellis/spec/backend/gemini-decisions.md:245`:

> Reuse the native billed and unbilled disconnect logs. Record a received upstream error status before returning a cancellation. Keep existing response-error and prompt-block events.

In `P:plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:47`, add a blocking upstream whose transport uses `NewUpstreamAttemptContext`.
For both routes, add `TestGeminiDecisionsDisconnectDrainBillsOnce`, `TestGeminiDecisionsDisconnectDrainErrorDoesNotFailOver`, `TestGeminiDecisionsDisconnectDrainTimeout`, and `TestGeminiDecisionsDisconnectDrainDisabled`.
Assert both slots remain held after mid-flight cancellation and each releases once after completion or timeout.
For a valid body, assert one billed usage record, one upstream call, no response body write, status 499, and one billed log.
For a 429 and a 5xx after disconnect, assert one upstream call, no failover, no billing, one unbilled log with the actual status, and no account-policy write.
Cover cancellation after EOF with the existing tests at `P:plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:369` and `P:plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:688`.
Cover blocked and invalid bridge projections after disconnect and assert their existing ops classification.
Use the upstream drain tests at `C:backend/internal/handler/gateway_nonstream_drain_messages_test.go:218` and `C:backend/internal/service/nonstream_client_disconnect_test.go:198` as behavioral baselines.

### Item 7: Separate official API identity from Codex evaluation content

**Recommendation: classify the actual outbound endpoint and credential type at the sender.**
Keep the evaluation challenge, stream conversion, model, and account overrides.
Use standard request headers for official API-key endpoints and retain current Codex or Claude Code headers for OAuth and custom relays.

The v0.2.30 OpenAI connection test explains its change: Responses access does not imply Codex API-key access.
For an official API key it posts to `https://api.openai.com/v1/responses` with JSON and Bearer authentication.
It omits the Codex `User-Agent`, `Originator`, `Version`, `OpenAI-Beta`, and `X-Codex-Window-ID` headers.
It removes the synthetic probe `instructions` and keeps the selected model, streaming, and the `hi` input.
See `U30:backend/internal/service/account_test_service.go:967` and `U30:backend/internal/service/account_test_service_openai_test.go:534`.
The v0.2.29 test used the same destination but added those Codex headers and default instructions.
For official Anthropic API keys v0.2.30 replaces the Claude Code synthetic probe with a `hi` message, `max_tokens` 128, and streaming.
It keeps `Content-Type`, `anthropic-version`, and `x-api-key` by default.
It omits the Claude CLI `User-Agent`, `X-App`, `X-Stainless-*`, browser-access, and `anthropic-beta` headers.
The old payload used a Claude Code system prompt, metadata, cached text blocks, `max_tokens` 1024, and model-dependent temperature.
The official URL remains `https://api.anthropic.com/v1/messages?beta=true`.
OAuth and third-party relays retain the old Claude Code probe.
The source states that relay compatibility is a reason for retaining that identity. It gives no separate rationale for the official Anthropic change.
See `U30:backend/internal/service/account_test_service.go:289`, `U30:backend/internal/service/account_test_service.go:333`, and `U30:backend/internal/service/account_test_service_anthropic_standard_test.go:173`.
The Anthropic standard-test file is new in v0.2.30.

Candy, Fingerprint, and Pelican call `askCodex`, which creates a captured Codex turn and sends it through the registered native sender.
See `C:backend/internal/codexeval/candy.go:75`, `C:backend/internal/codexeval/fingerprint.go:213`, `C:backend/internal/codexeval/pelican.go:74`, and `C:backend/internal/codexeval/model.go:47`.
The turn includes challenge instructions, a captured context, tool declarations, and Codex identity headers. See `C:backend/internal/codexeval/codex.go:131`.
SIWC uses a distinct request and User-Agent. See `C:backend/internal/codexeval/siwc.go:33`.

The sender resolves credential shadows and protocol dispatch first. See `C:backend/internal/service/account_codex_eval_service.go:230`.
OpenAI OAuth uses `https://chatgpt.com/backend-api/codex/responses` unless a custom base URL is configured.
The OAuth branch sets the request host to `chatgpt.com`, normalizes its payload, and enforces native paired identity headers.
OpenAI API keys use the official platform URL by default or the configured relay. They can use Responses or Chat Completions.
For non-OAuth Responses, the current sender adds Codex probe headers and then copies caller identity headers.
For Chat Completions, it still copies caller identity headers. See `C:backend/internal/service/account_codex_eval_service.go:270` and `C:backend/internal/service/account_codex_eval_service.go:373`.
Anthropic OAuth and setup-token accounts use Bearer authentication and default Claude headers.
Anthropic API keys use the official or validated relay URL and the configured API-key authentication rule.
Currently both API-key destinations receive Claude default and beta headers. See `C:backend/internal/service/account_codex_eval_service.go:492` and `C:backend/internal/service/account.go:287`.

On any OpenAI sender non-200 response, the code reads and restores the body.
HTTP 429 calls `reconcileOpenAI429State`. HTTP 401 calls `SetError` on the selected account and can mark it erroneous.
See `C:backend/internal/service/account_codex_eval_service.go:425`.
The Anthropic path restores non-200 bodies without either account-state action at `C:backend/internal/service/account_codex_eval_service.go:569`.
The ordinary OpenAI connection test also marks 401 and reconciles 429 at `U30:backend/internal/service/account_test_service.go:1053`.
The existing Candy test explicitly expects the OpenAI 401 state write at `P:plugins/codex-candy-eval/tests/test_service_account_codex_eval_service_test.go:66`.

**Exact edit plan.**

1. Edit `P:plugins/codex-candy-eval/patches/0004-admin-channel.patch:165`, which owns the complete `account_codex_eval_service.go` file. Do not put that change in the integration patch.
2. After endpoint selection at `C:backend/internal/service/account_codex_eval_service.go:341`, classify an official OpenAI API-key request with `credentialAccount.IsOpenAIApiKey()`, `siwcToken == ""`, and `isOfficialOpenAIModelsBaseURL(apiURL)`. This excludes OAuth and an independently bound SIWC token.
3. At `C:backend/internal/service/account_codex_eval_service.go:378`, skip `applyOpenAICodexProbeHeaders` and skip the caller header copy loop entirely for that official class (because streaming `Accept: text/event-stream` is always set unconditionally afterward). Do not copy caller Codex identity, thread, window, turn, beta, or Responses Lite headers.
4. Keep Bearer authentication, JSON content type, and streaming accept. Apply an explicit account `user_agent` when present, then run `ApplyHeaderOverrides` last. Explicit administrator overrides retain their existing authority.
5. At `C:backend/internal/service/account_codex_eval_service.go:550`, use `applyClaudeAccountTestHeaders` for an Anthropic API-key account when both its resolved `baseURL` and `shouldUseStandardAnthropicAPIKeyProbe` identify the official host. Set streaming `Accept` before this helper, so its final `ApplyHeaderOverrides` keeps priority. Retain the current code for OAuth, setup tokens, custom relays, and other protocol providers.
6. Determine official Anthropic identity from the resolved `baseURL`, not merely `GetBaseURL`, because protocol-specific accounts can resolve a different endpoint. The reused header helper checks `GetBaseURL` internally. Limit its use to cases where both checks agree and preserve the existing authentication helper for other providers.
7. Preserve evaluation input, developer challenge instructions, context, model, effort, tool behavior, and stream conversion. Do not replace the evaluation payload with the connection test's `hi` payload. Do not remove `instructions` from a real evaluation solely because the synthetic test removes its default instructions.
8. Preserve the existing OpenAI 401 and 429 policy for the account's actual gateway credential. Preserve Anthropic's existing no-state-write behavior. Return the original status and restored body in both paths.

The official Responses request still carries captured Codex input items and client metadata.
Primary OpenAI Responses API documentation confirms `additional_tools` (`C:backend/internal/codexeval/codex.go:188`) is a documented input item type, whereas top-level `client_metadata`, message `internal_chat_message_metadata_passthrough`, and generated new-message `id` are absent from the public create-request schema with zero observed live HTTP rejection (`P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/followup-f245-evidence.md:261-318`).
The existing `stripCodexAdditionalToolsFromResponsesBody` also deletes top-level tools and tool choice and runs only for Anthropic and Gemini conversion.
By owner decision, Item 7 is strictly scoped to request headers and SIWC parent-account state gating. Keep the captured Candy evaluation payload 100% unmodified and record live official OpenAI acceptance of the full unmodified payload as an explicit out-of-scope runtime boundary.

**Confirmed SIWC policy.** An SIWC probe can use an independently stored SIWC credential, while `SetError` and 429 reconciliation target the selected parent account.
See `C:backend/internal/service/account_codex_eval_service.go:167` and `C:backend/internal/service/account_codex_eval_service.go:270`.
A 401 or 429 on that distinct credential does not by itself establish the state of the gateway credential.
By owner decision, gate both parent-account state writes (`SetError` on 401 and `reconcileOpenAI429State` on 429) on `siwcToken == ""`, retain SIWC `auth_error` and `limited` classification, and test both credentials independently.

Replace `P:.trellis/spec/backend/runtime-installation.md:84` through `P:.trellis/spec/backend/runtime-installation.md:92` with:

> Preserve observed usage and actual error text, including incomplete streams and response-copy failures.
> Keep native snapshots and OpenAI 401 and 429 handling for the gateway credential. The evaluation sender omits broad successful-test recovery.
> A distinct SIWC credential records 401 and 429 in its SIWC result. It does not change the parent account state.
> Ordinary `/test` and the user gateway retain their existing behavior.
> Use standard API-key headers for official OpenAI and Anthropic API endpoints. Honor explicit account User-Agent and header overrides.
> Keep the Codex identity for Codex OAuth and compatible relays. Keep Claude Code identity for Anthropic OAuth, setup tokens, and compatible relays.
> Preserve the captured evaluation context, challenge instructions, and `history_initialization: new`.
> Place fingerprint developer instructions in `generic.developer_instructions`.

In `P:plugins/codex-candy-eval/tests/test_service_account_codex_eval_service_test.go:21`, add table tests for official and lookalike hosts, default and explicit ports, Responses and Chat Completions, OAuth, setup tokens, relays, protocol-specific base URLs, and explicit User-Agent and header overrides.
Use a representative turn with the `codexTurn` shape as the service-test input. Assert the actual destination, authentication, allowed and forbidden headers, preserved challenge content, and response stream conversion.
The service test cannot call the package-private `codexTurn` directly. Assert its real turn shape separately in `P:plugins/codex-candy-eval/tests/test_codexeval_codex_test.go:1`.
Update the official API-key expectation for the copied session header at `P:plugins/codex-candy-eval/tests/test_service_account_codex_eval_service_test.go:51`.
Add 401 and 429 assertions for official and relay OpenAI accounts and for Anthropic accounts.
Assert restored error bodies, read errors, existing snapshot behavior, and absence of broad successful-test recovery.
Add SIWC separate-token cases verifying that 401 and 429 record SIWC status without calling `SetError` or `reconcileOpenAI429State` on the parent account. Do not add extra Go wrapper tests calling upstream `account_test_service` test functions directly.

## Integration and test order

1. Apply the approved spec edits before implementation.
2. Update the Candy and Decisions patch files and the named flat plugin tests.
3. Apply Candy alone and Decisions alone to separate clean v0.2.30 trees.
4. Apply all 16 patches to a third clean v0.2.30 tree in `P:scripts/build.py:61` and `P:scripts/build.py:81` order.
5. Run the named Vitest and Go suites through the build harness (`scripts/build.py` plus patched frontend checks). The harness copies plugin Go tests to the native package and runs their named tests. See `P:tests/support.py:49`.
6. Keep live official OpenAI acceptance of the unmodified captured evaluation payload documented as an out-of-scope runtime boundary.

## Caveats / Not Found

- All conclusions about runtime behavior are source analysis unless a check is named above. No implementation tests ran.
- The purchase view named in the helper comment no longer exists in the checked upstream tag.
- The proposed shared 429 hunk affects other generic callers for official Gemini API keys with a subsecond hint.
- The existing build does not run the upstream embedded URL test unless the plugin adds the proposed Vitest entry.
- The SIWC state guard is confirmed by the owner and updates `runtime-installation.md` upon Stage 2 approval.
- Live official OpenAI acceptance for the unmodified captured Codex evaluation payload is outside local verification scope.
- Native disconnect logs can miss a very fast cancellation because their timestamp callback is asynchronous.
