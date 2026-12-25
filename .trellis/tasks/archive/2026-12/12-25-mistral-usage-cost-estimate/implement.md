# Implementation Plan: Mistral Account Usage Native Cost Estimate Display

## Ordered Execution Checklist

1. **Stage isolated upstream `v0.2.32` scratch tree in `/tmp`**
   - Clone upstream Sub2API at active tag `v0.2.32` into a temporary directory under `/tmp` (never inside the repository root).
   - Apply `plugins/sub2api-mistral-provider/patches/0001-platform-catalog.patch` through `0005-quota-account-policy.patch` with `git apply --binary` and create a temporary local base commit (`-c commit.gpgsign=false`) in the scratch tree.
   - Apply existing `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` with `git apply --binary`.

2. **Apply the frozen 3-hunk edit to `frontend/src/components/account/AccountUsageCell.vue` in the scratch tree**
   - Remove the CN-branch `<MistralQuotaCell v-else-if="account.platform === 'mistral' && cnQuotaCellVisible" :account="account" />` line.
   - Insert `<MistralQuotaCell v-if="account.platform === 'mistral' && cnQuotaCellVisible" :account="account" />` (plain `v-if`) after the `todayStatsLoading` skeleton and before `<!-- API Key accounts with quota limits: show progress bars -->`.
   - Keep `import MistralQuotaCell from './MistralQuotaCell.vue'`.
   - Insert the Mistral early return (`if (props.account.platform === 'mistral' && props.account.type === 'apikey') return false`) with concise Chinese comment inside `showUsageWindows` right after the `ollama_cloud` early return.
   - Do not modify any other file in the scratch tree.

3. **Update ONLY the `AccountUsageCell.vue` section in `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch`**
   - From the scratch tree against the post-`0005` base commit, generate ONLY the single-file `-U3` LF diff:
     `git diff -U3 -- frontend/src/components/account/AccountUsageCell.vue`
   - Replace ONLY the `diff --git a/frontend/src/components/account/AccountUsageCell.vue` section (up to the next `diff --git ` header) inside `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch`, leaving all 35 other file sections byte-identical.
   - Verify via `git -C plugins/sub2api-mistral-provider diff -- patches/0006-admin-ui.patch` that ZERO lines outside the `AccountUsageCell.vue` section changed.
   - Verify `git apply --check --binary`, `git apply --binary`, and `git diff --check` on fresh upstream `v0.2.32` clones for standalone (Mistral `0001..0006`), combined build order (`16/16`), and reverse combined order (`quota-extension` first, `16/16`).

4. **Extend unit tests in `plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts`**
   - Keep existing tests and `withWrapper` unmount discipline intact.
   - Add observable test cases covering:
     1. Official Mistral + `todayStats` (`949`, `122200000`, `45.07`, `45.07`) -> 4 pills rendered above `[data-test="mistral-quota"]`, `A $` / `U $` tooltips match `usage.accountBilled` / `usage.userBilled`.
     2. Official Mistral + zero `todayStats` -> `0 req`, `0`, `A $0.00`, `U $0.00`.
     3. Official Mistral PAYG (`initial_budget: 0`, 0 tiers) + distinct `cost`/`user_cost` -> 4 pills + `[data-test="mistral-quota-probe"]`, 0 tier bars.
     4. Official Mistral + `todayStats: null`, `todayStatsLoading: true` -> `.animate-pulse` skeleton + `MistralQuotaCell`.
     5. Relay Mistral (`https://relay.example.com/v1`) + `todayStats` -> 4 pills without `MistralQuotaCell`; relay without `todayStats` -> `-`.
     6. Official Mistral + `extra.quota_script` + `todayStats` -> exactly one `A $` and one `U $` pill (non-duplication in combined build).
     7. Non-Mistral `kimi` account -> mounts `CNProviderQuotaCell` without `MistralQuotaCell`.

5. **Run verification and cleanup scratch**
   - Run standalone patch + Vitest + `vue-tsc -b` check on a clean `/tmp` clone (confirming standalone compatibility without `sub2api-quota-extension`).
   - Run the mandatory repository build and test gate:
     ```bash
     python3 scripts/build.py
     ```
     (verifying `check:i18n`, `vue-tsc -b`, `vite build`, all Vitest suites including `test_mistral_account_ui.test.ts` and `test_usage_cell.test.ts`, Go vet, Go unit suites, binary builds, and common tests).
   - Remove temporary scratch clone directories created during Stage 2 under `/tmp`.

## Review Gates and Rollback Points

- **Gate 1 (Stage 1 pre-implementation)**: Independent read-only review of `prd.md`, `design.md`, `implement.md`, `research/`, and `implement.jsonl`/`check.jsonl` via external `codex` (`gpt-6.1-sol`, effort `xhigh`), followed by user approval before `task.py start`.
- **Gate 2 (Stage 2 code & structure)**: Independent read-only review after implementation joins, checking modified-line diff, standalone + combined patch safety, catalog compliance, and recorded independent build/test verification.
- **Gate 3 (Stage 3 fresh final audit)**: Fresh zero-context full-scope review before commit/archive.
- **Rollback point**: Only two files inside `plugins/sub2api-mistral-provider` (`patches/0006-admin-ui.patch` and `tests/test_mistral_account_ui.test.ts`) are modified; rollback is reverting those two files inside the submodule with zero database, migration, or cross-plugin state impact.
