# Delivery and Patches

## Own repository and test boundaries

The parent repository owns `.trellis/`, shared build and installer code, and registered plugin submodules under `plugins/`.
Each plugin owns its `patches/`, flat `tests/`, data-only `assets/`, and plugin license inputs.
Keep submodules free of `.trellis/` or agent folders, and do not add a root Go module or `docs/` tree.
Skip initialized plugins without top-level `patches/*.patch` files during combined builds.

Keep new plugin tests and fixtures out of production patches.
Patch an existing upstream test fixture only when a documented plugin contract changes that native assertion.
Keep all test suites and helpers directly inside flat `tests/` with no subdirectories.
Keep manual container helpers under `tests/native_*` outside automatic `test_*` discovery.
Declare `// sub2api-package: <native path>` in every `test_*_test.go` (`installer` for installer tests) to preserve private package access.
Stage flat `test_*.test.ts` suites inside temporary upstream `frontend/src/` and clean them after each Vitest run.

## Use one aligned build kit

Keep the shared build kit identical across the parent repository, template, and all plugin submodules.
Run every Go build, vet, and test exclusively through `python3 scripts/build.py`.
Do not run manual `go build`, `go vet`, or `go test` because raw workspaces lack patched source and staged suites.
Run common build and installer tests once per build, never once per combined plugin.

Use `SUB2API_BUILD_STAGE` and `SUB2API_BUILD_PLATFORMS` inside one CI job, rejecting invalid platform lists before source download.
Upload raw final executables without archive wrappers, and save caches before optional same-job Release steps.
Keep dependency caches (`pnpm_config_store_dir` and `GOMODCACHE`) separate from `GOCACHE`, and never cache patched trees or `node_modules`.

## Preserve upstream compatibility and patch hygiene

Do not introduce breaking changes to upstream Sub2API contracts or unrelated platform behavior.
Follow [Tool Use](../guides/tool-use.md) when inspecting applied upstream patches in an isolated checkout.
Review upstream changes semantically first, and delete plugin code superseded by new upstream helpers instead of rebasing hunks mechanically.
Do not add upstream version gates or multi-version shims.
Keep active upstream release tags only in `.github/workflows/build.yml` and `README.md`, never in specs or runtime code.

Resolve the upstream tag once from `UPSTREAM_TAG` or the public release API without credentials or fallback.
Generate `-U3` LF unified diffs and format changed Go files with `gofmt -w`.
Preserve Git binary hunks for binary or CRLF assets.
Apply sorted patches with `git apply --binary` at exact context, failing immediately with zero auto-merge or weaker-context retry.

## Preserve licenses and fork history

Follow [Writing](../guides/writing.md) for attribution and [Git Workflow](../guides/git-workflow.md) for commits.
Plugin adaptations and the template use `LGPL-3.0-or-later` with unmodified standard FSF LGPLv3 text in root `LICENSE`.
The parent build and installer code retains `MIT` in root `LICENSE` and states license scope in Chinese `README.md`.
Keep verbatim upstream and dependency notices under `licenses/` without adding generated summary notice files.
Sync `plugins/codex-candy-eval` upstream releases via a two-parent merge commit verified with `git rev-list --parents -n 1 HEAD`.

## Package and install safely

Apply [Runtime Artifacts](../build/runtime-artifacts.md) when publishing `dist/build/<os>-<arch>/`.
Stage the complete output set on the destination filesystem and swap with one atomic rename.
Restore the old directory at its original path if publication fails.
Embed only compressed server programs and verbatim license texts inside each installer payload.
Require `zstd >= 1.5.0` in `scripts/build.py` to encode standalone `linux-<arch>.zst` frames and `--patch-from` `<system>-<arch>.patch.zst` deltas against the matching uncompressed Linux server binary.
Pin `github.com/klauspost/compress` in `prepare_installer` from upstream `backend/go.mod` and decode embedded payloads with `WithDecoderConcurrency(1)`.
Keep `scripts/installer` free of `net/http` imports and run `/health` and `/setup/status` readiness probes over plaintext HTTP/1.0.

Probe installed and staged binaries with `-version` and verify ELF, Mach-O, or PE format before replacement.
Warn once and require explicit confirmation on mismatch or unresolved probes, keeping a printed private backup.
Handle Docker container IDs, existing native launchers, and Apple `/app/storage/runtime/sub2api` without stopping PostgreSQL or Redis.
Verify `/health` and `/setup/status` return HTTP 200 without redirects after replacement and after rollback under a separate recovery context.
State clearly that program rollback does not reverse SQL database migrations.

Wrong: run manual `go test`, add runtime version branches, or copy partial binaries into `dist/build/`.
Correct: verify through `python3 scripts/build.py`, adapt semantically without version gates, and publish via one atomic rename.
