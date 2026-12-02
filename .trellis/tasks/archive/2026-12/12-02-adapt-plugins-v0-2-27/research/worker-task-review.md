# Read-Only Code, Spec, and Anti-Redundancy Review Brief (Sub2API v0.2.27 Adaptation)

Callback terminal: t2kc (`hc send t2kc "<PASS/FAIL + finding count + report path>"`).
Do NOT let any of your own subagents run `hc send`; only you report, and only to t2kc.
Strictly READ-ONLY on all repo code/patches/tests/specs/configs! Write ONLY your assigned report file.
Do NOT run git commits, pushes, `gh`, or GitHub credentials. Leave `.trellis/tasks/12-02-mistral-vibe-acp-plugin/` and `.vscode/` untouched.

## Context to Read

1. `.trellis/tasks/12-02-adapt-plugins-v0-2-27/prd.md`
2. `.trellis/tasks/12-02-adapt-plugins-v0-2-27/design.md`
3. `.trellis/tasks/12-02-adapt-plugins-v0-2-27/implement.md`
4. `.trellis/tasks/12-02-adapt-plugins-v0-2-27/research/v0-2-27-implementation-report.md`
5. Relevant active specs: `.trellis/spec/backend/gemini-decisions.md`, `api-key-quota.md`, `minimal-linux-delivery.md`, `quality-guidelines.md`, `.trellis/spec/frontend/quality-guidelines.md`, `.trellis/spec/guides/index.md`.

## Exact Diffs to Inspect

Inspect the actual working-tree `git diff` across root and all 5 submodules:
- Root: `.github/workflows/build.yml`
- `plugins/gemini-decisions`: `patches/gemini-decisions.patch`, `tests/test_gemini_decisions_service_test.go`, `tests/test_gemini_decisions_handler_test.go`, `.github/workflows/build.yml`
- `plugins/sub2api-quota-extension`: `patches/quota-extension.patch`, `tests/test_quota_editor.test.ts`, `.github/workflows/build.yml`
- `plugins/codex-candy-eval`: `tests/native_inspection_fixture.py`, `.github/workflows/build.yml` (and verify `patches/*.patch` untouched)
- `plugins/gemini-signature-rectifier`: `.github/workflows/build.yml` (and verify `patches/*.patch` untouched)
- `plugins/sub2api-plugin-template`: `.github/workflows/build.yml`

## Review Dimensions (Be Ruthless, Fact-Based, Exact `file:line` Evidence)

1. **Design & Spec Compliance**:
   - `gemini-decisions.patch` D1: Verify `writeAuditError` selection (`googleSecurityAuditError` vs `h.anthropicSecurityAuditError`), exact placement immediately after `account := selection.Account` before `accountRelease := selection.ReleaseFunc` / slot wait / profit revalidation (matching `gateway_systemone.go:164`), exact `selectionReleaseFunc(selection)` argument, immediate `return`, zero double-release risk, failover-loop re-entry soundness.
   - `gemini-decisions.patch` D2: Verify `case "gemini_decisions"` inside `extractContentModerationInputCore`, nil check on `keywordParts`, `*keywordParts = append(*keywordParts, parts...)`, media exclusion preserved, literal `<system-reminder>` retained.
   - `gemini-decisions.patch` hunk hygiene: Verify ONLY intended hunks changed (check why `billing_service.go` offsets changed — is it purely benign git-diff rebase on v0.2.27 or any unintended change?), count stays 10 file sections / 18 hunks.
   - `quota-extension.patch` A2: Verify ONLY `CreateAccountModal.vue` `resetForm()` changed, retaining both new upstream threshold resets and `quotaScript.value = ''`, and all other 98 hunks are byte-identical (32 file sections / 99 hunks).
   - Note: `README.md`, `plugins/sub2api-plugin-template/README.md`, and `.trellis/spec/backend/*.md` are intentionally deferred to Step 6 (main agent after this review) — do NOT flag them as missing from Steps 1–5.

2. **Anti-Redundancy & Code Bloat Audit**:
   - Check EVERY added/changed line in patches and tests for:
     - Pass-through wrappers, single-call helpers (e.g., check `clickButton` in `test_quota_editor.test.ts`, new helpers/structs in `test_gemini_decisions_handler_test.go`), redundant parameters, duplicate object fields, dead branches, unused constants/imports/vars.
     - Repeated guards or duplicated flows that should match one native pattern.
     - Duplicate or bloated tests asserting the same behavior twice; tautological tests (mentally delete the fix — does the test actually FAIL?).
     - Crowded multi-statement lines, braceless `if`/`for` blocks, missing contract comments, or unmounted Vue test wrappers (must unmount in `try ... finally`).

3. **Build, Timestamps, Parity, and Hygiene Audit**:
   - Verify 13 shared build-kit files SHA-256 parity across all 6 repos.
   - Verify published binaries under `dist/build/`, `plugins/gemini-decisions/dist/build/`, and `plugins/sub2api-quota-extension/dist/build/` exist (10 each) and have mtimes strictly newer than the newest edited source/patch/test/workflow file in their respective repos.
   - Verify `codex-candy-eval/patches/*.patch` and `gemini-signature-rectifier/patches/*.patch` have zero diff against `HEAD`.
   - Verify zero `__pycache__` under `scripts/`, `tests/`, `plugins/`, and zero edits to `.trellis/tasks/12-02-mistral-vibe-acp-plugin/` or `.vscode/`.

## Output Format

Write a structured report with:
- Verdict: `PASS` / `PASS WITH MINOR CLEANUPS` / `FAIL`
- Findings list ordered by severity (`CRITICAL`, `WARNING`, `CLEANUP`), each with exact `file:line`, concrete proof, and minimal recommended fix (or explicit "None").
- Anti-redundancy & test-validity checklist results.
- Parity, timestamp, and hygiene verification summary.
