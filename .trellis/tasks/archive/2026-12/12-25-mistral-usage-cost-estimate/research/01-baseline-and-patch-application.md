# 01 · Upstream baseline and patch application

Research task: `.trellis/tasks/12-25-mistral-usage-cost-estimate` (Stage 1).

## Evidence conventions

| Prefix | Meaning |
| --- | --- |
| (no prefix) | File in this repository (`<repo-root>`), read-only. |
| `U:` | Unpatched upstream `v0.2.32` (`git show v0.2.32:<path>`), line numbers from that blob. |
| `A:` | Isolated applied tree `/tmp/sub2api-research-1231/source` = upstream `v0.2.32` + **all** plugin patches, line numbers from the working tree. |
| `P:` | Patch text under `plugins/<plugin>/patches/<file>.patch`, line numbers inside the patch file. |

No repository file was modified. All writes are confined to this `research/` directory and to `/tmp/sub2api-research-1231/`.

## 1. Active upstream tag

The build resolves the upstream tag at build time; it is not pinned in a file.

- `scripts/build.py:35` `resolve_upstream_tag()`; `scripts/build.py:36` reads `UPSTREAM_TAG`; `scripts/build.py:38-44` falls back to `https://api.github.com/repos/Wei-Shaw/sub2api/releases/latest` (`scripts/build.py:39`); `scripts/build.py:45-50` validates the tag with a version regex; `scripts/build.py:51` returns it.
- Workflow default input: `.github/workflows/build.yml:8-12`, `default: v0.2.32` at `.github/workflows/build.yml:11`.
- Documented override: `README.md:123-126` (`UPSTREAM_TAG=v0.2.32 python3 scripts/build.py`).
- Observed live value: GitHub `releases/latest` returned `v0.2.32` published `2026-12-22T03:05:24Z` (query run during this research).
- Local artifacts already built for that tag: `dist/build/darwin-arm64/sub2api-plugins-v0.2.32-darwin-arm64` and `dist/build/darwin-arm64/sub2api-plugins-installer-v0.2.32-darwin-arm64`.

**Tag inspected for this research: `v0.2.32`, commit `998890b2d8841464191cea06a297b27d39adb2f6` (`git log -1` in the clone).**

## 2. How patches are applied

- Plugin discovery: `scripts/build.py:64-82`. The parent repo reads `.gitmodules`, keeps only paths under `plugins/`, requires an initialized submodule (`scripts/build.py:77-78`), and keeps plugins that contain at least one `patches/*.patch` (`scripts/build.py:82`).
- Application: `scripts/build.py:84-91`. For each plugin (sorted path) and each patch (sorted file name), it runs `git apply --binary <patch>` inside the source tree (`scripts/build.py:86-90`); the first failure aborts the build (`scripts/build.py:91`).
- Source stage: `scripts/build.py:247-252`. `git clone --depth 1 --branch <tag>` (`:250`), `git checkout --detach refs/tags/<tag>` (`:251`), then `apply_patches` (`:252`).
- Frontend/test stage: `scripts/build.py:298-323`. Writes `pnpm-workspace.yaml` from the upstream `package.json` `pnpm` block (`:305-310`), `corepack prepare` (`:311`), `pnpm install --frozen-lockfile` (`:312`), `pnpm build` (`:313`), plugin test entries (`:314-315`), `go vet` (`:316`), installer staging (`:317`), server builds (`:318-319`), then common tests (`:321`).

## 3. Isolated inspection tree (source after patch application)

Created and inspected for this task:

```text
/tmp/sub2api-research-1231/source      # v0.2.32 + all plugin patches, in build order
/tmp/sub2api-research-1231/order-test  # v0.2.32 + the same patches with quota-extension before mistral
```

Applied patch set (16 files; order = sorted plugin path then sorted patch name):

| # | Patch | Lines |
| --- | --- | --- |
| 1 | `plugins/codex-candy-eval/patches/0001-evaluation-core.patch` | 3732 |
| 2 | `plugins/codex-candy-eval/patches/0002-evaluation-data.patch` | 156805 |
| 3 | `plugins/codex-candy-eval/patches/0003-vendor-assets.patch` | 486 |
| 4 | `plugins/codex-candy-eval/patches/0004-admin-channel.patch` | 1192 |
| 5 | `plugins/codex-candy-eval/patches/0005-inspection.patch` | 1552 |
| 6 | `plugins/codex-candy-eval/patches/0006-evaluation-ui.patch` | 2978 |
| 7 | `plugins/codex-candy-eval/patches/0007-sub2api-integration.patch` | 210 |
| 8 | `plugins/gemini-decisions/patches/gemini-decisions.patch` | 1455 |
| 9 | `plugins/gemini-signature-rectifier/patches/gemini-signature-rectifier.patch` | 584 |
| 10 | `plugins/sub2api-mistral-provider/patches/0001-platform-catalog.patch` | 837 |
| 11 | `plugins/sub2api-mistral-provider/patches/0002-runtime-install.patch` | 1455 |
| 12 | `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch` | 3682 |
| 13 | `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` | 2839 |
| 14 | `plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch` | 1908 |
| 15 | `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` | 1813 |
| 16 | `plugins/sub2api-quota-extension/patches/quota-extension.patch` | 3583 |

`plugins/sub2api-plugin-template` contributes no patches and is skipped by `scripts/build.py:82`.

All 16 applied with `git apply --binary`. The only output was three trailing-whitespace warnings inside `plugins/codex-candy-eval/patches/0003-vendor-assets.patch` (lines 238, 290, 354), which do not affect the Mistral surface.

### Patch-order sensitivity (empirical)

- The default build order is deterministic (`plugins/*` sorted; `scripts/build.py:86-87`).
- Reversing only the last two plugin sets (quota-extension before mistral) applied cleanly:
  - `plugins/sub2api-quota-extension/patches/quota-extension.patch` applied first,
  - all six Mistral patches then applied with `git apply` success.
- `diff -rq source order-test --exclude=.git` produced **no differences** (byte-identical trees).
- Conclusion: for `v0.2.32`, the mistral ↔ quota-extension order is not a hard textual constraint. Keep the default sorted order anyway; it is what CI and `scripts/build.py` exercise.

### What the applied tree contains beyond upstream

The applied tree is the union of five plugins, so line numbers under `A:` reflect the combined patch set. The files that matter for this task and their owning patch:

| Applied file | Owning patch |
| --- | --- |
| `backend/internal/domain/platforms.go` (Mistral spec) | `P:sub2api-mistral-provider/patches/0001-platform-catalog.patch` |
| `backend/internal/service/provider_profile.go` (Mistral profile) | `P:sub2api-mistral-provider/patches/0001-platform-catalog.patch:791` |
| `backend/internal/service/mistral.go` (new) | `P:sub2api-mistral-provider/patches/0001-platform-catalog.patch:269` |
| `backend/internal/service/mistral_usage.go` (new) | `P:sub2api-mistral-provider/patches/0005-quota-account-policy.patch:1370` |
| `backend/internal/repository/account_repo_mistral_quota.go` (new) | `P:sub2api-mistral-provider/patches/0005-quota-account-policy.patch:199` |
| `frontend/src/components/account/MistralQuotaCell.vue` (new) | `P:sub2api-mistral-provider/patches/0006-admin-ui.patch:792` |
| `frontend/src/components/account/AccountUsageCell.vue` (2 added lines for Mistral + quota-extension restructure) | `P:sub2api-mistral-provider/patches/0006-admin-ui.patch:119,127`; `P:sub2api-quota-extension/patches/quota-extension.patch:2273-2364,2728-2729` |
| `frontend/src/views/admin/AccountsView.vue` (usage/today-stats wiring + quota-extension refresh rework) | `P:sub2api-quota-extension/patches/quota-extension.patch` |

## 4. Commands used to build the isolated tree

```text
mkdir -p /tmp/sub2api-research-1231
cd /tmp/sub2api-research-1231
git clone --depth 1 --branch v0.2.32 https://github.com/Wei-Shaw/sub2api.git source
# from <repo-root>, in sorted plugin order:
git -C /tmp/sub2api-research-1231/source apply --binary <abs path of each patches/*.patch>
```

Verification: `git describe --tags` → `v0.2.32`; `git log -1 --format=%H` → `998890b2d8841464191cea06a297b27d39adb2f6`.
