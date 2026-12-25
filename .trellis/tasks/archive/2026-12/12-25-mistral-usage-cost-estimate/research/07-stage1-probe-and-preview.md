# 07 · Stage 1 probe: scoped patch verification and real-browser UI preview

Citation conventions match files 01/05/06. Upstream baseline is `v0.2.32` (`998890b2d8841464191cea06a297b27d39adb2f6`). All scratch probes ran under `/tmp/sub2api-research-1231/scratch-probe/`; the repository stayed strictly read-only (`git status --porcelain=v1 --untracked-files=no` empty; repo `0006-admin-ui.patch` untouched at 1813 lines, `sha256 e6c76b73…d8d725`).

## 1. Exact 3-hunk edit and scoped patch artifact

Target file: `frontend/src/components/account/AccountUsageCell.vue` (against post-`0001..0005` baseline):
1. Omit the dead CN-branch mount (`S:548`).
2. Insert `<MistralQuotaCell v-if="account.platform === 'mistral' && cnQuotaCellVisible" :account="account" />` (plain `v-if`) after the `todayStatsLoading` skeleton (`S:755`) and before `<!-- API Key accounts with quota limits: show progress bars -->` (`S:757`).
3. Keep `import MistralQuotaCell from './MistralQuotaCell.vue'` (`S:807`).
4. Insert the Mistral early return inside `showUsageWindows` right after `ollama_cloud` (`S:889`), strictly above closing `})`.

Single-file diff generated with `git -c core.autocrlf=false diff --cached -U3 -- frontend/src/components/account/AccountUsageCell.vue` (`31` lines, LF, `sha256 e53a74ea5fb6b34e81ed0d125bfc1a8a6813d4866bdb9bb4dc5a6401c72f2167`):

```diff
diff --git a/frontend/src/components/account/AccountUsageCell.vue b/frontend/src/components/account/AccountUsageCell.vue
index f4f74b6..a005d96 100644
--- a/frontend/src/components/account/AccountUsageCell.vue
+++ b/frontend/src/components/account/AccountUsageCell.vue
@@ -753,6 +753,8 @@
         <div class="h-3 w-12 animate-pulse rounded bg-gray-200 dark:bg-gray-700"></div>
       </div>
 
+      <MistralQuotaCell v-if="account.platform === 'mistral' && cnQuotaCellVisible" :account="account" />
+
       <!-- API Key accounts with quota limits: show progress bars -->
       <UsageProgressBar
         v-if="quotaDailyBar"
@@ -802,6 +804,7 @@ import GrokQuotaProbeCell from './GrokQuotaProbeCell.vue'
 import CNProviderQuotaCell from './CNProviderQuotaCell.vue'
 import CNProviderBalanceCell from './CNProviderBalanceCell.vue'
 import OllamaCloudUsageCell from './OllamaCloudUsageCell.vue'
+import MistralQuotaCell from './MistralQuotaCell.vue'
 import {
   cnQuotaCellVisible as cnQuotaCellVisibleFn,
   cnBalanceCellVisible as cnBalanceCellVisibleFn,
@@ -886,6 +889,9 @@ const showUsageWindows = computed(() => {
   // OllamaCloudUsageCell（数据随账号 payload 下发 + 专用刷新端点，还带
   // today-stats 行）。eligibility 由后端下发的 ollama_cloud_usage.eligible 决定。
   if (props.account.platform === 'ollama_cloud' && props.account.type === 'apikey') return false
+  // Mistral（apikey）：与 Ollama Cloud 同构——额度窗口由 MistralQuotaCell 自行探测与
+  // 展示，今日统计交给下方 apikey 公共区块统一渲染一次，避免与本分支各渲染一份。
+  if (props.account.platform === 'mistral' && props.account.type === 'apikey') return false
   // 多协议 API Key 供应商：apikey 账号也有滚动用量窗口（coding plan / 订阅）或余额，
   // 由 CNProviderQuotaCell / CNProviderBalanceCell 自行探测与展示。
   if (isMultiProtocolApiKeyPlatform(props.account.platform)) {
```

### Scoped replacement proof (`0006-admin-ui-scoped.patch`)

- Replaced ONLY lines 115–134 (`AccountUsageCell.vue` section) of repo `0006-admin-ui.patch` with the 31-line single-file diff above -> `1824` lines (`1813 - 20 + 31`), `36` file sections, `0` CR bytes, `sha256 d2a9596c19b0ddb3f6dc11f9dc2e5246e8324eceb2897b10b2e02fe2947b64fc`.
- `diff -u <repo>/0006-admin-ui.patch 0006-admin-ui-scoped.patch` (`49` lines, `sha256 6c5f3385…`) touches ONLY the `AccountUsageCell.vue` section (pinned by preceding `MistralACPRuntimeField.vue` tail context and untouched `CreateAccountModal.vue` header context). All **35** other file sections remain byte-identical.
- Diffstat shifts from `848+/133-` to `852+/133-` across 36 files.

## 2. Isolated application matrix and tree parity

All three scenarios ran on fresh `v0.2.32` (`998890b`) clones with `git apply --check --binary` before every `git apply --binary`:

| Scenario | Sequence | Result |
| --- | --- | --- |
| `scoped-standalone` | Mistral `0001..0005` + `0006-admin-ui-scoped.patch` | 6/6 `OK`; `--reverse --check --binary` RC 0; `git diff --check` RC 0; 98 files |
| `scoped-combined` | All 16 patches in build order (using scoped `0006`) | 16/16 `OK`; `git diff --check` RC 0; 156 files |
| `scoped-qfirst` | `quota-extension.patch` first, then the other 15 | 16/16 `OK`; `git diff --check` RC 0; 156 files |

Tree parity checks (all excluding `.git`):
- `diff -rq scoped-combined scoped-qfirst`: empty, RC 0 (order-independent).
- `diff -rq /tmp/sub2api-research-1231/order-test scoped-combined`: **exactly 1 line** — only `frontend/src/components/account/AccountUsageCell.vue` differs from the old-`0006` combined tree (`sha256 18b9284a…` vs `a603203b…`).
- Pre-existing unrelated noise: `codex-candy-eval/patches/0003-vendor-assets.patch` emits 3 trailing-whitespace warnings on lines 238/290/354.

## 3. Static and unit verification (combined scratch tree)

Runtime: `node v24.21.0`, `pnpm 12.16.1`, `vue 3.5.43`, `vue-tsc 2.2.12`.

| Check | Command | Exit | Result |
| --- | --- | --- | --- |
| Type check | `corepack pnpm exec vue-tsc -b` | 0 | No diagnostics |
| Upstream usage-cell spec | `corepack pnpm exec vitest run src/components/account/__tests__/AccountUsageCell.spec.ts` | 0 | 99 passed, 2 skipped (101) |
| Mistral plugin UI suite | Staged under `frontend/src/` per `support.py:35-41`, `vitest run .../test_mistral_account_ui.test.ts` | 0 | 20 passed (20) |
| Quota-extension usage cell | Staged under `frontend/src/`, `vitest run .../test_usage_cell.test.ts` | 0 | 26 passed (26) |

## 4. Real-browser UI preview (`Add-on A`)

Harness: real Vite `5.4.21` + project `src/style.css` / Tailwind (`darkMode: 'class'`) + real `AccountUsageCell.vue`, `MistralQuotaCell.vue`, `UsageProgressBar.vue`, `platformCatalog.builtin.json`, and loaded `en` i18n bundle (`loadLocaleMessages('en')` awaited before mount). Only `@/api/admin` is aliased to a local stub; `mistral_usage_snapshot.updated_at = now` suppresses auto-probe. Captured in Chromium `151.0.7922.34` (`1440x1000 @2x`) to scratch `preview-dark.png`, `preview-light.png`, `preview-dark-focus.png`, `preview-light-focus.png`.

Global assertions (identical in dark and light modes):
- 0 console errors, 0 console warnings, 0 uncaught page errors, 0 `/api/` `fetch`/`xhr` calls, 0 failed responses/requests.
- `documentElement.scrollWidth === clientWidth === 1440`; `overflowCount === 0` on every row.
- Localized tooltips resolved from real `en` bundle: `A $` -> `Account billed`, `U $` -> `User billed`.
- Keyboard `Tab` focuses `[data-test="mistral-quota-probe"]` with `:focus-visible = true` and visible focus outline in both themes.

Per-row measurements (identical dark and light):

| # | Scenario | `A $` | `U $` | `req` | tok | tiers | probe | cell | `-` | Values |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Official, 2 tiers, screenshot stats | 1 | 1 | 1 | 1 | 2 | 1 | yes | 0 | `949 req`, `122.2M`, `A $45.07`, `U $45.07` above `Vibe`/`API` bars |
| 2 | Official, 2 tiers, zero stats | 1 | 1 | 1 | 1 | 2 | 1 | yes | 0 | `0 req`, `0`, `A $0.00`, `U $0.00` |
| 3 | Official PAYG, 0 tiers | 1 | 1 | 1 | 1 | 0 | 1 | yes | 0 | `18 req`, `340.0K`, `A $1.24`, `U $1.49` + Probe |
| 4 | Official, loading skeleton | 0 | 0 | 0 | 0 | 2 | 1 | yes | 0 | 3-bar pulse skeleton above bars |
| 5 | Official + `extra.quota_script` | **1** | **1** | 1 | 1 | 2 | 1 | yes | 0 | `42 req`, `1.5M`, `A $3.20`, `U $3.20` (deduplication verified) |
| 6 | Relay (`relay.example.com`) | 1 | 1 | 1 | 1 | 0 | 0 | no | 0 | `7 req`, `88.0K`, `A $0.61`, `U $0.61` |
| 7 | Official, `todayStats=null`, not loading | 0 | 0 | 0 | 0 | 2 | 1 | yes | 1 | Accepted trailing `-` from outer `A:AccountUsageCell.vue:803-806` |

Temporary Vite preview server shut down cleanly (`lsof -iTCP:5199` empty, `curl` exit 7).
