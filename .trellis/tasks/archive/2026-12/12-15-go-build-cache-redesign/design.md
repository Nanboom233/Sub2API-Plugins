# Technical Design: Unified Zero-Write Native Go Build Cache

Evidence: `research/go-cache-architecture-evidence.md`, `research/go-cache-benchmark-evidence.md`, `research/go-cache-ecosystem-survey.md`.

## 1. Architecture Overview

```mermaid
flowchart TD
    Env["Single Shared Native GOCACHE\nGOFLAGS=-mod=readonly -trimpath -gcflags=all=-dwarf=false\nGo DiskCache.Trim on Close (24h check, 5d+1h expiry)"]
    Env --> Server["server() and plugin tests\nNormal GOCACHE read/write"]
    Env --> BuildTests["tests/test_build.py BuildTests\nShares GOCACHE (GOWORK=off); env-sourced paths -> near-zero growth"]
    Env --> InstTest["tests/support.py installer go test\n-gcflags=-dwarf=false -buildid=\n-ldflags=-X sub2api-plugins-installer.buildVersion=...\nDeterministic mtime=0 payloads; deps shared; main skips Put"]
    Env --> InstBuild["scripts/build.py installer() go build\n-gcflags=-dwarf=false -buildid=\nDeterministic mtime=0 payloads; deps shared; main skips Put"]
```

Neither production code nor `tests/test_build.py` creates throwaway `GOCACHE` directories, scans `GOCACHE`, or deletes cache entries externally. Concurrent local Go processes (`gopls`, parallel builds, other repositories) and `GOENV` or `GOCACHEPROG` setups remain untouched.

## 2. Single-Owner Code Changes

### 2.1 `scripts/build.py`

1. **Bytecode prevention (`after L16`)**:
   - Set `sys.dont_write_bytecode = True` right after the top-level stdlib imports (`L16`, keeping Ruff `E402` clean) so direct `python3 scripts/build.py` invocations never emit `.pyc` files.
2. **Single flag owner (`L24-27`)**:
   - Keep `INSTALLER_GCFLAGS = "-dwarf=false -buildid="` with its English contract comment citing Go `1.27.4`/`1.27.5` `cmd/go/internal/work/buildid.go:696-714`, forwarded to `support["test_entries"]` (`L90`) and `installer()` `go build` (`L248`), with zero `installer_cache` logic.
3. **Deterministic gzip headers (`embed_payloads`, `L206-215`)**:
   - Replace `gzip.open(payloads / (target + ".gz"), "wb")` (`L214`) with:
     ```python
     with (
         binary.open("rb") as original,
         (payloads / (target + ".gz")).open("wb") as raw,
         gzip.GzipFile(filename="", mode="wb", fileobj=raw, mtime=0) as compressed,
     ):
         shutil.copyfileobj(original, compressed)
     ```
   - Identical server binaries now yield byte-identical `.gz` files across runs so installer `go test` hits `(cached)` instead of invalidating on wall-clock timestamps.

### 2.2 `tests/support.py`

- Keep current Stage 2 implementation unchanged: required 7th parameter `installer_gcflags` (`L11`), direct `env` copy without redundant `GOFLAGS` splitting (`L12`), and installer-only `command[2:2]` splice with `f"-gcflags={installer_gcflags}"` and `f"-ldflags=-X sub2api-plugins-installer.buildVersion={context['SUB2API_BUILD_VERSION']}"` (`L64-69`).

### 2.3 `tests/test_build.py`

1. **Bytecode prevention & imports (`L9, after L15`)**:
   - Replace `import random` (`L9`) with `import re`.
   - Set `sys.dont_write_bytecode = True` right after the top-level stdlib imports (`L15`, still before `L17 ROOT` and `L20 spec.loader.exec_module(build)`, keeping Ruff `E402` clean) so running `python3 tests/test_build.py` directly writes zero `scripts/__pycache__` files.
2. **Single shared `GOCACHE` (remove throwaway `TemporaryDirectory` `GOCACHE`)**:
   - Delete `BuildTests.setUpClass` and `BuildTests.tearDownClass`.
   - Simplify `BuildTests.build_env(self, events, **overrides)` (required `events` parameter, zero dead `None` branch) to patch `build.os.environ` with `GOWORK="off"`, `SUB2API_TEST_EVENTS=str(events)`, and per-case overrides (`UPSTREAM_TAG`, `GITHUB_OUTPUT`), preserving the caller's `GOCACHE`, `GOENV`, and `GOCACHEPROG`.
   - Wrap all three real build/execution scopes (`test_combined_build`, `test_standalone_build`, `test_failures_stop_publication`) with `self.build_env(root / "events", ...)`.
   - Inside `runner`, assert `("GOCACHE" in env) == ("GOCACHE" in build.os.environ)` and `env.get("GOCACHE") == build.os.environ.get("GOCACHE")` on every `["go", "build"]` (before injected failure) and every `["go", "test"]` call (before delegating).
3. **Deterministic env-sourced synthetic Go fixtures (eliminate `+16.58 MiB/run` leak)**:
   - `test_b.go`: read `os.Getenv("SUB2API_TEST_EVENTS")` for the output path and `filepath.Base(filepath.Dir(os.Getenv("SUB2API_ASSETS")))` for the owner name (`"alpha"` or `"project"`). All 10 `go run` calls across all runs compile identical Go source and hit `GOCACHE` with `+0` bytes after initial warm-up.
   - `test_c_first_test.go`: read `os.Getenv("SUB2API_TEST_EVENTS")` inside `record(t, value)`. Because `os.Getenv` runs inside `TestFirst`/`TestSecond`, Go reuses the compiled test archive (`0` recompiles) while still re-executing each test for distinct `root/events` paths.
   - `test_installer_test.go`: read `os.Getenv("SUB2API_TEST_EVENTS")` inside `TestCommonInstaller`.
4. **Deterministic gzip check & non-vacuous `go test -x` verification**:
   - Inside `runner`'s installer `["go", "build"]` branch, verify each staged `payloads/*.gz` header has deterministic `mtime == 0` (`read_bytes()[4:8] == b"\x00\x00\x00\x00"`).
   - Remove `server_bytes` and `samples` from `runner` and restore `[b"built output"] * 2` in `test_standalone_build` (matching `test_combined_build`).
   - Add optional `trace_installer=None` list parameter to `runner`. When `trace_installer is not None and args[:2] == ["go", "test"] and Path(cwd).name == "installer"`, run `["go", "test", "-x", *args[2:]]` via `subprocess.run(..., text=True, capture_output=True)`. If `completed.returncode != 0`, write captured `completed.stdout` and `completed.stderr` to `sys.stderr` before raising `subprocess.CalledProcessError` (preserving real failure details per `minimal-linux-delivery.md:367`); on success, append `completed.stderr` to `trace_installer`.
   - Keep synthetic `plugin/scripts/installer/main.go` declaring `import "embed"`, `//go:embed payloads licenses`, `var assets embed.FS`, and `var buildVersion string`.
   - After `build.build(...)` passes in `test_standalone_build`, assert `len(traces) == 1`, extract all work IDs matching the cross-OS / spaced-`TMPDIR` safe pattern `r'compile(?:\.exe)?"? -o "?\$WORK(?:\\+|/)(b\d+)(?:\\+|/)_pkg_\.a\b[^\n]*-p sub2api-plugins-installer\b[^\n]*-buildid='` (`assert work_ids`), and assert for every `work_id` that `re.search(rf'cp "?\$WORK(?:\\+|/){work_id}(?:\\+|/)_pkg_\.a\b', traces[0]) is None`.

## 3. CI Workflow Split-Lifecycle Contract (`.github/workflows/build.yml`)

Keep current Stage 2 split workflow unchanged (`Load/Save dependency caches` on `GOMODCACHE` + `pnpm_config_store_dir`, `Load/Save Go build cache` on `GOCACHE` with `go.mod`/`go.sum`/`scripts/build.py`/`github.sha`/`platforms` primary key + two-level `restore-keys`, both `Save` steps after `Upload artifacts` and before `Publish Release`).

## 4. Proposed Spec Updates (Stage 3, Require Explicit User Approval)

1. `.trellis/spec/backend/minimal-linux-delivery.md` (preserve existing uncommitted parent hunks; stay `<= 32,768` bytes, currently `32,299`):
   - Replace `L130-131` (keep both cache save steps after SDK upload and before `Publish Release`), `L184-191` (split `dependencies` and `gocache` steps and keys; installer builds and tests share `GOCACHE` for dependencies while passing `-gcflags="-dwarf=false -buildid="` so embedded payloads are not cached; installer tests pass `-ldflags=-X sub2api-plugins-installer.buildVersion=<version>`; `embed_payloads` writes deterministic `mtime=0` gzip streams), and `L323`.
   - Retain `L82`, `L159-183`, `L344`, and `L377-378`.
2. `.trellis/spec/backend/quality-guidelines.md` (preserve existing uncommitted parent hunks):
   - Update `L21-26`: require running Go builds, vet, and tests through `python3 scripts/build.py`; forbid running manual `go build`, `go vet`, or `go test` commands directly; confirm build unit tests share the same `GOCACHE` with no throwaway cache directory.
   - Update `L47`: reflect separate dependency and Go build cache restore steps.
3. `.trellis/spec/backend/gemini-decisions.md` (`L301-302`):
   - Replace the conflicting manual `go test -mod=readonly -tags=unit -count=1` and `go vet -mod=readonly -tags=unit` instruction with running all five suites through `python3 scripts/build.py`, removing the direct manual `go` command rule.

## 5. Rollback

Inspect `git diff` in each repository first, then revert only this task's hunks in `scripts/build.py`, `tests/support.py`, `tests/test_build.py`, and `.github/workflows/build.yml` across parent and the 6 submodules (preserving parent patches, business tests, and unrelated edits).
