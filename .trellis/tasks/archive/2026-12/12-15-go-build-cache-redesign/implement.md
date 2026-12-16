# Implementation Plan: Redesign Go Build Cache Handling

> **Strict Scope**: Edit ONLY `scripts/build.py`, `tests/support.py`, `tests/test_build.py`, and `.github/workflows/build.yml` in the parent repository and copy those exact 4 files byte-identically into all 6 submodules (`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-mistral-provider`, `sub2api-plugin-template`, `sub2api-quota-extension`). Keep parent task edits (`plugins/sub2api-mistral-provider/{patches,tests}/`, `plugins/sub2api-quota-extension/{patches,tests}/`), `scripts/installer/*`, `tests/test_installer_test.go`, `LICENSE`, `licenses/`, `README.md`, Trellis/AI hooks, and `.trellis/spec/*` (until Stage 3 approved sync) untouched. Use `PYTHONDONTWRITEBYTECODE=1 python3 -B` for Python calls. No `git commit`, `push`, or `reset`.

## 1. Ordered Steps (Revision Delta on Current Working Tree)

`tests/support.py` and `.github/workflows/build.yml` already match `design.md` and stay as-is; update `scripts/build.py` and `tests/test_build.py`, then sync all 4 files across all 7 repos:

1. **Update `scripts/build.py`**:
   - Add `sys.dont_write_bytecode = True` right after the top-level stdlib imports (`L16`, keeping Ruff `E402` clean).
   - In `embed_payloads` (`L214`), replace `gzip.open(payloads / (target + ".gz"), "wb")` with `gzip.GzipFile(filename="", mode="wb", fileobj=raw, mtime=0)` over `(payloads / (target + ".gz")).open("wb")` so identical server binaries produce deterministic `.gz` files.
2. **Update `tests/test_build.py`**:
   - Replace `import random` (`L9`) with `import re`, and add `sys.dont_write_bytecode = True` right after the top-level stdlib imports (`L15`, before `L20 spec.loader.exec_module(build)`, keeping Ruff `E402` clean).
   - Remove `BuildTests.setUpClass` and `BuildTests.tearDownClass` (zero throwaway `GOCACHE` directory).
   - Simplify `BuildTests.build_env(self, events, **overrides)` (required `events` parameter, zero dead `None` branch) to patch `GOWORK="off"`, `SUB2API_TEST_EVENTS=str(events)`, and per-case overrides while leaving `GOCACHE`, `GOENV`, and `GOCACHEPROG` intact.
   - Update synthetic `test_b.go`, `test_c_first_test.go`, and `test_installer_test.go` templates to read `os.Getenv("SUB2API_TEST_EVENTS")` (and `filepath.Base(filepath.Dir(os.Getenv("SUB2API_ASSETS")))` in `test_b.go`) instead of embedding random temp paths into Go source.
   - Update `runner`:
     - Replace `server_bytes` and `samples` with optional `trace_installer=None`.
     - Assert `("GOCACHE" in env) == ("GOCACHE" in build.os.environ)` and `env.get("GOCACHE") == build.os.environ.get("GOCACHE")` on every `go build` (before injected failure) and every `go test` call.
     - Assert staged `payloads/*.gz` header bytes `[4:8] == b"\x00\x00\x00\x00"` (deterministic `mtime=0`).
     - When `trace_installer is not None` on installer `go test`, run `["go", "test", "-x", *args[2:]]` with `capture_output=True, text=True`, echoing `stdout`/`stderr` to `sys.stderr` on non-zero exit before raising `CalledProcessError` (`minimal-linux-delivery.md:367`), and appending `stderr` to `trace_installer` on success.
   - In `test_standalone_build`: restore `[b"built output"] * 2`, keep synthetic `main.go` embedding `payloads` and `licenses` plus `buildVersion`, pass `trace_installer=traces`, assert `len(traces) == 1`, extract work IDs with quote/Windows-safe `r'compile(?:\.exe)?"? -o "?\$WORK(?:\\+|/)(b\d+)(?:\\+|/)_pkg_\.a\b[^\n]*-p sub2api-plugins-installer\b[^\n]*-buildid='` (`assert work_ids`), and assert `re.search(rf'cp "?\$WORK(?:\\+|/){work_id}(?:\\+|/)_pkg_\.a\b', traces[0]) is None` for each `work_id`.
3. **Sync all 6 submodules**:
   - Copy the exact 4 modified kit files into all 6 submodules, confirm `28/28` SHA-256 identity, `0` `"installer-gocache"` references, and untouched parent patches/business tests.

## 2. Verification Gates (Stage 2 + Add-on B)

1. **Ambient baseline, bytecode hygiene, and 7-repo unit tests**:
   - Record ambient host `GOCACHE` (`du -sk` and file count) BEFORE tests.
   - Run `test_build.py` directly WITHOUT `-B` (`GOENV=off GOCACHEPROG="" GOCACHE="$TMP_ROOT/unit-gocache" python3 tests/test_build.py`) in parent to confirm exit `0` AND `0` `__pycache__`/`.pyc` created under `scripts/` or `tests/`.
   - Run 3 consecutive runs of `tests/test_build.py` against ONE shared isolated `GOCACHE` (`"$TMP_ROOT/unit-gocache"`): record Run #1 (cold), Run #2 (warm), and Run #3 (warm) wall times, file counts, and byte deltas, verifying Run #2 and Run #3 each add `< 64 KiB` (`+0` B from `go run`, `0` recompiles on `eval`).
   - Run `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest tests/test_build.py` in all 7 repos against `"$TMP_ROOT/unit-gocache"` (`7/7` exit `0`).
   - Parse all 7 `.github/workflows/build.yml` files + `bash -n` (`28/28`), verify `28/28` SHA-256 parity, `0` `"installer-gocache"`, `0` CRLF, and Ruff `E4/E7/E9/F` pass (0 new findings vs `HEAD`).
2. **Real-target determinism & build verification (Add-on B)**:
   - Run a real isolated-`GOCACHE` `v0.2.29` build (or isolated working-tree copy) verifying `embed_payloads` produces deterministic `mtime == 0` `.gz` files across two consecutive runs on identical server binaries so real `tests/test_installer_test.go` hits `(cached)` on Run #2 while still invalidating on version or payload change, `darwin/arm64` `codesign -vvvv` exits `0`, and `0` payload samples appear in `GOCACHE`.
   - Trash only `"$TMP_ROOT"` via `/usr/bin/trash`; verify ambient host `GOCACHE` unchanged and `0` `__pycache__`/`*.pyc`/`._*` under `plugins/`, `dist/`, `scripts/`, `tests/`.
3. **Fresh zero-context Gate 2 Audit**:
   - Full `23`-box `delivery-checklist.md` Gate 2 audit (`8` core + `11` catalog + `4` Add-on B; `Add-on A` N/A) plus `get_context.py --mode packages`.
4. **Stage 3 Approved Spec Sync**:
   - Only after explicit user approval, update `.trellis/spec/backend/minimal-linux-delivery.md` (`<= 32,768` bytes), `.trellis/spec/backend/quality-guidelines.md`, and `.trellis/spec/backend/gemini-decisions.md` (preserving existing parent hunks), then run read-only spec/link/STE-100 review.

## 3. Rollback

Inspect `git diff` in each repository first, then revert only this task's hunks in `scripts/build.py`, `tests/support.py`, `tests/test_build.py`, and `.github/workflows/build.yml` across parent and the 6 submodules.
