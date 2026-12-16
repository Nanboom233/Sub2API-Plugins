# Redesign Go Build Cache Handling

## Goal

Unify local builds, CI builds, and build unit tests onto one persistent native `GOCACHE`.
Remove disposable Go build caches and cache-busting non-determinism.
Keep embedded installer archives out of `GOCACHE` while preserving dependency reuse and accurate test caching.
Split immutable CI dependency caches from rolling `GOCACHE` across all 7 repositories.

## Parent Task Relationship and Scope Boundary

- **Parent task**: `.trellis/tasks/12-13-mistral-acp-account-create-download` finished Stage 2 verification. Uncommitted parent edits live in `plugins/sub2api-mistral-provider/{patches,tests}/`, `plugins/sub2api-quota-extension/{patches,tests}/`, and 13 `.trellis/spec/*` files.
- **Stage 2 edit scope**: Edit only `scripts/build.py`, `tests/support.py`, `tests/test_build.py`, and `.github/workflows/build.yml`. Copy them byte-identically into all 6 submodules (`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-mistral-provider`, `sub2api-plugin-template`, `sub2api-quota-extension`).
- **Untouched paths**: Parent plugin patches, business tests, `scripts/installer/*`, `tests/test_installer_test.go`, `LICENSE`, `licenses/`, `README.md`, and Trellis/AI hook files stay untouched.
- **Stage 3 spec overlap**: Approved spec edits touch `.trellis/spec/backend/minimal-linux-delivery.md` (`<= 32,768` bytes, currently `32,299`), `.trellis/spec/backend/quality-guidelines.md`, and `.trellis/spec/backend/gemini-decisions.md`. Preserve existing uncommitted parent hunks.
- **Commit ordering**: Stage build-kit commits separately before parent feature commits inside `sub2api-mistral-provider` and `sub2api-quota-extension`.

## Deliverable Contract and Bound Add-ons

- **Deliverable format**: Python (`scripts/build.py`, `tests/support.py`, `tests/test_build.py`) and GitHub Actions YAML (`.github/workflows/build.yml`). Copy all 4 files byte-identically across all 7 repositories.
- **Stage 3 proposed spec edits (require explicit user approval)**:
  - `.trellis/spec/backend/minimal-linux-delivery.md` (`L130-131, 184-191, 323`). Keep final size within `32,768` bytes.
  - `.trellis/spec/backend/quality-guidelines.md` (`L21-26, 47`). Forbid running manual `go` commands directly outside `python3 scripts/build.py`.
  - `.trellis/spec/backend/gemini-decisions.md` (`L301-302`). Remove the conflicting manual `go test` and `go vet` instruction.
- **Target platforms**: `linux/{amd64,arm64}`, `darwin/{amd64,arm64}`, and `windows/amd64`. Build locally and on `ubuntu-latest` CI with Go `1.27`.
- **Bound add-ons**:
  - `Add-on A` (UI, Media, and Documents): **Not applicable**. No UI, media, or user-facing documentation changes.
  - `Add-on B` (Cross-Platform, Compiled, and External-Runtime): **Bound**. Scope covers 5-target cross-compilation, `darwin/arm64` `codesign`, Go `1.27` caches, and `ubuntu-latest` CI.
- **Updated legacy assertions**:
  - Remove retired `installer-gocache` checks in `tests/test_build.py`.
  - Preserve `[b"built output"] * 2` in both `test_combined_build` and `test_standalone_build`, `GOFLAGS`, positional `build()` args, and `root/events` ordering.

## Confirmed Evidence

Persisted in `research/go-cache-architecture-evidence.md`, `research/go-cache-benchmark-evidence.md`, and `research/go-cache-ecosystem-survey.md`:

- All 13 build-kit files match across all 7 repositories with zero SHA-256 differences. `scripts/build.py` is the sole caller of `tests/support.py`.
- Go `1.27.4` and `1.27.5` share identical `work/{buildid,gc,exec}.go`, `load/{flag,test}.go`, `test/test.go`, and `cache/cache.go`.
- Full 5-target isolated `v0.2.29` builds produced `1.27 GiB` (`zstd -3`) cold combined cache and `1.61 GiB` after warm standalone Mistral build. Payload scans found `0/29,574` cache matches against `16/16` positive installer controls.
- Warm builds reused `4,966/5,061` server archives (`98.1%`) and compiled only `main` on all 5 installers (`0` stdlib/PTerm recompiles).
- Both Go `1.27.4` and `1.27.5` `darwin/arm64` builds passed `codesign -vvvv`. Adding `-ldflags=-X sub2api-plugins-installer.buildVersion=<ver>` fixed version-only installer test invalidation.
- `embed_payloads` (`scripts/build.py:214`) writes wall-clock `mtime` via `gzip.open`, busting installer test caching across runs for unchanged server binaries. Setting `mtime=0` makes `.gz` payloads deterministic.
- `tests/test_build.py` previously created a `58.80 MiB` (`17.9s`) throwaway `GOCACHE` per run and baked random temp paths into synthetic `.go` files (`+16.58 MiB/run` growth). Reading paths from env drops `go run` growth to `+0` bytes and `eval` `go test` growth to `+1,228` bytes (`0` recompiles).
- `go test -x` reliably verifies `-buildid=` cache skipping on both cold and warm caches without scanning `GOCACHE`.
- Codebase sweep confirmed zero other dynamic `.go` generators, temp Go caches, or `TestMain` functions across all 6 plugins. Only `.trellis/spec/backend/gemini-decisions.md:301-302` instructed manual `go` commands.

## Requirements

- **R1 (Single Persistent Shared `GOCACHE` — `scripts/build.py`, `tests/support.py`, `tests/test_build.py`)**:
  - Keep zero `installer-gocache` overrides and zero throwaway `GOCACHE` directories in production or `tests/test_build.py`.
  - Keep `scripts/installer/*.go`, `tests/test_installer_test.go`, and `//go:embed payloads licenses` untouched.
  - Perform zero `GOCACHE` scanning or external deletion in production or unit-test code.
  - Set `sys.dont_write_bytecode = True` at the top of `scripts/build.py` and `tests/test_build.py` so direct `python3` invocations write zero `.pyc` files.
- **R2 (Zero-Write Installer Flag, Deterministic Gzip & Versioned Test Key — `scripts/build.py`, `tests/support.py`)**:
  - Keep single owner `INSTALLER_GCFLAGS = "-dwarf=false -buildid="` in `scripts/build.py`, applied to installer `go build` and forwarded to `tests/support.py` for installer `go test`.
  - Use deterministic `gzip.GzipFile(filename="", mode="wb", fileobj=raw, mtime=0)` in `embed_payloads` (`scripts/build.py:214`).
  - Pass `-ldflags=-X sub2api-plugins-installer.buildVersion=<ver>` on installer `go test` (`tests/support.py:67`), and omit installer flags from `server()`, `go vet`, and non-installer tests.
- **R3 (Split-Lifecycle CI Caches — `.github/workflows/build.yml`)**:
  - Keep split `dependencies` (`GOMODCACHE` and `pnpm_config_store_dir`, lockfile key) and `gocache` (`GOCACHE`) steps. Key `gocache` on `go.mod`, `go.sum`, `scripts/build.py`, `github.sha`, and `platforms` with two-level `restore-keys`. Keep both `Save` steps after `Upload artifacts` and before `Publish Release`.
- **R4 (Zero-Waste Shared-Cache Unit Tests — `tests/test_build.py`)**:
  - Remove `setUpClass`/`tearDownClass` throwaway `GOCACHE` so `BuildTests` inherits the single shared `GOCACHE` directly with `GOWORK="off"`.
  - Assert every `go build` (before failure injection) and every `go test` inherits the exact caller `GOCACHE` and expected `-gcflags`/`-ldflags`.
  - Assert deterministic `mtime == 0` (`[4:8] == b"\x00\x00\x00\x00"`) on staged `payloads/*.gz` in `runner`.
  - Read event paths from `SUB2API_TEST_EVENTS` and owner names from `SUB2API_ASSETS` inside synthetic `test_b.go`, `test_c_first_test.go`, and `test_installer_test.go` so repeated runs add near-zero bytes to `GOCACHE`.
  - Keep synthetic `plugin/scripts/installer/main.go` embedding `payloads` and `licenses`. Verify zero installer `.a` cache write via `go test -x` (`compile` with `-buildid=` present and zero matching `cp` lines). Keep `[b"built output"] * 2` intact.
- **R5 (7-Repo Alignment and Approved Spec Sync)**:
  - Copy all 4 modified files byte-identically across all 7 repositories.
  - After explicit user approval in Stage 3, update `.trellis/spec/backend/minimal-linux-delivery.md` (`<= 32,768` bytes), `.trellis/spec/backend/quality-guidelines.md`, and `.trellis/spec/backend/gemini-decisions.md`.

## Known Limits and Trade-offs

- Go provides no public per-package cache-skip guarantee. Behavior is verified on Go `1.27.4` and the pinned CI Go `1.27.5`, and guarded by `tests/test_build.py`'s `go test -x` check.
- Warm `unittest tests/test_build.py` runs reuse shared `GOCACHE` entries instead of rebuilding and discarding `58.80 MiB` per run. Warm deltas are `+0` bytes for `test_b` (`go run`) and `+1,228` bytes for `eval` (`go test`). Total warm growth stays under `64 KiB` per run.

## Acceptance Criteria

- [ ] **AC1**: Zero literal `installer-gocache` references and zero throwaway `GOCACHE` directories remain in `scripts/build.py`, `tests/support.py`, `tests/test_build.py`, or `.github/workflows/build.yml` across all 7 repositories.
- [ ] **AC2**: `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest tests/test_build.py` passes in all 7 repositories. Direct `python3 tests/test_build.py` creates zero `__pycache__` files. Consecutive runs on one shared isolated `GOCACHE` prove near-zero Run #2/#3 byte growth (`< 64 KiB/run`) and fast warm wall time.
- [ ] **AC3**: All 4 modified files match byte-for-byte across all 7 repositories. `.github/workflows/build.yml` passes YAML parsing and `bash -n`.
- [ ] **AC4**: Real isolated-`GOCACHE` combined (`v0.2.29`) and standalone (`sub2api-mistral-provider`) builds pass `darwin/arm64` `codesign -vvvv` and write `0` payload samples into `GOCACHE`. Payloads use deterministic `mtime == 0` headers. Builds verify dependency reuse, pass installer test invalidation, and leave ambient host `GOCACHE` untouched.
- [ ] **AC5**: After user approval, `.trellis/spec/backend/minimal-linux-delivery.md` (`<= 32,768` bytes), `.trellis/spec/backend/quality-guidelines.md`, and `.trellis/spec/backend/gemini-decisions.md` match the final contracts with valid links and STE-100 style.
