# Final Micro-Polish Task (GLM-5.4 max): Fix B1-C-P (Prefixed Requested Billing Key) & NATIVE Scope Guard

Target worker: `t2k4` (`GLM-5.4 max`)
Callback terminal: `t1w2` (`hc send t1w2 '...'`)
Repo root: `/Users/minami/Code/S/Sub2API-Plugins`
Pristine upstream base: Sub2API `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58`

## Rules (Mandatory)
- Do NOT edit `.trellis/spec/`, root `README.md`, or `.vscode/`.
- Do NOT run `git commit`, `git push`, or create any remote repo. Use unauthenticated HTTPS (`git -c credential.helper= ...`).
- Do NOT let any subagent run `hc send`. Only you send the final summary via `hc send t1w2 '...'`.
- Move all temporary `/tmp` directories to `/Users/minami/.Trash/...` before reporting done.
- Keep zero overlap with `codex-candy-eval`, `gemini-signature-rectifier`, and `sub2api-quota-extension` (stay inside the exact same 10 patched files).

## 1. Fix B1-C-P (Caught Independently by Flash, DeepSeek & Codex)
In `backend/internal/handler/gemini_decisions_handler.go`:
- Keep `selectionModel` RAW (`service.GeminiDecisionsOwnershipModel(ctx)`, e.g. `"models/gemini-decision-1"`) so `B1-P` stays intact!
- Normalize the billed requested model ONCE (`requestedBillingModel := strings.TrimPrefix(clientRequestedModel(c, req.clientModel), "models/")`) and pass `requestedBillingModel` into `service.WithDecisionsBridgeRestriction(c.Request.Context(), requestedBillingModel, effectiveModel, channelMapping)`.
- At usage submission (`clientRequestedUsageFields`), also strip `"models/"` from `channelUsageFields.ChannelMappedModel` (`channelUsageFields.ChannelMappedModel = strings.TrimPrefix(channelUsageFields.ChannelMappedModel, "models/")`) alongside `OriginalModel`, so BOTH `requested` AND unmapped `channel_mapped` restrict and bill the exact same bare model (`"gemini-decision-1"`).

## 2. Fix NATIVE Scope Leak (Caught by Codex)
In `backend/internal/service/gemini_decisions_service.go` (`ForwardDecisions`):
- Apply `resolveDecisionsUpstreamModel` ONLY when `bridge, isBridge := decisionsBridgeRestrictionFromContext(ctx); isBridge`!
- For native `/v1beta/decisions` (`!isBridge`), keep the original native mapping verbatim:
  ```go
  upstreamModel := strings.TrimPrefix(strings.TrimSpace(account.GetMappedModel(model)), "models/")
  if upstreamModel == "" {
      upstreamModel = model
  }
  ```
  This guarantees native `/v1beta/decisions` never has its explicit `account.GetMappedModel` target (e.g. `{"gemini-decision-1": "jev-latest"}`) silently rewritten by the bridge's TypeSafe alias guard, and stays 100% consistent with native `isUpstreamModelRestrictedByChannel`.

## 3. Add Targeted Tests
1. **`plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go`** (B1-C-P, BOTH `load_batch=false` AND `load_batch=true`):
   - Composite account `{"models/gemini-decision-1": "custom-decision-1"}` with request `model = "models/gemini-decision-1"`:
     - `BillingModelSource = requested`, `RestrictModels = true`, channel prices ONLY bare `gemini-decision-1` → HTTP 200, upstream receives `"custom-decision-1"`, billed at bare `gemini-decision-1`.
     - `BillingModelSource = requested`, `RestrictModels = true`, channel prices ONLY `models/gemini-decision-1` → REJECTED (no upstream call).
     - `BillingModelSource = channel_mapped` (no channel mapping), `RestrictModels = true`, channel prices ONLY bare `gemini-decision-1` → HTTP 200, upstream receives `"custom-decision-1"`, billed at bare `gemini-decision-1`.
2. **`plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go`** (NATIVE scope):
   - Native `ForwardDecisions` (no bridge context) with account `model_mapping = {"gemini-decision-1": "jev-latest"}` forwards `"jev-latest"` in outbound JSON and returns `result.UpstreamModel == "jev-latest"`.

## 4. Verification Gates (ALL Mandatory Before Reporting)
1. Re-export `plugins/gemini-decisions/patches/gemini-decisions.patch` (same 10 files, 0 new plugin test files in patch, 0 overlap with the other 3 plugins).
2. On pristine `v0.2.26` (`9494105c`):
   - Standalone `git apply --binary --check` + apply + `git diff --check`.
   - 4-plugin lexical apply (`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-quota-extension`), 0 overlap.
   - `gofmt -l` empty on all 10 patched Go files and all 5 test files.
   - **UNFILTERED** 5-package `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit` → **exit 0**.
   - 5-package `go vet -mod=readonly -tags=unit` → **exit 0**.
   - TypeSafe (`./internal/pkg/typesafe`) & SystemOne (`-run 'SystemOne'`) regressions → **exit 0**.
3. Run builds **sequentially**:
   - Standalone: `cd plugins/gemini-decisions && UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` → exit 0, 10 binaries, Darwin arm64 `-version` = `0.2.26`.
   - Combined: `cd /Users/minami/Code/S/Sub2API-Plugins && python3 -B scripts/build.py` → exit 0, 10 binaries, Darwin arm64 `-version` = `0.2.26`.
   - Verify all 20 binaries are strictly newer than latest edit under `plugins/gemini-decisions/`.
4. Move all temporary `/tmp` directories to `/Users/minami/.Trash/...`.
5. Update `.trellis/tasks/11-29-gemini-decision-api/research/implementation-report-bridge.md` with exact `wc -l` counts, test counts, unfiltered 5-package results, and fresh build timestamps.
6. Notify coordinator: `hc send t1w2 '...'`.
