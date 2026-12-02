# Design: Sub2API v0.2.27 Adaptation

References: [prd.md](prd.md), [upstream and patch audit](research/v0-2-27-upstream-and-patch-audit.md), [functional conflict audit](research/v0-2-27-functional-conflict-audit.md).

## Boundaries and Ownership

| Area | Change | Execution Owner |
| --- | --- | --- |
| `plugins/gemini-decisions/patches/gemini-decisions.patch` | Rebase A1 + D2 keyword append in `content_moderation_input.go`; add D1 selected-account gate in `serveDecisions` | External `hc` worker |
| `plugins/gemini-decisions/tests/test_gemini_decisions_{service,handler}_test.go` | Add focused D2 fast-path and D1 deferred-gate + failover regression cases | External `hc` worker |
| `plugins/sub2api-quota-extension/patches/quota-extension.patch` | Rebase A2 `CreateAccountModal.vue` `resetForm()` hunk retaining native threshold resets + `quotaScript` reset | External `hc` worker |
| `plugins/sub2api-quota-extension/tests/test_quota_editor.test.ts` | Add `CreateAccountModal` `resetForm()` regression case | External `hc` worker |
| `plugins/codex-candy-eval/tests/native_inspection_fixture.py:48-51` | Update executable candidate tags `v0.2.26 -> v0.2.27` | External `hc` worker |
| 6 × `.github/workflows/build.yml:11` | `default: v0.2.26` -> `default: v0.2.27` (identical SHA-256 across root + 5 submodules) | External `hc` worker |
| Root `README.md`, `plugins/sub2api-plugin-template/README.md:17` | Update `v0.2.26 -> v0.2.27` user-facing examples | Main agent / coordinator subagent |
| 7 × `.trellis/spec/backend/*.md` | Sync baseline to `v0.2.27`, update `VERSION` note, document Decisions D1/D2 contracts | Main agent / coordinator subagent |

`plugins/codex-candy-eval/patches/*.patch`, `plugins/gemini-signature-rectifier/patches/*.patch`, `scripts/build.py`, and `scripts/installer/` do not change.

## Technical Contracts

### 1. Decisions Moderation Input Rebase and Fast-Path Parity (A1 + D2)

In `v0.2.27` (`bf88f07f`, `24b70236`), `backend/internal/service/content_moderation_input.go` splits extraction into:
- `extractContentModerationInput` (wrapper, line 31)
- `extractContentModerationInputFast` (fast path returning semantic + keyword text, line 36; called by `content_moderation.go:991`)
- `extractContentModerationInputCore` (shared switch, line 46; switch at line 57)

Rebase the single rejected hunk (`gemini-decisions.patch:1032`) into `extractContentModerationInputCore` before `case ContentModerationProtocolAnthropicMessages`:

```go
	switch protocol {
	case "gemini_decisions":
		var root map[string]any
		if json.Unmarshal(body, &root) == nil {
			parts = geminidecisions.ExtractText(root)
			if keywordParts != nil {
				*keywordParts = append(*keywordParts, parts...)
			}
		}
	case ContentModerationProtocolAnthropicMessages:
```

Contract rationale:
- Matches native `ContentModerationProtocolTypeSafeSystemOne` (`content_moderation_input.go:69-72`), which passes `filterReminders=false` and records the same text into both `parts` and `keywordParts`.
- Retains literal `<system-reminder>` strings in both outputs; post-switch `ContentModerationInput.Normalize()` (`content_moderation.go:344`) normalizes whitespace and truncates semantic text to 12,000 runes without stripping reminder text.
- Preserves media exclusion (`geminidecisions.ExtractText` skips media `data` and `uri`), keeping `imagesPtr` untouched.
- Keeps the existing import hunk (`"encoding/json"`, `"github.com/Wei-Shaw/sub2api/internal/pkg/geminidecisions"`).

### 2. Decisions Selected-Account Deferred Moderation Gate (D1)

In `v0.2.27` (`bf88f07f`), `checkSecurityAudit` calls `deferAccountModerationIfNeeded` (`handler/security_audit_helper.go:82`). When risk control has excluded accounts, `checkSecurityAudit` defers legacy moderation into the Gin context (`content_moderation_account_gate.go:68`) and returns allow. Every native gateway handler then calls `rejectSelectedAccountIfModerated` immediately after `SelectAccountWithLoadAwareness` (`gateway_systemone.go:164`, `gateway_handler.go:395,734`, `gemini_v1beta_handler.go:640`, `gateway_handler_chat_completions.go:241`, `gateway_handler_responses.go:241`).

In `backend/internal/handler/gemini_decisions_handler.go` (`serveDecisions`, `gemini-decisions.patch:177-395`):
1. Select the route error writer once before the failover `for` loop:
   ```go
   writeAuditError := googleSecurityAuditError
   if req.systemOne {
   	writeAuditError = h.anthropicSecurityAuditError
   }
   ```
2. Inside the `for` loop, immediately after `account := selection.Account` (patch line 265) and **before** `accountRelease := selection.ReleaseFunc` (patch line 266), slot waiting (`AcquireAccountSlotWithWaitTimeout`), and profit revalidation (`GatewayProfitControlVetoLatest`):
   ```go
   if rejectSelectedAccountIfModerated(c, account.ID, selectionReleaseFunc(selection), writeAuditError) {
   	return
   }
   ```

Architectural justification (why native position beats post-eligibility placement):
- Matches all 5 native gateway handlers (`gateway_systemone.go:164`) instead of inventing a divergent timing path.
- Avoids blocking a soon-to-be-403 request in `AcquireAccountSlotWithWaitTimeout` or running a wasted `GatewayProfitControlVetoLatest` DB lookup.
- Exact slot-release semantics: `selectionReleaseFunc(selection)` (`content_moderation_account_gate.go:190`) returns `selection.ReleaseFunc` iff `selection.Acquired == true` (otherwise `nil`). On reject, `rejectSelectedAccountIfModerated` calls the release callback once (line 219), writes the error once (line 222), and returns `true`; the handler returns immediately before `wrapReleaseOnDone` or post-forward release.
- Exact failover-loop semantics (`content_moderation_account_gate.go:144-158`):
  - Excluded A -> failover -> non-excluded B: A returns `nil` before touching cache; B executes deferred moderation with `B.ID`.
  - Non-excluded A (allow) -> failover -> non-excluded B: A sets `checkedNonExcl=true` and caches allow; B reuses `cachedDecision` without re-calling moderation.
  - Non-excluded A (block): writes Google (native) or Anthropic (bridge) 403 error, releases slot once if acquired, returns immediately without forwarding or failover.
- `GeminiDecisionsExclusions` already pre-excludes non-API-key Gemini accounts before `SelectAccountWithLoadAwareness`.
- Keep existing `IsGeminiDecisionsAccount(account)` recheck after `account = latest`, `wrapReleaseOnDone`, `setOpsSelectedAccount`, forwarding, and failover policy untouched.

### 3. Quota Create-Modal Reset Rebase (A2)

Rebase `quota-extension.patch:2262` (`frontend/src/components/account/CreateAccountModal.vue` `resetForm()`):

```diff
   apiKeyValue.value = ''
   upstreamRequestIdHeader.value = ''
+  quotaScript.value = ''
   upstreamBillingAutoProbeEnabled.value = true
   upstreamGroupSyncEnabled.value = false
   createSchedulingThresholdOverrideEnabled.value = false
   createSchedulingThresholdOverrideValue.value = 100
   editQuotaLimit.value = null
```

Retains both new native threshold resets (`0dba8868`) and the plugin's `quotaScript` reset, preserving the modal-state boundary in `api-key-quota.md:237`.

### 4. Focused Regression Tests

Extend existing flat test files only (add zero new test files):
- `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go` (`TestGeminiDecisionsModerationTextOnly`): assert `extractContentModerationInputFast("gemini_decisions", body, true, false)` populates both semantic text and keyword text, retains literal `<system-reminder>` text in both outputs, and excludes media `data` / `uri`.
- `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go`: add deferred account-exclusion moderation tests reusing `newDecisionsHandlerFixture`, `serveDecisionsHandlerHTTP`, `serveSystemOneHandler`, and a slot-tracking `ConcurrencyCache`:
  1. Excluded account selected -> forwarded without legacy moderation.
  2. Non-excluded account selected (flagged) -> blocked with HTTP 403, Google envelope on `/v1beta/decisions`, Anthropic envelope on `/v1/systemone`, slot released exactly once when acquired, zero upstream calls.
  3. Excluded A fails over to non-excluded B (flagged) -> A forwarded and fails over; B runs deferred moderation and blocks with HTTP 403.
  4. Non-excluded A (allowed) fails over to non-excluded B -> moderation runs once (cached allow reused on B), B succeeds.
- `plugins/sub2api-quota-extension/tests/test_quota_editor.test.ts`: extend create-modal suite with `shallowMount(CreateAccountModal, ...)` verifying setting a script, closing (`show: false`), and reopening (`show: true`) clears `QuotaScriptEditor` `modelValue` to `''` and omits `extra.quota_script` on submit while keeping threshold defaults intact.

## Rejected Alternatives

All 9 false-simplification candidates documented in [v0-2-27-upstream-and-patch-audit.md](research/v0-2-27-upstream-and-patch-audit.md) Section 4 stay rejected (Vertex schema cleanup vs signature rectifier; Redis dedup vs quota atomic writes; OpenAI manual reset cards vs remote quota sync; OpenAI pre-output retry vs Decisions non-replay / eval runner; `Retry-After` vs quota HTTP; generic extractor vs Decisions `ExtractText`; literal 5-line extraction rebase omitting `keywordParts`; dropping either reset in `CreateAccountModal.vue`). Also rejected routing Decisions text through the core collector with `filterReminders=true` because native `typesafe_systemone` explicitly keeps `filterReminders=false`.

## Compatibility and Rollback

- Targets upstream Sub2API `v0.2.27` exclusively; zero compatibility shims or version flags.
- Rollback per submodule: `git -C plugins/<name> checkout -- patches tests .github`; root rollback reverts workflow, README, and spec edits. Zero DB migrations or runtime data changes.
