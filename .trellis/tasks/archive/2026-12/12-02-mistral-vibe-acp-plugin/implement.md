# Implementation Plan (v5, amended 2026-12-11): `plugins/sub2api-mistral-provider`

> **Precedence**: `research/v5-plan-amendments.md` (A1–A12, user-approved) overrides conflicting text in `research/v5-plan-part{1,2}-*.md`.
>
> **Strict Boundaries**: Zero breaking changes towards Sub2API (`.trellis/spec/backend/quality-guidelines.md#no-breaking-changes-towards-sub2api`). Zero edits to root `scripts/build.py`, `tests/test_build.py`, sibling submodules, `.trellis/spec/*`, or `README.md`. Generate all 6 patches fresh from pristine `Wei-Shaw/sub2api v0.2.27` (`4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5`). **100% English comments** in all added patch lines and plugin test files (full-line and trailing), except kept upstream comments on edited upstream lines (A3).

## 1. Locked Scope & Budgets

- **Decisions**: A (Alpine private GLIBC) = Keep-Slim; B (`30s` parked MCP continuation, no `staleTokenMatch`) = Keep-Slim; C (Codex WS bridge) = Keep-Slim; D (`openai_model_mapping.go`) = Cut (`0` edits).
- **Zero-edit upstream files**: `CNProviderQuotaCell.vue`, `api/admin/cnProviders.ts`, `pricing_service.go`, `openai_model_mapping.go`.
- **Budgets**: 6 patches `~5,960 L` total (`0001` ~520, `0002` ~700, `0003` ~2,000, `0004` ~1,440, `0005` ~680, `0006` ~620); 5 plugin test suites `~2,050–2,400 L` (excluding `support.py`, `test_build.py`, `test_installer_test.go`).

## 2. Ordered 6-Patch Checklist

### `0001-platform-catalog.patch` (~520 L)
1. Registrations: `config.go` (`+1`, exactly `"api.mistral.ai"`), `domain/constants.go`, `domain/platforms.go`, `service/domain_constants.go`, `service/provider_profile.go` (inline `"mistral-small-latest"`), `service/upstream_billing_probe.go` (`"mistral.ai"`), `handler/admin/account_handler.go` (smallest hook using `DefaultMistralModelIDs()`), `handler/gateway_handler.go` (`defaultModelIDsForPlatform` case, TypeSafe-style `Models` branch, `compositeAvailableModels` term; no `writeModelsList` branch), `service/account.go` (`+3/-0` Mistral `break` in `case APIProtocolAnthropic:`), `service/billing_service.go` (`+3/-0` one guarded line in `getFallbackPricing`), `service/composite_platform.go` (`case "mistral":` + `isMistralModel` at end of switch), `service/upstream_models.go` (`+2/-0` `case "api.mistral.ai":`), and the 6 upstream Go enumeration fixtures.
2. `service/mistral.go` (~260 L): `DefaultMistralModelIDs()` (only model-ID export), one `isMistralModel` prefix list, `mistralFallbackPricing` (A1: live `pricingService.GetModelPricing("mistral/"+model)` first, compact static family map second, Mistral names only), metadata-driven thinking/effort rules (A4, `GetUpstreamModelMetadata`, unchanged when no metadata), `openAIUpstreamRetryKey`, single `mistralUpstreamError` + `parseMistralError` + `mistralErrorResponse`, single `redactMistralText`, wallet/lane resolution, `handleMistralUpstreamError`.

### `0002-runtime-install.patch` (~700 L)
1. `mistral_acp_install.go`: pinned `mistralVibeVersion = "3.2.0"` downloader, HTTPS-only redirects, safe extraction, `builtins/vibe` removal in stage, `--version` smoke, slim Alpine private GLIBC (single `os.OpenRoot`, 64 MiB shared budget), older `v*` cleanup.
2. `mistral_acp_proc_unix.go` / `mistral_acp_proc_windows.go`: process group / Job Object launch and kill, sorted env block.

### `0003-runtime-session.patch` (~2,000 L)
1. `mistral_acp_runtime.go`: `mistralACPManager`, 3 disjoint non-nested leaf locks, 1-session-per-worker JSON-RPC lifecycle, slim `30s` parked continuation, single-active hashed `0600` profile, direct `logger.L()`.
2. `mistral_acp_egress.go`: `http.ServeMux` + `httputil.ReverseProxy` (`FlushInterval: -1`, `Rewrite`, `Transport` via `HTTPUpstream.Do`, `ModifyResponse`, `ErrorHandler`), surgical `tools`/`tool_choice` filter, `/v1/models/{id}` card from `GetUpstreamModelMetadata` with defaults (A4). `mistralEgressTapReader` records the step failure and wakes the session at the moment it returns an error (A9).
3. `mistral_acp_mcp.go`: shared-gate `/mcp/{cap}`, `_mcp_naming` codec, `60/150 ms` batching, `nextBatch` rotation.

### `0004-gateway-forwarding.patch` (~1,440 L)
1. Hooks: `account_test_service.go` (`+3/-0`), `openai_gateway_cc_pipeline.go` (early Mistral return), `openai_plugin_transport.go` (`+3/-0`), `openai_gateway_service.go` (ONE struct field + `closeMistralRuntime()`), `openai_gateway_chat_completions.go` (guarded branch, unnamed returns kept), `openai_gateway_forward.go` / `openai_gateway_messages.go` (guarded `beginMistralForward`), `openai_upstream_connection_reset.go` (insert-only `+4/-0`; justify the cap in the report or delete it), `openai_gateway_handler.go`, `openai_ws_forwarder_ingress.go`, `openai_ws_http_bridge.go`.
2. `mistral_http.go` (~780 L, typed `encoding/json`, Vibe 3.2.0 / PayG normalizer, `sendMistralHTTPChat`, `sendMistralCCUpstreamRequest`, `doMistralAccountTestUpstream`, `processMistralTestStream`, hybrid normalizer, WS bridge helpers) and `mistral_acp.go` (~520 L, zero DTO glue, no `mistralACPLog`/`normalizeMistralACPRequest`/`mistralACPFinishReason`).

### `0005-quota-account-policy.patch` (~680 L)
1. Hooks: `account_repo.go` (`rows.Err()` untouched, `BulkUpdate` keeps `ELSE extra` for non-Mistral `NULL`), `scheduler_cache.go` (`buildSchedulerMetadataAccount` only), `admin_account.go` (`BulkUpdateAccounts` skips missing non-Mistral IDs), `cn_provider_quota_service.go`, `model_rate_limit.go` (inline `a != nil && a.Platform == PlatformMistral`), `ratelimit_service.go`.
2. `repository/account_repo_mistral_quota.go` (~240 L) and `service/mistral_usage.go` (~290 L).

### `0006-admin-ui.patch` (~620 L)
1. Zero edits to `CNProviderQuotaCell.vue` and `api/admin/cnProviders.ts`.
2. New: `MistralQuotaCell.vue` (~145 L, uses exported `cnQuotaCellVisible`, upstream `-` placeholder when not visible, module-local debounce/backoff map, 4 stale-reply guards, `isMistralWindow` predicate), `MistralAccountFields.vue` (component only), `mistralAccount.ts` (`applyMistralExtra`).
3. Hooks: `AccountUsageCell.vue` (mount + import only; `L879` untouched), `credentialsBuilder.ts` (`+4` labels, `+3` `cnQuotaCellVisible` branch), `useModelWhitelist.ts` (append Mistral-owned IDs, keep all 10 upstream entries, 6 presets), `CreateAccountModal.vue`, `EditAccountModal.vue`, `ModelIcon.vue`, `PlatformIcon.vue`, `UseKeyModal.vue`, `platformCatalog.builtin.json`, `locales/{en,zh}/admin/accounts.ts`, `types/index.ts`, `keyGroupProviders.ts`, `platformColors.ts`, 5 upstream Vitest enumeration fixtures.

### Flat plugin tests (`~2,050–2,400 L`, 0 CJK comments)
1. `test_mistral_acp_runtime_test.go` (~800 L, keep name): `PoolLifecycle`, `EgressReverseProxy` (including tap-reader failure record), `MCPBatchAndResume`, `ProvisionerAndGLIBC`.
2. `test_mistral_service_test.go` (~780 L): HTTP Vibe/PayG and normalizer, metadata-driven thinking/effort (with and without metadata), `mistralFallbackPricing` (live `mistral/` hit, static fallback, non-Mistral name returns `nil`), ACP gateway and `402/2304` fallback, `processMistralTestStream`, WS bridge, rate limits, quota probe, `BulkUpdateAccounts` non-Mistral safety.
3. `test_account_repo_mistral_quota_test.go` (~280 L).
4. `test_mistral_handler_test.go` (~70 L).
5. `test_mistral_account_ui.test.ts` (~320 L): `MistralQuotaCell` (visible and `-` placeholder), `AccountUsageCell` isolation, modals, `'codestral-mamba'` kept.

## 3. Verification Gates

1. Standalone (`6/6`) and 5-plugin sequential `git apply --binary` on pristine `v0.2.27`.
2. CJK gate (full-line + trailing comments, A3 exemption) = 0; `gofmt -d` = 0.
3. Upstream non-Mistral Go/Vitest suites, standalone + 5-plugin Go `vet` & `-race`, cross-OS `go vet`, frontend `check:i18n` + `vue-tsc` + `vitest`, installer Go tests (`13/13`), Python `test_build.py` (`4/4` + `4/4`).
4. Single-pass standalone 5-target `scripts/build.py` with `TMPDIR="<tmp>/.sub2api-v5-build-tmp"` (10 binaries, `0` `BUILD_INFO.txt`, `0` `._*`, `0` `__pycache__`).
5. `trellis-check` read-only audit, then explicit user approval.

## 4. v5.1 Struct De-Overwrapping & Concurrency Hygiene Pass (Locked Scope, 2026-12-11)

> **Authority**: `research/v5-struct-cleanup-review-part1.md` and `research/v5-struct-cleanup-review-part2.md` are authoritative for this pass (in addition to `research/v5-plan-amendments.md` A1–A12). If any item conflicts with the code or causes a build/vet/race/apply failure, **STOP and report immediately** instead of improvising outside scope.

### Allowed Files (Strict Boundary — Zero Out-of-Bounds Edits)
- Work tree (`<tmp>/.sub2api-v5-build-tmp/wt`):
  - Plugin-owned Go files: `backend/internal/service/mistral.go`, `mistral_acp_install.go`, `mistral_acp_proc_unix.go`, `mistral_acp_proc_windows.go`, `mistral_acp_egress.go`, `mistral_acp_mcp.go`, `mistral_acp_runtime.go`, `mistral_acp.go`, `mistral_http.go`, `mistral_usage.go`.
  - Upstream Go files (ONLY this 1 file): `backend/internal/service/model_rate_limit.go` (update `a.mistralLaneState(time.Now())` -> `a.mistralLane(time.Now())`, keeping the exact 2-line Mistral-guarded footprint).
- Repo patches: regenerate ONLY `plugins/sub2api-mistral-provider/patches/0001..0005.patch`. **`0006-admin-ui.patch` MUST remain byte-identical** (`sha256: 9259af5c6b44fb6311db0d54ae11aefcfacb9a5e94878e8ca1caecf555707343`).
- Repo plugin tests: update ONLY `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go` and `tests/test_mistral_service_test.go` (do NOT touch `test_account_repo_mistral_quota_test.go`, `test_mistral_handler_test.go`, `test_mistral_account_ui.test.ts`, `test_build.py`, `test_installer_test.go`, `support.py`).
- Forbidden: zero edits to frontend, `account_repo*.go`, `scheduler_cache.go`, `admin_account.go`, `openai_*.go`, `.trellis/spec/*`, `README.md`, root `scripts/`, sibling submodules, `go.mod`/`go.sum`; no `git commit`/`push`/`reset`.

### Target Type Reduction (`66 -> 46` Go types; `52 -> 35` top-level structs)
1. **Delete 5 dead/duplicate fields**: `mistralLaneState.Mode`, `mistralChatRequest.stream`, `mistralACPManager.beforeParkPublish` (+ `L1914-1916` check), `mistralACPManager.drainTimeout` (-> `const acpDrainTimeout = 2 * time.Second`), `mistralRequestState.sealed` (identical to `usedACP`).
2. **Delete/merge 17 top-level structs & 2 other Go types**:
   - `0001` (`mistral.go`): drop `mistralLaneState` -> `(a *Account) mistralLane(now time.Time) (lane mistralLane, canFallback bool, blockedUntil time.Time, err error)` and `mistralPrimaryLane(mode string) mistralLane`. Drop unused `known bool` param on `mistralModelCard`.
   - `0002` (`mistral_acp_install.go`, `proc_{unix,windows}.go`): drop `mistralACPInstaller` -> `ensureACPRuntime(ctx, root)` + plain helpers; drop `acpChildSpec` -> `acpCommand.start(dir string, env []string, extraArgs ...string)` delegating to `startACPChild(executable string, args, env []string, dir string)` in both Unix & Windows; rename/generalize `acpBoundedOutput` -> `acpBoundedBuf` (`mu`, `data`, `limit`, `tail bool`) for reuse by `0003`.
   - `0003` (`mistral_acp_egress.go`, `mcp.go`, `runtime.go`): drop `acpToolResult` -> `map[string]json.RawMessage`; drop `acpOutbound` -> unify into `acpRPC` (marshal `Params`/`Result` to `json.RawMessage`, marshaling `params` before `w.mu` in `registerCall`); drop `acpStderrTail` -> reuse `acpBoundedBuf{limit: 4096, tail: true}`; drop `acpCleanupClaim` -> return `*acpSession` from `claimCleanupLocked` + `runCleanup(worker, sess)`; drop `acpAcquire` + `acpAcquireKind` (+ dead `deadSlot`); drop `acpUsageMark` -> inline 3 fields on `acpSession`; drop `acpPendingRPC` -> move `beforePublish` onto `acpRPCResult` (`w.pending map[uint64]*acpRPCResult`); drop `acpResume` -> fold `resumePrefix`, `resumeCalls`, `resumeResults` onto `acpTurn` (drop duplicate `fullHash`); drop `acpParked` -> keep `parkedPrefix` + `parkedCalls` on `acpWorker` under `m.mu` and read immutable `sess.accountID` + `sess.configHash` (**NEVER** read `s.prefixHash` or `s.frozenBatch` under `m.mu`); drop `acpSession.request` -> keep immutable `model`, `accountID`, `configHash` on `acpSession`, pass `request` to `startColdStep`, replace `len(s.request.tools) > 0` with `len(s.mcpTools) > 0`; drop `acpAttempt.UpstreamModel`, `acpTurnResult.model` (keep `upstreamModel` on `mistralRequestState`), `acpSession.mcpPrefix`, `acpUpdate.client` (map `kind` to `"text"`/`"reasoning"` in `parseACPSessionUpdate`), `acpTapReader.account` (use `t.step.account`), `acpWorker.activeSess`/`retireOverflow`/`url` (use single `session atomic.Pointer[acpSession]` + `manager *mistralACPManager`).
   - `0004` (`mistral_acp.go`, `mistral_http.go`): drop `mistralResumeCandidate` (inline into `buildMistralACPTurn`), local `toolHash` (hash sorted `[]acpToolDef`), `mistralEventSink` (inline into `forwardViaMistralACP`, dropping duplicate `started` and dead `s.state != nil`); merge `mistralWireMessage` into `mistralChatMessage` (**MANDATORY**: keep `ToolCalls json.RawMessage` with `json:"tool_calls,omitempty"`, `Content json.RawMessage` WITHOUT `omitempty`, `ReasoningContent`/`Reasoning` WITH `omitempty`); trim `mistralChatRequest` from 17 fields to 5 (`fields`, `model`, `wireModel`, `messages`, `tools`) + tiny DRY `maxTokens()`/`sampling()` helpers; drop `mistralToolIDs` (10-line closure inside `buildMistralHTTPPayload`) and local `pendingTurn` (use `pendingOrder` + `pendingByRaw`, deleting on observe).
   - `0005` (`mistral_usage.go`): demote `mistralBudgetDetail` to local `budgetDetail` inside `queryMistralQuota` (**DO NOT** replace `var budget struct` with `map[string]*struct{...}`); merge `mistralQuotaSnapshotRepository` + `mistralQuotaResetRepository` into ONE `mistralQuotaRepository`.
3. **Fix 2 pre-existing concurrency races**:
   - Initialize `worker.manager`, `worker.token`, `worker.cap`, `worker.stderr` (`limit: 4096, tail: true`) inside `launchACPWorker` BEFORE spawning `w.read()` / writer / wait goroutines.
   - In `acquireTurn` (`acpAcquireResume`), capture `sess := worker.session.Load()` BEFORE `m.mu.Unlock()`.
4. **4 REJECTED items (DO NOT TOUCH)**:
   - Keep `mistralClientInputError` (5 lines; sentinel `%w` pollutes HTTP 400 text and fails `go vet`).
   - Do NOT replace `mistralChatMessage`/`Tool`/`ToolCall` with `apicompat.Chat*`.
   - Keep `acpArchSpec` (7 lines).
   - Keep `acpModelCard` (4 lines).

### Verification Gates for v5.1
1. Regenerate `0001..0005.patch` using `make_patches.py` (verify `0006` byte-identical to `9259af5c...707343`); verify standalone `6/6` and 5-plugin `16/16` sequential `git apply` + standalone tree byte-equal to work tree.
2. CJK comment gate = 0; `gofmt -l` = empty.
3. `go vet` on standalone (`darwin`, `GOOS=windows GOARCH=amd64`, `GOOS=linux GOARCH=arm64`) and combined tree.
4. Go `-race -tags=unit` on standalone and combined trees (`TestMistral*` in `service`, `repository`, `handler` + upstream `service` unit tests touching touched packages).
5. Single-pass standalone 5-target `scripts/build.py` with `TMPDIR="<tmp>/.sub2api-v5-build-tmp"` (10 binaries, 0 `BUILD_INFO.txt`, 0 `._*`, 0 `__pycache__` introduced).
6. Report exact before/after struct counts, patch line counts + sha256, binary sha256s, and gate outputs.

## 5. v5.2 Pre-Existing Check Findings Fix Pass (Locked Scope, 2026-12-11)

> **Approval**: User explicitly approved fixing Findings #1, #2, #4, #5 and dropping Finding #3 (semantic outbox suppression removed from task docs; `UpdateMistralQuotaSnapshot` matches upstream `UpdateUpstreamBillingProbeSnapshot`). Follow anti-redundancy and minimal-patch rules strictly — zero new helpers, zero new structs, zero out-of-bounds edits. If any conflict or gate failure arises, **STOP and report immediately**.

### Allowed Files (Strict Boundary — Zero Out-of-Bounds Edits)
- Work tree (`<tmp>/.sub2api-v5-build-tmp/wt`):
  1. `backend/internal/service/openai_ws_http_bridge.go` (Finding #1)
  2. `backend/internal/service/mistral_acp.go` (Finding #2)
  3. `backend/internal/service/mistral_http.go` (Finding #5)
  4. `backend/internal/service/admin_account.go` (Finding #4)
- Repo patches: regenerate ONLY `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` and `0005-quota-account-policy.patch`.
  - These 4 patches **MUST remain byte-identical**:
    - `0001-platform-catalog.patch`: `44ff57b9177c201bfaa428210de7a68a30921a3feca7a33af5fc2637174600e2`
    - `0002-runtime-install.patch`: `b038560eb5c949c14ee602830ea2cdc533937f3e3d980191e350c1daba40c2a5`
    - `0003-runtime-session.patch`: `c5b257184c5c82d13efea3460ea224b542e7336e74e79d5873baaa37ebf173ff`
    - `0006-admin-ui.patch`: `9259af5c6b44fb6311db0d54ae11aefcfacb9a5e94878e8ca1caecf555707343`
- Repo plugin tests: update ONLY `plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go` (add focused assertions for Finding #1 WS bridge error preservation and Finding #5 `tool_calls` null entry). Do NOT touch any other test file.
- Forbidden: zero edits to `account_repo_mistral_quota.go`, frontend files, any other Go files, `.trellis/spec/*`, `README.md`, root `scripts/`, sibling submodules, `go.mod`/`go.sum`; no `git commit`/`push`/`reset`.

### Exact 4 Fixes
1. **Finding #1 (`openai_ws_http_bridge.go:621-629`)**: Inside `if account.Platform == PlatformMistral { ... }`, return `nil, err` immediately when `doMistralWSBridgeRequest` returns `err != nil` (+3 lines, matching upstream `if buildErr != nil { return nil, buildErr }` and all 3 `sendCCUpstreamRequest` callers). Do NOT add `errors.As` type branches at line 630; do NOT touch `mistral_http.go` or `mistral_acp.go` for #1.
2. **Finding #2 (`mistral_acp.go:81-97`)**: Inside the `mistralACPRuntime` init goroutine, capture `closeManager, manager = manager, nil` under `rt.mu` when `rt.closed && err == nil`, call `rt.mu.Unlock()` first, and invoke `closeManager.close(closeCtx)` (10s timeout) **outside `rt.mu` and BEFORE `close(ready)`** (so `closeMistralRuntime` waiting on `<-ready` still waits for shutdown completion). Zero new helpers or structs.
3. **Finding #4 (`admin_account.go:668`)**: Guard `beforeMistral` allocation/map clone behind `if account.Platform == PlatformMistral` (`var beforeMistral *Account; if account.Platform == PlatformMistral { beforeMistral = ... }`) so non-Mistral `UpdateAccount` calls do zero extra work.
4. **Finding #5 (`mistral_http.go:989-1006`)**: In `normalizeChoice`, unmarshal `message["tool_calls"]` ONCE directly into `var rawCalls []map[string]json.RawMessage`, guard `if call == nil { continue }`, rewrite `call["id"]` only for matched entries (`callsChanged := true`), and re-marshal `message["tool_calls"]` only when `callsChanged` (setting `changed = true`). Preserves `n.seenTools[index] = true` when `len(rawCalls) > 0` and eliminates both the nil panic and the duplicate `json.Unmarshal`.

### Verification Gates for v5.2
1. Regenerate `0004` and `0005` using `make_patches.py` (confirm `0001`, `0002`, `0003`, `0006` byte-identical to the hashes above); verify standalone `6/6` and 5-plugin `16/16` sequential `git apply --binary` + standalone tree byte-equal to work tree.
2. CJK comment gate = 0; `gofmt -l` = empty on changed files.
3. `go vet` on standalone (`darwin`, `GOOS=windows GOARCH=amd64`, `GOOS=linux GOARCH=arm64`) and combined tree.
4. Go `-race -tags=unit` on standalone and combined trees (`TestMistral*` in `service`, `repository`, `handler` + upstream `service` unit tests covering WS bridge / admin account).
5. Single-pass standalone 5-target `scripts/build.py` with `TMPDIR="<tmp>/.sub2api-v5-build-tmp"` (10 binaries, 0 `BUILD_INFO.txt`, 0 `._*`, 0 `__pycache__` introduced).
6. Report exact diffs, patch line counts + sha256, binary sha256s, and gate outputs.

## 6. v5.3 Live-E2E Regression Fix Pass (Locked Scope, 2026-12-11)

> **Approval**: User explicitly approved fixing both regressions caught by the v5.2 live 128k E2E (`scratch/live-v52-report.md`): (1) critical `vibe_acp` egress `Request.RequestURI can't be set in client requests` blocker, and (2) minor `Mistral lane selected` numeric enum log regression. Zero out-of-bounds edits; STOP and report immediately on any conflict or gate failure.

### Allowed Files (Strict Boundary — Zero Out-of-Bounds Edits)
- Work tree (`<tmp>/.sub2api-v5-build-tmp/wt`):
  1. `backend/internal/service/mistral_acp_egress.go` (Fix #1: clear `pr.Out.RequestURI, pr.Out.TransferEncoding = "", nil` in `Rewrite`)
  2. `backend/internal/service/mistral.go` (Fix #2: change `type mistralLane uint8` to `type mistralLane string` with `""`, `mistralModeVibeHTTP`, `mistralModeVibeACP`, `"api_http"`)
  3. `backend/internal/service/mistral_http.go` (Fix #2: log `zap.String("lane", string(current))` at `Mistral lane selected`)
- Repo patches: regenerate ONLY `0001-platform-catalog.patch`, `0003-runtime-session.patch`, and `0004-gateway-forwarding.patch`.
  - These 3 patches **MUST remain byte-identical**:
    - `0002-runtime-install.patch`: `b038560eb5c949c14ee602830ea2cdc533937f3e3d980191e350c1daba40c2a5`
    - `0005-quota-account-policy.patch`: `753623c586ecdc7c0f4678a7f540d743416963059b904a410415bb54c560790e`
    - `0006-admin-ui.patch`: `9259af5c6b44fb6311db0d54ae11aefcfacb9a5e94878e8ca1caecf555707343`
- Repo plugin tests: update ONLY `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go` (route a real `http.Client.Do` egress call to an `httptest.NewServer` in `TestMistralACPEgressFailures` so `ReverseProxy` -> `http.Client.Do` compatibility is permanently tested; 100% English comments). Do NOT touch any other test file.
- Forbidden: zero edits to any upstream files, `account_repo*.go`, frontend files, `.trellis/spec/*`, `README.md`, root `scripts/`, sibling submodules, `go.mod`/`go.sum`; no `git commit`/`push`/`reset`.

### Exact 2 Fixes
1. **Fix #1 (Critical — `mistral_acp_egress.go:183`)**: Inside `ReverseProxy.Rewrite`, add `pr.Out.RequestURI, pr.Out.TransferEncoding = "", nil` right after `pr.Out = pr.Out.WithContext(ctx)` so `m.upstream.Do` (`http.Client.Do`) accepts cloned server requests without `http: Request.RequestURI can't be set in client requests` or stale chunked transfer encoding.
2. **Fix #2 (Minor — `mistral.go:156-163` & `mistral_http.go:740`)**: Change `type mistralLane uint8` to `type mistralLane string` (`laneUnavailable = ""`, `laneVibeHTTP = mistralModeVibeHTTP`, `laneVibeACP = mistralModeVibeACP`, `laneAPIHTTP = "api_http"`) and change `mistral_http.go:740` from `zap.Uint8("lane", uint8(current))` to `zap.String("lane", string(current))` (0 net lines, zero new helper functions).

### Verification Gates for v5.3
1. `gofmt -l` on changed Go files + `test_mistral_acp_runtime_test.go` (empty).
2. Regenerate `0001`, `0003`, `0004` via `make_patches.py`; confirm `0002`, `0005`, `0006` byte-identical to locked hashes above.
3. `apply-check.sh` (standalone `6/6` byte-equal to `wt` + 5-plugin combined `16/16`).
4. `cjk_gate.py` = 0 hits.
5. `go vet` on standalone (`darwin`, `GOOS=windows GOARCH=amd64`, `GOOS=linux GOARCH=arm64`) and combined tree.
6. Go `-race -tags=unit` on standalone and combined trees (`TestMistral*` in `service`, `repository`, `handler`).
7. Single-pass standalone 5-target `scripts/build.py` with `TMPDIR="<tmp>/.sub2api-v5-build-tmp"` (log to `<tmp>/.sub2api-v5-build-tmp/build-v5.3.log`, verify 10 binaries, `0` `BUILD_INFO.txt`, `0` `._*`, `0` `__pycache__`).
8. Report exact diffs, patch line counts & SHA-256s, gate results, and the 10 binary SHA-256s (especially `darwin-arm64` server binary for the live E2E re-run).

## 7. v0.2.28 Direct Rebase & Logic Fix Pass (User-Approved Locked Scope, 2026-12-12)

> **Authority**: User explicitly approved **A1-1/A3, A2-1, A4, A5, B1–B4 (all removed)**, and exact **ASD-STE100 (`/output`) English comments** against pristine `Wei-Shaw/sub2api v0.2.28` (`aa5d53fe81509314f371d53e3b3aa6495ac88b00`). Supersedes the earlier aborted draft in `<tmp>/.sub2api-v0228-build-tmp` and workspace patches. Keep all v5.1/v5.2/v5.3 fixes and `NO BREAKING CHANGES TOWARDS Sub2API` invariants intact. If any unexpected conflict or test failure arises, **STOP and report immediately**.

### Workspace & Strict Scope
- Move any prior draft `<tmp>/.sub2api-v0228-build-tmp` to Trash via `/usr/bin/trash` (NEVER `rm -rf`), then create a fresh work tree at `<tmp>/.sub2api-v0228-build-tmp/wt` from pristine `<scratch>/upstream-v0228` (`aa5d53fe81509314f371d53e3b3aa6495ac88b00`). Do NOT modify `scratch/upstream-v0227`, `scratch/upstream-v0228`, or `<tmp>/.sub2api-v5-build-tmp`.
- **Byte-identical patches (DO NOT MODIFY)**:
  - `0002-runtime-install.patch`: `b038560eb5c949c14ee602830ea2cdc533937f3e3d980191e350c1daba40c2a5`
  - `0003-runtime-session.patch`: `f3f1bff65c883413d1963fae36a1045892180d67625a1eadc7400ec6bab6f0f6`
- **Patches to regenerate fresh from pristine `upstream-v0228`**:
  - `0001-platform-catalog.patch`, `0004-gateway-forwarding.patch`, `0005-quota-account-policy.patch`, `0006-admin-ui.patch` (all `-U3` LF-only, strictly file-disjoint across the exact 68 files in `make_patches.py`).
- **Submodule workflow & plugin test files**:
  - `plugins/sub2api-mistral-provider/.github/workflows/build.yml:11`: `default: v0.2.28`.
  - `plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go` and `tests/test_account_repo_mistral_quota_test.go` (focused regression assertions for A1-1/A3, A2-1, A4, A5, B1, B4; 100% English ASD-STE100 comments).
- **Forbidden**: zero edits to `pricing_service.go`, `CNProviderQuotaCell.vue`, `api/admin/cnProviders.ts`, `openai_model_mapping.go`, `getModelPricingAtOnce`, root `scripts/build.py`, root `.github/workflows/build.yml`, root `tests/`, sibling submodules, `.trellis/spec/*`, `README.md`, `go.mod`/`go.sum`; no `git commit`/`push`/`reset`.

### Exact Logic Fixes & Verbatim Approved ASD-STE100 Comments
1. **A1-1 + A3 (`0001`: `mistral.go` + `billing_service.go:1235`)**:
   - In `mistral.go`, update `isMistralModel` with this exact comment:
     ```go
     // isMistralModel reports whether a lowercase model name belongs to a Mistral family.
     // It rejects third-party models and names with ":" unless they start with "ft:".
     // This filter protects Ollama Cloud pricing checks for models such as "mistral-large-3:675b" and "devstral:24b".
     // It also keeps those models out of Mistral composite pools.
     func isMistralModel(normalized string) bool {
     	if strings.HasPrefix(normalized, "ft:") {
     		normalized = strings.TrimPrefix(normalized, "ft:")
     	} else if strings.Contains(normalized, ":") {
     		return false
     	}
     	for _, prefix := range mistralModelPrefixes {
     		if strings.HasPrefix(normalized, prefix) {
     			return true
     		}
     	}
     	return false
     }
     ```
   - In `billing_service.go`, keep `s.mistralFallbackPricing(modelLower)` at **L1235** (after `jev-latest`, before Ollama Cloud L1458, `d = 11` from `gemini-decisions`) with this exact comment:
     ```go
     	// Check Mistral pricing before the Ollama Cloud "mistral-large-3" match below.
     	// Official "mistral-large-3" and "ft:mistral-*" names use Mistral catalog or fallback prices.
     	// isMistralModel rejects Ollama Cloud names with ":" so they reach the Ollama Cloud rule.
     	if pricing := s.mistralFallbackPricing(modelLower); pricing != nil {
     		return pricing
     	}
     ```
2. **A2-1 (`0004`: `mistral_acp.go:919-933`)**:
   - In `finalizeMistralForward`, compute `preserveResponseID := out.OpenAIWSMode && out.RequestID != ""` once before L920 and guard both L920 and L931 `out.RequestID` assignments, with this exact comment:
     ```go
     	// Keep the "resp_..." response ID on the WebSocket HTTP bridge.
     	// Ingress stores out.RequestID as bridgeLastResponseID to check later previous_response_id turns.
     	// An upstream X-Request-Id breaks Turn 2 and later turns if it replaces out.RequestID.
     	preserveResponseID := out.OpenAIWSMode && out.RequestID != ""
     ```
3. **A4 (`0001`: `mistral.go` + `billing_service.go:1634,1654`)**:
   - Add shared `mistralIdentifiedPricing(model string) *LiteLLMModelPricing` in `mistral.go` with exact comment:
     ```go
     // mistralIdentifiedPricing returns an identified LiteLLM "mistral/<model>" token price card.
     // It does not use offline mistralFamilyPrices prefix guesses.
     ```
     Uses `isMistralModel(bare)` + `s.pricingService.GetIdentifiedModelPricing("mistral/" + bare)` + `!live.TokenPricingAbsent`. Reuse it in `mistralFallbackPricing` (zero duplication) and add 3-line hooks in `HasIdentifiedTokenPricing` (L1634) and `HasIdentifiedPositiveTokenPricing` (L1654) (`d = 410 / 430` from `gemini-decisions`).
4. **A5 (`0001`: `mistral.go` + `0005`: `model_rate_limit.go:95,133`)**:
   - Add constants `mistralUpstreamLimitReason = "mistral_upstream_limit"`, `mistralBudgetExhaustedReason = "mistral_budget_exhausted"`, `mistralBudgetScopeKey = "mistral:budget"` in `mistral.go` (replace L562/566 literals).
   - Extend private `a.mistralLane(now)` directly to return `(lane mistralLane, canFallback bool, blockedUntil time.Time, blockedScope string, err error)` (**NO thin wrapper `mistralLaneDecision`**; update the 3 production call sites in `mistral_http.go:727` and `model_rate_limit.go:45,66` + tests), tracking winning scope (`mistral:shared` / `mistral:vibe` / `mistral:api` / `mistral:overage` / `mistral:budget`).
   - Add `mistralRateLimitDiagnostic(now)` in `mistral.go` with exact comment:
     ```go
     // mistralRateLimitDiagnostic reports the active Mistral rate limit or budget block for scheduler diagnostics.
     ```
   - In `model_rate_limit.go`: hook `a.mistralRateLimitDiagnostic(time.Now())` into `activeModelRateLimitDiagnostic` (L95) and append `mistralUpstreamLimitReason`, `mistralBudgetExhaustedReason` to `modelRateLimitDiagnosticReasonPrefixes` (L133).
5. **B1–B4 Redundancy Cleanups (ALL REMOVED)**:
   - **B1 (`0005`: `account_repo_mistral_quota.go`)**: delete L60–65 (`account_mode` projection; native `scheduler_cache.go:1656` covers it); keep L66–73 (`allow_api_fallback` + `MistralManagedExtraKeys`).
   - **B2 (`0005`: `admin_account.go:1101`)**: drop L1101 prefetch-`if` edit (`v0.2.28` already has `|| len(input.Extra) > 0`); compute `modeTouched || fallbackTouched` inside hunk #10 (L1121).
   - **B3 (`0006`: `UserPlatformQuotaModal.spec.ts`)**: keep hunk #1 (L118 `'mistral'`) ONLY; drop hunks #2–#5.
   - **B4 (`0004`: `mistral_http.go` + `openai_ws_http_bridge.go:622`)**: delete `mistral_http.go:1087-1091` (`turn <= 1` check) and unused `coderws` import; drop unused `payload` & `turn` parameters from `doMistralWSBridgeRequest` and update `openai_ws_http_bridge.go:622` call (`validateMistralResponsesHistory` remains for HTTP `/v1/responses` in `openai_gateway_forward.go:24`).
6. **Mechanical Context Re-Anchors**: Re-anchor all `ollama_cloud` colliding hunks across `0001` (12 files), `0004` (2 files), `0005` (1 file), `0006` (10 files, including `CreateAccountModal.spec.ts:827` = `['OpenCode', 'Command Code', 'Cline', 'Mistral', 'Ollama']` and `platformCatalog.builtin.json` matching `domain/platforms.go` order) per `research/v0228-rebase-audit.md` & `research/v0228-fix-design.md`.

### Verification Gates for `v0.2.28`
1. Confirm `0002` and `0003` remain byte-identical to their locked SHA-256 hashes; all 6 patches `-U3`, LF-only, strictly file-disjoint.
2. Fresh `git apply --binary` on pristine `v0.2.28`: standalone `6/6` (byte-equal to `<tmp>/.sub2api-v0228-build-tmp/wt`) AND 3-plugin combined (`codex-candy-eval` + `gemini-signature-rectifier` + `sub2api-mistral-provider`, `14/14`).
3. CJK comment gate = `0`; `gofmt -l` = empty; all newly added/edited comments conform to ASD-STE100 (`/output`).
4. `go vet` on standalone (`darwin`, `GOOS=windows GOARCH=amd64`, `GOOS=linux GOARCH=arm64`) and 3-plugin combined (`darwin`).
5. Go `-race -tags=unit`:
   - Standalone & 3-plugin combined `TestMistral*` (`service`, `repository`, `handler`)
   - Upstream `v0.2.28` suites: `TestFrontendBuiltinPlatformCatalogInSync`, Ollama Cloud pricing suites (`composite_pool_audit_r6_test.go`, `ollama_cloud_pricing_test.go`, `ollama_cloud_dynamic_catalog_pricing_test.go`), `response_model_billing_test.go`, platform/contract/composite enumeration suites (`domain`, `model`, `service`, `server`), `TestProxyOpenAIWSHTTPBridge*`, `TestUpdateAccount_*` / `TestBulkUpdateAccounts*`, `model_rate_limit` tests.
6. Frontend checks on `v0.2.28` standalone tree: `check:i18n`, `vue-tsc --noEmit`, `vitest` (`test_mistral_account_ui.test.ts` + all 5 modified upstream specs + `PlatformUsageBreakdown.spec.ts`).
7. Python `PYTHONDONTWRITEBYTECODE=1 python3 -B plugins/sub2api-mistral-provider/tests/test_build.py` (`4/4`, 0 `__pycache__`/`.pyc`).
8. Single-pass standalone 5-target build:
   `UPSTREAM_TAG=v0.2.28 TMPDIR="<tmp>/.sub2api-v0228-build-tmp" PYTHONDONTWRITEBYTECODE=1 COPYFILE_DISABLE=1 python3 -B <repo>/plugins/sub2api-mistral-provider/scripts/build.py` (log to `<tmp>/.sub2api-v0228-build-tmp/build-v0.2.28.log`), verify **10 fresh `v0.2.28` binaries** under `plugins/sub2api-mistral-provider/dist/build/`, `0` leftover `v0.2.27` binaries, `0` `BUILD_INFO.txt`, `0` `._*`, `0` `__pycache__`/`.pyc`.

### Post-Check Test-Only Micro-Fix (User-Approved 2026-12-12)
- **`0001-platform-catalog.patch` only** (zero production code edits; `0002`–`0006` and the 10 `v0.2.28` binaries remain untouched/byte-identical): update `backend/internal/service/ollama_cloud_scheduling_test.go:50` from `30` / `14 个具体平台` to `32` / `15 个具体平台` (12th upstream platform-enumeration fixture; covered by A3 upstream-kept-comment exemption; also add `ollama_cloud_scheduling_test.go` to `scratch/make_patches.py` `0001` list).
- **`plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go`**: add a concise, non-tautological 3-line assertion calling `proxyOpenAIWSHTTPBridgeTurn` (`turn == 1`) with a valid JSON payload and a Mistral account whose `doMistralWSBridgeRequest` fails (for example invalid `account_mode`), asserting the returned error is preserved directly and NOT wrapped in `*UpstreamFailoverError` by `openai_ws_http_bridge.go:630`.
- **Focused re-verification** (no redundant 8m binary rebuild since 0 production files changed): `0002`–`0006` byte-identical, standalone `6/6` + 3-plugin `14/14` apply on pristine `v0.2.28`, CJK gate = 0, `gofmt -l` empty, `go test -race -tags=unit ./internal/service` (`TestOllamaCloudPlatform_SchedulerSnapshotPlatforms` + `TestMistral*` + full `./internal/service` pass).

### `mistralLane` Type & `mistralPrimaryLane` Wrapper Removal (User-Approved 2026-12-12)
- **Strict scope**: remove redundant `type mistralLane string`, the 4 `lane*` constants (`laneUnavailable`, `laneVibeHTTP`, `laneVibeACP`, `laneAPIHTTP`), and `mistralPrimaryLane(mode string)` in `backend/internal/service/mistral.go` (`0001`).
- Replace with plain validated `mode string` (`""` = unavailable, `mistralModeVibeHTTP`, `mistralModeVibeACP`, `AccountModePayG`) across ONLY:
  1. `backend/internal/service/mistral.go` (`0001`): `a.mistralLane(now)` returns `(mode string, canFallback bool, blockedUntil time.Time, blockedScope string, err error)`; `mistralRateLimitDiagnostic` checks `mode != ""`; ASD-STE100 comments updated.
  2. `backend/internal/service/mistral_http.go` (`0004`): `buildMistralHTTPPayload`, `sendMistralCCUpstreamRequest`, `mistralLaneUserAgent` use plain `mode string` directly (`state.accountTest` uses `mode` directly from `mistralAccountSettings` without `mistralPrimaryLane`; 402 fallback switches `current = AccountModePayG`; debug log stays `zap.String("lane", current)`).
  3. `backend/internal/service/model_rate_limit.go` (`0005`): check `mode == ""` instead of `lane == laneUnavailable`.
  4. `plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go`: update `mistralLane` / `lane*` assertions to `string` / `mistralModeVibeHTTP` / `mistralModeVibeACP` / `AccountModePayG` / `""`.
- **Locked byte-identical patches (DO NOT MODIFY)**:
  - `0002-runtime-install.patch`: `b038560eb5c949c14ee602830ea2cdc533937f3e3d980191e350c1daba40c2a5`
  - `0003-runtime-session.patch`: `f3f1bff65c883413d1963fae36a1045892180d67625a1eadc7400ec6bab6f0f6`
  - `0006-admin-ui.patch`: `f3d4ee2753493675b8091b241cbcd97961d3c2e4a6a6204621f32efdf822798a`
- **Verification**: regenerate `0001`, `0004`, `0005`; standalone `6/6` + 3-plugin `14/14` apply on pristine `v0.2.28`; `gofmt -l`; CJK gate (0 unexempted hits); cross-OS `go vet`; standalone + 3-plugin `-race` (`TestMistral*` + `TestOllamaCloudPlatform_SchedulerSnapshotPlatforms`); single-pass 5-target `UPSTREAM_TAG=v0.2.28 scripts/build.py` (10 fresh `v0.2.28` binaries, 0 `BUILD_INFO.txt`, 0 `._*`, 0 `__pycache__`).

---

## 9. Upstream `v0.2.29` Rebase (`B1-1` + `C1` + `C2` + `C3-1`, User-Approved 2026-12-12)

- **Target baseline**: `Wei-Shaw/sub2api v0.2.29` (commit `b0d97176144fddc6e860a011bb43e10397650165`, Go `1.27.5`), audited in `research/v0229-rebase-and-logic-audit.md` (`0` Category A logic conflicts, `0` static test count changes).
- **Work tree**: Create a fresh work tree at `<tmp>/.sub2api-v0229-build-tmp/wt` from pristine read-only `<scratch>/upstream-v0229` (NEVER edit `scratch/upstream-v0229`).
- **Approved Changes (STRICTLY SCOPED — zero unapproved logic or comment edits)**:
  1. **B1-1 (`0005`: `backend/internal/service/admin_account.go` `UpdateAccountExtra`)**:
     Replace `account, err := s.accountRepo.GetByID(ctx, id)` with `account, err := loadAccount()` inside `if _, exists := updates["allow_api_fallback"]; exists` (reusing `v0.2.29`'s memoized `loadAccount` closure at `L1111-1122`).
  2. **C1 (`0005`: `backend/internal/service/admin_account.go` `UpdateAccount`)**:
     Keep Mistral's 3-line cleanup block at the end of `if account.Extra != nil` (`v0.2.29:935-943`), re-anchoring trailing context to `v0.2.29:944-945` (`if account.Extra != nil && !isOpenAIAutoResetCreditAccount(account) {` / `stripOpenAIAutoResetCreditManagedExtra(account.Extra, true)`).
  3. **C3-1 (Regenerate ONLY `0001`, `0005`, `0006` for zero-offset apply on `v0.2.29`)**:
     - Regenerate `0001-platform-catalog.patch` (5 offset hunks refreshed, zero code changes), `0005-quota-account-policy.patch` (B1-1 + C1 + offset hunks refreshed), and `0006-admin-ui.patch` (14 offset hunks refreshed, zero code changes) via `scratch/make_patches.py` (overwriting ONLY `0001`, `0005`, `0006`).
     - **LOCKED BYTE-IDENTICAL PATCHES (DO NOT MODIFY — verify exact SHA-256 unchanged)**:
       - `0002-runtime-install.patch`: `b038560eb5c949c14ee602830ea2cdc533937f3e3d980191e350c1daba40c2a5` (1017 lines)
       - `0003-runtime-session.patch`: `f3f1bff65c883413d1963fae36a1045892180d67625a1eadc7400ec6bab6f0f6` (2913 lines)
       - `0004-gateway-forwarding.patch`: `5a05061dc0bbfeea52a293841d33cced7f52b87d547a4af9f1812328ca14dcca` (2442 lines)
     - Keep all 5 test files in `plugins/sub2api-mistral-provider/tests/` untouched unless a real `v0.2.29` failure surfaces — if ANY unexpected failure occurs, STOP and report to user before modifying logic/tests.
  4. **C2 (`plugins/sub2api-mistral-provider/.github/workflows/build.yml`)**:
     - Line 11: `default: v0.2.28` -> `default: v0.2.29`
     - Line 73: `go-version: "1.27.4"` -> `go-version: "1.27.5"`
- **Verification Gates for `v0.2.29`**:
  1. Verify exact SHA-256 of `0002`, `0003`, `0004` unchanged; verify all 6 patches are `-U3`, LF-only, strictly file-disjoint.
  2. Fresh `git apply --binary` on pristine `v0.2.29`:
     - Standalone `6/6` with **0 offsets** (byte-equal to `<tmp>/.sub2api-v0229-build-tmp/wt`).
     - 3-plugin combined (`codex-candy-eval` + `gemini-signature-rectifier` + `sub2api-mistral-provider`, `14/14`) in BOTH orders (`siblings+mistral` and `mistral+siblings`).
  3. `gofmt -l` empty; CJK comment gate = `0` unexempted hits (only A3 upstream-kept `ollama_cloud_scheduling_test.go:50`).
  4. Cross-OS `go vet` on standalone (`darwin`, `GOOS=windows GOARCH=amd64`, `GOOS=linux GOARCH=arm64`) and 3-plugin combined (`darwin`).
  5. Go tests (local `GOTOOLCHAIN=auto` fetches `go1.27.5` automatically):
     - Standalone & 3-plugin combined `-race -tags=unit`: `TestMistral*` (`./internal/service`, `./internal/repository`, `./internal/handler`) + `TestOllamaCloudPlatform_SchedulerSnapshotPlatforms`.
     - Full upstream backend packages (`go test -tags=unit ./...`) on standalone `v0.2.29` tree (note known upstream external-DNS test `TestValidateCreateParams_CheckModeMatrix/quota_probe_requires_primary_model` if offline, and report exact pass/fail counts).
  6. Frontend verification on `v0.2.29` tree: `check:i18n`, `vue-tsc --noEmit`, full `vitest` suite (including `test_mistral_account_ui.test.ts` + all upstream specs).
  7. Python `PYTHONDONTWRITEBYTECODE=1 python3 -B plugins/sub2api-mistral-provider/tests/test_build.py` (`4/4`, 0 `__pycache__`/`.pyc`).
  8. Single-pass 5-target build: `UPSTREAM_TAG=v0.2.29 TMPDIR="<tmp>/.sub2api-v0229-build-tmp" PYTHONDONTWRITEBYTECODE=1 COPYFILE_DISABLE=1 python3 -B <repo>/plugins/sub2api-mistral-provider/scripts/build.py` (log to `<tmp>/.sub2api-v0229-build-tmp/build-v0.2.29.log`), verifying **10 fresh `v0.2.29` binaries**, `0` leftover `v0.2.28` binaries, `0` `BUILD_INFO.txt`, `0` `._*`, `0` `__pycache__`/`.pyc`.

---

## 10. `vibe_acp` Post-`[DONE]` Egress Race Structural Fix & `mistral_http` Same-Class Fix (User-Approved 2026-12-13)

- **Authoritative spec**: `research/acp-egress-done-race-audit.md` (zero upstream Sub2API edits, zero spec edits, zero new structs/wrappers, `4/6` patches locked byte-identical).
- **Work tree**: `<tmp>/.sub2api-v0229-build-tmp/wt` (pristine `scratch/upstream-v0229` stays untouched).
- **Exact Approved Edits**:
  1. `backend/internal/service/mistral_acp_egress.go` (`0003`):
     - Add sentinel `errACPEgressAborted = errors.New("vibe-acp closed upstream stream before completion")` (non-wrapping).
     - Add `reqCtx context.Context` to `acpTapReader`; pass `r.Context()` in `serveChat` and use `errACPEgressAborted` in `defer tap.finish(errACPEgressAborted)`.
     - In `ErrorHandler`: check `step.ctx.Err() != nil -> tap.finish(ctxErr)` and `r.Context().Err() != nil -> tap.finish(errACPEgressAborted)` before transport error logging/redaction.
     - Extract `observeLine(line []byte)`; short-circuit `observe` immediately when `t.done == true`; in `Read`, flush remaining `t.line` via `observeLine` when `lineErr == nil && err == io.EOF && len(t.line) > 0`; settle `t.finish(nil)` immediately when `t.done == true` (before returning bytes to `ReverseProxy`), returning `(n, nil)` when `err == nil` and `(n, io.EOF)` on post-`[DONE]` read errors when `t.step.ctx.Err() == nil`; map pre-`[DONE]` `t.reqCtx.Err() != nil && t.step.ctx.Err() == nil` to `errACPEgressAborted`.
     - In `finish`: normalize `if ctxErr := t.step.ctx.Err(); ctxErr != nil { safeErr = ctxErr }`, skip redaction for `errACPUpstreamTruncated`/`errACPEgressAborted`, call only `t.sess.finishAttempt(t.step, t.index, *t.attempt, safeErr)` (drop redundant `recordFailure` call).
     - Use verbatim ASD-STE100 comment on `acpTapReader` from `research/acp-egress-done-race-audit.md:148-152`.
  2. `backend/internal/service/mistral_acp_runtime.go` (`0003`):
     - Merge `finishAttempt` + `recordFailure` into one single-lock `finishAttempt` (preserving `step.phase != acpStepSealed` for `index >= 0` admitted attempt/failure storage, and `s.step == step && step.phase == acpStepActive` for pre-admit failure storage, `signalLocked()`, and `cancelUpstream()` outside lock) + 1-line `recordFailure(step, err)` calling `s.finishAttempt(step, -1, acpAttempt{}, err)`.
     - Use verbatim ASD-STE100 comment on `finishAttempt` from `research/acp-egress-done-race-audit.md:153-156`.
  3. `backend/internal/service/mistral_acp.go` (`0004`):
     - At `L748-752`, compute `safeErr := mistralSafeTurnError(account, turnErr)` once, log `zap.Error(safeErr)` in `"Mistral ACP turn failed"`, and pass `safeErr` to `writer.CloseWithError(safeErr)`.
     - In `mistralSafeTurnError` (`L881`), add `errACPUpstreamTruncated` and `errACPEgressAborted` to the preserved-sentinel case.
  4. `backend/internal/service/mistral_http.go` (`0004`):
     - In `mistralCCResponseNormalizer.Read` (`L903`), guard `n.flushFrame()` with `if len(n.frame) > 0 && (err == nil || errors.Is(err, io.EOF))`.
  5. **Regression Tests** (`plugins/sub2api-mistral-provider/tests/`):
     - `test_mistral_acp_runtime_test.go`: update `mistralFakePrompt` to break on `[DONE]` + support `"abort-early"`, add 4 deterministic `httptest.NewServer` + `http.Flusher` + `<-r.Context().Done()` cases (post-`[DONE]` stall/close, pre-`[DONE]` abort -> `errACPEgressAborted` & `!context.Canceled`, unterminated `[DONE]` EOF, caller cancel -> `context.Canceled`), using verbatim ASD-STE100 comment from `research/acp-egress-done-race-audit.md:157-160`.
     - `test_mistral_service_test.go`: verify `mistralSafeTurnError` preserves sentinels while redacting secrets, and `mistralCCResponseNormalizer` preserves `context.Canceled` on partial JSON frame.
- **Locked Byte-Identical Patches (DO NOT MODIFY)**:
  - `0001-platform-catalog.patch`: `03d3cfd16d822d3cdaf205bf6768fe82c96ed18a8cdc3d8af0303a83d94ab48b` (`982` L)
  - `0002-runtime-install.patch`: `b038560eb5c949c14ee602830ea2cdc533937f3e3d980191e350c1daba40c2a5` (`1017` L)
  - `0005-quota-account-policy.patch`: `fa9475b484c68c03ae51d4f62cbc66dbd6db75e4b6a7304240fa8958167d7763` (`955` L)
  - `0006-admin-ui.patch`: `943b710c775420216b1ad99b5427f9eda8da03b460d9cfb3892b154cd189416e` (`836` L)
- **Verification**: regenerate ONLY `0003` & `0004`; verify exact locked SHA-256s of `0001`/`0002`/`0005`/`0006`; standalone `6/6` (0 offsets) + 3-plugin `14/14` (both orders) on pristine `v0.2.29`; `gofmt -l`; CJK gate (0 unexempted hits); cross-OS `go vet`; standalone + 3-plugin `-race -tags=unit` (including `-count=5` on the new egress race tests); Python `test_build.py` (`4/4`); single-pass 5-target `UPSTREAM_TAG=v0.2.29 scripts/build.py` (log `<tmp>/.sub2api-v0229-build-tmp/build-v0.2.29-acprace.log`, 10 fresh `v0.2.29` binaries newer than patch edits, 0 `BUILD_INFO.txt`/`._*`/`__pycache__`).

---

## 11. Post-Final-Check & Live-Diagnostics Approved Fixes (User-Approved 2026-12-13)

- **Authoritative audits**: `.trellis/tasks/12-13-sync-plugins-v0229/research/fix-plan-structural-audit.md` and `acp-content-parse-audit.md` (`0` upstream Sub2API file edits, `0` spec edits, `0` new types, `1` shared 2-caller helper).
- **Exact Approved Edits (5 items across `0003`, `0004`, `0005`, `0006`)**:
  1. **ACP `parseACPSessionUpdate` `.content` array parse fix (`0003`, `mistral_acp_runtime.go:1820-1845`, net `-4` lines)**:
     - Change `Content` field to `json.RawMessage` (add `"github.com/tidwall/gjson"` import, already in `package service`).
     - In `case "agent_message_chunk":` and `case "agent_thought_chunk":`, set `parsed.kind, parsed.text = "text"/"reasoning", gjson.GetBytes(update.Content, "text").String()` and delete the stacked `!= ""` guards (`applyUpdate`, `installID`, and drain already drop empty text). Keep fail-closed decode for envelope/id/sessionId/string fields.
     - Regression tests (`test_mistral_acp_runtime_test.go`): emit a `tool_call_update` with array `content` in `mistralFakePrompt` (`+2` lines) + concise table unit test (~12 lines) for `parseACPSessionUpdate` covering message, thought, and tool-call array.
  2. **`M1` `MistralQuotaCell.vue` `finally` fix (`0006`, `MistralQuotaCell.vue:374`, `0` net lines)**:
     - Change `if (isCurrent()) loading.value = false` to `if (current === generation) loading.value = false`. Do NOT add lines to `watch(snapshotKey)`.
     - Regression test (`test_mistral_account_ui.test.ts`): same-`id` snapshot change during an in-flight probe drops the stale reply and still clears `loading` so the probe button stays enabled.
  3. **`M3` `resetMistralQuota` comment fix (`0005`, `mistral_quota.go:880-881`, `0` net lines)**:
     - Rewrite ONLY the inaccurate `"in one repository call"` doc comment to match the two-call implementation (keep full `model_rate_limits` wipe and code body untouched).
  4. **`M-LIVE-1` Client-facing last-2xx-attempt usage (`0004`, `mistral_acp.go:789-797`, `+8` lines incl. comment, `0` new helpers)**:
     - Inline backward scan over `result.attempts` at the SSE `usage` emit site to pick the last 2xx attempt with `a.UsageKnown` for all 3 client fields (`prompt_tokens`, `completion_tokens`, `cached_tokens`; NO `min()` clamp, NO single-call helper, NO `observeACPChunk` change). Keep `result.usage` and `finalizeMistralForward` billing sum untouched.
     - Regression test (`test_mistral_service_test.go`): two-attempt 200 result (`160/0/10` then `162/160/12`) emits `prompt_tokens=162, cached_tokens=160, total_tokens=174` to client while `finalizeMistralForward` records summed `{322, 22, 160}`.
  5. **`M-LIVE-2 + 3(a)` Shared deterministic 9-char Mistral tool-ID generator (`0003` + `0004`, `~+2` net lines, `1` shared 2-caller helper)**:
     - Add ONE unexported `sha256` -> 9-char `[0-9A-Za-z]{9}` base62 helper reusing `mistralBase62Alphabet` (`0004` `mistral_http.go` or `0003` `mistral_acp_mcp.go`, package `service`).
     - HTTP (`0004` `mistral_http.go` `buildMistralHTTPPayload`): remove `"crypto/rand"`; keep already-valid unused `[0-9A-Za-z]{9}` IDs verbatim; deterministically hash invalid or colliding IDs (appending `#<n>` on collision against left-to-right `usedWireIDs`) and record only remapped IDs in `reverseIDs`.
     - ACP (`0003` `mistral_acp_mcp.go` / `mistral_acp_runtime.go`): remove `callPrefix` field and assignment; generate emitted tool IDs via the same helper seeded with `s.mcpToken + ":" + strconv.Itoa(seq)` (zero `s.mcpToken` substring exposure).
     - Regression tests: HTTP (`test_mistral_service_test.go`) valid 9-char ID unchanged across turns, invalid `"call_abc"` maps deterministically identically across turns and restores; ACP (`test_mistral_acp_runtime_test.go`) emitted IDs match `^[0-9A-Za-z]{9}$`, unique per batch, no `s.mcpToken` substring, and echoing emitted IDs resumes cleanly.
- **Explicitly Excluded (DO NOT TOUCH)**: `M2`, `L1`, `H1`, `M-LIVE-3(b)`, `M-LIVE-3(c)`, `M-LIVE-4`, `observeACPChunk` rewrite, `0001-platform-catalog.patch`, `0002-runtime-install.patch`.
- **Verification**: verify `0001` & `0002` byte-identical; standalone `6/6` (0 offsets) + 5-plugin bidirectional apply (both orders, `diff -rq` empty) on pristine `v0.2.29`; `gofmt -l`; `0` new CJK comments; Go `vet` & unit/`-race` tests + Vitest; refresh BOTH standalone `plugins/sub2api-mistral-provider/dist/build` (`scripts/build.py`) AND root complete 5-plugin `dist/build/` (`10` fresh `v0.2.29` binaries newer than newest patch edits, `0` `BUILD_INFO.txt`/`._*`/`__pycache__`). Live multi-turn test runs ONLY after user deploys the rebuilt binaries.
