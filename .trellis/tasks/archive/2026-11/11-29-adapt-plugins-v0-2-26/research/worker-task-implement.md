# Worker task 3: IMPLEMENT Sub2API v0.2.26 adaptation (approved by user)

Callback terminal: t1t1. Only you run `hc send t1t1`; your subagents must never run `hc send`.
Active task: .trellis/tasks/11-29-adapt-plugins-v0-2-26 (status in_progress).

Read first: prd.md, design.md, implement.md in the task dir, plus every file in implement.jsonl, plus both
research reports you wrote. Follow implement.md sections 1-4. You own code, tests, config, and builds.

## In scope for you

1. Quota patch rebase (R1), C2 refresh-key fix (R1a), focused tests (R1b) in `plugins/sub2api-quota-extension`.
   - C2: reuse the native Gemini key expression; do NOT copy a second field list. If the existing upstream code
     shape truly makes reuse impossible without rewriting more than the refresh hunk, stop and report to t1t1
     with the exact reason before choosing a field list.
   - Tests: extend existing test files only. One Vitest case group for C2 (tier_id + last_used_at invalidation
     with equal updated_at; script account stable on last_used_at), one Go assertion for C1 (opsMonitoring +
     upstreamHTTP + upstreamConfig set by ProvideAccountUsageService).
2. `.github/workflows/build.yml:11` default -> `v0.2.26` in root and all 4 submodules (byte-identical, SHA-256 match).
3. `plugins/codex-candy-eval/tests/native_inspection_fixture.py:48-51` -> `v0.2.26`.
4. Build gates: standalone quota build (`UPSTREAM_TAG=v0.2.26`) and argument-free combined root build
   (`python3 -B scripts/build.py`). Then the 1440x900 Chromium UI check (en/zh x light/dark) per implement.md section 4.

## NOT yours (chief handles)

- Root `README.md`, `plugins/sub2api-plugin-template/README.md`, and all `.trellis/spec/**` files. Do not edit them.
- No git commit, push, branch, or credential use. Leave `.vscode/` untouched.

## Code-quality rules (chief will reject otherwise)

- No version checks, compatibility shims, speculative guards, unused constants/env vars, exported internal types,
  pass-through wrappers, single-call helpers, redundant params, duplicate object fields.
- No crowded multi-statement lines, no braceless if/for, keep contract comments in the existing comment language.
- Do not change hunks outside the 5 rejected ones plus the C2 fix and test hunks.

## Safety

- Temp trees and server runs in temporary directories with their own process groups. Kill only process groups /
  exact PIDs you started; never kill by name. `python3 -B`, no Python caches in repo. Clean up afterwards.

## Report

Append an "Implementation result" section to implement.md? NO - write
`.trellis/tasks/11-29-adapt-plugins-v0-2-26/research/v0-2-26-implementation-report.md` with: patch before/after
counts (file sections, hunks, +/- lines) and the exact hunks changed; C2 Node comparison table vs pristine; test
names added and results; workflow SHA-256s; build exit codes, auto-selected tag/commit, binary list with mtimes,
darwin-arm64 `-version`; UI check results (screens, console/page errors, scrollWidth); `git status` of root and
each submodule; cleanup proof. Then `hc send t1t1` a 3-line summary with the report path.
