# Research: Function-Driven v0.2.27 -> v0.2.28 -> v0.2.29 Audit (codex-candy-eval, gemini-signature-rectifier, Template & Root Tooling)

- **Query**: Function-driven upstream `v0.2.27 -> v0.2.28 -> v0.2.29` audit for `plugins/codex-candy-eval`, `plugins/gemini-signature-rectifier`, all other `plugins/` / template entries, and root build/CI tooling.
- **Scope**: internal (workspace plugins, root build kit, active specs, pristine upstream `v0.2.27`/`v0.2.28`/`v0.2.29`)
- **Date**: 2026-12-13

---

## 1. Workspace Plugin & Build-Kit Inventory

### 1.1 `plugins/` vs `.gitmodules`

| Directory (`plugins/`) | In `.gitmodules` | Patches | `build.yml` Tag / Go | Git State |
|---|---|---|---|---|
| `codex-candy-eval` | Yes | 7 (`0001`–`0007`) | `v0.2.27` / `1.27.4` | `2b2b619` (`m`: build-kit dirty) |
| `gemini-decisions` | Yes | 1 | `v0.2.27` / `1.27.4` | `3e3f478` (`m`; audited separately) |
| `gemini-signature-rectifier` | Yes | 1 | `v0.2.27` / `1.27.4` | `b16ddcf` (`m`: build-kit dirty) |
| `sub2api-plugin-template` | Yes | 0 (`.gitkeep`) | `v0.2.27` / `1.27.4` | `2034c60` (`m`; skipped by combined build) |
| `sub2api-quota-extension` | Yes | 1 | `v0.2.27` / `1.27.4` | `6a559bf` (`m`; audited separately) |
| `sub2api-mistral-provider` | **NO** | 6 (`0001`–`0006`) | `v0.2.29` / `1.27.5` | Untracked local repo (`main` unborn, no commits/remote) |

### 1.2 Build-Kit File Parity (Root + All 6 Plugins)

- Byte-identical across root and all 6 plugins:
  - `scripts/build.py` (`8b93b40ec9c0`; `PNPM="pnpm@12.16.1"`, `PTERM="github.com/pterm/pterm@v0.12.84"`, `GO_BUILD_FLAGS="-trimpath -gcflags=all=-dwarf=false"`)
  - `tests/support.py` (`baf63b63b3c3`), `tests/test_build.py` (`455efabcb370`), `tests/test_installer_test.go` (`9ad228bd5ba0`), `scripts/installer/` (8 files, `5c5a9a0c15df`).
- Root + all 5 registered submodules have aligned uncommitted edits (`M`/`m`) in `scripts/build.py`, `tests/support.py`, `tests/test_build.py` (`GO_BUILD_FLAGS` + isolated `installer-gocache`).
- Divergent file: `.github/workflows/build.yml` (`fbc227df2458` at `v0.2.27` / Go `1.27.4` in root + 5 submodules vs `295f34f92699` at `v0.2.29` / Go `1.27.5` in `sub2api-mistral-provider`).

### 1.3 Upstream `v0.2.29` Toolchain vs `scripts/build.py`

- `backend/cmd/server/VERSION`: `0.2.27` -> `0.2.28` -> `0.2.29`.
- `backend/go.mod`: `go 1.27.4` -> `go 1.27.5` (no `toolchain` line); `scripts/build.py:105-107` copies `go 1.27.5` cleanly into the installer module.
- `frontend/package.json`: minor bumps (`dompurify ^3.5.0`, `vue-i18n ^11.4.25`, `@intlify/message-compiler 11.4.25`, override `dompurify@<3.5.0`); no `packageManager` field; `scripts.build` unchanged. `PNPM="pnpm@12.16.1"` translation to `pnpm-workspace.yaml` remains compatible.
- `go vet ./internal/server ./internal/server/routes ./internal/web` (+ `./internal/codexeval ./internal/service ./internal/handler/admin ./internal/repository`): **PASS** on `v0.2.29` (Go `1.27.5`).
- `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest tests/test_build.py`: **4/4 PASS**.

---

## 2. Patch Check, Coexistence (`d >= 4`) & Dry-Run Results on `v0.2.29`

### 2.1 `git apply --check --binary -v` on Pristine `v0.2.29`

| Plugin / Patch | Result | Exact Offsets on `v0.2.29` (vs `v0.2.27`) |
|---|---|---|
| `codex-candy-eval/0001,0002,0003,0005,0006` | CLEAN | New files only (0 offsets; `0003` has 3 pre-existing whitespace warnings) |
| `codex-candy-eval/0004-admin-channel.patch` | CLEAN | `repository/http_upstream.go` #1 `+2` at L315 (`0` on `v0.2.27`) |
| `codex-candy-eval/0007-sub2api-integration.patch` | CLEAN | `routes/admin.go` #2 `+2` (L407), #3 `+2` (L589); `service/admin_account.go` #1 **`+123`** at L815 (`+23` on `v0.2.27`); `web/embed_on.go` #1 `+7` (L360) |
| `gemini-signature-rectifier/gemini-signature-rectifier.patch` | CLEAN | `service/gemini_messages_compat_service.go` #1–#6 **`+9`** at L1132/1292/1328/1345/1365/1396 (`0` on `v0.2.27`); `frontend/src/api/admin/settings.ts` #1 **`+23`** at L1474 (`0` on `v0.2.27`); `SettingsView.vue` #2–#3 `+1` at L9242/12330 (same on `v0.2.27`) |

### 2.2 Shared-File Coexistence Across All 5 Active Plugins on `v0.2.29`

- **`gemini-signature-rectifier`**: **0 shared modified files** with any other plugin.
- **`codex-candy-eval`**: shares **2** existing files:

| File (`v0.2.29`) | Plugin A (Edit / Context) | Plugin B (Edit / Context) | Distance `d` | Verification |
|---|---|---|---|---|
| `service/admin_account.go` | `sub2api-mistral-provider` `0005` #4 (L813 / L810–815) | `codex-candy-eval` `0007` #1 (L818 / L815–820) | **`d = 5`** (`>= 4`) | Shares unchanged L815 (`delete(normalizedExtra, UpstreamModelMetadataExtraKey)`). Applied cleanly in **both orders**. |
| `service/admin_account.go` | `codex-candy-eval` `0007` #1 (L818 / L815–820) | `sub2api-quota-extension` #4 (L841 / L838–843) | **`d = 23`** (`>= 4`) | No context overlap. |
| `server/routes/admin.go` | `codex-candy-eval` `0007` #2 (L401 / L398–403) | `sub2api-quota-extension` #1 (L412 / L409–414) | **`d = 11`** (`>= 4`) | No context overlap. |

### 2.3 Empirical Dry-Run Verification on `v0.2.29` (Go `1.27.5`)

On temporary `/tmp/` copies (removed via `/usr/bin/trash`) with `codex-candy-eval` + `gemini-signature-rectifier` + `sub2api-mistral-provider` applied in both `candy->rectifier->mistral` and `mistral->rectifier->candy` orders:
- `go vet` (7 packages): **PASS**.
- `codex-candy-eval` Go tests (`repository`, `handler/admin`, `codexeval`, `service` — 44 tests): **ALL PASS**.
- `gemini-signature-rectifier` Go tests (`service` 16 tests, `handler/admin` 1 test): **ALL PASS**.
- JS/Vue suites (`test_ui.cjs`, `test_rectifier_settings.test.ts`): skipped in lightweight `/tmp/` dry-run (no `node_modules`); all upstream UI files they touch/depend on (`ModelWhitelistSelector.vue`, `AppSidebar.vue`, `common.ts`, `router/index.ts`, `embedded-url.ts`, `SettingsView.vue`, `en/zh admin/settings.ts`) are **unchanged** `v0.2.27 -> v0.2.29`.

---

## 3. Deep Functional Audit — `plugins/codex-candy-eval`

### Category A — Real Functional Conflicts / Behavioral Bugs / Missing Upstream Hooks

#### A1 [HIGH]: Multi-Protocol / `ollama_cloud` (`v0.2.28`) Evaluation Sender Endpoint Bug & Third-Party Key Leak Risk

- **Upstream evidence (`v0.2.28`/`v0.2.29`)**:
  - `service/provider_profile.go:215-227`: added `PlatformOllamaCloud` (`Routing: ProviderRoutingByInbound`, `DefaultAPIProtocol: APIProtocolAdaptive`, `DefaultTestModel: ""`, native Chat/Responses/Anthropic endpoints).
  - `service/account.go:1217-1233`: `Account.GetBaseURL()` returns `"https://api.anthropic.com"` for **any** `AccountTypeAPIKey` with empty `credentials["base_url"]` (except `PlatformTypeSafe`).
  - `service/account.go:1691-1695`: `Account.GetOpenAIBaseURL()` explicitly returns `""` (not `api.openai.com`) for `IsMultiProtocolAPIKey()` to avoid leaking third-party keys.
  - `service/openai_gateway_messages_anthropic_native.go:156-171`, `service/account_test_service_cn_adaptive.go:250-257`, `service/account_test_service.go:491-495`: `nativeAnthropicMessagesURL` explicitly omits `?beta=true` for `ollama_cloud` / CN / `opencode_go` (third-party endpoints reject `?beta=true`).
  - `service/account_test_service_cn_adaptive.go:166-183`: adaptive Responses tests use `GetCNProtocolBaseURL(APIProtocolResponses)` (not `GetOpenAIBaseURL()`, which reads `api_base_urls.chat_completions`) and call `normalizeDeepSeekResponsesRequestBody`.
- **Plugin evidence (`0004-admin-channel.patch`, `account_codex_eval_service.go`)**:
  1. **Dead fallback + key leak to `api.anthropic.com`**: `sendCodexAnthropicEvaluation` (L659, L687–689) calls `baseURL := credentialAccount.GetBaseURL()` first, then only checks `if baseURL == "" { baseURL = credentialAccount.GetAnthropicProtocolBaseURL() }`. For every `AccountTypeAPIKey` with empty `base_url`, `GetBaseURL()` returns `"https://api.anthropic.com"`, making L688 **unreachable dead code** and sending `ollama_cloud`/`deepseek`/`kimi`/`zhipu`/`minimax`/`opencode_go` (`api_protocol=anthropic`) API keys to `https://api.anthropic.com/v1/messages?beta=true`.
  2. **Unconditional `?beta=true`**: `buildAnthropicMessagesEvalURL` (L639–648) appends `?beta=true` even for non-Anthropic native endpoints.
  3. **Adaptive Responses base URL & `api.openai.com` fallback**: `SendCodexEvaluation` (L473–498) routes default `ollama_cloud` (`adaptive`, `SupportsNativeCNResponses()==true`) to Responses (`chat=false`), reads `GetOpenAIBaseURL()` instead of `GetCNProtocolBaseURL(APIProtocolResponses)`, falls back to `"https://api.openai.com"` if empty, and bypasses `normalizeDeepSeekResponsesRequestBody` on the direct `/codex-eval` endpoint (`codexTurn` itself already sends `store:false` with no `conversation`/`previous_response_id`).
- **Options**:
  - **A1-1**: Update `sendCodexAnthropicEvaluation` to use `GetAnthropicProtocolBaseURL()` + `nativeAnthropicMessagesURL` when `credentialAccount.IsMultiProtocolAPIKey()`; update `SendCodexEvaluation` to use `GetCNProtocolBaseURL(APIProtocolResponses)` for adaptive Responses and error instead of falling back to `api.openai.com` on `IsMultiProtocolAPIKey()`.
  - **A1-2**: Keep `0004-admin-channel.patch` logic unchanged for the `v0.2.29` sync and track multi-protocol/`ollama_cloud` sender alignment separately.

#### A2 [MEDIUM]: `ollama_cloud` Pricing Gate (`v0.2.28`) Conflicts with Inspection `{"blacklist":"blacklist"}` Placeholder

- **Upstream evidence (`v0.2.28`/`v0.2.29`)**:
  - `service/account_ollama_cloud_pricing_gate.go:183-243` + `service/admin_account.go:347,635,1026,1152,1399,1594,1637`: enforces that every outbound model in `credentials.model_mapping` (or `extra.allowed_models` when mapping is empty) resolves in `billingService.GetModelPricing`.
- **Plugin evidence (`0005-inspection.patch`, `codex_inspection_models.go:1406-1420`, `account_codex_inspection.go:1329-1335`)**:
  - `PersistCodexInspectionVerdict` writes `{"blacklist":"blacklist"}` directly via SQL (`UpdateCodexInspectionState`) when `control_models` removes the final mapping entry.
  - Although inspection's priority-only `UpdateAccount` skips revalidation (`prevOutboundSet == nextSet`), any later admin `SetAccountSchedulable(true)`, `ClearAccountError`, `DuplicateAccount`, `UpdateAccount` (changing mapping/schedulable), or `BulkUpdateAccounts` fails with **`400 MODEL_PRICING_MISSING: 缺价模型: blacklist`**.
  - Additionally, `ollama_cloud` accounts using `extra.allowed_models` (empty `model_mapping`) are treated as unrestricted and skipped by `control_models`.
- **Options**:
  - **A2-1**: Skip `model_mapping` mutation (or `"blacklist"` placeholder insertion) for `account.IsOllamaCloud()` in `PersistCodexInspectionVerdict`, preserving verdict and priority adjustment without breaking the pricing gate.
  - **A2-2**: Leave unchanged (treat `control_models` on `ollama_cloud` as unsupported).

#### A3 [MEDIUM]: `ollama_cloud` Missing in `CodexEvalModels` Fallback & UI `PLATFORM_LABELS`

- **Upstream evidence (`v0.2.28`/`v0.2.29`)**: `handler/admin/account_handler.go:2991-3002` serves `account.GetOllamaCloudOutboundModels()` / `service.DefaultOllamaCloudModelIDs()` for `ollama_cloud`.
- **Plugin evidence**:
  - `0004-admin-channel.patch` (`account_codex_eval_service.go:247-318`): skips `FetchUpstreamSupportedModels` when `credentials["base_url"] == ""` (official Ollama Cloud) and falls through `fallbackCodexEvalModels` to `default:` (`openai.DefaultModels`).
  - `0006-evaluation-ui.patch` (`web/credentials.js:8-22`): `PLATFORM_LABELS` omits `ollama_cloud` (upstream `v0.2.28`) and `mistral` (`sub2api-mistral-provider`), displaying raw platform keys.
- **Options**:
  - **A3-1**: Add `PlatformOllamaCloud` case in `fallbackCodexEvalModels` (`GetOllamaCloudOutboundModels()` / `DefaultOllamaCloudModelIDs()`) and add `ollama_cloud: "Ollama Cloud"` (plus optionally `mistral: "Mistral"`) in `PLATFORM_LABELS`.
  - **A3-2**: Leave unchanged (custom literal model input and raw platform-ID fallback remain functional).

#### A4 [LOW-MEDIUM]: `v0.2.28` Codex zstd Compression (`codex_request_compression`) vs `httpClientWithGzip` on Evaluation Probes

- **Upstream evidence (`v0.2.28`/`v0.2.29`)**:
  - `service/openai_codex_request_compression.go:53-102` + `service/openai_plugin_transport.go:20`: gateway `doOpenAIUpstream` applies `Content-Encoding: zstd` when `extra.codex_request_compression == true`, while `doOpenAIAccountTestUpstream` (L28–50) does **not**.
  - `repository/http_upstream.go:220,282` + `repository/http_upstream_gzip_request.go:354-423`: `Do`/`DoWithTLS` wrap clients with `httpClientWithGzip`, gzipping JSON bodies `>= 16 KiB` without `Content-Encoding` for hosts in `gateway.upstream_gzip_request_hosts`.
- **Plugin evidence**: `codexTurn` (`codex.go:250-302`) sends ~70 KiB (`codex_context.json`) via `doOpenAIAccountTestUpstream` (`0004-admin-channel.patch:572`). Thus `codex_request_compression: true` accounts send uncompressed probes (or `gzip` instead of `zstd` if `chatgpt.com` is in `upstream_gzip_request_hosts`).
- **Options**:
  - **A4-1**: Call `applyCodexRequestCompression(req, credentialAccount)` before `doOpenAIAccountTestUpstream` for `isOAuth` in `SendCodexEvaluation`.
  - **A4-2**: Keep aligned with upstream `AccountTestService.doOpenAIAccountTestUpstream` (no compression in account tests).

#### A5 [LOW / Policy Choice]: `v0.2.29` `gpt-6.3-astra` & `persistent` Reasoning Effort

- **Upstream evidence (`v0.2.29`)**:
  - Added `gpt-6.3-astra` (`pkg/openai/constants.go:28`, `codex_gpt63_astra.json`, `openai_codex_transform.go:143,159`). `SendCodexEvaluation` already delegates to `normalizeOpenAIModelForUpstream` + `defaultCodexSynthInstructions`, so `gpt-6.3-astra` automatically receives native normalization and `CodexGPT63AstraMetadata` instructions.
  - `pkg/openai/constants.go:265-268` & `openai_reasoning_effort_policy.go:735-739`: `"persistent"` is a Codex CLI UI alias (wire value `"disabled"` / `reasoning.experimental.persistent`), NOT a raw `reasoning.effort` value.
- **Plugin evidence**: `DefaultInspectionSettings().DegradedRemoveModels` (`0005-inspection.patch:941`, contracted in `native-inspection.md:58`) omits `gpt-6.2-astra`/`gpt-6.3-astra`; `web/app.js:11` `DEFAULT_EFFORTS` omits `"persistent"` (correct for raw `reasoning.effort`); `codex.go:136` retains `codex-tui/0.163.0` (fork-owned by `haowang02`).
- **Options**:
  - **A5-1**: Keep `DegradedRemoveModels` and `DEFAULT_EFFORTS` unchanged (honors `native-inspection.md:58` and upstream fork parity; admins can add `gpt-6.3-astra` via dropdown/custom entry).
  - **A5-2**: Add `gpt-6.3-astra` to `DefaultInspectionSettings().DegradedRemoveModels` (requires updating `native-inspection.md:58` and tests).

### Category B — Upstream Redundancies (`codex-candy-eval`)

- **None.** No upstream replacement for Candy/Fingerprint/Pelican/SIWC evaluation, inspection coordinator, `codex_eval_inspection_*` state, or `HTTPUpstreamRequestError`.

### Category C — Mechanical Re-Anchors, Workflow/Go `1.27.5` Bumps, Static Fixtures (`codex-candy-eval`)

1. `plugins/codex-candy-eval/.github/workflows/build.yml`: bump `default: v0.2.27` -> `v0.2.29` (L11), `go-version: "1.27.4"` -> `"1.27.5"` (L73).
2. `plugins/codex-candy-eval/tests/native_inspection_fixture.py`: bump `v0.2.27` -> `v0.2.29` (L48–51; mirrors prior commit `2b2b619`).
3. Mechanical hunk re-anchoring: `0004-admin-channel.patch` (`http_upstream.go` `+2`), `0007-sub2api-integration.patch` (`admin_account.go` `+123`, `routes/admin.go` `+2`, `embed_on.go` `+7`).
4. Commit existing aligned working-tree build-kit sync (`scripts/build.py`, `tests/support.py`, `tests/test_build.py`).

### Category D — Verified Safe Upstream Changes (`codex-candy-eval`)

- **`codex_eval_inspection_*` preservation across all `v0.2.28`/`v0.2.29` write paths**:
  - `UpdateAccount` (`admin_account.go:817+`): 3 keys preserved; `prepareCodexFingerprintExtraForUpdate`, `stripOpenAIAutoResetCreditManagedExtra`, and `normalizeOpenAIIgnoreDefaultServiceTierDowngradeExtra` do not touch `codex_eval_inspection_*`.
  - `UpdateAccountExtra` (`admin_account.go:1096-1160`): `sanitizedCodexFingerprintExtraUpdates` strips only `codex_fingerprint_seed`; lazy `loadAccount()` does not fire for `codex_eval_inspection_enabled`; atomic JSONB `||` merge preserved.
  - `BulkUpdateAccounts` (`admin_account.go:1165+`, `account_repo.go:3239-3395`): `resetTier` strips only `openai_ignore_default_service_tier_downgrade`; `EnsureCodexFingerprintSeed` sets only `codex_fingerprint_seed`; atomic `||` merge preserves `codex_eval_inspection_*`.
  - `ApplyOAuthCredentials` (`account_handler.go:1615-1725`), `ImportCodexSession` (`account_codex_import.go:282-301`), `OpenAIQuotaAutoResetService.persistState` (`openai_quota_auto_reset.go:775-781`), `DuplicateAccount` (`admin_account.go:162-168`; explicitly unchanged per `native-inspection.md:179`): all verified safe.
- **Spark shadow accounts (`IsCredentialShadow`)**: `SendCodexEvaluation` resolves `credentialAccount` and mirrors upstream `account_test_service.go:1013-1039`; `CodexEvalModels` delegates to `FetchOpenAIModelsList` (calls `resolveCredentialAccount`); `inspectionAccounts` calls `enrichShadowParents` (`TestCodexInspectionShadowParentPlan` PASS).
- **Mistral coexistence**: `sub2api-mistral-provider` (`0004` `openai_plugin_transport.go:34`) routes `PlatformMistral` evaluation calls in `doOpenAIAccountTestUpstream` to `doMistralAccountTestUpstream`.
- **`UpdateCodexInspectionState` helpers** (`accountTransactionScope`, `clientFromContext`, `syncSchedulerAccountSnapshotDetached`, `normalizeJSONMap`, `enqueueSchedulerOutbox`): unchanged (`TestCodexInspectionStateAtomicWrite` PASS).
- **`pkg/apicompat`**: strictly additive (`v0.2.28`/`v0.2.29`); all stream tests pass.
- **Unchanged touched files**: `main.go`, `router.go`, `routes/admin.go`, `embed_on.go`, `http_upstream_port.go`, `AppSidebar.vue`, `en/common.ts`, `zh/common.ts`, `router/index.ts`, `embedded-url.ts`, `ModelWhitelistSelector.vue`.

---

## 4. Deep Functional Audit — `plugins/gemini-signature-rectifier`

### Category A — Real Functional Conflicts / Behavioral Bugs

- **None.**
- Verified evidence (`v0.2.27 -> v0.2.28 -> v0.2.29`):
  - `GeminiMessagesCompatService.ForwardNative` (`v0.2.27` L1096–1627 vs `v0.2.29` L1105–1636, 532 lines) is **100% byte-identical** (only shifted `+9` lines).
  - `v0.2.28` Vertex thinking-signature work (`geminiVertexThinkingSignatureMarker = "vertex-thought-v1:"`, `geminiVertexResponseOptions`, `historyThinkingSignature`, `attachSignatureToTrailingText`, `pkg/antigravity` `ThinkingSignaturePrefix`/`DropTextSignatures`) is strictly scoped to **Claude `/v1/messages` `Forward()`**, matching `.trellis/spec/backend/gemini-signature-rectifier.md:18` ("Keep Claude `Forward`, handler pre-cleaning, and Antigravity `ForwardGemini` unchanged").
  - `v0.2.28` `ForwardAsResponses` (`gemini_responses_compat_service.go`) converts OpenAI Responses -> Anthropic -> `forwardClaudeBodyAsOpenAI` -> `ensureGeminiFunctionCallThoughtSignatures`; does not take native Gemini `contents[].parts[]` or call `ForwardNative`.
  - `v0.2.28` Antigravity edits (`antigravity_gateway_retry.go`, `antigravity_gateway_gemini.go`, `antigravity_gateway_claude.go`) cover only 429 `Retry-After` failover and Claude streaming options.
  - All 17 Go tests (`service` 16, `handler/admin` 1) passed on `v0.2.29`.

### Category B — Upstream Redundancies

- **None.** Upstream `v0.2.28`/`v0.2.29` did not add native Gemini `/v1beta` (`ForwardNative`) proactive thought-signature normalization, Vertex bare-Tink validation, HTTP 400 recovery resend, or `gemini_native_signature_enabled`.

### Category C — Mechanical Re-Anchors & Workflow/Go `1.27.5` Bumps

1. `plugins/gemini-signature-rectifier/.github/workflows/build.yml`: bump `default: v0.2.27` -> `v0.2.29` (L11), `go-version: "1.27.4"` -> `"1.27.5"` (L73).
2. Mechanical hunk re-anchoring: `gemini_messages_compat_service.go` (`+9` on 6 hunks), `frontend/src/api/admin/settings.ts` (`+23`), `frontend/src/views/admin/SettingsView.vue` (`+1` on Hunks #2–#3).
3. Commit existing aligned working-tree build-kit sync (`scripts/build.py`, `tests/support.py`, `tests/test_build.py`).

### Category D — Verified Safe Upstream Changes

- **100% unchanged (`v0.2.27 -> v0.2.29`)**: `setting_handler_runtime.go`, `dto/settings.go`, `gemini_native_signature_cleaner.go`, `setting_features.go`, `settings_view.go`, `en/admin/settings.ts`, `zh/admin/settings.ts`, `SettingsView.vue`.
- `gemini_v1beta_handler.go`: only added `pageSize`/`pageToken` pagination to `GeminiV1BetaListModels`; `CleanGeminiNativeThoughtSignatures` and `ForwardNative` dispatch untouched.
- `frontend/src/api/admin/settings.ts` & `SettingsView.spec.ts`: only added `ollama_cloud` threshold and unknown-platform quota preservation; `RectifierSettings` and Vue test mocks unaffected.

---

## 5. Root Build Kit, `.gitmodules` & `plugins/sub2api-plugin-template` Audit

### Category A — Governance Decision Required

#### AT1 [HIGH — User Decision Required]: `plugins/sub2api-mistral-provider` Absent from `.gitmodules`

- **Evidence**: `plugins/sub2api-mistral-provider` is already synced to `v0.2.29` / Go `1.27.5` on disk, has an unborn local `main` branch (no commits/remote), and is absent from `.gitmodules`.
- **Impact**: `scripts/build.py:55-72` (`discover_plugins`) discovers submodules strictly from `.gitmodules`, so root `python3 scripts/build.py` **silently omits `sub2api-mistral-provider`** from combined builds/tests/releases.
- **Options**:
  - **AT1-1**: Keep `sub2api-mistral-provider` outside `.gitmodules` during this sync (sync root + the 5 registered submodules to `v0.2.29`), deferring Mistral registration until its remote repo is explicitly approved and published (`.trellis/spec/guides/index.md:25-31`).
  - **AT1-2**: Commit and register `plugins/sub2api-mistral-provider` in `.gitmodules` (requires explicit user approval for any GitHub remote creation/push).

### Category B — Redundancies

- **None.**

### Category C — Mechanical Workflow, Template & Doc Updates

1. Root `.github/workflows/build.yml`: bump `default: v0.2.27` -> `v0.2.29` (L11), `go-version: "1.27.4"` -> `"1.27.5"` (L73).
2. `plugins/sub2api-plugin-template/.github/workflows/build.yml`: same bump (`v0.2.29` + Go `1.27.5`).
3. Coordinate commits for existing aligned uncommitted build-kit edits (`scripts/build.py`, `tests/support.py`, `tests/test_build.py`) across root and all 5 registered submodules.
4. **Docs/Specs (require explicit user request per `.trellis/spec/guides/index.md:7`)**:
   - Root `README.md` (L23, 25, 29–33, 40–41, 47, 125) and `plugins/sub2api-plugin-template/README.md` (L17) still cite `v0.2.27`.
   - `.trellis/spec/backend/*.md` still state `v0.2.27` baseline (refresh via `trellis-update-spec` after sync).

### Category D — Verified Compatible Tooling

- `scripts/build.py`, `tests/support.py`, `tests/test_build.py`, `tests/test_installer_test.go`, `scripts/installer/` (8 files) require **zero** code changes for `v0.2.29` + Go `1.27.5`.

---

## 6. Related Specs & Caveats

- **Related Specs**: `.trellis/spec/backend/native-inspection.md`, `runtime-installation.md`, `gemini-signature-rectifier.md`, `minimal-linux-delivery.md`, `quality-guidelines.md`, `.trellis/spec/guides/index.md`.
- **Caveats**: JS/Vue suites (`test_ui.cjs`, `test_rectifier_settings.test.ts`) were not executed without `node_modules` in the lightweight `/tmp/` dry-run (all upstream UI targets verified unchanged `v0.2.27 -> v0.2.29`); `plugins/gemini-decisions` and `plugins/sub2api-quota-extension` functional audits are out of scope (only build-kit parity and shared-file hunk distances were audited here).
