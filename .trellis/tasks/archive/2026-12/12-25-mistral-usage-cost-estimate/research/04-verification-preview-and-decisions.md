# 04 · Verification harness, existing suites, and finalized scope

Citation conventions match file 01 (`A:` applied tree, `U:` upstream, `P:` patch text).

## 1. Plugin test execution via `scripts/build.py`

Per `.trellis/spec/plugins/delivery-and-patches.md`, all final verification runs through `python3 scripts/build.py`.

Build pipeline (`scripts/build.py:298-323`):
1. `corepack prepare pnpm@12.16.1 --activate` (`:311`) and `corepack pnpm install --frozen-lockfile` (`:312`).
2. `corepack pnpm build` (`:313`) — runs `check:i18n`, `vue-tsc -b`, `vite build` (`frontend/package.json:8-10`).
3. Per-plugin tests via `test_entries(plugin, tree, env, common=False)` (`scripts/build.py:314-315`).
4. `go vet` (`:316`), installer staging (`:317`), server builds (`:318-319`), and root common tests (`:321`).

Flat-suite harness (`plugins/sub2api-mistral-provider/tests/support.py`, 73 lines):
- Discovers sorted `test_*` files with suffix `.py`/`.go`/`.cjs` or ending `.test.ts` (`:15`).
- Go suites declare `// sub2api-package: <native path>` (`:24-26`) and run via `go test -tags=unit -failfast` (`:61-63`), cleaning temporary copies in `finally` (`:70-72`).
- `*.test.ts` suites stage plugin `tests/*.ts` into a temp directory under `frontend/src` (`:35-39`) and execute `corepack pnpm exec vitest run <suite paths>` (`:40-41`).

## 2. Existing suites in `plugins/sub2api-mistral-provider/tests/`

| File | Lines | Scope |
| --- | --- | --- |
| `test_build.py` | 555 | Build composition, standalone/combined builds, failure propagation, zstd/installer checks |
| `test_installer_test.go` | 1195 | Installer selection, readiness checks, payload extraction, atomic install |
| `test_account_repo_mistral_quota_test.go` | 295 | Scheduler metadata projection, snapshot persistence, locked extra merge, cleanup SQL |
| `test_mistral_acp_runtime_test.go` | 2912 | ACP fake agent, pool lifecycle, egress failures, MCP batching, streaming bridge, keepalives |
| `test_mistral_handler_test.go` | 166 | Gateway model list/retrieve, ACP admin endpoints |
| `test_mistral_service_test.go` | 1494 | HTTP lane payload/normalizer, wallet fallback, lanes/model limits, catalog pricing (`:446`), quota probe |
| `test_mistral_account_ui.test.ts` | 862 | 20 Vitest cases mounting `MistralQuotaCell`, `AccountUsageCell`, create/edit modals, monitor views |

Relevant coverage gap: `test_mistral_account_ui.test.ts:657-675` mounts `AccountUsageCell` without `todayStats` and never asserts the native cost/request pill row or `quota_script` non-duplication.

## 3. Baseline toolchain and verification runs (isolated `/tmp` clone)

- Toolchain: node `v24.21.0`, pnpm `12.16.1`, go `1.27.4 darwin/arm64`, zstd `v1.6.0`, Playwright `1.65.0-alpha-2026-10-30`, cached Chromium `151.0.7922.34` at `~/Library/Caches/ms-playwright/chromium-1234/` (requires explicit `executablePath` because global Playwright defaults to revision `1252`).
- Baseline runs before edit: `pnpm install --frozen-lockfile` (23.5 s), `AccountUsageCell.spec.ts` (99 passed, 2 skipped), `test_mistral_account_ui.test.ts` (20 passed).
- Stage 1 real-browser preview harness mounts the real `AccountUsageCell` (which owns both the native `todayStats` pill row and the child `MistralQuotaCell`) via Vite with `@/api/admin` aliased to a local stub; full dark/light results are recorded in `research/07-stage1-probe-and-preview.md`.

## 4. Finalized scope and test additions

- **Selected design**: Route Mistral API-key accounts through `showUsageWindows = false` (matching upstream `ollama_cloud`), reusing `AccountUsageCell.vue`'s native `todayStats` pill row (`req`, tokens, `A $`, `U $`) and `todayStatsLoading` skeleton above `<MistralQuotaCell :account="account" />`. `MistralQuotaCell.vue` stays unchanged with no `todayStats` prop.
- **Window & zero-state**: Server-local today (`today_stats`), preserving native API-key zero-row display (`0 req`, `0`, `A $0.00`, `U $0.00`) and always showing `U $` when `user_cost != null`.
- **Account scope**: All Mistral API-key accounts (`vibe_http`, `vibe_acp`, `payg` with 0 tiers, and custom relay hosts).
- **Out of scope**: Unrelated CN multi-protocol platforms, `Est. total` (`estimatedTotalCost`), backend budget-cycle aggregation, `today-stats` API/cache changes, and edits to `sub2api-quota-extension`.
- **Stage 2 test additions (`test_mistral_account_ui.test.ts`)**: Mount `AccountUsageCell` using the existing `withWrapper` helper (`:141-147`) to assert official non-zero `todayStats` pills + `usage.accountBilled`/`usage.userBilled` `title` attributes above `[data-test="mistral-quota"]`, zero stats, PAYG 0-tier stats + probe button, loading skeleton, relay stats vs no-stats `-`, `extra.quota_script` single-row non-duplication, and `kimi` CN-branch isolation.
