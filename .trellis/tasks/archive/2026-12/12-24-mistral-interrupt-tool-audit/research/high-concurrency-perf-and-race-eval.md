# High concurrency, performance, and race evaluation

Date: 2026-12-24. Platform: macOS arm64.

## Source and scope

The comparison uses Sub2API `v0.2.32`, commit `998890b2d8841464191cea06a297b27d39adb2f6`.
HEAD uses plugin commit `63031facf40c55e688a5d408c5c561d25e99d54f`.
Patched uses the six current working-tree patches.
Both patch sets passed exact application and reverse-application checks.

The host restart removed the previous temporary workspace and its original race log.
The coordinator confirmed that no backup existed.
This evaluation rebuilt both checkouts and captured new bounded reproductions.
The original 724.873-second run remains a reported prior result, without a retained log.

The effective module toolchain is Go 1.27.5.
The evaluation uses the host caches directly as `[HOST_GOCACHE]` and `[HOST_GOMODCACHE]`.
It does not copy Go caches into `[SCRATCH]`.

## The timeout comes from a test synchronization failure

The unchanged targeted race test timed out after 30 seconds.
The same targeted test passed without race instrumentation in 2.021 seconds.

The test expects a queue overflow after a fixed 150-millisecond wait.
It then resumes reading without checking that the queue reached the overflow condition.
Under race instrumentation, the fake worker produces its large JSON updates more slowly.

A separate temporary probe kept the reader blocked until the actual overflow state appeared.
At about 150 milliseconds, the queue contained 1,836,100 bytes.
The queue overflow appeared after 603.130 milliseconds.
The sampled queue peak was 8,262,450 bytes before overflow reset the queue.
The probe then received `errACPSessionBufferOverflow` and passed under race instrumentation in 3.25 seconds.

These observations identify a timing failure in the test harness.
The unchanged test resumes its reader before the expected overflow.
The reader drains the queued output.
The fake worker then waits for cancellation, and the test waits for EOF.
The test configuration disables the production idle timeout.

| Evidence | Exact source |
| --- | --- |
| Fake emits the first chunk, then waits for the release file | `test_mistral_acp_runtime_test.go:357` |
| Fake emits 80 chunks of 128 KiB, then waits for cancellation | `test_mistral_acp_runtime_test.go:372` |
| Test releases the fake, waits 150 ms, then reads to EOF | `test_mistral_acp_runtime_test.go:2652` |
| Test blocks in `io.ReadAll` in the captured dump | `test_mistral_acp_runtime_test.go:2654` |
| Test configuration leaves timeout fields at zero | `test_mistral_acp_runtime_test.go:927` |
| Runtime checks the queue threshold | `mistral_acp_runtime.go:1156` |
| Runtime records the cause before cancellation | `mistral_acp_runtime.go:1173` |
| Runtime drains and resets the pending queue | `mistral_acp_runtime.go:1413` |
| Runtime waits for new events after the queue drains | `mistral_acp_runtime.go:1403` |
| Stream abort closes the pipe without the write mutex | `mistral_acp.go:904` |

The dump shows the reader waiting in the pipe and the runtime waiting for events.
It shows no mutex cycle.
The synchronized probe confirms that the production overflow path cancels the blocked writer and preserves the concrete cause.

The coordinator prohibited changes to tracked tests and production patches.
The original test remains unchanged.
The temporary probe changes only the observation barrier.

### Exact bounded timeout dump

Only host and scratch prefixes differ from the captured log.

```text
2026/12/24 12:04:18 Timezone initialized: UTC (UTC offset: +00:00)
panic: test timed out after 30s
	running tests:
		TestMistralACPDiagnosticsPipePrecedenceAndLogs (30s)
		TestMistralACPDiagnosticsPipePrecedenceAndLogs/pipe-close_precedence_under_blocked_reads_wins_over_generic_interrupted_error (30s)

goroutine 39 [running]:
testing.(*M).startAlarm.func1()
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2961 +0x490
created by time.goFunc
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/time/sleep.go:182 +0x44

goroutine 1 [chan receive]:
testing.(*T).Run(0xc0006c2248, {0x106fbf130, 0x2e}, 0x10bffab28)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2268 +0x7dc
testing.runTests.func1(0xc0006c2248)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2744 +0x78
testing.tRunner(0xc0006c2248, 0xc000c05a28)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2195 +0x168
testing.runTests({0x106ef9bd1, 0x1b}, {0x106fa8c37, 0x2c}, 0xc000013c38, {0x10c26d488, 0x270b, 0x270b}, {0x0?, 0xc0006bd998?, ...})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2742 +0x7a4
testing.(*M).Run(0xc000748be0)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2602 +0xb3c
main.main()
	_testmain.go:20216 +0x104

goroutine 54 [chan receive]:
testing.(*T).Run(0xc0006c2488, {0x1070ce0f8, 0x4d}, 0xc00099d160)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2268 +0x7dc
github.com/Wei-Shaw/sub2api/internal/service.TestMistralACPDiagnosticsPipePrecedenceAndLogs(0xc0006c2488)
	[PATCHED]/backend/internal/service/test_mistral_acp_runtime_test.go:2637 +0xb00
testing.tRunner(0xc0006c2488, 0x10bffab28)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2195 +0x168
created by testing.(*T).Run in goroutine 1
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2260 +0x7c0

goroutine 55 [select]:
io.(*pipe).read(0xc000cae000, {0xc0029fcce0, 0x21b320, 0xc0027fc000?})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/io/pipe.go:57 +0xd8
io.(*PipeReader).Read(...)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/io/pipe.go:134
bufio.(*Reader).Read(0xc000d2e000, {0xc0029fcce0, 0x21b320, 0x21b320})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/bufio/bufio.go:231 +0x1f8
io.ReadAll({0x10bf99fc8, 0xc000d2e000})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/io/io.go:722 +0xe4
github.com/Wei-Shaw/sub2api/internal/service.TestMistralACPDiagnosticsPipePrecedenceAndLogs.func8(0xc0006c26c8)
	[PATCHED]/backend/internal/service/test_mistral_acp_runtime_test.go:2654 +0x594
testing.tRunner(0xc0006c26c8, 0xc00099d160)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2195 +0x168
created by testing.(*T).Run in goroutine 54
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2260 +0x7c0

goroutine 82 [select]:
github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn(_, {_, _}, _, _)
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:1403 +0xb84
github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func1({0x10bfb8b48, 0xc000a2e2d0}, 0xc000788780)
	[PATCHED]/backend/internal/service/mistral_acp.go:1080 +0x3e8
github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func2()
	[PATCHED]/backend/internal/service/mistral_acp.go:1170 +0x94
created by github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP in goroutine 55
	[PATCHED]/backend/internal/service/mistral_acp.go:1168 +0xf64

goroutine 22 [IO wait]:
internal/poll.runtime_pollWait(0x13c136600, 0x72)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/runtime/netpoll.go:351 +0xa0
internal/poll.(*pollDesc).wait(0xc000c14500, 0x72, 0x1)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/internal/poll/fd_poll_runtime.go:84 +0xb8
internal/poll.(*pollDesc).waitRead(...)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/internal/poll/fd_poll_runtime.go:89
internal/poll.(*FD).Read(0xc000c144e0, {0xc000aa4000, 0x8000, 0x8000})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/internal/poll/fd_unix.go:170 +0x350
os.(*File).read(...)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/os/file_posix.go:30
os.(*File).Read(0xc00051c180, {0xc000aa4000, 0x8000, 0x8000})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/os/file.go:144 +0xb0
io.copyBuffer({0x10bf9bb48, 0xc0007a41c0}, {0x10bf99ba8, 0xc00051c180}, {0x0, 0x0, 0x0})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/io/io.go:429 +0x210
io.Copy(...)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/io/io.go:388
os.genericWriteTo(0xc00051c180, {0x10bf9bb48, 0xc0007a41c0})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/os/file.go:295 +0x50
os.(*File).WriteTo(0xc00051c180, {0x10bf9bb48, 0xc0007a41c0})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/os/file.go:273 +0x90
io.copyBuffer({0x10bf9bb48, 0xc0007a41c0}, {0x10bf99c68, 0xc00051c180}, {0x0, 0x0, 0x0})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/io/io.go:411 +0xac
io.Copy(...)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/io/io.go:388
github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker.func2()
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:653 +0x88
created by github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker in goroutine 56
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:652 +0x3e0

goroutine 21 [IO wait]:
internal/poll.runtime_pollWait(0x13c135e00, 0x72)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/runtime/netpoll.go:351 +0xa0
internal/poll.(*pollDesc).wait(0xc00024a0a0, 0x72, 0x0)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/internal/poll/fd_poll_runtime.go:84 +0xb8
internal/poll.(*pollDesc).waitRead(...)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/internal/poll/fd_poll_runtime.go:89
internal/poll.(*FD).Accept(0xc00024a080)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/internal/poll/fd_unix.go:618 +0x360
net.(*netFD).accept(0xc00024a080)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/net/fd_unix.go:149 +0x38
net.(*TCPListener).accept(0xc0006480c0)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/net/tcpsock_posix.go:159 +0x40
net.(*TCPListener).Accept(0xc0006480c0)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/net/tcpsock.go:387 +0x68
net/http.(*Server).Serve(0xc0007a4000, {0x10bfb5170, 0xc0006480c0})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/net/http/server.go:3578 +0x470
created by github.com/Wei-Shaw/sub2api/internal/service.newMistralACPManager in goroutine 56
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:457 +0x878

goroutine 23 [IO wait]:
internal/poll.runtime_pollWait(0x13c135c00, 0x72)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/runtime/netpoll.go:351 +0xa0
internal/poll.(*pollDesc).wait(0xc000c14440, 0x72, 0x1)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/internal/poll/fd_poll_runtime.go:84 +0xb8
internal/poll.(*pollDesc).waitRead(...)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/internal/poll/fd_poll_runtime.go:89
internal/poll.(*FD).Read(0xc000c14420, {0xc000da0000, 0x40000, 0x40000})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/internal/poll/fd_unix.go:170 +0x350
os.(*File).read(...)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/os/file_posix.go:30
os.(*File).Read(0xc00051c170, {0xc000da0000, 0x40000, 0x40000})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/os/file.go:144 +0xb0
bufio.(*Scanner).Scan(0xc000ccfcf0)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/bufio/scan.go:219 +0x87c
github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).read(0xc0007a4140, 0xc000a1c120, {0x10bf99c68, 0xc00051c170})
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:1015 +0x120
github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker.func3()
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:658 +0x78
created by github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker in goroutine 56
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:657 +0x4ec

goroutine 24 [syscall]:
syscall.syscalln(0x101039b60, {0xc000c84ca8, 0x6, 0x6})
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/runtime/sys_darwin.go:27 +0x20
syscall.syscall6(0x101039b60, 0x2dd5, 0xc000c84d78, 0x0, 0xc000c88000, 0x0, 0x0)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/syscall/syscall_darwin.go:407 +0xb4
syscall.wait4(0x2dd5, 0xc000c84d78, 0x0, 0xc000c88000)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/syscall/zsyscall_darwin_arm64.go:44 +0x60
syscall.Wait4(0x2dd5, 0xc000c84dd0, 0x0, 0xc000c88000)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/syscall/syscall_bsd.go:144 +0x48
os.(*Process).pidWait.func1(...)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/os/exec_unix.go:64
os.ignoringEINTR2[...](...)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/os/file_posix.go:273
os.(*Process).pidWait(0xc000648dc0)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/os/exec_unix.go:63 +0xe8
os.(*Process).wait(0xc000648dc0)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/os/exec_unix.go:28 +0x44
os.(*Process).Wait(...)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/os/exec.go:347
os/exec.(*Cmd).Wait(0xc000594b60)
	[HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/os/exec/exec.go:944 +0x74
github.com/Wei-Shaw/sub2api/internal/service.startACPChild.func1()
	[PATCHED]/backend/internal/service/mistral_acp_proc_unix.go:35 +0x40
github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker.func4()
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:663 +0x38
created by github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker in goroutine 56
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:662 +0x584

goroutine 25 [select]:
github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker.func5()
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:668 +0xb4
created by github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker in goroutine 56
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:666 +0x6fc

goroutine 26 [select]:
github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker.func6()
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:747 +0xd0
created by github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker in goroutine 56
	[PATCHED]/backend/internal/service/mistral_acp_runtime.go:745 +0x80c
FAIL	github.com/Wei-Shaw/sub2api/internal/service	32.526s
FAIL
```

## Both reported data races belong to the test helper

The unchanged targeted `TestMistralACPLazyStartAndClose` check found two data races and failed.
Both races are concurrent writes inside Gin 1.9.1 `SetMode`.

| Write | Test call chain |
| --- | --- |
| Gin `mode.go:72`, global `ginMode` | `mistralSvcContext:171` → `acpSend:94` |
| Gin `mode.go:77`, global `modeName` | `mistralSvcContext:171` → `acpSend:94` |
| First caller | `test_mistral_acp_runtime_test.go:1835`, child goroutine |
| Second caller | `test_mistral_acp_runtime_test.go:1842`, test goroutine |

The helper calls `gin.SetMode(gin.TestMode)` on every request.
The concurrent startup and cancellation requests both enter this helper.
Neither reported access stack points to production ACP state.

### Exact data-race stacks

Only host and scratch prefixes differ from the captured log.

```text
2026/12/24 12:06:10 Timezone initialized: UTC (UTC offset: +00:00)
==================
WARNING: DATA RACE
Write at 0x00010de634b0 by goroutine 21:
  github.com/gin-gonic/gin.SetMode()
      [HOST_GOMODCACHE]/github.com/gin-gonic/gin@v1.9.1/mode.go:72 +0x34
  github.com/Wei-Shaw/sub2api/internal/service.mistralSvcContext()
      [PATCHED]/backend/internal/service/test_mistral_service_test.go:171 +0x28
  github.com/Wei-Shaw/sub2api/internal/service.acpSend()
      [PATCHED]/backend/internal/service/test_mistral_acp_runtime_test.go:94 +0x330
  github.com/Wei-Shaw/sub2api/internal/service.TestMistralACPLazyStartAndClose()
      [PATCHED]/backend/internal/service/test_mistral_acp_runtime_test.go:1842 +0x2f8
  testing.tRunner()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2195 +0x164
  testing.(*T).Run.gowrap1()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2260 +0x34

Previous write at 0x00010de634b0 by goroutine 22:
  github.com/gin-gonic/gin.SetMode()
      [HOST_GOMODCACHE]/github.com/gin-gonic/gin@v1.9.1/mode.go:72 +0x34
  github.com/Wei-Shaw/sub2api/internal/service.mistralSvcContext()
      [PATCHED]/backend/internal/service/test_mistral_service_test.go:171 +0x28
  github.com/Wei-Shaw/sub2api/internal/service.acpSend()
      [PATCHED]/backend/internal/service/test_mistral_acp_runtime_test.go:94 +0x330
  github.com/Wei-Shaw/sub2api/internal/service.TestMistralACPLazyStartAndClose.func1()
      [PATCHED]/backend/internal/service/test_mistral_acp_runtime_test.go:1835 +0xf4

Goroutine 21 (running) created at:
  testing.(*T).Run()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2260 +0x7bc
  testing.runTests.func1()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2744 +0x74
  testing.tRunner()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2195 +0x164
  testing.runTests()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2742 +0x7a0
  testing.(*M).Run()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2602 +0xb38
  main.main()
      _testmain.go:20216 +0x100

Goroutine 22 (running) created at:
  github.com/Wei-Shaw/sub2api/internal/service.TestMistralACPLazyStartAndClose()
      [PATCHED]/backend/internal/service/test_mistral_acp_runtime_test.go:1834 +0x218
  testing.tRunner()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2195 +0x164
  testing.(*T).Run.gowrap1()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2260 +0x34
==================
==================
WARNING: DATA RACE
Write at 0x00010dd3fcc0 by goroutine 21:
  github.com/gin-gonic/gin.SetMode()
      [HOST_GOMODCACHE]/github.com/gin-gonic/gin@v1.9.1/mode.go:77 +0x4c
  github.com/Wei-Shaw/sub2api/internal/service.mistralSvcContext()
      [PATCHED]/backend/internal/service/test_mistral_service_test.go:171 +0x28
  github.com/Wei-Shaw/sub2api/internal/service.acpSend()
      [PATCHED]/backend/internal/service/test_mistral_acp_runtime_test.go:94 +0x330
  github.com/Wei-Shaw/sub2api/internal/service.TestMistralACPLazyStartAndClose()
      [PATCHED]/backend/internal/service/test_mistral_acp_runtime_test.go:1842 +0x2f8
  testing.tRunner()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2195 +0x164
  testing.(*T).Run.gowrap1()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2260 +0x34

Previous write at 0x00010dd3fcc0 by goroutine 22:
  github.com/gin-gonic/gin.SetMode()
      [HOST_GOMODCACHE]/github.com/gin-gonic/gin@v1.9.1/mode.go:77 +0x4c
  github.com/Wei-Shaw/sub2api/internal/service.mistralSvcContext()
      [PATCHED]/backend/internal/service/test_mistral_service_test.go:171 +0x28
  github.com/Wei-Shaw/sub2api/internal/service.acpSend()
      [PATCHED]/backend/internal/service/test_mistral_acp_runtime_test.go:94 +0x330
  github.com/Wei-Shaw/sub2api/internal/service.TestMistralACPLazyStartAndClose.func1()
      [PATCHED]/backend/internal/service/test_mistral_acp_runtime_test.go:1835 +0xf4

Goroutine 21 (running) created at:
  testing.(*T).Run()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2260 +0x7bc
  testing.runTests.func1()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2744 +0x74
  testing.tRunner()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2195 +0x164
  testing.runTests()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2742 +0x7a0
  testing.(*M).Run()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2602 +0xb38
  main.main()
      _testmain.go:20216 +0x100

Goroutine 22 (running) created at:
  github.com/Wei-Shaw/sub2api/internal/service.TestMistralACPLazyStartAndClose()
      [PATCHED]/backend/internal/service/test_mistral_acp_runtime_test.go:1834 +0x218
  testing.tRunner()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2195 +0x164
  testing.(*T).Run.gowrap1()
      [HOST_GOMODCACHE]/golang.org/toolchain@v0.0.1-go1.27.5.darwin-arm64/src/testing/testing.go:2260 +0x34
==================
--- FAIL: TestMistralACPLazyStartAndClose (0.41s)
    testing.go:1867: race detected during execution of test
FAIL
FAIL	github.com/Wei-Shaw/sub2api/internal/service	1.707s
FAIL
```

## All 43 original top-level tests have an outcome

The remaining-test command completed in 102.387 seconds with exit code 0.
It ran 42 top-level Mistral runtime and service tests.
Of these, 41 passed and one Linux-only test skipped on macOS.

The command excluded the already diagnosed lazy-start test.
It skipped only this nested test from the diagnostics group:

```text
TestMistralACPDiagnosticsPipePrecedenceAndLogs/
pipe-close_precedence_under_blocked_reads_wins_over_generic_interrupted_error
```

Every other nested diagnostics test ran.
The remaining run reports 41 passes, including the diagnostics group after the targeted skip.
Full accounting separates that partial diagnostics group from the 40 complete original passes.
The other outcomes are one platform skip and one separately reproduced race failure.
The separately reproduced nested timeout remains a failure of the original diagnostics test.

| Original test | Accounting |
| --- | --- |
| `TestMistralACPLazyStartAndClose` | Separate targeted race run. Two helper races. Exit 1. |
| Diagnostics pipe-close nested test | Race timeout at 30 s. Non-race pass. Synchronized temporary probe passes. |
| `TestMistralACPLinuxGLIBCActivationFixtures` | Existing Linux platform skip. |
| Other original top-level tests | All 40 pass in full. The diagnostics group passes only after the exact nested skip. |

The suite is fully accounted for.
The original complete suite cannot receive a clean race-pass result while these test defects remain.

The remaining run used `-race -tags=unit -count=1 -timeout=3m`.
The targeted race and non-race reproductions each used a 30-second timeout.
The following list names all 43 original tests.

| Original test | Race outcome |
| --- | --- |
| TestMistralACPFakeAgent | Pass |
| TestMistralACPPoolLifecycle | Pass |
| TestMistralACPEgressFailures | Pass |
| TestMistralACPMCPBatchAndResume | Pass |
| TestMistralParseACPSessionUpdateContentShapes | Pass |
| TestMistralACPProvisionerAndGLIBC | Pass |
| TestMistralACPInstallStatusMarkerAndDeletion | Pass |
| TestMistralACPMarkerWriteFailureStopsReprobe | Pass |
| TestMistralACPAdminInstallReplacesBrokenBinary | Pass |
| TestMistralACPRequestTimeFallbackDownloads | Pass |
| TestMistralACPConcurrencyRelativeDataDirAndCancel | Pass |
| TestMistralACPReplacementGuardsAndRemoteSource | Pass |
| TestMistralACPFreshInstallOwnershipAndLocalFailure | Pass |
| TestMistralACPInstallKeepsStatError | Pass |
| TestMistralACPProbeCancelAndCancelDuringSmoke | Pass |
| TestMistralACPPathFirst | Pass |
| TestMistralACPPathReplacementAndCancellation | Pass |
| TestMistralACPZipProgressAndCopyProgress | Pass |
| TestMistralACPLinuxGLIBCActivationFixtures | Existing Linux-only skip |
| TestMistralACPSessionReplyOrdering | Pass |
| TestMistralACPCallCancellation | Pass |
| TestMistralACPLazyStartAndClose | Fail. Two Gin helper races |
| TestMistralACPPrivateLoaderFollowsExecutable | Pass |
| TestMistralACPColdHistoryCatalogAndEgressFilter | Pass |
| TestMistralACPStreamingBridge | Pass |
| TestMistralACPCorrectiveHints | Pass |
| TestMistralACPKeepaliveAndIdleTimeouts | Pass |
| TestMistralACPDiagnosticsPipePrecedenceAndLogs | Exact nested timeout reproduced. Other subtests pass |
| TestMistralACPResumedRequiredToolChoice | Pass |
| TestMistralHTTPLanePayloadAndNormalizer | Pass |
| TestMistralWalletFallbackAndRateLimits | Pass |
| TestMistralErrorSlotAndRetryAfter | Pass |
| TestMistralLaneStateAndModelLimits | Pass |
| TestMistralCatalogPricingAndMetadata | Pass |
| TestMistralGatewayACPAndResponsesBridge | Pass |
| TestMistralQuotaProbeAndAdminHooks | Pass |
| TestMistralOfficialEligibilityAndSubscription403 | Pass |
| TestMistralBackgroundBalanceCheckWorker | Pass |
| TestMistralChannelMonitorValidationAndQuotaFetcher | Pass |
| TestMistralBackoffExpiry | Pass |
| TestMistralPartialBillingObservations | Pass |
| TestMistralNormalizerDoneImmediateSettlement | Pass |
| TestMistralDownstreamConsumersKeepaliveSafety | Pass |

## Part 2A: local loopback results

## Race failure storm

The command used `go test -race -tags=unit -count=1 -run '^TestEvalPerfStorm$' -timeout 90s ./internal/service`.
The command passed in 5.289 seconds.
The peak active task count was 64.
All 64 tasks returned the expected result or typed cause.
The goroutine count returned from 2 to 2.
Both manager closes returned nil.
The detector reported zero data races.
The final process scan found zero fake ACP workers.

| Case | Correct tasks |
| --- | ---: |
| bridge | 4 |
| cancel | 6 |
| cancelled | 4 |
| done_keepopen | 6 |
| frozen_cancelled | 4 |
| hint | 4 |
| idle | 6 |
| non200_paced | 4 |
| non200_stalled | 4 |
| normal_nonstream | 8 |
| normal_stream | 8 |
| overflow | 6 |

## Component benchmarks use five samples

Each selected row has five samples. Values below show median / mean.
The numerical archive below contains the full raw series and deltas.
The request contains 143,360 bytes, 36 messages, 12 schemas, and 19 historical calls.
The cold-history benchmark includes request parsing.
The SSE fixtures contain about 100 KiB and 200 data chunks.
The `Relay_native` row measures reasoning before the native tool name arrives.
The `NativeFastPass100KiB` row measures argument chunks after the native name is known.

| Case | Variant | ns/op | B/op | allocs/op | MB/s |
| --- | --- | ---: | ---: | ---: | ---: |
| Filter140KiB | baseline | 121407 / 119270.400 | 151417 / 151417.800 | 15 / 15 | 1180.820 / 1202.744 |
| Filter140KiB | patched | 117280 / 119195.800 | 151121 / 151122 | 14 / 14 | 1222.370 / 1203.846 |
| HintRound1NoMatch140KiB | baseline | 0 / 0 | 0 / 0 | 0 / 0 | n/a |
| HintRound1NoMatch140KiB | patched | 82932 / 82267 | 128624 / 128624 | 7 / 7 | 1728.660 / 1751.668 |
| HintRound2NestedMatch140KiB | baseline | 0 / 0 | 0 / 0 | 0 / 0 | n/a |
| HintRound2NestedMatch140KiB | patched | 144178 / 144605.400 | 411902 / 411908.800 | 49 / 49 | 994.320 / 991.702 |
| Relay_native | baseline | 210155 / 208446.800 | 81628 / 81631 | 402 / 402 | 478.440 / 484.728 |
| Relay_native | patched | 932725 / 955617.600 | 776706 / 776713.600 | 6786 / 6786 | 107.800 / 105.444 |
| Relay_single | baseline | 208601 / 207456.200 | 81634 / 81632.400 | 402 / 402 | 481.570 / 486.600 |
| Relay_single | patched | 992834 / 991945.200 | 784600 / 784612 | 6921 / 6920.800 | 101.180 / 101.346 |
| Relay_triple | baseline | 231595 / 222291.800 | 81630 / 81629.800 | 402 / 402 | 434.640 / 454.992 |
| Relay_triple | patched | 949238 / 969588.400 | 789359 / 789331.400 | 6987 / 6987 | 106.040 / 104.062 |
| Relay_mixed | baseline | 199780 / 201665.600 | 81630 / 81632 | 402 / 402 | 503.130 / 498.740 |
| Relay_mixed | patched | 1060997 / 1032626.200 | 791220 / 791246.400 | 7029 / 7028.600 | 94.740 / 97.604 |
| Relay_single-fallback | baseline | 222118 / 220066.400 | 81630 / 81630 | 402 / 402 | 453.190 / 458.526 |
| Relay_single-fallback | patched | 937250 / 954542.600 | 778989 / 778963.600 | 6823 / 6823 | 107.400 / 105.600 |
| ColdHistory140KiB_36Messages_19Calls | baseline | 1275025 / 1269513.600 | 2140317 / 2140368.400 | 2874 / 2874 | 112.440 / 112.944 |
| ColdHistory140KiB_36Messages_19Calls | patched | 1268646 / 1270479.200 | 2137652 / 2137513.400 | 3024 / 3023.400 | 113 / 112.844 |
| DirectNormalizer200Chunks | baseline | 797662 / 803666 | 882068 / 882069.200 | 7425 / 7425 | 126.050 / 125.366 |
| DirectNormalizer200Chunks | patched | 736377 / 742605 | 881953 / 881945.200 | 7425 / 7424.600 | 136.540 / 135.624 |
| NativeFastPass100KiB | baseline | 188098 / 194307 | 81641 / 81636.200 | 402 / 402 | 544.400 / 528.372 |
| NativeFastPass100KiB | patched | 245678 / 235723.600 | 205529 / 205521.400 | 876 / 876 | 416.810 / 437.704 |

HEAD has no corrective-hint implementation. Its incremental hint cost is zero.
The native fast-pass median rose by 30.612%.
Its mean rose by 21.315%.
The reasoning-before-tool-name median rose by 343.827%.
The bridge parses each unresolved reasoning chunk before its native pass state becomes active.
The native pass state uses the production fast branch after name resolution.

## Local gateway load uses C = 16, 64, and 128

Each variant completed 832 final turns. All 1,664 final turns succeeded.
All six runs recorded zero missing first-thinking origins and zero extra goroutines after close.
Each warm continuation wave reused all C parked sessions.
The final outputs supersede initial load timing rows with missing source origins.
The archive below contains only the final load summaries with complete timing origins.

| C | Variant | Turns/s | Latency p50/p95/p99/max ms | TTFT p50/p95/p99 ms | Relay p50/p95/p99 ms | Heap peak MiB | Alloc KiB/turn | GC delta |
| ---: | --- | ---: | --- | --- | --- | ---: | ---: | ---: |
| 16 | baseline | 57.720 | 85.348/291.688/291.759/291.759 | 12.332/32.417/35.722 | 3.694/17.459/20.404 | 40.299 | 1283.122 | 6 |
| 16 | patched | 57.879 | 86.247/287.346/297.332/297.332 | 17.301/32.586/34.806 | 5.449/21.662/23.683 | 30.036 | 1691.037 | 8 |
| 64 | baseline | 187.258 | 87.392/353.201/506.481/510.369 | 19.710/241.296/246.400 | 8.163/25.010/43.358 | 78.960 | 1269.070 | 12 |
| 64 | patched | 185.912 | 107.464/413.204/480.677/495.666 | 38.473/223.374/232.490 | 18.645/38.476/48.833 | 88.543 | 1674.305 | 14 |
| 128 | baseline | 300.021 | 122.393/505.095/606.434/726.702 | 47.176/344.380/444.597 | 10.086/45.983/52.242 | 138.692 | 1251.365 | 15 |
| 128 | patched | 290.154 | 144.895/564.878/706.972/782.250 | 69.635/420.170/520.568 | 27.350/65.934/73.872 | 153.818 | 1660.571 | 19 |

| C | Variant | Mutex delay ns | Contention count | Warm hits | Bridge/hint activations | Keepalive comments |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 16 | baseline | 273965437 | 676 | 48/48 | 0/0 | 0 |
| 16 | patched | 475106554 | 965 | 48/48 | 16/16 | 449 |
| 64 | baseline | 13148215793 | 7369 | 192/192 | 0/0 | 0 |
| 64 | patched | 12880521924 | 5387 | 192/192 | 64/64 | 1787 |
| 128 | baseline | 43760741279 | 13203 | 384/384 | 0/0 | 0 |
| 128 | patched | 52954025868 | 13125 | 384/384 | 128/128 | 3707 |

At C=128, throughput changed by -3.289%.
Allocation per turn changed by 32.701%.
Cumulative mutex delay sums waiting time across goroutines. It can exceed wall time.
Cumulative stack rows overlap and must not be added together.
The dominant stacks include acquireTurn, applyUpdate, process launch, and serveChat.
Patched writeFrame accumulated 8.95 ms at C=64 and 160.33 ms at C=128.
Its cumulative share remained below one percent in both profiles.
The C=16 profile had no separate sampled writeFrame row.

## Applicability limits

The production manager caps worker capacity at four.
The local fixture sets manager capacity to C before it starts workers.
These runs measure scaling above that production cap.
The fake worker reads real profiles and uses real egress and MCP endpoints.
It does not execute TypeScript or enforce Vibe's native-tool denial policy.
The local success rate measures delivery and lifecycle behavior.
The slow fixture uses a 15-millisecond keepalive interval and 25-millisecond physical activity intervals.
The memory statistics cover the gateway process and exclude worker RSS.
Each concurrency level has one final four-wave run.
The host has 12 logical CPUs and 16 GiB of physical memory.
The desktop, browser, and other agent processes remained active.
One during-run sample recorded Cometixy at 79.0%, AgentSpeed at 31.8%, and WindowServer at 23.3% of one CPU.
It also recorded SceneWallpaper at 17.9% and agy at 14.1%.
The root ran no competing Go test, benchmark, or live workload during this worker's CPU ownership.
The microbenchmarks and load runs ran in sequence.

| Snapshot | User/system/idle CPU % | Load average 1/5/15 min |
| --- | --- | --- |
| host-before-final-baseline-c128.log | 9.420/10.100/80.470 | 3.710/5.990/7.350 |
| host-before-final-baseline-c16.log | 27.240/19.230/53.520 | 8.010/7.620/8.110 |
| host-before-final-baseline-c64.log | 22.940/12.180/64.870 | 4.180/6.410/7.570 |
| host-before-final-patched-c128.log | 13.790/12.750/73.440 | 4.280/5.320/6.860 |
| host-before-final-patched-c16.log | 12.830/12.500/74.660 | 3.710/5.680/7.160 |
| host-before-final-patched-c64.log | 9.690/10.700/79.590 | 4/5.450/6.990 |


## Part 2B: real C=4 burst, with a budget-limited warm comparison

Part 2B uses real `vibe-acp 3.2.0` workers and the official API.
Each variant shares one production manager with `memoryLimitBytes=4 << 30` and capacity four.
The four cold lanes use R1, R2, R3, and R4 concurrently.
The driver lets every cold turn finish naturally.
It applies no tool-frame barrier, delay, or pacing to either burst.
After the last cold completion, it dispatches all four continuations together.
The four continuations contain synthetic successful caller tool results.

HEAD completed both live waves.
Patched completed the cold wave.
The 60-request cap then blocked all four patched warm attempts locally.
The patched warm end-to-end comparison remains incomplete.
No official request exceeded the authorization.

| Measure | HEAD | Patched |
| --- | ---: | ---: |
| Cold wave wall time, s | 20.099532750 | 48.034830958 |
| Cold latency min / p50 / p95 / max, s | 3.400563667 / 5.440258125 / 20.095680000 / 20.095680000 | 2.096612667 / 6.438938875 / 48.031261542 / 48.031261542 |
| Cold schema-valid caller turns | 4/4 | 4/4 |
| Cold physical requests | 8 | 4 |
| Warm live wall time, s | 5.000640916 | Unmeasured. Budget gate blocked all attempts |
| Warm live latency min / p50 / p95 / max, s | 4.128156041 / 4.552672209 / 4.996950709 / 4.996950709 | Unmeasured |
| Warm schema-valid caller turns | 4/4 | Unmeasured |
| Warm physical requests | 4 | 0 |
| Same worker, session, and RPC resume at egress attempt | 4/4 | 1/4 local attempts |
| Completed official warm resumes | 4/4 | 0. Budget blocked |
| Cold native tool denials | 1 | 0 |
| Warm native tool denials | 0 | Unmeasured |
| Upstream attempt-cap / ACP busy / official HTTP 429 | 0 / 0 / 0 | 0 / 0 / 0 |
| Peak summed worker RSS, MiB | 1169.656250 | 1223.843750 |
| Observed worker or descendant PIDs after close | 0 | 0 |

Percentiles use the nearest-rank rule over four caller latencies.
For four samples, p95 equals the maximum.
The source clocks record full caller duration, including gateway and worker startup.
HEAD cold R2 made five physical requests.
It produced one real native denial and one `search_tool_functions` response event.
Its caller trace also contained one text-before-thinking event.
The other HEAD cold lanes used one request each.
All patched cold lanes used one request each.
All 16 official burst requests passed the raw-byte `messages[0]` identity check.

### Natural completion spread exceeds the patched parked-session TTL

| Measure | HEAD | Patched |
| --- | ---: | ---: |
| Production parked-session TTL, s | 30 | 30 |
| Natural cold completion spread, s | 16.695119959 | 45.934979125 |
| TTL minus cold spread, s | 13.304880041 | -15.934979125 |
| Latest warm dispatch after last cold completion, ms | 2.596 | 3.349 |

HEAD's TTL comfortably covers its cold spread.
Patched's TTL does not cover its cold spread.
The patched R3 lane took 48.031261542 seconds and generated 9,553 reasoning tokens.
Three other sessions exceeded their parked TTL while that lane completed.
The latest warm dispatch still met the one-second requirement.
The failed TTL condition therefore reflects natural spread, rather than a dispatch delay.

The TTL constant appears at patched `mistral_acp_runtime.go:36` and HEAD `mistral_acp_runtime.go:34`.
Patched sets the actual park timestamp at `:1887` and starts the expiry timer at `:1889`.
Its expiry path starts at `:1778`.
The corresponding HEAD lines are `:1517`, `:1519`, and `:1414`.

Each park gap below starts at the manager's recorded park timestamp.
It ends at the first continuation egress attempt.
This metric includes gateway and RPC dispatch after session selection.
The dispatch gap starts at the last cold caller completion.
The caller gap starts at that lane's cold caller completion.
A zero first-thinking value means that the model emitted no observed reasoning text.

| Variant | Lane | Natural cold latency s | Cold first-thinking / relay lag ms | Caller gap ms | Park-to-egress gap ms | Dispatch after last cold ms | Warm caller latency s | Same session / worker / RPC | Outcome |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: | --- | --- |
| HEAD | R1 | 3.400563667 | 0.000 / 0.000 | 16697.652 | 16724.837 | 2.532 | 4.128156041 | yes / yes / yes | Valid caller tool call, DONE |
| HEAD | R2 | 20.095680000 | 6905.221 / 4.256 | 2.546 | 26.882 | 2.546 | 4.552672209 | yes / yes / yes | Valid caller tool call, DONE |
| HEAD | R3 | 8.310617083 | 4492.840 / 4.109 | 11786.884 | 11824.320 | 2.596 | 4.996950709 | yes / yes / yes | Valid caller tool call, DONE |
| HEAD | R4 | 5.440258125 | 4443.017 / 2.962 | 14657.929 | 14695.282 | 2.506 | 4.727585959 | yes / yes / yes | Valid caller tool call, DONE |
| Patched | R1 | 2.096612667 | 0.000 / 0.000 | 45938.327 | 46036.445 | 3.348 | 0.099082250 local | no / no / no | Local HTTP 509, zero official request |
| Patched | R2 | 14.413742500 | 0.000 / 0.000 | 33620.983 | 33718.961 | 3.315 | 0.098800583 local | no / no / no | Local HTTP 509, zero official request |
| Patched | R3 | 48.031261542 | 5160.679 / 4.227 | 3.315 | 31.898 | 3.315 | 0.031718959 local | yes / yes / yes | Local HTTP 509, zero official request |
| Patched | R4 | 6.438938875 | 5602.561 / 6.889 | 41595.814 | 41697.403 | 3.349 | 0.102532625 local | no / yes / no | Local HTTP 509, zero official request |

HEAD warm first-thinking times for R1–R4 were 2738.798, 2683.314, 3052.545, and 3157.560 ms.
The corresponding relay lags were 4.403, 4.372, 3.156, and 3.961 ms.
Patched warm first-thinking latency is unmeasured because the budget gate blocked transmission.

Patched's local warm wave lasted 0.105148125 seconds.
Those local rejection durations are not live model latency.
The temporary driver's `physical=1` field counts entry into the egress adapter.
For blocked attempts, that field does not mean that the controller sent an official request.
The controller ledger is the physical-request authority.
Patched reused the original R3 session at the blocked attempt.
R1, R2, and R4 used new session identities after expiry.
R4 retained its worker process but changed its session and RPC identity.
Thus, the manager reuse observation is 1/4, while successful official warm completion is unmeasured.

### Live memory and teardown limits

The driver sampled RSS every 100 ms.
It summed worker processes and their descendants, and excluded the gateway process.
Sampling can miss a peak between samples.
Both manager closes left zero observed worker or descendant PIDs.
The final PID check included reparented descendants from the observed set.

Part 2B follows Part 1 and all local benchmarks.
No local benchmark or compiler overlapped a live burst.
The host desktop and other background applications remained active.
These single paired bursts do not establish a population latency difference.
The patched long-reasoning sample also invalidates a general claim that 30 seconds covers four natural cold lanes.
The fixed TTL and budget prevent acceptance of a complete patched warm-wave comparison in this run.

### Exact Part 2B physical request ledger

All times use UTC on 2026-12-24.
Part 1 used requests 1–44. The combined total is exactly 60.
The companion live report contains the complete 60-row ledger.
Four local HTTP 509 rejections follow sequence 60 and sent no official request.

| No. | Variant / case | Round | Start UTC | End UTC | HTTP | Transport code |
| ---: | --- | ---: | --- | --- | ---: | --- |
| 45 | HEAD/BURST-cold-R1 | 1 | 13:32:16.843 | 13:32:19.487 | 200 | none |
| 46 | HEAD/BURST-cold-R4 | 1 | 13:32:18.091 | 13:32:21.540 | 200 | ECONNRESET |
| 47 | HEAD/BURST-cold-R2 | 1 | 13:32:18.094 | 13:32:20.812 | 200 | ECONNRESET |
| 48 | HEAD/BURST-cold-R3 | 1 | 13:32:18.156 | 13:32:24.420 | 200 | ECONNRESET |
| 49 | HEAD/BURST-cold-R2 | 2 | 13:32:20.828 | 13:32:23.500 | 200 | ECONNRESET |
| 50 | HEAD/BURST-cold-R2 | 3 | 13:32:23.512 | 13:32:26.165 | 200 | ECONNRESET |
| 51 | HEAD/BURST-cold-R2 | 4 | 13:32:26.193 | 13:32:31.405 | 200 | ECONNRESET |
| 52 | HEAD/BURST-cold-R2 | 5 | 13:32:31.497 | 13:32:36.214 | 200 | ECONNRESET |
| 53 | HEAD/BURST-warm-R2 | 1 | 13:32:36.325 | 13:32:40.774 | 200 | ECONNRESET |
| 54 | HEAD/BURST-warm-R1 | 1 | 13:32:36.327 | 13:32:40.351 | 200 | none |
| 55 | HEAD/BURST-warm-R4 | 1 | 13:32:36.337 | 13:32:40.951 | 200 | ECONNRESET |
| 56 | HEAD/BURST-warm-R3 | 1 | 13:32:36.338 | 13:32:41.216 | 200 | ECONNRESET |
| 57 | Patched/BURST-cold-R1 | 1 | 13:33:28.101 | 13:33:29.393 | 200 | ECONNRESET |
| 58 | Patched/BURST-cold-R2 | 1 | 13:33:29.400 | 13:33:41.784 | 200 | none |
| 59 | Patched/BURST-cold-R4 | 1 | 13:33:29.401 | 13:33:33.805 | 200 | ECONNRESET |
| 60 | Patched/BURST-cold-R3 | 1 | 13:33:29.429 | 13:34:15.398 | 200 | ECONNRESET |

## Complete local numerical records

The benchmark archive contains all five samples and their mean and median values.
The deltas use the recorded benchmark values.
A relative delta equals `100 * (Patched / HEAD - 1)`.
A missing HEAD hint implementation has zero incremental cost and no defined relative percentage.

<details>
<summary>All benchmark samples and deltas</summary>

```json
{
  "payloads": {
    "component_request_bytes": 143360,
    "messages": 36,
    "caller_schemas": 12,
    "historical_calls": 19,
    "native_fastpass_bytes": 102400,
    "native_fastpass_data_chunks": 200,
    "preliminary_native_fastpass_bytes": 93503
  },
  "sample_count": 5,
  "cases": {
    "Filter140KiB": {
      "baseline": [
        {
          "iterations": 2830,
          "ns_per_op": 121407,
          "mb_per_s": 1180.82,
          "bytes_per_op": 151423,
          "allocs_per_op": 15
        },
        {
          "iterations": 2972,
          "ns_per_op": 115500,
          "mb_per_s": 1241.21,
          "bytes_per_op": 151417,
          "allocs_per_op": 15
        },
        {
          "iterations": 2683,
          "ns_per_op": 121627,
          "mb_per_s": 1178.69,
          "bytes_per_op": 151412,
          "allocs_per_op": 15
        },
        {
          "iterations": 3100,
          "ns_per_op": 115711,
          "mb_per_s": 1238.95,
          "bytes_per_op": 151425,
          "allocs_per_op": 15
        },
        {
          "iterations": 3043,
          "ns_per_op": 122107,
          "mb_per_s": 1174.05,
          "bytes_per_op": 151412,
          "allocs_per_op": 15
        }
      ],
      "patched": [
        {
          "iterations": 2725,
          "ns_per_op": 116817,
          "mb_per_s": 1227.21,
          "bytes_per_op": 151124,
          "allocs_per_op": 14
        },
        {
          "iterations": 3094,
          "ns_per_op": 117280,
          "mb_per_s": 1222.37,
          "bytes_per_op": 151121,
          "allocs_per_op": 14
        },
        {
          "iterations": 3235,
          "ns_per_op": 116411,
          "mb_per_s": 1231.5,
          "bytes_per_op": 151121,
          "allocs_per_op": 14
        },
        {
          "iterations": 2958,
          "ns_per_op": 126387,
          "mb_per_s": 1134.29,
          "bytes_per_op": 151119,
          "allocs_per_op": 14
        },
        {
          "iterations": 3018,
          "ns_per_op": 119084,
          "mb_per_s": 1203.86,
          "bytes_per_op": 151125,
          "allocs_per_op": 14
        }
      ],
      "statistics": {
        "baseline": {
          "absent": false,
          "ns_per_op": {
            "mean": 119270.4,
            "median": 121407
          },
          "bytes_per_op": {
            "mean": 151417.8,
            "median": 151417
          },
          "allocs_per_op": {
            "mean": 15,
            "median": 15
          },
          "mb_per_s": {
            "mean": 1202.744,
            "median": 1180.82
          }
        },
        "patched": {
          "absent": false,
          "ns_per_op": {
            "mean": 119195.8,
            "median": 117280
          },
          "bytes_per_op": {
            "mean": 151122,
            "median": 151121
          },
          "allocs_per_op": {
            "mean": 14,
            "median": 14
          },
          "mb_per_s": {
            "mean": 1203.846,
            "median": 1222.37
          }
        }
      },
      "deltas": {
        "ns_per_op": {
          "median": {
            "absolute": -4127,
            "percent": -3.399309759733788
          },
          "mean": {
            "absolute": -74.59999999999127,
            "percent": -0.06254695213564411
          }
        },
        "bytes_per_op": {
          "median": {
            "absolute": -296,
            "percent": -0.1954866362429582
          },
          "mean": {
            "absolute": -295.79999999998836,
            "percent": -0.1953535185427264
          }
        },
        "allocs_per_op": {
          "median": {
            "absolute": -1,
            "percent": -6.666666666666667
          },
          "mean": {
            "absolute": -1,
            "percent": -6.666666666666667
          }
        },
        "mb_per_s": {
          "median": {
            "absolute": 41.549999999999955,
            "percent": 3.518741213732826
          },
          "mean": {
            "absolute": 1.1020000000000891,
            "percent": 0.09162382019782175
          }
        }
      }
    },
    "HintRound1NoMatch140KiB": {
      "baseline": [],
      "patched": [
        {
          "iterations": 4620,
          "ns_per_op": 75343,
          "mb_per_s": 1902.77,
          "bytes_per_op": 128624,
          "allocs_per_op": 7
        },
        {
          "iterations": 5016,
          "ns_per_op": 76079,
          "mb_per_s": 1884.35,
          "bytes_per_op": 128624,
          "allocs_per_op": 7
        },
        {
          "iterations": 5240,
          "ns_per_op": 86065,
          "mb_per_s": 1665.72,
          "bytes_per_op": 128624,
          "allocs_per_op": 7
        },
        {
          "iterations": 4038,
          "ns_per_op": 90916,
          "mb_per_s": 1576.84,
          "bytes_per_op": 128624,
          "allocs_per_op": 7
        },
        {
          "iterations": 4090,
          "ns_per_op": 82932,
          "mb_per_s": 1728.66,
          "bytes_per_op": 128624,
          "allocs_per_op": 7
        }
      ],
      "statistics": {
        "baseline": {
          "absent": true,
          "ns_per_op": {
            "mean": 0,
            "median": 0
          },
          "bytes_per_op": {
            "mean": 0,
            "median": 0
          },
          "allocs_per_op": {
            "mean": 0,
            "median": 0
          },
          "mb_per_s": {
            "mean": null,
            "median": null
          }
        },
        "patched": {
          "absent": false,
          "ns_per_op": {
            "mean": 82267,
            "median": 82932
          },
          "bytes_per_op": {
            "mean": 128624,
            "median": 128624
          },
          "allocs_per_op": {
            "mean": 7,
            "median": 7
          },
          "mb_per_s": {
            "mean": 1751.6680000000001,
            "median": 1728.66
          }
        }
      },
      "deltas": {
        "ns_per_op": {
          "median": {
            "absolute": 82932,
            "percent": null
          },
          "mean": {
            "absolute": 82267,
            "percent": null
          }
        },
        "bytes_per_op": {
          "median": {
            "absolute": 128624,
            "percent": null
          },
          "mean": {
            "absolute": 128624,
            "percent": null
          }
        },
        "allocs_per_op": {
          "median": {
            "absolute": 7,
            "percent": null
          },
          "mean": {
            "absolute": 7,
            "percent": null
          }
        },
        "mb_per_s": {
          "median": {
            "absolute": null,
            "percent": null
          },
          "mean": {
            "absolute": null,
            "percent": null
          }
        }
      }
    },
    "HintRound2NestedMatch140KiB": {
      "baseline": [],
      "patched": [
        {
          "iterations": 2359,
          "ns_per_op": 149593,
          "mb_per_s": 958.33,
          "bytes_per_op": 411939,
          "allocs_per_op": 49
        },
        {
          "iterations": 2817,
          "ns_per_op": 144252,
          "mb_per_s": 993.82,
          "bytes_per_op": 411937,
          "allocs_per_op": 49
        },
        {
          "iterations": 2617,
          "ns_per_op": 144178,
          "mb_per_s": 994.32,
          "bytes_per_op": 411880,
          "allocs_per_op": 49
        },
        {
          "iterations": 2617,
          "ns_per_op": 142636,
          "mb_per_s": 1005.07,
          "bytes_per_op": 411902,
          "allocs_per_op": 49
        },
        {
          "iterations": 2641,
          "ns_per_op": 142368,
          "mb_per_s": 1006.97,
          "bytes_per_op": 411886,
          "allocs_per_op": 49
        }
      ],
      "statistics": {
        "baseline": {
          "absent": true,
          "ns_per_op": {
            "mean": 0,
            "median": 0
          },
          "bytes_per_op": {
            "mean": 0,
            "median": 0
          },
          "allocs_per_op": {
            "mean": 0,
            "median": 0
          },
          "mb_per_s": {
            "mean": null,
            "median": null
          }
        },
        "patched": {
          "absent": false,
          "ns_per_op": {
            "mean": 144605.4,
            "median": 144178
          },
          "bytes_per_op": {
            "mean": 411908.8,
            "median": 411902
          },
          "allocs_per_op": {
            "mean": 49,
            "median": 49
          },
          "mb_per_s": {
            "mean": 991.702,
            "median": 994.32
          }
        }
      },
      "deltas": {
        "ns_per_op": {
          "median": {
            "absolute": 144178,
            "percent": null
          },
          "mean": {
            "absolute": 144605.4,
            "percent": null
          }
        },
        "bytes_per_op": {
          "median": {
            "absolute": 411902,
            "percent": null
          },
          "mean": {
            "absolute": 411908.8,
            "percent": null
          }
        },
        "allocs_per_op": {
          "median": {
            "absolute": 49,
            "percent": null
          },
          "mean": {
            "absolute": 49,
            "percent": null
          }
        },
        "mb_per_s": {
          "median": {
            "absolute": null,
            "percent": null
          },
          "mean": {
            "absolute": null,
            "percent": null
          }
        }
      }
    },
    "Relay_native": {
      "baseline": [
        {
          "iterations": 1767,
          "ns_per_op": 201742,
          "mb_per_s": 498.39,
          "bytes_per_op": 81643,
          "allocs_per_op": 402
        },
        {
          "iterations": 2077,
          "ns_per_op": 185933,
          "mb_per_s": 540.77,
          "bytes_per_op": 81632,
          "allocs_per_op": 402
        },
        {
          "iterations": 1921,
          "ns_per_op": 214674,
          "mb_per_s": 468.37,
          "bytes_per_op": 81628,
          "allocs_per_op": 402
        },
        {
          "iterations": 1558,
          "ns_per_op": 229730,
          "mb_per_s": 437.67,
          "bytes_per_op": 81627,
          "allocs_per_op": 402
        },
        {
          "iterations": 1714,
          "ns_per_op": 210155,
          "mb_per_s": 478.44,
          "bytes_per_op": 81625,
          "allocs_per_op": 402
        }
      ],
      "patched": [
        {
          "iterations": 364,
          "ns_per_op": 1044336,
          "mb_per_s": 96.28,
          "bytes_per_op": 776734,
          "allocs_per_op": 6786
        },
        {
          "iterations": 380,
          "ns_per_op": 925096,
          "mb_per_s": 108.69,
          "bytes_per_op": 776750,
          "allocs_per_op": 6786
        },
        {
          "iterations": 393,
          "ns_per_op": 932725,
          "mb_per_s": 107.8,
          "bytes_per_op": 776686,
          "allocs_per_op": 6786
        },
        {
          "iterations": 396,
          "ns_per_op": 922986,
          "mb_per_s": 108.94,
          "bytes_per_op": 776706,
          "allocs_per_op": 6786
        },
        {
          "iterations": 364,
          "ns_per_op": 952945,
          "mb_per_s": 105.51,
          "bytes_per_op": 776692,
          "allocs_per_op": 6786
        }
      ],
      "statistics": {
        "baseline": {
          "absent": false,
          "ns_per_op": {
            "mean": 208446.8,
            "median": 210155
          },
          "bytes_per_op": {
            "mean": 81631,
            "median": 81628
          },
          "allocs_per_op": {
            "mean": 402,
            "median": 402
          },
          "mb_per_s": {
            "mean": 484.72799999999995,
            "median": 478.44
          }
        },
        "patched": {
          "absent": false,
          "ns_per_op": {
            "mean": 955617.6,
            "median": 932725
          },
          "bytes_per_op": {
            "mean": 776713.6,
            "median": 776706
          },
          "allocs_per_op": {
            "mean": 6786,
            "median": 6786
          },
          "mb_per_s": {
            "mean": 105.444,
            "median": 107.8
          }
        }
      },
      "deltas": {
        "ns_per_op": {
          "median": {
            "absolute": 722570,
            "percent": 343.8271751802241
          },
          "mean": {
            "absolute": 747170.8,
            "percent": 358.44675955687495
          }
        },
        "bytes_per_op": {
          "median": {
            "absolute": 695078,
            "percent": 851.5190865879355
          },
          "mean": {
            "absolute": 695082.6,
            "percent": 851.4934277419118
          }
        },
        "allocs_per_op": {
          "median": {
            "absolute": 6384,
            "percent": 1588.0597014925372
          },
          "mean": {
            "absolute": 6384,
            "percent": 1588.0597014925372
          }
        },
        "mb_per_s": {
          "median": {
            "absolute": -370.64,
            "percent": -77.46843909372126
          },
          "mean": {
            "absolute": -379.28399999999993,
            "percent": -78.24676932217656
          }
        }
      }
    },
    "Relay_single": {
      "baseline": [
        {
          "iterations": 1868,
          "ns_per_op": 185754,
          "mb_per_s": 540.8,
          "bytes_per_op": 81626,
          "allocs_per_op": 402
        },
        {
          "iterations": 1942,
          "ns_per_op": 200159,
          "mb_per_s": 501.88,
          "bytes_per_op": 81634,
          "allocs_per_op": 402
        },
        {
          "iterations": 1881,
          "ns_per_op": 208601,
          "mb_per_s": 481.57,
          "bytes_per_op": 81638,
          "allocs_per_op": 402
        },
        {
          "iterations": 1599,
          "ns_per_op": 229538,
          "mb_per_s": 437.64,
          "bytes_per_op": 81637,
          "allocs_per_op": 402
        },
        {
          "iterations": 1554,
          "ns_per_op": 213229,
          "mb_per_s": 471.11,
          "bytes_per_op": 81627,
          "allocs_per_op": 402
        }
      ],
      "patched": [
        {
          "iterations": 384,
          "ns_per_op": 949496,
          "mb_per_s": 105.8,
          "bytes_per_op": 784666,
          "allocs_per_op": 6921
        },
        {
          "iterations": 369,
          "ns_per_op": 980350,
          "mb_per_s": 102.47,
          "bytes_per_op": 784582,
          "allocs_per_op": 6921
        },
        {
          "iterations": 357,
          "ns_per_op": 992834,
          "mb_per_s": 101.18,
          "bytes_per_op": 784538,
          "allocs_per_op": 6920
        },
        {
          "iterations": 360,
          "ns_per_op": 1028737,
          "mb_per_s": 97.65,
          "bytes_per_op": 784674,
          "allocs_per_op": 6921
        },
        {
          "iterations": 349,
          "ns_per_op": 1008309,
          "mb_per_s": 99.63,
          "bytes_per_op": 784600,
          "allocs_per_op": 6921
        }
      ],
      "statistics": {
        "baseline": {
          "absent": false,
          "ns_per_op": {
            "mean": 207456.2,
            "median": 208601
          },
          "bytes_per_op": {
            "mean": 81632.4,
            "median": 81634
          },
          "allocs_per_op": {
            "mean": 402,
            "median": 402
          },
          "mb_per_s": {
            "mean": 486.6,
            "median": 481.57
          }
        },
        "patched": {
          "absent": false,
          "ns_per_op": {
            "mean": 991945.2,
            "median": 992834
          },
          "bytes_per_op": {
            "mean": 784612,
            "median": 784600
          },
          "allocs_per_op": {
            "mean": 6920.8,
            "median": 6921
          },
          "mb_per_s": {
            "mean": 101.34600000000002,
            "median": 101.18
          }
        }
      },
      "deltas": {
        "ns_per_op": {
          "median": {
            "absolute": 784233,
            "percent": 375.94882095483723
          },
          "mean": {
            "absolute": 784489,
            "percent": 378.1468088203678
          }
        },
        "bytes_per_op": {
          "median": {
            "absolute": 702966,
            "percent": 861.1191415341647
          },
          "mean": {
            "absolute": 702979.6,
            "percent": 861.1526795733067
          }
        },
        "allocs_per_op": {
          "median": {
            "absolute": 6519,
            "percent": 1621.641791044776
          },
          "mean": {
            "absolute": 6518.8,
            "percent": 1621.592039800995
          }
        },
        "mb_per_s": {
          "median": {
            "absolute": -380.39,
            "percent": -78.98955499719668
          },
          "mean": {
            "absolute": -385.254,
            "percent": -79.17262638717632
          }
        }
      }
    },
    "Relay_triple": {
      "baseline": [
        {
          "iterations": 1480,
          "ns_per_op": 237515,
          "mb_per_s": 423.81,
          "bytes_per_op": 81628,
          "allocs_per_op": 402
        },
        {
          "iterations": 1576,
          "ns_per_op": 231595,
          "mb_per_s": 434.64,
          "bytes_per_op": 81630,
          "allocs_per_op": 402
        },
        {
          "iterations": 1657,
          "ns_per_op": 232375,
          "mb_per_s": 433.18,
          "bytes_per_op": 81625,
          "allocs_per_op": 402
        },
        {
          "iterations": 1700,
          "ns_per_op": 212172,
          "mb_per_s": 474.43,
          "bytes_per_op": 81635,
          "allocs_per_op": 402
        },
        {
          "iterations": 1783,
          "ns_per_op": 197802,
          "mb_per_s": 508.9,
          "bytes_per_op": 81631,
          "allocs_per_op": 402
        }
      ],
      "patched": [
        {
          "iterations": 358,
          "ns_per_op": 1058937,
          "mb_per_s": 95.06,
          "bytes_per_op": 789263,
          "allocs_per_op": 6987
        },
        {
          "iterations": 366,
          "ns_per_op": 949238,
          "mb_per_s": 106.04,
          "bytes_per_op": 789427,
          "allocs_per_op": 6987
        },
        {
          "iterations": 374,
          "ns_per_op": 939692,
          "mb_per_s": 107.12,
          "bytes_per_op": 789362,
          "allocs_per_op": 6987
        },
        {
          "iterations": 391,
          "ns_per_op": 921768,
          "mb_per_s": 109.2,
          "bytes_per_op": 789359,
          "allocs_per_op": 6987
        },
        {
          "iterations": 368,
          "ns_per_op": 978307,
          "mb_per_s": 102.89,
          "bytes_per_op": 789246,
          "allocs_per_op": 6987
        }
      ],
      "statistics": {
        "baseline": {
          "absent": false,
          "ns_per_op": {
            "mean": 222291.8,
            "median": 231595
          },
          "bytes_per_op": {
            "mean": 81629.8,
            "median": 81630
          },
          "allocs_per_op": {
            "mean": 402,
            "median": 402
          },
          "mb_per_s": {
            "mean": 454.992,
            "median": 434.64
          }
        },
        "patched": {
          "absent": false,
          "ns_per_op": {
            "mean": 969588.4,
            "median": 949238
          },
          "bytes_per_op": {
            "mean": 789331.4,
            "median": 789359
          },
          "allocs_per_op": {
            "mean": 6987,
            "median": 6987
          },
          "mb_per_s": {
            "mean": 104.06200000000001,
            "median": 106.04
          }
        }
      },
      "deltas": {
        "ns_per_op": {
          "median": {
            "absolute": 717643,
            "percent": 309.8698158423109
          },
          "mean": {
            "absolute": 747296.6000000001,
            "percent": 336.1782126016345
          }
        },
        "bytes_per_op": {
          "median": {
            "absolute": 707729,
            "percent": 866.9962023765772
          },
          "mean": {
            "absolute": 707701.6,
            "percent": 866.9647604183766
          }
        },
        "allocs_per_op": {
          "median": {
            "absolute": 6585,
            "percent": 1638.0597014925372
          },
          "mean": {
            "absolute": 6585,
            "percent": 1638.0597014925372
          }
        },
        "mb_per_s": {
          "median": {
            "absolute": -328.59999999999997,
            "percent": -75.6027977176514
          },
          "mean": {
            "absolute": -350.93,
            "percent": -77.12882863874529
          }
        }
      }
    },
    "Relay_mixed": {
      "baseline": [
        {
          "iterations": 1869,
          "ns_per_op": 199780,
          "mb_per_s": 503.13,
          "bytes_per_op": 81632,
          "allocs_per_op": 402
        },
        {
          "iterations": 1820,
          "ns_per_op": 199175,
          "mb_per_s": 504.66,
          "bytes_per_op": 81627,
          "allocs_per_op": 402
        },
        {
          "iterations": 1830,
          "ns_per_op": 196497,
          "mb_per_s": 511.53,
          "bytes_per_op": 81629,
          "allocs_per_op": 402
        },
        {
          "iterations": 1681,
          "ns_per_op": 201422,
          "mb_per_s": 499.03,
          "bytes_per_op": 81642,
          "allocs_per_op": 402
        },
        {
          "iterations": 1807,
          "ns_per_op": 211454,
          "mb_per_s": 475.35,
          "bytes_per_op": 81630,
          "allocs_per_op": 402
        }
      ],
      "patched": [
        {
          "iterations": 364,
          "ns_per_op": 987044,
          "mb_per_s": 101.83,
          "bytes_per_op": 791220,
          "allocs_per_op": 7028
        },
        {
          "iterations": 381,
          "ns_per_op": 954086,
          "mb_per_s": 105.35,
          "bytes_per_op": 791249,
          "allocs_per_op": 7029
        },
        {
          "iterations": 321,
          "ns_per_op": 1060997,
          "mb_per_s": 94.74,
          "bytes_per_op": 791179,
          "allocs_per_op": 7028
        },
        {
          "iterations": 367,
          "ns_per_op": 1063003,
          "mb_per_s": 94.56,
          "bytes_per_op": 791209,
          "allocs_per_op": 7029
        },
        {
          "iterations": 344,
          "ns_per_op": 1098001,
          "mb_per_s": 91.54,
          "bytes_per_op": 791375,
          "allocs_per_op": 7029
        }
      ],
      "statistics": {
        "baseline": {
          "absent": false,
          "ns_per_op": {
            "mean": 201665.6,
            "median": 199780
          },
          "bytes_per_op": {
            "mean": 81632,
            "median": 81630
          },
          "allocs_per_op": {
            "mean": 402,
            "median": 402
          },
          "mb_per_s": {
            "mean": 498.73999999999995,
            "median": 503.13
          }
        },
        "patched": {
          "absent": false,
          "ns_per_op": {
            "mean": 1032626.2,
            "median": 1060997
          },
          "bytes_per_op": {
            "mean": 791246.4,
            "median": 791220
          },
          "allocs_per_op": {
            "mean": 7028.6,
            "median": 7029
          },
          "mb_per_s": {
            "mean": 97.604,
            "median": 94.74
          }
        }
      },
      "deltas": {
        "ns_per_op": {
          "median": {
            "absolute": 861217,
            "percent": 431.0826909600561
          },
          "mean": {
            "absolute": 830960.6,
            "percent": 412.04875794384367
          }
        },
        "bytes_per_op": {
          "median": {
            "absolute": 709590,
            "percent": 869.2760014700477
          },
          "mean": {
            "absolute": 709614.4,
            "percent": 869.2845942767542
          }
        },
        "allocs_per_op": {
          "median": {
            "absolute": 6627,
            "percent": 1648.5074626865671
          },
          "mean": {
            "absolute": 6626.6,
            "percent": 1648.407960199005
          }
        },
        "mb_per_s": {
          "median": {
            "absolute": -408.39,
            "percent": -81.16987657265518
          },
          "mean": {
            "absolute": -401.13599999999997,
            "percent": -80.42988330593096
          }
        }
      }
    },
    "Relay_single-fallback": {
      "baseline": [
        {
          "iterations": 1512,
          "ns_per_op": 229873,
          "mb_per_s": 437.9,
          "bytes_per_op": 81636,
          "allocs_per_op": 402
        },
        {
          "iterations": 1567,
          "ns_per_op": 217730,
          "mb_per_s": 462.32,
          "bytes_per_op": 81630,
          "allocs_per_op": 402
        },
        {
          "iterations": 1797,
          "ns_per_op": 200960,
          "mb_per_s": 500.9,
          "bytes_per_op": 81633,
          "allocs_per_op": 402
        },
        {
          "iterations": 1866,
          "ns_per_op": 229651,
          "mb_per_s": 438.32,
          "bytes_per_op": 81629,
          "allocs_per_op": 402
        },
        {
          "iterations": 1434,
          "ns_per_op": 222118,
          "mb_per_s": 453.19,
          "bytes_per_op": 81622,
          "allocs_per_op": 402
        }
      ],
      "patched": [
        {
          "iterations": 378,
          "ns_per_op": 937250,
          "mb_per_s": 107.4,
          "bytes_per_op": 778876,
          "allocs_per_op": 6823
        },
        {
          "iterations": 388,
          "ns_per_op": 924372,
          "mb_per_s": 108.9,
          "bytes_per_op": 778989,
          "allocs_per_op": 6823
        },
        {
          "iterations": 392,
          "ns_per_op": 924041,
          "mb_per_s": 108.94,
          "bytes_per_op": 778996,
          "allocs_per_op": 6823
        },
        {
          "iterations": 367,
          "ns_per_op": 968965,
          "mb_per_s": 103.89,
          "bytes_per_op": 779010,
          "allocs_per_op": 6823
        },
        {
          "iterations": 345,
          "ns_per_op": 1018085,
          "mb_per_s": 98.87,
          "bytes_per_op": 778947,
          "allocs_per_op": 6823
        }
      ],
      "statistics": {
        "baseline": {
          "absent": false,
          "ns_per_op": {
            "mean": 220066.4,
            "median": 222118
          },
          "bytes_per_op": {
            "mean": 81630,
            "median": 81630
          },
          "allocs_per_op": {
            "mean": 402,
            "median": 402
          },
          "mb_per_s": {
            "mean": 458.526,
            "median": 453.19
          }
        },
        "patched": {
          "absent": false,
          "ns_per_op": {
            "mean": 954542.6,
            "median": 937250
          },
          "bytes_per_op": {
            "mean": 778963.6,
            "median": 778989
          },
          "allocs_per_op": {
            "mean": 6823,
            "median": 6823
          },
          "mb_per_s": {
            "mean": 105.6,
            "median": 107.4
          }
        }
      },
      "deltas": {
        "ns_per_op": {
          "median": {
            "absolute": 715132,
            "percent": 321.9603994273314
          },
          "mean": {
            "absolute": 734476.2,
            "percent": 333.7520857341239
          }
        },
        "bytes_per_op": {
          "median": {
            "absolute": 697359,
            "percent": 854.292539507534
          },
          "mean": {
            "absolute": 697333.6,
            "percent": 854.2614234962637
          }
        },
        "allocs_per_op": {
          "median": {
            "absolute": 6421,
            "percent": 1597.2636815920398
          },
          "mean": {
            "absolute": 6421,
            "percent": 1597.2636815920398
          }
        },
        "mb_per_s": {
          "median": {
            "absolute": -345.78999999999996,
            "percent": -76.30133056775304
          },
          "mean": {
            "absolute": -352.92600000000004,
            "percent": -76.96968110859582
          }
        }
      }
    },
    "ColdHistory140KiB_36Messages_19Calls": {
      "baseline": [
        {
          "iterations": 278,
          "ns_per_op": 1275025,
          "mb_per_s": 112.44,
          "bytes_per_op": 2141479,
          "allocs_per_op": 2875
        },
        {
          "iterations": 282,
          "ns_per_op": 1279386,
          "mb_per_s": 112.05,
          "bytes_per_op": 2139290,
          "allocs_per_op": 2873
        },
        {
          "iterations": 290,
          "ns_per_op": 1265452,
          "mb_per_s": 113.29,
          "bytes_per_op": 2141795,
          "allocs_per_op": 2875
        },
        {
          "iterations": 289,
          "ns_per_op": 1239566,
          "mb_per_s": 115.65,
          "bytes_per_op": 2138961,
          "allocs_per_op": 2874
        },
        {
          "iterations": 292,
          "ns_per_op": 1288139,
          "mb_per_s": 111.29,
          "bytes_per_op": 2140317,
          "allocs_per_op": 2873
        }
      ],
      "patched": [
        {
          "iterations": 277,
          "ns_per_op": 1268646,
          "mb_per_s": 113,
          "bytes_per_op": 2139235,
          "allocs_per_op": 3025
        },
        {
          "iterations": 271,
          "ns_per_op": 1287886,
          "mb_per_s": 111.31,
          "bytes_per_op": 2137652,
          "allocs_per_op": 3024
        },
        {
          "iterations": 282,
          "ns_per_op": 1270979,
          "mb_per_s": 112.79,
          "bytes_per_op": 2135916,
          "allocs_per_op": 3021
        },
        {
          "iterations": 282,
          "ns_per_op": 1261092,
          "mb_per_s": 113.68,
          "bytes_per_op": 2138502,
          "allocs_per_op": 3025
        },
        {
          "iterations": 279,
          "ns_per_op": 1263793,
          "mb_per_s": 113.44,
          "bytes_per_op": 2136262,
          "allocs_per_op": 3022
        }
      ],
      "statistics": {
        "baseline": {
          "absent": false,
          "ns_per_op": {
            "mean": 1269513.6,
            "median": 1275025
          },
          "bytes_per_op": {
            "mean": 2140368.4,
            "median": 2140317
          },
          "allocs_per_op": {
            "mean": 2874,
            "median": 2874
          },
          "mb_per_s": {
            "mean": 112.944,
            "median": 112.44
          }
        },
        "patched": {
          "absent": false,
          "ns_per_op": {
            "mean": 1270479.2,
            "median": 1268646
          },
          "bytes_per_op": {
            "mean": 2137513.4,
            "median": 2137652
          },
          "allocs_per_op": {
            "mean": 3023.4,
            "median": 3024
          },
          "mb_per_s": {
            "mean": 112.84400000000001,
            "median": 113
          }
        }
      },
      "deltas": {
        "ns_per_op": {
          "median": {
            "absolute": -6379,
            "percent": -0.5003039156094978
          },
          "mean": {
            "absolute": 965.5999999998603,
            "percent": 0.07606062668409856
          }
        },
        "bytes_per_op": {
          "median": {
            "absolute": -2665,
            "percent": -0.12451426587743779
          },
          "mean": {
            "absolute": -2855,
            "percent": -0.13338825222798095
          }
        },
        "allocs_per_op": {
          "median": {
            "absolute": 150,
            "percent": 5.219206680584551
          },
          "mean": {
            "absolute": 149.4000000000001,
            "percent": 5.198329853862216
          }
        },
        "mb_per_s": {
          "median": {
            "absolute": 0.5600000000000023,
            "percent": 0.49804340092493976
          },
          "mean": {
            "absolute": -0.09999999999999432,
            "percent": -0.08853945318033213
          }
        }
      }
    },
    "DirectNormalizer200Chunks": {
      "baseline": [
        {
          "iterations": 456,
          "ns_per_op": 797662,
          "mb_per_s": 126.05,
          "bytes_per_op": 882030,
          "allocs_per_op": 7425
        },
        {
          "iterations": 470,
          "ns_per_op": 776644,
          "mb_per_s": 129.46,
          "bytes_per_op": 882104,
          "allocs_per_op": 7425
        },
        {
          "iterations": 418,
          "ns_per_op": 850589,
          "mb_per_s": 118.21,
          "bytes_per_op": 882068,
          "allocs_per_op": 7425
        },
        {
          "iterations": 418,
          "ns_per_op": 838860,
          "mb_per_s": 119.86,
          "bytes_per_op": 882047,
          "allocs_per_op": 7425
        },
        {
          "iterations": 480,
          "ns_per_op": 754575,
          "mb_per_s": 133.25,
          "bytes_per_op": 882097,
          "allocs_per_op": 7425
        }
      ],
      "patched": [
        {
          "iterations": 523,
          "ns_per_op": 736377,
          "mb_per_s": 136.54,
          "bytes_per_op": 881797,
          "allocs_per_op": 7424
        },
        {
          "iterations": 494,
          "ns_per_op": 761362,
          "mb_per_s": 132.06,
          "bytes_per_op": 881938,
          "allocs_per_op": 7424
        },
        {
          "iterations": 447,
          "ns_per_op": 792108,
          "mb_per_s": 126.93,
          "bytes_per_op": 882014,
          "allocs_per_op": 7425
        },
        {
          "iterations": 459,
          "ns_per_op": 711716,
          "mb_per_s": 141.27,
          "bytes_per_op": 881953,
          "allocs_per_op": 7425
        },
        {
          "iterations": 522,
          "ns_per_op": 711462,
          "mb_per_s": 141.32,
          "bytes_per_op": 882024,
          "allocs_per_op": 7425
        }
      ],
      "statistics": {
        "baseline": {
          "absent": false,
          "ns_per_op": {
            "mean": 803666,
            "median": 797662
          },
          "bytes_per_op": {
            "mean": 882069.2,
            "median": 882068
          },
          "allocs_per_op": {
            "mean": 7425,
            "median": 7425
          },
          "mb_per_s": {
            "mean": 125.36600000000001,
            "median": 126.05
          }
        },
        "patched": {
          "absent": false,
          "ns_per_op": {
            "mean": 742605,
            "median": 736377
          },
          "bytes_per_op": {
            "mean": 881945.2,
            "median": 881953
          },
          "allocs_per_op": {
            "mean": 7424.6,
            "median": 7425
          },
          "mb_per_s": {
            "mean": 135.62399999999997,
            "median": 136.54
          }
        }
      },
      "deltas": {
        "ns_per_op": {
          "median": {
            "absolute": -61285,
            "percent": -7.683078797786531
          },
          "mean": {
            "absolute": -61061,
            "percent": -7.597808044635458
          }
        },
        "bytes_per_op": {
          "median": {
            "absolute": -115,
            "percent": -0.01303754359074357
          },
          "mean": {
            "absolute": -124,
            "percent": -0.014057853964292145
          }
        },
        "allocs_per_op": {
          "median": {
            "absolute": 0,
            "percent": 0
          },
          "mean": {
            "absolute": -0.3999999999996362,
            "percent": -0.005387205387200488
          }
        },
        "mb_per_s": {
          "median": {
            "absolute": 10.489999999999995,
            "percent": 8.322094406981353
          },
          "mean": {
            "absolute": 10.257999999999953,
            "percent": 8.18244181037917
          }
        }
      }
    },
    "NativeFastPass100KiB": {
      "baseline": [
        {
          "iterations": 1867,
          "ns_per_op": 210744,
          "mb_per_s": 485.9,
          "bytes_per_op": 81641,
          "allocs_per_op": 402
        },
        {
          "iterations": 1760,
          "ns_per_op": 201007,
          "mb_per_s": 509.43,
          "bytes_per_op": 81627,
          "allocs_per_op": 402
        },
        {
          "iterations": 1898,
          "ns_per_op": 183882,
          "mb_per_s": 556.88,
          "bytes_per_op": 81642,
          "allocs_per_op": 402
        },
        {
          "iterations": 1987,
          "ns_per_op": 187804,
          "mb_per_s": 545.25,
          "bytes_per_op": 81624,
          "allocs_per_op": 402
        },
        {
          "iterations": 1993,
          "ns_per_op": 188098,
          "mb_per_s": 544.4,
          "bytes_per_op": 81647,
          "allocs_per_op": 402
        }
      ],
      "patched": [
        {
          "iterations": 1518,
          "ns_per_op": 247356,
          "mb_per_s": 413.98,
          "bytes_per_op": 205529,
          "allocs_per_op": 876
        },
        {
          "iterations": 1318,
          "ns_per_op": 245678,
          "mb_per_s": 416.81,
          "bytes_per_op": 205521,
          "allocs_per_op": 876
        },
        {
          "iterations": 1659,
          "ns_per_op": 208964,
          "mb_per_s": 490.04,
          "bytes_per_op": 205531,
          "allocs_per_op": 876
        },
        {
          "iterations": 1732,
          "ns_per_op": 214989,
          "mb_per_s": 476.3,
          "bytes_per_op": 205533,
          "allocs_per_op": 876
        },
        {
          "iterations": 1602,
          "ns_per_op": 261631,
          "mb_per_s": 391.39,
          "bytes_per_op": 205493,
          "allocs_per_op": 876
        }
      ],
      "statistics": {
        "baseline": {
          "absent": false,
          "ns_per_op": {
            "mean": 194307,
            "median": 188098
          },
          "bytes_per_op": {
            "mean": 81636.2,
            "median": 81641
          },
          "allocs_per_op": {
            "mean": 402,
            "median": 402
          },
          "mb_per_s": {
            "mean": 528.3720000000001,
            "median": 544.4
          }
        },
        "patched": {
          "absent": false,
          "ns_per_op": {
            "mean": 235723.6,
            "median": 245678
          },
          "bytes_per_op": {
            "mean": 205521.4,
            "median": 205529
          },
          "allocs_per_op": {
            "mean": 876,
            "median": 876
          },
          "mb_per_s": {
            "mean": 437.704,
            "median": 416.81
          }
        }
      },
      "deltas": {
        "ns_per_op": {
          "mean": {
            "absolute": 41416.600000000006,
            "percent": 21.3150323971859
          },
          "median": {
            "absolute": 57580,
            "percent": 30.61170241044562
          }
        },
        "bytes_per_op": {
          "mean": {
            "absolute": 123885.2,
            "percent": 151.75277634186796
          },
          "median": {
            "absolute": 123888,
            "percent": 151.74728384022734
          }
        },
        "allocs_per_op": {
          "mean": {
            "absolute": 474,
            "percent": 117.91044776119404
          },
          "median": {
            "absolute": 474,
            "percent": 117.91044776119404
          }
        },
        "mb_per_s": {
          "mean": {
            "absolute": -90.66800000000006,
            "percent": -17.159879781668987
          },
          "median": {
            "absolute": -127.58999999999997,
            "percent": -23.436811168258632
          }
        }
      }
    }
  }
}
```

</details>

<details>
<summary>All six load summaries and deltas</summary>

```json
{
  "runs": [
    {
      "alloc_kib_per_turn": 1251.365478515625,
      "bridge_activations": 0,
      "concurrency": 128,
      "corrective_hints": 0,
      "errors": [],
      "first_thinking_ms": {
        "50": 47.175959,
        "95": 344.379833,
        "99": 444.597042,
        "100": 462.2585,
        "min": 2.2385
      },
      "gc_delta": 15,
      "goroutine_leaks": 0,
      "goroutines_after": 2,
      "goroutines_before": 2,
      "heap_peak_bytes": 145429232,
      "hinted_requests": 0,
      "keepalive_comments": 0,
      "label": "baseline-final",
      "latency_ms": {
        "50": 122.39275,
        "95": 505.095,
        "99": 606.433584,
        "100": 726.702,
        "min": 63.981375
      },
      "missing_first_thinking": 0,
      "mutex_profile": "mutex-baseline-final-c128.pprof",
      "physical_local_requests": 640,
      "response_bytes": 25366876,
      "success": 512,
      "thinking_relay_ms": {
        "50": 10.086,
        "95": 45.983,
        "99": 52.241583,
        "100": 64.170292,
        "min": 0.140959
      },
      "total_alloc_bytes": 656075904,
      "turns": 512,
      "turns_per_second": 300.02074356312517,
      "wall_seconds": 1.7065486669999999,
      "warm_session_hits": 384,
      "waves": [
        {
          "wall_seconds": 0.727451542,
          "wave": 1
        },
        {
          "wall_seconds": 0.331512041,
          "wave": 2
        },
        {
          "wall_seconds": 0.316037875,
          "wave": 3
        },
        {
          "wall_seconds": 0.31654275,
          "wave": 4
        }
      ]
    },
    {
      "alloc_kib_per_turn": 1283.122314453125,
      "bridge_activations": 0,
      "concurrency": 16,
      "corrective_hints": 0,
      "errors": [],
      "first_thinking_ms": {
        "50": 12.331666,
        "95": 32.417125,
        "99": 35.721625,
        "100": 35.721625,
        "min": 1.436917
      },
      "gc_delta": 6,
      "goroutine_leaks": 0,
      "goroutines_after": 2,
      "goroutines_before": 2,
      "heap_peak_bytes": 42256336,
      "hinted_requests": 0,
      "keepalive_comments": 0,
      "label": "baseline-final",
      "latency_ms": {
        "50": 85.347667,
        "95": 291.688,
        "99": 291.759125,
        "100": 291.759125,
        "min": 64.022708
      },
      "missing_first_thinking": 0,
      "mutex_profile": "mutex-baseline-final-c16.pprof",
      "physical_local_requests": 80,
      "response_bytes": 3170800,
      "success": 64,
      "thinking_relay_ms": {
        "50": 3.693917,
        "95": 17.458959,
        "99": 20.403917,
        "100": 20.403917,
        "min": 0.143209
      },
      "total_alloc_bytes": 84090704,
      "turns": 64,
      "turns_per_second": 57.72041779593245,
      "wall_seconds": 1.108793083,
      "warm_session_hits": 48,
      "waves": [
        {
          "wall_seconds": 0.291842209,
          "wave": 1
        },
        {
          "wall_seconds": 0.270159375,
          "wave": 2
        },
        {
          "wall_seconds": 0.269293541,
          "wave": 3
        },
        {
          "wall_seconds": 0.276080375,
          "wave": 4
        }
      ]
    },
    {
      "alloc_kib_per_turn": 1269.0698852539062,
      "bridge_activations": 0,
      "concurrency": 64,
      "corrective_hints": 0,
      "errors": [],
      "first_thinking_ms": {
        "50": 19.710416,
        "95": 241.296083,
        "99": 246.4,
        "100": 246.6775,
        "min": 2.336625
      },
      "gc_delta": 12,
      "goroutine_leaks": 0,
      "goroutines_after": 2,
      "goroutines_before": 2,
      "heap_peak_bytes": 82795272,
      "hinted_requests": 0,
      "keepalive_comments": 0,
      "label": "baseline-final",
      "latency_ms": {
        "50": 87.392417,
        "95": 353.201125,
        "99": 506.481292,
        "100": 510.369042,
        "min": 63.448542
      },
      "missing_first_thinking": 0,
      "mutex_profile": "mutex-baseline-final-c64.pprof",
      "physical_local_requests": 320,
      "response_bytes": 12683344,
      "success": 256,
      "thinking_relay_ms": {
        "50": 8.162916,
        "95": 25.00975,
        "99": 43.357584,
        "100": 60.88775,
        "min": 0.262375
      },
      "total_alloc_bytes": 332679056,
      "turns": 256,
      "turns_per_second": 187.25784136889246,
      "wall_seconds": 1.367098959,
      "warm_session_hits": 192,
      "waves": [
        {
          "wall_seconds": 0.510924292,
          "wave": 1
        },
        {
          "wall_seconds": 0.295148917,
          "wave": 2
        },
        {
          "wall_seconds": 0.2821835,
          "wave": 3
        },
        {
          "wall_seconds": 0.275611209,
          "wave": 4
        }
      ]
    },
    {
      "alloc_kib_per_turn": 1660.5714569091797,
      "bridge_activations": 128,
      "concurrency": 128,
      "corrective_hints": 128,
      "errors": [],
      "first_thinking_ms": {
        "50": 69.635,
        "95": 420.170042,
        "99": 520.568375,
        "100": 530.578792,
        "min": 3.962084
      },
      "gc_delta": 19,
      "goroutine_leaks": 0,
      "goroutines_after": 2,
      "goroutines_before": 2,
      "heap_peak_bytes": 161289600,
      "hinted_requests": 128,
      "keepalive_comments": 3707,
      "label": "patched-final",
      "latency_ms": {
        "50": 144.895417,
        "95": 564.878083,
        "99": 706.97175,
        "100": 782.250333,
        "min": 70.653792
      },
      "missing_first_thinking": 0,
      "mutex_profile": "mutex-patched-final-c128.pprof",
      "physical_local_requests": 640,
      "response_bytes": 25366876,
      "success": 512,
      "thinking_relay_ms": {
        "50": 27.350333,
        "95": 65.934375,
        "99": 73.872333,
        "100": 83.40725,
        "min": 0.268208
      },
      "total_alloc_bytes": 870617688,
      "turns": 512,
      "turns_per_second": 290.1541268516338,
      "wall_seconds": 1.764579417,
      "warm_session_hits": 384,
      "waves": [
        {
          "wall_seconds": 0.782441292,
          "wave": 1
        },
        {
          "wall_seconds": 0.328916708,
          "wave": 2
        },
        {
          "wall_seconds": 0.312763917,
          "wave": 3
        },
        {
          "wall_seconds": 0.3329045,
          "wave": 4
        }
      ]
    },
    {
      "alloc_kib_per_turn": 1691.0372314453125,
      "bridge_activations": 16,
      "concurrency": 16,
      "corrective_hints": 16,
      "errors": [],
      "first_thinking_ms": {
        "50": 17.301292,
        "95": 32.585625,
        "99": 34.8055,
        "100": 34.8055,
        "min": 1.033875
      },
      "gc_delta": 8,
      "goroutine_leaks": 0,
      "goroutines_after": 2,
      "goroutines_before": 2,
      "heap_peak_bytes": 31495432,
      "hinted_requests": 16,
      "keepalive_comments": 449,
      "label": "patched-final",
      "latency_ms": {
        "50": 86.246791,
        "95": 287.346,
        "99": 297.33175,
        "100": 297.33175,
        "min": 64.868542
      },
      "missing_first_thinking": 0,
      "mutex_profile": "mutex-patched-final-c16.pprof",
      "physical_local_requests": 80,
      "response_bytes": 3170800,
      "success": 64,
      "thinking_relay_ms": {
        "50": 5.448917,
        "95": 21.661791,
        "99": 23.68325,
        "100": 23.68325,
        "min": 0.201959
      },
      "total_alloc_bytes": 110823816,
      "turns": 64,
      "turns_per_second": 57.879315464917276,
      "wall_seconds": 1.105749083,
      "warm_session_hits": 48,
      "waves": [
        {
          "wall_seconds": 0.297366417,
          "wave": 1
        },
        {
          "wall_seconds": 0.266143459,
          "wave": 2
        },
        {
          "wall_seconds": 0.273425042,
          "wave": 3
        },
        {
          "wall_seconds": 0.266997458,
          "wave": 4
        }
      ]
    },
    {
      "alloc_kib_per_turn": 1674.3053588867188,
      "bridge_activations": 64,
      "concurrency": 64,
      "corrective_hints": 64,
      "errors": [],
      "first_thinking_ms": {
        "50": 38.472709,
        "95": 223.37425,
        "99": 232.490083,
        "100": 237.022209,
        "min": 3.72825
      },
      "gc_delta": 14,
      "goroutine_leaks": 0,
      "goroutines_after": 2,
      "goroutines_before": 2,
      "heap_peak_bytes": 92844544,
      "hinted_requests": 64,
      "keepalive_comments": 1787,
      "label": "patched-final",
      "latency_ms": {
        "50": 107.464375,
        "95": 413.203708,
        "99": 480.677209,
        "100": 495.665833,
        "min": 69.437208
      },
      "missing_first_thinking": 0,
      "mutex_profile": "mutex-patched-final-c64.pprof",
      "physical_local_requests": 320,
      "response_bytes": 12683344,
      "success": 256,
      "thinking_relay_ms": {
        "50": 18.645417,
        "95": 38.475625,
        "99": 48.83275,
        "100": 106.4925,
        "min": 0.861834
      },
      "total_alloc_bytes": 438909104,
      "turns": 256,
      "turns_per_second": 185.91165474535413,
      "wall_seconds": 1.376998125,
      "warm_session_hits": 192,
      "waves": [
        {
          "wall_seconds": 0.49601225,
          "wave": 1
        },
        {
          "wall_seconds": 0.286009083,
          "wave": 2
        },
        {
          "wall_seconds": 0.294746917,
          "wave": 3
        },
        {
          "wall_seconds": 0.295881917,
          "wave": 4
        }
      ]
    }
  ],
  "relative_deltas": {
    "16": {
      "turns_per_second": {
        "absolute": 0.15889766898482804,
        "percent": 0.2752884941800015
      },
      "heap_peak_bytes": {
        "absolute": -10760904,
        "percent": -25.465776303937
      },
      "alloc_kib_per_turn": {
        "absolute": 407.9149169921875,
        "percent": 31.790805318980325
      },
      "gc_delta": {
        "absolute": 2,
        "percent": 33.333333333333336
      },
      "latency_ms.50": {
        "absolute": 0.8991240000000005,
        "percent": 1.0534839809973955
      },
      "latency_ms.95": {
        "absolute": -4.3419999999999845,
        "percent": -1.4885768355228823
      },
      "latency_ms.99": {
        "absolute": 5.572625000000016,
        "percent": 1.9100088129205957
      },
      "latency_ms.100": {
        "absolute": 5.572625000000016,
        "percent": 1.9100088129205957
      },
      "first_thinking_ms.50": {
        "absolute": 4.969626,
        "percent": 40.29971295038318
      },
      "first_thinking_ms.95": {
        "absolute": 0.16850000000000165,
        "percent": 0.5197869952995574
      },
      "first_thinking_ms.99": {
        "absolute": -0.916125000000001,
        "percent": -2.5646229699796717
      },
      "thinking_relay_ms.50": {
        "absolute": 1.755,
        "percent": 47.510542332163936
      },
      "thinking_relay_ms.95": {
        "absolute": 4.202832000000001,
        "percent": 24.07263800779875
      },
      "thinking_relay_ms.99": {
        "absolute": 3.279333000000001,
        "percent": 16.07207576858895
      }
    },
    "64": {
      "turns_per_second": {
        "absolute": -1.3461866235383297,
        "percent": -0.7188946608042872
      },
      "heap_peak_bytes": {
        "absolute": 10049272,
        "percent": 12.137495000922275
      },
      "alloc_kib_per_turn": {
        "absolute": 405.2354736328125,
        "percent": 31.931690944800565
      },
      "gc_delta": {
        "absolute": 2,
        "percent": 16.666666666666668
      },
      "latency_ms.50": {
        "absolute": 20.07195800000001,
        "percent": 22.967619719225766
      },
      "latency_ms.95": {
        "absolute": 60.002583000000016,
        "percent": 16.988219672290118
      },
      "latency_ms.99": {
        "absolute": -25.80408299999999,
        "percent": -5.094775149167798
      },
      "latency_ms.100": {
        "absolute": -14.703208999999958,
        "percent": -2.8808975055348203
      },
      "first_thinking_ms.50": {
        "absolute": 18.762293000000003,
        "percent": 95.18973622880412
      },
      "first_thinking_ms.95": {
        "absolute": -17.92183300000002,
        "percent": -7.427320318332734
      },
      "first_thinking_ms.99": {
        "absolute": -13.909917000000007,
        "percent": -5.645258522727276
      },
      "thinking_relay_ms.50": {
        "absolute": 10.482501,
        "percent": 128.41613217629583
      },
      "thinking_relay_ms.95": {
        "absolute": 13.465875,
        "percent": 53.84250142444447
      },
      "thinking_relay_ms.99": {
        "absolute": 5.475165999999994,
        "percent": 12.627931482529087
      }
    },
    "128": {
      "turns_per_second": {
        "absolute": -9.86661671149136,
        "percent": -3.2886448431241218
      },
      "heap_peak_bytes": {
        "absolute": 15860368,
        "percent": 10.905900953943014
      },
      "alloc_kib_per_turn": {
        "absolute": 409.2059783935547,
        "percent": 32.70075652709843
      },
      "gc_delta": {
        "absolute": 4,
        "percent": 26.666666666666668
      },
      "latency_ms.50": {
        "absolute": 22.502667000000002,
        "percent": 18.385620880321753
      },
      "latency_ms.95": {
        "absolute": 59.78308299999992,
        "percent": 11.836007681723222
      },
      "latency_ms.99": {
        "absolute": 100.53816600000005,
        "percent": 16.57859469735437
      },
      "latency_ms.100": {
        "absolute": 55.54833299999996,
        "percent": 7.643894333578269
      },
      "first_thinking_ms.50": {
        "absolute": 22.459041000000006,
        "percent": 47.60696226652225
      },
      "first_thinking_ms.95": {
        "absolute": 75.790209,
        "percent": 22.007737311377348
      },
      "first_thinking_ms.99": {
        "absolute": 75.97133299999996,
        "percent": 17.08768296303689
      },
      "thinking_relay_ms.50": {
        "absolute": 17.264333,
        "percent": 171.17125718818164
      },
      "thinking_relay_ms.95": {
        "absolute": 19.951375000000006,
        "percent": 43.38858926124874
      },
      "thinking_relay_ms.99": {
        "absolute": 21.63075,
        "percent": 41.4052346001843
      }
    }
  }
}
```

</details>

<details>
<summary>Mutex totals and contended stacks</summary>

```json
[
  {
    "label": "baseline",
    "concurrency": 16,
    "delay_ns": 273965437,
    "contentions": 676,
    "profile_samples": 118,
    "top_cumulative": "File: perf-baseline.test\nType: delay\nTime: 2026-12-24 20:36:56 CST\nShowing nodes accounting for 273.97ms, 100% of 273.97ms total\nShowing top 200 nodes out of 309\n      flat  flat%   sum%        cum   cum%\n  241.60ms 88.19% 88.19%   242.73ms 88.60%  sync.(*Mutex).Unlock (partial-inline)\n         0     0% 88.19%   124.25ms 45.35%  github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func1\n         0     0% 88.19%   124.25ms 45.35%  github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func2\n         0     0% 88.19%   124.25ms 45.35%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn\n         0     0% 88.19%   112.46ms 41.05%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).read\n         0     0% 88.19%   112.46ms 41.05%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker.func3\n         0     0% 88.19%   111.16ms 40.57%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).applyUpdate\n         0     0% 88.19%   108.99ms 39.78%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).acquireTurn\n         0     0% 88.19%   101.30ms 36.98%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).startWorker\n         0     0% 88.19%   100.65ms 36.74%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker\n         0     0% 88.19%   100.62ms 36.73%  github.com/Wei-Shaw/sub2api/internal/service.acpCommand.start\n         0     0% 88.19%   100.62ms 36.73%  github.com/Wei-Shaw/sub2api/internal/service.startACPChild",
    "selected_cumulative": [
      "         0     0% 88.19%   124.25ms 45.35%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn",
      "         0     0% 88.19%   111.16ms 40.57%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).applyUpdate",
      "         0     0% 88.19%   108.99ms 39.78%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).acquireTurn",
      "         0     0% 99.83%     9.93ms  3.63%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat",
      "         0     0% 99.83%     9.84ms  3.59%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat-fm",
      "         0     0% 99.83%     1.36ms   0.5%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat.func1",
      "         0     0% 99.94%     0.17ms 0.062%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn.func1"
    ],
    "profile": "mutex-baseline-final-c16.pprof"
  },
  {
    "label": "baseline",
    "concurrency": 64,
    "delay_ns": 13148215793,
    "contentions": 7369,
    "profile_samples": 404,
    "top_cumulative": "File: perf-baseline.test\nType: delay\nTime: 2026-12-24 20:38:06 CST\nShowing nodes accounting for 13148.22ms, 100% of 13148.22ms total\nShowing top 200 nodes out of 502\n      flat  flat%   sum%        cum   cum%\n12727.69ms 96.80% 96.80% 12734.50ms 96.85%  sync.(*Mutex).Unlock (partial-inline)\n         0     0% 96.80%  6727.85ms 51.17%  github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func1\n         0     0% 96.80%  6727.85ms 51.17%  github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func2\n         0     0% 96.80%  6727.85ms 51.17%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn\n         0     0% 96.80%  5994.27ms 45.59%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).acquireTurn\n         0     0% 96.80%  5746.82ms 43.71%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).startWorker\n         0     0% 96.80%  5499.97ms 41.83%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker\n         0     0% 96.80%  5311.98ms 40.40%  github.com/Wei-Shaw/sub2api/internal/service.acpCommand.start\n         0     0% 96.80%  5311.98ms 40.40%  github.com/Wei-Shaw/sub2api/internal/service.startACPChild\n         0     0% 96.80%  5306.92ms 40.36%  os.StartProcess\n         0     0% 96.80%  5306.92ms 40.36%  os.startProcess\n         0     0% 96.80%  5306.92ms 40.36%  os/exec.(*Cmd).Start",
    "selected_cumulative": [
      "         0     0% 96.80%  6727.85ms 51.17%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn",
      "         0     0% 96.80%  5994.27ms 45.59%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).acquireTurn",
      "         0     0% 98.57%  4457.17ms 33.90%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).applyUpdate",
      "         0     0% 98.57%   574.52ms  4.37%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat",
      "         0     0% 98.57%   562.51ms  4.28%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat-fm",
      "         0     0% 99.93%   121.26ms  0.92%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat.func1",
      "         0     0% 99.93%    10.01ms 0.076%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn.func1"
    ],
    "profile": "mutex-baseline-final-c64.pprof"
  },
  {
    "label": "baseline",
    "concurrency": 128,
    "delay_ns": 43760741279,
    "contentions": 13203,
    "profile_samples": 484,
    "top_cumulative": "File: perf-baseline.test\nType: delay\nTime: 2026-12-24 20:38:56 CST\nShowing nodes accounting for 43755.93ms, 100% of 43760.74ms total\nShowing top 200 nodes out of 549\n      flat  flat%   sum%        cum   cum%\n42908.26ms 98.05% 98.05% 42920.97ms 98.08%  sync.(*Mutex).Unlock (partial-inline)\n         0     0% 98.05% 24266.92ms 55.45%  github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func1\n         0     0% 98.05% 24266.92ms 55.45%  github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func2\n         0     0% 98.05% 24266.92ms 55.45%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn\n         0     0% 98.05% 21992.14ms 50.26%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).acquireTurn\n         0     0% 98.05% 21713.61ms 49.62%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).startWorker\n         0     0% 98.05% 21381.77ms 48.86%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker\n         0     0% 98.05% 21211.58ms 48.47%  github.com/Wei-Shaw/sub2api/internal/service.acpCommand.start\n         0     0% 98.05% 21211.58ms 48.47%  github.com/Wei-Shaw/sub2api/internal/service.startACPChild\n         0     0% 98.05% 21198.72ms 48.44%  os/exec.(*Cmd).Start\n         0     0% 98.05% 21198.53ms 48.44%  os.StartProcess\n         0     0% 98.05% 21198.53ms 48.44%  os.startProcess",
    "selected_cumulative": [
      "         0     0% 98.05% 24266.92ms 55.45%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn",
      "         0     0% 98.05% 21992.14ms 50.26%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).acquireTurn",
      "         0     0% 99.18% 13275.15ms 30.34%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).applyUpdate",
      "         0     0% 99.18%  3006.33ms  6.87%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat",
      "         0     0% 99.18%  2988.51ms  6.83%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat-fm",
      "         0     0% 99.18%  1022.20ms  2.34%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat.func1",
      "         0     0%   100%    67.73ms  0.15%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn.func1"
    ],
    "profile": "mutex-baseline-final-c128.pprof"
  },
  {
    "label": "patched",
    "concurrency": 16,
    "delay_ns": 475106554,
    "contentions": 965,
    "profile_samples": 155,
    "top_cumulative": "File: perf-patched.test\nType: delay\nTime: 2026-12-24 20:39:42 CST\nShowing nodes accounting for 475.11ms, 100% of 475.11ms total\nShowing top 200 nodes out of 322\n      flat  flat%   sum%        cum   cum%\n  416.78ms 87.72% 87.72%   417.26ms 87.82%  sync.(*Mutex).Unlock (partial-inline)\n         0     0% 87.72%   200.14ms 42.13%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).read\n         0     0% 87.72%   200.14ms 42.13%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker.func3\n         0     0% 87.72%   197.69ms 41.61%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).applyUpdate\n         0     0% 87.72%   165.58ms 34.85%  github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func1\n         0     0% 87.72%   165.58ms 34.85%  github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func2\n         0     0% 87.72%   165.58ms 34.85%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn\n         0     0% 87.72%   149.79ms 31.53%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).acquireTurn\n         0     0% 87.72%   142.31ms 29.95%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).startWorker\n         0     0% 87.72%   141.45ms 29.77%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker\n         0     0% 87.72%   140.90ms 29.66%  github.com/Wei-Shaw/sub2api/internal/service.acpCommand.start\n         0     0% 87.72%   140.90ms 29.66%  github.com/Wei-Shaw/sub2api/internal/service.startACPChild",
    "selected_cumulative": [
      "         0     0% 87.72%   197.69ms 41.61%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).applyUpdate",
      "         0     0% 87.72%   165.58ms 34.85%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn",
      "         0     0% 87.72%   149.79ms 31.53%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).acquireTurn",
      "         0     0% 99.58%    13.28ms  2.80%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat",
      "         0     0% 99.58%    11.55ms  2.43%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat-fm",
      "         0     0% 99.58%     3.24ms  0.68%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat.func1",
      "         0     0% 99.58%     2.29ms  0.48%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat.func6"
    ],
    "profile": "mutex-patched-final-c16.pprof"
  },
  {
    "label": "patched",
    "concurrency": 64,
    "delay_ns": 12880521924,
    "contentions": 5387,
    "profile_samples": 366,
    "top_cumulative": "File: perf-patched.test\nType: delay\nTime: 2026-12-24 20:40:29 CST\nShowing nodes accounting for 12878.23ms, 100% of 12880.52ms total\nShowing top 200 nodes out of 492\n      flat  flat%   sum%        cum   cum%\n12466.94ms 96.79% 96.79% 12471.66ms 96.83%  sync.(*Mutex).Unlock (partial-inline)\n         0     0% 96.79%  5616.73ms 43.61%  github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func1\n         0     0% 96.79%  5616.73ms 43.61%  github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func2\n         0     0% 96.79%  5616.73ms 43.61%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn\n         0     0% 96.79%  5563.56ms 43.19%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).read\n         0     0% 96.79%  5563.56ms 43.19%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker.func3\n         0     0% 96.79%  5414.61ms 42.04%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).applyUpdate\n         0     0% 96.79%  5112.61ms 39.69%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).acquireTurn\n         0     0% 96.79%  4760.46ms 36.96%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).startWorker\n         0     0% 96.79%  4099.82ms 31.83%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker\n         0     0% 96.79%  3992.40ms 31.00%  github.com/Wei-Shaw/sub2api/internal/service.acpCommand.start\n         0     0% 96.79%  3992.40ms 31.00%  github.com/Wei-Shaw/sub2api/internal/service.startACPChild",
    "selected_cumulative": [
      "         0     0% 96.79%  5616.73ms 43.61%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn",
      "         0     0% 96.79%  5414.61ms 42.04%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).applyUpdate",
      "         0     0% 96.79%  5112.61ms 39.69%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).acquireTurn",
      "         0     0% 98.46%   476.23ms  3.70%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat",
      "         0     0% 98.46%   456.37ms  3.54%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat-fm",
      "         0     0% 98.46%   223.86ms  1.74%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat.func1",
      "         0     0% 99.91%    11.42ms 0.089%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat.func6",
      "         0     0%   100%     8.95ms 0.069%  github.com/Wei-Shaw/sub2api/internal/service.(*acpStreamWriter).writeFrame",
      "         0     0%   100%     6.34ms 0.049%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn.func1"
    ],
    "profile": "mutex-patched-final-c64.pprof"
  },
  {
    "label": "patched",
    "concurrency": 128,
    "delay_ns": 52954025868,
    "contentions": 13125,
    "profile_samples": 432,
    "top_cumulative": "File: perf-patched.test\nType: delay\nTime: 2026-12-24 20:41:14 CST\nShowing nodes accounting for 52954.03ms, 100% of 52954.03ms total\nShowing top 200 nodes out of 507\n      flat  flat%   sum%        cum   cum%\n52102.56ms 98.39% 98.39% 52116.59ms 98.42%  sync.(*Mutex).Unlock (partial-inline)\n         0     0% 98.39% 24128.72ms 45.57%  github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func1\n         0     0% 98.39% 24128.72ms 45.57%  github.com/Wei-Shaw/sub2api/internal/service.(*OpenAIGatewayService).forwardViaMistralACP.func2\n         0     0% 98.39% 24128.70ms 45.57%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn\n         0     0% 98.39% 22327.35ms 42.16%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).read\n         0     0% 98.39% 22327.35ms 42.16%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker.func3\n         0     0% 98.39% 21885.04ms 41.33%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).applyUpdate\n         0     0% 98.39% 21346.99ms 40.31%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).acquireTurn\n         0     0% 98.39% 20640.33ms 38.98%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).startWorker\n         0     0% 98.39% 19691.44ms 37.19%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).launchWorker\n         0     0% 98.39% 19334.70ms 36.51%  github.com/Wei-Shaw/sub2api/internal/service.acpCommand.start\n         0     0% 98.39% 19334.70ms 36.51%  github.com/Wei-Shaw/sub2api/internal/service.startACPChild",
    "selected_cumulative": [
      "         0     0% 98.39% 24128.70ms 45.57%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn",
      "         0     0% 98.39% 21885.04ms 41.33%  github.com/Wei-Shaw/sub2api/internal/service.(*acpWorker).applyUpdate",
      "         0     0% 98.39% 21346.99ms 40.31%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).acquireTurn",
      "         0     0% 99.28%  2971.49ms  5.61%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat",
      "         0     0% 99.28%  2934.35ms  5.54%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat-fm",
      "         0     0% 99.28%   643.85ms  1.22%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat.func1",
      "         0     0% 99.94%   237.80ms  0.45%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).runTurn.func1",
      "         0     0% 99.94%   160.33ms   0.3%  github.com/Wei-Shaw/sub2api/internal/service.(*acpStreamWriter).writeFrame",
      "         0     0%   100%    13.65ms 0.026%  github.com/Wei-Shaw/sub2api/internal/service.(*mistralACPManager).serveChat.func6"
    ],
    "profile": "mutex-patched-final-c128.pprof"
  }
]
```

</details>

The 64-way storm task records contain 64 individual outcomes.
The summary above lists every case count.

## Privacy scan before cleanup

The scan checked both complete reports against the actual authorized key and the configured private hostname.
It also checked token patterns, raw UUIDs, raw 32-hex identifiers, and personal user or volume paths.
Public 40-hex commit identifiers remain unchanged.

| Scan category | Live report matches | Performance report matches |
| --- | ---: | ---: |
| Actual authorized key | 0 | 0 |
| Configured private hostname | 0 | 0 |
| Token patterns | 0 | 0 |
| Raw hyphenated UUIDs | 0 | 0 |
| Raw 32-hex identifiers | 0 | 0 |
| Personal user or volume paths | 0 | 0 |

## Cleanup and repository state

Cleanup completed at 2026-12-24 13:39 UTC.
The official request count is 60. The active request count is zero.
The controller is closed. Its HTTPS agent is destroyed. The read-only credential database connection is closed.
The final owned-process scan found no live test binary or ACP worker.
Both burst PID scans also found zero orphan workers or descendants.

`/usr/bin/trash /tmp/sub2api-ab-perf` returned exit code 0.
The subsequent absence check returned exit code 0 for both paths:

```text
/tmp/sub2api-ab-perf: absent
/private/tmp/sub2api-ab-perf: absent
```

The worker did not read macOS Trash.
The parent and submodule Git status retained the entry changes.
These include the existing provider spec, patches 0002–0004, two provider test files, task directory, and editor settings.
This worker added only the two requested research reports inside the repository.
It created no commit and changed no tracked source, patch, test, or spec.

The final post-cleanup scan repeated all six categories against both reports.
Every category returned zero matches for both reports.



