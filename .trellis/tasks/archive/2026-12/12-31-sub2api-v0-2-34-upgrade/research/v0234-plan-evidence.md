# Stage 1 Plan Evidence: Sub2API `v0.2.33` -> `v0.2.34`

Date: 2026-12-31
Task: `.trellis/tasks/12-31-sub2api-v0-2-34-upgrade`
Upstream URL (`scripts/build.py:22`): `https://github.com/Wei-Shaw/sub2api.git` (unauthenticated public HTTPS and public GitHub releases API only).

---

## 1. Repository, Shared Build Kit, Version Pins, and License Baseline

### 1.1 Seven-Repository Baseline

| Repo | Branch | HEAD SHA | Working tree |
| --- | --- | --- | --- |
| `.` (parent) | `main` | `53d58a063b1d672a01d9168bd5784cfb442efdd9` | Clean tracked tree; untracked `.vscode/settings.json` and active task directory |
| `plugins/codex-candy-eval` | `main` | `469e6333cae43bef3a94e7428cdd1640ce1362de` | Clean (gitlink matches HEAD) |
| `plugins/gemini-decisions` | `main` | `8b2f6228a573f3345906de4c3b2ad4f0a1e63928` | Clean (gitlink matches HEAD) |
| `plugins/gemini-signature-rectifier` | `main` | `37ad7001af67de5980fb98e9e512ef105fccff51` | Clean (gitlink matches HEAD) |
| `plugins/sub2api-mistral-provider` | `main` | `a6a312428e252fda3fbff996bec781b3ccc2819b` | Clean (gitlink matches HEAD) |
| `plugins/sub2api-plugin-template` | `main` | `5ff61ac39b42bf70839e0806deae77ee260c18ff` | Clean (gitlink matches HEAD) |
| `plugins/sub2api-quota-extension` | `main` | `eb716ef16b520c9b20116277f3c81e828ba2f035` | Clean (gitlink matches HEAD) |

### 1.2 Shared Build Kit (12 Unedited Files + 1 Edited Workflow, 7x Identical)

| File | Baseline SHA-256 (identical across all 7 repos) | Upgrade action |
| --- | --- | --- |
| `.github/workflows/build.yml` | Identical across all 7 repos (`:11` `default: v0.2.33`) | Update `:11` to `default: v0.2.34` identically (1 SHA-256 across 7 repos) |
| `scripts/build.py` | `86f98fad0fe91ac0a103f01bef48cc4bf134846e6608b6750d9f3928c98e4790` | Keep byte-identical |
| `scripts/installer/apple.go` | `136504568baee4067260a4fa83d4f6a077c5414077f2480e864c460e2aef9d86` | Keep byte-identical |
| `scripts/installer/executable.go` | `ae77436ceea9ab3c2a191795f0ad3811ba6c8682cf0d719c6203808df92a42c5` | Keep byte-identical |
| `scripts/installer/main.go` | `2b5bdf11509ce47e16242727b969f1a6ec39c86a35f0e8826162926e23510867` | Keep byte-identical |
| `scripts/installer/messages.go` | `32ed10be109c44518483ac8f6158e43279afad49de77888b856e2fc19613afbf` | Keep byte-identical |
| `scripts/installer/native.go` | `5bdfb556126c724e13a1c13db1985b6b41fc94283286eb2181b67b958049262c` | Keep byte-identical |
| `scripts/installer/platform_unix.go` | `c52d2605c6aa7adeccc56f9ab271c391fbbb42c3b167ed7dcb73031d28d1cdfd` | Keep byte-identical |
| `scripts/installer/platform_windows.go` | `18a267d4af388dd5bc0b7cebb602e71cab6635a7b1e2b94d6d70f2cb2a5dd6aa` | Keep byte-identical |
| `scripts/installer/ui.go` | `5d32b0003c48c7ae1632e33104938ac8400b41478afd222171eeb6ee59dcab5c` | Keep byte-identical |
| `tests/support.py` | `6ba78dd806e20fc01d5be375d035867a051a34ab17ea0bb75dbdbb927495704c` | Keep byte-identical |
| `tests/test_build.py` | `99342b52a5a0083300190552270788fdc4ed68073077733d05d42beacd02587e` | Keep byte-identical |
| `tests/test_installer_test.go` | `07449285e87c7575907df59f4e5c606d287fae346ab82d05eb6c288f7c5c9bb4` | Keep byte-identical |

### 1.3 Active Version Pins (9 Files, 19 Lines; Zero Older Pins Remain)

- `7` x `.github/workflows/build.yml:11`: `default: v0.2.33` -> `default: v0.2.34` (parent + all 6 submodules).
- `README.md` (`11` lines: `:24,26,30,31,32,33,34,41,42,48,126`): update `v0.2.33` -> `v0.2.34` (keep `.exe` on Windows lines `:34` and `:48`; `:133` already uses `<upstream_tag>`).
- `plugins/sub2api-plugin-template/README.md:17` (`1` line): `UPSTREAM_TAG=v0.2.33 python3 scripts/build.py` -> `v0.2.34` (`:24` already uses `<upstream_tag>`).
- `plugins/codex-candy-eval/README.md:30` already uses `<upstream_tag>`; the other four plugins have no README. Zero `v0.2.32`, `v0.2.31`, or `v0.2.30` active pins exist outside `.trellis/tasks/archive/` and `.trellis/workspace/` journals.

### 1.4 Licenses and Codex Candy Eval Fork Status

- Upstream `LICENSE` is unchanged across `v0.2.33..v0.2.34` (`a5681bf9b05db14d86776930017c647ad9e6e56ff6bbcfdf21e5848288dfaf1b`, 164 lines, no trailing LF). `plugins/codex-candy-eval/licenses/Sub2API-LGPL-3.0.txt` matches upstream byte-for-byte; the other 6 repos carry the pre-existing 1-byte trailing LF (`e3a994d8...`). No license edits are required.
- `plugins/codex-candy-eval` CPA upstream (`https://github.com/haowang02/cpa-plugin-codex-candy-eval`) latest release is `v0.4.10` (published `2026-12-23T02:55:08Z`), already merged at two-parent commit `a28c696054bf5fc09c7da859cf26e814c2e4a7a0` (parents `0796c8a84af4d06c0615b13f66be6f10112e03fe` and `042c69b946d6a05345b93974617aac121426b3461`). No CPA upstream sync is required.

---

## 2. Upstream Sub2API `v0.2.33..v0.2.34` Structural Delta

- Tags (annotated): `v0.2.33` tag `774c9613...` -> commit `efc24fdc0bc22376cb0c5652960c4637269155b9`; `v0.2.34` tag `883cdf07...` -> commit `73c6954c498473e98a166d2143d5653dae8458d3` (direct forward ancestor).
- Release API check (`https://api.github.com/repos/Wei-Shaw/sub2api/releases/latest`, unauthenticated): returns `tag_name: v0.2.34`, `prerelease: false`, published `2026-12-31T04:15:38Z`. No newer tag exists.
- Diffstat: `46` commits (`26` non-merge), `114 files changed, 5326 insertions(+), 374 deletions(-)`.
- Version file: `backend/cmd/server/VERSION` (`0.2.33` -> `0.2.34`). No root `VERSION` file exists.
- Unchanged contract files (blob-identical): `backend/go.mod` (`92080886...`, `go 1.27.5`), `backend/go.sum` (`5ecf7313...`), `frontend/package.json` (`91bf1398...`), `frontend/pnpm-lock.yaml` (`c34f9a23...`), `Dockerfile`, `Makefile`, `.github/workflows/*`, `backend/cmd/server/main.go`, `backend/cmd/server/wire.go`, `backend/cmd/server/wire_gen.go`, `backend/ent/**`, `backend/internal/server/**`, `backend/internal/web/**`, `frontend/vite.config.ts`, `LICENSE`.
- Migrations: 1 new file `backend/migrations/255_recreate_ops_alert_silences.sql` (`ops_alert_silences` table and index only). Upstream max `255` does not collide with Mistral migration `900_mistral_channel_monitor_provider.sql`.
- Startup, version, health, and shutdown contracts (`backend/cmd/server/main.go:43-91,174-183,243-282`, `backend/internal/server/routes/common.go`): unchanged; `-version` prints `Sub2API 0.2.34 (commit: ..., built: ...)`, matching `scripts/installer/main.go:35`.
- UI delta: upstream modified only unpatched views (`AccountTestModal.vue`, `Select.vue`, `UsageTable.vue`, `UsageView.vue`, `views/admin/ops/components/*`, `ops/utils/emailSeverity.ts`) and added 2 paired keys (`useCustomTestModel`, `emptyTestModelsHint`) to `frontend/src/i18n/locales/{en,zh}/admin/accounts.ts`. Zero plugin-owned components, templates, styles, CSS tokens, props, emits, stores, or plugin locale keys changed.

---

## 3. Patch Matrix (16 Patches) and Isolated Probe Results on `v0.2.34`

Order matches `scripts/build.py:64-91` (`discover_plugins` + `apply_patches`). `plugins/sub2api-plugin-template` has 0 patches and is skipped.

| # | Patch | Baseline SHA-256 | Sections / New Files | Apply on `v0.2.34` | Action |
| --- | --- | --- | --- | --- | --- |
| 1 | `codex-candy-eval/patches/0001-evaluation-core.patch` | `4945ffc8f1e3f1b528404d465752bdd1e2465e8a79a1da1697c1943d406a601d` | 10 / 10 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 2 | `codex-candy-eval/patches/0002-evaluation-data.patch` | `9f382503ce4b618e4f22b14d632436d49d2fdb4506e98ec58ba28c240a4b8c0d` | 6 / 6 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 3 | `codex-candy-eval/patches/0003-vendor-assets.patch` | `8cfc140627023f636b12c574dc466681e3eae02e303d46062a259fdb5b136a0d` | 5 / 5 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 4 | `codex-candy-eval/patches/0004-admin-channel.patch` | `546ede50e97e497495df98b8aa3850d1889c6355c79f3c3d12c02d2181f3a7a6` | 4 / 2 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 5 | `codex-candy-eval/patches/0005-inspection.patch` | `0a9aa6e6302041496d816711a38d3c23868fe884bd1f1639e575b500b31674c1` | 7 / 7 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 6 | `codex-candy-eval/patches/0006-evaluation-ui.patch` | `4c20ace7c8221811068ee63b3a7e9c175fa962c8e597c447253f4e9772001f34` | 16 / 16 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 7 | `codex-candy-eval/patches/0007-sub2api-integration.patch` | `c865b7823b3193250c0fafb8cbf601e97f62d3eb19051e10562f830e289b822d` | 10 / 0 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 8 | `gemini-decisions/patches/gemini-decisions.patch` | `ac72233ed50791554367f3b761bda0879433f9a10664c744f2f133a6ab48b8cd` | 11 / 3 | `rc=0`, `fuzz=0` | **Update semantically** (§4.1) |
| 9 | `gemini-signature-rectifier/patches/gemini-signature-rectifier.patch` | `a0e2172697e837a0646ca4b92d321aeba515b462be876e336c800fb569fe47c4` | 10 / 0 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 10 | `sub2api-mistral-provider/patches/0001-platform-catalog.patch` | `52a109528e8ae589bc1a8b1bbaa034d023d4660d257085f3969f980d5d040ef3` | 20 / 1 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 11 | `sub2api-mistral-provider/patches/0002-runtime-install.patch` | `94f76ff89be428c023be36be69fb464934f244b56f0daa28ab99fe14118a0904` | 5 / 4 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 12 | `sub2api-mistral-provider/patches/0003-runtime-session.patch` | `763cef1761846c185a2df2d8f0e25cee631eb1f4cffcd33a1e226b3052a6f299` | 3 / 3 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 13 | `sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` | `e684d1a5a53274dc79420236a65a0e8c7b985e9c169b636a75f491dbf6a78f7b` | 13 / 2 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 14 | `sub2api-mistral-provider/patches/0005-quota-account-policy.patch` | `2f744d53afbf1111628ef4459d9e1416032255eb83ecd906b134935e66233a7d` | 21 / 3 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 15 | `sub2api-mistral-provider/patches/0006-admin-ui.patch` | `f4aafae6fc17a8bf031a6a64d16dd6c9c913cc407ae5b3c7060186a25306c7cd` | 36 / 5 | `rc=0`, `fuzz=0` | Keep byte-identical |
| 16 | `sub2api-quota-extension/patches/quota-extension.patch` | `64a7d9753cbcab21162a129df61cd2811d4668d6a48653c24c17171ffa4d63a1` | 35 / 5 | `rc=0`, `fuzz=0` | Keep byte-identical |

- **Mechanical probe**: 16/16 patches (458 hunks) pass `git apply --check --binary` and `git apply --binary` standalone and combined on `v0.2.34` (`156` changed paths, `0` conflicts, `0` fuzz; 10 overlapping files in Mistral/Quota have zero line-range overlap). Pre-existing advisory trailing whitespace in `codex-candy-eval/patches/0003-vendor-assets.patch:238,290,354` stays untouched.
- **Compile & baseline suite probe on combined patched `v0.2.34`**: `go build ./...` (`-mod=readonly`), `go vet ./...`, `go build -tags=embed ./cmd/server` (`Sub2API 0.2.34`), `pnpm build` (`check:i18n` + `vue-tsc -b` + `vite build`), 17/17 flat Go test groups, and 4/4 flat Vitest runs (`70/70` tests) all exit `0`. Zero references to upstream-removed symbols (`handleOpenAIWSDialTransientFailure`, `persistOpenAIWSRateLimitSignal`, `newOpenAIWSRateLimitFailoverError`, `errOpenAIWSPreferredConnUnavailable`, `errOpenAIWSConnQueueFull`, `selectionModelRateLimitedPattern`, `resToChatHandleRefusalDelta`, `geminiPartImageKind`, `OpenAIGatewayService.selectBestAccount`, `modelAvailabilityDiagnosisCache.{get,set,getOrLoad}`) exist in any patch or flat test.
- **Flat test suite count**: `37` plugin suites (`16` `codex-candy-eval`, `5` `gemini-decisions`, `4` `gemini-signature-rectifier`, `5` `sub2api-mistral-provider`, `0` `sub2api-plugin-template`, `7` `sub2api-quota-extension`) plus `2` root common suites (`test_build.py`, `test_installer_test.go`).

---

## 4. Semantic Analysis and Verified Fix Contract

### 4.1 Gemini Decisions Channel-Restriction Classification Defect (MUST FIX)

- **Upstream `v0.2.34` change (commit `b9ed48917`)**:
  - `backend/internal/service/gateway_service.go:490-504`: defines sentinel `ErrChannelModelRestricted = errors.New("channel pricing restriction")`, wrapped alongside `ErrNoAvailableAccounts` via `channelModelRestrictedError.Unwrap() []error`. `gateway_scheduling.go` returns `newChannelModelRestrictedError(requestedModel)` at all three restriction sites (`:753`, `:2354`, `:2636`).
  - `backend/internal/handler/no_account_error.go`:
    - `:132-162` (`classifySelectionFailureError`): line `:150` returns `fallback` unchanged when `fallback.ModelNotFound || errors.Is(err, service.ErrChannelModelRestricted)` so channel restriction never upgrades to 429 or alters a 404.
    - `:255-268` (`classifyNoAccountErrorFromGin`): 6-arg legacy wrapper; re-diagnoses pool availability from DB and never inspects `ErrChannelModelRestricted`, returning `503 api_error`.
    - `:283-299` (`classifyChannelModelRestrictedError`): maps `errors.Is(selectionErr, service.ErrChannelModelRestricted)` to `Status: 404`, `ErrType: "model_not_found"`, `ModelNotFound: true`, and calls `service.MarkOpsClientBusinessLimited(c, service.OpsClientBusinessLimitedReasonLocalModelConfiguration)`.
    - `:301-318` (`classifyNoAccountSelectionErrorFromGin`): checks `classifyChannelModelRestrictedError` first (using `displayModel`, falling back to `routingModel`), then delegates to `classifyNoAccountErrorFromGin`.
  - All 17 native gateway/handler call sites migrated to `classifyNoAccountSelectionErrorFromGin` (or the OpenAI-compatible variant), including `backend/internal/handler/gateway_systemone.go:153-154` (which is the entire `v0.2.33..v0.2.34` diff of `gateway_systemone.go`) and `backend/internal/handler/gemini_v1beta_handler.go:628`.
- **Silent defect in `plugins/gemini-decisions/patches/gemini-decisions.patch`**:
  - Across all 16 patches, only two classifier lines exist: `gemini-decisions.patch:261-262` (applied at `backend/internal/handler/gemini_decisions_handler.go:230-231`):
    - `:230`: `cls := classifyNoAccountErrorFromGin(c, h.gatewayService, apiKey, effectiveModel, requestedBillingModel, service.PlatformGemini)`
    - `:231`: `cls = classifySelectionFailureError(err, cls)`
    - `:232-235`: `if !cls.ModelNotFound { markOpsRoutingCapacityLimitedIfNoAvailable(c, err) }` followed by `h.decisionsError(c, req, cls.Status, cls.ErrType, cls.ErrType, cls.Message)`.
  - Without switching `:230` to `classifyNoAccountSelectionErrorFromGin(..., err)`, channel-restricted models on both `POST /v1beta/decisions` (`req.systemOne == false`, `googleErrorWithType` at patch `:429` / post-apply `:398`, which writes `{"error":{"code":404,"message":...,"status":"NOT_FOUND"}}` on the wire per `gemini_v1beta_handler.go:995-1006` and `googleapi/status.go:15-16` while recording `"model_not_found"` on Gin ops context via `service.SetOpsLocalErrorType`) and Gemini-group `POST /v1/systemone` (`req.systemOne == true`, `h.errorResponse` at patch `:426` / post-apply `:395`, which writes System One `error.type = "model_not_found"`) return `503` and record routing-capacity-limited ops attribution instead of `404` and `OpsClientBusinessLimitedReasonLocalModelConfiguration`.
  - `customizeCompositeNoAccountResponse` is not needed (0 hits in patch; pre-existing native-only helper unchanged in `v0.2.34`).
- **Empirical test reproduction (`plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go`)**:
  - Baseline SHA-256: `c2e6b1c268a92506e782bf3736e062d1982e3b43b8e268faf7daac7edb344fa6`.
  - `TestGeminiDecisionsSystemOneBridgeChannelRestrictionsFollowTheBilledModel` (`:1049-1129`) currently branches on `if tc.claim != nil` (`:1111`): `tc.claim != nil` tests the Composite resolver 404 (`:1112-1113`), while `tc.claim == nil` tests scheduler channel restriction (`requested rejects an unpriced requested alias`, `:1085-1086`) and pins `503 api_error` (`:1115-1116`).
  - Empirical scratch run on `v0.2.34` with only `gemini_decisions_handler.go:230` switched to `classifyNoAccountSelectionErrorFromGin(..., err)` failed strictly on those two subtests (`load_batch=false` and `load_batch=true`): `expected: 503 actual: 404`.
  - No existing test pairs `serveDecisionsHandlerHTTP` (`:74-86`, `POST /v1beta/decisions` Google envelope) with `decisionsRestrictedChannel` (`:1005`).
- **Standalone-first regeneration parity for `gemini-decisions.patch`**:
  - Must preserve exactly `11` `diff --git` sections and `3` `new file mode` files (`backend/internal/handler/gemini_decisions_handler.go`, `backend/internal/pkg/geminidecisions/decisions.go`, `backend/internal/service/gemini_decisions_service.go`) with `-U3` LF output and `gofmt -w`.

### 4.2 Verified Non-Defects in Remaining Plugins

- **Quota Extension vs `hasPersistentUnrestrictedModelCapableAccount`**: `gateway_scheduling.go:2661-2738` (and `openai_gateway_scheduling.go:1295`) queries `ListModelAvailabilityCandidates` (`account_repo.go:2345-2360`) with `ignoreTransientState: true` (`account_repo.go:3552-3560`), skipping `temp_unschedulable_until`, expiry, overload, and rate-limit predicates, and never calls `IsQuotaExceeded`. `quota-extension.patch` writes pauses only to `temp_unschedulable_until` / `temp_unschedulable_reason` (`apikey_quota_*`, `:566-573`) and `accounts.extra` (0 writes to `Schedulable`, `RateLimitResetAt`, or `OverloadUntil`). Quota-paused accounts remain persistent candidates (returning 503 + Retry-After, never false 404), matching upstream intent.
- **Mistral Provider (`0001..0006`)**: `respondAvailableModels` (`admin/account_handler.go:2838-3101`) confines upstream's rewrite to `IsOpenAI()` (`:2840-2904`), leaving Mistral empty-mapping defaults (`:3006-3014`) and non-empty mapping keys (`:3070-3100`) unchanged; `GetAPIProtocol` (`account.go:1726-1730`) still blocks Anthropic for Mistral; Mistral forces HTTP bridge / HTTPSSE (`0004` `:116` and `:3453`), bypassing upstream WS dial-failover changes; `IsMultiProtocolAPIKeyProvider` (`domain_constants.go:140`) is profile-driven.
- **Gemini Signature Rectifier**: `gemini_v1beta_handler.go` changed only line `:628` (`GeminiV1BetaModels`); both rectifier service files (`gemini_messages_compat_service.go`, `gemini_native_signature_cleaner.go`) are unchanged upstream and have 0 references to `GeminiV1BetaModels` or `classify*`.

---

## 5. Host Toolchain and Operational Notes

- Host: `Darwin arm64` (`27.0.0`), bare Go `1.27.4` auto-switching via `GOTOOLCHAIN=auto` to cached `go1.27.5` (matches `backend/go.mod:3` and CI `go-version: "1.27.5"`; never set `GOTOOLCHAIN=local`), `pnpm 12.16.1` (exact match), `corepack 0.36.0` (exact match), `zstd 1.6.0` (`>= 1.5.0`), Node `v24.21.0` (CI `26.13.0`), Python `3.14.8` (CI `3.15.2`).
- Disk headroom: root/tmp volume has ~13 GB free; a cold `GOCACHE` reaches ~11 GB. Reuse existing Go caches and avoid creating duplicate `/tmp` Go caches during Stage 2 builds and verification.
