# Research: Mistral quota snapshot and account fields

- Query: Define the changes for options 2 and 3.
- Scope: The parent repository, its six plugin submodules, and the local Sub2API v0.2.29 source.
- Date: 2026-12-17.
- Baseline: The files present during this research. Patch line numbers refer to the patch files themselves.

## Decision

Use one `extra.mistral_usage_snapshot` object with `updated_at`, `vibe`, and `api` fields. Keep wallet updates partial and merge them against the locked database row. Put PayG visibility in both parent modals and remove the child `mode` prop.

The selected schema changes persisted data. `prd.md` records the confirmed Option A rollout (clean cutover, no dual-read or migration, old 9 keys left inert). Do not invent a migration.

The rest of this report uses these names:

- `M1`: `plugins/sub2api-mistral-provider/patches/0001-platform-catalog.patch`.
- `M5`: `plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch`.
- `M6`: `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch`.
- `R`: `plugins/sub2api-mistral-provider/tests/test_account_repo_mistral_quota_test.go`.
- `S`: `plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go`.
- `U`: `plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts`.
- `P` (referred to as `P` in `design.md` to avoid collision with `Q = test_usage_cell.test.ts`): `plugins/sub2api-quota-extension/patches/quota-extension.patch`.
- `C`: `plugins/codex-candy-eval/patches/0007-sub2api-integration.patch`.
- `V29`: `<tmp>/sub2api-v0229-probe`, a local upstream source tree.

## Upstream convention

`V29/backend/internal/service/ollama_cloud_usage.go:141-157` and `V29/backend/internal/service/opencode_go_usage.go:104-120` each define one snapshot object. Their shape is `{status, data?, fetched_at?, last_attempt_at, next_refresh_at, failure_count?, http_status?, last_error?}`. The observation time is inside that object. These snapshots use `fetched_at`, not `updated_at`. Their failure paths keep previous `data` and `fetched_at`: `ollama_cloud_usage.go:978-1009` and `opencode_go_usage.go:812-843`.

The upstream Ollama window uses a JSON number `used_percent` and an optional timestamp `reset_at`: `ollama_cloud_usage.go:110-115`. OpenCode uses `percent` and `resets_at`: `opencode_go_usage.go:90-102`. Neither type defines Mistral's `initial_budget` or `payg_enabled`. Frontend types match these upstream objects: `V29/frontend/src/types/index.ts:1155-1183,1209-1231`.

The upstream cells read their dedicated state DTOs: `V29/frontend/src/components/account/OllamaCloudUsageCell.vue:99,143-144` and `OpenCodeGoUsageCell.vue:8-27,82`. `CNProviderQuotaCell.vue:84-139` instead reads flat provider-specific extra keys. Mistral has its own cell, so it can read the new object directly.

The upstream admin service strips snapshot keys on create, extra update, and bulk update: `V29/backend/internal/service/admin_account.go:503-511,1100-1110,1171-1182`. On ordinary updates, it ignores client snapshot values, preserves existing managed values, and clears them when identity or eligibility changes: `admin_account.go:803-842,922-943`. Its repository repeats that protection under the row lock: `V29/backend/internal/repository/account_repo.go:645-685,738-750,799-834`. Bulk changes merge extra and then apply provider-specific identity cleanup: `account_repo.go:3300-3318,3363-3386`.

Ollama and OpenCode write one snapshot value per key and check identity plus expected prior state: `V29/backend/internal/repository/account_repo_ollama_cloud_usage.go:129-138,222-267` and `account_repo_opencode_go_usage.go:127-137,221-258`. Ollama's scheduler projection explicitly retains its object: `V29/backend/internal/repository/scheduler_cache.go:1725-1732`.

Upstream redacts the Ollama and OpenCode extra keys and exposes dedicated state DTOs: `V29/backend/internal/handler/dto/mappers.go:237-265,423-440`. The Mistral cell currently needs its object in `account.extra`. Do not add the Mistral key to that redaction list unless a replacement DTO and frontend path also enter scope.

`scripts/build.py:191-196,321-331` clones the selected upstream tag into a temporary or explicitly selected workspace. It does not define a persistent source cache. Both `<tmp>/sub2api-v0229-probe` and `<tmp>/sub2api-v0230-probe` existed during inspection; `v0230-baseline-and-compatibility.md:83-84` confirms the upstream snapshot logic is unchanged in `v0.2.30`.

## Complete current inventory

The nine flat keys are:

| Wallet | Keys |
| --- | --- |
| `vibe` | `mistral_vibe_used_percent`, `mistral_vibe_initial_budget`, `mistral_vibe_reset_at`, `mistral_vibe_payg_enabled` |
| `api` | `mistral_api_used_percent`, `mistral_api_initial_budget`, `mistral_api_reset_at`, `mistral_api_payg_enabled` |
| Observation | `mistral_usage_updated_at` |

`M5:535-545` generates the list from `mistralWallets`, and `M1:310-314` constructs wallet keys. A literal-only search would miss those generated keys and the template literals in `M6:922-928`.

The repository-wide search covered the parent and all six submodules in `.gitmodules`. It included hidden and ignored files, except `.git`, dependency and build output, and the two forbidden JSONL files. Production and test matches for the requested keys and symbols occur only in `M1`, `M5`, `M6`, `R`, `S`, and `U`. The task and archived Trellis documents also contain historical references. No other plugin patch or test calls `MistralAccountFields`. Its production callers are the two modal additions at `M6:113-117,335-339`, and `U:5,140,164,179,188` owns its test references.

The relevant paths and changes are:

| File | Change |
| --- | --- |
| `M1:310-314,485-535,836-840` | Replace flat wallet and time reads in the lane and 402 handling. |
| `M5:68-198,200-334,343-345` | Change snapshot cleanup, locked merge, projection, bulk cleanup, persistence, and reset. |
| `M5:353-446,535-545,592-608,657-669,760-876` | Change admin protection and quota parsing, representation, and local update. |
| `M6:113-117,335-339,711-739,919-1018` | Change both modal mounts, the child component, and the quota cell. |
| `R:39-69,72-116,119-184` | Change repository fixtures, assertions, SQL arguments, and locked-row data. |
| `S:58-80,266-282,318-330,610-653` | Change mock representation, lane fixtures, probe assertions, and cleanup fixtures. |
| `U:83-88,133-200,506-518,532-585` | Change snapshots, component props, modal assertions, and stale-response fixtures. |

The revised `prd.md` permits `M1`, `M5`, `M6`, `S`, `U`, `R`, and unfreezes `admin_account.go` (in `M5`) and `MistralAccountFields.vue` (in `M6`) for Stage 2 approval. `MistralAccountFields.vue` stays inside `M6` and `admin_account.go` stays inside `M5`; `R` adds one editable repository file.

The present `M5` hunks in upstream `backend/internal/repository/account_repo.go` stay semantically unchanged (offset-refreshed when regenerated on `v0.2.30`). Their existing calls already delegate to `mergeLockedMistralExtra`, `mistralQuotaCleanupSQL`, and `wrapMistralBulkExtra`: `M5:1-47`. Change those helpers in `backend/internal/repository/account_repo_mistral_quota.go` instead. `billing_service.go` does not read any of these quota keys and needs no change. The `scheduler_cache.go` hunk at `M5:339-348` keeps `CodexVideoReadBridgeOverride()` before `projectMistralSchedulerMetadata` for `v0.2.30`.

`admin_account.go` is unfrozen in `M5` for the approved direct single-key deletion of `MistralUsageSnapshotKey`; `MistralManagedExtraKeys` and `StripMistralManagedExtra` are deleted.

## Option 2: proposed data contract

Store this shape under `accounts.extra`:

```json
{
  "mistral_usage_snapshot": {
    "updated_at": "2026-12-17T12:00:00Z",
    "vibe": {
      "used_percent": 40,
      "initial_budget": 15,
      "reset_at": "2027-01-01T00:00:00Z",
      "payg_enabled": false
    },
    "api": {
      "used_percent": 100,
      "initial_budget": 0,
      "payg_enabled": false
    }
  }
}
```

`updated_at` is an RFC3339Nano UTC string inside the object. A wallet and each of its fields can be absent. `used_percent` and `initial_budget` are finite, nonnegative JSON numbers. `reset_at` is an optional RFC3339Nano string. `payg_enabled` is an optional boolean. Zero and false are meaningful values. Preserve field presence in Go, for example with pointers or explicit map membership. Do not use `omitempty` on non-pointer values where zero or false must survive.

This adopts the upstream convention of one provider snapshot object with its observation time inside. It does not copy upstream's `status`, `data`, retry, or failure fields because Mistral's present contract does not use them. Do not add a second top-level timestamp. The existing validator and writer are at `M5:761-771,799-855`. The zero-budget and 15-minute fallback rules are at `M1:506-528`.

Place a shared snapshot-key constant (`MistralUsageSnapshotKey`) in code owned by `M1`, because `M5` already depends on `M1` and `M1` must not depend on `M5` (`design.md` §1). Keep wallet values as JSON-compatible maps in the live `Account.Extra`, or make all readers handle any typed representation used before serialization. Parse nested timestamps with the same RFC3339Nano semantics as `V29/backend/internal/service/account.go:2859-2874`.

`mistralWalletState`, `buildMistralQuotaSnapshot`, and `applyMistralQuota` do not exist in the inspected plugin baseline. Treat these as possible helper names, not existing functions. `MistralQuotaSnapshot` currently describes the write command and contains `ConnectionKey`, `ObservedAt`, `Updates`, and `RecoveredWallets`: `M5:592-599`. Its `Updates` map is a delta, not a complete persisted object. Preserve that distinction if the struct remains.

### Write, lock, and merge

Use a wallet-keyed delta such as `map[string]map[string]any`. A missing field means preserve the locked value. A nil field means remove that field. A present value means replace it. Keep `ConnectionKey`, `ObservedAt`, and recovered-wallet scopes in the command. Do not build a complete replacement from the pre-probe `account.Extra` alone.

1. Keep the proxy identity check and the `FOR NO KEY UPDATE` lock: `M5:231-263`. In the locked row `SELECT`, read `COALESCE(CASE WHEN jsonb_typeof(extra -> 'mistral_usage_snapshot') = 'object' THEN extra -> 'mistral_usage_snapshot' END, '{}'::jsonb)` (PostgreSQL `->` returns SQL `NULL` when `extra` is non-object, so a non-object `extra` or snapshot never triggers `UnmarshalTypeError`).
2. Decode the current nested object from that locked row into fresh maps. Treat an absent or non-object value as empty `{}`. Apply the wallet deltas field by field, cloning nested wallet maps so the returned `saved` object never aliases `snapshot.Updates`. Remove an empty wallet object. Set `updated_at` from `ObservedAt`.
3. Serialize the merged object. Set only `extra.mistral_usage_snapshot`, preserving unrelated extra keys. Keep removal of recovered `mistral:<wallet>` holds in the same update (`M5:278-290`); note that dropping `$4` (`pq.Array(removals)`) shifts `recovered` from `$5::text[]` to `$4::text[]` (`M5:287-288, 295`).
4. Keep the observation-order predicate and stale result in the `WHERE` clause: `COALESCE(NULLIF(extra #>> '{mistral_usage_snapshot,updated_at}', '')::timestamptz, 'epoch'::timestamptz) < $3::timestamptz` (PostgreSQL `#>>` returns SQL `NULL` when `extra` is non-object). Keep the outbox and scheduler synchronization.
5. Return the saved cloned object so the service updates the local `account.Extra` after `RowsAffected > 0` (`M5:862-876`). Update `mistralQuotaRepository` and `S:78-81` mock together.

Exact `SET` source: `jsonb_set(CASE WHEN jsonb_typeof(extra) = 'object' THEN extra ELSE '{}'::jsonb END, '{mistral_usage_snapshot}', $2::jsonb, true)`. Also delete `StripMistralManagedExtra` (`M5:659-669`), which has 0 production callers once `admin_account.go` switches to direct `delete`, and update `S:652`.

### Partial and invalid wallets

The partial-update rule is required by current behavior. If Vibe is valid and API has a semantically invalid budget, such as a negative number or invalid reset timestamp, `M5:803-823` keeps the previously stored API budget fields. A subscription response can still update API `payg_enabled`: `M5:794-802`. The Vibe values and the shared `updated_at` are written because at least one wallet parsed: `M5:824-855`. A fresh object built only from the successful Vibe wallet would silently discard the API state.

A missing wallet in an otherwise valid budget reply has a different meaning. The writer removes its budget fields and removes PayG unless the subscription response supplies that boolean: `M5:813-820`. A valid wallet with no reset removes its previous reset: `M5:829-834`. If neither wallet parses, the service writes nothing: `M5:845-848`.

Literal `NaN`, `Infinity`, a JSON type error, or another invalid JSON budget makes the whole `json.Unmarshal` fail. Then `budgetParsed` is false and both budget pointers are cleared: `M5:767-774`. A valid Vibe fragment in that same malformed document is not independently persisted. Test semantic invalidity and invalid JSON as separate cases. Preserve the existing single snapshot timestamp rather than giving each wallet a new timestamp.

### Other backend paths

- `M1:499-535`: read `vibe` or `api` from the snapshot once per wallet. Retain `paygKnown`, the zero-budget test, exhausted behavior, the reset expiry check, and the 15-minute fallback. Do not treat an absent boolean as explicit false where `paygKnown` matters.
- `M1:836-840`: read the scoped nested `reset_at` for a 402 cooldown. A 402 writes a rate-limit hold. It does not create a quota snapshot.
- `M5:109-120,339-345`: project `allow_api_fallback` and the entire snapshot object into scheduler metadata. Keep `model_rate_limits` under its existing projection.
- `M5:123-167`: on ordinary account edits, remove client-supplied snapshot state and restore the locked database snapshot only when identity and proxy are unchanged. Keep unrelated metadata and current rate-limit rules.
- `M5:353-361,366-375,390-408,425-446,657-669`: guard duplication, create, ordinary update, extra update, and bulk update using direct single-key deletion of `MistralUsageSnapshotKey`, retaining each existing entry point and its platform conditions (delete `StripMistralManagedExtra`; update `S:634-636,652`).
- `M5:98-106,309-333`: use a single-key delete for the new snapshot in identity cleanup and reset. Keep the current reset behavior that removes all `model_rate_limits`. `sqlTextArrayLiteral` still serves the Mistral rate-limit scopes at `M5:72-73`; remove it only if that remaining use also changes.
- `M5:170-198`: keep the upstream bulk expression inside the wrapper and keep the Mistral identity predicate outside it. For unchanged Mistral identity, return `_me.e` so the sanitized extra merge retains the saved snapshot. For changed identity, remove the snapshot and Mistral holds. For other platforms, return `_me.e` unchanged.

The bulk wrapper preserves a non-Mistral SQL `NULL` when its input expression is `extra`. If upstream already made `COALESCE(extra, '{}'::jsonb)` its expression, the wrapper preserves that upstream result, not the original SQL `NULL`: `V29/backend/internal/repository/account_repo.go:3300-3310`. `R:157-170` checks generated SQL strings and ordering. It is not a live PostgreSQL behavior test.

`V29/backend/internal/repository/proxy_repo.go:224-245` invalidates upstream snapshots when proxy details change. The current Mistral patch does not add its key there. `M5:233-238` rejects an in-flight probe after a proxy identity change, but that check alone does not delete an already stored Mistral snapshot when the proxy record changes. This is an existing boundary. Changing it would need a separate scoped decision and another shared-file patch.

### Frontend and connection identity

In `M6:919-936`, narrow the snapshot and wallet values as JSON objects before reading them. Keep the finite-number guard, zero-budget display rule, optional reset, and stale timestamp behavior. Build `snapshotKey` from the rendered tiers and nested `updated_at`. Keep the generation guard, the five-minute automatic-probe debounce, and the 15-minute authentication backoff: `M6:886-893,960-1018`.

Add `creds.api_protocol ?? null` to `connectionKey` at `M6:937-946`. The backend identity includes `api_protocol`: `M5:586-590`. A protocol-only change can otherwise leave an in-flight response and live bars associated with the old connection. Add a UI test that changes only this field while a probe is pending. This is a one-line in-scope alignment, not complete frontend parity with the backend identity. API keys are redacted from account DTOs: `V29/backend/internal/handler/dto/mappers.go:237-242` and `credentials_redact.go:11-27`. Do not put secrets into the UI key.

### Old rows and rollout (confirmed)

Confirmed rollout (**Option A**, clean cutover): read only `extra.mistral_usage_snapshot` and leave the nine old flat keys in existing rows. No runtime dual-read, backfill, or database migration is added. The scheduler has no wallet snapshot until a successful new-format probe, although existing `model_rate_limits` can still block a lane. A 402 creates a hold, not a snapshot. A visible and eligible quota cell requests a stale snapshot on mount, subject to its debounce and authentication backoff (`M6:913,950-952,991-999`). Hidden cells, other pages, failed probes, and accounts not rendered do not necessarily refresh immediately. Rolling back to an older binary after identity changes can revive stale flat values.

## Option 3: parent-owned PayG visibility

At `M6:722`, remove `defineProps<{ mode: string }>()`. At `M6:729`, remove only `v-if="mode !== 'payg'"` from the child root. Keep its model, `useId`, label, switch, classes, and copy.

In both parents at `M6:113-117,335-339`, use the already planned computed `mistralApiKeyMode` and this exact mount condition:

```vue
<MistralAccountFields
  v-if="mistralApiKeyMode && mistralApiKeyMode !== 'payg'"
  v-model="mistralAllowApiFallback"
/>
```

Remove both `:mode` bindings. The computed value must be false or empty for non-Mistral and non-API-key accounts, and must use the same resolved mode as the existing child prop. Preserve create's PayG omission and edit's PayG `allow_api_fallback: false`: `M6:1086-1104` and `U:145-152,196-200`. The plan inlines this helper into the modals (`design.md` §3).

Update `U:188-194` to mount the child without `mode`, test its switch and emitted model update, and remove `setProps({ mode: 'payg' })`. At `U:147-152`, assert the child is absent after Create switches to PayG. Add an Edit PayG child-absence assertion to the existing mode switch at `U:387-395`, and assert the edit payload sets `allow_api_fallback` to false. Keep the non-API-key absence check at `U:173-183`. These checks exercise the new owners of visibility.

No sibling patch creates or imports this child. The parent modal hunks already exist. Therefore this specific mount-condition and child change adds no sibling edit anchor. Keep the existing modal coexistence checks from the task plan.

## Sibling patch distance

Distances below use the task's untouched-line anchor convention on v0.2.29. They apply only if the implementation edits existing Mistral additions without moving the upstream anchors.

| Shared upstream file | Nearest pair | `d` |
| --- | --- | ---: |
| `backend/internal/service/admin_account.go` | Mistral insert after upstream line 812, `M5:390-399`; Candy insert after line 817, `C:79-86` | 5 |
| `backend/internal/service/admin_account.go` | Mistral insert between upstream lines 158 and 159, `M5:353-361`; Quota insert after line 166, `P:1772-1779` | 8 |
| `backend/internal/repository/account_repo.go` | Mistral insert after upstream line 3393, `M5:29-35`; Quota insert after line 3387, `P:603-616` | 6 |

`research/slimming-evidence.md` records the matching `v0.2.30` minima (and `scheduler_cache.go` `d = 192`). No other submodule patch targets either of these two files. `gemini-decisions` shares `billing_service.go`, which this design does not change. The proposed direct admin edits remain in existing Mistral hunks. Recheck actual hunks and both patch orders after implementation. These static distances do not prove that a changed patch applies.

## Test changes and acceptance evidence

`R:39-69` must use a nested fixture and assert the scheduler keeps the whole object while omitting private data. `R:72-116` must update the locked row shape, delta, SQL path, payload, successful outbox, rotated-key rejection, and older-observation rejection. `R:119-147` must prove stale client input loses to locked state and identity changes clear the object and Mistral holds. `R:150-184` must check the new cleanup key, bulk wrapper order, other-platform passthrough, and reset. Add a database-backed check if the project test path can exercise real JSONB merge and SQL `NULL` behavior.

`S:266-282,318-330` must nest the Vibe and API lane fixtures, including zero and false. `S:610-653` must assert the new delta and saved nested object. Add focused cases for a valid Vibe plus invalid API, a missing wallet, optional PayG, absent reset, and invalid whole JSON. Check that unrelated holds survive, recovered holds clear, and stale writes do not change local state.

`U:83-88,514,571-575` must nest every snapshot fixture. Keep the visible bars, zero-budget suppression, silent automatic error, authentication backoff, stale reply, and changed-snapshot assertions at `U:506-585`. Add the protocol-only pending-probe case and both parent PayG assertions described above. The direct child test no longer supplies `mode`.

The requested searches found no snapshot keys or snapshot symbols in `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go` or `plugins/sub2api-mistral-provider/tests/test_mistral_handler_test.go`. They need no changes for options 2 and 3, apart from independent changes already in the main task plan.

Relevant project rules are `.trellis/spec/frontend/type-safety.md:52-56,76-91`, `.trellis/spec/frontend/state-management.md:42-79`, and `.trellis/spec/frontend/component-guidelines.md:16-20,69-75`. The task's existing build, frontend, visual, and bidirectional patch checks remain in `implement.md`.

## Caveats

This report is a static analysis of the listed source and patch files. No Go build, vet, or test ran. No patch application or live database test ran. The actual change must pass the task's existing checks after the schema and old-key choice is recorded.
