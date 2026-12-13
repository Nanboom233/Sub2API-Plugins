# Research: Sub2API-Plugins Repository Architecture, Upstream Patterns, and Conflict Surface

- **Query**: Inspect repository layout, plugin architecture, local availability of upstream Sub2API source, upstream integration patterns (via source or plugin patches), and patch conflict surface for a new `mistral-vibe-acp` plugin.
- **Scope**: Internal (repository files, `.trellis/spec/`, `scripts/`, `tests/`, `.github/workflows/`, `plugins/*/patches/`, `plugins/*/tests/`)
- **Date**: 2026-12-02

---

## Executive Summary

1. **Upstream Sub2API source is NOT present locally** in the workspace (`dist/work/` does not exist; `dist/` contains only `dist/build/`). All upstream Sub2API symbols, file paths, and patterns below are mapped directly from `.trellis/spec/` and the existing plugin patches/tests under `plugins/`.
2. **Plugin discovery requires a Git submodule under `plugins/`** registered in `.gitmodules` with an initialized `.git` and at least one top-level `patches/*.patch` file (`scripts/build.py:54-71`). Plain subdirectories without `.gitmodules` + `.git` are ignored in combined builds.
3. **Combined build applies patches lexically** across active plugins (`codex-candy-eval` → `gemini-decisions` → `gemini-signature-rectifier` → `sub2api-quota-extension`), builds the Vue 3 frontend before Go `-tags=embed` compilation, runs flat plugin tests via `tests/support.py`, vets three Go server/web packages, and builds cross-platform binaries + PTerm installers (`scripts/build.py:74-277`).
4. **No `vibe` or `acp` references exist anywhere in the repo.** `mistral` appears only as a model-icon key in `plugins/codex-candy-eval/patches/0006-evaluation-ui.patch:1568,1698-1700`.
5. **Two upstream files are already modified by multiple plugins**: `backend/internal/server/routes/admin.go` and `backend/internal/service/admin_account.go` (both touched by `codex-candy-eval` and `sub2api-quota-extension`).

---

## 1. Repository Layout & Plugin Architecture

### 1.1 Root Structure

| Path | Purpose | Evidence |
| --- | --- | --- |
| `.gitmodules` | Declares plugin submodule paths and GitHub URLs | `.gitmodules:1-15` |
| `scripts/build.py` | Combined build script (clone upstream, apply patches, build frontend, run tests, vet, build binaries & installers) | `scripts/build.py:1-330` |
| `scripts/installer/` | Self-contained Go installer (PTerm UI, Docker/Compose, native binary, Apple container support) | `scripts/installer/*.go` |
| `tests/support.py` | Shared flat test runner used by both root and standalone plugin builds | `tests/support.py:1-67` |
| `tests/test_build.py` | Common build unit tests (mocked composition, failure propagation, standalone vs combined) | `tests/test_build.py:1-348` |
| `tests/test_installer_test.go` | Common Go installer tests (`// sub2api-package: installer`) | `tests/test_installer_test.go:1-855` |
| `.github/workflows/build.yml` | Combined CI build & optional Release workflow on `ubuntu-latest` | `.github/workflows/build.yml:1-178` |
| `LICENSE`, `licenses/` | Root MIT license + `GPL-3.0.txt`, `Sub2API-LGPL-3.0.txt` | `LICENSE`, `licenses/` |
| `plugins/` | Plugin submodules (5 currently declared) | `.gitmodules:1-15` |
| `dist/build/<os>-<arch>/` | Published server and installer outputs (ignored by git) | `scripts/build.py:259-261` |

### 1.2 Declared Submodules in `.gitmodules`

| Submodule Path | Upstream Plugin Repo | Active Patches | Status in Combined Build |
| --- | --- | --- | --- |
| `plugins/codex-candy-eval` | `Nanboom233/codex-candy-eval` | `0001-evaluation-core.patch` .. `0007-sub2api-integration.patch` | Active (applied 1st) |
| `plugins/gemini-decisions` | `Nanboom233/sub2api-gemini-decisions` | `gemini-decisions.patch` | Active (applied 2nd) |
| `plugins/gemini-signature-rectifier` | `Nanboom233/sub2api-gemini-signature-rectifier` | `gemini-signature-rectifier.patch` | Active (applied 3rd) |
| `plugins/sub2api-plugin-template` | `Nanboom233/sub2api-plugin-template` | *(empty `patches/`)* | Skipped (`scripts/build.py:71`) |
| `plugins/sub2api-quota-extension` | `Nanboom233/sub2api-quota-extension` | `quota-extension.patch` | Active (applied 4th) |

### 1.3 Upstream Sub2API Target & Build Mechanics (`scripts/build.py`)

- **Upstream Repository**: `UPSTREAM = "https://github.com/Wei-Shaw/sub2api.git"` (`scripts/build.py:19`).
- **Tag Resolution**: `resolve_upstream_tag()` reads `UPSTREAM_TAG` env var, or falls back to `GET https://api.github.com/repos/Wei-Shaw/sub2api/releases/latest` (`scripts/build.py:25-40`). CI `workflow_dispatch` defaults `upstream_tag` to `v0.2.26` (`.github/workflows/build.yml:8-11`), which is the verified integration baseline (`.trellis/spec/backend/index.md:6`).
- **Tooling Versions**:
  - `PNPM = "pnpm@12.16.1"` (`scripts/build.py:20`)
  - `PTERM = "github.com/pterm/pterm@v0.12.84"` (`scripts/build.py:22`)
  - CI toolchain: Python `3.15.2`, Go `1.27.4`, Node `26.13.0`, Corepack `0.36.0` (`.github/workflows/build.yml:67-82`).
  - Target matrix (`scripts/build.py:21`): `linux-amd64`, `linux-arm64`, `darwin-amd64`, `darwin-arm64`, `windows-amd64`.
- **Execution Pipeline** (`build()` -> `source()` + `resume()` in `scripts/build.py:184-277`):
  1. `source()`: Shallow-clones upstream tag (`git clone --depth 1 --branch <tag>` + `git checkout --detach refs/tags/<tag>`, pinned baseline `v0.2.27` = `4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5`) into `<workspace>/source` and runs unmodified sequential `apply_patches()` (`git apply --binary`). Any failure aborts immediately (`scripts/build.py:74-81,184-190`).
  2. `prepare()` (`scripts/build.py:213-234`):
     - Reads `frontend/package.json`'s `pnpm` field and writes `frontend/pnpm-workspace.yaml` with `ignoreScripts=False, dangerouslyAllowAllBuilds=True, strictPeerDependencies=False` (`scripts/build.py:218-222`).
     - Runs `corepack prepare pnpm@12.16.1 --activate`, `corepack pnpm install --frozen-lockfile`, and `corepack pnpm build` in `<workspace>/source/frontend` **before** Go compilation (so `frontend/dist` is ready for `//go:embed`).
     - Runs each active plugin's test entries (`test_entries(plugin, tree, env, common=False)`).
     - Runs `go vet ./internal/server ./internal/server/routes ./internal/web` in `<workspace>/source/backend` (`scripts/build.py:228`).
     - Stages installer in `<workspace>/installer` copying `scripts/installer/`, extracting `go` / `toolchain` lines from `backend/go.mod`, running `go get pterm` + `go mod tidy`, copying `LICENSE` and `licenses/` from root and each active plugin (`collect_licenses()`), and copying `LICENSE`/`COPYING`/`NOTICE` files from installer Go dependencies (`scripts/build.py:88-125`).
     - Builds common-target servers (`linux-amd64` and `linux-<host_arch>`), embeds `.gz` payloads, and runs root common tests (`test_build.py`, `test_installer_test.go`).
  3. `server()` (`scripts/build.py:192-198`): Compiles `./cmd/server` with `CGO_ENABLED=0`, `GOFLAGS=-mod=readonly`, `-tags=embed`, `-trimpath`, `-ldflags=-s -w -X main.Version=<ver> -X main.BuildType=release`.
  4. `installer()` (`scripts/build.py:236-244`): Embeds `<os>-<arch>.gz` and `linux-<arch>.gz` into `payloads/`, compiles `.` with `CGO_ENABLED=0` and `-ldflags=-s -w -X main.buildVersion=<ver>`.
  5. `publish()` (`scripts/build.py:247-261`): Atomically stages and swaps `dist/build/<os>-<arch>/sub2api-plugins-[installer-]<tag>-<os>-<arch>[.exe]`.

### 1.4 How to Add a Brand-New Plugin

Based on `plugins/sub2api-plugin-template/`, `scripts/build.py`, `tests/support.py`, and `.trellis/spec/backend/directory-structure.md`:

1. **Repository & Submodule Registration**:
   - Create a standalone plugin repository (typically from `sub2api-plugin-template`) containing its own complete build kit: `scripts/build.py`, `scripts/installer/`, `tests/support.py`, `tests/test_build.py`, `tests/test_installer_test.go`, `.github/workflows/build.yml`, `LICENSE` (`LGPL-3.0-or-later`), `licenses/` (`GPL-3.0.txt`, `Sub2API-LGPL-3.0.txt`, `Sub2API-Plugins-MIT.txt`), `README.md`.
   - Register it in parent `Sub2API-Plugins` as a Git submodule at `plugins/<plugin-name>` in `.gitmodules` (`discover_plugins()` at `scripts/build.py:57-71` reads `.gitmodules`, checks `PurePosixPath(path).parts[0] == "plugins"`, verifies `(root / path / ".git").exists()`, and requires at least one `patches/*.patch`).
   - Keep `.trellis/` and agent scaffolding only in the parent repo, not inside plugin submodules (`.trellis/spec/backend/directory-structure.md:56`).
2. **Production Patches (`patches/*.patch`)**:
   - Standard Git diffs relative to the Sub2API repository root; use `git diff --binary` if binary files exist.
   - Applied lexically by filename (`sorted((plugin / "patches").glob("*.patch"))`); numeric prefixes are optional.
   - **Critical dual requirement**: Each plugin should build standalone (`python3 scripts/build.py` inside `plugins/<name>`) against pristine upstream Sub2API **and** compose cleanly in the combined build against earlier plugins' patches (`.trellis/spec/backend/minimal-linux-delivery.md:32-34,64-67`).
   - Keep tests and test-only fixtures out of production patches (`.trellis/spec/backend/directory-structure.md:84`).
3. **Flat Test Suite (`tests/`) & Assets (`assets/`)**:
   - `tests/support.py:15` discovers flat files matching `test_*.py`, `test_*.go`, `test_*.cjs`, `test_*.test.ts` (excluding `test_build.py` and `test_installer_test.go` during per-plugin phase in combined builds).
   - **Native Go unit tests** (`test_*_test.go`): Must include `// sub2api-package: <relative-go-pkg-dir>` (e.g. `backend/internal/service`) and matching `package <pkg>` (`tests/support.py:20-29,48-67`). `support.py` temporarily copies all `test_*_test.go` targeting the same package into `<tree>/<target>`, extracts `^func (Test\w+)\s*\(` names, runs `go test -tags=unit -failfast -run "^(...)$" .`, and unlinks them in `finally`.
   - **Native Vue / TS tests** (`test_*.test.ts`): `support.py:32-42` creates a temp directory under `<tree>/frontend/src/plugin-tests-*`, copies all `*.ts` files from `tests/`, and executes `corepack pnpm exec vitest run <suites>` using upstream's Vitest setup.
   - **Standalone Python / Go / Node scripts** (`test_*.py`, `test_*.go`, `test_*.cjs`): Executed directly in `owner` dir with `SUB2API_SOURCE`, `SUB2API_ASSETS`, `SUB2API_BUILD_VERSION`, `SUB2API_PNPM` env vars (`tests/support.py:12,44-47`).
   - Data fixtures live in `assets/` (`SUB2API_ASSETS`).
4. **Root / CI Integration**:
   - No central plugin registry or manual CI edit is needed in `Sub2API-Plugins`; `.github/workflows/build.yml` checks out `submodules: recursive` and runs `python3 scripts/build.py`, which auto-discovers initialized submodules in `.gitmodules`.
   - Update root `README.md` plugin table if documenting the new plugin.

---

## 2. Upstream Sub2API Availability & Patterns (Mapped from Patches & Specs)

> **Local Source Status**: No unpacked upstream Sub2API source tree exists anywhere in `<repo>` (checked `dist/`, root, and all subtrees).

### 2.1 Existing Mentions of `mistral`, `vibe`, or `acp`

- **`mistral`**: Found **only** in `plugins/codex-candy-eval/patches/0006-evaluation-ui.patch` lines `1568-1571` (SVG icon definition `mistral: { color: '#F7D046', paths: [...] }`) and lines `1698-1700` (`inspectionModelIconKey(model)` matching `mistral`, `mixtral`, `codestral`, `pixtral`, `voxtral`, `magistral`). Not present in backend Go code, platform constants, or gateway routes.
- **`vibe`**: **Not found** anywhere in the repository.
- **`acp`**: **Not found** anywhere in the repository.

### 2.2 Account Platforms, Types, Credentials, and Frontend Account Modals

#### Observed Go Constants (`backend/internal/service` & `backend/internal/model`)

- **Platforms** (observed across `plugins/*/patches/*.patch` and `plugins/*/tests/*.go`):
  - `PlatformOpenAI`
  - `PlatformAnthropic`
  - `PlatformGemini`
  - `PlatformAntigravity`
  - `PlatformComposite`
  - `PlatformTypeSafe`
  - `PlatformGrok`
  - `PlatformDeepseek`
  - *(Note: `model.PlatformGemini` also exists in `internal/model`, seen in `test_gemini_decisions_handler_test.go:564`)*
  - *(Note: Arbitrary string platforms like `"kimi"` appear in quota test fixtures, `test_quota_script_handler_test.go:47`)*
- **Account Types**:
  - `AccountTypeAPIKey` (`"apikey"` in JSON/SQL)
  - `AccountTypeOAuth` (`"oauth"`)
  - `AccountTypeServiceAccount` (`"service_account"` / Vertex)
  - `AccountTypeUpstream` (`"upstream"`)
- **API Protocols** (multi-protocol API-key platforms):
  - `APIProtocolAdaptive`
  - `APIProtocolAnthropic`
  - `APIProtocolChatCompletions`
  - `APIProtocolResponses`

#### Account Model, Credentials & Extra (`backend/internal/service/account.go`, `admin_account.go`, `account_repo.go`)

- Key `service.Account` fields observed: `ID`, `Name`, `Platform`, `Type`, `Status` (`StatusActive`, `StatusError`, `StatusDisabled`), `Schedulable`, `Concurrency`, `Priority`, `RateMultiplier`, `ProxyID`, `Proxy`, `AccountGroups`, `GroupIDs`, `Credentials` (`map[string]any`), `Extra` (`map[string]any`), `ExpiresAt`, `TempUnschedulableUntil`, `TempUnschedulableReason`, `ParentAccountID` (credential shadows).
- Observed credential keys in `Account.Credentials`:
  - `api_key`, `base_url`
  - `model_mapping` (`map[string]any` mapping public/requested model → upstream model; `"*"` wildcard supported)
  - `header_override_enabled`, `header_overrides` (`ApplyHeaderOverrides(ctx, header)`)
  - `api_protocol`, `api_base_urls`, `provider_mode`, `account_mode` (seen in `upstreamBillingProbeCredentialKeys`, `quota-extension.patch:1937-1946`)
  - OAuth / Vertex keys: `access_token`, `project_id`, `oauth_type`, `auth_mode`, `plan_type`
- Observed helper methods on `*service.Account`:
  - `IsOAuth()`, `IsActive()`, `IsSchedulable()`, `IsCredentialShadow()`, `IsOpenAICompatible()`, `IsQuotaExceeded()`
  - `GetCredential(key)`, `GetMappedModel(model)`, `GetModelMapping()`, `GetBaseURL()`, `GetOpenAIBaseURL()`, `GetGeminiBaseURL(default)`, `GetOpenAIAccessToken()`, `GetOpenAIProtocolAPIKey()`, `GetAnthropicProtocolBaseURL()`, `RoutesProtocolByInbound()`, `IsAdaptiveAPIProtocol()`, `GetAPIProtocol()`, `GetCNProtocolBaseURL(proto)`, `SupportsNativeCNResponses()`, `ApplyHeaderOverrides(ctx, header)`
- **Persistence & Scheduler Cache Invariants**:
  - `admin_account.go` (`CreateAccount`, `UpdateAccount`, `UpdateAccountExtra`, `BulkUpdateAccounts`): strips/preserves plugin-managed `Extra` keys so edits/batch updates do not clobber background state (`0007-sub2api-integration.patch:79-88`; `quota-extension.patch:1786-1930`).
  - `repository/account_repo.go`: `schedulerNeutralExtraKeys` ignores non-scheduling extra keys (`quota-extension.patch:188-200`), `lockAndMergeAccountProbeExtra` uses `SELECT ... FOR NO KEY UPDATE` (`quota-extension.patch:214-240`), and `enqueueSchedulerOutbox(ctx, client, service.SchedulerOutboxEventAccountChanged, ...)` syncs Redis scheduler snapshots (`0005-inspection.patch:1343`; `quota-extension.patch:516`).
  - `repository/scheduler_cache.go`: `filterSchedulerExtra` whitelists `Extra` keys replicated to Redis scheduler snapshots (`quota-extension.patch:732-739`).
- **Account Test / Model Discovery (`backend/internal/service/account_test_service.go`)**:
  - `AccountTestService` owns account testing and model discovery (`FetchUpstreamSupportedModels`, `validateUpstreamBaseURL` using `cfg.Security.URLAllowlist`, `doOpenAIAccountTestUpstream`, `doUpstreamModelsRequest`).
  - `0004-admin-channel.patch:193-812` shows how `AccountTestService` dispatches per `Platform` and `Type` (OpenAI, Anthropic/TypeSafe, Gemini/Antigravity, Grok, OpenAI-compatible).

#### Frontend Account & Platform Surfaces

- `frontend/src/types/index.ts`: `Account`, `AccountUsageInfo`, `UsageProgress` TypeScript interfaces.
- `frontend/src/components/account/credentialsBuilder.ts`: exports `isMultiProtocolApiKeyPlatform(platform)` (`quota-extension.patch:2705,2723`).
- `frontend/src/components/account/CreateAccountModal.vue` & `EditAccountModal.vue`: platform/type selectors, API key/base URL/OAuth fields, `extra` assembly, `PlatformIcon.vue` (`quota-extension.patch:2228-2366`).
- `frontend/src/views/admin/AccountsView.vue` & `frontend/src/components/account/AccountUsageCell.vue`: account table, batch usage polling (`usage/batch`), refresh key invalidation (`utils/accountUsageRefresh.ts`).
- `frontend/src/i18n/locales/{en,zh}/admin/accounts.ts` & `common.ts`: Must stay synchronized; `pnpm run check:i18n` runs in build/verification (`.trellis/spec/frontend/index.md:40`).

### 2.3 Gateway Routing, Forwarding, Billing, Moderation & Audit

From `plugins/gemini-decisions/patches/gemini-decisions.patch` and `plugins/gemini-decisions/tests/`:

- **Route Registration & Middleware (`backend/internal/server/routes/gateway.go`)**:
  - `RegisterGatewayRoutes(router, handlers, apiKeyAuthMiddleware, apiKeyService, ..., compositeResolver, cfg)`
  - Route groups include OpenAI/Anthropic-style `gateway` (`/v1`: `/messages`, `/systemone`, `/responses`, `/responses/*subpath`, `/chat/completions`, `/messages/count_tokens`, `/web_search`, `/x_search`, etc.) and `gemini` (`/v1beta`: `/models`, `/models/:model`, `/models/*modelAction`, `/cachedContents`, patched `/decisions`).
  - Middleware on gateway routes: API key auth (`APIKeyAuthWithSubscriptionGoogle` / `NewAPIKeyAuthMiddleware`), `GroupModelAllowlist()`, `RejectConflictingRequestFields()`, `compositeGeminiTargetPlatformMiddleware(resolver)` (uses `requestmodel.FromBodyForRoute` + `requestmodel.ResetRequestBody` when model is in JSON body), `requireGroupGoogle`, `getGroupPlatform(c)`, `effectiveAPIKeyPlatform(c, apiKey)`.
  - **Mandatory Route Audit Coverage Test**: `backend/internal/server/routes/prompt_audit_route_coverage_test.go` (`TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage`) asserts every `POST` route registered by `RegisterGatewayRoutes` is listed in its `audited` map (`gemini-decisions.patch:966-986`, `.trellis/spec/backend/gemini-decisions.md:290`).
- **Endpoint Metadata (`backend/internal/handler/endpoint.go`)**:
  - `NormalizeInboundEndpoint(path)` and `DeriveUpstreamEndpoint(inbound, rawRequestPath, platform)` map inbound paths and platform to canonical endpoint labels stored in `UsageLog.InboundEndpoint` and `UsageLog.UpstreamEndpoint`.
- **Gateway Handler Execution Pattern (`backend/internal/handler/gemini_decisions_handler.go`)**:
  1. Extract `apiKey` (`middleware.GetAPIKeyFromContext(c)`) and `subject` (`middleware.GetAuthSubjectFromContext(c)`).
  2. Read request body with `readLenientJSONRequestBodyWithPrealloc(c.Request, h.cfg)` + `handleRequestBodyReadError(c, reqLog, err)` (preserves HTTP 408 / 503 memory budget).
  3. Resolve Composite target (`ensureCompositeTargetPlatform`, `compositeTargetPlatformAllowed`, `service.ResolvedUpstreamModelFromContext`).
  4. Run security audit & moderation: `h.checkSecurityAudit(c, reqLog, apiKey, subject, protocol, model, body)` (`content_moderation_input.go` + `securityaudit/prompt_snapshot.go`).
  5. Set Ops context (`setOpsRequestContext`, `setOpsEndpointContext`, `service.SetOpsLatencyMs`).
  6. Acquire user concurrency slot (`h.concurrencyHelper.AcquireUserSlotWithWait`), check billing (`h.billingCacheService.CheckBillingEligibility`), reserve inflight balance (`reserveInflightBalance`).
  7. Failover loop (`NewFailoverState(h.maxAccountSwitches, false)`):
     - `h.gatewayService.SelectAccountWithLoadAwareness(ctx, apiKey.GroupID, sessionKey, selectionModel, excludedIDs, metadataKey, subject.UserID)`
     - Acquire account slot if `!selection.Acquired` (`AcquireAccountSlotWithWaitTimeout`)
     - Profit-control gate (`GatewayProfitControlVetoLatest`)
     - `setOpsSelectedAccount(c, account.ID, account.Platform)`
     - Forward request via service, release account slot, handle `*service.UpstreamFailoverError` via `fs.HandleFailoverError` or terminal error.
  8. Submit mandatory async usage record (`h.submitMandatoryUsageRecordTask` → `h.gatewayService.RecordUsage(ctx, &service.RecordUsageInput{...})`) with `ForwardResult` (`RequestID`, `UpstreamHeaders`, `Model`, `UpstreamModel`, `Usage`, `Duration`) and `ChannelUsageFields` (`clientRequestedUsageFields`).
  9. Write client response from handler (service never writes `c.Writer`).
- **Gateway Service, Upstream HTTP, Rate Limit, Channel Restrictions**:
  - `GatewayService` (`NewGatewayService(...)`, 28 args seen in `test_gemini_decisions_routes_test.go:197-198` & `test_gemini_decisions_handler_test.go:284-286`) handles account selection (`listSchedulableAccounts`, `SelectAccountWithLoadAwareness`), channel mapping/restrictions (`ResolveChannelMappingAndRestrict`, `checkChannelPricingRestriction`, `isUpstreamModelRestrictedByChannel` in `service/gateway_forward.go`), and usage recording (`RecordUsage`).
  - `HTTPUpstream` (`service/http_upstream_port.go` & `repository/http_upstream.go`): `Do(req, proxyURL, accountID, concurrency)` and `DoWithTLS(...)`; supports context helpers `WithHTTPUpstreamProfile` and `WithHTTPUpstreamRedirectsDisabled`.
  - `RateLimitService.HandleUpstreamError(ctx, account, statusCode, headers, body, upstreamModel)` handles cooldown/disable policies on non-2xx upstream responses.
  - `BillingService` (`service/billing_service.go`): `initFallbackPricing()` populates `s.fallbackPrices[model]` and `getFallbackPricing(model)` returns `*ModelPricing` when group/channel/dynamic pricing has no override.
- **Wire Dependency Injection (`backend/internal/service/wire.go`, `backend/cmd/server/wire_gen.go`)**:
  - Upstream uses Google Wire to generate `initializeApplication(buildInfo handler.BuildInfo)` in `backend/cmd/server/wire_gen.go`.
  - Note: Adding new provider arguments requires patching both `backend/internal/service/wire.go` and `backend/cmd/server/wire_gen.go` (as done in `quota-extension.patch:1-13,2013-2034`). Adding methods to existing wired structs (like `GatewayHandler`, `GatewayService`, `GeminiMessagesCompatService` in `gemini-decisions.patch`) requires **no** Wire edits.

---

## 3. Patch Conflict & Integration Surface

All 4 active plugins currently touch **106 unique upstream file paths** (**54** existing upstream files modified, **52** new files added).

### 3.1 Shared Files Modified by More Than One Existing Plugin (Active Overlap)

| Upstream File | Plugins Modifying It | Exact Patch Locations & Changes |
| --- | --- | --- |
| `backend/internal/server/routes/admin.go` | 1. `codex-candy-eval` (`0007-sub2api-integration.patch:36-74`)<br>2. `sub2api-quota-extension` (`quota-extension.patch:740-751`) | `codex-candy-eval` adds `/codex-eval/*` group, `/:id/codex-eval*` account routes, `/codex-eval-inspection` settings routes.<br>`quota-extension` adds `POST /quota-script/test` inside `registerAccountRoutes`. |
| `backend/internal/service/admin_account.go` | 1. `codex-candy-eval` (`0007-sub2api-integration.patch:75-88`)<br>2. `sub2api-quota-extension` (`quota-extension.patch:1768-1962`) | `codex-candy-eval` adds 3 keys to managed-extra preservation loop in `UpdateAccount` (line 692).<br>`quota-extension` edits `duplicateAccountExtra`, `CreateAccount`, `UpdateAccount` (lines 621, 738, 761, 917), `UpdateAccountExtra`, `BulkUpdateAccounts`, and `upstreamBillingProbeCredentialKeys`. |

### 3.2 Complete Inventory of Upstream Files Touched by Existing Plugins

#### A. Backend Go Production & Test Files Modified (35 Existing Upstream Files)

| Upstream File | Owning Plugin & Patch |
| --- | --- |
| `backend/cmd/server/main.go` | `codex-candy-eval` (`0007-sub2api-integration.patch:1`) |
| `backend/cmd/server/wire_gen.go` | `sub2api-quota-extension` (`quota-extension.patch:1`) |
| `backend/go.mod` | `sub2api-quota-extension` (`quota-extension.patch:14`) |
| `backend/go.sum` | `sub2api-quota-extension` (`quota-extension.patch:51`) |
| `backend/internal/handler/endpoint.go` | `gemini-decisions` (`gemini-decisions.patch:1`) |
| `backend/internal/handler/admin/setting_handler_runtime.go` | `gemini-signature-rectifier` (`gemini-signature-rectifier.patch:1`) |
| `backend/internal/handler/dto/settings.go` | `gemini-signature-rectifier` (`gemini-signature-rectifier.patch:75`) |
| `backend/internal/repository/account_repo.go` | `sub2api-quota-extension` (`quota-extension.patch:181`) |
| `backend/internal/repository/account_repo_grok_managed_extra_test.go` | `sub2api-quota-extension` (`quota-extension.patch:645`) |
| `backend/internal/repository/account_repo_opencode_go_usage_test.go` | `sub2api-quota-extension` (`quota-extension.patch:659`) |
| `backend/internal/repository/account_repo_upstream_billing_probe_update_test.go` | `sub2api-quota-extension` (`quota-extension.patch:680`) |
| `backend/internal/repository/http_upstream.go` | `codex-candy-eval` (`0004-admin-channel.patch:152`) |
| `backend/internal/repository/scheduler_cache.go` | `sub2api-quota-extension` (`quota-extension.patch:728`) |
| `backend/internal/securityaudit/prompt_snapshot.go` | `gemini-decisions` (`gemini-decisions.patch:898`) |
| `backend/internal/server/router.go` | `codex-candy-eval` (`0007-sub2api-integration.patch:21`) |
| `backend/internal/server/routes/admin.go` | **`codex-candy-eval` (`0007:36`) + `sub2api-quota-extension` (`740`)** |
| `backend/internal/server/routes/gateway.go` | `gemini-decisions` (`gemini-decisions.patch:920`) |
| `backend/internal/server/routes/prompt_audit_route_coverage_test.go` | `gemini-decisions` (`gemini-decisions.patch:966`) |
| `backend/internal/service/account.go` | `sub2api-quota-extension` (`quota-extension.patch:752`) |
| `backend/internal/service/account_scheduling_threshold_eval.go` | `sub2api-quota-extension` (`quota-extension.patch:1179`) |
| `backend/internal/service/account_service.go` | `sub2api-quota-extension` (`quota-extension.patch:1229`) |
| `backend/internal/service/account_test_service.go` | `sub2api-quota-extension` (`quota-extension.patch:1242`) |
| `backend/internal/service/account_usage_service.go` | `sub2api-quota-extension` (`quota-extension.patch:1688`) |
| `backend/internal/service/admin_account.go` | **`codex-candy-eval` (`0007:75`) + `sub2api-quota-extension` (`1768`)** |
| `backend/internal/service/billing_service.go` | `gemini-decisions` (`gemini-decisions.patch:987`) |
| `backend/internal/service/content_moderation_input.go` | `gemini-decisions` (`gemini-decisions.patch:1014`) |
| `backend/internal/service/gateway_forward.go` | `gemini-decisions` (`gemini-decisions.patch:1044`) |
| `backend/internal/service/gemini_messages_compat_service.go` | `gemini-signature-rectifier` (`gemini-signature-rectifier.patch:97`) |
| `backend/internal/service/gemini_native_signature_cleaner.go` | `gemini-signature-rectifier` (`gemini-signature-rectifier.patch:217`) |
| `backend/internal/service/http_upstream_port.go` | `codex-candy-eval` (`0004-admin-channel.patch:1141`) |
| `backend/internal/service/setting_features.go` | `gemini-signature-rectifier` (`gemini-signature-rectifier.patch:451`) |
| `backend/internal/service/settings_view.go` | `gemini-signature-rectifier` (`gemini-signature-rectifier.patch:471`) |
| `backend/internal/service/upstream_billing_probe.go` | `sub2api-quota-extension` (`quota-extension.patch:1963`) |
| `backend/internal/service/wire.go` | `sub2api-quota-extension` (`quota-extension.patch:2013`) |
| `backend/internal/web/embed_on.go` | `codex-candy-eval` (`0007-sub2api-integration.patch:89`) |

#### B. Frontend Files Modified (19 Existing Upstream Files)

| Upstream File | Owning Plugin & Patch |
| --- | --- |
| `frontend/src/api/admin/accounts.ts` | `sub2api-quota-extension` (`quota-extension.patch:2035`) |
| `frontend/src/api/admin/settings.ts` | `gemini-signature-rectifier` (`gemini-signature-rectifier.patch:493`) |
| `frontend/src/components/account/AccountUsageCell.vue` | `sub2api-quota-extension` (`quota-extension.patch:2068`) |
| `frontend/src/components/account/CreateAccountModal.vue` | `sub2api-quota-extension` (`quota-extension.patch:2228`) |
| `frontend/src/components/account/EditAccountModal.vue` | `sub2api-quota-extension` (`quota-extension.patch:2296`) |
| `frontend/src/components/account/UsageProgressBar.vue` | `sub2api-quota-extension` (`quota-extension.patch:2522`) |
| `frontend/src/components/layout/AppSidebar.vue` | `codex-candy-eval` (`0007-sub2api-integration.patch:103`) |
| `frontend/src/i18n/locales/en/admin/accounts.ts` | `sub2api-quota-extension` (`quota-extension.patch:2554`) |
| `frontend/src/i18n/locales/en/admin/settings.ts` | `gemini-signature-rectifier` (`gemini-signature-rectifier.patch:505`) |
| `frontend/src/i18n/locales/en/common.ts` | `codex-candy-eval` (`0007-sub2api-integration.patch:126`) |
| `frontend/src/i18n/locales/zh/admin/accounts.ts` | `sub2api-quota-extension` (`quota-extension.patch:2578`) |
| `frontend/src/i18n/locales/zh/admin/settings.ts` | `gemini-signature-rectifier` (`gemini-signature-rectifier.patch:518`) |
| `frontend/src/i18n/locales/zh/common.ts` | `codex-candy-eval` (`0007-sub2api-integration.patch:138`) |
| `frontend/src/router/index.ts` | `codex-candy-eval` (`0007-sub2api-integration.patch:150`) |
| `frontend/src/types/index.ts` | `sub2api-quota-extension` (`quota-extension.patch:2602`) |
| `frontend/src/utils/accountUsageRefresh.ts` | `sub2api-quota-extension` (`quota-extension.patch:2617`) |
| `frontend/src/utils/embedded-url.ts` | `codex-candy-eval` (`0007-sub2api-integration.patch:172`) |
| `frontend/src/views/admin/AccountsView.vue` | `sub2api-quota-extension` (`quota-extension.patch:2697`) |
| `frontend/src/views/admin/SettingsView.vue` | `gemini-signature-rectifier` (`gemini-signature-rectifier.patch:531`) |

#### C. New Files Added by Existing Plugins (52 New Files)

- `codex-candy-eval` (44 files across `0001..0006`; note: no `diff --git` path repeats across `0001..0007`): `backend/internal/codexeval/**`, `backend/internal/handler/admin/{account_codex_eval,codex_inspection}_handler.go`, `backend/internal/repository/account_codex_inspection.go`, `backend/internal/service/{account_codex_eval_service,codex_inspection_*}.go`, `frontend/src/views/admin/CodexEvalView.vue`.
- `gemini-decisions` (3 files): `backend/internal/{handler/gemini_decisions_handler,pkg/geminidecisions/decisions,service/gemini_decisions_service}.go`.
- `sub2api-quota-extension` (5 files): `backend/internal/{handler/admin/account_quota_script_handler,service/account_quota_script,service/account_upstream_quota}.go`, `frontend/src/components/account/{QuotaScriptEditor,UpstreamQuotaUsage}.vue`.

### 3.3 Patch Composition Surfaces for `sub2api-mistral-provider`

1. **Patch Application Order**: `plugins/sub2api-mistral-provider` sorts lexically after `gemini-signature-rectifier` and before `sub2api-quota-extension` (`.gitmodules` registration uses the real remote URL only after user-approved repository creation; during local Phase 2A/2B verification before remote creation, verify standalone build directly inside `plugins/sub2api-mistral-provider` and combined sequential `git apply --binary` without writing a broken relative `./plugins/...` URL to `.gitmodules`).
2. **Unmodified Strict `git apply --binary`**: Stage 0 is excluded; all shared upstream edits maintain `d >= 4` untouched context separator lines on `v0.2.27` (see `research/patch-coexistence-map.md` for exact `v0.2.27` coordinates).
3. **Zero-Edit Contested Files**: `routes/admin.go`, `account.go`, `account_credentials_redact.go`, `AccountUsageCell.vue`, `account_usage_service.go`, `wire.go`, `wire_gen.go`, `AccountsView.vue`, `accountUsageRefresh.ts`, and `frontend/src/api/admin/accounts.ts` remain completely untouched (`0` edits).

---

## 4. Related Specs

- `.trellis/spec/backend/index.md` — Active scope, verified `v0.2.26` baseline, pre-dev checklist
- `.trellis/spec/backend/directory-structure.md` — Repo layout, plugin submodules, flat `tests/` conventions
- `.trellis/spec/backend/minimal-linux-delivery.md` — Build, patch application order, license collection, installer packaging
- `.trellis/spec/backend/gemini-decisions.md` — Reference pattern for adding new gateway endpoints, moderation/audit coverage, billing, and service/handler separation
- `.trellis/spec/backend/gemini-signature-rectifier.md` — Reference pattern for settings DTO/handler/Vue UI extension
- `.trellis/spec/backend/api-key-quota.md` — Reference pattern for `Account` extra fields, repository CAS updates, Wire updates, and account modal/table UI
- `.trellis/spec/frontend/directory-structure.md` — Patched Vue paths and Vitest staging layout
