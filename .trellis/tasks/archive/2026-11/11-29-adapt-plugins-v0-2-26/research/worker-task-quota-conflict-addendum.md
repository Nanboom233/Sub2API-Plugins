# Addendum for worker task 2: implicit-dependency checklist (from chief's independent patch inventory)

Make sure your conflict report explicitly answers each item below for v0.2.25..v0.2.26 (verdict + evidence):

1. Write paths: any new or changed repo/service write path (UpdateStatus, UpdateCredentials, SetTempUnschedulable,
   UpdateExtra callers, OAuth/usage updaters, import/clone/batch create) that replaces `extra` wholesale, drops
   `quota_script` / `apikey_quota_*` / `apikey_usage_unsupported_identity`, or bypasses `lockAndMergeAccountProbeExtra`.
   Any change to that function's SELECT column list, `identity_unchanged` logic, or `updateLockedAccount` temp-unschedulable writes.
2. Scheduler: changes to how scheduler consults `IsQuotaExceeded()`, `temp_unschedulable_until`,
   `EvaluateAccountSchedulingThreshold` (the `winner == nil` fallback), `pickLatestResetSchedulingCandidate`,
   `schedulingPercentValue`, `parseSchedulingResetAt`, `parseExtraFloat64`, `filterSchedulerExtra`, scheduler snapshot
   sync (`enqueueSchedulerOutbox`, `syncSchedulerAccountSnapshotDetached`). Any new upstream pause reason, or code that
   clears/overwrites `temp_unschedulable_reason` regardless of prefix `apikey_quota_`.
3. Admin CRUD: new account create/import/clone/bulk paths outside CreateAccount/UpdateAccount/UpdateAccountExtra/
   BulkUpdateAccounts/duplicateAccountExtra; bulk Platform/Type changes or a new ClearProxy-style flag that changes
   identity without clearing quota keys; new credential keys that affect routing/auth but are missing from
   `upstreamBillingProbeCredentialKeys` (adaptive URLs, auth modes, protocol fields).
4. Billing probe: `updateSnapshot` extra preservation, `persistProbeFailure` reason literals, `UpstreamBillingProbeStatusUnsupported`,
   `IsUpstreamBillingProbeIdentity`, `upstreamBillingProbeTargetIsOfficialAPI`, `RunDue` / `probeAccountWithMode` changes.
5. Usage service: `GetUsage` / `GetBatchUsage` / `getUsageForAccount` dispatch order changes, new platforms handled
   before the quota branch, `forceProbe` semantics, response DTO stripping of `one_day` / `quota_total` / `balance` / `balance_unit`,
   interaction with new `WindowStats.UpstreamErrors` and `opsMonitoring`.
6. HTTP: `GetHeaderOverrides` / `ApplyHeaderOverrides`, `SensitiveCredentialKeys`, `HTTPUpstream.DoWithTLS`,
   `WithHTTPUpstreamRedirectsDisabled`, `WithHTTPUpstreamProfile`, TLS profile resolution, probe timeout/body limits, URL allowlist.
7. Frontend: whether `updated_at` now bumps on background probes or stops bumping on credential saves (refresh loop /
   stale cache risk); `AccountsView.vue` batch flow (`flushQueuedUsageBatch`, `refreshKeys`, `usageBatchRequestTokenByAccountId`),
   `AccountUsageCell.vue` `_usageCache` / `enqueueUsageRequest` / `isBatchManaged` / watcher; `isMultiProtocolApiKeyPlatform`;
   Create/Edit modal refs used by the patch (`antigravityAccountType`, `apiProtocol`, `adaptiveBaseUrls`, `billingBaseUrl`,
   `defaultBaseUrl`, `editApiKey`, `form.proxy_id`, `updatePayload.extra`); `UsageProgressBar` `shouldShowResetTime` /
   `formatResetTime` and i18n key `dashboard.platformQuota.resetsAt`.
