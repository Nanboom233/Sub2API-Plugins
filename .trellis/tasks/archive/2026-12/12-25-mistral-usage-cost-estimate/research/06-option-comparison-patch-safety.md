# 06 · Selected architecture and patch safety (`showUsageWindows = false`)

Citation conventions match files 01/05 (`S:` standalone Mistral-only, `A:` combined all-plugins, `P:` patch text), both at upstream `v0.2.32` (`998890b2d8841464191cea06a297b27d39adb2f6`).

Build toolchain invariant (`scripts/build.py:84-91`): patches apply in sorted plugin path order with `git apply --binary` (no `--3way`, no fuzz). All six `sub2api-mistral-provider` patches land before `sub2api-quota-extension/patches/quota-extension.patch`, so `0006-admin-ui.patch` must leave every `quota-extension.patch` hunk's context lines contiguous and intact.

## 1. `quota-extension.patch` hunk map in `AccountUsageCell.vue`

`P:sub2api-quota-extension/patches/quota-extension.patch:2267-2807` contains 27 hunks in `AccountUsageCell.vue`. The boundary hunks constraining Mistral edits are:

| Patch line | `@@` header | Boundary effect |
| --- | --- | --- |
| **2282** | `@@ -516,7 +520,7 @@` | Adds `showUsageWindows &&` to multi-protocol branch (`A:528`) |
| **2291** | `@@ -524,6 +528,7 @@` | Adds `:hide-empty-placeholder` on CN-branch `OllamaCloudUsageCell` |
| **2299** | `@@ -544,7 +549,7 @@` | Updates CN fallback `-` guard |
| **2308** | `@@ -554,7 +559,7 @@` | Adds `showUsageWindows &&` to Gemini branch |
| **2336** | `@@ -681,36 +686,32 @@` | Restructures `<div ref="rootRef" v-else>` into `<div v-if="showCommonKeySection" class="space-y-1">`; last context line is `<OpenCodeGoUsageCell ... />` (`S:722`) |
| **2383** | `@@ -770,9 +771,31 @@` | First context line is `color="purple"` (`S:776`); inserts `quota_script`/`UpstreamQuotaUsage` blocks and **deletes verbatim** the outer `-` guard at `S:781` (patch line 2411), replacing it with `A:804` |
| **2466** | `@@ -889,6 +927,12 @@` | Adds `shouldFetchUsage` early returns; leading context begins at the closing `})` of `showUsageWindows` (`S:897`) |
| **2720** | `@@ -1750,6 +1862,14 @@` | Adds `hasScriptOrLocalVisible` and `showCommonKeySection` after `hasApiKeyQuota` |

Standalone tail (`S:695-795`) vs combined tail (`A:780-835`):
- `S:723-775` (covering `todayStats` pills `S:724-747`, `todayStatsLoading` skeleton `S:748-755`, and `1d`/`7d`/`total` quota bars up to `S:775`) lies completely outside every `quota-extension.patch` hunk.
- `S:781` (`!todayStats && !todayStatsLoading && !hasApiKeyQuota && !account.ollama_cloud_usage && !account.opencode_go_usage?.eligible`) becomes `A:804` (`!showUsageWindows && !hasScriptOrLocalVisible && !hasUpstreamUsage && !account.ollama_cloud_usage && !account.opencode_go_usage?.eligible`). `0006-admin-ui.patch` must never modify `S:781`.

## 2. `showUsageWindows` audit and zero-traffic guarantee

`showUsageWindows` is strictly local to `AccountUsageCell.vue` (`grep -rn showUsageWindows frontend/src | grep -v AccountUsageCell.vue` is empty):
- `S:`: lines `2`, `883`.
- `A:`: lines `5`, `528`, `568`, `705`, `712`, `720`, `804`, `921`, `1878`.

Network fetch invariance:
- `shouldFetchUsage` (`A:937-963`) and `accountSupportsBatchUsage` (`A:AccountsView.vue:811-822`) do not read `showUsageWindows`. For Mistral without `quota_script`, `usesQuotaScript` is false and `!isMultiProtocolApiKeyPlatform('mistral')` is false (`credentialsBuilder.ts:363-366`, `platformCatalog.builtin.json:314-326`), so both return `false` for both official and relay Mistral accounts.
- `refreshTodayStatsBatch` (`A:AccountsView.vue:954-996`) already fetches all visible account IDs and passes `:today-stats` (`:331`).

## 3. Patch-safety bounds for the selected 3-hunk edit

In `frontend/src/components/account/AccountUsageCell.vue` (against post-`0005` baseline):
1. **Omit old CN-branch mount** (previously `S:548`, `P:0006-admin-ui.patch:123`): becomes unreachable dead code once `showUsageWindows` returns `false`.
2. **Insert `<MistralQuotaCell v-if="account.platform === 'mistral' && cnQuotaCellVisible" :account="account" />`** after the `todayStatsLoading` skeleton (`S:755`) and before `<!-- API Key accounts with quota limits: show progress bars -->` (`S:757`).
   - Falls inside the conflict-free `S:723-775` window between `quota-extension` hunks 2336 and 2383.
   - Preserves native top-to-bottom order (stats row above Vibe/API bars).
   - **Must use plain `v-if`**, never `v-else-if` (a `v-else-if` after `v-else-if="todayStatsLoading"` would chain onto the stats/loading conditional and disappear whenever `todayStats` is present or loading).
3. **Keep `import MistralQuotaCell from './MistralQuotaCell.vue'`** (`S:807`).
4. **Add Mistral early return inside `showUsageWindows`** (`if (props.account.platform === 'mistral' && props.account.type === 'apikey') return false`) right after `ollama_cloud` (`S:889`), strictly above closing `})` so `quota-extension` hunk 2466 remains intact.
5. **Forbidden edit zones**: never insert inside hunk 2336 (`S:681-722`), never edit `S:776-786` / `S:781` (hunk 2383).

## 4. Five Mistral states across `S:` and `A:`

| # | State | `S:` (standalone) | `A:` (combined) |
| --- | --- | --- | --- |
| 1 | Official, 1–2 tiers, `todayStats` (real or zero), no script | `todayStats` row -> `MistralQuotaCell` bars + Probe button; no `-` | `showCommonKeySection = true` -> `todayStats` row -> `MistralQuotaCell` bars + Probe button; no `-` |
| 2 | Official PAYG (`initial_budget == 0`, 0 tiers) + `todayStats` | `todayStats` row -> `MistralQuotaCell` Probe button only | Same; stats row remains visible with 0 tier bars |
| 3 | Official, `todayStats = null`, `todayStatsLoading = false` | `MistralQuotaCell` + one trailing `-` from `S:781` | `MistralQuotaCell` + one trailing `-` from `A:804` (accepted limit; `S:781` owned by `quota-extension` hunk 2383) |
| 4 | Official **with** `extra.quota_script` | Script ignored in standalone; same as #1/#2 | `A:528` skipped (`showUsageWindows = false`); `showCommonKeySection` renders **one** `todayStats` row -> `MistralQuotaCell` -> script block |
| 5 | Relay host (`!cnQuotaCellVisible`) | `todayStats` row without `MistralQuotaCell`; `-` if `todayStats` null | Same; CN fallback `A:554-564` skipped |

## 5. Precedent (`OllamaCloudUsageCell`) and test surface

- Upstream already routes `ollama_cloud` API-key accounts via `showUsageWindows = false` (`A:AccountUsageCell.vue:925-928`) specifically so they render in the native API-key common section with the `today-stats` row (`A:712-756`).
- Unlike `OllamaCloudUsageCell.vue:84,95-96` (whose `hideEmptyPlaceholder` suppresses its own inner `-`), `MistralQuotaCell` takes its `v-if="visible"` branch in state #3 and does not print an inner `-`; the state #3 trailing `-` originates solely from outer `S:781` / `A:804`.
- Existing test `plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts:657-675` verifies official (`MistralQuotaCell` mounted, `CNProviderQuotaCell` absent), relay without `todayStats` (`MistralQuotaCell` absent, text contains `-`), and `kimi` (`CNProviderQuotaCell` mounted, `MistralQuotaCell` absent). All three continue to pass under the selected route, and Stage 2 extends the suite with explicit `todayStats`, PAYG, loading, relay-with-stats, and `quota_script` non-duplication assertions.
- `plugins/sub2api-quota-extension/tests/` (10 files) contains zero `mistral` or `showCommonKeySection` references.
