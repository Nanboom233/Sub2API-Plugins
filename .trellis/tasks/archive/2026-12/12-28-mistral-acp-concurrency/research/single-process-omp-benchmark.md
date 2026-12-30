# One Mistral ACP worker: 48 active sessions and 48 parked sessions

Use these limits for the single-worker prototype with the cold-start gate described below.

```go
acpMaxActiveSessionsPerWorker = 48
acpMaxParkedSessionsPerWorker = 48
```

With a limit of 256 file descriptors (FDs), one worker held 48 active and 48 parked sessions together.
All 96 jobs resumed and finished, including a test with 96 different agent files.
The worker used at most 206 FDs in that test.
At 64 plus 64, it reached 256 FDs and lost seven jobs.
At the host's normal limit, 96 plus 96 passed.
These are the highest passing test levels for the two conditions, not universal limits.

**Keep a different MCP alias and bearer token for each session. Serialize cold setup per worker.**
Without the gate, 31 of 32 synchronized jobs failed before they could call the correct tool.
Increasing the session limits alone does not solve this problem.

## Test conditions

On 2026-12-28, the host ran macOS 27.0.1 on arm64 with 12 CPUs and 16 GiB of RAM.
The test used Go 1.27.5, `omp/19.8.14`, and the release binary `vibe-acp 3.2.0`.

- A shallow clone of `Wei-Shaw/sub2api` at `v0.2.33` resolved to `efc24fdc0bc22376cb0c5652960c4637269155b9`.
  Git applied Mistral patches `0001` through `0006` with `git apply --binary`.
  A temporary copy of `scripts/build.py` built a dedicated Go benchmark target.
- Patch `0002` specifies the [release archive](https://github.com/mistralai/mistral-vibe/releases/download/v3.2.0/vibe-acp-darwin-aarch64-3.2.0.tar.gz), but it contains no SHA-256 value.
  The 98,257,768-byte archive matched the [GitHub release asset digest](https://api.github.com/repos/mistralai/mistral-vibe/releases/tags/v3.2.0):
  `3427003aa8d6a06c9a65b0d4e438187f0ac7aabe0d0eb5441fe78005d928eaf2`.
  The extraction omitted the built-in Vibe plugin, as the installer does.
- Each run used a fresh manager. The constructor received `1 << 30` bytes to select one worker.
  This value controlled sizing. It did not constrain host memory.
  The version probe exited before the worker started.
  Each manager started exactly one ACP worker and never replaced it.
- The binary also started its own `vibe-background` helper in the same process group.
  For example, PID 88014 owned ACP and PID 88055 ran the helper.
  Both used the same executable. Only the parent served ACP sessions.
  The process tree therefore contained two OS processes at peak.
- A loopback gateway accepted `POST /v1/chat/completions` on port 47629.
  It called `parseMistralChatRequest`, `forwardViaMistralACP`, and the real manager.
  A custom `HTTPUpstream` accepted only the local mock URL, one test account, and a synthetic bearer token.
  The mock listened on `127.0.0.1:0`. The test bypassed the account scheduler, PostgreSQL, Redis, and remote Mistral services.
  The account concurrency field was 10. The custom transport allowed 200 connections per host except in the pool tests.
- The mock sent SSE `chat.completion.chunk` events with a reasoning delta, content deltas, usage, and `[DONE]`.
  Turn 1 requested `run_typescript` with the session's actual MCP function name.
  The program called `read({"path":"fixture.txt"})`. Turn 2 required the file marker and returned the job ID.
  The normal stream duration was 500 ms. The load comparisons below specify other durations and synchronization delays.

The prototype routed updates, callbacks, and chat requests by session ID or `X-Affinity`.
It routed MCP requests by bearer token.
It buffered early updates and used a profile read lock through agent selection.
It gave pinned resumes priority over cold FIFO requests.
It released active slots after attempt drain and before asynchronous cleanup.
It kept the 30 s park timer and used a 60 s admission budget.
The tests cover this single-worker path, not the full multi-worker and cancellation design.

## 1. The original worker returned eight busy responses per ten clients

Ten real clients started together. Each stream took 2 s.
The baseline used the original `0003` runtime, including the 15 s acquire timeout.
The gateway mapped `mistral_acp_busy` to HTTP 503.
The prototype used the same prompts, mock delay, and client launch procedure.

| Run | Jobs complete | HTTP 200 / 503 | Warm / completed continuations | Peak streams | Wall s | Tree MiB / FDs |
|---|---:|---:|---:|---:|---:|---:|
| Original A | 10/10 | 20 / 8 | 0/10 | 1 | 45.138 | 290.6 / 20 |
| Original B | 10/10 | 20 / 8 | 0/10 | 1 | 44.751 | 310.8 / 21 |
| Prototype | 10/10 | 20 / 0 | 10/10 | 10 | 7.124 | 310.8 / 38 |

| Run | All attempts p50 / p95 ms | HTTP 200 turns p50 / p95 ms | TTFT p50 / p95 ms |
|---|---:|---:|---:|
| Original A | 10974.128 / 15001.462 | 8530.760 / 14862.518 | 7152 / 13473 |
| Original B | 9889.011 / 15022.867 | 8434.094 / 13599.499 | 7065 / 12140 |
| Prototype | 2039.015 / 3975.288 | 2039.015 / 3975.288 | 664 / 2530 |

The clients retried. CLI exit codes alone hid all eight HTTP failures in each baseline run.
In run B, six clients received at least one 503. Two received two each.
The gateway saw 15 first requests and 13 continuation requests for ten jobs.
The prototype reduced wall time by a factor of 6.28 relative to run B.

## 2. The original matcher accepts a real tool result

The isolated home was `/tmp/acp-bench/omp-home`.
The test set `HOME`, `PI_CODING_AGENT_DIR`, the XDG directories, and the temporary directory inside the test root.
The provider in `.omp/agent/models.yml` used `openai-completions`, the loopback base URL, and a synthetic key.
The model had a 128000-token context and a 4096-token output limit.
The client ran from the test workspace with these arguments:

```text
omp -p --no-session --no-title --no-tools --tools read --offline \
  --no-extensions --no-context-files --no-rules --no-skills --no-lsp \
  --no-pty --thinking off --model lab/mistral-large-latest \
  --system-prompt "Read the requested local file once. Report its marker." \
  "Read fixture.txt for job0000 and verify its marker."
```

The gateway captured both complete request bodies before parsing.
Turn 1 contained 3159 UTF-8 bytes. Turn 2 contained 3394 bytes.
Both used Chat Completions, not Responses.
The client added workstation instructions to the system text.
The user message contained two text blocks: a date and directory reminder, then the request.
The client declared only the `read` function with one required string, `path`.

These fields stayed identical: `model="mistral-large-latest"`, `stream=true`, `stream_options.include_usage=true`, `store=false`, `max_completion_tokens=4096`, and `tools`.
The exact 235-byte insertion at the end of `messages` was:

```text
,{"role":"assistant","content":"Reading.....","tool_calls":[{"id":"B79ER0bWu","type":"function","function":{"name":"read","arguments":"{\"path\":\"fixture.txt\"}"}}]},{"role":"tool","content":"LAB-READ-7392","tool_call_id":"B79ER0bWu"}
```

Removing this insertion reproduced the first body byte for byte.
The local file supplied `LAB-READ-7392`. The second mock request carried the marker.
Both requests reused one identical `X-Affinity: <session-uuid>` value in the original single-client test.

The original `acquireTurn` evicts the only parked session when another cold request needs the busy worker.
The next continuation then opens a new session from history.
All ten completed continuations changed affinity in each saturated baseline.
Separate parked storage restored reuse without a change to `resumeMatches`, the prefix, the configuration hash, or argument comparison.
The prototype counted a match at admission and checked the same session ID again at the mock.

## 3. One-worker concurrency results

Wall time starts before client launch and ends after the last client exits.
It excludes worker startup and final cleanup.
The gateway released the first requests together.
Turn time starts at this release or at continuation receipt and ends after the response body closes.
Time to first token (TTFT) ends at the gateway's first emitted delta. Percentiles use nearest rank.
The sampler read Darwin process data about every 8 ms and summed RSS and open FDs across the worker tree.
RSS excludes the gateway, the mock, and the CLI clients. Shared pages can count twice.

The wire client replayed both captured bodies. It changed only the job ID and the two matching tool call IDs.
It checked the function, arguments, stream terminator, and final job ID.
Only real CLI clients read the local file. Replay clients sent the captured result.

The main tests used one reusable agent profile with separate session aliases and the cold-start gate.
The normal CLI rows have no tool barrier.
For synchronized runs, the mock held the first streams until every job reached the tool delta.
Wire clients also waited for every first turn to park before they sent results.
These waits explain the difference between simultaneous active slots and simultaneous HTTP streams.
The active and parked limits equaled the row size, except for the synchronized CLI run, which used 48 each.
That run used a child FD limit of 256. The other rows used 1048575.

| Client / jobs | Complete | Warm | Peak active / streams / parked | Wall s | Tree MiB / FDs | TTFT p50 / p95 ms | Turn p50 / p95 ms |
|---|---:|---:|---:|---:|---:|---:|---:|
| CLI 10 | 10/10 | 10/10 | 10 / 7 / 1 | 4.197 | 298.5 / 37 | 281 / 2297 | 660.327 / 2715.587 |
| CLI 20 | 20/20 | 20/20 | 20 / 8 / 1 | 7.651 | 324.0 / 38 | 459 / 4201 | 850.830 / 4632.389 |
| CLI 32 | 32/32 | 32/32 | 32 / 11 / 3 | 13.747 | 317.1 / 44 | 478 / 6811 | 832.144 / 7256.490 |
| CLI 32 synchronized | 32/32 | 32/32 | 32 / 32 / 32 | 15.319 | 342.4 / 81 | 1205 / 7320 | 1511.160 / 8678.718 |
| Wire 16 | 16/16 | 16/16 | 16 / 16 / 16 | 4.461 | 323.6 / 49 | 468 / 2420 | 1005.044 / 3453.476 |
| Wire 24 | 24/24 | 24/24 | 24 / 24 / 24 | 5.835 | 356.9 / 65 | 702 / 3024 | 1273.507 / 4546.350 |
| Wire 32 | 32/32 | 32/32 | 32 / 32 / 32 | 6.162 | 371.6 / 82 | 912 / 3461 | 1351.794 / 4807.020 |
| Wire 48 | 48/48 | 48/48 | 48 / 48 / 48 | 8.626 | 400.1 / 114 | 1080 / 5095 | 1810.601 / 6810.247 |
| Wire 64 | 64/64 | 64/64 | 64 / 64 / 64 | 12.296 | 411.4 / 146 | 1505 / 7323 | 2860.803 / 9425.354 |
| Wire 96 | 96/96 | 96/96 | 96 / 96 / 96 | 16.563 | 483.2 / 211 | 3020 / 9000 | 3921.860 / 12631.109 |

Every row above had zero busy responses and zero failed jobs.
The three peaks in a row can occur at different times.
The two-wave test below measured simultaneous active and parked occupancy.

### RPC and tool latency

Each cell gives p50 / p95 / maximum in milliseconds.
The RPC timer starts at pending registration and stops at reply dispatch.
Each cold turn made one `session/new` call and two `session/set_config_option` calls, for `agent` and `max_tokens`.
The bridge timer starts immediately before the mock sends `run_typescript` and stops at MCP `tools/call` receipt.
It excludes the 60 ms batch window and the client's file read.

| Client / jobs | `session/new` | `session/set_config_option` | Bridge to `/mcp/{cap}` |
|---|---:|---:|---:|
| CLI 10, 2 s | 24.026 / 1089.815 / 1089.815 | 5.353 / 14.630 / 23.047 | 17.301 / 98.108 / 98.108 |
| CLI 10 | 74.266 / 687.724 / 687.724 | 11.243 / 20.150 / 22.101 | 85.934 / 108.608 / 108.608 |
| CLI 20 | 58.966 / 199.828 / 677.333 | 8.909 / 37.563 / 95.553 | 69.468 / 264.508 / 336.865 |
| CLI 32 | 58.329 / 399.376 / 1598.579 | 9.364 / 27.014 / 36.828 | 82.525 / 272.661 / 370.893 |
| CLI 32 synchronized | 36.146 / 170.698 / 4333.513 | 7.233 / 15.583 / 21.517 | 538.179 / 539.858 / 540.005 |
| Wire 16 | 42.495 / 553.491 / 553.491 | 9.613 / 14.060 / 20.662 | 525.480 / 527.997 / 527.997 |
| Wire 24 | 37.055 / 41.682 / 570.053 | 7.404 / 13.409 / 140.050 | 935.875 / 939.981 / 940.172 |
| Wire 32 | 38.408 / 176.213 / 486.635 | 7.297 / 12.525 / 15.554 | 670.065 / 672.255 / 672.287 |
| Wire 48 | 37.240 / 47.241 / 510.986 | 7.578 / 11.949 / 132.062 | 943.174 / 953.059 / 953.532 |
| Wire 64 | 39.822 / 83.635 / 501.678 | 8.218 / 17.330 / 203.415 | 1179.836 / 1184.276 / 1185.082 |
| Wire 96 | 35.965 / 59.198 / 473.799 | 7.212 / 13.036 / 129.453 | 2224.726 / 2243.224 / 2243.457 |

## 4. What limits the worker

### Concurrent session creation can select the wrong MCP catalog

In an early test, three concurrent opens shared one alias but had different bearer tokens.
One assistant response contained three calls to `read`. The other two jobs failed.
This is a routing failure, not a slow resume.

Different aliases alone did not fix the problem.
With separate profiles and no explicit cold-start gate, 8 of 10 real CLI jobs passed at 500 ms.
The other two received a TypeScript error because the requested tool group was undefined.

With one profile template and separate aliases, 32 concurrent opens produced only one valid tool round trip.
The other 31 produced no valid tool result.
With the gate, 32 of 32 passed the same synchronized tool test with immediate continuations.
The gated run used the more restrictive 256-FD limit.

The release source explains the risk.
`_unified_harness_backend_adapter.py:_publish_mcp_catalog` calls the shared host's `configure_mcp`.
`_host.py:1119` stores one catalog. Lines 4638–4648 read that catalog during session configuration.
The profile read lock alone permits overlapping opens on cache hits.

Use one cold-start permit per worker, separate from the manager mutex.
Acquire it before profile setup. Release it at the first validated chat egress for that session, or on setup failure.
Keep streams, MCP calls, and warm resumes outside the gate.

### File descriptors set the tested default

Wave A parked every session. Wave B then filled all active slots.
The mock held wave B until every new stream arrived, then released wave A's continuations.
The manager recorded both counts together under its lock.
Every completed job resumed on its original session.

| Active + parked | Child soft FD limit | Complete / submitted | Tree MiB / FDs | Wall s | Turn p95 ms |
|---|---:|---:|---:|---:|---:|
| 32 + 32 | 1048575 | 64/64 | 418.6 / 147 | 9.062 | 2996.543 |
| 48 + 48 | 256 | 96/96 | 469.7 / 210 | 12.398 | 4107.390 |
| 48 + 48, 96 profiles | 256 | 96/96 | 497.7 / 211 | 21.061 | 9953.251 |
| 64 + 64 | 256 | 121/128 | 492.9 / 261 | 36.082 | 28042.039 |
| 64 + 64, corrected limit | 61440 | 128/128 | 519.0 / 276 | 16.540 | 5531.290 |
| 64 + 64 | 1048575 | 128/128 | 517.6 / 274 | 16.280 | 5453.430 |
| 96 + 96 | 1048575 | 192/192 | 620.0 / 402 | 24.751 | 8201.851 |

The 256-FD failure affected 7 of 128 jobs.
Only 57 of 64 second-wave jobs reached the mock.
The worker reached 256 FDs and returned RPC error `-31002` with `[Errno 24] Too many open files`.
The harness returned seven HTTP 500 responses. The incomplete barrier extended this run's time.
The FD limit applies to each process, not the tree total.

A small launcher called `getrlimit` just before `execv` in the worker PID.
It measured inherited limits, not later changes inside Python.
The hard limit was `RLIM_INFINITY` (9223372036854775807).
Go reported 61440, the Darwin `kern.maxfilesperproc` value, even when the launching shell used 256.
Go's `syscall/exec_libc2.go:278–280` restores `origRlimitNofile` for the child.
The isolated gateway called `syscall.Setrlimit` with its current pair before launch.
This cleared the saved limit in Go. The child inherited 61440 and used up to 271 FDs.
This experiment changes inheritance for the entire gateway process. The 48/48 recommendation needs no such change.

### Profile scans increase cold-start time

`AgentRegistry._discover` reads each agent TOML file.
The test installed valid copies under different file names before the first open.
The following synchronized runs used 16 jobs each.

| Agent files | New p50 / p95 / max ms | Wall s |
|---:|---:|---:|
| 1 | 24.799 / 347.150 / 347.150 | 3.075 |
| 8 | 46.687 / 347.622 / 347.622 | 3.646 |
| 32 | 72.353 / 383.673 / 383.673 | 3.760 |

Keep one reusable agent file for this homogeneous workload. Exclude referenced profiles from eviction.
The original catalog embeds a request-specific alias, so identical client schemas still create different files.
The prototype stored a marker in the profile and restored each session's alias before the mock request.
It kept the actual MCP names and tokens distinct.
Restrict substitution to generated catalog fields. The laboratory used fixed inputs.

In paired 48-job bursts, separate profiles took 8.251 s. One template took 6.257 s.
Median open time changed from 64.071 to 24.397 ms.
At 48 plus 48, the template reduced wall time from 21.061 to 12.398 s.
These tests did not measure a mixed-schema cache hit distribution.

### The manager mutex did not limit streaming

The test timed lock acquisition at `applyUpdate` and the `runTurn` event consumer.
It also delayed event consumption by 5 ms after notification to collect more updates.
Each stream carried 80 content deltas.

| Jobs | Delay ms | Wall s | Update / consumer lock wait max ms |
|---:|---:|---:|---:|
| 32 | 0 | 5.901 | 0.010 / 0.152 |
| 32 | 5 | 8.524 | 0.041 / 0.083 |
| 32 | 5 | 5.815 | 0.016 / 0.179 |
| 32 | 0 | 5.542 | 0.001 / 0.387 |
| 48 | 0 | 7.890 | 0.005 / 0.203 |
| 48 | 5 | 7.858 | 0.008 / 0.145 |

At 64 synchronized sessions, p95 lock waits were below 1 µs for updates and 1 µs for consumers.
The delay gave no consistent improvement. Keep immediate event delivery.

### HTTP pool size mattered more than keep-alive

These 48 wire jobs parked before a common resume. The mock did not hold the first streams open for a tool barrier.
The test set the actual Go transport limit directly.

| Connections per host | Keep-alive | Peak streams | Go-to-mock connections | Continuation p95 ms | Wall s |
|---:|---|---:|---:|---:|---:|
| 10 | Yes | 10 | 10 | 3153.777 | 8.112 |
| 32 | Yes | 32 | 32 | 1745.148 | 6.713 |
| 32 | No | 32 | 96 | 1743.662 | 6.676 |
| 96 | Yes | 48 | 48 | 1441.079 | 6.550 |

All four runs completed 48 jobs with 48 warm resumes.
The worker used 96 distinct loopback source ports for 96 chat requests in each run.
Keep the 32-connection minimum for a nominal account concurrency of ten.
The larger pool reduced queue time without a change to scheduler admission.

### The bridge shows a delay threshold, not a V8 timeout

The 350 ms stream test released the tool deltas together.
The table gives bridge p95 in milliseconds. Each repeated row lists separate runs.

| Simultaneous calls | Bridge p95 ms |
|---:|---|
| 1 / 2 | 24.110 / 34.699 |
| 3 | 124.540, 124.410 |
| 4 / 5 | 77.432 / 69.145 |
| 6 | 91.154, 91.412, 90.649 |
| 7 | 102.832, 108.894, 99.715 |
| 8 | 109.530, 112.598, 111.110 |
| 9 | 115.818, 119.559, 123.996 |
| 10 / 12 | 150.263 / 149.891 |

The first sustained p95 above 100 ms started at eight calls.
All eight releases fit within 0.31 ms in each run.
The three-call spike did not persist at four or five.
At 96 ordinary calls, the maximum bridge time was 2243.457 ms.

The mock also inserted a bounded integer loop before the same tool call.
With 100 million iterations, bridge p95 rose from 162.042 ms for one call to 1040.705 ms for eight.
With 650 million iterations, it rose from 782.715 ms for one to 12125.996 ms for 16.
All 16 jobs resumed and finished. No isolate permit timed out.

The release's `code_mode/v8.rs:103–112,455–508` permits one live isolate and limits permit wait to 10 s.
The bridge includes SSE delivery, runtime scheduling, JavaScript evaluation, and MCP transport.
The binary exposed no separate permit wait time.
Even a 12.126 s bridge did not establish a 10 s permit wait.
The FD experiment, not a presumed V8 cutoff, determines the recommended limits.

## Cleanup

All 71 manager runs closed and reported that the worker PID no longer existed.
The harness waited for its CLI clients and samplers and closed both HTTP servers.
The final process and listener checks found no benchmark processes or gateway listener.
The test moved `/tmp/acp-bench` to the macOS Trash.
The repository received only this report.
