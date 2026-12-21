# Research: Phase B Gate 2 Round 2 Repair Evidence

- Query: Ground the F1–F10 repairs in the pinned source and plugin tests.
- Scope: Internal source, patches, tests, and the approved Phase B contract.
- Date: 2026-12-21
- Disposition: All 3 contract conflicts listed below are explicitly resolved in the revised authoritative Round 2 contract (`research/followup-dataflow-and-design.md`), pending explicit user approval before Round 2 execution.

## Findings

### Historical Round 1 -> Round 2 decision log and evidence limits

The 3 historical Round 1 contract conflicts below are resolved in `research/followup-dataflow-and-design.md` (with ONLY the 2 unchanged upstream `proxy_repo_upstream_billing_probe_test.go` mocks remaining as an explicit documented exception for user approval):

1. Historical R1 Flow B3 required pre-update/pre-reversal cleanup and `accountTransactionScope`; revised R2 uses single-`UPDATE` atomic `UpdateCredentials` and locked post-reversal `RevertProxyFallback` via `&accountRepository{sql: exec}`.
2. Flow B3 retains separate Mistral, host, and Quota proxy operations to preserve `R3` zero cross-plugin coupling; the 2 unchanged upstream ordered mocks (`proxy_repo_upstream_billing_probe_test.go:26-39,66-78`) are documented openly as a known upstream-test exception pending user approval.
3. Historical R1 R12 copied caller `Accept`; revised R2 skips the caller copy loop entirely on official OpenAI API keys because streaming `Accept: text/event-stream` is always set unconditionally.

I extracted the pinned upstream archive for commit `bbdd6de93857a7c3c1a678488f9a963ba4406896`. I processed the 16 patches in `scripts/build.py:65` order with the system `patch` tool. All textual hunks applied with zero fuzz. This is not a complete 16-patch composition: `patch` skipped the binary hunks in CC patches 0002 and 0003. The resulting tree lacks `shared_detector.bin` and `texmath.js`.

The role forbids Git operations. I therefore did not run `git apply` or the builder. I did not run Go commands. On the text-composed tree, `patch -C -R -F0` passed separately for the current M5 and QE patches. This checks their current reverse hunks only. It does not validate a revised patch, both forward orders, both reverse sequences, or the missing binary assets.

The previous Gate 2 report records successful current-patch matrices in both orders. That evidence applies to the current patches, not to these proposed changes. The coordinator must require the full matrix for the eventual candidate.

Path key: `repository/`, `service/`, `handler/`, and `domain/` start at `backend/internal/` in the text-composed tree. Frontend paths start at `frontend/src/`. Plugin test paths start at `plugins/` in this repository. These line numbers describe the current candidate, not a proposed edit.

### F1, F2, F7: Credential updates and proxy reversal

`repository/account_repo.go:961` starts the credential transaction. The extra Quota update runs at `:984` before the host update at `:991`. Its dirty-state filter at `:107` can match no rows. It then locks no clean account before the host changes credentials. A probe can write old-identity state in that gap.

Keep one `UPDATE accounts` with `$1` as credential JSON and `$2` as the account ID. Keep the existing OpenCode, Ollama, Mistral, and generic CASE branches in their present order. Wrap the whole existing CASE and subtract a conditional Quota key array:

```sql
extra = (CASE ... END) - CASE
  WHEN type = 'apikey' AND credentials IS DISTINCT FROM $1::jsonb
    THEN managed_quota_keys
  ELSE ARRAY[]::text[]
END
```

Add both pause-column CASE expressions to the same statement. Each clears its column only when credentials changed, the row is an API key, and the literal 13-character Quota prefix matches. Otherwise each returns its previous column. PostgreSQL evaluates these update expressions from the old row. Keep `updated_at`, the affected-row check, outbox, and transaction behavior at `account_repo.go:1062`.

For unchanged credentials or OAuth, the existing `ELSE extra` can remain SQL NULL. Subtracting an empty array leaves that NULL. Do not add an unconditional `COALESCE` around the whole CASE. For changed API-key credentials, the existing relevant branches normalize `extra` as they already do. Test SQL NULL, unchanged credentials, OAuth, unrelated JSON, unrelated pauses, and the wildcard trap.

The M5 branch occupies `account_repo.go:1053-1056`. Its trailing unchanged context ends at `:1059`. The proposed closing CASE edit is at `:1061`, two lines after that context. The opening CASE edit at `:995` is 58 lines before the M5 branch. Preserve the generic branch text and three-line patch context. This separation is a design observation, not a revised-patch composition result.

I tested the nine cited SQL-mock regular expressions against an in-memory SQL sketch. All nine matched. The sketch retained the source CASE order and the two argument positions. It substituted representative values for interpolated Go constants and helper output. This is a regex check, not execution of the Go tests or the final SQL. The cited expectations are `account_repo_opencode_go_usage_test.go:221`, `:242`, `:263`, and `:463`, `account_repo_ollama_cloud_usage_test.go:271`, `:313`, and `:416`, and `account_repo_upstream_billing_probe_update_test.go:370` and `:460`. Keep their outbox and rollback expectations.

The managed-key source is `service/account_upstream_quota.go:19-31,51-54`. The host tests require exactly two SQL arguments. A third bound array argument would fail those tests. `pq.Array` can serialize the authoritative key slice without calling the Mistral helper. If the expression embeds that value in SQL, it must also quote the SQL literal correctly. This path still needs a concrete implementation and a database test.

For fallback reversal, use the caller transaction from `dbent.TxFromContext` when present. Otherwise start a transaction before the lock. Run this query on that transaction:

```sql
SELECT proxy_id IS DISTINCT FROM proxy_fallback_origin_id
FROM accounts
WHERE id = $1 AND proxy_fallback_origin_id IS NOT NULL AND deleted_at IS NULL
FOR UPDATE
```

Close the row result before the next query. Map no row to `ErrAccountNotInFallback`. Pass the same executor directly to the inner reversal. If the selected Boolean is true, run Quota cleanup on that locked account after the reversal. Do not reuse the old cleanup predicate at `account_repo.go:4655-4659`: the reversal has already cleared `proxy_fallback_origin_id`. Scope the later cleanup by account ID, live row, API-key type, and Quota dirty state.

The M5 update remains at `account_repo.go:4713-4721`. It runs before the later Quota cleanup and preserves its own predicate. Replace the repository copy at `:4676` and the scheduler-cache assignment at `:4689` with the transaction executor. The existing `sqlExecutor` interface has no `Begin` method (`repository/group_repo.go:22`). Preserve supported construction and transaction paths rather than assuming an arbitrary executor can start a transaction.

The upstream integration fixture also supplies an existing transaction through the repository constructor. It does not require a transaction in the context (`repository/proxy_restore_probe_integration_test.go:16-17,50-51`). Preserve the `dbent.ErrTxStarted` path and run the lock on the already transaction-bound executor. Do not assume that `TxFromContext` identifies every caller-owned transaction.

The outbox remains best effort. For a caller-owned transaction, use its executor and do not commit it. For a method-owned transaction, complete both updates and commit before the existing outer best-effort notification. Verify failure, no-fallback, same-proxy, caller rollback, and clean-row interleaving paths. The exact revised M5/QE forward and reverse matrix remains unverified.

### F2, F7: Proxy cleanup ownership

The Mistral query is at `repository/proxy_repo.go:228-259`. The host query is at `:284-306`. Quota runs at `:325-354`, after the host closes its rows at `:322`. The host query's SET starts at `:286` and its last JSON subtraction is at `:289`, three lines later. Its dirty-state OR begins at `:293` and closes at `:303`.

M5 and QE each must include rows that only their own owner marks dirty. Adding both owners to the host statement needs two SET transformations and two independent additions to the host dirty predicate. The adjacent SET anchors make standard three-line patch context sensitive to the chosen edits. The owner-order contract independently forbids this merged operation. No candidate merged patches were made or tested here, so collision or feasibility is not proved.

With the current contract, retain Mistral before host and Quota after host row closure, documenting the two unchanged host SQL-mock expectations at `proxy_repo_upstream_billing_probe_test.go:26-39,66-78` as a known upstream-test exception pending user approval. Do not claim that a plugin-only test resolves that conflict.

Use one Quota-owned SQL expression for removal and pause cleanup. Bind `pq.Array(accountIDs)` directly at the switched-proxy call. Combine its NULL and non-NULL target branches at `proxy_repo.go:929-975` with `proxy_id IS NOT DISTINCT FROM $2`. Preserve the guard for an unchanged target at `:921` and a typed NULL parameter. Keep one ID deduplication owner: `:330` and `:377` currently both deduplicate.

Mistral repeats its update body at `proxy_repo.go:228-239` and `:262-275`. Share the Mistral-owned SET and WHERE expression. Keep separate `QueryContext ... RETURNING` and `ExecContext` result handling. Close returned rows before the next statement. Do not reference either plugin from the other.

### F3, F4, F8: Mistral observations and monitor freshness

Use one pure validation helper that returns the parsed mode, fallback value, and validation error. Check account kind, key, settings, and official HTTPS host there. Keep the frozen `mistralOfficialAccountEligible(*Account) bool` as a thin Boolean caller. `mistralValidatedBillingTargets` must still apply `cnValidateProbeURL` to both real targets. See `service/mistral_usage.go:45-81` and `service/mistral.go:161-187`.

Build one `MistralQuotaSnapshot` after both endpoint calls join. Store both known status codes before handling a peer deadline or a save failure. Decode successful JSON into pointers to anonymous structs, or check for an object token. Set each parse flag only for a non-nil JSON object. `{}` remains a parsed object. Bare `null`, arrays, malformed JSON, and empty bodies do not.

The current early timeout return at `mistral_usage.go:233` and save error return at `:362` lose the observation. The singleflight caller also drops `flightResult.Val` when `Err` is non-nil at `cn_provider_quota_service.go:125-142`. Preserve the partial result alongside its error through that boundary. In the worker, inspect its status observation before returning the error. Leave `Persisted` false when the write did not complete. Preserve the current successful partial write for a parsed budget with subscription 429.

In `fetchMistralQuota`, inspect a returned 401 or 403 before a peer timeout or save error. This keeps `CredentialInvalid` and the `failed` status. A 429, transport failure, invalid body, or missing wallet remains an `error`. Do not treat the partial result as a successful persisted snapshot. If the caller context ends before the shared flight returns, the caller cannot yet observe the peer status. Do not invent a status for that case.

Use `Fetch -> fetchShared -> fetchUncached` for production and the existing direct tests. Tests call `fetchShared(id)` at `channel_monitor_quota_fetcher_test.go:609,630` and `fetchUncached(ctx,id,now)` at `:779`. One possible shape uses an optional preloaded account argument that production actually supplies. Direct callers omit it and load normally. A missing preload must remain distinguishable from an omitted preload. Remove the separate bypass wrappers and use an explicit key for cache helpers.

At `channel_monitor_quota_fetcher.go:219-225`, replace the stale return after a failed final identity or eligibility check with an uncached `mistral_quota` failure. Preserve a known credential failure's precedence. Recheck cache inside the flight. Use the pure settings parser for `allow_api_fallback` and one stable invalid marker in the identity key. Do not place raw invalid values in the key.

Keep both worker maps initialized in the constructor at `cn_provider_balance_check_service.go:66-67`. Update or delete both under the same mutex. One locked pass over the deadline map can prune expired or inactive entries. Remove the duplicate initialization and orphan scan at `:312-317,338-342`. Remove the repeated `account != nil` test at `:364`. Keep the fresh-account reload and the second outbound policy check at `:362-371`.

Test each endpoint as the 401, 403, or 429 source while its peer times out. Test a 429 followed by a save error. Check `Persisted`, the worker's actual 15-minute deadline, monitor status, and both parse flags for `null` and `{}`. Also change fallback during a successful write and assert the returned snapshot, history status, and cache.

### F5: Decisions cancellation before dispatch

The last positive-path client check is before account selection at `handler/gemini_decisions_handler.go:217-221`. Account acquisition and the final profit gate follow at `:245-277`. The forward call is at `:288`. The request context retains cancellation through `prepareNonStreamDisconnectDrain` (`handler/gateway_nonstream_drain.go:44-53` and `service/nonstream_client_disconnect.go:30-41`).

Check `failoverClientGone(c)` after admission and account validation, immediately before the forward call. On cancellation, call the wrapped account release once and return. Deferred user-slot and inflight releases remain in force. `wrapReleaseOnDone` uses `sync.Once` at `handler/gateway_helper.go:188-200`. `failoverClientGone` sets 499 only if the writer is uncommitted (`handler/failover_loop.go:431-445`).

Also check the original context in `ForwardDecisions` before detaching it at `service/gemini_decisions_service.go:110` and again immediately before the outbound call at `:119`. Return the context error so the handler takes its existing cancellation path. A plain check has a scheduling gap before the send. A strict guarantee for cancellation at every possible instant requires a defined dispatch boundary and synchronization with cancellation. The proposed checks cover a deterministic cancellation before those checks, not an atomic send boundary.

Add a bounded barrier after slot admission and before dispatch for both native and bridge routes. Cancel there. Assert zero upstream calls, zero usage records, one release for every acquired slot, an uncommitted writer, and 499. Keep the existing in-flight drain and completed-response billing tests.

### F6, F8: Script display and state ownership

`AccountUsageCell.vue:785-792` passes the script label as a tooltip. It is not visible text. Restore `UpstreamQuotaUsage` to the Phase A contract: required `usage: AccountUsageInfo`, existing `showError`, and existing `balanceClass`. `QuotaScriptEditor.vue:79,105` needs the label and `show-error` behavior. Do not add props to that child.

Render the script label as text in the parent sibling block. Show it above a nonempty script result or error. Render the child only when usage exists. Render a transport error in the parent when usage is null. A pending script needs its own visible skeleton, included in the sibling visibility decision and dash suppression.

Keep native data, local statistics, and local quota bars independent. Keep zero balance visible.

The stale-value path crosses the parent boundary. `AccountsView.vue:920-939` deletes the cache and clears the error but keeps `usageBatchByAccountId`. The failure path at `:893-907` keeps that old usage. The child's watcher clears local state at `AccountUsageCell.vue:2035-2045`, but `syncManagedUsageState` copies the old prop at `:1653-1657`.

Reuse the child's existing `usageRefreshKey` watcher and the existing parent callback. The frontend state spec forbids another invalidation watcher (`.trellis/spec/frontend/state-management.md:79-82`). It also forbids a second batch key map. Do not add a callback option.

One candidate uses the `refreshKey` already stored in `usageBatchCache`. Compare it with the account's current key before a forced request invalidates the cache. Preserve that existing entry as expired metadata during same-key forced requests. Associate every non-null displayed batch value with its key at the existing state-setting boundary. This includes values received through `handleAccountUsageLoaded` at `AccountsView.vue:842-845`.

On a key mismatch, clear displayed usage and error before setting loading. Advance the existing request token before an old response can publish. A same-key manual refresh keeps the current displayed value. If a script is removed, the child must still call the existing parent callback for invalidation. The parent must handle that invalidation before its batch-eligibility return. This candidate needs tests for ordering and cache behavior.

Give the current transport error precedence over a previously settled script error. Keep the parent's request-token and current-key checks at `AccountsView.vue:872-878,896-902`. Test settled USD 17.00, script change, pending state, rejected refresh, and a late old response. Assert that neither the old balance nor the old script error returns. Also test script removal and an unchanged-key manual refresh.

Remove the unreachable `AccountQuotaInfo` branch and import at `AccountUsageCell.vue:710,817`. For Gemini, its non-third-party condition implies `showUsageWindows` at `:924-927`. Collapse the duplicate script visibility decisions at `:785-790,891-896`. Preserve the editor's own error display.

The native Gemini map at `:834` is instance-local despite its comment. Remove it and `lastGeminiNativeAccountId`. Keep the native result, error, loading, sequence, account, refresh-key, and unmount guards. Simplify `:1702-1727,1744,1987-1989,2059-2082`. `needsSeparateGeminiNativeUsage` already implies `shouldFetchUsage` at `:940-942,976-980`.

Remove unused autoload options at `:1769-1779` and repeated completion predicates. Remove the unread `extra` member from the `Pick` at `utils/accountUsageRefresh.ts:76-78`. Fix the affected indentation and unbraced exits.

### F8, F10: Headers, monitor text, and capture fixtures

For the official OpenAI API-key path, skip the dead caller `Accept` copy at `service/account_codex_eval_service.go:384-394` per revised R2 R12. Keep `text/event-stream`, the explicit account user agent at `:418-421`, and account overrides at `:426`. Preserve the nonofficial allowlist, OAuth and relay behavior, and payload.

`MonitorQuotaView.vue:52-54,156-159` applies both a 48-character text cut and CSS `truncate`. For `snapshot.source === 'mistral_quota'`, show the supplied full error with wrapping and word breaking. Keep the existing cut and CSS truncation for other sources. The backend already sanitizes and truncates messages at `service/channel_monitor_quota_fetcher.go:792-798` and `channel_monitor_checker.go:662-683`. The frontend cannot restore text the backend has removed.

The Codex capture exception is consistent with an `active` run that lacks `target`: `backend/internal/codexeval/web/app.js:161-172` reads `run.target.account_id` and `run.target.group_id`. A fixture for a running item must provide both fields and a matching account ID. Capture after the embedded app reaches the intended loading state and assert that no page error occurred.

The missing Row 3 error in the two account captures is not yet attributable to one fixture defect. The supplied capture directory contains images, not the batch responses or capture script. The parent reads `result.errors[String(accountID)]` at `AccountsView.vue:865-882`. A replacement capture must return the intended row ID and response shape. It must retain the current refresh token and key.

Wait for the error to render. Assert the visible row text before taking the image.

For the real `MonitorFiltersBar`, focus the provider `Select`, open it, use arrow keys, and press Enter on Mistral. Assert the committed selection, reload request, and filtered list. `MonitorFiltersBar.vue:20-25,101-115` and `Select.vue:3-20,49-85` define the path. A focused option alone is insufficient.

For `MonitorFormDialog`, submit valid create and edit forms and assert the respective API call, saved event, close, and visible result. Open edit again, press Escape, and assert dismissal without another save. The submit and close boundaries are `MonitorFormDialog.vue:2-8,207-218,844-885`.

### F9: Test and contract corrections

- `sub2api-mistral-provider/tests/test_mistral_service_test.go:72-91`: remove the unused reload callback or use it in a reload-failure test. Do not keep an unset hook.
- `test_mistral_service_test.go:920-942,960`: map the relay key explicitly or fail every unexpected authorization. The current default maps it to 101, so the 104 counter cannot detect a relay call.
- `test_mistral_service_test.go:969-985`: record times around the call and assert the 15-minute deadline. Keep identity-change and inactive-account pruning checks at `:995-1007`.
- `test_mistral_service_test.go:1050-1065,1209-1239,1253-1284`: use bounded channel waits and cleanup releases. Reset both endpoint statuses and bodies for every table case. Assert each specific failure reason. Add a fallback-only identity change with a successful writer.
- `sub2api-mistral-provider/tests/test_account_repo_mistral_quota_test.go:26-42,217-233` and `sub2api-quota-extension/tests/test_account_repo_quota_test.go:430-476`: share local setup where useful. Exercise the public transaction path, real returned-ID union, row closure, rollback, and outbox order. Do not manually append the desired union and call that integration evidence.
- `test_account_repo_quota_test.go:647-700`: update the plugin-owned credential expectations for the eventual atomic statement. Keep the unchanged host tests and their two-argument contract.
- `test_account_repo_quota_test.go:540-629`: update the fallback mock sequence for the row lock, reversal, and later cleanup. Keep caller-owned transaction and outbox checks.
- `gemini-decisions/tests/test_gemini_decisions_handler_test.go:1403-1497,1522,1575-1579,1608-1612,1644`: reduce the nine-value helper to scenario-local setup. Replace sleeps and unbounded receives with bounded transition signals. Keep the real interface methods at `:798-828,1204-1241`.
- `gemini-decisions/tests/test_gemini_decisions_service_test.go:502-534`: reduce the seven-value local helper without adding a named type. Retain distinct 429 policy cases.
- `codex-candy-eval/tests/test_embedded_url.test.ts:1,70-100`: keep the imported upstream suite and distinct opt-in, origin-escape, port, and windowless cases. Remove duplicate default assertions. The separate producer and sender tests cover different boundaries.
- `sub2api-quota-extension/tests/test_usage_cell.test.ts:225-246,316-321` and `tests/test_usage_batch.test.ts:150-195`: assert visible heading text, pending skeleton, zero balance, and transport error. Add the settled-old-value identity-change regression. Keep deferred replies and wrapper cleanup.
- `sub2api-quota-extension/tests/test_usage_batch.test.ts:15` mocks `proxies.getAll`, but `AccountsView.vue:637` calls `getAllWithCount`. Correct the mock name.
- `sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts:697-744`: replace the stub-only selector evidence with real keyboard selection and a committed filtered result. Keep the distinct no-budget cases at `:787-813`.
- Add `vibe` and `api` to the domain window list at `domain/channel_monitor_quota.go:17-26`. Add `mistral_quota` to its source list at `:44-47`. Make the same lists complete in `api/admin/channelMonitor.ts:32,52`, including the existing `monthly` value.
- Add Mistral to the provider comment at `views/admin/__tests__/ChannelMonitorView.grok.spec.ts:103-107`. Keep the approved count of 12. Update the flight-owner comment at `service/channel_monitor_quota_fetcher.go:192-198` to match the eventual production path.

## Caveats / Not Found

The missing CC binary assets prevent a claim of a fully composed tree. The revised credential and reversal patches, proxy merge alternatives, database semantics, and complete forward/reverse matrix remain untested. The nine SQL regex matches use a synthetic in-memory statement, not the final compiled Go query. No Go suite ran.

The supplied account screenshots do not identify the Row 3 fixture defect. A new capture needs the response and interaction assertions above. The pre-dispatch checks require an explicit dispatch boundary if acceptance requires an absolute cancellation guarantee.

## Related Specs

- `.trellis/spec/backend/api-key-quota.md`: Quota key and pause ownership.
- `.trellis/spec/backend/gemini-decisions.md`: Decisions drain and billing behavior.
- `.trellis/spec/frontend/hook-guidelines.md`: passive Gemini request scope.
- `.trellis/spec/frontend/state-management.md`: existing batch and local state ownership.
- `research/followup-dataflow-and-design.md:50-57,245-259`: frozen Phase B scope and contracts.

## External Source

- Pinned upstream archive: `https://codeload.github.com/Wei-Shaw/sub2api/tar.gz/bbdd6de93857a7c3c1a678488f9a963ba4406896`.
