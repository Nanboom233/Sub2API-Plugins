# Sub2API v0.2.33 Upgrade Primary-Source Evidence

- Date: 2026-12-28
- Task: `.trellis/tasks/12-28-sub2api-v0-2-33-upgrade`
- Upstream repository: `https://github.com/Wei-Shaw/sub2api.git` (anonymous git clone and public release API)

## 1. Repository Baseline and Shared Build Kit

All seven repositories sit on local branch `main` with clean tracked trees. At Stage 3 commit time, updating the six submodules (`5` plugins + `1` template) updates 6 gitlink entries (`mode 160000`) in the parent repository alongside the 17 edited content files.

| Repository | HEAD Commit | Submodule Status |
| --- | --- | --- |
| `.` (parent) | `6410b99046909b025686ef46c5b02da4a1df2d61` | Clean tracked tree; untracked `.vscode/settings.json` and active `.trellis/tasks/` directories stay untouched |
| `plugins/codex-candy-eval` | `a28c696054bf5fc09c7da859cf26e814c2e4a7a0` | Clean |
| `plugins/gemini-decisions` | `4dc7d1d029f0b1aad3dedd4dc2de0a3945efbc0d` | Clean |
| `plugins/gemini-signature-rectifier` | `49d4b0f0e355bab10a7253512be2459d889624fd` | Clean |
| `plugins/sub2api-mistral-provider` | `180dae6b0eca72fdebc91372c0b5ca8901b85688` | Clean |
| `plugins/sub2api-plugin-template` | `87255fa9d2db652c34d06fe6511831b3c37a34d9` | Clean |
| `plugins/sub2api-quota-extension` | `4406256484b94630e1a3e1e63c7bb11b1661986c` | Clean |

All 13 shared build-kit files match 7x across the parent repository and six submodules:

| Path | Copies | Baseline SHA-256 | v0.2.33 Action |
| --- | --- | --- | --- |
| `.github/workflows/build.yml` | 7 | `7cc74f40366e7d6396ad66b30c07df565b96d6bcacc2661016169ec08f6bad79` | Update line 11 `default: v0.2.32` to `default: v0.2.33` identically (7x) |
| `scripts/build.py` | 7 | `86f98fad0fe91ac0a103f01bef48cc4bf134846e6608b6750d9f3928c98e4790` | Keep byte-identical |
| `tests/support.py` | 7 | `6ba78dd806e20fc01d5be375d035867a051a34ab17ea0bb75dbdbb927495704c` | Keep byte-identical |
| `tests/test_build.py` | 7 | `99342b52a5a0083300190552270788fdc4ed68073077733d05d42beacd02587e` | Keep byte-identical |
| `tests/test_installer_test.go` | 7 | `07449285e87c7575907df59f4e5c606d287fae346ab82d05eb6c288f7c5c9bb4` | Keep byte-identical |
| `scripts/installer/apple.go` | 7 | `136504568baee4067260a4fa83d4f6a077c5414077f2480e864c460e2aef9d86` | Keep byte-identical |
| `scripts/installer/executable.go` | 7 | `ae77436ceea9ab3c2a191795f0ad3811ba6c8682cf0d719c6203808df92a42c5` | Keep byte-identical |
| `scripts/installer/main.go` | 7 | `2b5bdf11509ce47e16242727b969f1a6ec39c86a35f0e8826162926e23510867` | Keep byte-identical |
| `scripts/installer/messages.go` | 7 | `32ed10be109c44518483ac8f6158e43279afad49de77888b856e2fc19613afbf` | Keep byte-identical |
| `scripts/installer/native.go` | 7 | `5bdfb556126c724e13a1c13db1985b6b41fc94283286eb2181b67b958049262c` | Keep byte-identical |
| `scripts/installer/platform_unix.go` | 7 | `c52d2605c6aa7adeccc56f9ab271c391fbbb42c3b167ed7dcb73031d28d1cdfd` | Keep byte-identical |
| `scripts/installer/platform_windows.go` | 7 | `18a267d4af388dd5bc0b7cebb602e71cab6635a7b1e2b94d6d70f2cb2a5dd6aa` | Keep byte-identical |
| `scripts/installer/ui.go` | 7 | `5d32b0003c48c7ae1632e33104938ac8400b41478afd222171eeb6ee59dcab5c` | Keep byte-identical |

### Release Pin Census (7 Repositories)

A hidden-file search across all seven repositories (excluding `.git`, `dist`, `.trellis/tasks`, and `.trellis/workspace`) found zero `v0.2.30` or `v0.2.31` pins and 19 `v0.2.32` pins across nine files:

- `.github/workflows/build.yml:11`
- `plugins/codex-candy-eval/.github/workflows/build.yml:11`
- `plugins/gemini-decisions/.github/workflows/build.yml:11`
- `plugins/gemini-signature-rectifier/.github/workflows/build.yml:11`
- `plugins/sub2api-mistral-provider/.github/workflows/build.yml:11`
- `plugins/sub2api-plugin-template/.github/workflows/build.yml:11`
- `plugins/sub2api-quota-extension/.github/workflows/build.yml:11`
- `README.md:24,26,30,31,32,33,34,41,42,48,126` (11 lines)
- `plugins/sub2api-plugin-template/README.md:17` (1 line)

## 2. Upstream v0.2.32 to v0.2.33 Release Facts

- `v0.2.32` annotated tag `69ce9fee02985b1ca604213b8584bbbc689b5654` -> commit `998890b2d8841464191cea06a297b27d39adb2f6` (`VERSION`: `0.2.32`).
- `v0.2.33` annotated tag `774c9613ea5a92a53ea234bb4ea5c56f19a1175d` -> commit `efc24fdc0bc22376cb0c5652960c4637269155b9` (`VERSION`: `0.2.33`, published `2026-12-27T09:41:25Z`, returned by unauthenticated `releases/latest`).
- Range `v0.2.32..v0.2.33`: 191 commits (100 non-merge, 91 merge), 328 changed files (269 modified, 59 added, 0 deleted, 0 renamed), `+23,978 / -1,620`.
- `backend/go.mod` (`go 1.27.5`, `klauspost/compress v1.20.2`), `backend/go.sum`, `Dockerfile`, `Makefile`, `backend/internal/service/wire.go`, `backend/cmd/server/wire_gen.go`, `backend/ent/schema/*` (tree `0f3da28592a7e465ce7529fb515567f6be3218cb`), and `LICENSE` (blob `153d416dc8d2d60076698ec3cbfce34d91436a03`) are unchanged.
- `frontend/package.json:24,71-73` and `frontend/pnpm-lock.yaml` update `axios` (`1.20.0` -> `1.23.0`) and add `es-toolkit@<1.53.1` -> `^1.53.1` override (`1.54.0`). `scripts/build.py:306-313` copies `pnpm.overrides` into the temporary workspace automatically.
- `backend/migrations/254_allow_8k_image_usage.sql:1-15` is the sole new SQL migration (`usage_logs` image-size check). It does not collide with Mistral `900_mistral_channel_monitor_provider.sql` (`channel_monitor_*` provider constraints).
- `backend/cmd/server/main.go:69-74` formats `-version` output as `Sub2API %s (commit: %s, built: %s)` (parsed by `scripts/installer/main.go:35-37,444-472`). On a fresh data directory without an existing installation, `backend/internal/setup/setup.go:45-50,163-182` and `backend/cmd/server/main.go:111-143` enter setup mode, where `backend/internal/setup/handler.go:26-41,54-65` serves `GET /setup/status` (HTTP `200` without redirects, JSON `data.needs_setup=true`) and does not register normal-mode health routes.
- Host toolchain probe (`darwin 27.0.0 arm64`): `go1.27.4` with `GOTOOLCHAIN=go1.27.5` auto-switch verified, `node v24.21.0` (CI `26.13.0`), `pnpm 12.16.1` via `corepack 0.36.0` (matches CI), `python3 3.14.8` (CI `3.15.2`), `zstd v1.6.0`.

## 3. Patch Apply Matrix and Non-Commit Regeneration Protocol

`scripts/build.py:64-90` discovers active patches sorted by `.gitmodules` plugin path and patch filename (`16` patches total; `sub2api-plugin-template` has `.gitkeep` only; `37` plugin suites = `16 + 5 + 4 + 5 + 7`, `17` plugin/package Go groups):

| # | Patch Path | File Sections | New Files | Clean v0.2.33 Check | Rejected Hunks | Action |
| --- | --- | --- | --- | --- | --- | --- |
| 01..07 | `plugins/codex-candy-eval/patches/0001..0007*.patch` | 58 | 46 | `rc=0`, fuzz `0` | 0 | Keep byte-identical |
| 08 | `plugins/gemini-decisions/patches/gemini-decisions.patch` | 11 | 3 | `rc=0`, fuzz `0` | 0 | Keep byte-identical |
| 09 | `plugins/gemini-signature-rectifier/patches/gemini-signature-rectifier.patch` | 10 | 0 | `rc=1` | 2 | Adapt & regenerate in dedicated clean `v0.2.33` worktree |
| 10 | `plugins/sub2api-mistral-provider/patches/0001-platform-catalog.patch` | 20 | 1 | `rc=1` | 1 | Adapt & regenerate in dedicated clean `v0.2.33` worktree |
| 11 | `plugins/sub2api-mistral-provider/patches/0002-runtime-install.patch` | 5 | 4 | `rc=0`, fuzz `0` | 0 | Keep byte-identical |
| 12 | `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch` | 3 | 3 | `rc=0`, fuzz `0` | 0 | Keep byte-identical |
| 13 | `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` | 13 | 2 | `rc=1` | 1 | Adapt & regenerate in dedicated clean `v0.2.33` worktree with `0001..0003` staged |
| 14 | `plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch` | 21 | 3 | `rc=0`, fuzz `0` | 0 | Keep byte-identical |
| 15 | `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` | 36 | 5 | `rc=1` | 1 | Adapt & regenerate in dedicated clean `v0.2.33` worktree with `0001..0005` staged |
| 16 | `plugins/sub2api-quota-extension/patches/quota-extension.patch` | 35 | 5 | `rc=1` | 7 | Adapt & regenerate in dedicated clean `v0.2.33` worktree |

### 3.1 New-File Preservation During Non-Commit Patch Regeneration

Plain `git diff` ignores untracked `new file mode` targets (`13` total across the 5 regenerated patches: `G` has `0` new files because all 10 paths at `G:1,75,97,220,455,475,497,509,522,535` exist in upstream `v0.2.33`; `M1` has `1` at `:270`; `M4` has `2` at `:29,1408`; `M6` has `5` at `:82,545,674,702,804`; `Q` has `5` at `:82,989,1456,2973,3086`). Because `.trellis/spec/guides/agent-coordination.md:13-15` forbids temporary git commits by subagents, regenerate each of the 5 target patches in its own **separate fresh clean `/tmp` `v0.2.33` worktree**:
1. For patches with intra-plugin predecessors (`M4` needs `0001..0003`; `M6` needs `0001..0005`), apply each preceding patch of that same plugin once into the fresh worktree's index via `git apply --index --binary` (zero `git commit`, never replaying a patch over a worktree that already contains its own edits).
2. Apply and adapt the target patch in that worktree, delete any diagnostic `.rej` or `.orig` files, mark every `new file mode` path owned by that target patch with `git add -N -- <new_paths>` (skipping `git add -N` for `G`, which has `0` new files), run `gofmt -w` on touched Go files, and emit `git diff --binary -U3` (LF endings).
3. Verify mechanically that the regenerated patch's `diff --git` and `new file mode` counts match the baseline patch exactly (`10/0` for `G`, `20/1` for `M1`, `13/2` for `M4`, `36/5` for `M6`, `35/5` for `Q`), then sequentially run `git apply --check --binary` **and** `git apply --binary` across every standalone plugin stack on fresh `v0.2.33` worktrees and across all 16 patches in `scripts/build.py` order on a fresh `v0.2.33` worktree.

## 4. Hunk-by-Hunk Primary-Source Contracts

### 4.1 Gemini Signature Rectifier (`09` / `G`, 2 rejected hunks)

- **Primary source (`7821cc625`, PR #9716; existing `G`)**:
  - `backend/internal/handler/gemini_v1beta_handler.go:768-800` owns the original request body, derives per-account `attemptBody`, and routes non-key Antigravity traffic elsewhere.
  - `backend/internal/service/gemini_messages_compat_service.go:73-85,99-122` holds `s.rateLimitService` (not `settingService`); `G:108-114,463-470` reads the default-off rectifier flag through `s.rateLimitService.settingService` (`ratelimit_service.go:22-31,126-127`, `wire.go:516-537`) with nil guards and returns `ctx.Err()` immediately if the context canceled during the settings read.
  - `gemini_messages_compat_service.go:1126-1146` (`ForwardNative`, where `countTokens` is an `action` value that skips image admission) resolves `mappedModel` (`:1133-1136`), runs image admission for non-`countTokens` actions (`:1138-1143`), and guards `ensureGeminiFunctionCallThoughtSignatures(body)` with `if !isClaudeModelName(mappedModel)`.
  - `G:240,251,272,314,322` defines `isGeminiNativeSignatureRelatedError(respBody)`, `isGeminiNativeVertexTarget(account, action)` (used at preflight only, before `baseURL` is built at `:1175,1213,1243`), `replayGeminiNativeThoughtSignature`, `hasPartKey`, and `sanitizeGeminiNativeThoughtSignatures(body, allowBare, force) ([]byte, bool)`.
  - `G:129-155,179-215` runs after cached-content and error-policy checks (`:1332-1349`): on HTTP `400` with `!signatureRecoveryUsed && isGeminiNativeSignatureRelatedError(respBody)`, `G:204` runs `sanitizeGeminiNativeThoughtSignatures(attemptBody, false, true)` (`allowBare = false`, `force = true`; `G:376-379` ignores bare-signature allowance in force mode) and resends **only when cleanup changed the body**, outside the transient retry budget; a successful resend records the initial `signature_error` without a `signature_retry` failure event (`test_gemini_native_signature_rectifier_test.go:201-226,354-409,446-475,506-547`).
- **Adaptation contract**:
  - After `mappedModel` resolution and non-`countTokens` image admission in `ForwardNative`, preserve `G`'s existing `s.rateLimitService` settings lookup and `ctx.Err()` return, compute `rectifyTarget := rectifierEnabled && !isClaudeModelName(mappedModel)`, call `body, _ = sanitizeGeminiNativeThoughtSignatures(body, isGeminiNativeVertexTarget(account, action), false)` when `rectifyTarget` is true, and call `body = ensureGeminiFunctionCallThoughtSignatures(body)` when `!rectifierEnabled && !isClaudeModelName(mappedModel)`.
  - In the HTTP `400` recovery guard (`G:200-215`), replace `rectifierEnabled` with `rectifyTarget` while keeping `G:204`'s `sanitizeGeminiNativeThoughtSignatures(attemptBody, false, true)`, the `changed` body gate, and single-resend event semantics unchanged.
  - In `gemini_native_signature_cleaner.go:3-41`, deduplicate `"strings"` and place `G`'s five helpers after upstream's `GeminiNativeAllowsDummyThoughtSignature` and `resolveGeminiNativeTargetModel`.
  - Extend `tests/test_gemini_native_signature_rectifier_test.go` (reusing HTTP/ops fixtures at `:61-120,299-332` and bare-Tink signatures) to prove that an enabled rectifier on a Gemini alias mapped to Claude leaves preflight bare signatures untouched and performs zero resend on a 400 signature rejection.

### 4.2 Mistral Provider (`10` / `M1`, `13` / `M4`, `15` / `M6`; `M2`, `M3`, `M5` untouched)

- **`0001-platform-catalog.patch` (`backend/internal/handler/gateway_handler.go`)**:
  - `Models` (`:1440-1533`) processes Composite groups (`:1440-1477`), direct allowlists, and mapped account models (`:1497-1506`) before reaching the unmapped direct static catalog fallback (`:1527-1531`), where upstream `26a1caa8a` unified `PlatformOpenCodeGo` and `PlatformOllamaCloud`. Delete `M1:100-103`'s separate 4-line writer and add `|| platform == service.PlatformMistral` to `:1527`.
  - Composite model listing has two distinct paths, both preserved: per-platform Composite discovery (`GetCompositePlatformModels` at `:1637-1649` with `M1:107-124`, plus explicit route IDs at `:1662-1672`) requires a schedulable Mistral account via `gateway_service.go:1698-1729`; when the entire Composite list is empty (`:1468-1475,1842-1860`), the aggregate fallback iterates registered platforms (`domain/platforms.go:109-126`, `M1:25-36`) including Mistral without the per-platform schedulability check.
  - `tests/test_mistral_handler_test.go:69-96` already verifies direct allowlist and channel filtering; add coverage specifically for filtered Composite Mistral discovery without duplicating `:69-96`.
- **`0004-gateway-forwarding.patch` (`backend/internal/service/openai_gateway_messages.go:28-52`)**:
  - Keep named returns `(forwardResult *OpenAIForwardResult, forwardErr error)` and place `M4:2714-2727` (`beginMistralForward` + `defer finishMistral()`) before upstream's `diagnosticRequestedReasoningEffortFromContext(ctx)` block (`:36-52`). `finishMistral()` (`M4:133-146,314-332,1311-1369`) restores request state and finalizes measured ACP usage (superseding failover error after billable output), while handlers (`gateway_handler.go:1130-1157`, `openai_gateway_handler.go:1861-1876`) own account release.
- **`0006-admin-ui.patch` (`frontend/src/components/account/CreateAccountModal.vue:5440-5453`)**:
  - Place computed `mistralApiKeyMode` and writable `mistralACPBlockReason` (`ref('')`, assigned by the child ACP status event and read on submit at `M6:154-157,290-302,324-347`) immediately after upstream `af4ae0c23`'s four `resolved*` numeric computed refs (`:5447-5450`).

### 4.3 Quota Extension (`16` / `Q`, 7 rejected hunks in 5 files)

- **Backend and modals**:
  - `backend/internal/service/account_usage_service.go:10-21`: retain upstream `"math"` alongside `"net/url"` and `"github.com/Wei-Shaw/sub2api/internal/config"`. Retained backend types `UsageInfo` (`account_usage_service.go:231`) and `AccountUsageService` (`:387`), frontend type `AccountUsageInfo` (`frontend/src/types/index.ts:1284,1530`), script error display (`Q:1913-1947`), silent default failures with forced cache bypass (`Q:1664-1676,1703-1749`), and locked JSONB merges (`Q:375-455,518-533,579-587`) stay intact.
  - `CreateAccountModal.vue:3385-3403` and `EditAccountModal.vue:1924-1942,3647-3658`: rebase `<QuotaScriptEditor>` template and import context onto upstream `af4ae0c23`'s responsive grid (`grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4`) and `@/utils/numberInput` import.
- **Cell and batch coordination (`AccountUsageCell.vue` & `AccountsView.vue`)**:
  - `AccountUsageCell.vue:816-825,1583-1599,1868-1895` (`Q:2584-2609,2751-2778`): calls `requestBatchedUsage` with `(account: Account, options?: { force?: boolean })`. On mobile (`!isDesktopViewport.value`), `AccountsView.vue:337` passes `null`, so `AccountUsageCell.vue` runs its own immediate eligible single-account `getUsage` load bypassing local cache on saved `apikey` changes (`test_usage_batch.test.ts:237-259`). On `watch` refresh-key changes, keep saved `apikey` edits forced (`{ force: true }`) and keep upstream `5e67bc6e4`'s automatic OAuth refresh unforced (`requestParentBatchUsage()`), while manual refresh clicks stay forced.
  - `AccountsView.vue:555,791-800,821-960,2699-2706`: uses existing `USAGE_BATCH_CACHE_TTL`, `usageBatchByAccountId`, `usageBatchErrorByAccountId`, `usageBatchLoadingByAccountId`, `usageBatchCache`, `usageBatchRequestToken` (monotonic counter), `usageBatchRequestTokenByAccountId.value` (string-keyed record, not a Map), `setUsageBatchState(accountId, usage, error)`, `setUsageBatchLoading(accountId, loading)`, `pendingUsageBatchIds`, `pendingForcedUsageBatchIds`, and `usageBatchFlushTimer`.
    1. Keep `handleAccountUsageLoaded(account: Account, usage: AccountUsageInfo)` (`:555,840-843`, `Q:3455-3461,3494-3503`) updating `usageBatchCache` with `buildAccountUsageRefreshKey(account)` and calling `setUsageBatchState(account.id, usage, null)`.
    2. Track view mount lifetime (`isAccountsViewMounted`, cleared in `onUnmounted` at `:2699-2706` alongside timer cancellation and pending-set clearing) and guard `flushUsageBatchGroup`'s `.then` and `.catch` callbacks (`:845-901`, `Q:3506-3523`) so unmounted replies exit before mutating `usageBatchCache`, `usageBatchByAccountId`, `usageBatchErrorByAccountId`, or `usageBatchLoadingByAccountId`, alongside the existing `usageBatchRequestTokenByAccountId.value[key]`, row existence (`accounts.value`), and `refreshKey` checks (`.trellis/spec/plugins/vue-admin-ui.md:33`).
    3. Keep `queueBatchedUsage(account: Account, options?: { force?: boolean })` signature intact and derive `const force = options?.force === true` once. Perform stale-key or lost-eligibility invalidation at most once per call (advancing `usageBatchRequestToken` and writing `usageBatchRequestTokenByAccountId.value[String(account.id)]` once, deleting stale `usageBatchCache`, removing `account.id` from both pending sets, and resetting row state once via `setUsageBatchState(account.id, null, null)` and `setUsageBatchLoading(account.id, false)`). On desktop eligible rows: return cached state via `setUsageBatchState(account.id, cached.data, null)` and `setUsageBatchLoading(account.id, false)` when `cached` matches `refreshKey`, `!force`, and `now - cached.ts < USAGE_BATCH_CACHE_TTL`; when `cached` matches `refreshKey` and `force` is true, set `cached.ts = 0` while preserving rendered `usageBatchByAccountId.value[String(account.id)]`; advance `usageBatchRequestToken` once into `usageBatchRequestTokenByAccountId.value[String(account.id)]`, write `setUsageBatchState(account.id, cached ? cached.data : null, null)` and `setUsageBatchLoading(account.id, true)`, route `force` to `pendingUsageBatchIds.delete(id); pendingForcedUsageBatchIds.add(id)` (including after stale-key invalidation on a saved `apikey` edit) and `!force && !pendingForcedUsageBatchIds.has(id)` to `pendingUsageBatchIds.add(id)`, and arm `usageBatchFlushTimer` if null.
  - Extend `tests/test_usage_batch.test.ts` (keeping `try ... finally { wrapper.unmount() }`) for mixed forced API-key edit (`getBatchUsage([apiKeyId], true)`) and automatic OAuth refresh (`getBatchUsage([oauthId], false)`) in one tick plus non-demotion by a follow-up normal request.

## 5. UI Overlap and License Check

- Zero `.css`, `.scss`, Tailwind config, plugin `<template>`, plugin `<style>`, or plugin i18n keys changed or collided in `v0.2.32..v0.2.33`. Visible plugin UI is unchanged, so existing browser UI captures remain valid and `Add-on A` scopes to root and template `README.md` deliverables.
- Upstream `LICENSE` blob `153d416dc8d2d60076698ec3cbfce34d91436a03` and Go module dependencies are unchanged; no `licenses/` edits are needed.
