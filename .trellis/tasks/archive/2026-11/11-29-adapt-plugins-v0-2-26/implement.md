# Implementation Plan: Sub2API v0.2.26 Adaptation

References: [prd.md](prd.md), [design.md](design.md).
Pristine base: `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58`. Use unauthenticated Git and temporary trees outside the repo.

## 1. Rebase the quota patch (R1)

- [x] Apply `quota-extension.patch` with `--reject` to a pristine tree. Merge the 5 rejected hunks per [design.md](design.md): `wire_gen.go`, `account_usage_service.go` imports, `wire.go` parameter and assignment, and `accountUsageRefresh.ts`.
- [x] Re-export the patch. Confirm the counts are still 32 file sections and 99 hunks, and record the `+/-` line delta. Confirm only the 5 hunks changed, plus any test hunks. Then confirm `git apply --binary --check` and `git diff --check` pass standalone and combined (Codex `0001`–`0007` → Gemini → quota).
- [x] Apply the C2 fix inside the refresh hunk per [design.md](design.md). Confirm with a Node comparison against pristine: for a Gemini API-key account without a script, `tier_id`, `oauth_type`, `project_id`, and `last_used_at` changes must now change the key.
- [x] Extend the existing quota tests with the C2 Vitest cases and the C1 provider assertion. Fix any compile breaks. Do not touch unrelated tests.
- [x] Re-run the audit's focused Go commands (quota service/repository, and `-tags unit` native statistics, retry, and Gemini tier tests) in the temp tree.

## 2. Align versions (R2–R4)

- [x] `default: v0.2.25` → `v0.2.26` at `.github/workflows/build.yml:11` in the root and the 4 submodules. Check that all five SHA-256 values match and that the 12 other shared build-kit files stay byte-identical.
- [x] Update root `README.md` (11 lines), `plugins/sub2api-plugin-template/README.md:17`, and `plugins/codex-candy-eval/tests/native_inspection_fixture.py:48-51`.

## 3. Build gates (AC1–AC3)

- [x] Run a standalone quota build: `UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` in `plugins/sub2api-quota-extension`. Expect exit `0`, 10 binaries, and Darwin `arm64` `-version` = `0.2.26`.
- [x] Run an argument-free combined build: `python3 -B scripts/build.py` in the root. Expect exit `0`, auto-selection of `v0.2.26`, all 3 plugin suites and the common suite passing, and 10 binaries under `dist/build/`.
- Codex and Gemini standalone builds are skipped. Their patches do not change, the audit already passed them standalone, and the combined build covers them.

## 4. UI gate (AC5)

- [x] Start the built Darwin server in an isolated temp directory and process group. Run Chromium at 1440×900, scale 2, for `en`/`zh` × `light`/`dark`. Check the accounts table quota cells and reset tooltips, zero console or page errors, and `scrollWidth == innerWidth`. Stop the server by exact PID or process group, then clean up the temp directory.

## 5. Review and spec sync (Phase 3)

- [x] Run a read-only subagent cross-check: rebase hunks vs design contracts, unchanged Codex/Gemini patch hashes, workflow SHA-256 values, binary timestamps newer than the edits, and no remaining active `v0.2.25` pins.
- [x] Update the 6 `.trellis/spec/backend/*.md` baselines. In `minimal-linux-delivery.md:78`, record that `v0.2.26` `VERSION` contains `0.2.25`.
- [ ] Do not commit until the user explicitly approves.

## Rollback Points

- After step 1: `git -C plugins/sub2api-quota-extension checkout -- patches tests`.
- After step 2: revert the workflow, README, and fixture lines.
- If any gate fails: stop, then send the root cause back to the implementing worker.
