# Design: Sub2API v0.2.26 Adaptation

References: [prd.md](prd.md), [audit](research/v0-2-26-upstream-and-patch-audit.md).

## Boundaries

| Area | Change | Owner |
| --- | --- | --- |
| `plugins/sub2api-quota-extension/patches/quota-extension.patch` | Rebase 5 hunks in 4 files; reuse native refresh bindings | Quota submodule |
| `plugins/sub2api-quota-extension/tests/*` | Extend existing tests for C1 / C2; fix compile breaks | Quota submodule |
| `plugins/codex-candy-eval/tests/native_inspection_fixture.py:48-51` | Version strings | Codex submodule |
| 5 × `.github/workflows/build.yml:11` | `default: v0.2.26` | Root + 4 submodules |
| Root `README.md`, template `README.md:17` | Version strings | Root, template submodule |
| 6 × `.trellis/spec/backend/*.md` | Baseline after gates pass | Root |

Codex and Gemini patch files, the shared build kit, and `scripts/build.py` do not change.

## Rebase Contracts

### Provider wiring (`8decae97` merge)

Upstream owns the `opsService` dependency. Quota appends its two dependencies after it:

```go
// backend/internal/service/wire.go
func ProvideAccountUsageService(..., opsService *OpsService, httpUpstream HTTPUpstream, cfg *config.Config) *AccountUsageService
// keep upstream: if opsService != nil { svc.opsMonitoring = ... }
// add quota:     svc.upstreamHTTP = httpUpstream; svc.upstreamConfig = cfg

// backend/cmd/server/wire_gen.go
..., openAIGatewayService, opsService, httpUpstream, configConfig)
```

`NewAccountUsageService` keeps its signature. The production provider owns the extra injected dependencies (`api-key-quota.md:33`).

### Imports

`account_usage_service.go` keeps upstream `sort` and adds `net/url` and `internal/config` in gofmt order.

### Refresh key (`cc2a2616` merge + C2 fix)

`accountUsageRefresh.ts` input type: upstream already has `credentials`. Quota adds only `proxy_id`. Inside the builder, hoist the native `credentials` / `extra` bindings (`?? {}` defaults) above the API-key branch. The API-key branch then reads them instead of declaring duplicates.

The API-key branch currently returns early, which hides the native Gemini inputs (`last_used_at`, session window, `oauth_type`, `project_id`, `tier_id`). For `platform === 'gemini' && !hasQuotaScript(account)`, add the native Gemini snapshot to the API-key snapshot. Build it from the same expression the native branch uses, so a future upstream input is not hidden again. Do not copy a second field list. Script accounts keep the current snapshot, because `last_used_at` changes with every request and would re-run the script. Keep every API-key snapshot field (patch lines 2639–2653), the native OAuth/setup-token branch, and each branch's return value. Stale-result rejection (`api-key-quota.md:254-255`) and passive native Claude/Gemini refreshes (`:266`) stay intact. The fix stays inside the patch-line-2630 hunk. Do not add a watcher or a cache.

### Tests

Extend the existing quota Vitest refresh-key test with the C2 cases, and an existing Go service test with one `ProvideAccountUsageService` assertion for C1. Keep all existing CAS, locked-merge, memoization, and non-quota pause tests unchanged.

## Rejected Alternatives

Each entry in the audit's false-simplification table stays rejected. The contracts differ, and the specs require the plugin behavior. No new abstraction is added.

## Compatibility and Rollback

- The patch targets `v0.2.26` only. The workflow default and the argument-free local build both resolve `v0.2.26`.
- Rollback: revert the submodule commits and the root gitlinks. No data migration or runtime state change.
