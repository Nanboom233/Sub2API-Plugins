# Journal - sub2api-plugins (Part 1)

> AI development session journal
> Started: 2026-10-23

---



## Session 1: Automatic plugin build and installer
<!-- trellis-session: v=2 fp=f4afd942bc4c4a6b -->

**Date**: 2026-10-25
**Task**: Automatic plugin build and installer
**Branch**: `main`

### Summary

Complete the automatic Sub2API v0.2.18 plugin build and installer. Record the approved signed work commits.

### Main Changes

- Discover all plugin submodules, apply contextual patches, and build one combined server and installer.
- Keep actual test cases and support code under flat tests/. Retain original license files and remove THIRD_PARTY_NOTICES.txt.
- Record the user rule against unsolicited documents and manifests. Exclude the user-deleted root README.
- The archive command moved the task but failed on an untracked source path. Complete its scoped archive commit as f78f09b.

### Git Commits

| Hash | Message |
|------|---------|
| `6b3d8b6da6692cd7f20e1da0f8238eeb902745c2` | chore(trellis): add portable workflow and agent integrations |
| `9a56c084e274bfa60b07bb46f5c3023ccf746b8d` | feat(build): support automatic Sub2API v0.2.18 composition |
| `1afe6767aab95c13e1296acad0209de76c414303` | feat(build): build all plugin submodules and package installer |

### Testing

- [OK] The default build, focused composition tests, native Go and UI suites, installer tests, and integration vet passed.
- [OK] The refreshed installer passed TestEntryAndEmbeddedPayload. All work and archive commit signatures passed verification.

### Status

[OK] **Completed**

### Next Steps

- Publish plugin revision 9a56c08 before sharing a reproducible remote parent checkout.


## Session 2: API-key quota usage extension
<!-- trellis-session: v=2 fp=14af7892dcb9cfd3 -->

**Date**: 2026-10-26
**Task**: API-key quota usage extension
**Branch**: `feat/apikey-quota-extension`

### Summary

Extend native account usage with upstream quota through a submodule plugin. Failed quota queries remain silent.

### Main Changes

- Add independent upstream usage reads, native field mapping, and existing account-cell rendering.
- Add flat native Go and Vue tests and native Vue discovery in the common build.
- Preserve native provider errors, local usage, refresh behavior, and account scheduling.
- Record the GitHub credential approval rule. Perform only local signed commits during finish work.
- Archive the task. Recover its scoped commit after the native archive command included an untracked old source path.

### Git Commits

| Hash | Message |
|------|---------|
| `c15a45417e93b35372fcbcfdcfe8f1023c4be8cb` | feat(quota): extend native API-key usage reporting |
| `a5f792d90c07511c7abb19a4f8b9ae67faa63f03` | feat(quota): compose API-key quota extension builds |

### Testing

- [OK] Default combined build passed with exit 0: /tmp/sub2api-quota-silent-build.HOVWHm.
- [OK] Both plugin suites, Vue render and refresh cases, frontend type and i18n checks, Go vet, runner tests, and installer tests passed.
- [OK] Independent full-scope review and silent-failure review found no remaining defects.

### Status

[OK] **Completed**

### Next Steps

- Remote publication requires explicit approval for GitHub credential use and pushes.


## Session 3: Complete custom API-key quota scripts on Sub2API v0.2.19
<!-- trellis-session: v=2 fp=8e7962fca85d56c5 -->

**Date**: 2026-10-29
**Task**: Complete custom API-key quota scripts on Sub2API v0.2.19
**Branch**: `feat/apikey-quota-scripts`

### Summary

Add custom quota scripts, inline draft tests, native reset tooltips, and account expiry synchronization. Fix cache invalidation after API-key changes. Update both plugins and delivery to v0.2.19. The default combined build and complete review passed. Recover the archive commit after Trellis referenced an untracked source path.

### Git Commits

| Hash | Message |
|------|---------|
| `2212b3b` | feat(quota): integrate custom scripts on Sub2API v0.2.19 |

### Status

[OK] **Completed**


## Session 4: Synchronize plugins, inspection, licensing, and artifact CI
<!-- trellis-session: v=2 fp=ea7b45266acf35d9 -->

**Date**: 2026-11-06
**Task**: Synchronize plugins, inspection, licensing, and artifact CI
**Branch**: `feat/plugin-build-inspection`

### Summary

Synchronize eval and inspection, correct licensing, deliver five-platform standalone and combined installers, and unify cached single-job CI with SDK uploads and delete-and-recreate Release publication.

### Main Changes

- Synchronize eval with upstream v0.4.4, update inspection defaults, secret placeholders, and verdict notifications, and correct LGPLv3/MIT license scopes.
- Deliver five-platform standalone and combined installers and add the public sub2api-plugin-template repository and submodule.
- Unify all four build.yml workflows into one cached build-release job with SDK raw artifact uploads and gh release delete --cleanup-tag --yes before gh release create.
- Squash all 11 CI commits across all four repositories into one signed commit per repository (eval 4e6d167, quota a6c145c, template b3c40dd, parent 2fc4e90).

### Git Commits

| Hash | Message |
|------|---------|
| `66f17f75726c3fadd9a5bf8d0bc2924378d755e4` | feat(build): deliver portable combined plugin installers |
| `2fc4e904eb83f13e63a833d4a9be34e7f77f3a46` | feat(ci): add cached single-job platform builds and release publication |

### Testing

- [OK] Default combined five-platform build, plugin Go/Vue suites, common builder/installer suites, YAML/Bash checks, and four-repository hosted CI runs passed.

### Status

[OK] **Completed**


## Session 5: Bootstrap frontend guidelines and migrate eval Trellis artifacts
<!-- trellis-session: v=2 fp=0c6174676ca959d5 -->

**Date**: 2026-11-07
**Task**: Bootstrap frontend guidelines and migrate eval Trellis artifacts
**Branch**: `main`

### Summary

Populate .trellis/spec/frontend/ guidelines, migrate historical eval task archives and workspace journals into the parent repository, and restore codex-candy-eval to the native plugin layout.

### Main Changes

- Populate all seven .trellis/spec/frontend/ files with source-backed rules and examples for native Vue and embedded evaluation web components, and update stale AGENTS.md references in backend specs.
- Migrate all seven 2026-10 archived tasks (renaming eval's bootstrap archive to 10-11-eval-bootstrap-guidelines) and the codex-candy-eval-plugin workspace journal into the parent repository.
- Remove .trellis/, .claude/, .codex/, .devin/, AGENTS.md, and .gitattributes from plugins/codex-candy-eval, align .gitignore with sub2api-plugin-template, and track .trellis/.template-hashes.json and .trellis/workspace/index.md in the parent repository.

### Git Commits

| Hash | Message |
|------|---------|
| `6009fdd` | docs(trellis): populate frontend specs and migrate eval trellis archives |

### Testing

- [OK] Verified 2026-10 archive listing, byte-identical journal migration, zero template placeholders in .trellis/spec/, ASD-STE100 compliance, and native 48-file layout in plugins/codex-candy-eval.

### Status

[OK] **Completed**


## Session 6: Sync codex-candy-eval v0.4.6 and upgrade baseline to Sub2API v0.2.20
<!-- trellis-session: v=2 fp=fb1ba0823aa611de -->

**Date**: 2026-11-08
**Task**: Sync codex-candy-eval v0.4.6 and upgrade baseline to Sub2API v0.2.20
**Branch**: `main`

### Summary

Restored cross-provider evaluation with unrestricted group selection, single-run fingerprint inspection with mode-aware status placement, name/email wildcard filters, SIWC 1-shot Responses probes, history schema v3, and upgraded all four repositories to Sub2API v0.2.20.

### Git Commits

| Hash | Message |
|------|---------|
| `bef76e1` | feat(eval): sync plugins and specs for Sub2API v0.2.20 |

### Status

[OK] **Completed**


## Session 7: Adapt plugins to Sub2API v0.2.23, fix quota scheduling, and add model defaults
<!-- trellis-session: v=2 fp=6fbb485a02f45325 -->

**Date**: 2026-11-19
**Task**: Adapt plugins to Sub2API v0.2.23, fix quota scheduling, and add model defaults
**Branch**: `main`

### Summary

Adapt both plugins to Sub2API v0.2.23 on Go 1.27.4, integrate quota scheduling and probe memoization, allow SIWC checks under local rate limits, and add gpt-6.2-sol to default degraded model removals.

### Main Changes

- Synchronize default /v1/usage and Goja quota_script exhaustion and recovery into Sub2API scheduling, shared unsupported-probe memoization, and single-read locked account saves with atomic identity CAS (quota f9ba14b).
- Replace full inspection account writes with narrow conditional updates, retain native Gemini and Anthropic stream paths, allow SIWC actions during local rate limits, and append gpt-6.2-sol to default degraded_remove_models (eval 4301252).
- Rebase quota-extension.patch onto Sub2API v0.2.23, repair loadActiveUsage cache config typing, and upgrade workflows, README, and backend specs to v0.2.23 and Go 1.27.4 (parent a338468).

### Git Commits

| Hash | Message |
|------|---------|
| `a338468` | chore: upgrade plugin delivery to Sub2API v0.2.23 |

### Testing

- [OK] Standalone patch checks, UPSTREAM_TAG=v0.2.23 five-platform build (10 binaries), Darwin arm64 -version check, independent trellis-check review, and read-only audit passed.

### Status

[OK] **Completed**


## Session 8: Sync codex-candy-eval v0.4.7 and remove redundant code
<!-- trellis-session: v=2 fp=78c7ee96840e4613 -->

**Date**: 2026-11-19
**Task**: Sync codex-candy-eval v0.4.7 and remove redundant code
**Branch**: `main`

### Summary

Synchronize codex-candy-eval on Sub2API v0.2.23 with upstream v0.4.7 fingerprint detection and UI via a two-parent merge commit, remove redundant code, and document the fork merge rule.

### Main Changes

- Merge upstream cpa-plugin-codex-candy-eval through 9682e76 (v0.4.7) as a two-parent merge commit, porting v0.4.7 detector math, 5,232,052-byte shared_detector.bin, models.json, analyze.json fixture, 3-card Fingerprint UI, and 0.4.7 version and SIWC User-Agent (eval 6fc5b1f).
- Delete dead wrappers, rename *Checked functions to canonical names, embed shared recordMeta, remove url.Values record plumbing, deduplicate AccountTestService SSE and request helpers, and extract inspection test reset helper (eval 6fc5b1f).
- Update codex-candy-eval submodule pointer, synchronize runtime-installation.md for v0.4.7 3-lag sequence acceptance, UI layout, and cpa-siwc-check/0.4.7 header, and document the fork two-parent merge rule in quality-guidelines.md (parent 5fcff51).

### Git Commits

| Hash | Message |
|------|---------|
| `5fcff51` | feat(eval): sync codex-candy-eval v0.4.7 and backend specs |

### Testing

- [OK] Standalone patch checks, codexeval/service/admin/UI unit tests, Playwright Chromium render check (8 px gap, 0 errors), UPSTREAM_TAG=v0.2.23 five-platform build (10 binaries), two read-only audits, and byte-identical tree verification against 90cb278 passed.

### Status

[OK] **Completed**


## Session 9: Add Gemini signature rectifier plugin and adapt to Sub2API v0.2.24
<!-- trellis-session: v=2 fp=06d500fc119e4f4e -->

**Date**: 2026-11-21
**Task**: Add Gemini signature rectifier plugin and adapt to Sub2API v0.2.24
**Branch**: `main`

### Summary

Added independent plugins/gemini-signature-rectifier plugin (Nanboom233/sub2api-gemini-signature-rectifier, default-false toggle, 4-rule RawMessage cleaner, Option B countTokens), refactored plugins/sub2api-quota-extension onto Sub2API v0.2.24 unified buildAccountUsageRefreshKey and single refreshKey caches (-4 hunks / -18 lines), passed standalone/combined v0.2.24 builds, Playwright Chromium visual checks, independent audits, and synced backend/frontend specs.

### Git Commits

| Hash | Message |
|------|---------|
| `0e15db5` | feat(plugins): add Gemini signature rectifier and adapt to v0.2.24 |

### Status

[OK] **Completed**


## Session 10: Sanitize cross-endpoint Gemini signature envelopes and trim rectifier bloat
<!-- trellis-session: v=2 fp=d56bb1fe6718ba66 -->

**Date**: 2026-11-22
**Task**: Sanitize cross-endpoint Gemini signature envelopes and trim rectifier bloat
**Branch**: `main`

### Summary

Upgraded plugins/gemini-signature-rectifier (08174fe) to validate protobuf field-2 and Vertex bare-Tink thoughtSignature envelopes before upstream native Gemini requests, group parallel function calls on retained parts, reuse one request-scoped settings gate across preparation and HTTP 400 recovery, cut 48 lines across patch and tests, synced backend spec, and verified standalone plus argument-free combined Sub2API v0.2.24 builds.

### Git Commits

| Hash | Message |
|------|---------|
| `4fcac15` | fix(plugins): update Gemini signature envelope rectifier and spec |

### Status

[OK] **Completed**


## Session 11: Align template and plugin CI workflows to Go 1.27.4 and Sub2API v0.2.24
<!-- trellis-session: v=2 fp=480c4fad46ab6d5f -->

**Date**: 2026-11-22
**Task**: Align template and plugin CI workflows to Go 1.27.4 and Sub2API v0.2.24
**Branch**: `main`

### Summary

Aligned all five .github/workflows/build.yml files across template, plugins, and root to Go 1.27.4 and default upstream_tag v0.2.24 (SHA-256 a23981a16719), and synchronized minimal-linux-delivery.md.

### Git Commits

| Hash | Message |
|------|---------|
| `5b813d9` | chore(ci): align build workflows on Go 1.27.4 and Sub2API v0.2.24 |

### Status

[OK] **Completed**


## Session 12: Adapt and simplify plugins for Sub2API v0.2.25
<!-- trellis-session: v=2 fp=f7f04dabaf2f8a0b -->

**Date**: 2026-11-25
**Task**: Adapt and simplify plugins for Sub2API v0.2.25
**Branch**: `main`

### Summary

Adapted codex-candy-eval (e09e7f4) and sub2api-quota-extension (e8cc243, -1 file / -8 hunks / -69 added lines via AccountBillingSettingsUpdate, persistProbeFailure memoization, GetHeaderOverrides redaction, dead bulk expiry removal, key-slice deduplication, and billingBaseUrl reuse) to Sub2API v0.2.25, aligned all five build.yml workflows (gemini e774ff7, template a50d153, root 86f12c1), updated root and template READMEs and backend specs, and passed standalone builds, argument-free 5-platform combined build, 1440x900 Chromium UI checks, and cross-agent audits.

### Git Commits

| Hash | Message |
|------|---------|
| `86f12c1` | chore: upgrade plugin delivery and specs to Sub2API v0.2.25 |

### Status

[OK] **Completed**


## Session 13: Adapt plugins to Sub2API v0.2.26
<!-- trellis-session: v=2 fp=da80197aa31f3bad -->

**Date**: 2026-11-29
**Task**: Adapt plugins to Sub2API v0.2.26
**Branch**: `main`

### Summary

Adapted sub2api-quota-extension (0304d2a: rebased 5 hunks on v0.2.26 retaining opsService/opsMonitoring, reused nativeRefreshKey as native_usage for scriptless Gemini API-key accounts, added C1/C2 regression tests), aligned all five build.yml defaults to v0.2.26 (eval 8e7d503, gemini b28fceb, template 91eed29, root efc0950), updated root/template READMEs, Codex manual fixture, and six backend specs, and passed standalone quota build, argument-free combined build, 1440x900 Chromium UI checks, and read-only cross-review.

### Git Commits

| Hash | Message |
|------|---------|
| `efc0950` | chore: upgrade plugin delivery and specs to Sub2API v0.2.26 |

### Status

[OK] **Completed**


## Session 14: Add Gemini Decisions plugin and System One routing
<!-- trellis-session: v=2 fp=22dd1a3bfd59fe84 -->

**Date**: 2026-12-02
**Task**: Add Gemini Decisions plugin and System One routing
**Branch**: `main`

### Summary

Added plugins/gemini-decisions on Sub2API v0.2.26: native POST /v1beta/decisions and Gemini-group POST /v1/systemone routing (10-file patch, 0 overlap with other plugins, 63 top-level flat Go tests). Fixed ownership-key, channel-restriction, prefix, and native-scope edge cases through three review rounds (GLM, DeepSeek, Codex, Flash all PASS). Synced backend specs and README. Plugin commits 3026636 and 85423e0 live in the submodule; root commit bf0b5be. Not pushed; remote repo not created.

### Git Commits

| Hash | Message |
|------|---------|
| `3026636` | chore(build): add standalone Gemini Decisions plugin build kit |
| `85423e0` | feat(gemini): add native Decisions API and System One routing |
| `bf0b5be` | feat(plugins): add Gemini Decisions plugin and System One routing |

### Status

[OK] **Completed**


## Session 15: Adapt plugins to Sub2API v0.2.27
<!-- trellis-session: v=2 fp=89bf6372c75bd50d -->

**Date**: 2026-12-03
**Task**: Adapt plugins to Sub2API v0.2.27
**Branch**: `main`

### Summary

Adapted gemini-decisions (3e3f478: rebased content_moderation_input.go into extractContentModerationInputCore with keywordParts, integrated rejectSelectedAccountIfModerated at native gateway_systemone order, added fast-path and 8 deferred-moderation failover subtests) and sub2api-quota-extension (6a559bf: rebased CreateAccountModal resetForm retaining native threshold resets and quotaScript clearing, added reset Vitest), aligned all six build.yml defaults and 13 shared build-kit files across root and five submodules (eval 2b2b619, rectifier b16ddcf, template 2034c60, root 9a1d9a6), updated root/template READMEs and seven backend specs, and passed unfiltered 5-package Decisions tests, standalone Decisions/Quota builds, argument-free combined build, 1440x900 Chromium UI checks, and three-party independent reviews (GPT, DeepSeek, Gemini inherit).

### Git Commits

| Hash | Message |
|------|---------|
| `9a1d9a6` | chore: upgrade plugin delivery and specs to Sub2API v0.2.27 |

### Status

[OK] **Completed**


## Session 16: Sync Sub2API plugins to v0.2.29 and deliver Mistral provider
<!-- trellis-session: v=2 fp=3d58e94331db682f -->

**Date**: 2026-12-13
**Task**: Sync Sub2API plugins to v0.2.29 and deliver Mistral provider
**Branch**: `main`

### Summary

Committed aligned build-kit perf updates and Sub2API v0.2.29 / Go 1.27.5 sync across all five registered plugin submodules and root (with specs, README, and workflow updates), committed standalone sub2api-mistral-provider locally (build kit + v0.2.29 provider/vibe-acp/quota/UI with live-verified ACP fixes), verified all 20 release binaries and zero-regression test suites, and archived both tasks.

### Git Commits

| Hash | Message |
|------|---------|
| `b715791` | perf(build): disable DWARF and isolate installer GOCACHE |
| `4eb9b75` | chore(plugins): upgrade plugin delivery and specs to Sub2API v0.2.29 |
| `ccef48d` | chore(trellis): update check agents and hooks to read-only review |

### Status

[OK] **Completed**


## Session 17: Redesign Go build cache handling and align 7 repos
<!-- trellis-session: v=2 fp=6824476fdc2e5d92 -->

**Date**: 2026-12-16
**Task**: Redesign Go build cache handling and align 7 repos
**Branch**: `main`

### Summary

Unified local, CI, and build unit-test Go compilation onto one shared GOCACHE using -gcflags="-dwarf=false -buildid=" and deterministic mtime=0 gzip payloads, injected buildVersion via -ldflags for accurate installer test invalidation, split CI dependency and Go build caches across all 7 repositories, synced backend specs within 32 KiB, and archived 12-15-go-build-cache-redesign while leaving 12-13-mistral-acp-account-create-download uncommitted for later follow-up.

### Git Commits

| Hash | Message |
|------|---------|
| `7d1dcf7` | perf(build): share GOCACHE cleanly, split CI caches, and sync specs |

### Status

[OK] **Completed**


## Session 18: Mistral ACP Pre-Creation Download UI, Teleported Tooltips, and Spec Cleanup
<!-- trellis-session: v=2 fp=8ca3de55914d1c06 -->

**Date**: 2026-12-17
**Task**: Mistral ACP Pre-Creation Download UI, Teleported Tooltips, and Spec Cleanup
**Branch**: `main`

### Summary

Shipped pre-creation vibe-acp download UI, submit gate, and body-teleported hover tooltips across sub2api-mistral-provider (2b5c026) and sub2api-quota-extension (0fb0870), pruned non-prescriptive spec remarks (11c6f75), updated parent submodule pointers (93fc8d3), and deferred plugin-wide type and structural slimming to a dedicated new task.

### Git Commits

| Hash | Message |
|------|---------|
| `11c6f75` | docs(spec): align tooltip specs and remove non-prescriptive notes |
| `93fc8d3` | feat(plugins): update Mistral ACP download UI and quota tooltip pointers |

### Status

[OK] **Completed**


## Session 19: Mistral slimming, v0.2.30 rebase, and plugin follow-up fixes
<!-- trellis-session: v=2 fp=f9fd069063427a6b -->

**Date**: 2026-12-21
**Task**: Mistral slimming, v0.2.30 rebase, and plugin follow-up fixes
**Branch**: `main`

### Summary

Slimmed Mistral ACP runtime and types, rebased all six plugins and workflows onto Sub2API v0.2.30, added Mistral background refresh and V1 quota-only channel monitoring, isolated Quota script and passive Gemini UI with atomic cleanup, added Candy origin/header/SIWC guards and Decisions disconnect drain plus subsecond 429 fallback, and synced specs.

### Git Commits

| Hash | Message |
|------|---------|
| `5aa8065` | chore(build): update default workflow tag and README to v0.2.30 |
| `293d466` | docs(spec): align backend and frontend specs with v0.2.30 plugins |
| `6b3927d` | feat(plugins): advance all six plugin submodules to v0.2.30 updates |

### Status

[OK] **Completed**


## Session 20: Sync codex-candy-eval v0.4.9 and expand degraded model defaults
<!-- trellis-session: v=2 fp=7fbe9b4acc359f80 -->

**Date**: 2026-12-22
**Task**: Sync codex-candy-eval v0.4.9 and expand degraded model defaults
**Branch**: `main`

### Summary

Synced codex-candy-eval cumulatively through upstream v0.4.9 and README commit 68e5547, expanded default degraded_remove_models to 9 models, cleaned native-inspection spec, verified five-platform binaries and live Docker E2E.

### Git Commits

| Hash | Message |
|------|---------|
| `01f53ba` | chore(trellis): raise context injection cap to 196 KiB |
| `4677bed` | docs(spec): sync candy evaluation and inspection specs |
| `11dc3c5` | feat(codex-candy-eval): advance submodule to v0.4.9 sync and model list |

### Status

[OK] **Completed**


## Session 21: Adapt plugins to Sub2API v0.2.32 with black-box tests
<!-- trellis-session: v=2 fp=5ba15cc7ba8e7f81 -->

**Date**: 2026-12-24
**Task**: Adapt plugins to Sub2API v0.2.32 with black-box tests
**Branch**: `main`

### Summary

Moved all six plugins and the parent build from Sub2API v0.2.30 to v0.2.32. The only new production edit makes the Mistral ACP release URL a constant. All in-scope test suites now check public boundaries, wire data and unmodified pages instead of private state or prose. Independent fresh-cache builds passed and the ten published binaries match. Submodule commits: candy 889d475, decisions 5da806c, rectifier a7b5e81, mistral 63031fa, template e3951b2, quota 5548d51.

### Git Commits

| Hash | Message |
|------|---------|
| `200ae55` | docs(spec): rebuild project specs on the trellis registry layout |
| `b50d0ba` | chore(build): align plugin revisions and checks with Sub2API v0.2.32 |

### Status

[OK] **Completed**


## Session 22: Mistral ACP Interrupt and Tool-Use Stabilization
<!-- trellis-session: v=2 fp=43b4acdb43b12b98 -->

**Date**: 2026-12-24
**Task**: Mistral ACP Interrupt and Tool-Use Stabilization
**Branch**: `main`

### Summary

Fixed Mistral ACP cold-history routing, streaming exact-name bridging, Round-2 corrective hints, activity-gated keepalive and idle timeouts, typed cause preservation, resumed tool_choice enforcement, and direct HTTP DONE settlement (submodule af97aba, parent f833179). Verified with full 5-platform v0.2.32 build, official live A/B and local high-concurrency/race benchmarks, and an 81-turn live production mistral-custom DeepSeek check.

### Git Commits

| Hash | Message |
|------|---------|
| `f833179` | chore(mistral): bump provider submodule and sync ACP runtime spec |

### Status

[OK] **Completed**


## Session 23: Optimize installer build packaging
<!-- trellis-session: v=2 fp=79a5adead934709d -->

**Date**: 2026-12-25
**Task**: Optimize installer build packaging
**Branch**: `main`

### Summary

Replaced gzip installer payloads with zstd -19 standalone and --patch-from deltas, pinned klauspost/compress from upstream backend/go.mod, removed net/http from installer readiness probes, synced the shared build kit across all six submodules, updated delivery-and-patches spec, and cut total five-platform installer size by 40.18% (442,353,042 B to 264,615,922 B).

### Git Commits

| Hash | Message |
|------|---------|
| `56bd03b` | perf(build): shrink installers with zstd delta and plaintext probes |

### Status

[OK] **Completed**


## Session 24: Open System One Decisions models and add gemini-decision-2 fallback pricing
<!-- trellis-session: v=2 fp=2b18ca7776bf25eb -->

**Date**: 2026-12-25
**Task**: Open System One Decisions models and add gemini-decision-2 fallback pricing
**Branch**: `main`

### Summary

Removed the System One model allowlist and dead resolvedModel plumbing in plugins/gemini-decisions, fixed bridged Composite model_not_found displayModel to report the bare public alias, added exact gemini-decision-2 fallback pricing, updated unit tests and gemini-plugins.md, and verified standalone and combined darwin-arm64 builds through Gate 1, Gate 2, and Gate 3.

### Git Commits

| Hash | Message |
|------|---------|
| `eb8e007` | feat(gemini-decisions): advance submodule and update Decisions spec |

### Status

[OK] **Completed**


## Session 25: Add native usage cost badges to Mistral accounts and trim specs
<!-- trellis-session: v=2 fp=4d77fdec847fa076 -->

**Date**: 2026-12-26
**Task**: Add native usage cost badges to Mistral accounts and trim specs
**Branch**: `main`

### Summary

Show native today-stats request, token, and cost badges in the Mistral account usage cell (submodule 180dae6). Add UI tests for these states and pass the full v0.2.32 build. Remove unneeded implementation details from nine spec files.

### Git Commits

| Hash | Message |
|------|---------|
| `41e83cd` | feat(mistral): advance submodule for native usage cost badges |
| `5eb3e19` | docs(spec): trim non-guiding implementation details from specs |

### Status

[OK] **Completed**


## Session 26: Sync codex-candy-eval upstream v0.4.10
<!-- trellis-session: v=2 fp=c2f371c8ce967627 -->

**Date**: 2026-12-26
**Task**: Sync codex-candy-eval upstream v0.4.10
**Branch**: `main`

### Summary

Synced plugins/codex-candy-eval to upstream v0.4.10 (042c69b) via signed two-parent merge a28c696 and advanced parent pointer in d3f2c92. Added OpenAI Responses audio eval, codex-tui 0.180.0 turn wire format with refreshed codex_context.json, history schema 3->4 migration with history.v3.json backup, and upstream-aligned audio UI with unified flexible list columns and 220px progress bar cap. Verified via uncached 5-platform build, Darwin arm64 smoke, real Vue renders, Gate 2 PASS, and fresh Gate 3 PASS.

### Git Commits

| Hash | Message |
|------|---------|
| `d3f2c92` | feat(eval): advance codex-candy-eval submodule to upstream v0.4.10 |

### Status

[OK] **Completed**


## Session 27: Upgrade Sub2API plugins and build kit to v0.2.33
<!-- trellis-session: v=2 fp=fb1b0a61dc2bb9fd -->

**Date**: 2026-12-28
**Task**: Upgrade Sub2API plugins and build kit to v0.2.33
**Branch**: `main`

### Summary

Adapted all six plugin submodules, workflows, and READMEs to Sub2API v0.2.33, added regression tests, and verified full five-platform build and Darwin smoke.

### Git Commits

| Hash | Message |
|------|---------|
| `915709b` | chore(build): upgrade plugins, workflow, and README to v0.2.33 |

### Status

[OK] **Completed**


## Session 28: Optimize Mistral Vibe ACP concurrency
<!-- trellis-session: v=2 fp=7dd6d6947c6b1fbf -->

**Date**: 2026-12-31
**Task**: Optimize Mistral Vibe ACP concurrency
**Branch**: `main`

### Summary

Multiplex up to 48 active and 48 parked vibe-acp sessions per worker in plugins/sub2api-mistral-provider (a6a3124), deduplicate runtime/gateway/egress paths, verify through scripts/build.py (v0.2.33 five-platform build) and real vibe-acp 3.2.0 + omp loopback checks, and advance parent submodule gitlink (feee544).

### Git Commits

| Hash | Message |
|------|---------|
| `feee544` | perf(mistral): advance sub2api-mistral-provider for ACP concurrency |

### Status

[OK] **Completed**


## Session 29: Upgrade Sub2API plugins and build kit to v0.2.34
<!-- trellis-session: v=2 fp=8b9abed01db40553 -->

**Date**: 2026-12-31
**Task**: Upgrade Sub2API plugins and build kit to v0.2.34
**Branch**: `main`

### Summary

Adapted plugins/gemini-decisions to preserve channel model restriction HTTP 404 via classifyNoAccountSelectionErrorFromGin on Sub2API v0.2.34 (a3434dd), updated workflows across all seven repositories and both READMEs to v0.2.34, advanced all six submodule pointers in aa9d15c, verified unfiltered five-platform builds and Darwin arm64 setup-mode smoke, and passed Gate 2, Gate 3, Gemini Carbon, and GPT-6.3-Astra audits.

### Git Commits

| Hash | Message |
|------|---------|
| `aa9d15c` | chore(build): upgrade plugins, workflow, and README to v0.2.34 |

### Status

[OK] **Completed**
