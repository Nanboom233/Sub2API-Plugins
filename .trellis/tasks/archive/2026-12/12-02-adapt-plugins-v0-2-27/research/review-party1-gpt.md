# Review Party 1: Sub2API v0.2.27 Adaptation

Verdict: **PASS**

Findings: **0 CRITICAL, 0 WARNING, 0 CLEANUP**.
Recommended fix: **None**.

This review covers Steps 1–5 and the actual working-tree diffs in all six repositories.
Step 6 documentation and specification updates remain with the main agent.

## Findings

None.

## Design and Specification Checks

### D1: Selected-account moderation

`plugins/gemini-decisions/patches/gemini-decisions.patch:241` selects the error writer once, before the failover loop.
The native route uses `googleSecurityAuditError`.
The System One bridge uses `h.anthropicSecurityAuditError` at line 243.

The account assignment appears at line 269.
Line 270 calls `rejectSelectedAccountIfModerated(c, account.ID, selectionReleaseFunc(selection), writeAuditError)`.
Line 271 returns immediately on rejection.
The call precedes `accountRelease` at line 273, the slot wait at line 280, and profit revalidation at line 292.
This matches [native System One](https://raw.githubusercontent.com/Wei-Shaw/sub2api/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/handler/gateway_systemone.go), lines 163–184.

The [native moderation gate](https://raw.githubusercontent.com/Wei-Shaw/sub2api/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/handler/content_moderation_account_gate.go) confirms release and cache behavior.
Its `selectionReleaseFunc`, lines 190–194, returns a callback only for an acquired selection.
Its rejecting branch calls that callback once at line 219.
The immediate handler return prevents later wrapping or forwarding from releasing that slot again.

The exclusion check precedes the cached-decision check at native lines 144–151.
An excluded A leaves the pending check available for non-excluded B.
An allowed non-excluded A caches its result for later non-excluded selections at native lines 157–183.
The Decisions failover loop calls the gate on every successful selection.
Existing eligibility, profit, forwarding, and failover paths remain unchanged.

### D2: Semantic and keyword text

`plugins/gemini-decisions/patches/gemini-decisions.patch:1039` places the protocol case inside `extractContentModerationInputCore`.
Line 1046 uses the existing text-only `geminidecisions.ExtractText`.
Lines 1047–1048 check `keywordParts != nil` and append `parts` into `*keywordParts`.
The branch does not collect images or pass text through reminder filtering.

This preserves literal `<system-reminder>` text in both outputs.
It matches the native TypeSafe policy in [the extraction core](https://raw.githubusercontent.com/Wei-Shaw/sub2api/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/content_moderation_input.go), lines 69–72.
The shared core retains native normalization and semantic length limits.

### Patch boundaries

| Patch | File sections | Hunks | Independent comparison with HEAD |
| --- | ---: | ---: | --- |
| `plugins/gemini-decisions/patches/gemini-decisions.patch` | 10 | 18 | 16 hunk bodies unchanged. Only the handler and extraction bodies change. |
| `plugins/sub2api-quota-extension/patches/quota-extension.patch` | 32 | 99 | Other 98 complete hunks remain byte-identical. |

Decisions retains 14 byte-identical complete hunks.
Two additional billing hunks retain byte-identical bodies and change only their position headers.
At `plugins/gemini-decisions/patches/gemini-decisions.patch:998`, the billing position changes from 794 to 790.
At line 1011, it changes from 1156 to 1152.
Both positions match [upstream billing source](https://raw.githubusercontent.com/Wei-Shaw/sub2api/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/billing_service.go) exactly.
The changed billing index metadata reflects the new upstream base.
No pricing behavior changes.

Quota changes only its `CreateAccountModal.vue` reset hunk at `plugins/sub2api-quota-extension/patches/quota-extension.patch:2262`.
Line 2266 retains `quotaScript.value = ''`.
An independent in-memory application confirms both native threshold resets remain immediately afterward.
The resulting lines set the toggle to `false` and the value to `100`.
The original resets appear at [upstream modal source](https://raw.githubusercontent.com/Wei-Shaw/sub2api/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/frontend/src/components/account/CreateAccountModal.vue), lines 5752–5753.

All modified existing-source sections match the immutable upstream source in memory.
This check creates no source tree and changes no files.

## Anti-redundancy and Test Validity

| Check | Result and evidence |
| --- | --- |
| Production helpers and guards | PASS. D1 reuses the native gate. D2 extends the existing switch without another extractor. |
| Shared button helper | PASS. `plugins/sub2api-quota-extension/tests/test_quota_editor.test.ts:74` supplies six calls across two cases. It also checks button existence. |
| Handler fixture reuse | PASS. `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:1201` reuses the existing fixture and real scheduler setup. |
| Slot tracker | PASS. The tracker at handler-test line 1124 measures independent acquisition and release counts. Its mutex protects cancellation callbacks. |
| Optional fixture inputs | PASS. Handler-test lines 729–740 preserve the existing single-account default and add supplied accounts and concurrency state. |
| Route adapter | PASS. Handler-test line 1237 selects two existing entry helpers and handles their different return forms. |
| Unused or duplicate state | PASS. All added imports, fields, counters, and helpers have direct consumers. |
| Formatting | PASS. Both changed Go suites produce no `gofmt -l` output. Added control blocks use braces. |
| Vue cleanup | PASS. The changed create cases unmount in `finally` at quota-test lines 96 and 133. |

The service test at `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:469` checks the actual fast-path return values.
Its assertions cover both text outputs, literal reminders, question text, and media exclusion.
Deleting the keyword append makes its keyword assertions fail.
The no-keywords case at line 480 exercises the nil keyword pointer.

The handler tests at `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:1247` cover four behaviors on both entry protocols.
The excluded-account case checks the preserved bypass behavior.
The blocking case at line 1261 checks HTTP 403, the native envelope, no forwarding, and one release.
The excluded-A failover case at line 1273 proves that B still receives moderation.
The allowed-A failover case at line 1291 requires exactly one moderation HTTP call across both accounts.
Deleting D1 breaks the blocking cases and leaves the safe-case moderation counter at zero.
The mock returns `flagged: false` because the risky cases use the configured blocked keyword.
These assertions test distinct branches and effects.

The reset case at `plugins/sub2api-quota-extension/tests/test_quota_editor.test.ts:108` first supplies a nonblank script and threshold `75`.
It then closes and reopens the same wrapper.
Lines 118–132 check empty code, native defaults, and absent script and threshold fields in the submitted payload.
Deleting the script reset leaves the nonblank model value and makes line 118 fail.
The native source has no other threshold assignments that conceal deletion of its two reset statements.

## Build-kit SHA-256 Parity

All 13 files match across root and the five initialized plugin repositories.
The check calculated SHA-256 for all 78 copies.

| Shared path | Matching copies |
| --- | ---: |
| `.github/workflows/build.yml` | 6/6 |
| `scripts/build.py` | 6/6 |
| `scripts/installer/apple.go` | 6/6 |
| `scripts/installer/executable.go` | 6/6 |
| `scripts/installer/main.go` | 6/6 |
| `scripts/installer/messages.go` | 6/6 |
| `scripts/installer/native.go` | 6/6 |
| `scripts/installer/platform_unix.go` | 6/6 |
| `scripts/installer/platform_windows.go` | 6/6 |
| `scripts/installer/ui.go` | 6/6 |
| `tests/support.py` | 6/6 |
| `tests/test_build.py` | 6/6 |
| `tests/test_installer_test.go` | 6/6 |

All six workflows change only the default tag at line 11 to `v0.2.27`.
Their shared SHA-256 is `fbc227df2458804d678a208c6bdf6cc5d278232efb565d15b9efc90305241af9`.
The other 12 digests also match the recorded baseline audit values.
`plugins/codex-candy-eval/tests/native_inspection_fixture.py:48` changes only the four versioned binary candidates through line 51.

## Artifact Timestamps

All three output directories contain ten nonempty executable files with `v0.2.27` names.
Each directory contains the server and installer for all five targets.
Every artifact mtime exceeds its repository's newest edited source, patch, test, or workflow mtime.

Times below use the host's local clock on 2026-12-03.

| Output directory | Count | Newest edited input | Input mtime | Earliest artifact mtime |
| --- | ---: | --- | --- | --- |
| `dist/build/` | 10 | `.github/workflows/build.yml:11` | 01:15:03.858398 | 01:52:21.841895 |
| `plugins/gemini-decisions/dist/build/` | 10 | `tests/test_gemini_decisions_handler_test.go` | 01:21:51.961791 | 01:36:02.960662 |
| `plugins/sub2api-quota-extension/dist/build/` | 10 | `tests/test_quota_editor.test.ts` | 01:23:00.574511 | 01:43:57.261265 |

The combined artifacts also postdate the edited inputs in both changed plugins and the Codex fixture.

## Hygiene and Verification Limits

- Codex and rectifier production patches have zero diff against `HEAD`.
- Their test suites also have zero diff. The Codex manual inspection fixture is the approved exception.
- Root and all submodule diff inventories contain only the expected implementation paths.
- `scripts/`, `tests/`, and `plugins/` contain zero `__pycache__` directories.
- The implementation tree and moderation-parity tree recorded under `/tmp` are absent.
- The protected task and `.vscode/` remain pre-existing untracked paths. Git has no tracked diff for either path.

The initial workspace record identifies both protected paths as pre-existing.
No baseline content snapshot exists here to prove their full history.
This review made no writes to either path.

Repository-level `git diff --check` reports three context-marker warnings in the Decisions patch file.
They occur at `plugins/gemini-decisions/patches/gemini-decisions.patch:1040`, line 1041, and line 1052.
Each line encodes the required patch context space before native tab indentation.
These warnings do not identify added whitespace in the applied Go source.
The other five repository checks produce no diagnostics.

This review independently checked diffs, native source, hunk identity, formatting, SHA-256 parity, artifact timestamps, and cache absence.
It reused the build, unit-test, vet, and browser results in `research/v0-2-27-implementation-report.md:41`, line 57, and line 65.
It did not rebuild products, rerun unit tests, or repeat the browser gate.
The reported runtime results therefore remain implementation evidence.
The independent checks found no contradiction that requires another execution gate.

Grok source extraction omitted Vue script content and altered literal markup.
The review used unauthenticated raw HTTP reads of the same immutable commit for exact source checks.

The only repository file written by this review is this report.
