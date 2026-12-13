# Real `vibe-acp v3.2.0` Wire Parity & Multi-Iteration Performance Benchmark

- **Date**: 2026-12-03 | **Host**: Darwin arm64 (macOS 27.0.1, 12 logical CPUs), `go1.27.4`
- **Binary Tested**: Official `vibe-acp 3.2.0` (`vibe-acp-darwin-aarch64-3.2.0.tar.gz`, `98,257,768 B`, dynamically fetched from GitHub Releases without hardcoded version/SHA-256)
- **Full Raw Report & Embedded Source**: `<scratch>/acp-parity-and-perf-report.md`

---

## 1. Dynamic GitHub Provisioning (Zero Hardcoded Version / SHA-256)

- `GET https://api.github.com/repos/mistralai/mistral-vibe/releases/latest` resolved `v3.2.0`, selected `vibe-acp-darwin-aarch64-3.2.0.tar.gz`, and returned dynamic `assets[].digest` (`sha256:3427...eaf2`), which matched the downloaded archive byte-for-byte.
- Injected API `403` (`X-RateLimit-Remaining: 0`) and `429` (`Retry-After: 60`) cleanly fell back to `HEAD/GET https://github.com/mistralai/mistral-vibe/releases/latest` redirect (`273.8 ms` median; no API quota consumed; record unverified-digest status when redirect fallback is used).
- **Extraction & First-Run Traps Caught**:
  1. Official tar archive contains a leading `./` root directory entry — extractor MUST accept `./` while still rejecting path escapes and preserving the 4 relative macOS Python framework symlinks (`_internal/Python -> Python.framework/Versions/3.12/Python`, etc.).
  2. First-ever `vibe-acp --version` after extraction took **`20.95 s`** on macOS (OS dyld/code check), whereas warm `--version` took **`307 ms`** and warm worker `initialize` took **`0.8–1.3 s`**. Smoke-test startup deadline must be `>= 60 s` (not `10 s`).

---

## 2. Wire-Packet & Functional Parity (`api_base = "http://127.0.0.1:<port>"` + Minimal `egress.go` vs Direct HTTPS)

- **Observed Auxiliary Requests**: `GET /vibe-control/api/v1/code/managed-config`, `GET /v1/connectors/bootstrap?...`, `GET /v1/models/{id}`, `GET /v1/model-catalog?surface=vibe-code`, plus optional background `title_generation` completion (disabled via `[session_logging] generate_titles = false`) and `model_probe` (`VIBE_TEST_DISABLE_MODEL_PROBE=1`).
- **Main `POST /v1/chat/completions` Parity**:
  - **Matched 100%**: HTTP/1.1 (when Go upstream transport uses HTTP/1.1), method/path after prefix strip, `User-Agent: mistral-client-python/Mistral-Vibe/3.2.0`, `Accept`, `Accept-Encoding`, `Content-Type`, `Content-Length`, native `x-affinity` UUID (preserved unchanged — do NOT re-hash in Go), zero `X-Forwarded-*` headers, and **100% byte-identical JSON request body**.
  - **Remaining Exact Differences**: (1) Go `net/http` canonicalizes header casing (`User-Agent`, `Content-Type`, `X-Affinity`) and header order compared to `httpx2` lowercase; (2) `_self_hosted.py` classifies `127.0.0.1` as self-hosted (disabling GrowthBook/Sentry) and `utility_completion.py` checks exact `https://api.mistral.ai:443` for one fast-model shortcut.
- **Auxiliary Endpoint Traps Caught**:
  1. **`GET /v1/models/{id}`**: Returning `404` without explicit `[[models]]` capability config caused `vibe-acp` to **silently drop images** (`0` upstream images) on `mistral-large-latest` and `pixtral-large-latest`! **Fix**: Explicitly declare `supports_images`, `max_context_length`, and `thinking` inside `[[models]]` in config/profiles AND/OR serve authoritative model cards from `MistralModelSpec`.
  2. **`GET /v1/model-catalog?surface=vibe-code`**: Returning HTTP `200 {"models":[]}` triggered a reproducible **`5000 ms` timeout + `AppServerConnectionClosed` crash** when `session/set_config_option` ran before the first prompt! **Fix**: Always return local `404` for `/v1/model-catalog`.
- **Capability URL Routing**: Background `title_generation` requests omit `x-affinity`, so header-only `x-affinity` routing fails if titles exist. Putting a per-worker/per-lease capability path prefix in `providers.api_base` (`/w/<cap>/v1`) routes all requests (including utility calls) in `O(1)` without reading request body bytes.

---

## 3. Seven Critical Bottlenecks & Bugs Found and Iteratively Fixed

| # | Defect / Bottleneck Found | Measured Before | Concrete Fix | Measured After |
| --- | --- | --- | --- | --- |
| **1** | **Shared `LocalRuntimeHost._mcp_catalog` race under `2×8` sessions/worker** (`_host.py:1082,4619`) | Missing tool batches: `13/16` (shared alias) / `6/16` (unique alias + barrier) at `c=16`; `c=8` throughput `5.10 RPS` | **1 active full request lifecycle per worker** (slot held until async reaper completes; scale concurrency via worker count) | **`0/16` missing batches across all 256 mixed requests (`c=1,4,8,16`)**; `c=8` throughput **`16.46 RPS`** (`3.2×`), `p50` `900 -> 372 ms`, `p95` `1360 -> 740 ms` |
| **2** | **Go HTTP/1 `r.Body` streaming silent early EOF** without full duplex | `2/5000` (normal) & `6/5000` (no-op wrapper) silently dropped final SSE events / `[DONE]` | Call `http.NewResponseController(w).EnableFullDuplex()` before upstream send; on post-header `io.CopyBuffer` error record error + `panic(http.ErrAbortHandler)` | **`0/5000` incomplete responses** (`245,000/245,000` exact tokens); forced upstream abort properly propagates `unexpected EOF` |
| **3** | **Buffered `egress.go` on 8-PNG `4.0 MiB` requests** | `10.19 MB/op`, `122.55 MiB` peak RSS, `p50 = 8.74 ms` (`899 RPS`) | Stream `r.Body` directly (`ContentLength = r.ContentLength`) using capability-path routing + reused HTTP/1.1 upstream transport | **`137 KB/op` (`-98.65%`)**, **`39.23 MiB` peak RSS (`-67.98%`)**, `p50 = 6.88 ms` (`-21.3%`, `1,088 RPS`); HTTP/1.1 upstream `7,278 RPS` vs HTTP/2 `4,975 RPS` (`+46%`) |
| **4** | **4 config RPCs per session (`agent` + `model` + `thinking` + `max_tokens`)** & invalid top-level `thinking` in agent TOML | Config RPC median `105.20 ms` (seq), `1,842.46 ms` (`c=16`); total `p50 = 247.93 ms` (seq) | Put `active_model` + `[[models]]` (`thinking`, `supports_images`, `max_context_length`) inside agent profile TOML; select `agent` once; send `max_tokens` RPC only when specified | Config RPC median **`26.34 ms` (`-75.0%`)**; seq `p50` **`170.46 ms`** (sync reap) / **`91.99 ms`** (final async reap) |
| **5** | **Unlinking profile files at `refs == 0`** raced with `set_config_option` | Second session failed with `Invalid system_prompt_id` | Bounded per-worker LRU profile cache (e.g. `16` entries), lease held through reaper, unlink only on idle eviction / worker exit | **`0` discovery races**, `0` repeated disk writes on hit (`0.075 -> 0.004 ms`) |
| **6** | **Vibe `402` (`2s` reset lookup) & `429`/`503` (`300s` retry loop)** | `402`: `2,090.6 ms`; `429`/`503`: `> 3,002 ms` (`3` attempts before cancel) | Record real status/code/requestID in `sessionBinding` before replying local non-retryable `HTTP 400` to `vibe-acp` | **`34.1–37.4 ms`** from prompt write (`13.1–14.5 ms` after upstream receipt), **1** upstream attempt (`56×` faster on `402`) |
| **7** | **Mode 1 `vibe_http` generic map normalizer overhead** | `c=1`: `0.187 ms`, `4,670 RPS`, `112.7 KB/op`, `1,966 allocs/op` | **Hybrid normalizer**: byte-preserving fast path for scalar-text SSE chunks without tool-choice rewrite; generic `map[string]json.RawMessage` fallback for `thinking` arrays & per-choice `tool_calls` (preserves unknown fields & big ints) | `c=1`: **`0.110 ms`**, **`8,480 RPS` (`+81.6%`)**, **`27.5 KB/op` (`-75.6%`)**, **`426 allocs/op` (`-78.3%`)**; `c=64`: **`18,714 RPS`** |

---

## 4. Additional Verified Runtime Details

- **MCP Tool Usage & Batching Window**:
  - `usage_update` with exact tokens (`111 / 7 / 13 / 118`) arrived `4.7–9.6 ms` **before** the first MCP `tools/call`; immediate `session/cancel` settled in `17 ms` preserving exact `PromptResponse.usage`.
  - However, 3 parallel calls in `Promise.all` arrived at `0 ms`, `48.48 ms`, and `49.88 ms` — proving **`5 ms` quiet / `25 ms` cap is too short**! Increase MCP batch window to **`60 ms` quiet / `150 ms` deadline** (matching real V8 dispatch spread).
- **System Prompt & Isolation**:
  - Custom `prompts/p_<hash>.md` lands inside Vibe's `## Use-case instructions` section alongside Vibe's ~17 KB harness prompt (`17,055` / `21,111` / `66,167` chars for neutral / `4 KiB` / `48 KiB`).
  - **Must isolate `HOME`, `VIBE_HOME`, `XDG_*`, and `TMPDIR`** per worker so `vibe-acp` never scans host `~/.agents/skills/` or `~/.vibe/`.
- **Slash Guard**: Bare `/help`, `/compact`, `/reload` executed locally (`0` upstream calls); bare `/ normal` and guarded `<user_message>\n/help` reached upstream cleanly.
- **Image Pruning**: 10 raw PNGs failed with ACP `-31007`; Go oldest-first pruning to newest 8 delivered exact red channels `[40..180]` upstream.
- **Session Delete Edge Case**: `_session/delete` returns `Session not found` for sessions that never persisted (e.g. rejected inputs); treat as already absent when the runtime already closed that owned session.
