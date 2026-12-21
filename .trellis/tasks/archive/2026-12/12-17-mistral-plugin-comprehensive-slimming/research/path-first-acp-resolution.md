# Research: PATH-First ACP Runtime Resolution

- Query: Prefer an exact-version PATH runtime before the managed runtime.
- Scope: Internal code and the local Go standard library.
- Date: 2026-12-17.
- Decision: Use an in-memory, per-root PATH identity cache and a read-only status endpoint.

## Source key

The line numbers below refer to these repository files, not to patched upstream files.

| Key | File |
| --- | --- |
| M2 | `plugins/sub2api-mistral-provider/patches/0002-runtime-install.patch` |
| M3 | `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch` |
| M4 | `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` |
| M5 | `plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch` |
| M6 | `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` |
| A | `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go` |
| H | `plugins/sub2api-mistral-provider/tests/test_mistral_handler_test.go` |
| D | `.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/design.md` |

Each `M2:line`, `A:line`, or similar citation identifies the file in this table and its exact source line.

## Findings

### Decision and decisive constraints

Use this order for active resolution: valid cached PATH identity, one fresh PATH smoke test, then the existing managed-runtime path.
If the PATH candidate fails any check, ignore that candidate and continue with the managed runtime.
If the parent context is canceled, stop and return its cancellation instead.
Do not record a PATH mismatch in `acpLastErrors`.

Use this order for GET: active-job snapshot, valid cached PATH identity, verified managed marker, previous admin error, then `not_installed`.
GET must not run a smoke test, create a marker, evict a cache entry, or start a goroutine.
This order preserves a fast managed-marker path on each poll.

An uncached PATH candidate must take precedence over an already verified managed binary during POST and manager startup.
Therefore, `design.md` §2.1 must not return the managed command before it checks for an uncached PATH candidate.
Otherwise a valid PATH runtime never wins on a fresh server when the managed marker exists.

The existing managed marker contains only `native\n` or `private-glibc\n`.
It does not bind the marker to a binary identity or version output. See M2:310-360.
This matters when PATH aliases the managed executable and the executable is replaced after verification.
The PATH cache can reject the replacement while the separate managed-marker check still reports `ready`.
Preserving the existing marker format and marker fast path preserves this limitation.

### Current behavior and exact source locations

| Item | Current behavior and evidence |
| --- | --- |
| `resolvePATHACPRuntime` | M2:798-825 checks PATH only after an attempted remote install fails. It calls `exec.LookPath(acpBinaryName())`, takes an absolute path, and compares file information before and after activation. |
| `acpVerifiedPathReady` | M2:364-373 resolves PATH again and compares the current file with the saved `os.FileInfo`. |
| `acpVerifiedPaths` | The current code has no map by this name. `design.md` §2.1 introduces `acpVerifiedPaths[root]`. The current cache is `acpInstallStates[root].verifiedPathInfo` at M2:149-165. |
| `remoteAttempted` | M2:560-565, 575-583, 647-660, 670, 729-739, and 900-923 use it for remote-source reporting and late PATH fallback. |
| `smokeACPRuntime` | M2:1353-1400 starts `--version`, imposes a 60-second child deadline, drains output, and requires one exact version token. |
| Version parsing | M2:1312-1321 accepts optional name and `v` prefixes and trims punctuation. M2:1397-1399 still requires the sole parsed version to equal `3.2.0`. |
| File identity | M2:218-235 uses `os.Stat` on Unix. Windows uses `os.Open` and `file.Stat` to capture file IDs. `acpSameFile` also compares size and modification time. |
| `GetMistralACPInstallStatus` | M2:383-435 checks a managed marker first. An unmarked managed binary starts a background local verification. This conflicts with the new read-only GET contract. |
| `StartMistralACPInstall` | M2:438-480 checks the managed marker first, joins or upgrades a job, and creates a detached ten-minute admin job. |
| `ensureACPRuntime` | M2:483-535 checks the managed marker first. It joins an existing job or starts a request-time job. |
| `acpRunInstall` | M2:667-795 checks the managed binary before a download. It tries PATH only through `failRemote` after an attempted release request or later install failure. |
| Cancellation | M2:538-555 cancels the active job and waits for its completion or the caller deadline. M4:134-158 calls it during gateway shutdown. |

The smoke test reads version tokens from stdout, not from stderr.
It accepts `vibe-acp v3.2.0`, but rejects `3.1.0`, `4.0.0`, `3.2.0+build`, or multiple version tokens.
This is an exact version check, not an exact byte-for-byte output check.
The child has a 60-second limit and a separate 200 ms post-exit pipe-drain limit. See M2:1353-1399.

The sole production caller of `ensureACPRuntime` is manager construction at M3:1180-1228.
M4:83-101 starts the manager lazily on the first request and M4:92-95 reuses it.
M4:109-111 allows a later request to retry a failed startup.
Each successful manager startup resolves once, not once per turn.
Later worker launches use the stored command at M3:1373-1375.
M4:647-655 obtains the existing manager for each forwarded turn.

M5:956-966 registers GET `/mistral/acp/status` and POST `/mistral/acp/install` under the admin routes.
M5:971-996 contains their handlers and the native response envelopes.
`design.md` §1 moves both files to M2 to keep the planned patch dependency order.
The move must preserve both routes and the envelope.
Only the GET service call changes when its unused context argument is removed.

### Windows and PATH lookup

On Windows, `acpBinaryName()` returns `vibe-acp.exe`, so the current call is `exec.LookPath("vibe-acp.exe")`.
On Unix it searches for `vibe-acp`. See M2:179-184, 803.
The local Go 1.27.4 source checks the explicit filename first and can then append PATHEXT entries.
It rejects directory candidates. See `<goroot>/src/os/exec/lp_windows.go:18`, `:37`, and `:112`.
Thus it does not normally discover a bare `vibe-acp.cmd` through this particular lookup.
An unusual `vibe-acp.exe` plus PATHEXT suffix can still be found by Go and must pass the same direct smoke test.
Do not add extra extension search or accept an `exec.ErrDot` result by overriding the lookup error.

The Windows `os.Open` and `file.Stat` path is necessary for an eager identity snapshot.
Plain `os.Stat` can defer file-ID lookup until `os.SameFile`, after the path has changed.
See M2:218-235 and the local Go source `src/os/types_windows.go:287` and `:353`.
If opening a PATH executable fails, ignore it and use the managed path.
The local Go source is 1.27.4. The plugin workflow selects 1.27.5 at `plugins/sub2api-mistral-provider/.github/workflows/build.yml:73`.

### Minimal flow

1. Keep `acpVerifiedPaths[root]` as an in-memory `os.FileInfo` map protected by `acpInstallMu`.
2. Run one preflight `exec.LookPath(acpBinaryName())` and reuse its result for both the cached PATH identity check (`acpSameFile`) and the initial-status decision (`verifying` when present, avoiding a second preflight lookup on stale cache; stale-cache PATH lookups drop from 3 to 2).
3. Return an `acpCommand` for that current absolute PATH name when the cache check succeeds.
4. Check an existing active job before returning or starting competing work.
5. When an uncached PATH candidate exists, POST starts one detached admin job with `verifying` and progress zero.
6. Manager startup joins that job or starts one job with its manager context and `admin=false`.
7. The job checks PATH before it creates a managed directory, reads a managed marker, or downloads anything.
8. A successful PATH smoke stores its file information and returns the direct command with no loader.
9. A failed PATH smoke or identity check falls through to the existing managed-marker and managed-install path.
10. Check the parent context after a failed PATH probe and before any managed fallback.

Reuse the single preflight `exec.LookPath` result (no duplicate lookup) to choose the initial status:
If a candidate exists, return `verifying`, even when a managed marker exists.
If no candidate exists and a valid managed marker exists, POST can return `ready` immediately.
If no candidate and no managed binary exist, POST can return `downloading`.
If an unmarked managed binary exists, return `verifying`.
The worker must repeat the lookup because the filesystem can change after the initial status check.
After filesystem checks outside the mutex, recheck the active-job map under the mutex before starting a job.
Do not hold `acpInstallMu` during a smoke test, filesystem I/O, or a download.
When no cached PATH is valid, a non-`ErrNotExist` managed stat error remains a redacted failure.
An active resolution must first give an uncached PATH candidate its smoke test, even when the managed stat fails.

`probeVerifiedPath` can accept the preflight resolved path (or run `LookPath` once for GET) and return `(acpCommand, bool)` using the existing file-info map.
This avoids a second PATH lookup when a caller needs the command.
The command must use the current resolved PATH entry and an empty loader.
Do not convert a PATH failure into a managed failure.
Do not iterate over later executable candidates after the selected candidate fails its smoke test.

The cache comparison detects a changed file identity, size, or modification time.
It does not detect every possible in-place rewrite, restored timestamp, dependency change, or environment change.
The check also cannot prevent a replacement after the check and before process start.

## Case traces

### 1. Exact `3.2.0` on PATH

GET returns `not_installed` on a fresh boot when no managed marker exists.
POST returns `verifying`, then runs the direct PATH executable with `--version`.
On success, the job stores its file identity and reports `ready` at 100 percent.
The job sends no release or GLIBC download request.
Manager startup uses the same cached command or runs the same PATH verification.
Do not call `prepareACPPrivateGLIBC` or create links for a PATH candidate. See M2:827-867 and 1108-1191.

### 2. PATH lookup, smoke, or identity fails

Wrong versions, missing libraries, process failure, lookup failure, directory rejection, and changed file identity all reject the PATH candidate.
If the parent context is still active, check the managed marker next.
If that marker is absent or invalid, use the existing managed verification or download behavior.
Never save the PATH error to `acpLastErrors`.
If the managed operation subsequently fails in an admin-owned job, record that managed error after redaction.

`exec.LookPath` itself can skip a directory entry and find an executable in a later PATH directory.
If it returns one executable and that executable fails smoke, do not search for another executable.
A 60-second PATH smoke timeout falls back when the parent context is still active.
A canceled or expired parent context stops the job and must not start a managed download.

### 3. Valid PATH and a valid managed marker

If the PATH cache is valid, GET, POST, and manager startup prefer the cached PATH command.
On a fresh boot, GET can report managed `ready` because it cannot smoke PATH.
POST and manager startup must still actively verify an uncached PATH candidate before returning the managed command.
After PATH succeeds, the command uses PATH and the release request count remains zero.

### 4. Wrong PATH version and a valid managed marker

GET checks only the cheap cached-identity probe and the managed marker.
It never executes the wrong PATH binary during a 500 ms poll.
On POST or manager startup, a candidate without a valid cache is smoked once for that active resolution.
After it fails, the job returns the verified managed command without a release download.
Repeated POSTs or repeated manager startups can repeat that smoke test.
This is acceptable because a successful manager is reused across turns.
Do not add a negative PATH cache unless repeated active starts become a measured problem.

### 5. Fresh boot and unverified valid PATH

Keep only the in-memory success cache.
If no managed marker exists, GET returns `not_installed` until POST or manager startup verifies PATH.
The existing Download button starts POST. A successful PATH probe reaches `ready` without downloading.
M6:559-594, 619-665, and 692-706 already support these states.
The form blocks submission until `ready`. See M6:568-581 and 100-103, 138-142, 277.
The frozen English and Chinese text still says `Download` and `Not Installed`. See M6:1279-1296 and 1315-1332.
That text is imprecise for an unverified PATH runtime, but the existing action works without changing the frozen copy.

### 6. PATH changes after a successful verification

When the current PATH entry is missing or its identity, size, or modification time changes, the cached PATH check fails.
GET then reports the managed marker state, the existing admin error, or `not_installed`.
POST and a new manager startup verify the new PATH candidate before managed fallback.
An existing manager continues to hold its earlier command. It does not re-resolve PATH on each turn.

If PATH aliases the managed binary, an old `.acp-verified` file can still make the replacement appear managed-ready.
The marker does not contain the previous identity. See M2:334-360.
The same limitation exists after a server restart or a replacement with no prior PATH cache.
A design that requires GET to reject such a replacement needs a managed-marker identity contract or another trusted invalidation rule.
That is a separate change to the current marker contract, not a result of `acpSameFile` alone.

### 7. PATH aliases the managed executable

If the managed executable runs directly and passes smoke, PATH wins without writing or deleting the managed directory.
This also applies to a symlink when normal `LookPath` and `os.Stat` follow it successfully.
Do not add symlink search, rewrite, or special private-GLIBC handling to PATH resolution.

For a private-GLIBC managed bundle, the PATH entry is normally the executable, not the internal `vibe-rs` wrapper.
Its direct smoke can fail on a missing system library.
Then the managed marker can return the existing private loader command. See M2:344-358, 827-867, and 1108-1172.
If a PATH entry is itself a runnable wrapper that passes smoke, use that direct wrapper without modifying it.

The resolver must run before the managed cleanup branch.
For admin repair, remove only the managed version directory after the existing identity and cancellation checks.
M2:676-710 protects a changed managed binary, and M2:751-778 protects the promoted stage.
Never remove an unrelated PATH executable or its one-directory `_internal` files.
When an external PATH symlink points into a broken managed directory, admin repair can temporarily make that symlink dangling.
That is a consequence of the existing managed replacement, not permission to delete its external target.

### 8. Cache scope, attempt tracking, and progress

Keep `acpVerifiedPaths[root]` under `acpInstallMu`, as `design.md` §2.1 specifies.
Remove the condition that checks it only when the managed binary is absent.
Per-root entries match job, cancellation, and error ownership. They also keep root-scoped tests independent.
The code currently stores `verifiedPathInfo` in each root's `acpInstallState`, not in a global `os.FileInfo`. See M2:149-165.

Remove `remoteAttempted` and the downloader's `attempted *bool` parameter.
They exist to choose a late PATH fallback and an output `source` that `design.md` §2.1 removes.
Remove `failRemote` and return the managed operation's own error.
The download function is also used for GLIBC at M2:974-990, so update both call sites.

Keep an initial download progress event before the HTTP request.
The current event at M2:912-923 changes the state before `client.Do` can block.
With the proposed callback, `onProgress(0, 0)` can perform that transition.
Alternatively, set `downloading` or `installing_glibc` directly before the call.
Removing both would leave `verifying` visible while a download waits for headers.
The response-header progress update at M2:931-940 still supplies the known total.

A:1614-1627 tests the attempt flag and the exact download limits.
Remove only the flag assertions and argument.
Keep the zero HTTP hits on temp-file failure, the successful limit case, and the limit-plus-one error.
Those tests do not require `onProgress(0, 0)` because they pass no progress state.

### 9. Initial POST status

For an uncached executable PATH candidate, return `verifying` with progress zero.
For a cached valid PATH command, return `ready` with progress 100.
For no PATH candidate and no managed binary, return `downloading` with progress zero.
For an unmarked managed binary, return `verifying`.
If the candidate later fails, update the job to `downloading` only when managed download actually starts.
Use a PATH verification progress of zero so the bar does not move from 92 percent back to zero.

### 10. `admin=false`, `admin=true`, joins, and cancellation

Both job types check PATH first.
Both return a valid marked managed command after a PATH failure.
Both can download when the managed executable is absent.
Either job can also download private GLIBC when an existing managed executable requires it.
If an unmarked managed executable is broken, retain M2:694-710 behavior.
The request-time `admin=false` job returns the managed verification error and does not replace it.
The `admin=true` job can replace it after the existing file-identity and GLIBC checks.
GLIBC setup failure and context cancellation still stop replacement. See M2:694-705.

`acpLastErrors[root]` records only non-canceled admin job failures, after redaction.
A successful PATH or managed result clears an earlier error.
A PATH mismatch alone never becomes the reported failure.
The job keeps its command and error until all joined waiters can read them after `done` closes.

If POST joins an already active `admin=false` job, the minimal design does not convert that job into an admin repair.
If that job fails on a broken managed binary, the first POST observes the joined job and a later POST starts admin repair.
The current `ensureACPRuntime` creates a non-reinstall job at M2:530-534.
The current POST joins an active non-local job without promotion at M2:451-459.
Retain this existing edge rather than recreate the deleted GET-probe upgrade machinery.
If one-click promotion is required, it needs an explicit synchronized admin-promotion design and a detached admin lifetime.

`cancelACPInstall` clears the root's cache and error state, cancels the active job, and waits within its caller context.
It must terminate an active PATH smoke as it does a managed smoke or download.
Do not fall through to managed installation after cancellation.
Close `done` once, publish the result before close, and call the captured cancel function outside the mutex.

## Changes from the current code and D

| Remove or simplify | Evidence and effect |
| --- | --- |
| GET-created local jobs and `localOnly`, `upgradeRequested`, `probedInfo` | M2:149-160, 383-435, 451-456, 495-528, 558-647. GET becomes read-only. |
| Completed `acpInstallStates` entries | M2:163-165 and `design.md` §2.1. Keep active jobs, redacted admin errors, and per-root verified PATH identities as separate maps. |
| Late PATH fallback and `failRemote` | M2:729-739 and 745-775. Move PATH resolution before all managed work. |
| `remoteAttempted` and downloader `attempted *bool` | M2:565, 580-582, 647-660, 670, 734-739, 900-923, 989. Remove the old source classification and fallback gate. |
| `fallbackErr`, `spec`, and managed activation from PATH resolution | M2:798-825. Run `smokeACPRuntime` directly on the absolute PATH command and retain the before/after identity guard. |
| DTO `Version` and `Source` | M2:135-147. `design.md` §2.1 retains six keys, with `progress` always present. |
| Local failure memoization and PATH fallback source tests | A:936-964, 1105-1258, 1496-1528. Replace obsolete assertions with the cases below. |

Keep `acpStatFile`, `acpSameFile`, the version parser, the managed marker format, and the existing managed identity and ownership guards.
`acpVerifiedPaths` and `acpLastErrors` are planned structures, not current structures.

### Test impact

No `t.Parallel()` appears in A or the other plugin test files found by the scoped search.
`t.Setenv` changes process-wide state and cannot be used in a parallel test or below a parallel parent.
The fake release URL is also a process-wide variable at A:845-865.
Use an isolated absolute PATH in tests that rely on managed behavior.
Set it before launching goroutines and register job cleanup after `t.Setenv`, so job cleanup runs first.
The fake ACP script uses `/bin/sh` and an absolute test executable at A:54-77, so it does not need the host PATH.

| Tests | Required change |
| --- | --- |
| A:80-91 and A:330-565 | Isolate PATH in `newMistralTManager`. A host `vibe-acp` could otherwise replace the fake worker in pool, egress, and MCP tests. |
| A:579-588 | Isolate PATH. The assertion expects a broken managed binary to return its version error. A valid host PATH would make it succeed. |
| A:890-934 | Replace GET-triggered verification with POST. Keep marker and deletion checks. Adapt `acpVerifiedCommand` calls to the new managed probe. |
| A:936-964 | Remove GET failure memoization and automatic replacement reprobe. GET must not start any job. |
| A:966-994 | POST must trigger the marker-write error. Keep repeated read-only GET checks, redaction, and successful explicit retry. |
| A:996-1032 | Isolate PATH. Keep the distinct manager failure and admin repair behavior, the release count, and managed progress checks. |
| A:1034-1045 | Isolate PATH so the test really requires a managed download. Keep the one-request and deletion assertions. |
| A:1047-1103 | Existing PATH isolation remains. Keep same-root job sharing, relative-root normalization, and cancellation of joined waiters. |
| A:1105-1258 | Delete GET-probe upgrade tests. Keep a focused joined-waiter result test if the new job lifetime changes. |
| A:1260-1343 | Existing PATH isolation remains. Preserve replacement guards and admin errors. GET no longer verifies a binary placed during a failed download. |
| A:1345-1409 | Existing PATH isolation remains. Preserve staged ownership, broken release, and local error behavior. Remove `Source` assertions. |
| A:1411-1434 | Isolate PATH. A valid PATH candidate must win over the blocked managed path on an active resolution. Keep a separate no-PATH stat-error test. |
| A:1436-1494 | Remove the GET-probe cancellation case. Isolate PATH in the remaining managed-smoke case and retain child termination and joined-waiter checks. |
| A:1496-1528 | Rewrite as PATH-first. Initial POST is `verifying`, a valid PATH reaches `ready`, and release requests remain zero. Replace the file with equal size and time, then require cache rejection and managed fallback. |
| A:1530-1627 | Keep archive, copy, and size-limit checks. Update the job/progress signatures and remove only the obsolete attempt flag. |
| A:1630-1675 | Remove only the obsolete local-only missing-loader case if `downloadGLIBC` is removed. Keep managed GLIBC setup failure and loader verification fixtures. |
| H:80-126 | Isolate PATH. Update JSON to the six-key DTO. A marked managed runtime with no PATH candidate can still return `ready` immediately on POST. |

The fake-agent entry at A:117-150 and the session-update parser test at A:567-576 do not resolve PATH.
Their behavior does not depend on a host `vibe-acp` entry.

Add focused PATH cases for exact `3.2.0`, wrong versions, smoke failure, blocked smoke cancellation, and a replacement during smoke.
Check a valid PATH plus a managed marker and a wrong PATH plus a managed marker.
Check that GET never invokes the fake `--version` process, including repeated polls.
Check PATH pointing directly and through a symlink to the managed executable.
Check that the external symlink and unrelated files survive managed fallback.
Cover no marker, `native` marker, and `private-glibc` marker where the host supports the fixture.
Do not claim that the existing marker detects replacement of its managed binary.

For A:1496-1528, use only the fake directory in PATH instead of appending the host PATH.
Count smoke invocations and HTTP requests separately.
For a wrong replacement with no managed marker, expect a managed download attempt and its real error if that attempt fails.
In the existing 503 fixture, the request count changes from one to zero before replacement and from two to one after replacement.
For a valid managed marker, expect managed `ready` and zero download requests.

The existing fake shell executable skips Windows at A:56-60.
Windows file-ID and process behavior require a Windows-capable fixture or execution environment.
Cross-compilation alone does not execute the Windows PATH or identity checks.

## Replacement contract for D:2.1

- Keep `acpActiveJobs[root]`, `acpLastErrors[root]`, and `acpVerifiedPaths[root]` under `acpInstallMu`.
- GET reads the active job, then checks the verified PATH identity, then the managed marker, then the saved admin error.
- GET starts no process or job and changes no cache or disk state.
- POST and manager startup prefer a valid cached PATH command, then smoke an uncached PATH candidate, then use the managed runtime.
- A PATH candidate must pass direct `--version` verification for the exact pinned version and the before/after identity check.
- A PATH mismatch falls directly through to managed verification or installation and does not set `acpLastErrors`.
- Preserve parent cancellation and the existing admin-only replacement of a broken managed executable.
- POST returns `verifying` while an uncached PATH candidate is checked and reports zero download progress until download starts.
- Keep the managed `.acp-verified` format and the existing managed identity and ownership guards.
- Document that a managed marker does not bind itself to a later replacement of its executable.
- Keep `onProgress(0, 0)` or an equivalent pre-request status transition for each download stage.

## Replacement contract for D:4

- Replace GET-probe and remote-first PATH tests with read-only GET and PATH-first resolution tests.
- Test exact-version adoption, mismatch fallback, managed-marker precedence, cache invalidation, cancellation, and managed aliases.
- Isolate PATH in managed-runtime and manager fixtures. Keep `t.Setenv` tests serial.
- Preserve download-limit, managed replacement, ownership, marker, progress, and joined-job checks.
- Update H for the six-key DTO and the initial `verifying` state when PATH needs a smoke test.

## Related specs

- `.trellis/spec/backend/error-handling.md:24` and `:60` require cancellation causes to remain available.
- `.trellis/spec/backend/logging-guidelines.md:66` requires private deployment data to stay out of reports and logs.
- `.trellis/spec/backend/quality-guidelines.md:15` and `:27` route Go verification through the build entry.
- `.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/prd.md` freezes EN/ZH copy and the pinned version, and requires read-only GET and 500 ms polling.

## Caveats / Not Found

- This report is a source audit. It makes no runtime, Windows, Linux, browser, build, or test-pass claim.
- The current `private-glibc` marker trusts the presence of its loader and binary. It does not prove their current contents.
- The proposed PATH-first order does not re-resolve an already running manager on every turn.
- The proposed GET intentionally cannot discover an unverified PATH runtime after a fresh boot.
- The managed marker identity gap and the joined non-admin job behavior need explicit acceptance if stricter behavior is required.
