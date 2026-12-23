# Implementation Plan: v0.2.32 Adaptation and Pure Black-Box 7-Repo Test Compliance

> Execute Stages 1-5 only after Stage 2 approval and `task.py start`. Follow `design.md` `R1`-`R10` and `research/v0232-plan-evidence.md` §3-4. Run Go only via `python3 -B scripts/build.py`. Clean scratch via `/usr/bin/trash`. No `git commit` or `push` before Stage 3 approval.

## Stage 1 - Minimal production cleanup (`design.md` §3)

1. Edit ONLY `plugins/sub2api-mistral-provider/patches/0002-runtime-install.patch:45` (`+var acpReleaseURL` -> `+const acpReleaseURL`).
2. Confirm `0` new edits across `8x scripts/installer/*.go` (7 repos), `scripts/build.py`, `tests/support.py`, `codex 0001..0007`, `gemini-decisions`, `gemini-signature-rectifier`, `mistral 0001/0003/0004/0005/0006`, and `quota-extension.patch`.

## Stage 2 - Pure black-box test rewrite (`research/v0232-plan-evidence.md` §4)

Execute every file-level replacement in `v0232-plan-evidence.md` §4 against unmodified production boundaries:
1. **Shared kit (7x identical, §4.1)**: `tests/test_installer_test.go` (stdlib ONLY, pre-delay `writeState`, delete `:613,616` `wanted`) and `tests/test_build.py` (`:222,257,349,399`).
2. **`codex-candy-eval` (§4.2)**: `tests/test_ui.cjs`, 9 Go suites (`State()` outside `mu`, fresh subprocess reloads, `CurrentInspectionState()` with non-nil `Load` in all 6 fixtures + `synctest.Test`/`defer StopInspection()`/`20s` poll-aligned deadlines on `:25-208,:518-610,:676-745`, golden case `0` + `"claude-haiku-4.5"`, delete `FP:115-123,251,264-271` & `fingerprintSuite`), `native_inspection_fixture.py:48-51` glob, 9-model `native_fixture_supplier.py`.
3. **`gemini-decisions` & `gemini-signature-rectifier` (§4.3)**: 4 Go suites (`repo` direct return, `"request_error"` status `0` at `:449-464`, exact `24 * time.Hour` LA interval, `routes_test.go` `not_found_error` + `GetIngressRejectReason`) and `test_rectifier_settings.test.ts:85-91`.
4. **`sub2api-mistral-provider` (§4.4)**: 5 suites (`serveACPRelease` prefix strip, `extraEnv` split counters + MCP bearer substring checks, `OpenAIGatewayService` `429` `1300`, stream/non-stream `"truncated"` without unexported sentinels including `:674-675,699-700`, keep `:1257-1259` cancel, regular ZIP traversal, `root3`, held `loader` `99%`, SHA-256 key literal `:715,728`, `synctest.Test` `15m` expiry, `persistedWrites` `0/0/1/1/0`, TTL re-fetch, zero `0006` edits).
5. **`sub2api-quota-extension` (§4.5)**: 4 suites (remove `'Failed'` from `:132,136`, key-echo `useI18n`, `findAll('p')`, `span[tabindex]`, `locale='en'` + `TZ=UTC`, relational `tip.style.top`, delete `TestUpstreamQuotaProviderDependencies` + `:1504`, 13-key literal).
6. **Stage 2 acceptance (`R8`)**: confirm zero remaining `testing.md` violations and one owner per contract.

## Stage 3 - Version pins and docs (`R7`)

1. Update `.github/workflows/build.yml:11` (`default: v0.2.32`) identically across 7 repos (1 SHA-256).
2. Update root `README.md` (`11` lines) and `plugins/sub2api-plugin-template/README.md:17` to `v0.2.32` (Gemini only).

## Stage 4 - Build, verification, and Gate 2 (`R10`, `design.md` §5)

1. Run `UPSTREAM_TAG=v0.2.32 python3 -B scripts/build.py` once after the last edit (`16/16` patches, all selected suites with OS skips reported, 10 fresh binaries).
2. Verify 0 active `v0.2.31`/`v0.2.30` pins, `3` edited + `10` untouched build-kit files identical 7x, standalone/combined `git apply --check --binary` (`16/16`, fuzz `0`, `gofmt -l` empty, `git diff --check` `rc=0`), and 10 mode-`0755` binaries (refreshed SHA-256 register, newer than modified files).
3. Verify Add-on A README parity & zero scaffolding leaks (zero UI edits -> prior 40 Chromium captures stand); run Add-on B Darwin `arm64` smoke (`Sub2API 0.2.32`, `-help` 0, setup `200`, `SIGTERM` exit `0` `< 10s`, zero survivors).
4. Verify zero `__pycache__`/`*.pyc`/`._*`, trash scratch via `/usr/bin/trash`, pass `task.py validate`, and pass independent curated-context Gate 2 (0 blockers).

## Stage 5 - Stage 3 fresh final audit and commits (`R10`)

Run fresh zero-context full-scope Gate 3 (`get_context.py --mode packages`). Commit sequentially (each submodule first, then parent) only after explicit user approval per commit.
