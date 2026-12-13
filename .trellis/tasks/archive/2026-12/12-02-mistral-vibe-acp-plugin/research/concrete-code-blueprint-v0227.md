# Six-point source investigation and concrete code design

> **Superseded Proposals Removed by Later User Decisions (`2026-12-04..2026-12-07`)**: Do NOT implement `MustRecordUsage` (`OpenAIForwardResult` / handler mandatory-queue override), native PayG `/v1/responses` builders or `openai_gateway_passthrough.go` edits (all 3 Mistral modes use `APIProtocolChatCompletions` + `forwardResponsesViaRawChatCompletions`, with generic `account.go` `APIProtocolAnthropic` fallback), hardcoded SHA-256 release manifests / `manifest.override.json` / polling / `.lock` files / `current.json` in `provisioner.go`, forcing `vibe_http` custom reverse-proxy hosts onto `LaneAPIHTTP`, or dual `<script>` blocks in `CNProviderQuotaCell.vue` (`cnQuotaAutoProbeUntil` lives in `cnProviders.ts`; `AccountUsageCell.vue` carries the 1-line `L879` relay fallback). Authoritative contract: `prd.md`, `design.md`, `implement.md`, and `research/structural-optimization-v3.md`.

Date: 2026-12-03. Stage: source investigation and implementation design.

The preferred design keeps request-local ACP sessions, a shared worker pool, and Go-owned upstream credentials.
Use a constant `Continue` ACP trigger. Insert caller history only at the configured loopback egress.
Use structural JSON edits for the system marker. Keep caller prompts out of worker prompt files.
Keep the native Sub2API protocol converters, audit entry points, Ops records, and usage service.

The current plan needs these corrections before implementation:

| Finding | Required design decision |
| --- | --- |
| Loopback inference keeps Vibe attribution and session metadata. | Authenticate the worker, then resolve its immutable session lease. No TLS interception is needed. |
| ACP dispatches registered slash commands. | Send `Continue` through ACP. Remove `User input:\n` wrapping. Preserve caller message text at egress. |
| Native token estimates cannot see egress expansion. | Give Go ownership of effective-input admission. Do not claim native first-turn estimates remain accurate. |
| Compaction has in-context and standalone wire forms. | Detect both before splicing. Fail with a typed context-length error. Never fabricate a successful summary. |
| Ops does not archive successful input/output transcripts. | Preserve its privacy contract. Record safe physical-attempt metadata and actual usage. |
| The reset helper rejects non-reset errors. | Extract its replay predicate. Share one retry token with wallet fallback. |
| Text usage tasks can drop under the current queue policy. | Mark Mistral usage results mandatory through the existing queue owner. |
| Billing endpoints have an official Beta reference. | Decode both wallets. Use Bearer authentication. Remove the unsupported automatic `x-api-key` retry. |
| Codes `2300` and `2308` stop paid overage, not every included allowance. | Keep overage availability separate from included Vibe/API budgets. |
| Strict newest-probe ordering conflicts with zero writes for unchanged probes. | Use version CAS with documented no-op semantics. Add a persisted fence only if strict ordering is required. |
| Immediate old-version deletion removes the rollback candidate. | Retain the previous healthy release. Collect older versions only after process-use locks clear. |

## Evidence and scope

This report reads the current `prd.md`, `design.md`, `implement.md`, and `research/patch-coexistence-map.md`.
It also reads the four requested prior reports through the coordinated investigations.
Those reports supply earlier loopback measurements. This investigation does not repeat their live binary benchmarks.

Pinned source trees:

- Sub2API `v0.2.27`: [`4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5`](https://github.com/Wei-Shaw/sub2api/tree/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5).
- Mistral Vibe `v3.2.0`: [`4f1f29beb9586757b1015728913f842bfb1f9def`](https://github.com/mistralai/mistral-vibe/tree/4f1f29beb9586757b1015728913f842bfb1f9def).
- dsh plugin bundle: [`e809291bd4fe28500a02361a8f484a17bec04b00`](https://github.com/lili-luo/dsh-plugin-bundle/tree/e809291bd4fe28500a02361a8f484a17bec04b00).

`SOURCE` means inspected source. `DESIGN` means proposed production behavior.
Earlier timing and memory figures remain prior measurements, with their original fixture limits.
The code blocks define the production contract. Function declarations without bodies specify implementation boundaries.
They are a code blueprint, not a compiled patch.

## Q4. Runtime update, cutover, rollback, and collection

Use a compiled release manifest by default. Permit one optional local `manifest.override.json`.
The override selects an exact version and exact archive digests. It does not define a shell command.
Do not add account fields, UI controls, environment aliases, or a network manifest service.

### Flat disk layout

```text
<data_dir>/vibe-acp/
  current.json
  manifest.override.json          # optional administrator-owned file
  install.lock
  .use-v3.2.0.lock
  .use-v3.3.0.lock
  v3.2.0/
    vibe-acp                      # vibe-acp.exe on Windows
    _internal/                    # complete upstream onedir bundle
    installed.json
  v3.3.0/
    vibe-acp
    _internal/
    installed.json
  .staging-<pid>-<random>/
  .worker-<pid>-<random>/          # private HOME, TMPDIR, and runtime data
```

Each version has one directory level below `vibe-acp/`. No OS/architecture subdirectory is needed on one host.
Never overwrite an executing file or its loaded libraries. Install the complete onedir bundle beside the active version.
Reject an installed version with a different digest. Do not mutate that version directory in place.

The official package script archives the contents of `dist/vibe-acp-dir/`.
It preserves macOS framework symlinks.
The build matrix has five supported targets and explicitly requires Linux glibc 2.28 or later.
Sources: [archive layout](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/scripts/ci/package-pyinstaller-artifacts.sh#L15-L50), [platform matrix](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/.github/workflows/build-and-upload.yml#L22-L44).

### Update triggers

1. At service start, resolve the optional override. Otherwise select `DefaultVibeVersion` from the compiled manifest.
2. Start installation in a manager-owned context. Give one installation attempt a ten-minute deadline.
3. Check for a changed override every ten minutes. Reject malformed overrides while the current generation continues.
4. A new provider binary automatically selects its newer compiled default when no override exists.
5. An administrator can pin an older healthy version to request rollback. An unchanged pin causes no new activation.

On Unix, require a regular, non-symlink, root-owned override with no group/other write permission.
On Windows, require an administrator/SYSTEM write ACL. Give the service read access.
Open the file once, inspect that handle, then decode from that handle. Bound it to 64 KiB.
Reject unknown fields, duplicate keys, invalid semantic versions, missing platform entries, and invalid digests.
An invalid override must not silently select a different requested version.

Each asset URL must use HTTPS and this exact repository path:

```text
https://github.com/mistralai/mistral-vibe/releases/download/v<version>/<asset>
```

Validate the expected asset name for the host platform. Reject URL userinfo, query, fragment, and path escapes.
GitHub release downloads redirect to its release-asset CDN.
Permit only bounded HTTPS redirects to `release-assets.githubusercontent.com` or `objects.githubusercontent.com` without credentials.
A policy that rejects every CDN redirect cannot download normal GitHub release assets.
The administrator-supplied SHA-256 digest remains mandatory after redirects.

### Stage and smoke test

1. Take the cross-process exclusive `install.lock`.
2. Re-read `current.json` and the desired release under the lock.
3. Check supported OS, architecture, Linux loader/glibc, memory headroom, and available storage.
4. Download at most 256 MiB into a unique staging directory.
5. Verify the declared archive SHA-256 before extraction.
6. Extract at most 600 MiB and 2,000 entries.
7. Reject absolute paths, parent escapes, device files, duplicate conflicting entries, hard links, and setuid/setgid permissions.
8. Permit only relative symlinks whose resolved targets remain inside staging.
9. Reject any regular-file extraction through a symlink ancestor.
10. Verify the expected executable and complete bundle layout.
11. Run `vibe-acp --version` with private configuration and a deadline.
12. Require the exact candidate version and expected ACP implementation identity.
13. Run `initialize`, one new session, profile selection, and a priming turn through a local scripted upstream.
14. Verify session attribution, streaming parsing, marker replacement, cancellation, close, and explicit deletion.
15. Close stdin, await process exit, and clean its private smoke-test directory.
16. Rename staging to the immutable version directory.

The smoke upstream uses synthetic credentials and deterministic usage. It makes no public inference request.
Every artifact upgrade must repeat the wire-contract smoke check. A matching `--version` alone is insufficient.
The upstream smoke test also checks version and ACP initialization.
Source: [official smoke contract](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/tests/acp/smoke_binary.py#L4-L15), [version invocation](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/tests/acp/smoke_binary.py#L119-L127).

Rejecting all symlinks would break supported macOS bundles.
The official workflow checks `_internal/Python` as a symlink into `Python.framework`.
Source: [framework checks](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/.github/workflows/build-and-upload.yml#L135-L138).

### Atomic activation and drain

The provisioner installs files. The manager alone activates worker generations.
Use one `upgradeMu` for installation-to-activation coordination. Never hold the manager mutex across disk or process operations.

1. Hold a shared `.use-v<version>.lock` before starting candidate workers.
2. Start a candidate generation and prewarm it before it can receive live sessions.
3. Prepare the complete replacement `InstalledState` with the previous healthy version.
4. Write a temporary pointer file, flush it, close it, then atomically replace `current.json`.
5. Under `Manager.mu`, change the active pointer from generation N to N+1.
6. Mark generation N draining. New acquisitions use N+1.
7. Keep every acquired generation-N lease valid through inference and cleanup.
8. When a worker has zero resident leases, close its stdin and await exit.
9. Release its version-use lock only after process exit.

Unix uses same-filesystem rename and directory synchronization.
Windows uses `MoveFileEx` with replace-existing and write-through flags for the small pointer file.
The pointer file must never stay open across replacement.
Readers require a complete, validated JSON value. They do not read partially written data.

The disk pointer and in-memory pointer cannot form one atomic transaction.
Write the disk pointer only after candidate readiness. Make the subsequent in-memory pointer swap infallible under the coordinator lock.
A crash between those steps restarts on the already-smoked candidate.
An operator rollback changes the desired manifest, then follows the same activation protocol.

A low-memory host may lack space for old workers plus a candidate.
In that case, defer the update and keep the old generation serving.
Zero-downtime activation requires enough overlap capacity. The design must report that condition accurately.
Do not kill active streams to satisfy an update deadline.

### Rollback and collection

If installation, version validation, smoke testing, or candidate startup fails, retain the active generation and pointer.
Store a fixed diagnostic category, candidate version, and bounded safe error code.
Do not store raw child stderr in application logs.

After cutover, retain the previous healthy version as the immediate rollback target.
Mark a failed candidate version rejected until its desired manifest changes or an administrator retries explicitly.
This prevents a ten-minute fail/rollback loop.
Existing streams on a rejected candidate drain. New sessions return to the retained healthy generation.

Collection takes `install.lock`, then attempts the version-use lock exclusively and without waiting.
Re-read `current.json` while holding those locks.
Skip the current version, previous healthy version, staging owned by live installers, and every locked version.
Delete only older inactive version directories. On Windows, retry a sharing violation during a later collection pass.
Use the same lock order in every process: install lock, then version-use lock.
In-process refcounts alone cannot protect a shared data directory used by multiple Sub2API processes.

## Q6A. Runtime package definitions and executable contracts

All six files use `package mistralacp`.
The package must not import `internal/service` or `internal/repository`.
Service code supplies the structural transport interface and context policy.

### `internal/pkg/mistralacp/provisioner.go`

Required imports: `archive/tar`, `archive/zip`, `compress/gzip`, `context`, `crypto/sha256`, `encoding/hex`, `encoding/json`, `errors`, `fmt`, `io`, `net/http`, `net/url`, `os`, `path/filepath`, `runtime`, `strings`, `sync`, `time`.
Only keep imports used by the completed bodies.

```go
package mistralacp

const (
    DefaultVibeVersion = "3.2.0"
    MaxArchiveBytes int64 = 256 << 20
    MaxExtractedBytes int64 = 600 << 20
    MaxArchiveEntries = 2000
    MaxManifestBytes int64 = 64 << 10
    InstallTimeout = 10 * time.Minute
    UpgradeInterval = 10 * time.Minute
)

type RuntimeAsset struct {
    URL string `json:"url"`
    SHA256 string `json:"sha256"`
    Format string `json:"format"`
}
type RuntimeRelease struct {
    Version string `json:"version"`
    Assets map[string]RuntimeAsset `json:"assets"`
}
type InstalledState struct {
    SchemaVersion int `json:"schema_version"`
    Version string `json:"version"`
    Platform string `json:"platform"`
    ArchiveSHA256 string `json:"archive_sha256"`
    RelativeDir string `json:"relative_dir"`
    PreviousVersion string `json:"previous_version,omitempty"`
    ActivationSerial uint64 `json:"activation_serial"`
    ActivatedAt time.Time `json:"activated_at"`
}
type InstalledRuntime struct {
    State InstalledState
    Dir string
    Executable string
}
type Provisioner struct {
    root string
    compiled RuntimeRelease
    client *http.Client
    mu sync.Mutex
    installed *InstalledRuntime
    lastErrorCode string
    rejectedVersion string
}
type fileLock interface { Close() error }
type ReleaseUse interface { Close() error }

func NewProvisioner(root string, compiled RuntimeRelease,
    client *http.Client) (*Provisioner, error)
func (p *Provisioner) EnsureReady(ctx context.Context) (InstalledRuntime, error)
func (p *Provisioner) UpgradeIfNeeded(ctx context.Context,
    active InstalledState) (candidate InstalledRuntime, changed bool, err error)
func (p *Provisioner) ReadDesiredRelease(ctx context.Context) (RuntimeRelease, error)
func (p *Provisioner) CommitCurrent(ctx context.Context, next InstalledState) error
func (p *Provisioner) GC(ctx context.Context, retain InstalledState) error
func (p *Provisioner) HoldRelease(ctx context.Context, version string) (ReleaseUse, error)
func lockRuntimeFile(ctx context.Context, path string,
    exclusive, nonblocking bool) (fileLock, error)
func replaceRuntimePointer(tempPath, targetPath string) error
```

`EnsureReady` validates or installs the desired release. It does not publish a new live generation.
`UpgradeIfNeeded` returns an installed candidate. `Manager.activate` performs smoke, readiness, pointer publication, and drain.
Both methods reuse complete installed bundles. They do not re-download or rehash ordinary reads.
Archive verification remains an explicit integrity requirement on a new download.

`installed.json` records verified installation facts. `current.json` records selection and rollback facts.
Neither file contains account data, credentials, worker tokens, or caller prompts.

### `internal/pkg/mistralacp/runtime.go`

Required imports: `bufio`, `context`, `crypto/rand`, `encoding/hex`, `encoding/json`, `errors`, `fmt`, `io`, `net/http`, `os`, `path/filepath`, `sync`, `sync/atomic`, `time`.

```go
package mistralacp

const (
    StreamsPerWorker = 8
    ReaperCapacity = 128
    StdinQueueCapacity = 128
    SessionMailboxCapacity = 64
    RPCReplyCapacity = 1
    StderrTailBytes = 8 << 10
    MaxRPCFrameBytes = 16 << 20
    CleanupTimeout = 10 * time.Second
    SafePromptTrigger = "Continue"
)
type generationState uint32
const (
    generationStarting generationState = iota
    generationActive
    generationDraining
    generationClosed
)
type leaseState uint32
const (
    leaseCreating leaseState = iota
    leaseReady
    leaseRunning
    leaseReaping
    leaseClosed
)
type HTTPUpstream interface {
    Do(*http.Request, string, int64, int) (*http.Response, error)
}
type ManagerOptions struct {
    DataDir string
    Workers int
    MaxWorkers int
    Upstream HTTPUpstream
    PrepareUpstreamContext func(context.Context) context.Context
    CheckInput func(context.Context, string, []byte, int) error
}
type Manager struct {
    ctx context.Context
    cancel context.CancelFunc
    opts ManagerOptions
    provisioner *Provisioner
    egress *egressServer
    bridge *McpBridge
    upgradeMu sync.Mutex
    mu sync.Mutex
    active *workerGeneration
    generations map[uint64]*workerGeneration
    nextGeneration uint64
    closing bool
    changed chan struct{}
    closeOnce sync.Once
    wg sync.WaitGroup
}
type workerGeneration struct {
    id uint64
    runtime InstalledRuntime
    state atomic.Uint32
    refs atomic.Int64
    workers []*workerProcess
    releaseUse ReleaseUse
    done chan struct{}
    closeOnce sync.Once
}
type rpcEnvelope struct {
    JSONRPC string `json:"jsonrpc"`
    ID json.RawMessage `json:"id,omitempty"`
    Method string `json:"method,omitempty"`
    Params json.RawMessage `json:"params,omitempty"`
    Result json.RawMessage `json:"result,omitempty"`
    Error *rpcError `json:"error,omitempty"`
}
type rpcError struct {
    Code int `json:"code"`
    Message string `json:"message"`
    Data json.RawMessage `json:"data,omitempty"`
}
type rpcWrite struct {
    bytes []byte
    ack chan error
}
type workerProcess struct {
    generation *workerGeneration
    index int
    process *childProcess
    home string
    token [32]byte
    marker string
    ctx context.Context
    cancel context.CancelFunc
    state atomic.Uint32
    slots chan struct{}
    cleanupCredits chan struct{}
    stdinQ chan rpcWrite
    reaper chan reaperItem
    mu sync.Mutex
    sessions map[string]*sessionLease
    pending map[uint64]chan rpcEnvelope
    nextRPC atomic.Uint64
    stderrMu sync.Mutex
    safeStderrTail []byte
    done chan struct{}
    wg sync.WaitGroup
}
type SessionSpec struct {
    RequestID string
    Model string
    Thinking string
    Tools []ToolDefinition
}
type SessionFuture struct {
    result <-chan sessionResult
    cancel context.CancelFunc
    once sync.Once
}
type sessionResult struct {
    lease *sessionLease
    err error
}
type SessionLease = sessionLease
type sessionLease struct {
    worker *workerProcess
    harnessSessionID string
    alias string
    state atomic.Uint32
    mailbox chan rpcEnvelope
    endpoint *requestEndpoint
    binding *sessionBinding
    ctx context.Context
    cancel context.CancelFunc
    returnOnce sync.Once
    promptDone chan struct{}
}
type reaperItem struct {
    lease *sessionLease
    cancelPrompt bool
    causeCode string
}
type UpstreamTarget struct {
    AccountID int64
    AccountConcurrency int
    ChatCompletionsURL string
    APIKey string
    ProxyURL string
    ProxyID int64
    OfficialHost bool
    StartOnAPIWallet bool
    AllowAPIFallback bool
    APIWalletEligible bool
    Affinity string
    Headers http.Header
}
type ToolDefinition struct {
    Name string
    Description string
    InputSchema json.RawMessage
    NativeName string
}
type TurnRequest struct {
    RequestID string
    Model string
    System string
    Messages []json.RawMessage
    Tools []ToolDefinition
    Parameters map[string]json.RawMessage
    ToolCatalog string
    MaxOutputTokens int
    Target UpstreamTarget
    TryReplay func() bool
}
type TokenUsage struct {
    Input int64
    Output int64
    CacheRead int64
    CacheCreation int64
    Reasoning int64
}
type Event struct {
    Kind string
    Text string
    ToolBatch *FrozenToolBatch
}
type EventSink interface { Emit(context.Context, Event) error }
type TurnResult struct {
    Usage TokenUsage
    UsageKnown bool
    UsageComplete bool
    Attempts []AttemptObservation
    RequestID string
    Model string
    FirstTokenMs *int
    Duration time.Duration
    ToolBatch *FrozenToolBatch
}
type childSpec struct {
    Executable string
    Args []string
    Env []string
    Dir string
}
type childProcess struct {
    PID int
    Stdin io.WriteCloser
    Stdout io.ReadCloser
    Stderr io.ReadCloser
    Wait func() error
    Terminate func() error
    Kill func() error
    Close func() error
}

func NewManager(ctx context.Context, p *Provisioner, opts ManagerOptions) (*Manager, error)
func (m *Manager) AcquireSpeculativeSession(ctx context.Context, spec SessionSpec) *SessionFuture
func (f *SessionFuture) Await(ctx context.Context) (*SessionLease, error)
func (f *SessionFuture) Cancel()
func (m *Manager) RunTurn(ctx context.Context, lease *SessionLease,
    request TurnRequest, sink EventSink) (TurnResult, error)
func (m *Manager) Close(ctx context.Context) error
func (m *Manager) activate(ctx context.Context, candidate InstalledRuntime) error
func (w *workerProcess) reap(item reaperItem)
func startChild(ctx context.Context, spec childSpec) (*childProcess, error)
```

The request-scoped `TurnRequest.TryReplay` checks replay safety and consumes the shared retry token atomically.
Do not capture a Gin context in this callback. Use an atomic request-output state.

Use `Manager.mu` for active-generation choice and lease-reference reservation.
Use `workerProcess.mu` for RPC maps and session registration.
Never acquire the manager mutex while holding a worker mutex.
Never hold either mutex during RPC, HTTP, channel sends, process waits, or filesystem work.
Generation and lease state transitions use atomic compare-and-swap.

Reserve the worker slot and one cleanup credit before `session/new`.
Retain the slot through cleanup in this initial design. This bounds resident request sessions to eight per worker.
The reaper channel and cleanup credits each have capacity 128. Their reservation makes enqueue nonblocking.
Transfer the credit with the lease. Release it exactly once after cleanup or confirmed worker death.
An overflow indicates a contract error. Drain that worker. Do not discard cleanup work.

`SessionFuture` has a result channel of capacity one.
If creation wins a race with cancellation, its producer sends the created lease to the reaper.
If account selection rejects the request, cancel and consume the future through this ownership path.
Increment generation refs before releasing `Manager.mu`. Decrement only after cleanup or confirmed process exit.

The stdout reader validates bounded JSON-RPC frames and routes by RPC ID or session ID.
The single stdin writer preserves complete line frames and acknowledges each write through a capacity-one channel.
Treat a mailbox overflow as worker failure. Do not block the global stdout reader behind one abandoned session.
Handle permission RPCs explicitly. Allow only approved native wrappers and the current immutable MCP alias.
Reject filesystem, terminal, elicitation, unknown child-agent, and other client RPCs.

Worker configuration uses private `HOME`, `VIBE_HOME`, `XDG_*`, `TMPDIR`, and `cwd`.
Do not inherit user keyrings, provider keys, proxy environment variables, or unrelated tool configuration.
Give the worker only its synthetic loopback key.
Disable telemetry/crash destinations and worktrees in its supported configuration.
Do not claim a private HOME is a process sandbox. Restrict enabled tools and inspect wrapper capabilities.

At startup, create one random 256-bit marker and finite model/thinking profiles.
Prewarm one disposable session, then close and delete it.
This warms process initialization. It does not create a reusable cross-request session queue.

`RunTurn` installs its immutable binding before `session/prompt`.
It selects the supported static model/thinking profile and sends the constant `Continue` trigger.
The sink emits output to a bounded synthetic CC response. Only the native gateway reader writes downstream HTTP.
On the first frozen client tool batch, stop accepting bridge calls and cancel native execution.
Seal started physical attempts before returning terminal usage. Transfer native close/delete work to the reaper.
The reaper uses the manager context with its own timeout. It retains no HTTP writer or account-slot release callback.

Reaper order is cancel, abort pending MCP, drain the prompt result, close, then `_session/delete` with the explicit closed ID.
The source exposes close and delete separately.
Sources: [close](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/acp/agent.py#L1150-L1166), [delete extension](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/acp/agent.py#L1388).
After cleanup failure, keep the worker draining until process exit. Do not reuse uncertain sessions.
After process exit, remove only its owned private directory. Skip symlinks when repairing directory permissions.

Memory admission includes active requests, cleanup retention, worker RSS, and temporary-store pages.
Use the existing cgroup-aware sizing policy as an initial limit, not a universal capacity guarantee.
At 512 MiB, disable ACP. At 1 GiB, start one worker. At 2 GiB, start at most two.
At 4 GiB or more, start two and permit measured growth to four.
Retire idle workers at a measured RSS watermark through stdin EOF.

### `internal/pkg/mistralacp/egress.go`

Required imports: `bufio`, `bytes`, `compress/gzip`, `context`, `crypto/subtle`, `encoding/json`, `errors`, `io`, `net`, `net/http`, `strings`, `sync`, `sync/atomic`, `time`.
Use existing Brotli/zstd modules only when encoded upstream data requires those decoders.

```go
package mistralacp

var ErrCompactionRequired = errors.New("context_length_exceeded")
var ErrUnknownSession = errors.New("unowned_acp_session")
var ErrNativeRequestShape = errors.New("acp_runtime_incompatible")

type sessionKey struct {
    generation uint64
    worker int
    sessionID string
}
type workerIdentity struct {
    generation uint64
    worker int
    token [32]byte
    marker string
}
type egressServer struct {
    server *http.Server
    listener net.Listener
    upstream HTTPUpstream
    prepareContext func(context.Context) context.Context
    checkInput func(context.Context, string, []byte, int) error
    mu sync.RWMutex
    workers map[[32]byte]workerIdentity
    bindings map[sessionKey]*sessionBinding
    done chan struct{}
}
type sessionBinding struct {
    key sessionKey
    request TurnRequest
    ctx context.Context
    cancel context.CancelFunc
    marker string
    mu sync.Mutex
    nativePrefix []json.RawMessage
    attempts []AttemptObservation
    nextAttempt uint64
    sealed bool
    guardErr error
    physicalCalls atomic.Int32
}
type AttemptObservation struct {
    Number uint64
    StartedAt time.Time
    Duration time.Duration
    FirstTokenMs *int
    AccountID int64
    ProxyID int64
    Wallet string
    StatusCode int
    ProviderCode int
    RequestID string
    UpstreamModel string
    ReportedModel string
    Endpoint string
    Headers http.Header
    RequestBytes int
    ResponseBytes int64
    StreamEvents int64
    Usage TokenUsage
    UsageKnown bool
    UsageComplete bool
    ErrorCode string
}

func (e *egressServer) ServeHTTP(w http.ResponseWriter, r *http.Request)
func (e *egressServer) Bind(lease *SessionLease, request TurnRequest) error
func (e *egressServer) Unbind(lease *SessionLease)
func assembleEffectiveMessages(native []json.RawMessage,
    binding *sessionBinding) ([]json.RawMessage, error)
func isVibeCompactionRequest(messages []json.RawMessage) bool
func (b *sessionBinding) seal() (TurnResult, error)
```

The registry key uses the decoded 32-byte worker token. A lookup alone is not the authentication decision.
Compare the supplied token with the selected worker token using constant-time comparison.
Return the same fixed unauthorized error for unknown tokens. Do not log the token.
An authenticated worker can bind only its own generation and session IDs.
Reject an existing binding. Never replace it while its lease exists.

`ServeHTTP` uses this pipeline:

1. Accept only the fixed loopback listener and expected methods/paths. Reject `CONNECT` and absolute-form proxy requests.
2. Authenticate `Authorization: Bearer <workerToken>` before processing inference.
3. Read a bounded JSON request. Decode top-level fields and `messages` as `json.RawMessage` values.
4. Read `metadata.session_id`. Resolve the immutable worker/session binding.
5. Handle allowed control paths locally. An unowned probe must never borrow a real account.
6. Detect both compaction forms before replacing the marker or history.
7. If compaction occurs, set `guardErr`, return local `400 context_length_exceeded`, and cancel that turn.
8. Validate the native system role, marker count, native trigger prefix, model, and permitted suffix.
9. Replace the marker structurally inside `messages[0].content` only.
10. Build `[system, caller messages..., validated native suffix...]` in one allocation pass.
11. Apply admitted sampling/output parameters and enforce the final effective-input limit.
12. Build a new outbound POST to the validated bound account URL.
13. Set the selected real Bearer key, approved headers, and account-scoped affinity.
14. Call the injected `HTTPUpstream.Do` with the bound proxy and concurrency.
15. Record a new physical attempt before consuming its response.
16. On eligible pre-commit `402/2304`, close that response and replay once without `metadata.call_source`.
17. For success, stream decoded SSE immediately and observe complete event boundaries for usage and model data.
18. Close the physical body on every path. Record terminal state before sealing the attempt ledger.

The service supplies the transport context without a package cycle:

```go
PrepareUpstreamContext: func(ctx context.Context) context.Context {
    ctx = WithHTTPUpstreamProfile(ctx, HTTPUpstreamProfileLongStream)
    return WithHTTPUpstreamRedirectsDisabled(ctx)
},
```

`HTTPUpstream.Do` resolves the profile from request context.
It tracks in-flight usage until `resp.Body.Close()`.
The long-stream profile selects its dedicated HTTP/2 transport mode.
Sources: [transport and close tracking](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/repository/http_upstream.go#L202-L238), [profile selection](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/repository/http_upstream.go#L1072-L1075), [profile/context functions](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/http_upstream_profile.go#L9-L74).

Build outbound headers from an allowlist. Never copy worker Authorization, Host, Content-Length, or proxy credentials.
Remove headers named by `Connection`, plus standard hop-by-hop headers in both directions.
Set `Accept-Encoding: identity` upstream. If upstream still returns encoding, decode it before SSE inspection.
After decoding, remove `Content-Encoding` and `Content-Length`. Set `ContentLength = -1`.
An unsupported encoding is a transport error. Do not label compressed bytes as decoded SSE.
The repository decompression helper is private and is not called by every `Do` path.
Source: [decompression helper](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/repository/http_upstream.go#L1544-L1593).

Require `http.Flusher` or the equivalent response controller on the loopback writer.
Write available bytes without waiting for a full large event. Flush after each write and after complete SSE events.
Use a bounded observer buffer to parse multiline events. Preserve raw decoded stream bytes for the official parser.
Do not hold the complete SSE response in memory.
Track each attempt's final usage report once. Missing usage remains unknown.
Capture known Mistral request-ID headers and a safe header allowlist. Do not retain arbitrary response secrets.

Join the request binding cancellation with loopback request cancellation.
The service owns any bounded disconnect-drain context. A cancelled loopback connection must not leave an unowned public request.
Do not replay after physical usage, semantic output, downstream commitment, or cancellation.
The fallback is inside egress, so official ACP still executes the whole turn.

`nativePrefix` stores the verified initial system/trigger boundary.
Later calls may append only a verified native assistant/tool suffix.
Reject an unexpected prefix change or unknown secondary call instead of guessing a suffix index.
`secondary_call` alone does not distinguish continuation from compaction.

### `internal/pkg/mistralacp/mcp_bridge.go`

Required imports: `context`, `crypto/rand`, `crypto/subtle`, `encoding/json`, `errors`, `io`, `net`, `net/http`, `sync`, `time`.

```go
package mistralacp

const MaxMCPBodyBytes int64 = 4 << 20
const MCPQuietWindow = 5 * time.Millisecond
const MCPBatchDeadline = 25 * time.Millisecond

type McpBridge struct {
    server *http.Server
    listener net.Listener
    mu sync.RWMutex
    endpoints map[string]*requestEndpoint
    done chan struct{}
}
type bridgeState uint8
const (
    bridgeOpen bridgeState = iota
    bridgeFrozen
    bridgeClosed
)
type ToolCall struct {
    ID string
    Name string
    Arguments json.RawMessage
}
type FrozenToolBatch struct {
    Calls []ToolCall
    FrozenAt time.Time
}
type requestEndpoint struct {
    alias string
    capability [24]byte
    initializeResult json.RawMessage
    toolsListResult json.RawMessage
    tools map[string]ToolDefinition
    ctx context.Context
    cancel context.CancelFunc
    mu sync.Mutex
    state bridgeState
    calls []ToolCall
    firstCallAt time.Time
    lastCallAt time.Time
    nextCall uint64
    quietTimer *time.Timer
    deadlineTimer *time.Timer
    frozen chan FrozenToolBatch
    done chan struct{}
    once sync.Once
}

func NewMcpBridge(ctx context.Context) (*McpBridge, error)
func (b *McpBridge) Register(ctx context.Context, requestID string,
    tools []ToolDefinition) (*requestEndpoint, error)
func (b *McpBridge) ServeHTTP(w http.ResponseWriter, r *http.Request)
func (e *requestEndpoint) Freeze() (FrozenToolBatch, bool)
func (e *requestEndpoint) Abort()
func (b *McpBridge) Close(ctx context.Context) error
```

Bind only `127.0.0.1:0`. Use one unpredictable path capability and a matching Bearer capability.
Validate both in constant time after decoding. Never publish capability URLs to logs.
Give every request a distinct alias. The prior benchmark reproduced cross-session header replacement with shared aliases.
Freeze tool names, schemas, and reverse mappings before session creation.
Pre-encode result payloads, then insert the current JSON-RPC ID structurally for every response.
Do not cache complete JSON-RPC responses with a fixed ID.

Implement `initialize`, `notifications/initialized`, `tools/list`, and `tools/call`.
Return a valid notification response without a JSON-RPC result ID.
Disable unsupported SSE subscriptions and return the required method error for unsupported RPC methods.
For Streamable HTTP, use the negotiated MCP protocol version and validated session header policy.
Use `http.MaxBytesReader` before decoding. Validate tool membership and arguments before accepting a call.

Assign downstream tool IDs independently of MCP JSON-RPC IDs.
Copy arguments before retaining them. Never execute client tools in this bridge.
The `frozen` channel has capacity one. Timers and callers use the same endpoint mutex.
Freeze at five milliseconds of quiet or twenty-five milliseconds after the first call.
Use zero delay only when the caller/runtime contract proves exactly one invocation, not merely one tool schema.
One function can be called multiple times.
Reject late calls after freeze. Cancel and abort pending calls after publishing the frozen batch.
Do not append late calls to an already returned HTTP result.

### `proc_unix.go` and `proc_windows.go`

```go
//go:build !windows
package mistralacp

// Imports: context, errors, io, os, os/exec, syscall, time,
// golang.org/x/sys/unix.
func startChild(ctx context.Context, spec childSpec) (*childProcess, error)
func lockRuntimeFile(ctx context.Context, path string,
    exclusive, nonblocking bool) (fileLock, error)
func replaceRuntimePointer(tempPath, targetPath string) error
```

Use `exec.Command` with explicit environment and `SysProcAttr.Setpgid = true`.
Create stdin/stdout/stderr pipes before `Start`. Close every owned pipe after failed startup.
Reap each process exactly once. Send SIGTERM/SIGKILL to the owned process group only.
For ordinary retirement, close stdin first and permit the bounded EOF exit path.
Use advisory `flock` on the fixed lock file. Do not unlink and recreate a held lock file.

```go
//go:build windows
package mistralacp

// Imports: context, errors, io, os, sync, time, unsafe,
// golang.org/x/sys/windows.
func startChild(ctx context.Context, spec childSpec) (*childProcess, error)
func lockRuntimeFile(ctx context.Context, path string,
    exclusive, nonblocking bool) (fileLock, error)
func replaceRuntimePointer(tempPath, targetPath string) error
```

Create a Job Object with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`.
Create the child suspended, with explicit inherited pipe handles and Unicode environment.
Assign it to the Job Object before `ResumeThread`.
If assignment fails, terminate the suspended child and close its handles. Return a startup error.
Starting normally and assigning afterward leaves a child-process escape race.
Use a handle inheritance allowlist. Close parent copies of child pipe ends immediately.
Wait on the process handle once. Keep the Job Object alive until the process tree exits.
Use `LockFileEx` for install/use locks. Use replacement flags only for pointer files.
The existing `golang.org/x/sys` dependency supplies these APIs. No `go.mod` change is required.

## Integration decision for the remaining code sections

Use the native CC send hook for every ACP protocol path.
`forwardViaMistralACP` returns a synthetic `*http.Response`. Native Chat, Responses, and Messages readers retain their current responsibilities.
The service definitions and precise hooks below complete this boundary.
Use one sealed physical-attempt ledger as the usage source. Synthetic SSE usage is a presentation of that ledger.
The runtime must never bill its own ACP usage notifications again.


# Q1, Q2A, and Q3. Verified wire and prompt behavior

Source date: 2026-12-03. This section covers Questions 1, 2A, and 3.

## Source identities

- Vibe: `mistralai/mistral-vibe@4f1f29beb9586757b1015728913f842bfb1f9def` (`v3.2.0`).
- DSH: `lili-luo/dsh-plugin-bundle@e809291bd4fe28500a02361a8f484a17bec04b00`.
- Sub2API: `Wei-Shaw/sub2api@4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5` (`v0.2.27`).
- The Vibe lock file pins `mistralai==3.5.0`. Its source distribution supplies the SDK request construction below.
- SDK source archive: [mistralai-3.5.0.tar.gz](https://files.pythonhosted.org/packages/6d/37/893316c192ded60ed2190617b2be38d85b40ca6718c68646078d21c8e81d/mistralai-3.5.0.tar.gz).
- SDK version and archive identity: [Vibe uv.lock:1278-1294](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/uv.lock#L1278).

The prior scale/system report and stateless-history report contain live loopback observations. This investigation checks their mechanisms against pinned source.
No new live credential, real provider, or release-binary experiment ran for these findings.

## 1. The loopback forwarder is a configured reverse proxy

Configure the Mistral backend explicitly:

```toml
vibe_base_url = "http://127.0.0.1:<port>/vibe-control"

[[providers]]
name = "mistral"
backend = "mistral"
api_base = "http://127.0.0.1:<port>/vibe-egress/v1"
api_key_env_var = "MISTRAL_API_KEY"
preserve_api_base = true
```

The child receives a worker token in `MISTRAL_API_KEY`. Go retains the actual account key.
The provider URL determines the SDK destination. No TLS interception, fake CA, certificate substitution, or inbound `CONNECT` operation applies.

`ProviderConfig.preserve_api_base` prevents whoami reconciliation from replacing the configured API URL.
It does not preserve `vibe_base_url` against a later whoami response.
Therefore, disable native account setup and whoami controls in managed workers. Keep the loopback control route explicit.
Sources: [models.py:158-162](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/core/config/models.py#L158), [account reconciliation:118-148](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_account.py#L118), [whoami adoption:496-516](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/setup/auth/whoami.py#L496).

The adapter removes the terminal `/vN...` segment from `api_base` before it creates the SDK client.
For the stated URL, the SDK server becomes `http://127.0.0.1:<port>/vibe-egress`.
SDK `chat.py:948-962` then appends `/v1/chat/completions#stream`. The fragment is not part of the HTTP request target.
The resulting request path is `/vibe-egress/v1/chat/completions`.
Source: [adapter/mistral.py:149-156,562-565](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py#L149).

### 1.1 Loopback does not remove Vibe attribution

**All named inference fields survive the loopback hostname.** `metadata.session_id`, `metadata.call_source`, Vibe `User-Agent`, and `x-affinity` remain present.
`Accept: text/event-stream` also remains present for streaming calls.
The adapter has no `mistral.ai` hostname condition around these fields.

The Mistral provider name and `backend = "mistral"` remain required. A generic OpenAI-compatible backend has another request path.

| Header | Loopback behavior | Exact construction |
|---|---|---|
| `Authorization` | `Bearer <workerToken>` | Adapter constructs `Mistral(api_key=credential.token)` at `mistral.py:149-153`. SDK `models/security.py:15-25` declares Bearer `Authorization`. SDK `basesdk.py:192-201` adds security headers. |
| `User-Agent` | Default `mistral-client-python/Mistral-Vibe/3.2.0` | `_runtime.py:2520-2522` calls `with_user_agent`. `utils/http.py:517-537` selects by backend, not host. Explicit configured UA can override it. SDK `custom_user_agent.py:14-20` leaves the Mistral prefix intact. |
| `x-affinity` | Current root session ID, otherwise current session ID | `_runtime_config.py:614-624` adds it when bound affinity is nonempty. `_unified_harness_backend_adapter.py:14772-14788` binds the source. |
| `Accept` | `text/event-stream` | Locked SDK `chat.py:948-962` sets it. Non-streaming SDK path uses `application/json` at `chat.py:486-501`. |
| `Content-Type` | `application/json` | Locked SDK `basesdk.py:203-220` uses the serialized JSON media type. |
| Configured `provider.extra_headers` | Preserved, including deliberate overrides | `_runtime.py:2520-2522`, `_runtime_config.py:614-624`, adapter `mistral.py:187-188`, SDK `basesdk.py:222-224`. |
| Credential extra headers | Merged into the HTTP client | Adapter `mistral.py:132-147`. Managed API-key workers should have no OIDC tenant headers. |
| `Host`, `Content-Length`, connection and compression headers | Transport-generated values | These depend on HTTP client transport and encoded body. They do not contain provider hostname attribution gates. Do not hardcode their complete set. |
| `traceparent` | No Vibe completion-specific insertion in the inspected adapter | SDK `traceparent.py:56-60` only injects for its execute operation IDs. Configured tracing can add its own headers. |

Sources: [Vibe UA](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/utils/http.py#L517), [runtime headers](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_runtime.py#L2520), [affinity insertion](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_runtime_config.py#L614), [affinity identity](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_unified_harness_backend_adapter.py#L14772).

| JSON field | Sent or omitted | Condition |
|---|---|---|
| `model` | Sent | `route.model`. |
| `messages` | Sent | SDK-converted native messages. |
| `temperature` | Sent | `route.temperature`. |
| `stream` | `true` for normal ACP streaming | SDK `stream_async` default. |
| `reasoning_effort` | Conditional | `route.reasoning_setting(MISTRAL)` returns a value. |
| `top_p` | Conditional | `route.top_p != None`. |
| `max_tokens` | Conditional | `config.output_token_cap(route) != None`. |
| `metadata` | Sent for an attributed bound session | Adapter sends the supplied nonempty mapping. |
| `tools` | Conditional | Nonempty native SDK tool list. These are Vibe harness tools, not the caller's raw list. |
| `parallel_tool_calls` | `true` when `tools` is nonempty | Adapter explicitly sets it. |
| `stream_options.include_usage` | **Omitted** | The inspected Mistral adapter and locked SDK request model have no such field. Native Mistral streams supply usage without that OpenAI extension. |
| `stop`, `random_seed`, `response_format`, `tool_choice` | Omitted | The adapter does not set them. SDK absent/`None` defaults serialize away. |
| `presence_penalty`, `frequency_penalty`, `min_tokens`, `repetition_penalty`, `top_k` | Omitted | The adapter does not set them. |
| `logprobs`, `top_logprobs`, `prompt_logprobs`, `top_prompt_logprobs`, `n`, `prediction` | Omitted | The adapter does not set them. |
| `prompt_mode`, `guardrails`, `prompt_cache_key`, `service_tier`, `safe_prompt` | Omitted | The adapter does not set them. |

The top-level list above exhausts fields in the locked SDK `ChatCompletionStreamRequest` model.
Source: [adapter kwargs:172-191](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py#L172). SDK `models/chatcompletionstreamrequest.py:147-305` defines all fields and their omission rules.

`metadata` contains these nonempty fields for a normal root ACP session:

- `call_source: "vibe_code"`, `host_kind: "local"`, and `call_type: "main_call"` on iteration zero.
- `session_id`, `os`, `arch`, `os_version`, and Vibe `version`.
- Launch context fields when available: `agent_entrypoint`, `agent_version`, `client_name`, `client_version`, and optional `terminal_emulator`.
- Current `message_id` when available.
- `parent_session_id` for a child session. A normal root omits it.
- `user_plan` only after its asynchronous account view supplies a value.

The builder excludes `None` values and converts metadata values to strings.
Main tool continuations and compaction both use `call_type: "secondary_call"`. Smart approval uses `"smart_approve"`.
Disabling telemetry sending does not remove this completion-attribution callback.
Sources: [request metadata:65-88](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/core/telemetry/build_metadata.py#L65), [metadata defaults:118-122](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/core/telemetry/types.py#L118), [attribution:34-84](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_completion_attribution.py#L34).

Hostname checks exist in credential selection and OIDC destination policy. They do not gate this attribution.
An explicit API-key environment variable keeps the managed worker on its dummy-key route.
Sources: [active credential:585-604](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_runtime.py#L585), [OIDC selection:2774-2783](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_unified_harness_backend_adapter.py#L2774).

### 1.2 Egress request and response pipeline

1. Listen on `net.Listen("tcp", "127.0.0.1:0")`.
2. Serve only explicit egress and control paths. Reject `CONNECT`, arbitrary paths, and unexpected methods.
3. Authenticate the worker Bearer token with constant-time comparison. Resolve its worker generation before body ownership lookup.
4. Read a bounded JSON body. Reject duplicate ownership fields and malformed metadata.
5. Parse `metadata.session_id`. Resolve `(workerGenerationID, harnessSessionID)` to an immutable active request binding.
6. Reject unowned completion requests. Never select a default account from an unknown session.
7. Classify native request shape before message splicing. Reject compaction or unknown utility calls through a typed bound-turn error.
8. Assemble the effective messages and caller sampling fields structurally. Validate their complete context and image budget.
9. Construct a new `http.Request` for the bound account's validated upstream URL. The incoming URL never chooses the external destination.
10. Preserve Vibe attribution and UA. Replace worker authorization with the selected account's real authorization.
11. Remove hop-by-hop headers, including names listed in `Connection`. Do not forward worker or MCP capability tokens.
12. Recalculate body length. Remove incoming `Host`, `Content-Length`, and incompatible `Content-Encoding` values.
13. Select `HTTPUpstreamProfileLongStream` on the request context. Call `HTTPUpstream.Do(req, proxyURL, accountID, concurrency)`.
14. Record each physical attempt before response conversion. Capture original status, safe headers, correlation ID, and raw usage.
15. For eligible pre-stream `402/2304`, close the first body. Retry once inside egress with only `metadata.call_source` removed.
16. Copy safe response headers and final status. Stream SSE bytes to the child and flush after each completed frame.
17. Propagate cancellation from the downstream turn to the outgoing request. Close every outgoing response body on every exit.

Use `Accept-Encoding: identity` on the outgoing SSE request when possible.
If the transport already decompresses the body, remove stale encoding and length headers.
If an upstream still sends compressed bytes, decode them before SSE observation and streaming, then remove those headers.
Do not forward compressed bytes under a JSON/SSE parser that expects cleartext.
Bound SSE frame size while retaining frame ordering and immediate flush behavior.

`service.HTTPUpstream` exposes `Do` and `DoWithTLS`. It does not accept a stream-profile argument.
Use the existing context-based profile selector, then call the existing interface.
The low-level package must accept a matching narrow interface or adapter. It must not import `internal/service`.
Sources: [HTTPUpstream:11-24](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/http_upstream_port.go#L11), [transport profiles](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/repository/http_upstream.go#L1072), [tracked response body](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/repository/http_upstream.go#L202).

Managed config uses another origin setting. `_org_config_service.py:137-149` resolves `vibe_base_url` independently.
Its HTTP operation is `GET {vibe_base_url}/api/v1/code/managed-config`.
Serve an explicit local unavailable response. Never attach a real default account to an unowned control GET.
Sources: [org config key](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_org_config_service.py#L137), [managed config request](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/core/config/admin_config.py#L68), [base resolution](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/core/config/_vibe_base_url.py#L13).

## 2A. Choose structured marker replacement with Go-owned effective-input checks

The existing zero-caller-prompt-file requirement favors the static per-worker marker.
Reference-counted `0600` prompt files give native budgeting the actual caller system text, but violate that requirement.
They also add file lifecycle, per-session profile discovery, and edge-whitespace loss.
They do not solve history undercount when Go still splices history after native budgeting.

Use a 256-bit CSPRNG per-worker sentinel. Store one nonempty static prompt file per worker.
Restrict replacement to the decoded first system content string. Never search caller history or tool results for a marker.
Preserve the generic harness instructions, programmatic tool guidance, and connector inventory around that string.
Keep the caller instructions, normalized history, tool catalog, and selected sampling values immutable throughout the bound request.

### 2A.1 Native prompt composition and internal use

The custom profile's `system_prompt_id` loads a text file and strips its edge whitespace.
The profile prompt replaces Vibe product and surface behavior through the runtime's `base` argument.
Other enabled runtime features can append shell, project, worktree, or orchestration instructions.
The private worker configuration must disable the unrelated features.
Sources: [prompt loader:76-104](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/core/prompts/__init__.py#L76), [base composition:422-478](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_runtime.py#L422), [runtime base:2299-2326](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_runtime.py#L2299).

Rust composes the first system message in this order:

```text
generic harness guidance
programmatic tool-use guidance, when enabled
optional feature guidance and current-time guidance

## Use-case instructions

custom profile prompt containing the sentinel

capability and searchable connector catalogs
```

`programmatic_tool_calling/prompt.rs` defines templates. `prompt/system.rs` determines their placement.
The generic harness remains even when the caller system is empty.
Sources: [system order:60-92](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/core/src/core/prompt/system.rs#L60), [programmatic templates](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/core/src/core/features/programmatic_tool_calling/prompt.rs#L6).

The runtime stores and estimates the generated system message internally.
`state.rs:223-238` creates `Message::system_text` and inserts it as the first context message.
The worker knows the sentinel, while Go owns the caller value. Native persistence therefore records its own generated sentinel prompt.
This architecture must not expose worker session logs, child stderr, diagnostic dumps, or native file tools to the caller.
Source: [system context insertion](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/core/src/core/state.rs#L223).

The normal generated system content is a JSON string in this pinned path.
`_message_payload` treats system and user messages alike. `_content` returns a string unless native image blocks exist.
Thus, the adapter's general API can produce a content-part array. The generated text-only system takes the string path.
Accept only the pinned expected system string. Return an explicit compatibility error if an upgrade changes that shape.
Sources: [message conversion:568-575](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py#L568), [content conversion:649-670](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py#L649).

### 2A.2 First-turn native undercount is real

The native estimator serializes its own projected messages and tools. It estimates `ceil(JSONBytes / 4)` plus image cost.
The worker has neither the expanded caller system nor the spliced history at that point.
A 32-byte marker expanded to 50 KiB adds about 12,792 estimated tokens for unescaped ASCII alone: `(51,200 - 32) / 4`.
Actual tokenizer counts depend on the text and model. This arithmetic illustrates the estimator gap, not the provider token count.
Source: [model_input_budget.rs:12-26,98-105](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/core/src/core/model_input_budget.rs#L12).

`record_reply_size` learns a correction only after the provider reports positive input usage.
The source marks the exact-request-token hook as unused because no Runtime counts requests yet.
Therefore, the current static-marker architecture cannot make native first-turn undercount impossible.
Source: [request_size.rs:48-92](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/core/src/core/features/compaction/request_size.rs#L48).

Go must validate the complete effective input before every external attempt.
The input includes expanded system text, caller history, native in-turn suffix, native tool definitions, images, and output allowance.
Use a verified tokenizer or a stated conservative model-specific policy. Do not label a bytes/4 estimate as exact admission.
Upstream can still reject a request if its tokenizer or hidden model framing differs. Map that response to a context error.

### 2A.3 Compaction has two wire forms

In-context compaction retains the generated system and appends an injected user compaction instruction.
Its text starts `CRITICAL: Respond with text only.` and names `CONTEXT CHECKPOINT COMPACTION`.
Checking only `messages[0]` will miss this form.
Source: [context.rs:32-83](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/core/src/core/features/compaction/context.rs#L32).

Standalone compaction uses a dedicated summarizer system and a user message with `<conversation_transcript>`.
It removes the agent's original generated system from the summarized transcript.
Source: [standalone.rs:20-47,102-120](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/core/src/core/features/compaction/standalone.rs#L20).

The first summary request uses in-context mode when native history contains an assistant reply. Otherwise, it uses standalone mode.
A failed in-context attempt can also switch to standalone mode.
Source: [projection.rs:136-158,221-222](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/core/src/core/features/compaction/projection.rs#L136).

Prefer a strict accepted-shape contract over permissive text detection:

- First agent request: expected system sentinel, one user `Continue` trigger, `main_call`, and allowed native tools.
- Intrinsic continuation: same native prefix, verified new assistant/tool suffix, and `secondary_call`.
- Compaction: either known compaction form. Set `ErrCompactionRequired` on the bound turn and return local HTTP 400.
- Any other shape: set a compatibility error and reject before external forwarding.

Use downstream code `context_length_exceeded` for the compaction guard.
Abort the request-local turn and run normal cleanup. Do not set account cooldown or invoke account failover.
Do not fabricate a successful summary. A successful summary can rewrite native history and conceal a broken splice contract.

### 2A.4 Safety properties and limits

| Failure | Concrete control | Supported conclusion |
|---|---|---|
| JSON corruption from quotes, backslashes, or Unicode | Decode system as Go string. Replace once. Encode through `encoding/json`. Preserve other fields as `json.RawMessage`. | Caller text cannot break JSON syntax through this replacement. |
| User/tool/result spoofing of the replacement location | Inspect only generated `messages[0]` before adding caller history. Require its role and exactly one sentinel occurrence. | Later caller history cannot cause marker replacement. |
| Accidental sentinel collision | 32 random bytes encoded as hex. Require one occurrence in the expected native system shape. | Collision probability is negligible, not mathematically zero. A repeated occurrence fails closed. |
| Recursive substitution | Perform one replacement on the native string before caller insertion. | A marker-like caller string is data and does not trigger another replacement. |
| Upstream model learns the real sentinel | Remove it from the only expected system location before forwarding. Reject malformed native shapes. | The expected model request has no worker sentinel. Worker diagnostic or tool exposure remains a separate boundary. |
| LLM prompt injection | Keep instructions at the intended system role. Restrict tools and permission callbacks. Keep authorization outside model-controlled content. | Message assembly does not prove that an LLM obeys instructions or resists every injection. |
| Native token undercount | Go admits the assembled effective input before every physical attempt. | Native undercount remains. Go owns prevention of avoidable over-budget external requests. |
| Native files contain caller plaintext | Do not send caller text or images over ACP. Splice them only at Go egress. Disable local tools and remove session stores after close. | Caller prompts do not enter native prompt files. Model output and native tool schemas can still enter native session files. |

`0600` files only restrict file access. They do not stop an allowed native tool from reading their content.
Native prompt files also strip edge whitespace and cannot represent an exactly empty custom prompt without fallback.
Sources: [prompt loader](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/core/prompts/__init__.py#L76), [base fallback](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_runtime.py#L439).

### 2A.5 Concrete structural assembly

Keep the native trigger separate from authoritative caller history:

```go
type nativeSystemMessage struct {
    Role    string          `json:"role"`
    Content json.RawMessage `json:"content"`
}

func replaceSystem(raw json.RawMessage, marker, callerSystem string) (json.RawMessage, error) {
    var msg map[string]json.RawMessage
    if err := json.Unmarshal(raw, &msg); err != nil { return nil, err }
    var role, content string
    if err := json.Unmarshal(msg["role"], &role); err != nil || role != "system" {
        return nil, ErrNativeRequestShape
    }
    if err := json.Unmarshal(msg["content"], &content); err != nil {
        return nil, ErrNativeRequestShape
    }
    if strings.Count(content, marker) != 1 { return nil, ErrNativeRequestShape }
    content = strings.Replace(content, marker, callerSystem, 1)
    encoded, err := json.Marshal(content)
    if err != nil { return nil, err }
    msg["content"] = encoded
    return json.Marshal(msg)
}
```

Decode the top-level request into `map[string]json.RawMessage` and its `messages` into `[]json.RawMessage`.
Reject duplicate top-level or ownership keys with a token-level decoder before that map decode.
Map decoding alone silently accepts duplicate keys.

Build the new message array once:

```text
first attempt = [native system with caller section] + immutable normalized caller history
continuation  = [native system with caller section] + immutable normalized caller history + verified native in-turn suffix
```

For the first call, validate the native prefix `[system, user("Continue")]`.
For continuations, compare the expected native prefix and retain only new assistant/tool messages after that trigger.
Do not search text for an apparent trigger. Validate roles and structural position.
Do not splice into either compaction form.
Serialize the array with one pre-sized buffer that copies already validated raw message bytes and explicit commas.
Then update the top-level `messages` value structurally.
This avoids decoding and re-encoding all caller content while preserving valid JSON and exact retained user text.

## 3. ACP slash commands exist, but a constant trigger removes the problem

`AcpAgent.prompt` projects the full prompt and then calls the ACP command controller before it starts a model turn.
The controller trims whitespace, splits on whitespace once, strips the first slash, and lowercases the command name.
It dispatches only an exact registered command. Unknown slash names return `None` and enter the ordinary model path.
Sources: [agent.py:950-992](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/acp/agent.py#L950), [controller.py:120-159](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/acp/commands/controller.py#L120).

Registered ACP commands are `help`, `compact`, `reload`, `log`, `mcp`, `proxy-setup`, `retry`, `leanstall`, `unleanstall`, `data-retention`, and `usage`.
**`clear` is not an ACP command in this version.** Do not infer ACP behavior from a TUI command list.
Source: [registry.py:51-115](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/acp/commands/registry.py#L51).

`project_prompt` puts automatic text blocks after manually typed blocks and joins their text with two newlines.
Therefore, command recognition applies to the first token of the combined projected text, not necessarily literal `prompt[0]`.
T3-compatible clients can also convert a known `$skill` to `/skill` before projection.
Sources: [content.py:41-92](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/acp/content.py#L41), [dollar skill conversion:87-109](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/acp/commands/controller.py#L87).

A local completion in about 0.64 ms is consistent with an exact registered command returning without a model call.
Its timing alone cannot identify which command ran. Correlate B3's input and outbound-call count with the dispatch source.
The provided prior scale report confirms a `/reload` probe with zero inference calls, but reports 53.028 ms for that separate probe.
Do not reuse that observation as the B3 measurement.

### 3.1 DSH fresh and reused sessions differ

`dsh-mistral-pool/lib/acp-runtime.js` has 2,276 lines at the pinned commit.
There is no `buildTurnPrompt` function. The relevant functions are `toPromptBlocks`, `buildReplayPrompt`, and `#startPrompt`.

| DSH path | Prompt array construction | Sole `/help` | Sole `/clear` |
|---|---|---|---|
| New/rebuilt session | First text block contains `<dsh_context>` plus optional `<dsh_history>`. Raw latest user blocks follow it. | The combined text starts with `<dsh_context>`, so no local help dispatch. The LLM receives `/help` inside the prompt. | Goes to the LLM. |
| Compatible reused session | `toPromptBlocks` sends raw new user text blocks directly. | Local ACP help command. | Goes to the LLM because ACP does not register clear. |

DSH wraps old history in `<user>`, `<assistant>`, `<tool_call>`, `<tool_result>`, `<harness_notice>`, or `<system_update>` tags.
Its current user blocks remain raw. `sanitizeTranscript` escapes only the DSH context/history delimiters, not slash characters.
Sources: [transcript rendering:855-946](https://github.com/lili-luo/dsh-plugin-bundle/blob/e809291bd4fe28500a02361a8f484a17bec04b00/dsh-mistral-pool/lib/acp-runtime.js#L855), [current blocks and replay:962-1029](https://github.com/lili-luo/dsh-plugin-bundle/blob/e809291bd4fe28500a02361a8f484a17bec04b00/dsh-mistral-pool/lib/acp-runtime.js#L962), [path selection:1592-1612](https://github.com/lili-luo/dsh-plugin-bundle/blob/e809291bd4fe28500a02361a8f484a17bec04b00/dsh-mistral-pool/lib/acp-runtime.js#L1592), [reused plan:1712-1730](https://github.com/lili-luo/dsh-plugin-bundle/blob/e809291bd4fe28500a02361a8f484a17bec04b00/dsh-mistral-pool/lib/acp-runtime.js#L1712).

`#startPrompt` sends those blocks unchanged in `session/prompt`.
DSH does not restore native roles through Go egress. Its text framing serves its own transcript architecture.
Source: [ACP submission:1992-2013](https://github.com/lili-luo/dsh-plugin-bundle/blob/e809291bd4fe28500a02361a8f484a17bec04b00/dsh-mistral-pool/lib/acp-runtime.js#L1992).

### 3.2 Sub2API should send only a constant ACP trigger

Use this request after the egress lease binds:

```json
{"method":"session/prompt","params":{"sessionId":"<native-id>","prompt":[{"type":"text","text":"Continue"}]}}
```

The trigger starts an authentic ACP model turn. It does not carry caller instructions, user history, images, or tool results.
Go replaces the native trigger region with the normalized caller history before the request leaves loopback.
The upstream model therefore receives the retained caller user message `/help` exactly, without `User input:` framing.
Native slash dispatch never sees that caller text.

Remove the planned `User input:\n...` wrapping and all slash-specific escaping from this architecture.
Keep the caller content byte values intact through the defined normalization and image-pruning policy.
Do not call the entire normalized request byte-identical when normalization changes roles, tool IDs, or historical tool representation.


# Q2B and Q6B. Audit, Ops, usage, and service integration

Baseline: `Wei-Shaw/sub2api@4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5` (`v0.2.27`).

## 1. Source conclusions

Sub2API does not keep a full inference input/output transcript in Ops or `UsageLog`.
Its prompt audit snapshots client-controlled input before upstream conversion.
Its Ops error middleware records downstream errors and explicit upstream error attempts.
Its usage service records token counts, models, timing, endpoints, and billing fields.
These three records have different meanings. Egress must not replace the audit input with `Continue`.

| Record | Actual source and behavior |
| --- | --- |
| Chat input audit | [`handler/openai_chat_completions.go:105–111`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/handler/openai_chat_completions.go#L105) calls `checkSecurityAudit` before scheduling or protocol conversion. |
| Responses input audit | [`handler/openai_gateway_handler.go:562`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/handler/openai_gateway_handler.go#L562) uses the Responses protocol and original handler body. |
| Messages input audit | [`handler/openai_gateway_handler.go:1262–1267`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/handler/openai_gateway_handler.go#L1262) uses the Anthropic protocol and original handler body. |
| Audit request | [`handler/security_audit_helper.go:78–139,173–189`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/handler/security_audit_helper.go#L78) builds moderation input, then passes the same body into `securityaudit.Request`. |
| Audit extraction | [`securityaudit/prompt_snapshot.go:43–81,198–234`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/securityaudit/prompt_snapshot.go#L43) parses JSON, extracts message/instruction text, puts the latest user first, and computes its prompt hash. Preview cap is 96 runes. Full prompt cap is 65,536 runes. |
| Audit coverage | `prompt_snapshot.go:83–121` selects each protocol. `:198–234` includes user, system, developer, assistant, and tool text. This is a text snapshot, not exact JSON or a response transcript. Tool schemas and every arbitrary request field are not an exact wire archive. |
| Legacy moderation | [`handler/content_moderation_helper.go:88–121`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/handler/content_moderation_helper.go#L88) keeps the inbound endpoint, public model, provider, user identity, and handler body. Account moderation can defer until selection. |
| Ops selected account | [`handler/ops_error_logger.go:442–483`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/handler/ops_error_logger.go#L442) stores public model, stream/type, account ID, platform, and context dimensions. Selecting another account clears the old upstream model. |
| Ops error attempts | [`service/ops_upstream_context.go:424–479`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/ops_upstream_context.go#L424) defines status, request ID, safe URL, response error body, message/detail, proxy ID/name, and variable-derived override headers. It has no upstream request-body field. |
| Ops output capture | [`handler/ops_error_logger.go:1072–1136,1198–1254`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/handler/ops_error_logger.go#L1072) captures downstream `>=400` output and terminal SSE failures. A recovered upstream failure can create a 2xx provider-health record. It does not archive every successful SSE chunk. |
| Ops bounds | [`service/ops_service.go:514–566,585–648`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/ops_service.go#L514) sanitizes storage fields. Newest 16 attempts keep bodies. Event cap is 256. Serialized queue cap is 512 KiB. |
| Ops success drilldown | [`service/ops_request_details.go:15–43`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/ops_request_details.go#L15) combines usage/error records and explicitly excludes full successful request bodies. Other Ops dashboard/metrics/realtime owners consume aggregates or these records. |
| Admin operation audit | [`server/middleware/audit_log.go:15–16,164–168`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/server/middleware/audit_log.go#L15) is a management operation audit. It is separate from inference prompt auditing. Gateway registration uses Ops middleware at `server/routes/gateway.go:50`. |

### Native forwarding and usage

[`service/openai_gateway_cc_pipeline.go:204–278`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/openai_gateway_cc_pipeline.go#L204) builds CC requests and sets the actual endpoint.
It sets `Content-Type`, Bearer authentication, stream-specific `Accept`, allowed client headers, provider headers, and account overrides.
It chooses the account proxy and calls `doOpenAIUpstream`.
The helper does not record the final request body, every response header, or successful response bytes.
[`openai_plugin_transport.go:11–20`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/openai_plugin_transport.go#L11) dispatches through existing OpenAI OAuth plugins only when applicable.
Otherwise it calls the existing `HTTPUpstream.Do`.

[`openai_gateway_cc_pipeline.go:112–168`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/openai_gateway_cc_pipeline.go#L112) records a failover error attempt.
Its ID lookup only reads `x-request-id`. Error detail depends on `LogUpstreamErrorBody`.
Mistral needs its own request-ID lookup before generic error processing.

[`openai_gateway_cc_pipeline.go:282–400`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/openai_gateway_cc_pipeline.go#L282) parses successful converted CC output.
It observes the reported model before conversion, retains latest usage rather than summing repeated usage chunks, and measures TTFT.
The converted scanner requires content/reasoning/tool output before TTFT.
The raw scanner uses the first non-usage-only payload, including a role-only payload at `openai_gateway_chat_completions_raw.go:379–382`.
Use the physical ledger to give Mistral one consistent semantic TTFT definition.

[`openai_gateway_chat_completions_raw.go:335–451`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/openai_gateway_chat_completions_raw.go#L335) preserves partial usage after committed stream truncation.
Its client-disconnect path drains the upstream for billing.
[`openai_gateway_responses_chat_fallback.go:232–280`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/openai_gateway_responses_chat_fallback.go#L232) does the same for Responses conversion.
[`openai_gateway_messages_chat_fallback.go:213–260`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/openai_gateway_messages_chat_fallback.go#L213) continues conversion after disconnect and preserves partial usage on errors.

[`OpenAIForwardResult`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/openai_gateway_service.go#L241) already has the required basic fields.
Use `RequestID`, cloned `UpstreamHeaders`, `Usage`, public `Model`, sent `UpstreamModel`, reported `UpstreamResponseModel`, actual `UpstreamEndpoint`, `Duration`, and `FirstTokenMs`.
`OpenAIUsage` at `:224–238` has total input, output, cached read, and cache creation counts.
It has no unknown/missing-usage state.

[`RecordUsage`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/openai_gateway_usage.go#L176) resolves billing ownership and splits cached tokens into mutually exclusive buckets.
Its `:201–204` and `:392–425` persist counts and routing fields. It does not persist response text.
Its `:349` uses the existing billing request-ID resolver.
[`upstream_request_id.go:22–61`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/upstream_request_id.go#L22) deliberately records `UsageLog.UpstreamRequestID` only through an account-configured header name.
Keep that operator contract. `ForwardResult.RequestID` can still use Mistral's known response headers.

Handler latency and accounting owners remain in place:

- Chat: `openai_chat_completions.go:251–325`. The account slot releases at `:260–264` before the usage task.
- Responses: `openai_gateway_handler.go:815–895`. The forward call is at `:830`.
- Messages: `openai_gateway_handler.go:1420–1498`. The forward call is at `:1433`.
- [`submitOpenAIUsageRecordTask:3618–3625`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/handler/openai_gateway_handler.go#L3618) makes media/search/audio tasks mandatory. Plain text uses the configured overflow policy.
- `submitMandatoryUsageRecordTask:3628–3651` falls back to bounded synchronous execution when submission drops.
- [`usage_record_worker_pool.go:153–193`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/usage_record_worker_pool.go#L153) permits drop/sample/sync overflow behavior. Plain text billing is not unconditionally lossless today.

## 2. Gaps and selected correction

| Gap | Required correction |
| --- | --- |
| ACP bypasses native send/response observation | Return a normalized synthetic `*http.Response` from the existing CC send hook. Reuse all three native readers/converters. |
| Native Ops sees no Go Egress attempts | Convert immutable `AttemptObservation` entries into native `OpsUpstreamErrorEvent` values on the service owner goroutine. Keep real status, ID, safe URL, proxy attribution, classification, and latency. |
| Dummy trigger could replace audit input | Keep existing handler audit calls unchanged. `Continue` is runtime transport input only. |
| Effective upstream body differs from audit body | Keep exact bytes only in the live egress request scope. Record safe body byte count and transformation flags in the attempt ledger. Current Ops has no payload archive. |
| Full successful input/output logging requested implicitly | Existing behavior cannot provide it. A new payload archive needs an explicit retention/access design and contradicts the current no-full-payload logging guideline. |
| Worker errors lose raw provider codes | Classify the bounded provider error body in Go before ACP translates it. Keep numeric status/subcode separately from public error text. |
| Missing Mistral request ID | Use first nonempty `x-request-id`, `x-kong-request-id`, `mistral-correlation-id`, then JSON completion ID. Preserve configured usage-header behavior. |
| ACP notifications duplicate usage | Bill each physical outbound attempt once. Keep the latest provider usage per attempt. Do not add ACP cumulative notifications. |
| Repeated internal calls have different model rates | Pin utility models to `active`. If a later runtime supports different models, bill separate model records instead of one aggregate. |
| Missing usage looks like zero | Track `UsageKnown` and `UsageComplete` in the ledger. Surface an incomplete-usage error with the known partial result. Do not invent zero usage. |
| Tool response returns before ledger settles | Freeze the MCP batch, then seal all started inference attempts before publishing terminal usage. Reaper cleanup can continue later. No reaper may mutate a submitted result. |
| Account failover loses earlier billable work | A provider attempt with known usage returns a partial result and terminal error. Record it before another account attempt. Ordinary preflight/402 failures have no usage. |
| Text usage can drop | Add `MustRecordUsage bool` to `OpenAIForwardResult`. Set it for Mistral ledger results. Include it in the native mandatory-task predicate. |
| Gin context survives into reaper | Snapshot IDs and observer input. Detach cancellation ownership. Never retain Gin, the writer, or the account release callback after return. |
| Direct normalizer changes response byte count | Remove stale `Content-Length` and `Content-Encoding` after decoding or transformation. Keep actual transport-body closure and cancellation. |

### Privacy and log boundary

The project guideline prohibits keys, tokens, proxy authentication, full model payloads, and raw child stderr in application logs.
Native sanitizers do not establish a universal redaction guarantee.
[`sanitizeUpstreamErrorMessage`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/gemini_messages_compat_service.go#L1891) only masks selected query parameters.
[`sanitizeErrorBodyForStorage`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/service/ops_service.go#L1116) can retain non-JSON text after truncation.
[`logredact.RedactText`](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/util/logredact/redact.go#L82) explicitly gives a best-effort guarantee.

Use fixed diagnostic messages with safe numeric/error-code fields for Mistral stdout/stderr.
Do not pass raw provider bodies into application log messages, even when `LogUpstreamErrorBody` is true.
Before native Ops persistence, redact known credential values and sensitive JSON keys in bounded error bodies.
Unstructured child stderr must remain private. Parse approved fixed diagnostic categories and discard unknown text from application logs.
An 8 KiB tail is a bound, not a redaction guarantee. Redact before retention and do not expose the tail through errors.
Never log worker/MCP tokens, capability URLs, complete `http.Request`, `UpstreamTarget`, manifest secrets, environment, or proxy URLs.

## 3. Exact service definitions

### `internal/service/mistral.go`

```go
package service

import (
    "context"
    "errors"
    "net/url"
    "strings"
    "time"
)

type MistralAccountMode string
const (
    MistralModeVibeHTTP MistralAccountMode = "vibe_http"
    MistralModeVibeACP  MistralAccountMode = "vibe_acp"
    MistralModePayG     MistralAccountMode = "payg"
)
type MistralLane uint8
const (
    LaneUnavailable MistralLane = iota
    LaneVibeHTTP
    LaneVibeACP
    LaneAPIHTTP
)
type MistralPolicy struct {
    Mode MistralAccountMode
    AllowAPIFallback bool
    BaseURL string
    OfficialHost bool
}
type MistralModelSpec struct {
    ID string
    ContextTokens int
    MaxOutputTokens int
    Chat bool
    Responses bool
    Images bool
    Reasoning bool
    ReasoningEfforts []string
}
type MistralLaneState struct {
    Lane MistralLane
    VibeEligible bool
    APIEligible bool
    BlockedUntil time.Time
    Reason string
}

func (a *Account) IsMistral() bool
func ResolveMistralAccountPolicy(a *Account) (MistralPolicy, error)
func resolveMistralLaneState(a *Account, p MistralPolicy, now time.Time) MistralLaneState
func mistralModelSpec(model string) (MistralModelSpec, bool)
func isOfficialMistralHost(u *url.URL) bool
func withMistralRequestState(ctx context.Context, s *mistralRequestState) context.Context
```

Only service code reads `Account.Credentials` and `Account.Extra`.
Default missing mode to `vibe_http`. Reject malformed explicit mode at mutation/admission boundaries.
Require API-key account type. Validate base URLs through existing URL validation.
Match exact normalized official hosts. Do not use suffix matching for wallet attribution.
`vibe_acp` remains `LaneVibeACP` when only API fallback is eligible. The egress lane strips attribution in that case.
Custom hosts cannot establish official Vibe-wallet attribution.
An ACP account still uses ACP for a custom target. Its egress strips `call_source` under the custom-host rule.
Direct modes keep their existing HTTP route. Billing probes remain official-host only.

### `internal/service/mistral_http.go`

```go
package service

import (
    "bufio"
    "bytes"
    "context"
    "encoding/json"
    "errors"
    "io"
    "net/http"
    "strings"
    "sync"
    "sync/atomic"
    "github.com/gin-gonic/gin"
)

type mistralRetryBudget struct { used atomic.Bool }
type mistralRewriteState struct {
    ToolIDForward map[string]string
    ToolIDReverse map[string]string
    ToolNameReverse map[string]string
}
type mistralCCResponseNormalizer struct {
    source io.ReadCloser
    stream bool
    scanner *bufio.Scanner
    pending bytes.Buffer
    eventLines [][]byte
    seenToolChoice map[int]bool
    rewrite *mistralRewriteState
    maxEventBytes int
    maxJSONBytes int64
    eventBytes int
    eof bool
    terminalErr error
    closeOnce sync.Once
    closeErr error
}

func sanitizeMistralChatCompletionsPayload(body []byte, p MistralPolicy,
    lane MistralLane, model MistralModelSpec) ([]byte, *mistralRewriteState, error)
func newMistralCCResponseNormalizer(source io.ReadCloser, stream bool,
    rewrite *mistralRewriteState, maxEventBytes int, maxJSONBytes int64) io.ReadCloser
func (n *mistralCCResponseNormalizer) Read(p []byte) (int, error)
func (n *mistralCCResponseNormalizer) Close() error
func sanitizeMistralResponsesPayload(body []byte, p MistralPolicy,
    model MistralModelSpec) ([]byte, error)
func forwardMistralWithPreCommitFallback(ctx context.Context, c *gin.Context,
    account *Account, p MistralPolicy, initial MistralLane,
    replayable *http.Request, budget *mistralRetryBudget,
    send func(context.Context, MistralLane) (*http.Response, error)) (*http.Response, error)
```

The normalizer has one reader owner. `Close` can run concurrently and closes the original body once.
Bound JSON bodies and individual SSE events. Do not buffer the complete stream.
Keep `data` event boundaries, comments, final usage-only chunks, `[DONE]`, unknown fields, and read errors.
Decode with `map[string]json.RawMessage`. Change only supported content/thinking and tool finish fields.
Track tool calls by choice index, not a global flag. Preserve tool argument JSON bytes.
Do not use typed decode/re-encode to silently drop provider usage fields.
The normalizer reports malformed data as an error. It must not manufacture a successful terminal event.

The fallback helper makes one retry for a complete `402/2304` response, only before any downstream semantic output.
It closes the first response body after bounded parsing and before replay.
Rebuild the retry body from immutable bytes. Strip only `metadata.call_source`, preserving the session ID.
Use the same account and approved proxy. Do not fall back on unknown 402, 403, 429, or transport uncertainty.
Share the retry budget with native reset retry. ACP uses the same policy inside egress, never this direct HTTP branch.

### `internal/service/mistral_acp.go`

```go
package service

import (
    "context"
    "encoding/json"
    "errors"
    "io"
    "net/http"
    "sync"
    "sync/atomic"
    "time"
    "github.com/Wei-Shaw/sub2api/internal/pkg/mistralacp"
    "github.com/gin-gonic/gin"
)

type NormalizedACPRequest struct {
    RequestID string
    PublicModel string
    Model MistralModelSpec
    System string
    Messages []json.RawMessage
    Tools []mistralacp.ToolDefinition
    Parameters map[string]json.RawMessage
    Stream bool
    MaxOutputTokens int
    EffectiveInputEstimate int
    Rewrite *mistralRewriteState
}
type mistralRequestState struct {
    mu sync.Mutex
    attempts []mistralacp.AttemptObservation
    startedAt time.Time
    firstVisibleAt time.Time
    sealed bool
    usageKnown bool
    usageComplete bool
    finishOnce sync.Once
    retry mistralRetryBudget
    mustRecord atomic.Bool
}
type mistralACPBody struct {
    reader *io.PipeReader
    cancel context.CancelFunc
    done <-chan struct{}
    closeOnce sync.Once
    closeErr error
}

func normalizeMistralACPRequest(body []byte, model MistralModelSpec) (*NormalizedACPRequest, error)
func (s *OpenAIGatewayService) forwardViaMistralACP(ctx context.Context,
    c *gin.Context, account *Account, body []byte, stream bool) (*http.Response, error)
func (s *OpenAIGatewayService) finalizeMistralForward(c *gin.Context,
    account *Account, result **OpenAIForwardResult, err *error)
func (s *AccountTestService) testMistralACPConnection(c *gin.Context,
    account *Account, modelID, prompt string) error
func (b *mistralACPBody) Read(p []byte) (int, error)
func (b *mistralACPBody) Close() error
```

`NormalizedACPRequest` owns cloned immutable data. No caller buffer can change a bound lease.
Q6A defines `mistralacp` runtime types. The service maps this request into its `TurnRequest`.
`forwardViaMistralACP` returns a synthetic HTTP response, not a direct network bypass.
Its producer calls `Manager.RunTurn(ctx, lease, turnRequest, eventSink)`.
The event sink writes canonical CC SSE into `io.Pipe`. Existing native readers write to Gin.
For nonstream requests, the service collects bounded canonical CC output and returns JSON.
The producer never writes Gin or calls account release callbacks.

Use a fixed `Continue` runtime trigger. Go egress supplies the normalized caller messages.
Reject unsupported parameters and content before local capacity acquisition.
Run the complete post-splice budget check before every physical completion.
After MCP publication, abort pending execution and seal physical usage before the terminal usage event.
Close the synthetic body through cancellation and a bounded join. Reaper work owns a separate manager context.
No delayed worker or reaper can append an Ops event after `c.Next()` returns.

The finalizer copies the sealed ledger on the handler goroutine.
Set real IDs, headers, actual model/endpoint, physical usage totals, TTFT, and duration.
Append classified safe attempt errors through native Ops helpers.
Do not re-add usage emitted by ACP notifications or synthetic CC chunks.
Set `MustRecordUsage`. Preserve a nonnil partial result when known physical usage exists.
Do not return a retryable failover error after usage or downstream output makes replay unsafe.

### `internal/service/ratelimit_mistral.go`

```go
package service

import (
    "context"
    "encoding/json"
    "net/http"
    "strconv"
    "strings"
    "time"
)

type MistralUpstreamErrorClass uint8
const (
    MistralErrorUnknown MistralUpstreamErrorClass = iota
    MistralErrorVibeBudget
    MistralErrorAPIBudget
    MistralErrorBothWallets
    MistralErrorOverage
    MistralErrorOrganization
    MistralErrorRate
    MistralErrorCapacity
    MistralErrorAuth
    MistralErrorRequest
)
type MistralUpstreamError struct {
    Class MistralUpstreamErrorClass
    HTTPStatus int
    ProviderCode int
    RetryAfter time.Duration
    Scope string
}

func classifyMistralUpstreamError(status int, headers http.Header,
    body []byte) MistralUpstreamError
func (s *RateLimitService) handleMistralUpstreamError(ctx context.Context,
    account *Account, classified MistralUpstreamError, model string) (handled, shouldDisable bool)
```

Parse only structural error-code locations. Accept numeric and numeric-string codes.
Do not search user-echoed message text for numeric codes.
The pinned Vibe Python/Rust source contains none of the proposed 2300-series mappings.
The official error glossary independently verifies the numeric table below.
Unknown 402 is temporary and never permanently disables the account.
Persist wallet cooldowns through existing `AccountRepository.SetModelRateLimit`.
That interface already exists at `account_service.go:104`.
Reuse `setAccountModelRateLimitSnapshot` only after a successful persistent write, or roll back local state on failure.
Keep reasons fixed and credential-free. Keep budget-probe visibility failures outside inference cooldown classification.

Wallet eligibility is `vibeEligible || (allowAPIFallback && apiEligible)` for Vibe modes.
PayG requires API eligibility. Organization/payment holds block both wallets.
Do not append both wallet keys to `modelRateLimitKeysForRequest`.
The existing loop rejects when any returned key is active, which would turn OR into AND.
Intercept Mistral in both `isModelRateLimitedWithContext` and `GetModelRateLimitRemainingTimeWithContext`.
When either permitted wallet is ready, return eligible and remaining time zero.
When both are blocked, return the earliest permitted unlock time, subject to shared holds.

## 4. Precise upstream hook changes

### Keep native entry signatures

```go
func (s *OpenAIGatewayService) Forward(ctx context.Context, c *gin.Context,
    account *Account, body []byte) (*OpenAIForwardResult, error)
func (s *OpenAIGatewayService) ForwardAsChatCompletions(ctx context.Context,
    c *gin.Context, account *Account, body []byte, promptCacheKey string,
    defaultMappedModel string) (*OpenAIForwardResult, error)
func (s *OpenAIGatewayService) ForwardAsAnthropic(ctx context.Context,
    c *gin.Context, account *Account, body []byte, promptCacheKey string,
    defaultMappedModel string) (*OpenAIForwardResult, error)
func (s *OpenAIGatewayService) sendCCUpstreamRequest(ctx context.Context,
    c *gin.Context, account *Account, targetURL string, body []byte, stream bool,
    bearerToken string, userAgent string, grokCacheIdentity string) (*http.Response, error)
```

Sources: `openai_gateway_forward.go:22`, `openai_gateway_chat_completions.go:90`, `openai_gateway_messages.go:28`, `openai_gateway_cc_pipeline.go:204`.
Name the return values internally for finalization. This does not change the Go function type.
Only Mistral paths install the ledger/finalizer. Existing providers retain their paths.

### Shared CC send at `openai_gateway_cc_pipeline.go:219–223,274–278`

```diff
 body = ensureGeminiChatThoughtSignatures(account, body)
+if account.IsMistral() {
+    p, err := ResolveMistralAccountPolicy(account)
+    if err != nil { return nil, err }
+    lane := resolveMistralLaneState(account, p, time.Now())
+    if lane.Lane == LaneVibeACP {
+        return s.forwardViaMistralACP(ctx, c, account, body, stream)
+    }
+    return s.sendMistralHTTPChat(ctx, c, account, p, lane.Lane,
+        targetURL, body, stream, bearerToken, userAgent)
+}
 upstreamCtx, releaseUpstreamCtx := detachUpstreamContext(ctx)
```

`sendMistralHTTPChat` is a private helper in `mistral_http.go` with the shown typed arguments and `(*http.Response,error)` result.
It reuses the native HTTP header/proxy construction and pure sanitizers.
Factor the common native construction into a private helper to avoid copying it.
After a successful Mistral response, wrap the body once with `newMistralCCResponseNormalizer`.
All three existing CC call sites stay unchanged: raw `:216`, Responses fallback `:144`, Messages fallback `:134`.
Raw usage injection already occurs at `openai_gateway_chat_completions_raw.go:167`.
Direct normalized response wrappers observe physical usage before any client model rewrite.

### Protocol routing and native Responses

Add a Mistral check to `shouldForwardOpenAIResponsesViaRawChatCompletions` at `openai_gateway_forward.go:1408`.
Both Vibe modes always return true. Only PayG can use verified native Responses.
The existing profile table must expose CC only for `vibe_acp` and `vibe_http`.
Keep ACP `Forward` on `forwardResponsesViaRawChatCompletions` before any native `/responses` request.
Messages uses the existing CC conversion branch at `openai_gateway_messages.go:76–83`.
Chat uses its existing raw CC route at `openai_gateway_chat_completions.go:168–180`.

Before constructing native PayG Responses at `openai_gateway_forward.go:1468–1470`, call `sanitizeMistralResponsesPayload`.
Reject unresolved `previous_response_id`. Set `store:false`. Strip `metadata.call_source`.
Do not silently apply DeepSeek's reference deletion rule to Mistral.
Apply the same sanitizer in `openai_gateway_passthrough.go:577–578` if that path can serve Mistral PayG.
Alternatively gate Mistral out of passthrough and document the selected sole builder.

### Shared per-request retry token

`openAIUpstreamResetRetryAllowed` at `openai_upstream_connection_reset.go:112–134` checks `req.Context().Value(openAIUpstreamRetryKey{})` for a shared `*atomic.Bool` token before returning `true` (with zero uncalled `openAIUpstreamReplayAllowed` wrapper):
- Both upstream connection-reset retry and Mistral pre-commit `402/2304` wallet fallback consume the same `*atomic.Bool` token via `CompareAndSwap(false, true)`.
- Egress receives a commit-state snapshot/control object from the service. It never accesses Gin directly.

### Admin connection tests

Exact existing entry: `TestAccountConnection(c *gin.Context, accountID int64, modelID string, prompt string, mode string, opts ...AccountTestOptions) error` at `account_test_service.go:364`.
Insert Mistral dispatch before `RoutesProtocolByInbound` at `:392`.
Use existing `s.openaiGatewayService`, declared at `:154`, and `SetOpenAIGatewayService` at `:174–178`.
The capitalization in prior planning text, `s.openAIGatewayService`, does not match source.
Use a test event sink that converts canonical output to existing `TestEvent` values.
The helper uses the same gateway runtime/normalizer and leaves no direct HTTP bypass for ACP.
Keep admin test event rendering separate from normal billing handlers.
Generic test code at `:2171` directly calls `DoWithTLS` and therefore needs this explicit dispatch.
No Wire constructor change is needed.

### Shutdown and mandatory usage

Add manager fields to `OpenAIGatewayService`:

```go
mistralMu sync.Mutex
mistralManager *mistralacp.Manager
mistralClosed bool
mistralInit chan struct{}
mistralInitErr error
mistralCancel context.CancelFunc
```

Use the mutex for lazy creation and shutdown exclusion. Never hold it across process, disk, or HTTP operations.
Add manager closure to existing `CloseOpenAIWSPool()` at `openai_gateway_service.go:715–724`.
Set the closed flag before shutdown. Prevent lazy creation after close.
Use a bounded shutdown context and report only fixed error categories.

```diff
 type OpenAIForwardResult struct {
+    MustRecordUsage bool
     RequestID string
 }
-if result != nil && (result.ImageCount > 0 || ... ) {
+if result != nil && (result.MustRecordUsage || result.ImageCount > 0 || ... ) {
     h.submitMandatoryUsageRecordTask(parent, task)
 }
```

The ellipsis represents the unchanged media/search/audio predicate at `openai_gateway_handler.go:3620–3621`.
No new billing queue is required.

### Speculative setup and acceptance limit

All three handlers audit input before the account selection loop.
They cannot know an account-specific `account_mode` until selection unless the group restricts every candidate to ACP.
Use pure normalization before the loop only when provider/model ownership is known.
Start `AcquireSpeculativeSession` before selection only with a proven homogeneous ACP route.
Otherwise start it immediately after selecting an ACP account, while account-slot acquisition proceeds.
Cancel an unused speculative lease when selection, moderation, balance, or slot acquisition rejects the request.
Do not allocate sessions for every mixed-mode candidate or silently consume worker capacity for a direct HTTP route.

## 5. Decisive future checks

Use existing native gateway tests with a scripted runtime transport.
Cover all three protocols, stream and JSON, multiple internal attempts, tool batches, and client disconnect.
Assert that downstream audit input remains original and that no `Continue` trigger reaches the effective provider history.
Assert exact physical usage totals, cached read counts, missing-usage errors, Mistral IDs, semantic TTFT, and reported model attribution.
Assert that repeated usage chunks never double bill.
Assert no replay after commitment or billable partial execution.
Assert one shared retry token across reset and 402 wallet fallback.
Assert mandatory text-usage fallback when the native queue is full.
Use synthetic keys and secret canaries to check application logs, Ops error fields, child diagnostics, and capability URL handling.
This investigation did not compile or execute the proposed Go code.


# Q5 and Q6C. Billing, quota persistence, and frontend code

## Confirmed source results

The official API reference documents both endpoints under **Beta Billing**.
Both use `GET https://api.mistral.ai/v1/billing/{budget,subscription}`.
The budget endpoint requires `see_org_inference_usage`.
The documentation shows `DashboardContextAuth` and `Authorization: Bearer` in its curl examples.
The official Vibe API-key client uses Bearer authentication.
It does not implement an `x-api-key` retry.

Sources:

- [Official Beta Billing reference](https://docs.mistral.ai/api/endpoint/beta/billing).
- [Official plain reference](https://docs.mistral.ai/llms/api/endpoint/beta/billing/llms.txt).
- [Pinned Vibe billing client, lines 27–125](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_billing.py#L27-L125).
- [Pinned official billing tests, lines 40–104](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/tests/app_server/test_billing.py#L40-L104).

The Vibe runtime parses a subset of the public response.
`SubscriptionResult` requires `plan_name` and accepts nullable `vibe_payg_enabled`.
`BudgetResult` accepts an optional `vibe_budget`.
Its detail requires numeric `usage_percentage` and `initial_budget`.
It accepts optional `reset_at` and nullable `payg_enabled`.
Every model ignores extra fields.

The official fixture also contains `api_budget` and `currency`.
The subscription fixture contains `payg_enabled` and `enterprise`.
Its producer comment identifies `dashboard billing_api_public`.
These fixtures corroborate optional API budget fields.
They do not establish a live response from the user's account.

`HttpBillingGateway.read` uses the provider `api_base`, not `vibe_base_url` or the console URL.
It reads both endpoints in parallel with a three-second timeout.
It returns each successful result independently.
HTTP errors and malformed bodies return no result for that route.
Source comments identify budget 403 as missing usage permission and 404 as an unsupported platform.
Official tests cover 200, 403, 404, 500, invalid JSON, and network failure.

`dsh-mistral-pool/lib/index.js:1176–1240` probes subscription and then usage.
It does not probe `billing/budget`.
It uses Bearer authentication and treats missing credit fields as unknown.
Its `credit_balance` and `monthly_budget` guesses do not define the Mistral schema.
[Pinned dsh source](https://github.com/lili-luo/dsh-plugin-bundle/blob/e809291bd4fe28500a02361a8f484a17bec04b00/dsh-mistral-pool/lib/index.js#L1156-L1240).

## Verification record

Grok configuration succeeded.
Planning session: `8372e6961e70`.
Billing search session: `49e61ddc6240`.
Release search session: `3003fe902a76`.
Both searches used `get_sources`.
Direct `web_fetch` confirmed the official plain billing reference and the GitHub release API response.
The following sections contain release pins and concrete persistence/frontend code.

## Official response contract and release pins

The endpoints are documented beta endpoints on the inference API host.
They are not console-only paths and do not require a `vibe_base_url` request.
The official docs and SDK provide a second primary source independent of the Vibe client.

The SDK `GetBudgetResponse` requires `vibe_budget` and `api_budget`.
Each `BudgetDetail` requires numeric `usage_percentage`, numeric `initial_budget`, and date-time `reset_at`.
It accepts optional nullable `currency` and optional Boolean `payg_enabled`, default false.
The SDK `GetSubscriptionResponse` requires `plan_name`, `payg_enabled`, `vibe_payg_enabled`, and `enterprise`.

Direct fetched sources:

- [Official BudgetDetail](https://raw.githubusercontent.com/mistralai/client-python/main/src/mistralai/client/models/budgetdetail.py).
- [Official GetBudgetResponse](https://raw.githubusercontent.com/mistralai/client-python/main/src/mistralai/client/models/getbudgetresponse.py).
- [Official GetSubscriptionResponse](https://raw.githubusercontent.com/mistralai/client-python/main/src/mistralai/client/models/getsubscriptionresponse.py).

The plain documentation examples encode numbers and Booleans as strings.
The typed official SDK defines JSON numbers and Booleans.
Decode the typed contract. Do not copy those example strings into fixtures.
Use pointer fields internally to preserve absent or null values from older deployments.

These are schema-shaped examples, not observed account responses:

```json
{
  "vibe_budget": {
    "usage_percentage": 42.5,
    "initial_budget": 300.0,
    "currency": "EUR",
    "reset_at": "2026-11-01T00:00:00Z",
    "payg_enabled": false
  },
  "api_budget": {
    "usage_percentage": 3.0,
    "initial_budget": 50.0,
    "currency": "EUR",
    "reset_at": "2026-11-01T00:00:00Z"
  }
}
```

```json
{
  "plan_name": "INDIVIDUAL",
  "payg_enabled": true,
  "vibe_payg_enabled": true,
  "enterprise": false
}
```

Use this status policy:

| Result | Quota action | Inference action |
| --- | --- | --- |
| 200, valid body | Merge observed fields | Continue |
| 200, invalid body | Retain prior state | Continue |
| 401 | Set this probe's `credential_valid=false`, retain holds | Continue until inference establishes credential failure |
| Budget 403 | Back off automatic probes for 15 minutes, retain state | Continue |
| 404 | Mark this probe unavailable for the backoff period | Continue |
| 429, 5xx, timeout | Retain state | Continue |
| Budget success, subscription failure | Merge budget only. Retain unknown PAYG flags and holds | Continue |

`x-api-key` fallback is an additional compatibility policy, not official Vibe behavior.
Prefer Bearer only unless an independently verified deployment needs that fallback.
Never convert a quota probe failure into inference credential disablement.
`credential_valid=false` on a quota 403 would misrepresent missing RBAC permission.

The official release API returned these integrity pins directly.
No binary download or local digest calculation occurred.
All URLs have prefix `https://github.com/mistralai/mistral-vibe/releases/download/v3.2.0/`.
[Release API source](https://api.github.com/repos/mistralai/mistral-vibe/releases/tags/v3.2.0).

| Go target | Asset suffix | SHA-256 |
| --- | --- | --- |
| linux/amd64 | `vibe-acp-linux-x86_64-3.2.0.tar.gz` | `ce794df91ba1ec189369e85405500424965c356104e0ba20e6ac865196565777` |
| linux/arm64 | `vibe-acp-linux-aarch64-3.2.0.tar.gz` | `e3293694474efe4a69226f29c3237cd6646a50f1ee9b87a5a5989dce694d08a0` |
| darwin/amd64 | `vibe-acp-darwin-x86_64-3.2.0.tar.gz` | `0723dcde2562131381fcc9229b47f7e51948c0b275aa348d5928dea35b5e411b` |
| darwin/arm64 | `vibe-acp-darwin-aarch64-3.2.0.tar.gz` | `3427003aa8d6a06c9a65b0d4e438187f0ac7aabe0d0eb5441fe78005d928eaf2` |
| windows/amd64 | `vibe-acp-windows-x86_64-3.2.0.zip` | `3debbd8bb287560f60cadef656aeab93d2b8bbfe60e1cf2f7a1569aaa04f0f00` |

## `internal/service/mistral_usage.go`

```go
package service

import (
    "context"
    "encoding/json"
    "fmt"
    "io"
    "math"
    "net/http"
    "net/url"
    "time"
)

type MistralBudgetDetail struct {
    UsagePercentage *float64 `json:"usage_percentage"`
    InitialBudget   *float64 `json:"initial_budget"`
    Currency        *string  `json:"currency"`
    ResetAt         *string  `json:"reset_at"`
    PAYGEnabled     *bool    `json:"payg_enabled"`
}

type MistralBudgetResponse struct {
    VibeBudget *MistralBudgetDetail `json:"vibe_budget"`
    APIBudget  *MistralBudgetDetail `json:"api_budget"`
}

type MistralSubscriptionResponse struct {
    PlanName        *string `json:"plan_name"`
    PAYGEnabled     *bool   `json:"payg_enabled"`
    VibePAYGEnabled *bool   `json:"vibe_payg_enabled"`
    Enterprise      *bool   `json:"enterprise"`
}

type MistralBillingRead struct {
    Budget             *MistralBudgetResponse
    Subscription       *MistralSubscriptionResponse
    BudgetStatus       int
    SubscriptionStatus int
    FetchedAt          time.Time
}

type MistralQuotaSnapshot struct {
    ExpectedRevision string
    ObservedAt       time.Time
    Set              map[string]any
    Delete           []string
}

type MistralQuotaWriter interface {
    UpdateMistralQuotaSnapshot(
        context.Context, *Account, *MistralQuotaSnapshot,
    ) (bool, error)
}

func (s *CNProviderQuotaService) queryMistralQuota(
    ctx context.Context, account *Account,
) (*CNProviderQuotaProbeResult, error)

func (s *CNProviderQuotaService) readMistralBilling(
    ctx context.Context, account *Account,
) (MistralBillingRead, error)

func mistralQuotaSnapshot(
    account *Account, read MistralBillingRead,
) (*MistralQuotaSnapshot, []CNQuotaTier, error)

func validateMistralBudget(detail *MistralBudgetDetail) error
```

The declarations define the implementation contract. The functions need ordinary implementation bodies.
`queryMistralQuota` uses the existing `HTTPUpstream` and account proxy.
It performs no request when the configured URL is outside the exact official HTTPS host allowlist.
It uses the shared 15-second quota context and 256-KiB body limit.
It closes every body before returning or trying another request.
It runs the two GETs concurrently under the same context.
It rejects non-finite percentages, non-finite allocations, negative allocations, and invalid nonempty reset timestamps.
It retains percentages above 100. The UI progress component already handles them.

Map `vibe_budget` to `CNQuotaTier.Window="vibe"`.
Map `api_budget` to `CNQuotaTier.Window="api"`.
Only a positive `initial_budget` produces a progress tier.
A zero allocation can still inform wallet eligibility. It does not define a progress denominator.
Keep `mistral_vibe_payg_enabled` separate from `mistral_payg_enabled`.
An absent subscription does not mean either flag is false.
Merge partial observations with the locked current row before deriving holds.
Clear only the wallet hold that a healthy observed wallet proves clear.

Add two branches in the existing quota service:

```diff
 func (s *CNProviderQuotaService) queryUsageForAccount(ctx context.Context, account *Account) (*CNProviderQuotaProbeResult, error) {
+    if account.IsMistral() {
+        return s.queryMistralQuota(ctx, account)
+    }
     provider := account.GetCodingPlanProvider()
```

```diff
 func validateCodingPlanAccount(account *Account) error {
+    if account != nil && account.IsMistral() && account.Type == AccountTypeAPIKey {
+        return validateMistralQuotaAccount(account)
+    }
```

The source confirms `validateCodingPlanAccount(account *Account) error` at line 314.
`validateMistralQuotaAccount` validates credentials and the official quota target.
It does not require ACP runtime readiness to query billing.

The native service owner is `cn_provider_quota_service.go:98–147`.
Its singleflight key currently uses account ID only.
For Mistral, include the effective connection identity in that key.
Otherwise a key rotation can join an old probe and receive its result.
The repository CAS still rejects the stale write.

## `internal/repository/account_mistral_usage.go`

Use the native `*dbent.Client` transaction API.
Do not use generic `UpdateExtra`. It changes `accounts.updated_at` at `account_repo.go:2923`.
The existing proxy helper already locks proxy identity with `FOR SHARE` at `account_repo.go:3091–3118`.
The existing administrator save already locks the account row at `account_repo.go:621–685`.

Imports and exact new signatures:

```go
package repository

import (
    "context"
    "encoding/json"
    "errors"
    "fmt"
    "strings"
    "time"

    dbent "github.com/Wei-Shaw/sub2api/ent"
    "github.com/Wei-Shaw/sub2api/internal/service"
    "github.com/lib/pq"
)

type lockedMistralQuotaRow struct {
    Platform    string
    Type        string
    Credentials []byte
    ProxyID     *int64
    Extra       map[string]any
    Revision    string
}

func (r *accountRepository) UpdateMistralQuotaSnapshot(
    ctx context.Context,
    account *service.Account,
    snapshot *service.MistralQuotaSnapshot,
) (bool, error)

func (r *accountRepository) updateMistralQuotaSnapshotInTx(
    ctx context.Context,
    client *dbent.Client,
    account *service.Account,
    snapshot *service.MistralQuotaSnapshot,
) (bool, map[string]any, error)

func lockedMistralAccountState(
    ctx context.Context,
    tx *dbent.Tx,
    account *service.Account,
) (map[string]any, bool, error)

func mergeMistralManagedExtra(
    extra map[string]any,
    existingExtra map[string]any,
    identityChanged bool,
) map[string]any
```

The outer writer uses this transaction sequence:

```go
if account == nil || snapshot == nil {
    return false, service.ErrAccountNilInput
}
if dbent.TxFromContext(ctx) != nil {
    changed, _, err := r.updateMistralQuotaSnapshotInTx(
        ctx, clientFromContext(ctx, r.client), account, snapshot,
    )
    return changed, err
}
tx, err := r.client.Tx(ctx)
if err != nil {
    return false, err
}
defer func() { _ = tx.Rollback() }()
txCtx := dbent.NewTxContext(ctx, tx)
changed, committedExtra, err := r.updateMistralQuotaSnapshotInTx(
    txCtx, tx.Client(), account, snapshot,
)
if err != nil {
    return false, err
}
if err := tx.Commit(); err != nil {
    return false, err
}
if changed {
    account.Extra = committedExtra
    r.syncSchedulerAccountSnapshot(ctx, account.ID)
}
return changed, nil
```

An existing transaction owner handles cache refresh and caller mutation after its commit.
The new quota service calls this writer without an outer transaction.
Never copy `committedExtra` into the account before commit.

The in-transaction writer first executes this exact row lock:

```sql
SELECT platform, type, credentials,
       proxy_id, COALESCE(extra, '{}'::jsonb)
FROM accounts
WHERE id = $1 AND deleted_at IS NULL
FOR NO KEY UPDATE
```

Read and close the row cursor before the next query.
Compare platform, type, complete credentials, and proxy ID with the probed account.
Then call the existing helper:

```go
matches, err := lockAndMatchProbeProxyIdentity(ctx, client, account)
if err != nil { return false, nil, err }
if !matches { return false, nil, nil }
```

All Mistral mutations lock the account before its proxy.
Keep this order consistent with administrator updates.
No network operation occurs while either lock is held.

Build `Set` and `Delete` from observed fields and the locked row.
Accept only known Mistral-managed keys.
For `model_rate_limits`, merge only `mistral:*` entries into the locked current object.
Retain all other providers' entries.
Do not allow an endpoint response to choose an SQL key.
Serialize `Set` with `encoding/json`.
Pass `Delete` with `pq.Array(snapshot.Delete)`.

Use this exact conditional mutation. It removes keys instead of writing JSON null:

```sql
WITH candidate AS (
    SELECT id,
           ((COALESCE(extra, '{}'::jsonb)
                - $2::text[])
                || $3::jsonb) AS next_extra
    FROM accounts
    WHERE id = $1
      AND platform = 'mistral'
      AND type = 'apikey'
      AND credentials = $4::jsonb
      AND proxy_id IS NOT DISTINCT FROM $5::bigint
      AND COALESCE(extra ->> 'mistral_usage_updated_at', '') = $6
      AND deleted_at IS NULL
)
UPDATE accounts AS a
SET extra = candidate.next_extra
FROM candidate
WHERE a.id = candidate.id
  AND (COALESCE(a.extra, '{}'::jsonb) - 'mistral_usage_updated_at')
      IS DISTINCT FROM
      (candidate.next_extra - 'mistral_usage_updated_at')
RETURNING a.extra
```

Parameters are account ID, delete keys, JSON patch, complete credential JSON, proxy ID, and expected revision.
The JSON patch includes the new `mistral_usage_updated_at` only for a semantic change.
It must not include caller-controlled keys.
The SQL does not write `updated_at`.
No returned row means a no-op after the locked identity and revision checks pass.
Enqueue `SchedulerOutboxEventAccountChanged` only after a changed row returns.
Commit that outbox row in the same transaction.

Generate the revision under the row lock:

```go
next := snapshot.ObservedAt.UTC()
if next.IsZero() { next = time.Now().UTC() }
if current, err := time.Parse(time.RFC3339Nano, locked.Revision); err == nil && !next.After(current) {
    next = current.Add(time.Nanosecond)
}
patch["mistral_usage_updated_at"] = next.Format(time.RFC3339Nano)
```

Check the exact expected revision before that code.
This makes accepted mutation revisions monotonic within one account row.
RFC3339Nano is a representation. It does not make clocks on different replicas monotonic.

**The strict no-op/order conflict needs an explicit decision.**
A newer unchanged probe cannot fence an older changed probe without a persisted write or cross-replica serialization.
The recommended default uses exact revision CAS and semantic no-op suppression.
It rejects old writes after an accepted changed snapshot.
It does not promise newest-probe ordering after an unchanged observation.
If that stronger order is required, store a separate probe fence on every accepted probe.
That option needs one small write per probe and changes the zero-write requirement.
Do not claim that timestamps remove this conflict.

### Administrator save and identity changes

Inside `lockAndMergeAccountProbeExtra`, lock and read the current Mistral state with `lockedMistralAccountState` (comparing `proxy_id IS NOT DISTINCT FROM $2` and `service.MistralQuotaCredentialsEqual`) and apply `mergeMistralManagedExtra(extra, existingExtra, identityChanged)`.

The helper reads the already locked row with this query:

```sql
SELECT platform, type,
       COALESCE(credentials ->> 'api_key', ''),
       COALESCE(NULLIF(credentials ->> 'account_mode', ''), 'vibe_http'),
       COALESCE(NULLIF(credentials ->> 'base_url', ''), 'https://api.mistral.ai/v1'),
       proxy_id,
       COALESCE(extra, '{}'::jsonb)
FROM accounts
WHERE id = $1 AND deleted_at IS NULL
FOR NO KEY UPDATE
```

Normalize the submitted identity with the same effective defaults.
Identity consists of platform, type, API key, account mode, base URL, and proxy ID.
On unchanged identity, copy each Mistral-managed key from the locked row into a cloned `extra` map.
Delete the submitted copy when that key is absent from the locked row.
This preserves a concurrent probe deletion.
Keep `allow_api_fallback` outside the managed-key set. It remains user-editable.

Merge `model_rate_limits` by namespace.
Start with the submitted non-Mistral entries.
Replace its `mistral:*` entries with the locked current Mistral entries.
This prevents stale administrator forms from restoring an old hold.

On identity change, delete all `mistral_*` managed keys from the cloned map.
Delete all `mistral:*` entries from its cloned `model_rate_limits` object.
Delete `model_rate_limits` itself when the resulting object is empty.
Retain unrelated cooldowns.
The subsequent native `SetExtra(extra)` persists those deletions in the same transaction.

Apply the same clearing function to bulk proxy and credential edits.
Single-save integration alone does not cover the task's identity contract.
Pristine `account_repo.go:3165+` owns bulk updates.
Keep an insertion away from the quota plugin's listed hunks.
Use the native bulk transaction and outbox after locking account IDs in ascending order.

Known-key deletion SQL can use explicit operators:

```sql
UPDATE accounts
SET extra = (COALESCE(extra, '{}'::jsonb)
             - 'mistral_usage_updated_at'
             - 'mistral_vibe_used_percent'
             - 'mistral_vibe_reset_at'
             - 'mistral_api_used_percent'
             - 'mistral_api_reset_at'
             - 'mistral_vibe_payg_enabled'
             - 'mistral_payg_enabled'
             - 'mistral_plan_name'
             - 'mistral_enterprise'
             - 'mistral_spend_or_payment_limit')
WHERE id = $1 AND deleted_at IS NULL
```

The production helper must also remove the `mistral:*` cooldown namespace.
It must not execute that SQL as a second, unguarded administrator write.

Repository evidence:

- [Native transaction and save, lines 467–543](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/repository/account_repo.go#L467-L543).
- [Existing account row lock, lines 621–685](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/repository/account_repo.go#L621-L685).
- [Existing proxy identity lock, lines 3091–3118](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/repository/account_repo.go#L3091-L3118).
- [Existing probe commit/cache pattern, lines 2961–2998](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/repository/account_repo.go#L2961-L2998).

## Frontend contracts

The native quota cell keeps `lastAutoProbeAt` inside `<script setup>` at line 90.
That declaration creates one map per component instance.
Its comment claims module scope, but its location does not provide module scope.
Move the shared map into a normal `<script lang="ts">` block.
The cell currently guards only `probeGeneration`.
Add the unmount, account ID, and refresh-key guards to all asynchronous state writes.
[Pinned quota cell](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/frontend/src/components/account/CNProviderQuotaCell.vue#L62-L211).

### `frontend/src/api/admin/cnProviders.ts`

```ts
export type CNQuotaWindow = '5h' | 'weekly' | 'monthly' | 'vibe' | 'api'

export interface CNQuotaTier {
  window: CNQuotaWindow
  used_percent: number
  reset_at?: string
}

export interface CNProviderQuotaProbeResult {
  provider: string
  source?: string
  success: boolean
  credential_valid: boolean
  tiers?: CNQuotaTier[]
  plan_level?: string
  status_code?: number
  fetched_at: number
  persisted: boolean
  error?: string
  balance?: CNProviderBalanceResult
}

export async function queryQuota(id: number): Promise<CNProviderQuotaProbeResult>
```

Keep the existing route and function body.
Return optional Mistral probe failures as a `200` probe result with `status_code`.
This keeps expected 403/404 responses out of global HTTP error handlers.
Keep backend errors and frontend errors free of credentials and raw response bodies.

### `credentialsBuilder.ts`

```ts
export type MistralAccountMode = 'vibe_http' | 'vibe_acp' | 'payg'

export function mistralAccountMode(value: unknown): MistralAccountMode {
  return value === 'vibe_acp' || value === 'payg' ? value : 'vibe_http'
}

export function applyMistralAccountFields(
  credentials: Record<string, unknown>,
  extra: Record<string, unknown>,
  mode: MistralAccountMode,
  allowApiFallback: boolean
): void {
  credentials.account_mode = mode
  extra.allow_api_fallback = mode !== 'payg' && allowApiFallback
}

export function mistralQuotaTargetSupported(account: CNUsageCellAccount): boolean {
  if (account.platform !== 'mistral' || account.type !== 'apikey') return false
  const value = account.credentials?.base_url
  const base = typeof value === 'string' && value.trim()
    ? value.trim() : 'https://api.mistral.ai/v1'
  try {
    const target = new URL(base)
    return target.protocol === 'https:' &&
      (target.port === '' || target.port === '443') &&
      ['api.mistral.ai', 'api.eu.mistral.ai', 'api.us.mistral.ai'].includes(target.hostname) &&
      target.username === '' && target.password === ''
  } catch {
    return false
  }
}
```

Add `if (platform === 'mistral') return mistralQuotaTargetSupported(account)` at the start of `cnQuotaCellVisible`.
The native function is at `credentialsBuilder.ts:674`.
Show both wallets for all three modes when the endpoint reports them.
Keep other provider branches unchanged.
Create and edit handlers clone `extra` before calling `applyMistralAccountFields`.
The helper mutates only those caller-owned output maps.

### `MistralAccountFields.vue`

```vue
<script setup lang="ts">
import { useId } from 'vue'
import { useI18n } from 'vue-i18n'
import type { MistralAccountMode } from './credentialsBuilder'

defineProps<{
  mode: MistralAccountMode
  modelValue: boolean
}>()

const emit = defineEmits<{
  'update:modelValue': [value: boolean]
}>()
const id = useId()
const { t } = useI18n()
</script>

<template>
  <div v-if="mode !== 'payg'" class="flex items-center justify-between gap-3">
    <label :for="id" class="text-sm text-gray-700 dark:text-gray-200">
      {{ t('admin.accounts.mistral.allowApiFallback') }}
    </label>
    <button
      :id="id"
      type="button"
      role="switch"
      :aria-checked="modelValue"
      :aria-label="t('admin.accounts.mistral.allowApiFallback')"
      class="relative inline-flex h-6 w-11 shrink-0 rounded-full transition-colors focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-500"
      :class="modelValue ? 'bg-blue-600 dark:bg-blue-500' : 'bg-gray-300 dark:bg-gray-600'"
      @click="emit('update:modelValue', !modelValue)"
    >
      <span
        aria-hidden="true"
        class="pointer-events-none mt-0.5 h-5 w-5 rounded-full bg-white transition-transform"
        :class="modelValue ? 'translate-x-[22px]' : 'translate-x-0.5'"
      />
    </button>
  </div>
</template>
```

English label: `Use API budget when Vibe budget is exhausted`.
Chinese label: `Vibe 额度耗尽后使用 API 额度`.
Use the existing mode selector. Add no extra mode selector or sign-in button.

### `CNProviderQuotaCell.vue` shared state and request guards

```vue
<script lang="ts">
const lastAutoProbeAt = new Map<string, number>()
const MISTRAL_FORBIDDEN_BACKOFF_MS = 15 * 60 * 1000
const AUTO_PROBE_DEBOUNCE_MS = 5 * 60 * 1000
</script>
```

Keep the existing setup imports and add `onBeforeUnmount`.
Use the following setup logic for the changed request owner:

```ts
let disposed = false
let probeGeneration = 0

const connectionRevision = computed(() => JSON.stringify([
  props.account.updated_at,
  props.account.proxy_id ?? null,
  props.account.credentials?.account_mode ?? 'vibe_http',
  props.account.credentials?.base_url ?? ''
]))

const refreshKey = computed(() => JSON.stringify([
  connectionRevision.value,
  props.account.platform,
  props.account.type,
  props.account.extra?.mistral_usage_updated_at ?? '',
  props.account.extra?.mistral_vibe_used_percent ?? null,
  props.account.extra?.mistral_api_used_percent ?? null,
  props.account.extra?.mistral_vibe_reset_at ?? null,
  props.account.extra?.mistral_api_reset_at ?? null
]))

const autoProbeKey = computed(() => `${props.account.id}:${connectionRevision.value}`)

onBeforeUnmount(() => {
  disposed = true
  probeGeneration++
})

watch([() => props.account.id, refreshKey], () => {
  probeGeneration++
  probeData.value = null
  error.value = null
  loading.value = false
})

async function handleProbe(): Promise<void> {
  if (loading.value || disposed) return
  const generation = ++probeGeneration
  const accountID = props.account.id
  const key = refreshKey.value
  const backoffKey = autoProbeKey.value
  const isCurrent = () => !disposed &&
    generation === probeGeneration &&
    accountID === props.account.id &&
    key === refreshKey.value
  loading.value = true
  error.value = null
  try {
    const result = await adminAPI.cnProviders.queryQuota(accountID)
    if (!isCurrent()) return
    if (result.success) probeData.value = result
    if (props.account.platform === 'mistral' && result.status_code === 403) {
      lastAutoProbeAt.set(backoffKey, Date.now() + MISTRAL_FORBIDDEN_BACKOFF_MS)
    } else if (!result.success && props.account.platform !== 'mistral') {
      error.value = result.error || t('common.error')
    }
  } catch (cause) {
    if (!isCurrent()) return
    if (props.account.platform !== 'mistral') error.value = extractErrorMessage(cause)
  } finally {
    if (isCurrent()) loading.value = false
  }
}

onMounted(() => {
  if (!visible.value || !snapshotIsStale.value) return
  const key = autoProbeKey.value
  if (Date.now() < (lastAutoProbeAt.get(key) ?? 0)) return
  lastAutoProbeAt.set(key, Date.now() + AUTO_PROBE_DEBOUNCE_MS)
  void handleProbe()
})
```

Here `lastAutoProbeAt` stores the next eligible automatic probe time.
Manual refresh ignores the automatic deadline.
Do not store API keys, worker tokens, or proxy passwords in the map key.
`account.updated_at` changes on credential edits and remains stable on quota-only writes.

Use the existing provider refresh-key logic for non-Mistral cells.
The shown `refreshKey` array is the Mistral branch.
Do not replace unrelated providers' snapshot dependencies with this array.

Construct Mistral snapshot tiers without truthiness checks:

```ts
const tiers: CNQuotaTier[] = []
const vibe = readExtraNumber('mistral_vibe_used_percent')
const api = readExtraNumber('mistral_api_used_percent')
if (vibe != null) tiers.push({
  window: 'vibe', used_percent: vibe,
  reset_at: readExtraString('mistral_vibe_reset_at') || undefined
})
if (api != null) tiers.push({
  window: 'api', used_percent: api,
  reset_at: readExtraString('mistral_api_reset_at') || undefined
})
```

Add `windowLabel('vibe')` and `windowLabel('api')` using locale labels `Vibe` and `API`.
Use two native `UsageProgressBar` rows.
An unknown wallet produces no bar. A reported zero produces a `0%` bar.
Preserve a valid snapshot after an optional probe failure.
Hide the error row only for Mistral. Preserve other providers' existing behavior.

## Remaining acceptance work

These are code-level design snippets. They were not compiled or executed as production code.
The no-op/CAS conflict and beta endpoint status remain part of the acceptance contract.

## Q6D. Normalization, identity, integration inventory, and acceptance

### One admitted request owns all transformation state

Add these declarations to the designated service files. They do not require another production file.

```go
// mistral.go
type MistralAccountIdentity struct {
    Platform string
    Type string
    APIKey string
    AccountMode MistralAccountMode
    BaseURL string
    ProxyID *int64
}

// mistral_acp.go
func normalizeMistralACPHistory(messages []json.RawMessage,
    tools []mistralacp.ToolDefinition) (system string,
    history []json.RawMessage, catalog string,
    rewrite *mistralRewriteState, err error)
func projectMistralHistoricalToolBatch(calls []json.RawMessage,
    results []json.RawMessage, alias string,
    rewrite *mistralRewriteState) (assistant, result json.RawMessage, err error)
func pruneMistralACPImages(messages []json.RawMessage,
    maxImages int) ([]json.RawMessage, error)
func validateMistralACPParameters(fields map[string]json.RawMessage,
    model MistralModelSpec) (map[string]json.RawMessage, error)

// mistral_http.go
func (s *OpenAIGatewayService) sendMistralHTTPChat(ctx context.Context,
    c *gin.Context, account *Account, policy MistralPolicy, lane MistralLane,
    targetURL string, body []byte, stream bool, bearerToken, userAgent string,
) (*http.Response, error)

// mistral_usage.go
func validateMistralQuotaAccount(account *Account) error
```

Pure normalization runs before the worker slot reservation.
Reject unsupported values rather than silently discarding them.
Reject `n > 1`, nonempty `stop`, `seed`, unsupported structured response formats, and unsupported content blocks.
Reject required/named tool selection, `none` with tools, and `parallel_tool_calls:false` when the runtime cannot honor them.
Reject image input for models without verified image capability, including the planned text-only `zai-glm-5-3` route.
Validate sampling ranges and the output cap against the selected model.
Map `max_completion_tokens` to `max_tokens`. If both exist, reject conflicting values.

Merge the admitted leading system/developer/instructions fields into the caller section deterministically.
Preserve message order and retained user text. Convert only the roles required by the documented Mistral contract.
For an empty caller system, substitute the empty string into the static nonempty native template.
Do not reload a native profile or select Vibe's fallback product prompt.

Keep images outside ACP stdio.
Count image blocks in the effective caller history, including supported historical tool content.
Prune oldest images first to eight. Preserve an explicit text placeholder for each removed image.
Validate retained data URLs and image size limits before egress.
This is a defined normalization change. It is not byte-identical replay of all submitted messages.

Port the pinned `_mcp_naming.py` codec once for tools, catalog paths, and R1a history.
Retain original names in the reverse map. Detect any final-name collision and fail admission.
Do not assume an eight-hex-character collision suffix makes collisions impossible.
The same native name must appear in `tools/list`, `<sub2api_tool_catalog>`, and generated historical programs.
Use structural JSON/string encoders for every argument and result.
For hyphenated argument keys, generate quoted object keys.

An R1a historical parallel batch has this shape:

```text
assistant tool_call:
  function.name = run_typescript
  arguments.code = await Promise.all([
      mcp_sub2api_<request>.read_file({"working-directory":"..."}),
      mcp_sub2api_<request>.other_tool({...})
  ])
tool result:
  matching synthetic tool_call_id
  ordered JSON results for that batch
```

The projection rebuilds caller-visible tool history. It does not resume an earlier JavaScript program.
Validate the whole ID/result set before constructing any projected pair.
Reject duplicate, orphaned, or missing tool results.
The compact catalog lists callable native paths and argument schemas. It does not add another transcript wrapper.

Include the tool catalog in the marker replacement value:

```text
replacement = exact caller system
            + catalog separator, only when the catalog is nonempty
            + compact current-request tool catalog
```

Then retain Vibe's surrounding generic/programmatic system instructions and native tool schemas.
The provider receives caller `/help` as a user message. The native command controller receives only `Continue`.

### Effective-input checks have an explicit accuracy limit

The Go check must inspect the final serialized request, not just the caller body.
Include the generated harness, substituted caller system, history, suffix, tools, images, and output reserve.
Run this check before every public completion, including a retry with changed attribution.
Reuse the admitted image/schema scan and count only new native suffix data where possible.

The repository's tokenizer dependency does not establish exact Mistral tokenization.
Use a model-verified tokenizer when one is available. Otherwise use a documented estimate with headroom.
Keep the estimate separate from measured provider usage.
Map actual upstream context rejection to `400 context_length_exceeded` without account disablement.
An unmodified Vibe binary plus egress-only expansion cannot provide the requested absolute native-budget proof.
Reference-counted system files would still leave egress-spliced history invisible to native budgeting.

### Immutable bindings and mutable execution state stay separate

Freeze `TurnRequest` values by copying strings, raw-message slices, schemas, and header maps.
Freeze the account identity, approved proxy, wallet policy, model, and credential generation for one logical attempt.
Do not read a mutable shared `Account` map from a worker goroutine.
If the service needs immediate revocation checks, supply an explicit identity-validation callback before public sends.
It must reject a changed identity, not silently rebind an active session to another account.

The `sessionBinding` request values stay immutable.
Only its execution ledger, native-prefix state, replay token, and terminal guard error can change under their stated synchronization.
The lease is never reassigned to another request. Account failover creates a new lease.

`ManagerOptions.CheckInput` is mandatory for a live manager.
The service provides it with the model catalog and the selected input policy.
The egress cannot choose an arbitrary destination from an incoming worker URL or JSON field.
It uses `UpstreamTarget.ChatCompletionsURL` after native URL policy validation.

### Service initialization and shutdown have one owner

Use `mistralInit` as the lazy-initialization promise.
Under `mistralMu`, reserve initialization or select the existing manager.
Start the provisioner and processes outside that mutex.
Before publication, recheck `mistralClosed` under the mutex.
If shutdown won, close the newly created manager instead of publishing it.
Wake waiters by closing the promise channel once. Each waiter also watches its request context.

`CloseOpenAIWSPool()` keeps its existing signature.
Under the same mutex, set `mistralClosed`, take the current manager, and cancel pending initialization.
Then release the mutex and call `Manager.Close` with a bounded shutdown context.
The existing Wire-owned `OpenAIGatewayService` owns the manager. Do not introduce a package-global worker pool.

### Complete production-file ownership

| New file | Defined production boundary |
| --- | --- |
| `backend/internal/pkg/mistralacp/provisioner.go` | Release manifests, installation, pointer publication, locks, and version collection. |
| `backend/internal/pkg/mistralacp/runtime.go` | Generation/worker/lease lifecycle, RPC routing, admission, reaper, and turn execution. |
| `backend/internal/pkg/mistralacp/egress.go` | Worker authentication, immutable routing, structural splice, compaction guard, stream forwarding, and attempt observation. |
| `backend/internal/pkg/mistralacp/mcp_bridge.go` | Request capability, immutable schemas, MCP dispatch, bounded tool batch, and abort. |
| `backend/internal/pkg/mistralacp/proc_unix.go` | Unix process groups, file locks, and pointer rename. |
| `backend/internal/pkg/mistralacp/proc_windows.go` | Windows suspended launch/Job Object, file locks, and pointer replacement. |
| `backend/internal/service/mistral.go` | Account policy, lanes, model capabilities, identity, and wallet eligibility. |
| `backend/internal/service/mistral_http.go` | Direct payload/response normalization and shared pre-commit fallback. |
| `backend/internal/service/mistral_acp.go` | Pure request admission, synthetic CC response, physical ledger integration, and ACP tests. |
| `backend/internal/service/ratelimit_mistral.go` | Structured provider error classification and scoped cooldown actions. |
| `backend/internal/service/mistral_usage.go` | Independent optional billing reads and partial snapshot construction. |
| `backend/internal/repository/account_mistral_usage.go` | Locked identity/CAS quota writes and locked administrator-save merges. |
| `frontend/src/components/account/MistralAccountFields.vue` | One accessible fallback toggle using the existing mode selector. |

### Modified upstream hooks

Coordinates refer to pristine `v0.2.27`. Existing patch context must still be checked during implementation.

| Owner | Concrete insertion or change |
| --- | --- |
| `domain/constants.go`, `domain/platforms.go` | Add `PlatformMistral = "mistral"` and API-key gateway registration. |
| `service/domain_constants.go`, `provider_profile.go` | Expose Mistral and three account modes. Both Vibe modes use CC. PayG can use verified native Responses. |
| `service/composite_platform.go` | Add Mistral ownership without taking bare `deepseek-*` models from their current provider. |
| `service/upstream_models.go:733,1510` | Add the verified Mistral chat/reasoning catalog and separate specialist model IDs. |
| `handler/admin/account_handler.go:2825` | Select only chat-capable connection-test/default models. |
| `service/openai_gateway_cc_pipeline.go:204` | Keep the exact send signature. Dispatch ACP before direct HTTP. Normalize direct Mistral request/response once. |
| `service/openai_gateway_chat_completions.go:90` | Keep the public signature. Install a Mistral request state and sealed-result finalizer. |
| `service/openai_gateway_messages.go:28` | Keep the public signature. Route ACP through the native CC converter and apply the same finalizer. |
| `service/openai_gateway_forward.go:22` | Reject non-empty `previous_response_id` on Mistral accounts before `forwardResponsesViaRawChatCompletions` (`openai_gateway_passthrough.go` stays at `0` edits). |
| `service/openai_upstream_connection_reset.go:112` | Share `openAIUpstreamRetryKey{}` (`*atomic.Bool`) inside `openAIUpstreamResetRetryAllowed` so reset retry and Mistral `402/2304` fallback consume one retry token. |
| `service/openai_gateway_service.go:715` | Add lazy ACP manager fields to the service and close the manager in existing `CloseOpenAIWSPool()` shutdown (`MustRecordUsage` excluded). |
| `handler/openai_gateway_handler.go` | Add only the 2-line WebSocket `HTTPSSE` bridge check for `PlatformMistral` (`MustRecordUsage` excluded). |
| `service/account_test_service.go:392` | Dispatch Mistral before generic protocol tests. Use existing `s.openaiGatewayService`. ACP tests must use ACP. |
| `service/model_rate_limit.go:83` | Intercept Mistral eligibility and remaining-time checks. Evaluate permitted wallets with OR logic. |
| `service/ratelimit_service.go` | Route Mistral inference errors to the structured classifier. Probe failures never enter this path. |
| `service/cn_provider_quota_service.go:138,314` | Add Mistral dispatch and validation. Include connection identity in Mistral singleflight keys. |
| `service/account_service.go` | Prefer the narrow `MistralQuotaWriter` assertion from the quota service. The broad account repository interface needs no new method. |
| `repository/account_repo.go:532` | Merge locked Mistral-managed keys into local `extra` before native `SetExtra(extra)`. Clear stale state on identity changes. |
| `repository/account_repo.go` bulk update transaction | Apply the same identity clearing for proxy/credential changes. Keep account locks ordered and the outbox in the transaction. |
| `repository/scheduler_cache.go:1642,1738` | Project `account_mode` and `allow_api_fallback` into scheduler snapshots. |
| `service/admin_account.go:118,728` | Add Mistral-managed keys to duplicate discard and administrator managed-extra handling. Keep the user fallback flag editable. |
| `service/upstream_billing_probe.go:1135` | Recognize the official Mistral API domain in the existing billing probe policy. |
| `service/billing_service.go:810,1165` | Add only independently verified official tariffs. Keep unknown cached-input prices absent. |
| `frontend/src/constants/platformCatalog.builtin.json` | Register the Mistral platform, API-key type, and account modes. |
| `frontend/src/types/index.ts` near 950 | Add `mistral` to the native known-platform union. |
| `frontend/src/api/admin/cnProviders.ts` | Extend the native quota-window union with `vibe` and `api`. |
| `frontend/src/components/account/credentialsBuilder.ts` | Build the mode and fallback fields. Select the native CN quota cell for supported Mistral targets. |
| `CreateAccountModal.vue:3275,4231,5753` | Mount/import the toggle. Reset it after pristine line 5753. Merge its fields into caller-owned credentials/extra. |
| `EditAccountModal.vue:1943,3449` | Mount/import the same component. Clone `extra` before edits and submit through existing account saves. |
| `CNProviderQuotaCell.vue` | Use the true module map, Mistral refresh identity, four stale guards, silent optional failures, and two native bars. |
| `frontend/src/composables/useModelWhitelist.ts` | Add the verified catalog and the six exact presets below. |
| `ModelIcon.vue`, `PlatformIcon.vue`, `platformColors.ts` | Add native Mistral branding and model matching. |
| `keyGroupProviders.ts`, `UseKeyModal.vue` | Make Mistral available through existing API-key usage instructions and provider selection. |
| `locales/en/admin/accounts.ts`, `locales/zh/admin/accounts.ts` | Add matching locale keys for modes, one fallback label, and wallet names. |

The protocol finalizers consume a request state that outlives no handler boundary.
Do not append Ops events from reaper goroutines.
For an upstream error with known billable usage, terminate with the partial result and record it once.
Do not use ordinary account failover to erase that attempt or repeat already visible execution.

Preserve all six preset pairs:

```ts
export const mistralPresetMappings: Record<string, string> = {
  'claude-opus-4-6': 'mistral-large-latest',
  'claude-sonnet-4-6': 'mistral-large-latest',
  'claude-haiku-4-5': 'mistral-small-latest',
  'gpt-5': 'mistral-large-latest',
  'gpt-5-mini': 'mistral-small-latest',
  'mistral-vibe-cli-latest': 'mistral-large-4'
}
```

Keep the agreed zero-edit boundaries: routes, credential-redaction owner, `gateway_tool_rewrite.go`, `openai_gateway_passthrough.go`, existing account API client, Wire files, build scripts, README, and existing submodules (`account.go` carries the generic `APIProtocolAnthropic` capability check, and `AccountUsageCell.vue` carries the 1-line relay-fallback guard).
The new backend files remain under their stated packages. Tests stay in the plugin's flat `tests/` directory.
Do not ship investigation fixtures or planning documents inside the production patches.
Regenerate the responsibility-scoped patch set (`0001`..`0006`) from pristine `v0.2.27`. Preserve the documented shared-context separation.

### Acceptance-relevant evidence and remaining implementation checks

This investigation reads pinned source and current official billing documentation.
It does not compile the proposed Go/TS code or implement production files.
Earlier binary benchmarks remain prior evidence. No production credential or public inference request ran here.

Implementation must exercise the changed contracts:

1. Check all three downstream protocols through the same ACP/synthetic-CC path.
2. Check exact effective system/user values, empty caller system, slash text, image pruning, and R1a tool associations.
3. Check both compaction forms and reject unknown native prefix changes before public forwarding.
4. Check physical usage once per attempt, cached tokens, missing usage, TTFT, model attribution, and request IDs.
5. Check mandatory usage submission, terminal partial results, and disconnect draining.
6. Check one shared retry budget and no replay after commitment or billable output.
7. Check multi-account worker routing, unique MCP aliases, late-call rejection, and cleanup-credit ownership.
8. Check upgrade failure, side-by-side cutover, active-stream drain, retained rollback, and cross-process collection locks.
9. Check locked quota identity, changed-snapshot CAS, semantic no-op suppression, and the documented ordering limit.
10. Check single/bulk identity clearing, partial billing observations, `0%` rendering, remount backoff, and stale replies.
11. Check standalone and combined strict patch application, then the existing standalone/combined build entry points.

The remaining acceptance choices are concrete.
Absolute no-op probe ordering needs a persisted fence or cross-replica serialization.
Exact local Mistral token admission needs verified model tokenization. Upstream context errors remain part of normal error handling.
Neither requirement can be proved by adding a random marker or an RFC3339Nano timestamp.

## Q6E. Verified error classifier and exact bulk hooks

All requested numeric codes appear in the official error glossary.
Direct `web_fetch` confirmed the complete table.
Search session `6db4bd6daf22` also used `get_sources`.
[Official error glossary](https://docs.mistral.ai/resources/error-glossary#common-error-codes).

| HTTP | Code | Official type |
| --- | --- | --- |
| 402 | 2300 | `billing_customer_monthly_spending_limit_reached` |
| 402 | 2302 | `billing_payment_failure` |
| 402 | 2303 | `billing_api_budget_exhausted` |
| 402 | 2304 | `billing_vibe_budget_exhausted` |
| 403 | 2305 | `billing_organization_inactive` |
| 403 | 2306 | `billing_api_tier_pending` |
| 403 | 2307 | `billing_spend_check_denied` |
| 402 | 2308 | `billing_wallet_depleted` |
| 402 | 2309 | `billing_spend_limit_org` |
| 402 | 2310 | `billing_spend_limit_workspace` |
| 402 | 2311 | `billing_spend_limit_user_group` |
| 402 | 2312 | `billing_spend_limit_user` |
| 402 | 2313 | `billing_spend_limit_api_key` |
| 402 | 2314 | `billing_no_api_budget_configured` |
| 429 | 1300 | `rate_limited` |
| 429 | 3505, 3801 | `backend_out_of_capacity` |
| 503 | 3505, 3801 | `internal_server_error` |

Most responses use a string `code`.
The OpenAI-compatible endpoint nests that error object under `error`.
The Agents and Conversations APIs can use numeric codes.
Accept both representations. Use the actual HTTP status for classification.
Unknown 402 errors require a temporary error path. They do not prove invalid credentials.

**Correct the wallet policy for 2300 and 2308.**
Code 2300 stops PAYG overage. Included monthly usage remains available.
[Official monthly overage cap](https://docs.mistral.ai/admin/billing-usage/subscriptions#monthly-overage-spending-cap).
Code 2308 stops requests beyond included usage when prepaid credits reach zero.
It does not prove that both included allowances are empty.
[Official credit consumption](https://docs.mistral.ai/admin/billing-usage/billing#credits-and-usage-consumption).

Use separate `overage_blocked` state for these codes.
Derive each wallet's eligibility from included allowance plus permitted overage.
Do not store either code as unconditional exhaustion of both wallets.
Code 2303 blocks included API budget. Code 2314 means no included API budget exists.
Code 2304 is the specific Vibe-budget fallback trigger.
Do not infer another fallback trigger from a generic billing error.

Code 1300 concerns organization request/token limits.
Codes 3505 and 3801 concern backend capacity.
Use bounded transient retry policy for capacity errors. Do not persist wallet exhaustion.
Codes 2309–2313 identify spend limits at distinct scopes.
Keep their raw code and scope in diagnostics.
Preserve 2302 as payment failure, separate from 2307 access hold.

### Exact baseline bulk and save signatures

```go
// backend/internal/repository/account_repo.go:3165
func (r *accountRepository) BulkUpdate(
    ctx context.Context, ids []int64, updates service.AccountBulkUpdate,
) (int64, error)

// backend/internal/service/admin_account.go:1002
func (s *adminServiceImpl) BulkUpdateAccounts(
    ctx context.Context, input *BulkUpdateAccountsInput,
) (*BulkUpdateAccountsResult, error)

// backend/internal/service/admin_account.go:595
func (s *adminServiceImpl) UpdateAccount(
    ctx context.Context, id int64, input *UpdateAccountInput,
) (*Account, error)

// backend/internal/repository/account_repo.go:459
func (r *accountRepository) UpdateWithAccountBillingSettings(
    ctx context.Context, account *service.Account,
    settings service.AccountBillingSettingsUpdate,
) error

// backend/internal/repository/account_repo.go:522
func (r *accountRepository) updateLockedAccount(
    ctx context.Context, client *dbent.Client, account *service.Account,
    settings service.AccountBillingSettingsUpdate,
) (*dbent.Account, error)
```

The real method name is `UpdateWithAccountBillingSettings`.
Do not use the shortened `UpdateWithBillingSettings` from older planning prose.

The repository bulk owner merges credential JSON at pristine lines 3235–3244.
It handles proxy clearing and replacement at lines 3181–3192.
Detect Mistral identity changes against the **merged** credentials, not the submitted partial credential map.
Add Mistral clearing while building that same SQL update.
Do not run a later `UpdateExtra` write.
The current `extraExpression` branch starts at line 3289.
Its nearby span is shared with the quota plugin.
Place a separate helper call before that branch, then verify patch context separation during implementation.
[Pinned bulk owner](https://github.com/Wei-Shaw/sub2api/blob/4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5/backend/internal/repository/account_repo.go#L3165-L3305).

### Concrete numeric classifier

Use the following classifier body in `ratelimit_mistral.go`.
Bound the error body before this call. Do not copy its raw text into the returned value.

```go
func classifyMistralUpstreamError(status int, headers http.Header,
    body []byte) MistralUpstreamError {
    out := MistralUpstreamError{HTTPStatus: status}
    var fields map[string]json.RawMessage
    if json.Unmarshal(body, &fields) == nil {
        code := fields["code"]
        var nested map[string]json.RawMessage
        if json.Unmarshal(fields["error"], &nested) == nil && nested["code"] != nil {
            code = nested["code"]
        }
        var integer int
        if json.Unmarshal(code, &integer) == nil {
            out.ProviderCode = integer
        } else {
            var text string
            if json.Unmarshal(code, &text) == nil {
                if parsed, err := strconv.Atoi(text); err == nil {
                    out.ProviderCode = parsed
                }
            }
        }
    }
    value := strings.TrimSpace(headers.Get("Retry-After"))
    if seconds, err := strconv.ParseInt(value, 10, 64); err == nil && seconds > 0 {
        // Bound arithmetic before conversion to time.Duration.
        if seconds > 24*60*60 { seconds = 24*60*60 }
        out.RetryAfter = time.Duration(seconds) * time.Second
    } else if until, err := http.ParseTime(value); err == nil {
        if delay := time.Until(until); delay > 0 {
            if delay > 24*time.Hour { delay = 24*time.Hour }
            out.RetryAfter = delay
        }
    }
    switch status {
    case http.StatusUnauthorized:
        out.Class = MistralErrorAuth
    case http.StatusPaymentRequired:
        switch out.ProviderCode {
        case 2304:
            out.Class, out.Scope = MistralErrorVibeBudget, "vibe"
        case 2303, 2314:
            out.Class, out.Scope = MistralErrorAPIBudget, "api"
        case 2300, 2308:
            out.Class, out.Scope = MistralErrorOverage, "overage"
        case 2302:
            out.Class, out.Scope = MistralErrorBothWallets, "payment"
        case 2309:
            out.Class, out.Scope = MistralErrorBothWallets, "organization"
        case 2310:
            out.Class, out.Scope = MistralErrorBothWallets, "workspace"
        case 2311:
            out.Class, out.Scope = MistralErrorBothWallets, "user_group"
        case 2312:
            out.Class, out.Scope = MistralErrorBothWallets, "user"
        case 2313:
            out.Class, out.Scope = MistralErrorBothWallets, "api_key"
        default:
            out.Class = MistralErrorUnknown
        }
    case http.StatusForbidden:
        switch out.ProviderCode {
        case 2305, 2306, 2307:
            out.Class, out.Scope = MistralErrorOrganization, "organization"
        default:
            out.Class = MistralErrorUnknown
        }
    case http.StatusTooManyRequests:
        if out.ProviderCode == 3505 || out.ProviderCode == 3801 {
            out.Class = MistralErrorCapacity
        } else {
            out.Class = MistralErrorRate
        }
    case http.StatusServiceUnavailable:
        if out.ProviderCode == 3505 || out.ProviderCode == 3801 {
            out.Class = MistralErrorCapacity
        }
    default:
        if status >= 400 && status < 500 {
            out.Class = MistralErrorRequest
        }
    }
    return out
}
```

`handleMistralUpstreamError` applies scoped actions:

| Class | Native cooldown namespace | Action |
| --- | --- | --- |
| Vibe budget | `mistral:vibe` | Block that wallet. Permit the one explicit `2304` fallback when API is eligible. |
| API budget | `mistral:api` | Block that wallet. Retain the Vibe route when it remains eligible. |
| Overage | `mistral:overage` | Block paid overage. Keep either included allowance eligible when available or not authoritatively exhausted. |
| Shared payment/spend or organization hold | `mistral:shared` | Apply the observed scoped hold to this account's eligible routes. Keep the numeric scope in safe diagnostics. |
| Rate | Existing temporary rate owner | Respect Retry-After. Do not mark either wallet exhausted. |
| Capacity | Existing bounded transient owner | Retry only within the shared replay policy. Do not persist a quota hold. |
| Unknown 402/403 | Existing temporary error owner | Return a fixed safe error. Do not permanently disable the account. |

A quota visibility failure never calls this inference error handler.
Overage is eligible only when the relevant plan flag permits it and no overage/shared hold applies.
Each wallet combines included allowance with that permitted overage.
Then evaluate `vibeEligible || (allowAPIFallback && apiEligible)` for Vibe modes.
For ACP, API-only eligibility still selects `LaneVibeACP` and sets `StartOnAPIWallet`.

Pass the service request's shared atomic retry token through `TurnRequest.TryReplay`.
The callback checks cancellation, committed output, and replayable state before `CompareAndSwap(false, true)`.
The direct wallet fallback and native reset wrapper use that same token.
Do not keep a separate independent egress retry budget.

`AttemptObservation.FirstTokenMs` measures physical send to first semantic provider output.
`OpenAIForwardResult.FirstTokenMs` measures gateway forward start to first semantic output, including ACP setup and any allowed retry.
Do not sum per-attempt TTFT values. Ignore role-only and usage-only events for semantic TTFT.
Provider reasoning tokens remain part of output tokens. Do not bill them as another output bucket.
Definitively rejected attempts have no accepted completion to bill.
Only accepted attempts with missing usage make aggregate accounting incomplete.

### Delivery record

The source investigations and design cover all six questions and all 13 production files.
The report includes official release digests, official beta billing schemas, source-linked wire behavior, concrete SQL, and Vue/TS contracts.
Production implementation remains a later stage of the existing planning task.

Final checks passed for report structure, all requested areas, and the five declared release digests.
The report contains balanced code fences and no merge markers.
The investigation directory `/tmp/mistral-6points-codex` was moved to Trash with `/usr/bin/trash`.
A subsequent check confirmed that the original temporary path no longer exists.
The Trellis task still has status `planning`.
Final `git status --porcelain=v1` exactly matches the initial status:

```text
?? .trellis/tasks/12-02-mistral-vibe-acp-plugin/
?? .vscode/
```


