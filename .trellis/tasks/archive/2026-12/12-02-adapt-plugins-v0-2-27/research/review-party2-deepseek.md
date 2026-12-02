# Review Party 2: Sub2API v0.2.27 Adaptation

Date: 2026-12-03 (Asia/Shanghai)
Scope: Steps 1-5 working-tree diffs across root and all five submodules.
Step 6 (`README.md`, `plugins/sub2api-plugin-template/README.md`, `.trellis/spec/backend/*.md`) is deferred by instruction and is not flagged.
Base: `Wei-Shaw/sub2api` `v0.2.27` = `4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5`.
Review mode: read-only on all repository code, patches, tests, and configs. This report is the only repository file written.

## Verdict

**PASS**

Findings: **0 CRITICAL, 0 WARNING, 1 CLEANUP** (non-blocking, no action required).

Independent execution was added beyond static review: focused positive and negative Go runs, a positive and negative Vitest run, and a pristine-tree combined patch application. All reviewer temporary clones, worktrees, logs, and caches were removed.

## Findings

### CLEANUP-1: `git diff --check` reports three embedded patch-context markers in the Decisions patch

Evidence:
- `plugins/gemini-decisions/patches/gemini-decisions.patch:1040`, `:1041`, `:1052`.
- Command: `git -C plugins/gemini-decisions diff --check` exits `2` with `space before tab in indent` on those lines.
- Those lines are context lines of the embedded unified diff (` ` marker followed by a native tab). They must keep that form for the inner patch to apply.
- Proof that applied source is clean: after applying all 10 patches to pristine `v0.2.27`, `git diff --check` on the applied tree exits `0`.

Recommended fix: **None**. Rewriting the lines would invalidate the inner patch. The root, Codex, rectifier, template, and quota diffs report no diagnostics.

No other findings.

## 1. Design and Specification Compliance

### D1: Selected-account deferred moderation gate

`plugins/gemini-decisions/patches/gemini-decisions.patch:241-244` selects the writer once before the failover loop:
`googleSecurityAuditError` for native `/v1beta/decisions`, `h.anthropicSecurityAuditError` when `req.systemOne` is true.

Placement:
- `gemini-decisions.patch:269` is `account := selection.Account`.
- `:270-272` is `if rejectSelectedAccountIfModerated(c, account.ID, selectionReleaseFunc(selection), writeAuditError) { return }`.
- `:273` is `accountRelease := selection.ReleaseFunc`.
- The slot wait and `GatewayProfitControlVetoLatest` follow at `:280` and `:292`.

This matches native `backend/internal/handler/gateway_systemone.go:163-166` of `4f41f253` exactly: assign account, call the gate with `selectionReleaseFunc(selection)`, return on rejection, then take the release function.

Release and failover soundness, verified against native source:
- `content_moderation_account_gate.go:190-194` returns `selection.ReleaseFunc` only when `selection.Acquired` is true; otherwise `nil`.
- `content_moderation_account_gate.go:214-225` calls the release callback at most once, writes the error once, and returns `true`.
- The handler returns immediately before `accountRelease := selection.ReleaseFunc`, `wrapReleaseOnDone`, `setOpsSelectedAccount`, forwarding, and failover handling. There is no second release path for the same slot.
- Excluded accounts return `nil` before the cached decision is touched, so excluded A leaves the pending check available for non-excluded B.
- A non-excluded allow sets `checkedNonExcl` and caches the decision; a later non-excluded selection reuses it without a second moderation call. The handler calls the gate on every successful selection, so re-entry is sound.

The error envelopes were checked in source and by execution:
- Native `googleSecurityAuditError` with `decision.Legacy.Blocked` calls `googleErrorWithType`, producing `{"error":{"code":403,"status":"PERMISSION_DENIED",...}}` with no top-level `type`.
- Bridge `h.anthropicSecurityAuditError` calls `h.errorResponse`, producing `{"type":"error","error":{"type":"content_policy_violation",...}}`.

### D2: Fast-path keyword and semantic text

`plugins/gemini-decisions/patches/gemini-decisions.patch:1039` rebases the case into `extractContentModerationInputCore` (pristine `backend/internal/service/content_moderation_input.go:46`), immediately before `ContentModerationProtocolAnthropicMessages`.

- `:1043` adds `case "gemini_decisions"`.
- `:1046` assigns `parts = geminidecisions.ExtractText(root)`.
- `:1047-1049` appends into `*keywordParts` only when the pointer is non-nil.
- The case never touches `imagesPtr`; `ExtractText` returns only plain input strings, `type == "text"` blocks, and sorted question instructions/criteria. Media `data` and `uri` remain excluded.
- `ContentModerationInput.Normalize()` (`content_moderation_input.go:344-350` upstream) only calls `trimRunes(normalizeContentModerationText(...), 12000)`; `normalizeContentModerationText` (`:539-541`) only joins whitespace. It does not strip `<system-reminder>` text.
- This matches native `ContentModerationProtocolTypeSafeSystemOne` (`content_moderation_input.go:69-73`), which populates both `parts` and `keywordParts` with reminder filtering disabled.

### Patch hygiene

| Patch | File sections | Hunks | Result |
| --- | ---: | ---: | --- |
| `plugins/gemini-decisions/patches/gemini-decisions.patch` | 10 | 18 | Matches AC1. |
| `plugins/sub2api-quota-extension/patches/quota-extension.patch` | 32 | 99 | Matches AC1. |

A section-by-section comparison against `HEAD` proves the change surface:
- Decisions: only `gemini_decisions_handler.go` (D1 additions), `billing_service.go` (headers only), and `content_moderation_input.go` (A1 + D2) differ. The other 7 file sections are byte-identical. Billing hunk bodies are byte-identical; only positions move `794 -> 790` and `1156 -> 1152` and the blob indexes change.
- Why the billing offsets moved: `v0.2.27` inserted upstream source above the fallback table, so the same six context lines now start four lines earlier. The applied result adds only the `gemini-decision-1` fallback price and the exact bare-name branch; no other pricing behavior changed.
- Quota: only `CreateAccountModal.vue` hunk 4 changes. It moves from `@@ -5703,6 +5712,7 @@` to `@@ -5747,6 +5756,7 @@` (`quota-extension.patch:2262`) and the final context line becomes the native `createSchedulingThresholdOverrideEnabled.value = false`. `quotaScript.value = ''` is re-added at `:2266`. The other 98 hunks are byte-identical.
- Pristine applied result retains `createSchedulingThresholdOverrideValue.value = 100` and `editQuotaLimit.value = null` immediately after the hunk, as upstream `0dba8868` requires.
- Standalone `git apply --binary --check` passes for all 10 patches. Combined application in the required order (`codex-candy-eval` -> `gemini-decisions` -> `gemini-signature-rectifier` -> `sub2api-quota-extension`) passes with zero rejected hunks and `git diff --check` exits `0` on the applied tree.

## 2. Anti-Redundancy and Code Bloat Audit

| Check | Result and evidence |
| --- | --- |
| Pass-through wrappers / single-call helpers | PASS. D1 reuses `rejectSelectedAccountIfModerated` and `selectionReleaseFunc`; D2 extends the existing switch. No new production helper, wrapper, parameter, or field is added. |
| Test helper reuse | PASS. `clickButton` (quota test `:74`) is called six times across two cases. `setup` and `serveRoute` (handler test `:1201` and `:1237`) serve eight subtests. `counts` is used in every slot assertion. `decisionsSlotTracker` only overrides the two methods it measures. |
| Duplicate object fields | PASS. `decisionsGatewayOptions.accounts` and `.concurrencyCache` are both consumed; the existing `account` parameter remains the default path for other tests. |
| Dead branches / unused state | PASS. Both `concurrencyCache` and `loadBatch` branches are exercised; every added import (`sync`, `sync/atomic`, `securityaudit`, `VueWrapper`) and every tracker field has a consumer. |
| Repeated guards | PASS. One required `keywordParts != nil` guard; no duplicated extraction or moderation flow. |
| Duplicate/tautological tests | PASS. The eight handler subtests assert distinct effects (bypass, block, excluded-A failover, cached allow). The service test covers two distinct public entry points (`ExtractContentModerationInput` and the fast path) plus the no-keyword pointer case. Negative controls below prove each new assertion fails when its fix is removed. |
| Crowded lines, braceless blocks, contract comments | PASS. Braces are used; no multi-statement lines; `gofmt -l` prints nothing for both changed Go tests. Test comments follow the existing flat-suite style. |
| Vue wrapper lifecycle | PASS. Both changed CreateAccountModal cases unmount in `finally` (quota test `:96`, `:133`). |
| Test-file placement and patch purity | PASS. No new test files; no test code inside production patches; suites remain flat under `plugins/<name>/tests/`. |
| TODO/FIXME markers | PASS. No added `TODO`, `FIXME`, `XXX`, or `HACK` line in any submodule diff. |

## 3. Test Validity (Independently Executed)

Method: throwaway Git worktrees of pristine `4f41f253` with the reviewed patches applied. Test files were staged exactly as `tests/support.py` does. The reviewer did not modify the repository.

Positive runs:

| Command | Result |
| --- | --- |
| `go test -mod=readonly -tags=unit -count=1 -run '^TestGeminiDecisionsModerationTextOnly$' .` in `backend/internal/service` | `ok ... 2.095s` |
| `go test -mod=readonly -tags=unit -count=1 -run '^TestGeminiDecisionsDeferredModerationGate$' .` in `backend/internal/handler` | `ok ... 0.989s` (all 8 subtests) |
| `pnpm exec vitest run .../test_quota_editor.test.ts` | 4 tests passed, including the new reset case |

Negative controls:

| Removed behavior | Result |
| --- | --- |
| D2 `*keywordParts = append(*keywordParts, parts...)` | Service test exits `1`: `"" does not contain "plain text"` at `test_gemini_decisions_service_test.go:471`. Handler native blocking and excluded-A failover cases exit `1` (`403` expected, `200`/`429` actual). |
| D1 gate and `writeAuditError` selection (patch rebuilt as the pre-fix 408-line handler, D2 retained) | Handler test exits `1` for both routes: `403` expected vs `200`/`502`/`429`; cached-allow `modHits` is `0` instead of `1`. |
| Quota `quotaScript.value = ''` | Vitest exits `1` at `test_quota_editor.test.ts:118`: model value remains the nonblank script instead of `''`. |

These runs demonstrate the new assertions are not tautological and cover both error envelopes, both failover sequences, single-release semantics, and modal reset.

## 4. Build, Parity, Timestamps, and Hygiene

### Shared build kit

All 13 files match across all six repositories (78 copies):
`.github/workflows/build.yml`, `scripts/build.py`, the eight `scripts/installer/*.go` files, `tests/support.py`, `tests/test_build.py`, and `tests/test_installer_test.go`.

- Every workflow contains `default: v0.2.27` at line 11 and shares SHA-256 `fbc227df2458804d678a208c6bdf6cc5d278232efb565d15b9efc90305241af9`.
- The other 12 files match the baseline audit hashes, so only the workflow tag changed.
- `scripts/build.py` is byte-identical everywhere; the pnpm 12 workspace adaptation is untouched.

### Published binaries

| Directory | Count | Newest edited input | Earliest artifact mtime |
| --- | ---: | --- | --- |
| `dist/build/` | 10 | `.github/workflows/build.yml` `01:15:03` | `01:52:21` |
| `plugins/gemini-decisions/dist/build/` | 10 | `tests/test_gemini_decisions_handler_test.go` `01:21:51` | `01:36:02` |
| `plugins/sub2api-quota-extension/dist/build/` | 10 | `tests/test_quota_editor.test.ts` `01:23:00` | `01:43:57` |

All artifacts are nonempty. The three `darwin-arm64` server binaries were executed with `-version`; each prints `Sub2API 0.2.27` and exits `0`.

### Protected files and caches

- `plugins/codex-candy-eval/patches/*.patch` and `plugins/gemini-signature-rectifier/patches/*.patch` have zero diff against `HEAD`; their tests are also unchanged.
- `plugins/codex-candy-eval/tests/native_inspection_fixture.py` changes only lines 48-51 (`v0.2.26 -> v0.2.27`).
- Zero `__pycache__` directories or `.pyc` files under `scripts/`, `tests/`, or `plugins/`.
- No active Go, TypeScript, Python, or workflow file still pins `0.2.26`. Remaining references are exactly the deferred Step 6 paths (root `README.md`, `plugins/sub2api-plugin-template/README.md:17`, the seven backend specs) and task records.
- No leftover reviewer or implementation trees under `/tmp`; reviewer worktrees were removed and the clone was moved to Trash.
- `.vscode/` has no file modified after 2026-12-02 23:00.
- `.trellis/tasks/12-02-mistral-vibe-acp-plugin/` files have mtimes 01:27-01:37 and contain Mistral/v0.2.27-specific designs. Both protected paths are pre-existing untracked paths, so Git has no baseline to prove history; no content indicates adaptation-task edits, but full non-modification cannot be proven from Git.

## 5. Verification Limits

- The three full builds, the unfiltered five-package suite, and the four-combination Chromium gate were not rerun; their evidence remains `research/v0-2-27-implementation-report.md`. This review re-executed only the focused cases covering the changed behavior, plus patch application and artifact inspection.
- The parallel-task and `.vscode/` paths are untracked, so only mtimes and content ownership could be checked.

## 6. Conclusion

The D1 gate matches the native `gateway_systemone.go:164` order, uses the correct per-route writer, releases exactly once, and is re-entered correctly by failover. D2 populates semantic and keyword text from the shared core without media or reminder filtering, matching native TypeSafe behavior. Patch change surfaces are confined to the intended hunks; build-kit parity, artifact freshness, and hygiene all hold. No blocking or warning-level defect was found.
