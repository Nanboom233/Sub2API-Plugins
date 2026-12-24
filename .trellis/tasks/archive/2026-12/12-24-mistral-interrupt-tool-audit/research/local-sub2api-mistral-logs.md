# Local Sub2API log discovery and correlation

## Query, scope, and date

Query: Find local server evidence for the OMP custom-provider interruptions.
Date: 2026-12-24, Asia/Shanghai.
All host and Docker operations were read-only. No server request or service change occurred.

## Result

No running local Sub2API server, `vibe-acp` process, or matching server runtime log was found.
The configured custom endpoint uses remote HTTPS with a private hostname and `/v1`.
The audit found historical Sub2API test output inside four OMP tool artifacts.
Those artifacts do not correlate with the recent live failures.

The coordinator must obtain logs from the host that serves the private endpoint to establish the upstream termination cause.
The OMP evidence supplies timestamps, session IDs, and response IDs for that correlation.

## Host inventory

| Read-only probe | Observed result |
| --- | --- |
| `docker context inspect` | Active context: `desktop-linux`. Endpoint: `unix://[HOST_DOCKER_SOCK]`. |
| `docker ps` | No running containers. |
| `docker ps -a` | No retained containers in the active context. |
| `docker volume ls` | Three anonymous local volumes. No named Sub2API volume. |
| `ps -axo pid=,comm=` | OMP and Docker processes exist. No Sub2API, Mistral, or `vibe-acp` executable. |
| `lsof -nP -iTCP -sTCP:LISTEN` | No listener owned by a Sub2API or `vibe-acp` process. Port 8080 belongs to `teachermate-helper`. |
| `launchctl list` | No Sub2API, Mistral, or `vibe-acp` job. |
| User, local-system launch-agent and launch-daemon filenames | No matching Sub2API, Mistral, or `vibe-acp` plist. |
| `~/Library/Logs/` | No matching server log directory in the directory inventory. |
| `~/.vibe/` | Only `trusted_folders.toml` and its lock file. No runtime logs or session directory. |
| `~/Library/Containers/com.docker.docker/Data/log` | Docker Desktop logs exist. No retained container can supply a matching container log. |
| `/tmp/` top-level matching names | Only current audit checkout directories. No identified server log directory. |

The audit checked these absent locations:

```text
~/.config/omp
~/.local/share/omp
~/.local/state/omp
~/.config/mistral
~/.cache/mistral
~/.local/state/mistral
~/.sub2api
~/Code/S/Sub2API
~/Code/S/sub2api
~/Library/Application Support/mistral
~/Library/Application Support/sub2api
~/Library/Application Support/Docker/containers
/opt/sub2api
/app/data
/var/lib/sub2api
/var/log/sub2api
/var/log/mistral
/var/log/vibe-acp
```

The anonymous Docker volumes were not mounted or read.
Their existence prevents a claim that no historical server data exists anywhere in Docker storage.
The audit did not search another Docker context or a remote server.

## Historical local Sub2API output

The audit scanned all 2,640 retained OMP `.log` tool artifacts, totaling 210,397,616 bytes.
It then read the complete candidate lines and their surrounding command output.
Four files contain 86 complete JSON records with `service: "sub2api"`.
Of these, 68 use `env: "test"` and 18 use `env: "production"`.
All 18 production-labeled records occur inside captured Go test output.

All paths below start at `[OMP_SESSIONS]/-Code-S-Sub2API-Plugins/`.

| Artifact | JSON records | Recorded event times |
| --- | ---: | --- |
| `session_001/local/19.log` | 35 | 2026-12-07 06:12:21.054–06:12:21.065, UTC+08:00 |
| `session_001/local/20.log` | 7 | 2026-12-07 06:19:15.557–06:19:15.753, UTC+08:00 |
| `session_002/local/4.log` | 7 | 2026-12-07 12:34:34.859–12:34:35.067, UTC+08:00 |
| `session_003/local/14.log` | 37 | December 14 test output. The logger changes time zones during tests. |

The December 7 records concern admin idempotency, cleanup, and handler tests.
For example, `local/19.log:1` contains:

```json
{"level":"INFO","time":"2026-12-07T06:12:21.054+0800","msg":"[Idempotency] store unavailable: method=POST route=/api/v1/admin/subscriptions/bulk-action scope=admin.subscriptions.bulk-action strategy=fail_close","service":"sub2api","env":"test","component":"handler.idempotency","legacy_printf":true}
```

The December 14 artifact labels its output `=== full service -race, first failure detail` at line 632.
Lines 635–636 identify a failed quota-probe test and a race detector failure.
Lines 665–668 identify `request_log_retention_test.go` and its failed test.
This exact example uses a production label despite its test caller:

```json
{"level":"INFO","time":"2026-12-14T13:42:13.928+0800","logger":"stdlog","caller":"service/request_log_retention_test.go:119","msg":"Timezone initialized: Asia/Shanghai (UTC offset: +08:00)","service":"sub2api","env":"production","legacy_stdlog":true}
```

Source: `local/14.log:665` in the final inventory row.
Line 682 records a dashboard recomputation error, followed by the corresponding failed test at line 683.
Line 702 shows a captured `go test -race -tags=unit` command in the temporary upstream checkout.
These are historical test diagnostics, not live Mistral request traces.

## Correlation inputs

The main report identifies 22 interruption events with retained session content.
Current application warnings add seven events whose session files are absent.
No historical Sub2API test record has a matching response ID or relevant live request trace.

These recent response IDs provide useful server lookup inputs:

| UTC completion | OMP session ID | Assistant response ID |
| --- | --- | --- |
| 2026-12-23 16:53:25.953 | `uuid_001` | `uuid_002` |
| 2026-12-23 17:00:48.032 | `uuid_003` | `uuid_004` |
| 2026-12-23 17:01:01.354 | `uuid_001` | `uuid_005` |
| 2026-12-23 17:03:18.316 | `uuid_001` | `uuid_006` |

The server can use a different internal request ID. The audit has no mapping for that identifier.
The repeated client `errorId: 135168` is not unique and cannot identify one request.

## Limits and continuation

This host has no retained container whose logs can resolve the failures.
Historical test output establishes local test execution, not a deployed server instance.
The configured endpoint host remains private in all saved reports.
No credential values, authorization headers, cookies, or passwords appear in this report.

The coordinator owns the next dependency: correlate the remote server stream terminal events with the listed response IDs and timestamps.
