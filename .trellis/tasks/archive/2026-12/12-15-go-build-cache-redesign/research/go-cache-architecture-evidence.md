# Go Build Cache Architecture & Toolchain Probe Evidence

- **Date**: 2026-12-16
- **Toolchains**: `go version go1.27.4 darwin/arm64` and `go version go1.27.5 darwin/arm64` (CI pins `go-version: "1.27.5"` on `ubuntu-latest`). `diff -q` returned `0` across `work/{buildid,gc,exec}.go`, `load/{flag,test}.go`, `test/test.go`, and `cache/cache.go` between Go `1.27.4` and `1.27.5`.

## 1. Submodule Alignment Audit

All 13 build-kit files (`scripts/build.py`, `tests/support.py`, `tests/test_build.py`, `tests/test_installer_test.go`, `.github/workflows/build.yml`, and 8 files under `scripts/installer/`) are 100% SHA-256 identical across the parent repo and all 6 submodules in `.gitmodules`:
`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-mistral-provider`, `sub2api-plugin-template`, `sub2api-quota-extension` (`mismatches=0`).

No file outside `scripts/build.py:88-90` calls `tests/support.py` or `test_entries` across all 7 repositories.

## 2. Primary Codebase Anchors

- **`scripts/build.py`**:
  - `L1-27`: top-level stdlib imports end at `L16` (`sys.dont_write_bytecode = True` is currently absent; add right after `L16` to prevent `.pyc` files when invoked without `-B`). Constants: `TARGETS`, `PTERM = "github.com/pterm/pterm@v0.12.84"`, `GO_BUILD_FLAGS = "-trimpath -gcflags=all=-dwarf=false"`, `INSTALLER_GCFLAGS = "-dwarf=false -buildid="`.
  - `L88-90`: `test_entries()` loads `ROOT / "tests/support.py"` via `runpy.run_path` and passes `INSTALLER_GCFLAGS` as the 7th argument.
  - `L106-130`: `prepare_installer()` initializes module `sub2api-plugins-installer` (`L111`) and runs `go get` / `go mod tidy` (`-mod=mod -trimpath -gcflags=all=-dwarf=false`) and `go list -m -json all` on shared `GOCACHE`.
  - `L178-186`: `build_environment(tag)` strips `GOOS`, `GOARCH`, and `CGO_ENABLED`, sets `GOFLAGS=f"-mod=readonly {GO_BUILD_FLAGS}"`, `PYTHONDONTWRITEBYTECODE="1"`, `SUB2API_BUILD_VERSION`, `SUB2API_PNPM`, and Corepack vars, inheriting ambient `GOCACHE` and `GOMODCACHE`.
  - `L197-215`: `server()` compiles `./cmd/server` (`-tags=embed -trimpath -ldflags=-s -w ...`) on shared `GOCACHE`; `embed_payloads()` (`L206-215`) currently uses `gzip.open(..., "wb")` (`L214`), which writes wall-clock `mtime` into the 4-byte gzip header (`[4:8]`), invalidating `//go:embed` installer `go test` result caching across runs even for identical server binaries. Changing to `gzip.GzipFile(filename="", mode="wb", fileobj=raw, mtime=0)` makes `.gz` payloads deterministic.
  - `L218-238`: `prepare()` builds frontend, runs plugin tests (`common=False`, `L232`), runs `go vet` (`L233`), runs `prepare_installer()` (`L234`), builds `common_targets()` servers (`L235-236`), calls `embed_payloads()` (`L237`), and runs `test_entries(root, tree, env, staging, common=True if root in plugins else None)` (`L238`).
  - `L241-249`: `installer()` stages payloads (`L244`), inherits shared `GOCACHE` (`L247`), and runs `go build -gcflags=-dwarf=false -buildid= -trimpath -ldflags=... -o binary .` (`L248`).
  - `L275-281`: `resume()` runs `prepare`, remaining `server` targets, `installer` targets, and `publish`.
- **`tests/support.py`**:
  - `L8`: `COMMON_TESTS = {"test_build.py", "test_installer_test.go"}`.
  - `L11-14`: `test_entries(owner, tree, env, run, installer, common, installer_gcflags)` copies `env` directly when setting `SUB2API_SOURCE`, `SUB2API_ASSETS`, and optional `SUB2API_INSTALLER_SOURCE`.
  - `L44-47`: runs `.py`, `.go` (`go run`), and `.cjs` entries with `cwd=owner`.
  - `L63-69`: runs `go test -tags=unit -failfast -run <pattern> .` on shared `context`, inserting `-gcflags=<installer_gcflags>` and `-ldflags=-X sub2api-plugins-installer.buildVersion=<ver>` only when `target == "installer"`.
- **`tests/test_build.py`**:
  - `L18-20`: dynamically loads `scripts/build.py` via `importlib.util`; setting `sys.dont_write_bytecode = True` before `exec_module` prevents `scripts/__pycache__/*.pyc` when run directly without `-B`.
  - `L34-44`: currently allocates a throwaway `TemporaryDirectory` `GOCACHE` per `BuildTests` run (`58.80 MiB` cold stdlib waste per run, executed during every `scripts/build.py` run too) — to remove so `BuildTests` shares the single native `GOCACHE` directly with `GOWORK="off"`.
  - `L84-100, 280-286`: currently embeds random `str(root / "events")` paths and `owner.name` literally into generated `test_b.go`, `test_c_first_test.go`, and `test_installer_test.go` source strings, causing `+16.58 MiB/run` (`194` files) of single-use `go run` executables and `go test` archives — to replace with `os.Getenv("SUB2API_TEST_EVENTS")` and `filepath.Base(filepath.Dir(os.Getenv("SUB2API_ASSETS")))`.
  - `L292-312`: currently writes `64 KiB` random payload and scans `self.gocache` — to replace with `go test -x` trace verification on the installer `go test` call (`compile -o $WORK/bNNN/_pkg_.a ... -p sub2api-plugins-installer ... -buildid=` present and zero `cp $WORK/bNNN/_pkg_.a ` lines), restoring `[b"built output"] * 2` on `test_standalone_build` and checking deterministic gzip `mtime == 0` (`[4:8] == b"\x00\x00\x00\x00"`) in `runner`.
- **`.github/workflows/build.yml`**:
  - `L58-61`: Job `env:` declares `GOMODCACHE`, `GOCACHE`, `pnpm_config_store_dir`.
  - `L104-122, 156-169`: Split `dependencies` (`GOMODCACHE` + `pnpm_config_store_dir`, lockfile key) and `gocache` (`GOCACHE`, primary key with `go.mod`/`go.sum`/`scripts/build.py`/`github.sha`/`platforms` + two-level `restore-keys`), both `Save` steps after `Upload artifacts` and before `Publish Release`.

## 3. Empirical Go 1.27.4 & 1.27.5 Toolchain Probes

1. **Per-package cache opt-out (`work/buildid.go:661-776`, `work/gc.go:106-108, 125`)**:
   - When `-gcflags="-dwarf=false -buildid="` omits the compiler build ID placeholder, `work/buildid.go:711-714` returns `nil` before `c.Put(a.actionID, r)` (`L736-755`), skipping archive writes on both `DiskCache` and `GOCACHEPROG`.
   - With `go test -x`, `compile -o $WORK/bNNN/_pkg_.a ... -p <pkg> ... -buildid=` still runs on both cold and warm caches while `cp $WORK/bNNN/_pkg_.a ` is omitted (whereas without `-buildid=`, cold/changed runs emit `cp $WORK/bNNN/_pkg_.a ...-d # internal` and warm runs skip `compile`).
2. **Per-package flag scoping (`cmd/go/main.go:316-317`, `test/testflag.go:227`, `load/flag.go:43-100`, `load/test.go:204-215, 290-292, 319-324`)**:
   - `GOFLAGS` applies before CLI flags; `PerPackageFlag.For` keeps the last match, so dependencies retain `-dwarf=false` and share `GOCACHE` with zero recompilation.
3. **Env-sourced test fixtures with `-trimpath` (`work/exec.go:277-313, 428-430, 1546-1586`, `run/run.go:174-175`)**:
   - With `-trimpath`, Go omits `dir <p.Dir>` from `buildActionID` and `linkActionID`. When `test_b.go` reads `SUB2API_TEST_EVENTS` and `SUB2API_ASSETS` from env instead of embedding random temp paths, `go run` across distinct temp directories gets a **100% cache hit (`+0` files, `+0` bytes)** even with absolute `.go` paths and no `go.mod`.
   - For `go test` on `fixture/internal/eval` across distinct temp directories with different `SUB2API_TEST_EVENTS`, Go reuses the compiled archive (`0` recompiles), re-executes the test cleanly because `os.Getenv("SUB2API_TEST_EVENTS")` changes `testlog`, and adds only `+6` files / `+1,228` bytes.
4. **Installer `go test` version invalidation (`testing/testing.go:2499,2593,2816-2834`, `test/test.go:1578-1594,1851-1909,2018-2043,2185-2218`)**:
   - `tests/test_installer_test.go:25-31` is the sole `TestMain` across all 7 repositories. Passing `-ldflags=-X sub2api-plugins-installer.buildVersion=<ver>` on installer `go test` fixes version-only cache invalidation on both Go `1.27.4` and `1.27.5` while keeping unchanged runs `(cached)`.
5. **Codebase-wide sweep findings**:
   - Checked all 6 plugins' 27 Go tests, 5 Vue tests, 1 CJS test, 3 manual helpers, and all patches: zero other dynamic `.go` generators, zero other temp `GOCACHE` dirs, zero other `TestMain` functions.
   - Spec sweep found one conflicting manual-`go` instruction in `.trellis/spec/backend/gemini-decisions.md:301-302` (`Run unfiltered go test -mod=readonly -tags=unit -count=1 and go vet -mod=readonly -tags=unit on all five packages.`), alongside `.trellis/spec/backend/minimal-linux-delivery.md` (`L130-131, 184-191, 323`; currently `32,299` bytes `<= 32,768`) and `.trellis/spec/backend/quality-guidelines.md` (`L21-26, 47`).
