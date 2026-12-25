# Technical Design: Mistral Account Usage Native Cost Estimate Display

## 1. Deliverable Contract, Scope Boundaries, and Add-ons

- **Target language and format**: Vue 3 + TypeScript patch inside `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` (`-U3`, LF unified diff) and Vitest unit tests in `plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts`.
- **Edit scope (strictly confined to 2 tracked files in submodule `plugins/sub2api-mistral-provider`)**:
  1. `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` (updates only the `frontend/src/components/account/AccountUsageCell.vue` section of the patch; all other 35 files in `0006-admin-ui.patch` remain byte-identical).
  2. `plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts` (adds observable unit tests for native `todayStats` pills, tooltips, zero state, PAYG 0-tier state, loading skeleton, relay account, and combined-build `quota_script` non-duplication).
- **Target platforms**: Sub2API Admin Web UI (light and dark modes, desktop and responsive layouts), verified in both standalone (`sub2api-mistral-provider` only) and combined (all 5 plugins, including `sub2api-quota-extension`) builds against upstream `v0.2.32` (`998890b2d8841464191cea06a297b27d39adb2f6`).
- **Add-on bindings**:
  - **Add-on A (UI, Media, and Document Deliverables): Bound.** Stage 1 real-browser preview rendered via Vite 5.4.21 + project Tailwind CSS + real i18n + Chromium 151 across all 7 states in both dark and light themes (`research/07-stage1-probe-and-preview.md`, screenshots saved under scratch `preview-dark.png` and `preview-light.png`). Re-render in Stage 2/3 only if visible UI changes diverge from the Stage 1 preview.
  - **Add-on B (Cross-Platform, Compiled, and External-Runtime Targets): Not Applicable.** Zero Go source, OS-specific branch, C ABI, or persistent-state schema changes; frontend bundle and patch integrity are verified through the repository's mandatory `python3 scripts/build.py` build and test pipeline.
- **Out of Scope and Accepted Limits**:
  - No edits to backend Go code, `MistralQuotaCell.vue`, `UsageProgressBar.vue`, i18n locale files, or any other plugin (`sub2api-quota-extension`, `codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`).
  - No `Est. total` (`estimatedTotalCost`) badge and no backend budget-cycle aggregation.
  - Accepted fallback limit: when an official Mistral account has `todayStats === null && !todayStatsLoading && !hasApiKeyQuota` (only on batch-stats fetch failure or isolated tests omitting `todayStats`), `AccountUsageCell.vue`'s outer empty guard (`S:781` / `A:804`) renders a single trailing `-` after `MistralQuotaCell`. Editing `S:781` in `0006-admin-ui.patch` is forbidden because `sub2api-quota-extension/patches/quota-extension.patch` hunk 2383 deletes `S:781` verbatim.
  - Accepted upstream billing limit: ACP turns with no upstream usage report log 0 tokens and 0 cost (`A:backend/internal/service/mistral_acp.go:1296`).

## 2. End-to-End Data-Flow Completeness

All line citations distinguish unpatched upstream `U:`, standalone Mistral-patched `S:`, combined all-plugin `A:`, and patch text `P:` (verified in `research/01` through `research/07`).

1. **Request billing and persistence (unchanged, verified existing)**:
   - Mistral HTTP lane (`A:backend/internal/service/openai_gateway_forward.go:27-35`, `openai_gateway_chat_completions.go:99-104`, `openai_gateway_messages.go:36-41`) and Mistral ACP lane (`A:backend/internal/service/mistral_acp.go:1278-1305`) feed `openai_gateway_handler.go:1080-1130,1800-1825`.
   - Pricing resolves Mistral models before Ollama Cloud rules (`A:backend/internal/service/billing_service.go:1343-1347`, `mistral.go:101-151`) and records `total_cost`, `actual_cost`, `account_stats_cost`, `account_rate_multiplier`, and token columns into PostgreSQL `usage_logs` (`A:backend/internal/service/openai_gateway_usage.go:552-570,616-623`).
2. **Server aggregation and HTTP transport (unchanged, verified existing)**:
   - `GetAccountTodayStats` / `GetAccountWindowStatsBatch` (`A:backend/internal/repository/usage_log_repo_stats.go:276-306,339-380`) aggregates server-local today (`created_at >= timezone.Today()`):
     - `requests`: `COUNT(*)`
     - `tokens`: sum of input/output/cache tokens
     - `cost` (rendered as `A $`): `SUM(COALESCE(account_stats_cost, total_cost) * COALESCE(account_rate_multiplier, 1))`
     - `user_cost` (rendered as `U $`): `SUM(actual_cost)`
   - Exposed via `POST /api/v1/admin/accounts/today-stats/batch` (`A:backend/internal/handler/admin/account_handler.go:2716-2762`, 30 s ETag cache at `account_today_stats_cache.go:9`) under `accounts.stats.read`.
3. **Admin view fetching and prop ownership (unchanged, verified existing)**:
   - `AccountsView.vue:954-1005` (`refreshTodayStatsBatch`) fetches all visible account IDs whenever either `usage` or `today_stats` column is visible, fills omitted IDs with zero defaults (`buildDefaultTodayStats()` at `A:AccountsView.vue:803-809,981-985`), and passes `:today-stats` and `:today-stats-loading` into `AccountUsageCell` (`A:AccountsView.vue:328-340`).
   - Async error/cancellation ownership for `todayStats` remains exclusively in `AccountsView.vue` (`A:AccountsView.vue:954-1005`); request sequence checks drop superseded replies without aborting in-flight requests, and batch fetch errors (`:987`) retain the prior stats map (leaving `todayStats` null on first-load failure) while clearing `todayStatsLoading`.
4. **Usage cell routing and rendering (changed by this task)**:
   - `showUsageWindows` (`S:AccountUsageCell.vue:883-897` / `A:AccountUsageCell.vue:921-935`) returns `false` for `props.account.platform === 'mistral' && props.account.type === 'apikey'` before the `isMultiProtocolApiKeyPlatform` check (exact same branch placement and rationale as `ollama_cloud`).
   - Network fetch invariance: `shouldFetchUsage` (`A:AccountUsageCell.vue:937-963`) and `accountSupportsBatchUsage` (`A:AccountsView.vue:811-822`) depend on `usesQuotaScript` and `!isMultiProtocolApiKeyPlatform(platform)`, NOT `showUsageWindows`. Since `isMultiProtocolApiKeyPlatform('mistral')` remains `true`, flipping `showUsageWindows` triggers **zero** `/usage` requests for both official and relay Mistral accounts unless the admin explicitly configured a `quota_script`.
   - Standalone (`S:`): root `<div v-if="showUsageWindows">` is false -> enters `<div ref="rootRef" v-else>` (`S:703`) -> `<div v-else class="space-y-1">` (`S:707`) -> renders:
     1. Native `todayStats` 4-pill row (`S:724-747`) or `todayStatsLoading` pulse skeleton (`S:748-755`).
     2. `<MistralQuotaCell v-if="account.platform === 'mistral' && cnQuotaCellVisible" :account="account" />` (`S:756`, plain `v-if`, never `v-else-if`).
     3. Optional native API-key quota bars (`quotaDailyBar`, `quotaWeeklyBar`, `quotaTotalBar` at `S:758-778`).
   - Combined (`A:` with `sub2api-quota-extension`):
     - CN multi-protocol branch (`A:528`) requires `showUsageWindows`, so it never matches Mistral (and the dead CN-branch `<MistralQuotaCell>` line is deleted).
     - `showCommonKeySection` (`A:1877-1879` = `!showUsageWindows || (usesQuotaScript && hasScriptOrLocalVisible)`) evaluates to `true` via `!showUsageWindows`.
     - Single owner invariant: whether or not `extra.quota_script` is configured, `<div v-if="showCommonKeySection">` (`A:707`) is the ONLY rendered container; `todayStats` renders **once** (`A:724-747`), followed by `MistralQuotaCell` (`A:757`, when `cnQuotaCellVisible`), followed by any native API-key quota bars and `quota_script` / `UpstreamQuotaUsage` blocks (`A:780-802`).
   - Async and cancellation ownership inside `MistralQuotaCell.vue` (`A:MistralQuotaCell.vue:67,103-171`): unchanged (`generation` counter + `onBeforeUnmount` + `autoProbeUntil` map continue to own quota probe requests and cancellation).
5. **State transition matrix (all 7 states verified in Stage 1 real-browser preview, `research/07 §4.3`)**:
   - Official Mistral (2 tiers) + non-zero `todayStats` -> 1 native 4-pill row (`A $` / `U $` with localized tooltips) -> Vibe/API bars -> Probe button.
   - Official Mistral (2 tiers) + zero `todayStats` -> 1 native 4-pill row (`0 req`, `0`, `A $0.00`, `U $0.00`) -> Vibe/API bars -> Probe button.
   - Official Mistral PAYG (`initial_budget === 0`, 0 tiers) + `todayStats` -> 1 native 4-pill row -> Probe button.
   - Official Mistral + `todayStats = null`, `todayStatsLoading = true` -> native 3-bar pulse skeleton -> Vibe/API bars -> Probe button.
   - Official Mistral + `extra.quota_script` (combined build) -> **1** native 4-pill row (zero duplicate) -> Vibe/API bars -> Probe button -> optional script result block.
   - Relay Mistral (`!cnQuotaCellVisible`) + `todayStats` -> 1 native 4-pill row, `MistralQuotaCell` not mounted.
   - Official Mistral + `todayStats = null`, `todayStatsLoading = false` -> Vibe/API bars -> Probe button -> accepted trailing `-` from outer `S:781` / `A:804` guard.

## 3. Abstraction and Boundary Census

| Category | Symbol / Boundary | File / Patch Anchor | Owner | Change & Rationale |
| --- | --- | --- | --- | --- |
| **Changed** | `showUsageWindows` computed | `frontend/src/components/account/AccountUsageCell.vue` (`S:883-897`, `A:921-935`, patched by `0006-admin-ui.patch`) | Upstream + `sub2api-mistral-provider` patch | Add early `if (props.account.platform === 'mistral' && props.account.type === 'apikey') return false` directly after `ollama_cloud` early return. No new type or helper needed; reuses existing boolean computed. |
| **Moved / Changed** | `<MistralQuotaCell>` template mount | `frontend/src/components/account/AccountUsageCell.vue` (`S:756`, `A:757`, patched by `0006-admin-ui.patch`) | `sub2api-mistral-provider` patch | Move mount from CN branch (`S:548`) to native API-key section after `todayStatsLoading` skeleton (`S:755`) and before `<!-- API Key accounts with quota limits -->` (`S:757`) using plain `v-if="account.platform === 'mistral' && cnQuotaCellVisible"`. Avoids `v-else-if` chaining trap and stays inside conflict-free `S:723-775` window. |
| **Removed** | CN-branch `<MistralQuotaCell>` mount | Old `P:0006-admin-ui.patch:123` (`S:548`) | `sub2api-mistral-provider` patch | Deleted (omitted in regenerated `0006-admin-ui.patch`); becomes unreachable dead code once `showUsageWindows` returns `false` for Mistral. |
| **Added** | *(None in production code)* | — | — | Zero new components, types, interfaces, helpers, props, or i18n keys added. |
| **Kept unchanged** | `MistralQuotaCell.vue` | `P:0006-admin-ui.patch:792` (`A:MistralQuotaCell.vue:1-172`) | `sub2api-mistral-provider` | Single responsibility: Mistral official-host quota tiers & manual/auto probe. Needs no `todayStats` prop because parent `AccountUsageCell` already owns the native `todayStats` row. |
| **Kept unchanged** | Native `todayStats` row, skeleton, & formatters (`formatKeyRequests`, `formatKeyTokens`, `formatKeyCost`, `formatKeyUserCost`) | `S:AccountUsageCell.vue:724-755,1875-1895` / `A:AccountUsageCell.vue:724-756,1913-1931` | Upstream Sub2API | Already implements exact pill markup, Tailwind light/dark classes, and `usage.accountBilled` / `usage.userBilled` tooltips; reusing avoids all duplication. |
| **Kept unchanged** | `showCommonKeySection`, `hasScriptOrLocalVisible`, `S:781` / `A:804` empty guard | `A:AccountUsageCell.vue:707,804,1873-1879` | `sub2api-quota-extension` | Owned by sibling plugin patch (`quota-extension.patch` hunks 2336, 2383, 2720). Must stay untouched by Mistral patch for conflict-free combined builds. |
| **Kept unchanged** | `shouldFetchUsage` & `accountSupportsBatchUsage` | `A:AccountUsageCell.vue:937-963`, `A:AccountsView.vue:811-822` | Upstream + `sub2api-quota-extension` | Already excludes multi-protocol platforms unless `quota_script` is present; guarantees zero unintended `/usage` fetches. |
| **Kept unchanged** | Backend `today-stats` & Mistral billing pipeline | `A:usage_log_repo_stats.go:276-380`, `A:account_usage_service.go:1618-1754`, `A:billing_service.go:1343-1347`, `A:mistral.go:101-151` | Upstream + `sub2api-mistral-provider` | Already computes accurate `requests`, `tokens`, `cost`, and `user_cost` for Mistral HTTP and ACP paths. |

## 4. Stage 1 Empirical Probe Summary

All facts verified on isolated scratch clones under `/tmp/sub2api-research-1231/` with zero repo edits (`research/07-stage1-probe-and-preview.md`):

- **Scoped patch isolation & order independence**: Replacing ONLY lines 115–134 (`AccountUsageCell.vue` section) of `0006-admin-ui.patch` with the 31-line `git diff -U3 -- frontend/src/components/account/AccountUsageCell.vue` output (`0006-admin-ui-scoped.patch`, 1824 lines, 0 CR bytes) keeps all 35 other file sections byte-identical (`diff -u` touches only the `AccountUsageCell.vue` section). The scoped patch applies cleanly via `git apply --check --binary` + `git apply --binary` with clean `git diff --check` across standalone (6/6 patches + `--reverse --check --binary` exit 0), default combined order (16/16 patches), and reverse order (`quota-extension.patch` first, 16/16 patches), and `diff -rq` confirms ONLY `frontend/src/components/account/AccountUsageCell.vue` differs from the old-`0006` combined tree.
- **Static & unit checks on scratch combined tree**: `vue-tsc -b` exit 0; `AccountUsageCell.spec.ts` 99 passed / 2 skipped (101); `test_mistral_account_ui.test.ts` 20/20 passed; `plugins/sub2api-quota-extension/tests/test_usage_cell.test.ts` 26/26 passed.
- **Real-browser preview (`Add-on A`)**: Vite 5.4.21 + project Tailwind CSS + Chromium 151 rendered dark and light themes (`preview-dark.png`, `preview-light.png`) with 0 console errors, 0 console warnings, 0 page errors, 0 `/api/` network requests, 0 horizontal overflows, verified `Account billed` / `User billed` tooltips, verified `:focus-visible` ring on `[data-test="mistral-quota-probe"]`, and verified Row 5 (`quota_script` combined build) renders `A $` count === 1 and `U $` count === 1.

## 5. Freeze-Ready Contract and Verification Plan

1. **Patch file ownership**: Modify ONLY `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` and `plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts`. Do not touch any other patch, backend file, i18n file, or sibling plugin.
2. **Exact `AccountUsageCell.vue` changes inside `0006-admin-ui.patch`**:
   - Omit the old CN-branch `<MistralQuotaCell>` insertion (`S:548`).
   - Keep `import MistralQuotaCell from './MistralQuotaCell.vue'` (`S:807`).
   - Insert `<MistralQuotaCell v-if="account.platform === 'mistral' && cnQuotaCellVisible" :account="account" />` using plain `v-if` strictly inside the `quota-extension`-free window after the `todayStatsLoading` skeleton (`S:755`) and before `<!-- API Key accounts with quota limits: show progress bars -->` (`S:757`).
   - Add `if (props.account.platform === 'mistral' && props.account.type === 'apikey') return false` with concise Chinese repo-parity comment inside `showUsageWindows` directly after the `ollama_cloud` early return (`S:889`), strictly above the closing `})`.
   - Never edit `S:781` (empty placeholder guard) or any line within `quota-extension.patch` hunks 2336, 2383, or 2466.
3. **Scoped patch update hygiene**: Generate ONLY the single-file diff `git diff -U3 -- frontend/src/components/account/AccountUsageCell.vue` (LF) from a scratch upstream `v0.2.32` post-`0001..0005` tree with the 3-hunk edit applied, and replace ONLY the `diff --git a/frontend/src/components/account/AccountUsageCell.vue` section inside `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` so all 35 other file sections remain byte-for-byte verbatim. Verify via `git -C plugins/sub2api-mistral-provider diff -- patches/0006-admin-ui.patch` that zero lines outside the `AccountUsageCell.vue` section changed, and verify `git apply --check --binary` + `git apply --binary` + `git diff --check` across standalone (`0001..0006`), default combined (`16/16`), and reverse combined (`quota-extension` first, `16/16`) clones.
4. **Unit test contract (`plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts`)**:
   - Extend the `AccountUsageCell` suite using the existing `withWrapper` helper (strict `try ... finally { wrapper.unmount() }`).
   - Assert observable DOM outputs:
     - Official Mistral with non-zero `todayStats` (`949`, `122200000`, `45.07`, `45.07`) renders `949 req`, `122.2M`, `A $45.07`, `U $45.07` with localized `usage.accountBilled` / `usage.userBilled` `title` attributes, positioned before `[data-test="mistral-quota"]` in DOM order.
     - Official Mistral with zero `todayStats` renders `0 req`, `0`, `A $0.00`, `U $0.00`.
     - Official Mistral PAYG (`initial_budget: 0`, 0 tiers) with distinct `cost` vs `user_cost` renders the four pills and `[data-test="mistral-quota-probe"]` with 0 tier bars.
     - Official Mistral with `todayStats: null, todayStatsLoading: true` renders the `.animate-pulse` loading skeleton alongside `MistralQuotaCell`.
     - Relay Mistral (`base_url: https://relay.example.com/v1`) renders the four pills when `todayStats` is provided and does not mount `MistralQuotaCell`, and renders `-` when `todayStats` is omitted.
     - Official Mistral with `extra.quota_script` and `todayStats` renders `A $` and `U $` **exactly once** (verifying zero duplication in combined builds; passes cleanly in standalone too).
     - Non-Mistral multi-protocol (`kimi`) continues to mount `CNProviderQuotaCell` without `MistralQuotaCell`.
5. **Verification entry points**:
   - Mandatory repository build and test gate: `python3 scripts/build.py` (executes upstream checkout, all plugin `git apply --binary`, `check:i18n`, `vue-tsc -b`, `vite build`, all plugin Vitest and Go test suites, `go vet`, binary builds, and common tests).
   - Standalone plugin check: isolated standalone `git apply --binary` (Mistral `0001..0006` only) + `test_mistral_account_ui.test.ts` + `AccountUsageCell.spec.ts` + `vue-tsc -b` (or standalone build verification) to confirm `sub2api-mistral-provider` works cleanly without `sub2api-quota-extension`.
   - `Add-on A` UI preview reuse: Stage 1 dark/light Chromium previews already verify the exact frozen markup; re-render in Stage 2/3 only if the final rendered `AccountUsageCell.vue` template or styles change relative to the Stage 1 probe.
