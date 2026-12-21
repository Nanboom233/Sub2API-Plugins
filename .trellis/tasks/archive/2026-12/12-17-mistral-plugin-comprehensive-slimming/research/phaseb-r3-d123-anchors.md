# Research: Phase B round 3 repair anchors & owner-approved slimming disposition

- Query: Verify primary-source anchors for Gate 2 Round 2 findings D1–D6.
- Scope: Internal patches and tests, with public Sub2API v0.2.30 (`bbdd6de93857a7c3c1a678488f9a963ba4406896`).
- Date: 2026-12-21.
- Owner-approved disposition (2026-12-21):
  - **Fix (real defect / comment accuracy / 1-line style)**: D2 (mobile offscreen `pendingAutoLoad` move to `loadUsage` + viewport regression tests), D4 (`ollama_quota` in Go & TS `Source` comments), D6 (braces on rewritten `AccountUsageCell.vue:1352`), plus removing the synthetic test-only bare-`*sql.DB` `r.client == nil` case from `test_account_repo_quota_test.go`.
  - **Rejected as redundant (production code untouched)**: D1 speculative `BeginTx` branch for test-only `r.client == nil`, D3 5-return closure-thunk signature on `fetchShared`/`fetchUncached`, and D5 splitting idiomatic `try/catch/finally` in `AccountUsageCell.vue`.

## D1 primary anchor (production callers always supply non-nil Ent client)

- Upstream production path: `U:server/routes/admin.go:408` -> `U:handler/admin/account_handler.go:1785` -> `U:service/admin_account.go:1684-1694` always uses live Ent client (`r.client != nil`).
- Upstream integration tests: `U:repository/proxy_repeated_expiry_integration_test.go:61-62` and `U:repository/proxy_restore_probe_integration_test.go:16-17,50-51` always construct a bound Ent client with a caller-owned transaction.
- `C:repository/account_repo.go:112-127` (`newAccountRepositoryWithSQL`) is package-private. Only QE `tests/test_account_repo_quota_test.go:477-531` passed `client: nil` with a bare `*sql.DB`.
- Resolution: Keep production `RevertProxyFallback` unchanged (zero speculative `BeginTx` branch; M5 hunk at `C:account_repo.go:4662-4671` untouched) and remove the synthetic bare-`*sql.DB` `client: nil` case from `test_account_repo_quota_test.go`, retaining all real production Ent-client owned-tx, context-tx, bound-tx, no-op, clean-row, outbox-order, and rollback checks.

## D2 primary anchor (deferred script vs native Gemini loads)

- `C:AccountUsageCell.vue:896-897` holds `pendingAutoLoad` and `pendingAutoLoadSource`; `requestAutoLoad` sets both at `:1753-1758`; `flushPendingAutoLoad` captures and clears them at `:1738-1748`.
- `usageRefreshKey` calls `loadUsage` immediately at `:1985-1999`, and `manualRefreshToken` calls it at `:2026-2045`.
- Resolution: Move `pendingAutoLoad.value = false` and `pendingAutoLoadSource.value = undefined` from `flushPendingAutoLoad` to the top of `loadUsage` (before early returns), keeping `const source = pendingAutoLoadSource.value` captured before calling `loadUsage` in `flushPendingAutoLoad`. Zero net production lines. `pendingGeminiNativeAutoLoad` (`:876`, `:1696-1702`, `:1738-1741`) stays independent.
- Extend `plugins/sub2api-quota-extension/tests/test_usage_cell.test.ts:540-559` through viewport entry for both save and manual refresh, covering pending and rejected requests and counting script vs native Gemini passive calls separately.

## D3 primary anchor (monitor fetcher signature kept clean)

- `C:service/channel_monitor_quota_fetcher.go:131-142,163,201,270-275,633-639` keeps clean `preloaded ...*Account` on `fetchShared` and `fetchUncached` (preserving `U:channel_monitor_quota_fetcher_test.go:609,630,779`) and passes `(mode, allowAPIFallback)` from `fetchUncached` into `fetchMistralQuota`.
- Outbound validation (`mistralValidatedBillingTargets`) and fresh pre-publication reload remain separate checks.
- Resolution: Production code untouched (avoiding contorted 5-return closure thunks for sub-microsecond in-memory checks on a minute-level poll); contract text synced to match actual behavior.

## D4, D5, and D6 primary anchors

- **D4**: `C:domain/channel_monitor_quota.go:46-50` and `C:api/admin/channelMonitor.ts:50-53` omit `ollama_quota` emitted at `channel_monitor_quota_fetcher.go:515-544`. Add `ollama_quota` to both lists.
- **D5**: `C:AccountUsageCell.vue:1673-1722` retains standard idiomatic `try/catch/finally` with `isCurrent()` (unchanged; avoids duplicating `loading.value = false` or adding mutable locals).
- **D6**: `C:AccountUsageCell.vue:1352` (`if (!nativeInfo) return []`) updated to braced form (`if (!nativeInfo) { return [] }`).
