# Worker task: Sub2API v0.2.27 upstream, patch, compile, and pin audit (READ-ONLY on repo)

Callback terminal: t2kc (send results with `hc send t2kc "<short summary + report path>"`).
Do NOT let any of your own subagents run `hc send`; only you report, and only to t2kc.

## Context

- Repo: `/Users/minami/Code/S/Sub2API-Plugins` (root + submodules under `plugins/`).
  Check `.gitmodules` and `plugins/` to confirm the exact submodule inventory. Since v0.2.26, active plugins are expected to include:
  1. `plugins/codex-candy-eval`
  2. `plugins/gemini-decisions` (newly added on v0.2.26)
  3. `plugins/gemini-signature-rectifier`
  4. `plugins/sub2api-quota-extension`
  plus template `plugins/sub2api-plugin-template` (and note any other directory/submodule if present).
- Previous adaptation (`v0.2.25 -> v0.2.26`) is archived at
  `.trellis/tasks/archive/2026-11/11-29-adapt-plugins-v0-2-26/` (`prd.md`, `design.md`, `implement.md`, `research/`).
  Reuse its audit rigor and format.
- Specs: `.trellis/spec/backend/*.md`, `.trellis/spec/frontend/*.md`, `.trellis/spec/guides/*.md`.
- IMPORTANT: Another parallel session may be active in this repo (see `.trellis/tasks/12-02-mistral-vibe-acp-plugin/`). Do NOT touch, edit, stage, revert, or clean any unrelated files, dirty paths, `.vscode/`, or unrelated processes.

## Goal

Find out exactly what upstream `Wei-Shaw/sub2api` `v0.2.27` changes, breaks, or enables across all active plugins and the shared build kit.

## Steps

1. **Upstream verification (unauthenticated public reads only — NO `gh`, NO git credentials):**
   - Query `https://api.github.com/repos/Wei-Shaw/sub2api/releases/latest` and `https://api.github.com/repos/Wei-Shaw/sub2api/releases/tags/v0.2.27` (or unauthenticated `git -c credential.helper= -c http.extraheader= ls-remote --tags https://github.com/Wei-Shaw/sub2api.git`).
   - If `v0.2.27` does not exist yet on upstream, STOP immediately and report the exact latest tag and available tags to `t2kc`.
   - Record: `releases/latest` tag, published timestamp, `v0.2.27` annotated tag object SHA (if annotated) and peeled commit SHA, commit count, changed-file count, and `+/-` line delta from `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`).
   - Check diffs between `v0.2.26` and `v0.2.27` for: `backend/go.mod` (Go version and dependencies, especially Goja/regexp2/protowire/etc.), `backend/go.sum`, `frontend/package.json`, `frontend/pnpm-lock.yaml`, `backend/cmd/server/VERSION`, and any build/embed/install scripts or Dockerfiles affecting `scripts/build.py` or `scripts/installer/`.

2. **Patch dry-run and compile/static checks in an isolated `/tmp` directory outside the repo:**
   - Clone pristine `v0.2.27` (unauthenticated `git -c credential.helper= -c http.extraheader=`) into a unique `/tmp/sub2api-v0227-patch-audit-XXXXXX` directory.
   - For EVERY active plugin (`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-quota-extension`, and any other plugin with `patches/*.patch`):
     - Count patch files, file sections, hunks, and `+/-` lines.
     - Run `git apply --binary --check` standalone (in lexical filename order) and `git diff --check` on each patch.
     - List EVERY rejected hunk with exact patch file:line, target upstream file:line, exact conflict context, and the exact upstream commit SHA(s) in `v0.2.26..v0.2.27` that caused it.
     - Apply what applies (and where hunks reject, report whether merging the obvious rebase or leaving them fails compilation). Run the same static/compile checks the build uses:
       - `go build -mod=readonly -tags=embed` (or backend compile check before frontend embed)
       - `go vet -mod=readonly -tags=unit` on touched/plugin packages
       - Staged Go tests for each plugin (including `gemini-decisions` unfiltered 5 packages + `TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage`)
       - Frontend `pnpm run check:i18n`, `vue-tsc --noEmit`, and Vitest suites where frontend deps are installed (reuse local Go/pnpm caches read-only, do NOT mutate repo caches).
     - Record every compile error, vet warning, or test failure with exact `file:line` and root cause.
   - Also check the **combined lexical application** of ALL active plugins together (`codex-candy-eval` -> `gemini-decisions` -> `gemini-signature-rectifier` -> `sub2api-quota-extension`), reporting any cross-plugin overlap or new rejection.

3. **Upstream-intent simplification & false-simplification analysis:**
   - Check whether `v0.2.27` introduces upstream helpers, fields, endpoints, or refactors that let us DELETE plugin patch code while preserving 100% of every documented spec contract.
   - Also explicitly list tempting replacements whose contracts do NOT match (false simplifications), citing spec and upstream `file:line`.
   - Give exact hunk/line estimates for any valid simplification.

4. **Peripheral version-pin & repository state scan:**
   - Scan root and ALL submodules under `plugins/` (excluding `.trellis/tasks/archive/` and `.trellis/workspace/` journals) for every active reference to `v0.2.26` or `0.2.26` (all `.github/workflows/build.yml`, `README.md` files, test fixtures like `native_inspection_fixture.py`, `.trellis/spec/**/*.md`, `scripts/`, etc.).
   - Check shared build-kit alignment (`.github/workflows/build.yml` and the other shared build-kit files across root and all submodules, including `plugins/gemini-decisions`!). Report exact SHA-256 parity or any drift.
   - Report current root `HEAD`, branch, dirty working-tree paths (so coordinator knows what belongs to parallel work), and every submodule's gitlink SHA vs worktree HEAD vs remote `main` (local git inspection only, NO network auth).

## Rules

- Do NOT edit any file in the repository except writing your report file.
- No git commits, no pushes, no `gh` CLI, no GitHub credentials.
- Run all clones, builds, and tests ONLY in unique `/tmp` directories outside the repo; clean up `/tmp` directories on completion.
- Kill only process groups you started (never kill by process name).
- Use `python3 -B` / `PYTHONDONTWRITEBYTECODE=1` so no `__pycache__` is created in the repo.
- Leave `.vscode/` and any unrelated dirty paths untouched.

## Output

Write the report to:
`.trellis/tasks/12-02-adapt-plugins-v0-2-27/research/v0-2-27-upstream-and-patch-audit.md`

Include sections:
1. Upstream facts & toolchain/dependency diff
2. Per-plugin standalone & combined apply/compile/test results (with exact SHAs, `file:line`, counts)
3. Simplification candidates (with contract proof and hunk/line estimates)
4. False simplifications (with contract proof)
5. Peripheral `v0.2.26` version pins & shared build-kit SHA-256 alignment
6. Repository / submodule / dirty-tree status
7. Open questions / risks

Then run `hc send t2kc` with a concise 3-line summary and the report path.
