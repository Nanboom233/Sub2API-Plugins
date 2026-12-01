# Targeted Rework 2 (GLM-5.4 max): Fix B1-P (Prefixed Public Ownership Key) & B1-C (Channel Restriction Model Alignment)

Target worker: `t2k4` (`GLM-5.4 max`)
Callback terminal: `t1w2` (`hc send t1w2 '...'`)
Repo root: `/Users/minami/Code/S/Sub2API-Plugins`
Pristine upstream base: Sub2API `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58`

## Rules (Mandatory)
- Do NOT edit `.trellis/spec/`, root `README.md`, or `.vscode/`.
- Do NOT run `git commit`, `git push`, or create any remote repo. Use unauthenticated HTTPS (`git -c credential.helper= ...`) if cloning upstream.
- Do NOT let any subagent run `hc send`. Only you send the final summary via `hc send t1w2 '...'`.
- Clean up all temporary directories under `/tmp` by moving them to `/Users/minami/.Trash/...` before reporting done.
- Do NOT edit `backend/internal/handler/gateway_systemone.go`, `backend/internal/service/gateway_systemone.go`, `backend/internal/pkg/typesafe/*`, or `backend/internal/service/account_test_service_typesafe.go`.
- Maintain 0 file overlap with `codex-candy-eval`, `gemini-signature-rectifier`, and `sub2api-quota-extension` (verified: none of them touch `backend/internal/service/gateway_forward.go`).

## 1. Inspect Pristine Upstream Seams First
Before editing, inspect pristine `v0.2.26`:
- `backend/internal/service/gateway_forward.go` around lines 970–1060 (`checkChannelPricingRestriction` and all 4 `BillingModelSource` branches: `requested`, `channel_mapped`, `response_model`, `upstream`).
- `backend/internal/service/gateway_scheduling.go` around lines 115–155 and 2625–2645 (both `load_batch=false` and `load_batch=true` paths calling `checkChannelPricingRestriction` and ownership checks).
- `backend/internal/service/composite_platform.go` around lines 220–260 and `RequestedPublicModelFromContext` accessor.
- `backend/internal/service/channel_service.go` around lines 640–670.

## 2. Fix B1-P: Preserve Exact Public Ownership Key (No `models/` Strip on Lookup Key)
Root cause:
- `service/gateway_service.go:1672`, `service/composite_route_resolver.go:155`, `service/gateway_scheduling.go:2632`, and `service/account.go:1006` all match the RAW public model key without stripping `models/`.
- `systemOneOwnershipModel` and `accountClaimedModel` mistakenly stripped `models/` from `RequestedPublicModelFromContext(ctx)`, breaking Composite accounts with `model_mapping = {"models/gemini-decision-1": "custom-decision-1"}` in both `load_batch=false` and `load_batch=true`.

Required fix:
1. Consolidate ownership-key lookup into ONE shared helper in `backend/internal/service/gemini_decisions_service.go` (removing the duplicate `systemOneOwnershipModel` from `gemini_decisions_handler.go`):
   ```go
   // GeminiDecisionsOwnershipModel returns the raw public model of an
   // account-owned Composite route without stripping a leading "models/" prefix.
   func GeminiDecisionsOwnershipModel(ctx context.Context) string {
       if source, ok := CompositeRouteSourceFromContext(ctx); !ok || source != CompositeRouteSourceAccount {
           return ""
       }
       publicModel, _ := RequestedPublicModelFromContext(ctx)
       return publicModel
   }
   ```
   (Verify `RequestedPublicModelFromContext` already trims whitespace and guarantees non-blank when `ok == true`; remove redundant `TrimSpace` and `publicModel == ""` checks.)
2. In `serveDecisions`, set `selectionModel = publicModel` RAW (e.g., `"jev-latest"` or `"models/gemini-decision-1"`) when `req.systemOne` and `GeminiDecisionsOwnershipModel(ctx) != ""`.
3. In `resolveDecisionsUpstreamModel(ctx, account, effectiveModel, channelMapped)` (shared by `ForwardDecisions` AND `B1-C`'s `upstream` restriction check):
   - First check direct mapping on `effectiveModel`: `mapped := strings.TrimPrefix(strings.TrimSpace(account.GetMappedModel(effectiveModel)), "models/")`.
   - If `mapped != "" && mapped != effectiveModel` -> use `mapped`.
   - Else if `!channelMapped` (so an explicit channel mapping like `gemini-decision-1 -> channel-decision-1` is NOT clobbered back to `gemini-decision-1` by an ownership claim `{"jev-latest": "gemini-decision-1"}`!):
     - If `publicModel := GeminiDecisionsOwnershipModel(ctx); publicModel != ""`:
       - Look up RAW key: `claimed := strings.TrimPrefix(strings.TrimSpace(account.GetMappedModel(publicModel)), "models/")` (strip `models/` ONLY on the returned target, NEVER on `publicModel`!).
       - Wait: verify what `account.GetMappedModel(publicModel)` returns when `publicModel` IS mapped to a prefixed target (`{"models/gemini-decision-1": "models/custom-decision-1"}` → `"custom-decision-1"`) or to `"gemini-decision-1"` (`{"models/gemini-decision-1": "gemini-decision-1"}` → `"gemini-decision-1"`), vs when `publicModel` is mapped to itself (`{"jev-latest": "jev-latest"}` → ignored!).
       - Accept `claimed` when `claimed != "" && claimed != typesafe.JevLatestModel` (if `claimed != publicModel` OR `strings.HasPrefix(publicModel, "models/")` — wait: if `{"models/gemini-decision-1": "models/gemini-decision-1"}`, `claimed = "gemini-decision-1"`, which equals `effectiveModel` anyway! Even simpler: if `claimed != "" && claimed != typesafe.JevLatestModel`, use `claimed`!).
   - Final unconditional guard (fixes DeepSeek residual edge #1 too):
     - If `upstreamModel == "" || upstreamModel == typesafe.JevLatestModel`:
       use `geminidecisions.GeminiDecisionsModel` (when `effectiveModel == typesafe.JevLatestModel`, or `effectiveModel` otherwise — so `"jev-latest"` can NEVER reach Google `/v1beta/decisions`).
   - Remove the unreachable dead `if upstreamModel == ""` duplication.

## 3. Fix B1-C: Align `checkChannelPricingRestriction` with Bridge Billing & Forwarding Models
Root cause:
- `serveDecisions` calls `ResolveChannelMappingAndRestrict` on `req.baseModel` (`"gemini-decision-1"`), producing `channelMapping` and `effectiveModel` (e.g., `"channel-decision-1"`).
- `serveDecisions` then passes `selectionModel` (e.g., `"jev-latest"`) into `SelectAccountWithLoadAwareness`.
- Inside `SelectAccountWithLoadAwareness`, both scheduler modes call `checkChannelPricingRestriction(ctx, groupID, account, requestedModel)` (`gateway_scheduling.go:124` → `gateway_forward.go:988-1033`) with that `selectionModel`:
  - Under `channel_mapped` / `response_model`, it re-resolves channel mapping on `"jev-latest"` instead of `"gemini-decision-1"` and checks `"jev-latest"` instead of `"channel-decision-1"` — rejecting valid accounts!
  - Under `upstream` with identity claim `{"jev-latest": "jev-latest"}`, it checks `account.GetMappedModel("jev-latest")` = `"jev-latest"` instead of `"gemini-decision-1"` — causing false rejections when only `gemini-decision-1` is priced OR policy bypass when only `jev-latest` is priced!
  - Under `requested` on pure Gemini groups, passing `effectiveModel` (`"gemini-decision-1"`) checked `"gemini-decision-1"` instead of the actual requested model `"jev-latest"` billed by `RecordUsage`!

Required fix (minimal, cohesive seam in `gateway_forward.go` + helper in `gemini_decisions_service.go`):
1. Define a private context value in `backend/internal/service/gemini_decisions_service.go` with constructor `WithDecisionsBridgeRestriction(ctx context.Context, requestedModel, effectiveModel string, channelMapping ChannelModelMappingResult) context.Context` (storing `requestedModel` = bare client model `req.clientModel`, `effectiveModel`, and `channelMapping` — or whatever exact fields `checkChannelPricingRestriction` needs after inspecting pristine `gateway_forward.go:970-1060`).
2. Set this context in `serveDecisions` for `req.systemOne` requests (BEFORE `SelectAccountWithLoadAwareness` AND pass the same `ctx` to `ForwardDecisions` so `ForwardDecisions` also knows `channelMapping.Mapped` without changing `ForwardDecisions`'s exported signature!).
3. Add a tiny (~5–8 line) hook in `backend/internal/service/gateway_forward.go` inside `checkChannelPricingRestriction`:
   - When the Decisions bridge restriction context is present on `ctx`, resolve the model to check against `channel.RestrictModels` via a single helper `resolveDecisionsRestrictionModel(ctx, account, billingSource, dctx)` in `gemini_decisions_service.go` so ALL 4 `BillingModelSource` values match actual billing/forwarding 100%:
     - `requested`: bare requested model (`dctx.requestedModel`, e.g., `"jev-latest"` or `"gemini-decision-1"` — matching `channelUsageFields.OriginalModel`).
     - `channel_mapped`: `dctx.channelMapping.MappedModel` if `dctx.channelMapping.Mapped`, else `dctx.requestedModel` (matching exact `RecordUsage` billing under `channel_mapped`!).
     - `response_model`: match pristine `gateway_forward.go:1004`'s precheck semantics using `dctx.channelMapping` / `dctx.effectiveModel` (verify exact upstream line 1004 so precheck is 100% faithful!).
     - `upstream`: `resolveDecisionsUpstreamModel(ctx, account, dctx.effectiveModel, dctx.channelMapping.Mapped)` (exact same model `ForwardDecisions` sends to Google and records in `result.UpstreamModel`!).
   - Verify whether `load_batch=true` calls any OTHER channel-restriction function besides `checkChannelPricingRestriction` (check all occurrences of `RestrictModels` / `checkChannelPricingRestriction` in `gateway_scheduling.go` and `gateway_forward.go`).
   - Non-bridge requests (native `/v1beta/decisions`, native `/v1/systemone`, Claude/OpenAI/Gemini standard routes) never attach this context and take the 100% unmodified native path.

## 4. Small Cleanups from Review
1. In `backend/internal/pkg/geminidecisions/decisions.go:244,255`: simplify `translateSystemOneQuestion(raw json.RawMessage) (systemOneWireQuestion, error)` (drop redundant `string` return value; read `question.Type` in `translateSystemOneQuestions`).
2. Clean up redundant `TrimSpace`, `publicModel == ""`, `publicModel == model`, and unreachable `if upstreamModel == ""` checks noted above.

## 5. Add Required Tests (in `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go`)
1. **B1-P Prefixed Public Ownership Key (`load_batch=false` AND `load_batch=true`)**:
   - Composite account `model_mapping = {"models/gemini-decision-1": "custom-decision-1"}` with request `model = "models/gemini-decision-1"` → HTTP 200, upstream receives `"custom-decision-1"`, `UsageLog.Model = "gemini-decision-1"`, `UsageLog.RequestedModel = "gemini-decision-1"`, `UsageLog.UpstreamModel = "custom-decision-1"`.
   - Composite account `model_mapping = {"models/gemini-decision-1": "models/custom-decision-1"}` → upstream receives `"custom-decision-1"` (prefix stripped on target, preserved on lookup key).
2. **B1-C Channel Restrictions Across ALL 4 Billing Sources (`load_batch=false` AND `load_batch=true`)** on real ownership resolver + real scheduler:
   - `channel_mapped`: Composite account `{"jev-latest": "gemini-decision-1"}`, channel maps `gemini-decision-1 -> channel-decision-1`, `RestrictModels = true`, channel prices ONLY `channel-decision-1` → HTTP 200, upstream receives `"channel-decision-1"` (not clobbered back to `"gemini-decision-1"`), bills `"channel-decision-1"`.
   - `channel_mapped` (unmapped): channel prices ONLY `jev-latest` → admits & bills `jev-latest`; channel prices ONLY `gemini-decision-1` → rejects!
   - `response_model`: channel maps `gemini-decision-1 -> channel-decision-1`, `RestrictModels = true`, channel prices ONLY `channel-decision-1` → passes precheck, HTTP 200!
   - `upstream` with identity claim `{"jev-latest": "jev-latest"}`:
     - Channel `RestrictModels = true`, prices ONLY `gemini-decision-1` → HTTP 200, sends `"gemini-decision-1"`.
     - Channel `RestrictModels = true`, prices ONLY `jev-latest` → REJECTED (no upstream call; cannot smuggle unlisted `"gemini-decision-1"`!).
   - `upstream` with custom claim `{"jev-latest": "custom-decision-1"}`: channel prices ONLY `custom-decision-1` → HTTP 200, sends `"custom-decision-1"`.
   - `requested`: channel prices ONLY `jev-latest` → HTTP 200; channel prices ONLY `gemini-decision-1` → REJECTED!
3. **No Regression on Unchanged-Key Paths**:
   - Pure Gemini group with `model_mapping = {"gemini-decision-1": "gemini-decision-1"}` → HTTP 200.
   - Composite explicit route `jev-latest -> gemini` (`CompositeRouteSourceExplicit`) with account `model_mapping = {"gemini-decision-1": "gemini-decision-1"}` → HTTP 200.

## 6. Verification Gates (ALL Mandatory Before Reporting)
1. Export updated `plugins/gemini-decisions/patches/gemini-decisions.patch` (now 10 files: 9 previous + `backend/internal/service/gateway_forward.go`; 0 new plugin test files in patch; 0 overlap with the other 3 plugins).
2. On pristine `v0.2.26` (`9494105c`):
   - Standalone `git apply --binary --check` + apply + `git diff --check`.
   - 4-plugin lexical apply (`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-quota-extension`), confirming 0 file overlap across all 3 other plugins.
   - `gofmt -l` empty on all 10 patched Go files and all 5 test files.
   - **UNFILTERED** 5-package `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit` → **exit 0**.
   - 5-package `go vet -mod=readonly -tags=unit` → **exit 0**.
   - TypeSafe & SystemOne regressions (`./internal/pkg/typesafe` + `-run 'SystemOne'` on `./internal/handler ./internal/service ./internal/server/routes`) → **exit 0**.
3. Run builds **sequentially**:
   - Standalone: `cd plugins/gemini-decisions && UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` → exit 0, 10 binaries, Darwin arm64 `-version` = `0.2.26`.
   - Combined: `cd /Users/minami/Code/S/Sub2API-Plugins && python3 -B scripts/build.py` → exit 0, 10 binaries, Darwin arm64 `-version` = `0.2.26`.
   - Verify all 20 binaries are strictly newer than latest edit under `plugins/gemini-decisions/`.
4. Move all temporary `/tmp` directories to `/Users/minami/.Trash/...`.
5. Update `.trellis/tasks/11-29-gemini-decision-api/research/implementation-report-bridge.md` with exact updated file/line counts (actual `wc -l`, not estimates), before/after test counts, unfiltered 5-package results, B1-P & B1-C test matrix, and build timestamps.
6. Notify coordinator: `hc send t1w2 '...'`.
