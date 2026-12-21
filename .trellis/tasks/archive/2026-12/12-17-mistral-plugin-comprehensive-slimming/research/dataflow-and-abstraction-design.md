# Research: Mistral Data Flow and Abstraction Design

- Query: Fix the Stage 1 data flow and ownership contract before implementation.
- Scope: Mistral patches and tests, the two quota patch sections, the Decisions route, and the local v0.2.30 source.
- Date: 2026-12-17.
- Status: Planning. The source citations describe the current patch. An `After` entry describes the required design, not deployed code.

## Source key and census method

All line numbers below are physical lines in the named files. `V30` identifies `<tmp>/sub2api-v0230-probe`.

| Key | Source |
| --- | --- |
| M1 | `plugins/sub2api-mistral-provider/patches/0001-platform-catalog.patch` |
| M2 | `plugins/sub2api-mistral-provider/patches/0002-runtime-install.patch` |
| M3 | `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch` |
| M4 | `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` |
| M5 | `plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch` |
| M6 | `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` |
| P | `plugins/sub2api-quota-extension/patches/quota-extension.patch` |
| G | `plugins/gemini-decisions/patches/gemini-decisions.patch` |
| A | `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go` |
| S | `plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go` |
| H | `plugins/sub2api-mistral-provider/tests/test_mistral_handler_test.go` |
| R | `plugins/sub2api-mistral-provider/tests/test_account_repo_mistral_quota_test.go` |
| U | `plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts` |
| Q | `plugins/sub2api-quota-extension/tests/test_usage_cell.test.ts` |
| I | `plugins/sub2api-mistral-provider/tests/test_installer_test.go` |
| D | `.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/design.md` |
| AC | `.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/micro-collapse-anchors.md` |
| QR | `.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/quota-snapshot-and-account-fields.md` |

The census uses `rg` on declarations and `diff --git` sections, then checks each result against its surrounding source.
It counts named Go and TypeScript declarations and each changed Vue component once.
It includes local named declarations and modified upstream declarations. It does not count anonymous JSON shapes as named types.
`Platform` occurs in a hunk header, so a declaration-only search must also inspect hunk headers: M6:1366.
`OpenAIUsage` and `OpenAIForwardResult` are upstream dependencies, not declarations modified by these patches.

## 1. Complete Type and Abstraction Census

### Numeric summary

`Deleted` counts declarations removed without a replacement. `Merged` counts source declarations absorbed by an existing or new declaration.
`Moved in` and `Moved out` count declarations that change patch ownership. Renames retain one declaration.
The planned test owner for the common HTTP stub is S. A uses that stub in the same staged Go package.
The two A I/O fixtures merge into `acpIOFunc` in A. This fixes the test census for implementation.

| Patch or test | Before | Deleted | Merged / renamed | Moved in | Moved out | Added | After |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| M1 | 5 | 2 | 0 | 0 | 2 | 0 | 1 |
| M2 | 6 | 2 | 1 renamed | 0 | 1 | 1 | 4 |
| M3 | 22 | 4 | 0 | 1 | 0 | 0 | 19 |
| M4 | 11 | 1 | 0 | 2 | 0 | 0 | 12 |
| M5 | 4 | 1 | 0 | 0 | 0 | 0 | 3 |
| M6 | 17 | 3 | 0 | 0 | 0 | 0 | 14 |
| P #5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| P #27 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| G `routes/gateway.go` | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| A | 5 | 0 | 3 merged | 0 | 0 | 1 | 3 |
| S | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| H | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| R | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| U | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Q | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| I, frozen | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| Total | 75 | 13 | 3 merged, 1 renamed | 3 | 3 | 2 | 61 |

The totals count moved declarations once at each endpoint. The after count is `75 - 13 - 3 + 2 = 61`.
The rename and patch moves do not change the total. The three merged source declarations are the three A test types (`mistralTUpstream`, `acpErrReader`, `acpPartialWriter`). `acpStep` is retained as a compact 9-field struct rather than folded into `acpSession`. Note `acpBoundedBuf -> acpStderrBuf` is also renamed on move from `M2` to `M3` (counted once under `Moved out` / `Moved in`, while `M2`'s `1 renamed` is `acpInstallState -> acpInstallJob`).
The scopes in P and G above are only the authorized sections. Their other sections are outside this census.

### Production declarations

The table uses Go field names and types. A source reference plus the stated delta defines unchanged upstream fields exactly.
Lower-case Go names are package-private. JSON tags on exported fields remain part of the wire contract.

| Name | Kind | Before → after | Visibility | Action | Fields or signature after | Owner and lifecycle | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `mistralUpstreamError` | struct | M1:638 → M1 | package | SHRINK | `httpStatus, providerCode int`, `scope, message string` | Error parser, one upstream reply; reused via Scheme 1C slot | `retryAfter` dropped; parse `Retry-After` from preserved headers only at consumption. |
| `mistralRequestState` | struct | M1:574 → M4 | package | MOVE | `mu sync.Mutex`, `started time.Time`, `turn acpTurnResult`, `firstTokenMs *int`, `model, upstreamModel string`, `usedACP, returnedHTTPError, accountTest, retry, walletFallback bool` | Gateway, one logical forward | `started`/`model`/`accountTest` are immutable; `returnedHTTPError` is caller-only (no lock); `mu` guards concurrent fields. |
| `mistralRequestStateKey` | struct | M1:596 → absent | — | DELETE | — | Replace with comparable typed `(*mistralRequestState)(nil)`. | Private pointer type prevents collisions without an empty struct. |
| `openAIUpstreamRetryKey` | struct | M1:601 → absent | — | DELETE | — | Gateway state replaces the key. | `claimRetry` uses `state.mu`. |
| `mistralClientInputError` | struct | M1:626 → M4 | package | MOVE | `err error` | Gateway request conversion | Marks client input for HTTP 400 without altering `Error()`. |
| `acpArchSpec` | struct | M2:65 → absent | — | DELETE | — | Installer chooses supported architecture at its 3 use sites. | No runtime architecture registry remains. |
| `acpChild` | struct | M2:75 → absent | — | DELETE | — | Replaced by 6-tuple `(stdin io.WriteCloser, stdout, stderr io.ReadCloser, wait, kill func() error, err error)` from `startACPChild` / `acpCommand.start`. | Worker stores only `stdin`; other values go directly to goroutines and `AfterFunc`. |
| `acpCommand` | struct | M2:85 → M2 | package | SHRINK | `executable, loader, internalDir string` | Installer publishes it to a manager. | Derive `libraryDir = filepath.Dir(loader)`; keep captured `internalDir` for private GLIBC symlink safety. |
| `MistralACPInstallStatus` | struct | M2:138 → M2 | exported | SHRINK | Six exact fields and tags in the Go wire declarations below | Admin status response and active job | Status and zero progress always serialize. Optional values serialize when nonzero. |
| `acpInstallState` → `acpInstallJob` | struct | M2:151 → M2 | package | SHRINK | `status MistralACPInstallStatus`, `done chan struct{}`, `cancel context.CancelFunc`, `cmd acpCommand`, `err error` | One running job per root | Completed jobs leave the active map. |
| `acpBoundedBuf` → `acpStderrBuf` | struct | M2:1326 → M3 | package | MOVE | `mu sync.Mutex`, `data []byte` | One worker stderr tail, capped at 4096 bytes | Smoke output uses bounded reads and drain. Worker diagnostics need the tail. |
| `acpWriterFunc` | function type | absent → M2 | package | ADD | `func([]byte) (int, error)` | Download progress writer | It adapts the callback to `io.Writer`. |
| `acpRoundTripper` | function type | M3:124 → absent | — | DELETE | — | Direct `serveChat` uses `HTTPUpstream.Do`. | The proxy adapter is no longer needed. |
| `acpTapReader` | struct | M3:247 → absent | — | DELETE | — | Direct `serveChat` owns its line buffer and attempt. | One loop observes and forwards bytes. |
| `acpToolDef` | struct | M3:385 → M3 | package | KEEP | Exact fields and tags in the Go wire declarations below | Session setup, then MCP list | The MCP wire list needs the schema. |
| `acpToolCall` | struct | M3:391 → M3 | package | SHRINK | `id, name string`, `arguments json.RawMessage` | One caller tool call | The call survives a parked session. |
| `acpPendingCall` | struct | M3:397 → M3 | package | KEEP | `call acpToolCall`, `reply chan json.RawMessage` | One MCP request | A buffered reply joins the next request. |
| `nameEntry` | local struct | M3:485 → absent | — | DELETE | — | Sort `[]string` and call local `(norm string, truncated bool)` helper. | Removes local struct; distinct 2-tuple types prevent swap risk. |
| `acpWorkerState` | defined `uint8` | M3:888 → M3 | package | KEEP | `acpWorkerStarting`, `acpWorkerIdle`, `acpWorkerActive`, `acpWorkerParked`, `acpWorkerCleaning`, `acpWorkerRetiring` | Single worker registry, under `m.mu` | Six states unify starting reservation, live pool, and retiring cleanup ownership. |
| `acpStepPhase` | defined `uint8` | M3:898 → absent | — | DELETE | — | `acpStep.stepActive` and pointer identity replace it. | A separate step phase duplicates step ownership. |
| `acpModelCard` | struct | M3:914 → M3 | package | SHRINK | `maxContextLength int`, `supportsImages, reasoning bool` | Worker `models` map, under `m.mu` | Retains older model ID lookup on the same worker. |
| `acpTurn` | struct | M3:921 → M3 | package | KEEP | `requestID, model, system, thinking, toolChoice string`, `prompt []json.RawMessage`, `buildColdPrompt func(context.Context) ([]json.RawMessage, error)`, `tools []acpToolDef`, `maxOutputTokens int`, `temperature, topP *float64`, `parallelToolCalls *bool`, `card acpModelCard`, `configHash, prefixHash, resumePrefix string`, `resumeCalls []acpToolCall`, `resumeResults map[string]json.RawMessage`, `account *Account`, `targetURL, apiKey string`, `headers http.Header` | Single owned `*acpTurn` shared by `runTurn` and producer | Large prompt/builder/resume fields are cleared after consumption; `tools` are pre-validated/normalized by M4. |
| `acpAttempt` | struct | M3:945 → M3 | package | SHRINK | `statusCode int`, `requestID, finishReason, reportedModel, endpoint string`, `headers http.Header`, `usage OpenAIUsage`, `usageKnown bool`, `classified *mistralUpstreamError` | One physical upstream attempt | `classified` replaces `providerCode` and `errorMessage` (9 fields); `statusCode` retains 0, 3xx, and non-200. |
| `acpTurnResult` | struct | M3:957 → M3 | package | KEEP | `stopReason string`, `usage OpenAIUsage`, `usageKnown bool`, `attempts []acpAttempt`, `requestID string`, `toolCalls []acpToolCall` | One completed turn | It carries the measured total and attempts to the gateway. |
| `acpEmitFunc` | function type | M3:972 → M3 | package | KEEP | `func(context.Context, string, string, []acpToolCall) error` | One turn | It carries output and cancellation without a transport dependency. |
| `mistralACPManager` | struct | M3:974 → M3 | package | SHRINK | 17 fields in the manager/worker/session/step block below | One gateway manager | Single `m.mu` and single `workers []*acpWorker` slice. |
| `acpRPC` | struct | M3:997 → M3 | package | KEEP | Exact fields and tags in the Go wire declarations below | One ACP or MCP frame | It is the JSON-RPC wire envelope. |
| `acpRPCError` | struct | M3:1006 → M3 | package | KEEP | Exact fields and tags in the Go wire declarations below | One RPC failure | It preserves RPC error codes. |
| `acpWrite` | struct | M3:1014 → M3 | package | KEEP | `data []byte`, `ack chan error` | One queued worker write | The writer returns the transport result to a caller. |
| `acpWorker` | struct | M3:1019 → M3 | package | SHRINK | 21 fields in the block below | One child process | Protected by `m.mu` (plus standalone `stderr.mu`); 0 atomics, 0 `sync.Once`. |
| `acpRPCResult` | struct | M3:1065 → M3 | package | SHRINK | `done chan struct{}`, `reply acpRPC`, `err error`, `installSession *acpSession` | One outstanding RPC | The session pointer preserves publication order and identity without a callback. |
| `acpUpdate` | struct | M3:1072 → M3 | package | KEEP | `sessionID, kind, text string`, `byteSize int`, `hasUsage bool`, `usage OpenAIUsage`, `toolCallID, toolName string` | One queued session update | Pre-ID filtering and raw-byte accounting; post-metadata queues only text fields. |
| `acpSession` | struct | M3:1083 → M3 | package | SHRINK | 30 fields in the block below | One cold or resumed session | Protected by `m.mu`; `s.step = nil` clears whole active step on park. |
| `acpStep` | struct | M3:1151 → M3 | package | SHRINK | 9 fields in the block below | One active turn step, fresh per turn | Borrows `turn *acpTurn`; pointer equality replaces `stepGen`; never recycled. |
| `mistralRuntime` | struct | M4:74 → M4 | package | SHRINK | `mu sync.Mutex`, `manager *mistralACPManager`, `ready chan struct{}`, `result func() (*mistralACPManager, error)`, `cancel context.CancelFunc`, `closed bool` | One gateway instance | Closure tuple replaces `err`, isolating each startup attempt's result without a new struct. |
| `historyEntry` | local struct | M4:296 → absent | — | DELETE | — | `buildColdPrompt` closure captures `messages` slice directly. | Eliminates intermediate copied history slice (4 fields). |
| `mistralACPBody` | struct | M4:604 → M4 | package | KEEP | `*io.PipeReader`, `cancel context.CancelFunc`, `done <-chan struct{}`, `once sync.Once` | One streaming response | Close cancels and waits for the producer. |
| `mistralChatMessage` | struct | M4:1081 → M4 | package | KEEP | Exact fields and tags in the Go wire declarations below | One Chat Completions message | It preserves the accepted input and wire fields. |
| `mistralChatTool` | struct | M4:1093 → M4 | package | KEEP | Exact fields and tags in the Go wire declarations below | One declared tool | Its raw schema retains caller data. |
| `mistralChatToolCall` | struct | M4:1105 → M4 | package | KEEP | Exact fields and tags in the Go wire declarations below | One chat tool call | Its raw ID and arguments retain wire forms. |
| `mistralChatRequest` | struct | M4:1117 → M4 | package | SHRINK | `fields map[string]json.RawMessage`, `wireModel string`, `messages []mistralChatMessage`, `tools []mistralChatTool` | One decoded request | `model` dropped (read/trim `fields["model"]` at 2 uses); `fields` preserves unknown top-level parameters. |
| `mistralPart` | alias | M4:1269 → M4 | package | KEEP | `map[string]json.RawMessage` | One content part | Raw values preserve unknown content fields. |
| `mistralCCResponseNormalizer` | struct | M4:1873 → M4 | package | SHRINK | `source io.ReadCloser`, `reader *boundedSSELineReader`, `pending bytes.Buffer`, `seenTools map[int]bool`, `reverse map[string]string`, `terminal error`, `closeOnce sync.Once`, `closeErr error` | One HTTP response | `stream` and `frame` dropped (`reader != nil` selects SSE; `frame` is local to `Read`). |
| `mistralChatResponsesBody` | struct | M4:2136 → M4 | package | SHRINK | `source io.ReadCloser`, `reader *boundedSSELineReader`, `parser openAICompatSSEFrameParser`, `state *apicompat.ChatCompletionsToResponsesStreamState`, `account *Account`, `cacheReasoning func([]apicompat.ResponsesStreamEvent)`, `pending bytes.Buffer`, `sawFinish bool`, `terminal error` | One WebSocket bridge response | A non-EOF error overrides terminal EOF. |
| `OpenAIGatewayService` | upstream struct | M4:2322 → M4 | exported | KEEP | The complete v0.2.30 declaration at `V30/backend/internal/service/openai_gateway_service.go:467`, plus `mistral mistralRuntime` | Native gateway lifetime | The native gateway owns the manager (unchanged plugin delta). |
| `MistralQuotaSnapshot` | struct | M5:594 → M5 | exported | KEEP | `ConnectionKey string`, `ObservedAt time.Time`, `Updates map[string]map[string]any`, `RecoveredWallets []string` | One repository write command | 4 fields retained; `Updates` value narrows to nested wallet delta. |
| `mistralQuotaRepository` | interface | M5:605 → M5 | package | SHRINK | `UpdateMistralQuotaSnapshot(context.Context, *Account, MistralQuotaSnapshot) (map[string]any, error)` and `ClearMistralQuotaState(context.Context, int64) error` | Quota service boundary | Returns the saved clone; outer transaction controls commit. |
| `observation` | local struct | M5:725 → absent | — | DELETE | — | Caller fetches subscription, 1 goroutine fetches budget returning `(status, body)`, `wg.Wait()`. | Eliminates local struct, 2 channels, and 1 goroutine. |
| `budgetDetail` | local struct | M5:761 → M5 | local | KEEP | Exact fields and tags in the Go wire declarations below | One decoded wallet | Pointers preserve absent, zero, and false. |

The exact retained Go wire fields are below. `budgetDetail` remains local to the quota parser: M2:138–147, M3:385–389,997–1010, M4:1081–1113, M5:761–766.

```go
type MistralACPInstallStatus struct {
    Status          string `json:"status"`
    Progress        int    `json:"progress"`
    DownloadedBytes int64  `json:"downloaded_bytes,omitempty"`
    TotalBytes      int64  `json:"total_bytes,omitempty"`
    Step            string `json:"step,omitempty"`
    Error           string `json:"error,omitempty"`
}

type acpToolDef struct {
    Name        string          `json:"name"`
    Description string          `json:"description"`
    InputSchema json.RawMessage `json:"inputSchema"`
}

type acpRPC struct {
    JSONRPC string          `json:"jsonrpc"`
    ID      json.RawMessage `json:"id,omitempty"`
    Method  string          `json:"method,omitempty"`
    Params  json.RawMessage `json:"params,omitempty"`
    Result  json.RawMessage `json:"result,omitempty"`
    Error   *acpRPCError    `json:"error,omitempty"`
}
type acpRPCError struct {
    Code    int             `json:"code"`
    Message string          `json:"message"`
    Data    json.RawMessage `json:"data,omitempty"`
}

type mistralChatMessage struct {
    Role             string          `json:"role"`
    Content          json.RawMessage `json:"content"`
    ToolCalls        json.RawMessage `json:"tool_calls,omitempty"`
    ToolCallID       string          `json:"tool_call_id,omitempty"`
    Name             string          `json:"name,omitempty"`
    Prefix           bool            `json:"prefix,omitempty"`
    ReasoningContent json.RawMessage `json:"reasoning_content,omitempty"`
    Reasoning        json.RawMessage `json:"reasoning,omitempty"`
}
type mistralChatTool struct {
    Type     string `json:"type"`
    Function struct {
        Name        string          `json:"name"`
        Description json.RawMessage `json:"description,omitempty"`
        Parameters  json.RawMessage `json:"parameters"`
        Strict      json.RawMessage `json:"strict,omitempty"`
    } `json:"function"`
}
type mistralChatToolCall struct {
    ID       json.RawMessage `json:"id"`
    Type     string          `json:"type"`
    Index    json.RawMessage `json:"index,omitempty"`
    Function struct {
        Name      string          `json:"name"`
        Arguments json.RawMessage `json:"arguments"`
    } `json:"function"`
}
type budgetDetail struct {
    UsagePercentage *float64 `json:"usage_percentage"`
    InitialBudget   *float64 `json:"initial_budget"`
    ResetAt         *string  `json:"reset_at"`
    PAYGEnabled     *bool    `json:"payg_enabled"`
}
```

The manager, worker, session, and step fields below include the final 61-type deltas (17, 21, 30, and 9 fields): M3:974–995,1019–1051,1083–1128,1151–1166.
`OpenAIGatewayService` retains every v0.2.30 field at `V30/backend/internal/service/openai_gateway_service.go:467` and adds only `mistral mistralRuntime`.

```go
type mistralACPManager struct {
    ctx, closingCtx       context.Context
    cancel, cancelClosing context.CancelFunc
    upstream              HTTPUpstream
    root                  string
    server                *http.Server
    url                   string
    mu                    sync.Mutex
    command               acpCommand
    workers               []*acpWorker
    capacity              int
    availCh, closedDone   chan struct{}
    wg                    sync.WaitGroup
    closeOnce             sync.Once
    cleanupError          error
}
type acpWorker struct {
    ctx                           context.Context
    cancel                        context.CancelFunc
    stdin                         io.WriteCloser
    home, token, cap              string
    write                         chan acpWrite
    done                          chan struct{}
    session                       *acpSession
    closing                       bool
    stderr                        acpStderrBuf
    closed                        bool
    pending                       map[uint64]*acpRPCResult
    nextID                        uint64
    models                        map[string]acpModelCard
    state                         acpWorkerState
    leaseGen                      uint64
    parkedAt                      time.Time
    parkTimer                     *time.Timer
    activePromptID, activeAgentID string
}
type acpSession struct {
    accountID                      int64
    configHash                     string
    id                             string
    promptSent, promptCanceled     bool
    closed, retire                 bool
    prefixHash                     string
    events                         []acpUpdate
    queuedBytes                    int
    overflowErr                    error
    usageReported, usageCumulative OpenAIUsage
    usageKnown                     bool
    prompt                         acpRPCResult
    toolCalls                      map[string]string
    notify                         chan struct{}
    mcpToken, mcpAlias             string
    mcpList                        json.RawMessage
    mcpTools                       map[string]string
    singleCall                     bool
    pendingBatch, frozenBatch      []*acpPendingCall
    nextCallSeq, batchSeq          uint64
    batchTimer                     *time.Timer
    batchDeadline                  time.Time
    abortCh                        chan struct{}
    step                           *acpStep
}
type acpStep struct {
    stepActive                 bool
    inFlight                   int
    drainDone                  chan struct{}
    upstreamCtx                context.Context
    cancelUpstream, cancelEmit context.CancelFunc
    turn                       *acpTurn
    attempts                   []acpAttempt
    failure                    error
}
```

Every mutable manager, worker, session, and step field is owned by the single `m.mu` mutex (only `w.stderr` keeps its own standalone `mu` for memory-only 4096-byte tail writes). Methods and goroutines on workers and sessions receive `m` directly instead of storing back-pointers.
Initialize `mcpToken` before publishing the session under `m.mu`. It is immutable after publication. `acpStep` is allocated fresh per turn and never recycled; captured pointer equality (`capturedStep == s.step`) replaces `stepGen`, and `s.step = nil` clears the entire step on drain/park. `emitCtx` stays local to `runTurn`, and `mcpCatalog` is returned as a local string from session initialization to `startColdStep`.

`acpActiveJobs` has type `map[string]*acpInstallJob`. `acpLastErrors` has type `map[string]string`.
`acpVerifiedPaths` has type `map[string]os.FileInfo`. `acpInstallMu` owns all three maps and each job's mutable status.
The child OS locks remain necessary. They protect process termination and are distinct from the installer map lock: M2:1507,1606.

### TypeScript declarations and Vue components

| Name | Kind | Before → after | Visibility | Action | Fields or signature after | Owner and lifecycle | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `MistralACPInstallStatus` | interface | M6:48 → M6 | exported | SHRINK | `status: 'not_installed' \| 'downloading' \| 'extracting' \| 'installing_glibc' \| 'verifying' \| 'ready' \| 'failed'`, `progress: number`, `downloaded_bytes?: number`, `total_bytes?: number`, `step?: string`, `error?: string` | Admin API response | It matches the six-key Go DTO. |
| `FieldStatus` | alias | M6:505 → absent | — | DELETE | — | `runtime === null` means checking. | The server status is not copied. |
| `RuntimeState` | interface | M6:506 → absent | — | DELETE | — | `runtime` and `view` own the state and projection. | A second copy of the DTO is redundant. |
| `MistralWindow` | alias | M6:903 → absent | — | DELETE | — | Inlined into `MistralTier.window`. | Removes duplicate alias; guard narrows to `MistralTier['window']`. |
| `MistralTier` | interface | M6:904 → M6 | local | KEEP | `window: 'vibe' \| 'api'`, `used_percent: number`, `reset_at?: string` | Quota cell | Visible tier projection. |
| `KnownAccountPlatform` | alias | M6:1345 → M6:1346 | exported | KEEP | `'anthropic' \| 'openai' \| 'gemini' \| 'antigravity' \| 'grok' \| 'kimi' \| 'zhipu' \| 'deepseek' \| 'minimax' \| 'opencode_go' \| 'typesafe' \| 'command_code' \| 'cline' \| 'ollama_cloud' \| 'mistral'` | Native account types | The admin form recognizes the provider. |
| `Platform` | alias | `V30/frontend/src/utils/platformColors.ts:11` → M6:1366 | exported | KEEP | The same members as `KnownAccountPlatform`, plus `'composite'` | Native platform colors | The color records require this member. |
| `AccountUsageCell.vue` | component | M6:72 → M6 | component | KEEP | Existing upstream props and slots | Account list row | It mounts the Mistral cell. |
| `CreateAccountModal.vue` | component | M6:92 → M6 | component | SHRINK | Existing upstream props and events. Mistral state is listed below. | Create form | It owns mode, mount, and payload. |
| `EditAccountModal.vue` | component | M6:293 → M6 | component | SHRINK | Existing upstream props and events. Mistral state is listed below. | Edit form | It owns mode, mount, and payload. |
| `MistralACPRuntimeField.vue` | component | M6:487 → M6 | component | SHRINK | No `active` prop. Emits `update:blockReason: [reason: string]`. | Mounted ACP field | One computed view owns the projection. |
| `MistralAccountFields.vue` | component | M6:711 → M6 | component | SHRINK | `defineModel<boolean>({ default: false })` | Parent modal | The parent owns PayG visibility. |
| `MistralHoverTooltip.vue` | component | M6:740 → M6 | component | SHRINK | `text?: string` and default slot | One trigger | It owns its own listeners. |
| `MistralQuotaCell.vue` | component | M6:850 → M6 | component | SHRINK | `account: Account` | One account row | It owns live probe state and the snapshot view. |
| `ModelIcon.vue` | component | M6:1119 → M6 | component | KEEP | Existing upstream props | Native icon | It renders the provider mark. |
| `PlatformIcon.vue` | component | M6:1134 → M6 | component | KEEP | Existing upstream props | Native icon | It renders the provider mark. |
| `UseKeyModal.vue` | component | M6:1148 → M6 | component | KEEP | Existing upstream props and events | Native key modal | It exposes provider-specific use instructions. |
| `UsageProgressBar.vue` | component | P:2521 → P #27 | component | SHRINK | Existing upstream props and events. Reset tooltip state is listed below. | Quota extension | It owns the reset tooltip without a Mistral import. |

The exact upstream component contracts remain in their `V30/frontend/src/components/...` files.
The component rows count components as one unit each. They do not count each `defineProps` object as a named declaration.

### Editable and frozen test declarations

| Name | Kind | Before → after | Visibility | Action | Fields or signature after | Owner and lifecycle | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `mistralTUpstream` | struct | A:37 → S:25 | test package | MERGE | `mistralSvcUpstream` below | Shared staged service test package | One stub records requests for both suites. |
| `mistralFakeSession` | struct | A:153 → A | test package | KEEP | `mcpURL, mcpAuth, apiBase, model string`, `cancel chan struct{}`, `once sync.Once` | One fake ACP session | It models the child session. |
| `acpBarrierCtx` | struct | A:670 → A | test package | SHRINK | embedded `context.Context`, `onDone func()` | One cancellation test | It observes a wait without production hooks. Drop dead `onErr` and `Err()` (sole caller `A:1206` is deleted with `A:1105–1258`). |
| `acpErrReader` | struct | A:691 → `acpIOFunc` | — | MERGE | — | A I/O fixture | A function fixture can return bytes and an error. |
| `acpPartialWriter` | struct | A:702 → `acpIOFunc` | — | MERGE | — | A I/O fixture | The same function type implements `Read` and `Write`. |
| `acpIOFunc` | function type | absent → A | test package | ADD | `func([]byte) (int, error)` | One read or write fixture | It replaces two single-use structs. |
| `mistralSvcUpstream` | struct | S:25 → S | test package | KEEP | `HTTPUpstream`, `mu sync.Mutex`, `requests []*http.Request`, `bodies []string`, `respond func(int, *http.Request) (*http.Response, error)` | Shared staged service tests | 5 fields retained; `respond` widens to return `(*http.Response, error)` so `Do` records, closes/restores `r.Body`, and returns both values. |
| `mistralSvcRepo` | struct | S:53 → S | test package | KEEP | `AccountRepository`, `mu sync.Mutex`, `holds map[string]time.Time`, `limited time.Time`, `snapshot MistralQuotaSnapshot`, `resets, quotaWipe int` | One service test | It observes quota and hold writes. |
| `fakeState` | struct | I:34 → I | test package | KEEP | `Containers []container`, `Calls [][]string`, `Installed, Candidate, Mode, Current string`, `Restarts, SinceRestart int`, `Address string`, `BadBackup bool`, `Image string`, `VersionStdErr, Apple bool`, `Arch string` | Installer fixture | Frozen and untouched. |
| `fixture` | struct | I:274 → I | test package | KEEP | `i *installer`, `statePath string`, `out, errOut bytes.Buffer`, `cancel context.CancelFunc`, `ctx context.Context`, `source string` | Installer test | Frozen and untouched. |

H, R, U, and Q declare no named types in the inspected source. Anonymous test literals are fixture data.
The test staging code places A and S in their declared native package together: `plugins/sub2api-mistral-provider/tests/support.py:15-29`.
`mistralTUpstream.do` can return a transport error: A:37–43,80–84,496–497.
The shared stub must preserve that result. Update S callback signatures to return `(response, nil)`.
Adapt A callbacks to ignore the request count. Preserve A's ability to read or forward the original request body: A:334–340,417–421.
The existing S stub consumes the body without restoring it: S:33–42. Close the old body (`_ = r.Body.Close()`) and restore `r.Body = io.NopCloser(bytes.NewReader(body))` before the callback.
Update `mistralSvcRepo.UpdateMistralQuotaSnapshot` to return `(map[string]any, error)` and a saved clone: S:78–81, M5:605.

### Map ownership and lifetime

The table lists named maps and the temporary map groups that carry these flows. JSON literals remain local to their enclosing encoder.
The `Before` citations identify source maps. The `After` column identifies retained, changed, and deleted owners.

| Map or group | Before → after | Owner and lifetime |
| --- | --- | --- |
| `acpArchSpecs map[string]acpArchSpec` | M2:69 → DELETE | Installer selects architecture at the three use sites. |
| `acpInstallStates` | M2:165 → three maps described above | Installer owns all three per-root maps under `acpInstallMu`. |
| Windows environment `dedup map[string]string` | M2:1440 → M2 Windows process file | One environment block. Case-folded keys remove duplicates. |
| `acpInitializeParams map[string]any` and nested client maps | M3:906–910 → KEEP | Package lifetime. Treat the initialization payload as immutable. |
| `m.workers map[string]*acpWorker` | M3:989,1194 → DELETE | Replaced by single `m.workers []*acpWorker` slice under `m.mu` (linear lookup by `w.cap`). |
| `w.pending map[uint64]*acpRPCResult` | M3:1037,1390 → KEEP | Worker lifetime. `m.mu` owns outstanding RPC IDs. |
| `w.models map[string]acpModelCard` | M3:1038,1391 → KEEP | Worker lifetime. `m.mu` owns cards; preserves lookup for older model IDs on the same worker. |
| `s.toolCalls map[string]string` | M3:1109,1858–1867 → KEEP | Session lifetime. `m.mu` owns correlation; cleared to `nil` on session close (`M3:2084–2098`). |
| `s.mcpTools` | M3:549,575,1116 → `map[string]string` | Session lifetime. Map wire names to original names. The list JSON owns schemas. |
| `acpTurn.resumeResults map[string]json.RawMessage` | M3:936, M4:306–330 → KEEP | One resumed turn. The session consumes results for matching calls. |
| Tool-name `owners`, `used`, `result` | M3:490–507 → KEEP | One name allocation. They enforce distinct wire tool names (`seen` at M3:534 is removed; M4 pre-validates tools). |
| Tool list, model card, RPC replies, and callback payload maps | M3:76–80,700,2471–2478,2499–2503,2539,2699,2729–2732,2897–2905 → KEEP | One local response or request. Serialize them at that boundary. |
| `mistralVibeMetadata map[string]string` | M4:1059–1071 → KEEP | Package lifetime. Initialize once and read without mutation. |
| Request `fields`, `mistralPart`, and metadata | M4:1118,1269,1701–1707 → KEEP | One decoded request or part. Raw JSON preserves unknown fields. |
| Tool-ID `seen`, `usedWireIDs`, `reverseIDs`, `existingIDs`, `pendingByRaw`, `nextByRaw` | M4:479,1203,1504–1593 → KEEP | One validation or conversion. `reverseIDs` follows its response normalizer. |
| `normalizer.seenTools` and `normalizer.reverse` | M4:1879–1880 → KEEP | One response. The reader owns both maps. |
| Response envelope, choice, message, usage, and event maps | M1:703–711, M4:313,394–402,584–597,682–813,848–868,988,1967–1998,2226 → KEEP | One conversion, event, or HTTP response. Serialize or discard locally. |
| `Updates map[string]map[string]any` and saved wallet maps | M5:265,597,791–864 → nested delta and cloned saved object | One probe and one locked transaction. Missing, nil, and value have distinct meanings. |
| Account `current`, `credentials`, `holds`, and temporary policy maps | M5:140–158,240,631,696–699 → KEEP | One locked update or copy-on-write operation. Do not alias the saved wallet delta. |
| `autoProbeUntil: Map<string, number>` | M6:892 → KEEP | Module lifetime across quota-cell remounts. The browser event loop owns changes. |
| Fixture maps | A:95,169,228–263,524,557–568. S:56–67,93–98,157,273–282,412,651. H:27–34. R:35–43,82,127–160. I:168–187,695–699,840. | Test-only sessions, inputs, expected values, and hold state. I remains frozen. |

The active `acpStep` is owned by `s.step` under `m.mu` and cleared to `nil` when parked.

### Reactive state after the change

| Component | `ref` state | `computed` state | Watch and lifecycle |
| --- | --- | --- | --- |
| `MistralACPRuntimeField.vue` | `runtime: MistralACPInstallStatus \| null = null`, `starting: boolean = false` | `view` only | A synchronous immediate watch emits `view.blockReason`. A request token rejects stale replies. Unmount clears the poll and emits an empty reason. M6:500–528,608–681. |
| `MistralQuotaCell.vue` | `loading: boolean = false`, `error: string \| null = null`, `probeTiers: MistralTier[] \| null = null` | `visible`, `snapshotTiers`, `tiers`, `updatedAt`, `snapshotKey`, `connectionKey` (`autoProbeKey` is a plain function) | One `{ immediate: true, flush: 'sync' }` watch covers ID, connection, snapshot, and `updated_at`, incrementing `generation` immediately and resetting `loading` (auto-refresh queued/coalesced after sync updates; keep live bars on `updated_at`-only edits; release only matching debounce, not auth backoff). New requests and unmount also increment `generation`. `isCurrent()` is `reqGen === generation` alone. M6:886–1018. |
| `MistralAccountFields.vue` | `enabled` model, default false | None | The parent controls its mount. M6:717–739. |
| `CreateAccountModal.vue` | `mistralAllowApiFallback`, `mistralACPBlockReason` | `mistralApiKeyMode` | Runtime child mount and unmount own block-reason updates. M6:100–117,231–249. |
| `EditAccountModal.vue` | `mistralAllowApiFallback`, `mistralACPBlockReason` | `mistralApiKeyMode` | Runtime child mount and unmount own block-reason updates. M6:312–339,430–443. |
| `MistralHoverTooltip.vue` | `triggerRef`, `tooltipRef`: `HTMLElement \| null = null`, `visible = false`, `pos = { top: '', left: '', arrowLeft: '50%', below: false }` | None | A post-flush watch owns window listeners. M6:752–814. |
| `UsageProgressBar.vue` | `resetTriggerRef`, `resetTooltipRef`: `HTMLElement \| null = null`, `showResetTooltip = false`, `resetTooltipPos = { top: '', left: '', arrowLeft: '50%', below: false }` | `resetTooltipText`, plus unchanged native computations | A post-flush watch owns window listeners. P:2583–2639. |

The modal and progress-bar rows list the state changed by this task. Their native state stays at the cited v0.2.30 component.
`UsageProgressBar.vue` also retains `now = ref(new Date())` and the native `resetsAt` watcher.
Its native computed values are `labelClass`, `labelSizeClass`, `barClass`, `textClass`, `barWidth`, `displayPercent`, `shouldShowResetTime`, `formatResetTime`, `formatRequests`, `formatTokens`, `formatAccountCost`, and `formatUserCost`.
The clock runs at 60 seconds only when reset time exists. Mount and unmount add and remove the visibility listener: `V30/frontend/src/components/account/UsageProgressBar.vue:91–117`.

## 2. Patch Dependency DAG and Layering Boundary

Arrows point from a consumer to its dependency. File counts describe the planned patches after the moves.

```text
M4 gateway [13] -----> M3 session [3] -----> M2 install [5] -----> M1 catalog [20]
       |                    |                    |
       +--------------------+--------------------+-------------------> M1
M5 quota [8] --------------------------------------------------------> M1
M6 admin UI [25] --> HTTP contracts, not Go package imports
P #5 accounts --> native repository contract. P #27 --> native tooltip utility
G routes --> native gateway. G:931-932 changes import context only
```

The six Mistral patches own disjoint files. M2 gains the two M5 admin route files.
M5 keeps only its M1 dependency. M6 loses `mistralAccount.ts`: M6:1078.
Counts are M1 20, M2 5, M3 3, M4 13, M5 8, and M6 25.
The UI and quota extension share HTTP and upstream contracts, but neither imports the other's component.

| Symbol or contract | Owner after | Consumers | Evidence and boundary |
| --- | --- | --- | --- |
| `PlatformMistral`, catalog, pricing, mode and wallet rules | M1 | M2–M5 and native handlers | M1:13,25,256,299,340,454,485. |
| `MistralUsageSnapshotKey` | M1 | M1 and M5 | `design.md` §1, §2.2. Value is `mistral_usage_snapshot`. |
| `MistralQuotaConnectionKey`, `MistralQuotaIdentityKeys` | M1 | M4 and M5 repository/service | M5:569,588. M4:510. Seven credential keys form one identity. |
| `mistralProxyURL`, `withoutHTTPUpstreamProfile` | M1 | M3, M4, M5 as applicable | M3:181–185. M4:1075,1822. `design.md` §1. |
| `mistralRateLimitDiagnostic`, `mistralBudgetExhaustedReason`, `MistralRateLimitScopeKeys` | M5 | M5 service, repository, and native scheduling hooks | M1:306,318,560 move to M5. M5:73,924–936 consumes them. |
| `mistralUpstreamError`, `parseMistralError`, `redactMistralText`, `ensureMistralRequestIDHeader` | M1 | M2, M3, M4, M5 | M1:638,648,757,794. Redaction happens before errors leave the boundary. |
| `DefaultMistralModelIDs`, `isMistralModel`, `mistralAccountSettings`, `Account.mistralLane` and mode constants | M1 | Native catalog, pricing, scheduler, M4 and M5 | M1:299–349,454–560. Each name retains one service-package owner. |
| `acpCommand`, `ensureACPRuntime`, `cancelACPInstall`, `mistralACPRootDir` | M2 | M3 manager and M4 startup or shutdown | M2:85,210,486,540. M3:1227. M4:134–158. `acpChild` deleted (`startACPChild` / `acpCommand.start` return 6-tuple). |
| `mistralVibeVersion` | M2 | M4 HTTP user agent and metadata | M2:39. M4:1051,1069–1070. One pinned value remains. |
| `GetMistralACPInstallStatus`, `StartMistralACPInstall` | M2 | M2 admin handlers and M6 API | M2:386,440. M5:956–996. Both admin files move to M2. |
| `mistralModelCard`, `sensitiveHeaderValues`, `acpModelCard`, `acpToolDef`, `acpToolCall`, `acpTurn`, `acpTurnResult`, `mistralACPManager` | M3 | M4 gateway | M1:438,743. M3:385,391,914,921,957,974. M4:248–276,647. |
| `newMistralACPManager`, `mistralACPManager.runTurn`, `mistralACPManager.close` | M3 | M4 gateway runtime | M3:1180,2103,2752. M4:101,134,687. Manager owns worker lifecycle. |
| `mistralCanonicalJSON`, `normalizeACPToolSchema`, `mistralToolCallID` | M3 | M4 request and tool conversion | M3:403,414,439. M4:276,485–503,1462,1512. |
| `errACPBusy`, `errACPUpstreamTruncated`, `errACPEgressAborted` | M3 | M4 error classification | M3:30–32,881. M4:846,911–912. `errACPUpstreamRejected` is deleted. |
| Request state, history validation, client errors, model metadata and effort helpers | M4 | M4 entry points and native gateway hooks | M1:399–436,574–594,605–633,702–725 move to M4. `openAIUpstreamRetryKey` and `mistralRequestStateKey` deleted (use `(*mistralRequestState)(nil)`). |
| `MistralQuotaSnapshot`, `ErrMistralQuotaSnapshotStale`, `mistralQuotaRepository`, `MistralQuotaCredentialsEqual`, `StripMistralModelRateLimits` | M5 | M5 service and repository | M5:594–605,619,630. The repository method returns the saved clone. |
| Six-key ACP wire status and two endpoints | M2 server / M6 client | Admin UI | M5:956–996. M6:48–69. Envelope remains native. |
| Scheme 1C error slot (`(**mistralUpstreamError)(nil)`) | M1 type / M4 writer / M5 consumer | M4 forward, M5 rate-limit policy | Single `errSlot := new(*mistralUpstreamError)` in `ctx` and (when `c != nil && c.Request != nil`) `c.Request.Context()`, restored in finalizer. Zero new interfaces or upstream files. |
| `getTooltipPosition` | Upstream frontend utility | M6 tooltip and P #27 | M6:749,761. P:2573,2599. Each component owns listeners. |

Keep the four v0.2.30 boundaries: video routing before Mistral, video scheduler projection before Mistral, native video clears before quota clears, and the Decisions `context` import.
The source anchors are M4:2279, M5:339, P:578, G:931, and `V30/backend/internal/service/openai_gateway_forward.go:23`.
Set the seven build workflow defaults to v0.2.30: D:11 and `implement.md:7`.

**Exact symbol moves & import updates**:
- M1 → M3: `mistralModelCard`, `sensitiveHeaderValues`.
- M1 → M4: `mistralRequestState`, `mistralClientInputError`, `M1:605–633,702–725`, `mistralModelMetadata`, `mistralEffortOrder`, `mistralCoerceEffort`. Drop `openAIUpstreamRetryKey` and `mistralRequestStateKey` (use `(*mistralRequestState)(nil)`).
- M1 → M5: `mistralRateLimitDiagnostic`, `mistralBudgetExhaustedReason`, `MistralRateLimitScopeKeys`.
- M4/M5 → M1 (`mistral.go`): `MistralUsageSnapshotKey = "mistral_usage_snapshot"`, `withoutHTTPUpstreamProfile`, `MistralQuotaConnectionKey`, `MistralQuotaIdentityKeys` (internal `[7]string`), shared `mistralProxyURL`.
- M5 → M2: `routes/admin.go`, `mistral_acp_handler.go` (drop L986, 993 comments). Within M2: move `buildWindowsEnvBlock` → `mistral_acp_proc_windows.go` (drop stale M2:1434–1435 comment; destination needs `"os"`, `"slices"`, `"unicode/utf16"`).
- Imports: `"crypto/sha256"` M5 → M1; drop `"io"`, `"sync"`, `"sync/atomic"`, `"tidwall/gjson"` (M1), `"net/http/httputil"`, `"log"`, `"sync"` (M3 egress), `"sync/atomic"` (M3, M4); keep `"compress/gzip"` (M2:1284) and `"fmt"` (M5:522).

## 3. Complete End-to-End Data Flow

### Flow 1: ACP runtime resolution, installation, and admin polling

```text
GET status --+--> active job -> verified PATH -> managed marker -> saved error -> not_installed
             |
POST install +--> join or start admin job ----+
gateway manager --> join or start lazy job ----+--> PATH smoke -> managed probe
                                                    -> mkdir -> verify / GLIBC / download
job result -> status DTO -> runtime + starting -> view -> synchronous blockReason emit
                                         |                 |
                                         +-- 500 ms poll --+--> unmount stops poll
```

| Stage | File and symbol | Input | Output | Owner and lock | Failure and cancellation |
| --- | --- | --- | --- | --- | --- |
| Routes | M5:956–996 → M2 | Admin GET or POST | Native response envelope containing the status DTO | Admin handler | GET has no process, job, write, or cache eviction. |
| GET | M2:386, `design.md` §2.1 | Root and existing maps | Active snapshot, verified PATH, managed marker, prior error, or `not_installed` | `acpInstallMu` for map snapshots | A non-ENOENT managed stat failure becomes a redacted `failed` status. |
| POST | M2:440, `design.md` §2.1 | Root and admin request | Existing job or one detached admin job | Reuse 1 preflight `LookPath` (stale-cache lookups 3→2); recheck `acpActiveJobs` under `acpInstallMu` after filesystem work | Job has a 10-minute deadline. Joining a non-admin job does not promote it. |
| Lazy start | M3:1180–1228, M4:85–127 | Manager context and root | Existing or new `acpCommand` | Runtime startup and root job | Manager startup owns the non-admin job. A request can stop waiting without canceling the shared manager. |
| PATH probe | M2:798–825,1353–1399, AC:35 | `LookPath`, file identity, `--version` | Direct command only for one exact 3.2.0 token and unchanged file | Job, no installer lock during process or filesystem work | Mismatch falls through. Parent cancellation or deadline stops resolution. |
| Managed probe | M2:334–360, AC:36 | Executable and `.acp-verified` | Native or private-loader command | Job or read-only GET | ENOENT means absent. Other stat errors return a failure. |
| Managed install | M2:670–795,829–867 | Root and admin flag | Verified binary and marker | Job, with identity checks around promotion | Private GLIBC applies only to qualifying managed Linux failures. Only admin replaces a broken managed binary. |
| Progress and completion | M2:280–305,558–647, `design.md` §2.1 | Progress and final command or error | Published status, command, and closed `done` | `acpInstallMu` | Recover panic. Exclude `context.Canceled` from saved errors. Record an admin `DeadlineExceeded`. Redact failures. |
| Stop | M2:538–555, `design.md` §2.1 | Root and shutdown context | Cleared error and PATH cache, canceled job, bounded wait | Cancel the current job under the lock. Wait after unlock. | A canceled PATH smoke cannot fall through to managed install. |
| UI | M6:608–681, `design.md` §3 | Six-key wire status and POST state | One `view`, gate, and optional poll | Mounted component | Assign `runtime.value = next` before clearing `starting.value`. A stale token cannot publish. |

The job closes `done` after it stores `cmd` and `err`. Close publishes those values to all waiters.
The finalizer removes the job only if the map still points to that job. It captures and clears `cancel` under the lock.
It invokes the captured cancel function after unlock. A successful result clears the saved error.
For a verified PATH result, it stores the file identity. For a managed result, it removes a stale PATH identity.

| Event | Job or status transition | Observer |
| --- | --- | --- |
| No candidate or marker | `not_installed` → `downloading` on POST | Status response |
| PATH candidate or unmarked managed executable | `not_installed` or `failed` → `verifying` | Status response |
| Release data | `downloading` → `extracting` → `verifying` | Status response |
| Managed Linux needs private libraries | `verifying` → `installing_glibc` → `verifying` | Status response |
| Verification succeeds | active → `ready` at 100 | Status response and manager |
| Admin job fails | active → `failed`, with redacted error | Later GET |
| Job is canceled | active → no saved error | Waiters get cancellation |
| Admin deadline expires | active → `failed`, with redacted deadline error | Later GET |

The UI has eight runtime values, including `null`. Each row below shows both values of `starting`.
The status label, tone, progress, and failure alert follow `runtime`. The action and gate retain M6:559–606 behavior.

| Runtime | `starting = false` | `starting = true` |
| --- | --- | --- |
| `null` | Checking label. Download action, disabled with checking hint. Checking gate. No progress. | Checking label. Downloading action, disabled with checking hint. Checking gate. No progress. |
| `not_installed` | Download action. Install-required gate. No progress. | Downloading action, disabled. Installing gate. No progress. |
| `failed` | Retry action. Error gate and alert. No progress. | Downloading action, disabled. Installing gate. Existing alert remains. |
| `downloading` | Downloading action, disabled. Installing gate and progress. | Same. |
| `extracting` | Installing action, disabled. Installing gate and progress. | Downloading action, disabled. Installing gate and progress. |
| `installing_glibc` | Installing action, disabled. Installing gate and progress. | Downloading action, disabled. Installing gate and progress. |
| `verifying` | Installing action, disabled. Installing gate and progress. | Downloading action, disabled. Installing gate and progress. |
| `ready` | No action or progress. Empty gate. | Same. |

For active statuses, `starting = true` exists only during the synchronous assignment sequence after a POST resolves.
Vue batches DOM updates. The synchronous gate watcher must still see the correct gate during this interval.
The table exposes the current action-label precedence at M6:583–594 (preserved in `design.md` §3).
The checking case also uses the downloading button label when `starting` is true: M6:583–585,692–699.

The status label keys are `acpStatusChecking`, `acpStatusNotInstalled`, `acpStatusDownloading`, `acpStatusExtracting`, `acpStatusInstallingGlibc`, `acpStatusVerifying`, `acpStatusReady`, and `acpStatusFailed`: M6:533–542.
The GLIBC label receives `step`. Checking and active statuses use the primary tone. Not installed uses gray, ready uses green, and failed uses red: M6:543–557.
The checking hint takes precedence in the disabled action and submit gate. Ready clears the gate even when `starting` is true: M6:559–581. Keep the two distinct i18n keys `acpInstallingHint` (disabled action tooltip, M6:564) and `acpInstallingSubmitHint` (submit gate reason, M6:576) across all active/`starting` cells above.

The progress view clamps the percent to 0–100. A known total shows percent and both byte values.
An unknown total with downloaded bytes shows the byte count. Otherwise it shows the percent, including `0%`: M6:595–606.
The status watcher starts before the initial GET. It emits with `{ immediate: true, flush: 'sync' }`.
On a current reply or failure, update `runtime`, then clear `starting`. Poll only an active status every 500 ms.
Unmount increments `requestToken`, clears the timer, and emits an empty block reason.

### Flow 2: ACP manager, worker pool, and session lifecycle

```text
gateway runtime -> manager -> resolve command -> reserve capacity -> worker
                                  |                                  |
                                  +--> single m.workers slice <------+
                                  Starting -> Idle -> Active -> Parked -> Active
                                                        \-> Cleaning -> Idle or Retiring -> removed
worker stdout / stderr / writer / waiter -> session and RPC state
request -> cold session OR matching parked session -> step -> drain -> park / cleanup
shutdown -> closingCtx -> stop admissions -> cleanup -> m.ctx -> server and workers stop
```

| Stage | File and symbol | Input | Output | Owner and lock | Failure and cancellation |
| --- | --- | --- | --- | --- | --- |
| Lazy manager | M4:74–127 | First ACP request | One shared manager or error | `mistralRuntime.mu` and per-attempt `(ready, result)` closure tuple | Each waiter captures `ready` & `result` under `rt.mu` and calls `result()` only after `<-ready`. Failed startup is retryable without overwriting an earlier waiter's result. |
| Capacity | M3:1180–1241,2255–2410 | Memory limit and request | Single `m.workers []*acpWorker` slice, at most `min(4, max(1, memoryGiB))` workers with `state != retiring` | `m.mu` | Reserve initial & spawned workers by appending `acpWorkerStarting` and calling `m.wg.Add(1)` under `m.mu`. Generate 32-byte `cap`/`token` outside `m.mu` only when spawning; verify `cap` uniqueness under `m.mu` (retry unlocked on collision, fixes M3:1266–1268). Release reservation on every failure. |
| Worker | M3:1244–1281,1373–1442 | Command, home, credentials, capability | Four worker goroutines and one process (6-tuple from `startACPChild`) | `m.mu` owns all worker/session/step state; `w.stderr.mu` is standalone | `context.AfterFunc` kills the child. Wait runs concurrently with pipe drains and closes `w.done` before waiting on `m.availCh` when `state == starting`. |
| Cold | M3:1518–1533,2217–2252,2426–2563 | `*acpTurn` and idle worker | Published session, `mcpCatalog` local, prompt | `m.mu` (create step child contexts outside `m.mu`) | Setup failure cleans the session and releases the worker. `w.models` retains model cards under `m.mu`. |
| New-session reply | M3:1635–1724,1783–1795,1934–1963,2478–2498 | Reply to `session/new` | Valid session ID installed before later stdout frames | Parse reply unlocked; `takePending` + `installID` in one `m.mu` critical section | A reply error, empty ID, closed session, or overflow fails setup before result publication. |
| Resume | M3:1551–1573,2318–2327,704–728 | Account, config, prefix, exact pending calls | Same session, fresh `*acpStep`, released MCP replies | Match, claim, and attach `s.step` in one `m.mu` section; send replies unlocked | Reads `s.prefixHash` and `s.frozenBatch` directly under `m.mu` (no `parkedPrefix`/`parkedCalls` copies). Mismatch takes cold path. |
| Admit and drain | M3:1992–2075,2634–2667,2800–2865 | Matching affinity and `*acpStep` pointer | Attempts and a sealed turn result | `m.mu` owns `stepActive`, `inFlight`, `drainDone` | Captured pointer equality (`capturedStep == s.step`) replaces `stepGen`. Drain timeout cancels upstream, closes worker, and waits for admitted attempts. `s.step = nil` after drain. |
| Park or cleanup | M3:2566–2615,2668–2691 | Completed turn and tool calls | Parked lease or cleaned worker | `m.mu` (6 lock pairs → 2) | Publish `prompt.done`, transport failure, overflow, and send failure under `m.mu` (claiming cleanup if parked), eliminating M3:2684–2686 post-park check and M3:712 gap check. Stale `parkTimer` rejected via `leaseGen`. |
| Shutdown | M3:2752–2797 | Shutdown context | Closed manager or deadline error | `m.closeOnce`, `m.closingCtx`, then `m.ctx` | Call `m.cancelClosing()` outside `m.mu`. Join `m.wg` (covering all `starting`, `cleaning`, and `retiring` owners) before closing server and canceling `m.ctx`. |

The four long-lived worker goroutines are stdout reader, stderr reader, writer, and process waiter.
The former exit observer moves into the waiter. When exit occurs while `state == acpWorkerStarting`, the waiter closes `w.done` first and then waits on `m.availCh` until startup succeeds or retires, preventing startup failures from being reported as unexpected exits.
The former kill watcher becomes `context.AfterFunc`. Its callback is separate from the four long-lived goroutines.

For `session/new`, the caller sets `acpRPCResult.installSession` to the specific session before `startCall` registers it.
Use `startCall(ctx context.Context, method string, params any, result *acpRPCResult) (enqueued, canceled bool, err error)`.
If `result.done == nil`, `startCall` allocates `make(chan struct{})`; otherwise it reuses the caller's pre-allocated channel (such as `&sess.prompt` at M3:1528).
If registration fails before insertion (M3:1635–1659), close `result.done` with the registration error without calling `failPending` and return `(false, false, regErr)`. When `send` succeeds (`sendErr == nil`), return `(true, false, nil)`. When `send` returns `sendErr != nil`, `startCall` samples `ctxErr := ctx.Err()` **once** (`canceled = ctxErr != nil`) so one cancellation decision governs both pending removal and caller prompt flags (matching the single `switch` at M3:2546–2559): if `enqueued && canceled`, leave the pending entry open (do not call `failPending`) and return `(true, true, ctxErr)`; otherwise call `failPending(id, sendErr)` under `m.mu` and return `(false, true, ctxErr)` when `!enqueued && canceled`, or `(enqueued, false, sendErr)` when `!canceled`.
For `session/prompt` in `startColdStep` (M3:2539–2563), never call `setupCtx.Err()` a second time — branch strictly on the returned `(enqueued, canceled, sendErr)`: when `sendErr == nil`, keep `sess.promptSent = true` and leave `sess.retire` unchanged (M3:2561–2563); when `sendErr != nil && canceled && enqueued`, keep `sess.promptSent = true` and return `errACPManagerStopped` (if `m.isClosing()`) or `sendErr` immediately without entering `runTurn`'s `select`; when `sendErr != nil && canceled && !enqueued`, set `sess.promptSent = false` and `sess.retire = false` and return `errACPManagerStopped` or `sendErr` (M3:2548–2554); when `sendErr != nil && !canceled` (including registration failure, where `enqueued` is `false`), set `sess.promptSent = false` (M3:2551) and `sess.retire = enqueued` (never retiring a healthy worker on pre-enqueue or registration errors) and return `sendErr` (M3:2539–2559).
Other `call` operations allocate their own `acpRPCResult`, return `err` immediately when `startCall` returns `err != nil`, and otherwise wait in a cancellable `select` on `<-result.done` and `<-ctx.Done()` (preserving M3:1701–1724, including the 90-second initialization deadline at M3:1269–1273).
The stdout reader parses the reply unlocked, then calls `takePending` and installs the ID on that specific session in one `m.mu` critical section before closing `done` or reading the next frame.
This preserves `beforePublish` ordering without a function callback field.

**Shared `*acpTurn` reference release**: `runTurn` and the streaming producer share a single owned `*acpTurn` (not by value). On resume match, clear `turn.buildColdPrompt = nil` and `turn.prompt = nil` right after `acquireTurn`, and clear `turn.resumeResults = nil` right after `beginResumedStep` delivers replies. On cold miss, clear `turn.resumeResults = nil` right after `acquireTurn`, `turn.buildColdPrompt = nil` after building, and `turn.prompt = nil` right after `startColdStep` sends it.

| Worker state | Event and condition | Next state |
| --- | --- | --- |
| Starting | `initialize` succeeds under `m.mu` | Active (for requester) or Idle (signal `availCh`) |
| Starting | Startup fails or canceled | Retiring (or removed if no home/process) |
| Idle | A cold request claims the worker | Cleaning during acquisition, then Active |
| Active | A tool batch can be resumed and lease matches | Parked |
| Active | No valid park, failure, cancellation, or shutdown | Cleaning |
| Parked | Account, configuration, prefix, and exact calls match | Active |
| Parked | TTL, mismatch eviction, prompt exit, overflow, or shutdown | Cleaning |
| Cleaning | Session closes and worker remains healthy | Idle |
| Cleaning | Worker fails, cleanup fails, or manager closes | Retiring (frees capacity slot immediately; single cleanup owner) |
| Retiring | Child closed and home directory removed | Removed from `m.workers` slice |

`stepActive` admits new egress only when `capturedStep == s.step` (fresh `*acpStep` per turn, never recycled). Admission increments `inFlight` while holding `m.mu`.
Drain clears `stepActive` under `m.mu`. A final attempt decrements `inFlight` and closes a waiting `drainDone` at zero.
The owner seals results only after drain and sets `s.step = nil`. A stale handler holding an earlier `*acpStep` pointer fails admission before upstream I/O.

### Flow 3: ACP tool calls, MCP batches, and direct egress

```text
vibe-acp -> POST /mcp/{cap} -> token + method checks -> pendingBatch
                  |                                      |
                  |                timer / deadline -> freezeLocked -> notify
                  +--> answerCallback allowlist         |
caller tool results -> resumed step -> buffered MCP replies
vibe-acp -> POST /w/{cap}/v1/chat/completions -> upstream -> 32 KiB copy/observe loop
         -> attempt + usage -> runTurn -> inline JSON OR pipe + streaming body
```

| Stage | File and symbol | Input | Output | Owner and lock | Failure and cancellation |
| --- | --- | --- | --- | --- | --- |
| MCP admission | M3:738–835 | Capability, bearer, RPC | Notification, tool list, or pending call | Single `m.mu` capture (lookup + token/closed), then enqueue after body decode (3 → 2 lock pairs) | Reject unknown capability, token, oversized body, closed session, unknown tool, or non-object arguments. |
| Batch | M3:595–690,704–728 | One or more pending calls | Frozen call list and a `notify` wake | `m.mu` | A quiet timer and absolute batch deadline bound batching. Disconnected caller removes only from `pendingBatch`, never `frozenBatch`. `frozenBatch` must not share a backing array with `pendingBatch`. |
| Permission | M3:2871–2907 | ACP callback | `allow_once` for code-mode or this session's named MCP tools | `m.mu` for session identity and allowlist | Deny unknown methods, tools, or session IDs. |
| Chat admission | M3:128–170,2800–2837 | Worker capability, affinity, JSON body | One admitted attempt | Single `m.mu` capture (lookup + session + `beginEgress`), then admission after body read (4 → 2 lock pairs) | Reject inactive or stale `*acpStep` pointer, invalid JSON, body over 32 MiB, and excess attempts. |
| Upstream | M3:177–240 | Sanitized target, headers, account proxy | Status and response body | One attempt | Disable redirects. Register `context.AfterFunc(ctx, resp.Body.Close)` for any non-nil `resp.Body` (including non-200 64 KiB error-body reads). Classify non-200 errors once into `acpAttempt.classified *mistralUpstreamError` (Scheme 1C). |
| Direct copy | M3:245–342, `design.md` §2.2 | Stream bytes | Unchanged bytes plus `observeACPChunk` data | One request-local loop | Use 32 KiB reads. Flush a partial final line on `(0, io.EOF)`. Return after forwarding `[DONE]`. EOF without it is truncated. |
| Account | M3:2912–2946,2029–2075 | Observed events and attempts | Request ID, finish reason, and accumulated `OpenAIUsage` | Active `acpStep` under `m.mu` | Store one terminal result. Non-client cancellation preserves its cause. |
| Gateway output | M4:647–834, `design.md` §2.2 | Turn output | Inline JSON for `!stream`, `io.Pipe` and `mistralACPBody` for stream | Gateway turn | Pipe close cancels the producer and waits at most 10 seconds. Before-output errors remain eligible for fallback. |

Keep an incomplete SSE line across reads. The parser accepts CRLF and `data:` with optional surrounding whitespace.
It passes each complete payload to `observeACPChunk`. It forwards bytes before it returns on the completion marker.
`freezeLocked` changes the queue and signals `notify` under `m.mu`. The turn loop checks the frozen batch after every wake.
A one-slot `notify` can coalesce wakes because the state remains in the session until the turn consumes it.

| Batch state | Event | Next state |
| --- | --- | --- |
| Empty | First valid tool call | Pending. Start the quiet timer and absolute deadline. |
| Pending | More calls before freeze | Pending. Reset the quiet timer without moving the absolute deadline. |
| Pending | Single-call mode, quiet timer, deadline, or egress freeze | Frozen. Signal `notify`. |
| Frozen | More tool calls | Keep them in `pendingBatch` for the next batch. |
| Frozen | Matching resumed turn | Reply to frozen calls. Start the pending batch timer if needed. |
| Any | Session closes | Stop timer, close `abortCh`, and release waiters. |

### Flow 4: Gateway routing, fallback, normalization, and billing

```text
Responses / Anthropic / Chat / WS bridge
      -> native video branch first when present -> Mistral request state
      -> lane selection -> ACP or HTTP -> optional 402/2304 PayG retry
      -> JSON/SSE normalization -> finalizer -> aggregate billing
```

| Stage | File and symbol | Input | Output | Owner and lock | Failure and cancellation |
| --- | --- | --- | --- | --- | --- |
| Entry | M4:2265–2272,2279–2311,2370–2412 | Native endpoint and account | One Mistral forward state | Gateway | In `Forward`, keep `openaivideo.File(ctx)` ahead of the Mistral hook. Invalid history returns HTTP 400. |
| Lane | M1:454–560 | Mode, nested wallet, fallback setting, holds | `vibe_http`, `vibe_acp`, PayG, or blocked | Account policy | Preserve unknown PayG, zero budget, reset expiry, and 15-minute fallback. |
| Send | M4:1727–1800 | Parsed request, current lane | `(*http.Response, *mistralUpstreamError, error)` from `forwardViaMistralACP` | `state.mu` for concurrent claims; `returnedHTTPError` is caller-only (no lock) | At most two lane iterations. Fall back once only on 402/2304, permitted fallback, no measured billable use, and live context. Reuse `duplicateToolName` on ACP→PayG only when ACP checked (preserve `tool_choice: none` skip). Scheme 1C writes `*errSlot` (key `(**mistralUpstreamError)(nil)`) only from the sender, cleared pre-send/lane and on fallback; also wrapped onto `c.Request.Context()` when `c != nil && c.Request != nil` (restored in finalizer) for 402/2303 compat handlers. |
| Retry | M4:2350–2368, `design.md` §2.2 | Request state and connection reset | One retry claim | `state.mu` and `claimRetry()` | Never retry after response commitment or after the retry claim. |
| Normalize | M4:1869–1985 | HTTP JSON or SSE | OpenAI-compatible bytes | Response body | Keep unchanged frames byte-for-byte. `normalize` returns `([]byte, bool, error)`. Only EOF may flush a partial frame. |
| WS bridge | M4:2094–2246 | Chat stream | Responses SSE frames | `mistralChatResponsesBody` | One terminal error. A non-EOF error overrides `io.EOF`. |
| Finalize | M4:927–980, M3:2704–2713 | Attempts, usage, first token, errors | Native `OpenAIForwardResult` | Forward finalizer under the request-state lock | Preserve account and lane errors. Avoid billing a failed replay twice. |

`TurnUsages` is a field of `OpenAIForwardResult`, not `OpenAIUsage`: `V30/backend/internal/service/openai_gateway_service.go:249`.
The service-tier fields belong to `OpenAIUsage`: `V30/backend/internal/service/openai_gateway_service.go:225`.
Mistral leaves the new fields at zero. The native billing path uses aggregate usage when `TurnUsages` is empty: `V30/backend/internal/service/openai_gateway_usage.go:861`.
The normalizer constructor sets `reader` only for streaming responses. M4:1886–1887 currently constructs it for both modes.

| State | Event | Next state |
| --- | --- | --- |
| Initial lane | Valid response or non-fallback failure | Terminal |
| Vibe lane | 402/2304, fallback enabled, no measured usage, context live | Claim fallback under `state.mu`, then PayG |
| PayG | Any result | Terminal |
| Any lane | Connection reset before commitment and retry unclaimed | Claim the single retry under `state.mu` |

### Flow 5: Quota snapshot, rate limits, and v0.2.30 persistence

```text
quota cell -> current connection key -> validated billing URLs -> singleflight
           -> budget + subscription -> wallet deltas -> proxy lock -> account lock
           -> merge snapshot -> guarded jsonb_set -> outbox/cache -> local account.Extra
admin edit/bulk/reset -> preserve or clear the one managed snapshot and scoped holds
```

| Stage | File and symbol | Input | Output | Owner and lock | Failure and cancellation |
| --- | --- | --- | --- | --- | --- |
| Cell | M6:886–1018 | Account and snapshot | Rendered tiers or refresh | Component state and module debounce map | Single `{ immediate: true, flush: 'sync' }` watcher on `[id, connectionKey, snapshotKey, updated_at]`. `isCurrent()` is `reqGen === generation` alone, checked before both auth-backoff write and UI updates. |
| Admission | M5:480–491,550–566,707–717 | Account base URL and connection | Two billing URLs and `cn_quota:<account ID>:<connectionKey>` | Quota service | Reject URLs outside the SSRF allowlist. Include `api_protocol` in the frontend connection key. `autoProbeKey` is a plain function. |
| Fetch | M5:720–780 | Two URLs | Budget and subscription `(status, body)` tuples | Caller fetches subscription; 1 goroutine fetches budget; `wg.Wait()` joins (no `observation`, no channels) | Context timeout closes response bodies via `AfterFunc`. Invalid JSON invalidates the whole budget reply. Preserve status when response exists alongside an error. |
| Parse | M5:782–848 | Decoded wallets | Wallet-keyed delta and recovered scopes | Quota service | Invalid wallet preserves old fields. A missing wallet in valid JSON removes its fields. No valid wallets means no write. |
| Identity | M5:231–263 | Proxy, account credentials, observation key | Locked current identity | Lock proxy before account `FOR NO KEY UPDATE` | Changed or deleted identity returns stale or not-found. |
| Merge | M5:265–306, QR:103–115 | Locked nested snapshot and deltas | Fresh saved snapshot | Account row lock | Missing delta field keeps. Nil deletes. A value replaces. Preserve zero and false. |
| Persist | M5:282–306, QR:103–115 | Saved snapshot and recovered holds | `jsonb_set` update and outbox | Same transaction | Guard non-object `extra` and snapshot. Compare `updated_at`. Zero affected rows means stale. |
| Publish | M5:200–229,862–876,339–348 | Saved snapshot and transaction result | Scheduler projection and local `account.Extra` | Repository and service | The outbox entry shares the transaction. Direct scheduler sync follows a repository-owned commit. Preserve the v0.2.30 video projection first. |
| Edit, bulk, reset | M5:123–198,309–333,353–446,880–889 | Admin account mutation | Preserved or cleared snapshot and holds | Admin boundary and locked repository | Preserve video invalidations. Reset keeps its existing all-model-rate-limit removal. |

The persisted object is `extra.mistral_usage_snapshot = { updated_at, vibe?, api? }`.
Each wallet may contain `used_percent`, `initial_budget`, `reset_at`, and `payg_enabled`.
`updated_at` is UTC RFC3339Nano. The old nine flat keys remain inert and are neither migrated nor read.

Use the guarded locked read (PostgreSQL `->` and `#>>` return SQL `NULL` on non-object `extra`, so outer `jsonb_typeof(extra) = 'object'` checks are omitted on `SELECT` and `WHERE`):

```sql
COALESCE(CASE WHEN jsonb_typeof(extra -> 'mistral_usage_snapshot') = 'object'
  THEN extra -> 'mistral_usage_snapshot' END, '{}'::jsonb)
```

Use `jsonb_set(CASE WHEN jsonb_typeof(extra) = 'object' THEN extra ELSE '{}'::jsonb END, '{mistral_usage_snapshot}', $2::jsonb, true)`.
Remove recovered `mistral:<wallet>` holds with `$4::text[]`. `$3` is the observation time.
The ordering predicate is `COALESCE(NULLIF(extra #>> '{mistral_usage_snapshot,updated_at}', '')::timestamptz, 'epoch'::timestamptz) < $3::timestamptz`: QR:105–115.
Clone the outer object and each changed wallet. Return the saved object without aliasing `snapshot.Updates`.
If a caller supplies a transaction, its owner commits or rolls back the snapshot and outbox together: M5:206–229,303–306.

| Budget response | Delta and persistence |
| --- | --- |
| Valid wallet | Write finite, nonnegative use and initial budget. Remove absent reset. Preserve explicit zero and false. |
| Semantically invalid wallet | Preserve its budget fields. A valid subscription PayG value can still update. |
| Missing wallet in valid JSON | Remove its budget fields. Preserve a subscription PayG value if supplied. |
| Invalid whole JSON | Treat both budget wallets as unparsed. Do not persist a valid-looking fragment. |
| No parsed wallets | Return an unavailable result. Do not write a new timestamp or subscription-only delta. |

The frontend key includes account ID, proxy ID, `account_mode`, `base_url`, `api_base_urls`, `api_protocol`, and header-override settings.
The backend key also covers secret credentials and the loaded proxy tuple: M5:569–590. The frontend cannot read the redacted API key.
Automatic probes use a five-minute debounce. Authentication failures use a 15-minute backoff: M6:886–892.
The existing proxy-record edit boundary does not delete an already stored snapshot. It rejects an in-flight mismatched probe: M5:233–238.

### Flow 6: Account modal and visibility ownership

```text
Create / Edit -> mistralApiKeyMode -> runtime mount when show && vibe_acp
                                  -> fallback field mount when mode != payg
runtime view -> synchronous blockReason emit -> button, tooltip, submit handler
modal extra clone -> create omission or edit false for PayG -> account API
```

| Stage | File and symbol | Input | Output | Owner and lock | Failure and cancellation |
| --- | --- | --- | --- | --- | --- |
| Mode | M6:100–117,231–249,312–339,430–443 | Provider, account type, resolved mode | One `mistralApiKeyMode` | Each modal | Non-Mistral and non-API-key accounts have no Mistral mode. |
| Runtime mount | M6:100–103,312–316 | `show && mistralApiKeyMode === 'vibe_acp'` | Mounted field and block reason | Parent owns mount. Child owns status. | Unmount stops polling and emits an empty reason. |
| Fallback mount | M6:113–117,335–339,711–739 | Mistral API-key mode | Model-bound field for non-PayG | Parent owns visibility | The child has no `mode` prop or PayG `v-if`. |
| Gate | M6:138–142,275–279,360–365,467–472 | Block reason and submitting state | Disabled button, hint, guarded handler | Parent modal | Direct submit handler also refuses a nonempty reason. |
| Payload | M6:286–289,480–482,1078–1105 | Existing extra and fallback selection | Non-mutating extra object | Each modal | Create omits fallback for PayG. Edit writes `allow_api_fallback: false` for PayG. |

The three gate points are button disabled state, tooltip reason, and submit-handler guard.
The child emits the current gate synchronously and emits an empty value at unmount.

### Flow 7: Standalone tooltip positioning and listeners

```text
hover / focus + text -> visible -> post-flush watcher -> measure trigger and tooltip
                      -> viewport flip and arrow clamp -> position
scroll capture / resize -> remeasure while open -> hide / unmount -> remove listeners
```

| Stage | File and symbol | Input | Output | Owner and lock | Failure and cancellation |
| --- | --- | --- | --- | --- | --- |
| Open | M6:777–791,818–826, P:2530–2538 | Pointer or focus and nonempty text | Visibility | Each tooltip | Empty text cannot open the tooltip. Focus moving inside the trigger does not close Mistral's tooltip. |
| Position | M6:762–774, P:2593–2605 | Trigger and tooltip rectangles | Top, left, below, arrow offset | `getTooltipPosition` and component state | Missing DOM refs stop positioning. Flip within the viewport. Clamp the arrow only when width is at least 20 px. |
| Watch | M6:794–815, P:2618–2639 | Open state and text | Position plus capture scroll and resize listeners | Component post-flush watcher | Hide, empty text, or unmount runs cleanup. No `nextTick` callback or `active` flag remains. |

The tooltip components do not import each other. The shared upstream position utility owns viewport placement.
`UsageProgressBar.vue` uses `:tabindex="resetTooltipText ? 0 : undefined"` and the same text gate for hover and focus.

## 4. Single-Owner Validation and Invariant Matrix

The owner listed in each row makes the named decision once for that boundary.
A later check is legitimate when a different trust boundary, lock release, or filesystem change can invalidate the earlier result.

| Invariant or check | Owning boundary | Input source | Why downstream does not repeat it | Legitimate re-check |
| --- | --- | --- | --- | --- |
| Supported platform, mode, and fallback policy | `mistralAccountSettings`, M1:454–483 | Account credentials and extra | Lane and admin paths consume the same result. | Admin update validates the proposed merged account at M5:687–704. |
| Default model list and provider match | `isMistralModel`, M1:320–349 | Requested model | Pricing and catalog use the same provider rule. | A separately supplied model mapping needs its own native validation. |
| Model card and supported effort | `mistralModelMetadata` and `mistralCoerceEffort`, M1:399–436 → M4 | Synced model metadata and requested effort | ACP and HTTP use the selected metadata. | ACP exposes the already selected card to its local model endpoint. |
| Responses history is complete | `validateMistralResponsesHistory`, M1:616–622 → M4 | External Responses body | Lower transport layers receive the accepted request. | A new WS turn is a new request boundary. |
| Chat JSON, messages, tools, and duplicate names | `parseMistralChatRequest` and `duplicateToolName`, M4:1153–1216 | Client JSON | Both lanes use the same parsed request. | ACP tool-call JSON enters from the separate local MCP boundary. |
| ACP tool choice, tool normalization, prompt size, image data and URL | `buildMistralACPTurn`, M4:222–409,518–582 | Client body and image URLs | Worker receives pre-validated, normalized `acpTurn.tools` (M3:533–540,570–573 removed). | DNS and redirect rules remain at the external image-fetch boundary; ACP→PayG reuses `duplicateToolName` only when ACP checked (`tool_choice: none` diff). |
| Exact version and PATH identity | `resolvePATHACPRuntime` and `smokeACPRuntime`, M2:798–825,1312–1321,1353–1399, AC:35 | Executable selected by `LookPath` | A valid cached identity returns the direct command. | Compare file identity before and after smoke, and again on each cache lookup. |
| Managed marker, loader, and `internalDir` | `probeManagedACP`, M2:334–360, AC:36 | Managed binary, marker, and loader | `acpCommand` retains captured `internalDir` and derives `libraryDir = filepath.Dir(loader)`. | File state can change after any read. The legacy marker does not bind a file identity. |
| Managed archive paths, links, and expanded limits | Extraction boundary, M2:1012–1098,1195–1305 | Downloaded archive | Promotion uses the validated stage. | Verify stage and executable identity again before and after promotion: M2:751–778. |
| Secure release download and bounded size | Downloader, M2:890–952 | Release URL and response | Extractor receives a bounded temporary file. | Redirect policy runs at each redirect. GLIBC packages use the same download boundary. |
| Managed GLIBC eligibility | `acpNeedsPrivateGLIBC`, M2:827–888 | Failed managed Linux smoke | PATH commands never enter private-loader setup. | Retry the managed smoke after loader setup. |
| Error code and wallet scope | `parseMistralError` (Scheme 1C), M1:648–700 | Upstream status, headers, body | One `mistralUpstreamError` (4 fields, no `retryAfter`) carried via `acpAttempt.classified`, 3-tuple return, and `(**mistralUpstreamError)(nil)` slot in `ctx` & `c.Request.Context()` (restored in finalizer). | Parse `Retry-After` from preserved headers only at consumption (`M1:812–821,837–845`, `M4:1774–1787`). Missing slot falls back to `parseMistralError` once. |
| Safe error text and sensitive headers | `redactMistralText`, M1:727–789 | Upstream text, account, token, proxy | Logs and UI use the redacted result. | Reapply when a new boundary adds secrets or combines new text. |
| ACP local capability and bearer | `authorizedWorker` and `serveMCP`, M3:53–65,738–759 | Local HTTP request | The handler gets one identified worker or session. | Lookup and initial session/token/closed snapshot happen in one `m.mu` section. |
| Session affinity and attempt count | `beginEgress` and `admitAttempt`, M3:2800–2837 | Local child request | An admitted current-step attempt | The copy loop owns that admission. | Recheck `capturedStep == s.step` after unlocked body read and before storing a result. |
| MCP JSON, method, tool name, object arguments | `serveMCP`, M3:760–835 | Local child JSON-RPC | Known method and canonical arguments | The caller receives a validated tool call. | Check closed state again under `m.mu` after unlocked body decode before enqueue. |
| Callback permission | `answerCallback`, M3:2871–2907 | Child permission callback | Allow once or deny | The worker never grants other capabilities. | Check session ID and open state under `m.mu`. |
| Egress JSON, size, endpoint, and tool filter | `serveChat`, M3:84–121,128–164 | Local child request | One bounded upstream request | The transport receives the filtered request. | The upstream reply is a separate untrusted boundary. |
| SSE frame, `[DONE]`, and usage | Direct copy loop and `observeACPChunk`, M3:245–327,2912–2946 | Upstream stream | Forwarded bytes and one attempt observation | Finalizer consumes the recorded attempt. | Each stream and each physical attempt has its own completion marker. |
| OpenAI response normalization and byte preservation | `mistralCCResponseNormalizer`, M4:1869–2066 | Mistral response | Rewritten or unchanged JSON/SSE | Callers receive an already normalized body. | WS converts the normalized stream to a different Responses wire format. |
| Fallback and retry once | `sendMistralCCUpstreamRequest`, M4:1727–1800,2350–2368 | Classified reply and request state | Original or PayG lane | `state.mu` owns the claims. | Before replay, check context and whether billable usage was measured. |
| Billing target URL and redirect | `mistralValidatedBillingTargets`, M5:550–566 | Account connection URL | Allowed HTTPS billing endpoints | Fetch receives prevalidated targets. | The HTTP client disables redirects for each request. |
| Billing JSON, wallet and field values | `queryMistralQuota`, M5:761–848 | Two external HTTP replies | Typed wallet deltas | Repository merges data rather than reinterpreting billing JSON. | UI narrows `account.extra` because it receives untyped JSON. |
| Proxy and credential identity | `lockAndMatchProbeProxyIdentity` and `MistralQuotaConnectionKey`, M5:231–263 | Probe identity and current database rows | Current identity or stale result | One transaction owns comparison and write. | The database lock is necessary because account state can change after the HTTP probe. |
| Snapshot object, merge, and observation order | `updateMistralQuotaSnapshotInTx`, M5:231–306, QR:103–115 | Locked row and wallet deltas | Fresh merged object and guarded write | Service uses the returned saved object. | The SQL `WHERE` must guard observation order in the same update. |
| Client extra cannot replace managed snapshot | `admin_account.go`, M5:353–446 | Create, duplicate, edit, extra and bulk inputs | Sanitized admin mutation | The client never owns the snapshot. | Repository checks the locked row after the admin boundary releases its earlier view: M5:123–167. |
| Scope-only hold cleanup | `StripMistralModelRateLimits`, M5:630–655 | Recovered wallet scopes | Copy-on-write holds | Snapshot code passes only recovered wallets. | Reset intentionally clears all model holds at M5:309–317. |
| Stale UI reply and refresh backoff | `isCurrent` (`reqGen === generation`), M6:960–1018 | Single `flush: 'sync'` watcher on `[id, connectionKey, snapshotKey, updated_at]` | `generation` bumps synchronously on any key change, new request, or unmount. | Check before both auth-backoff write and UI updates; keep live bars on `updated_at`-only edits. |
| Snapshot UI shape and finite values | `snapshotTiers`, M6:919–936 | Untyped `account.extra` | `MistralTier[]` | Progress bars receive typed values. | API result tiers are a separate untrusted response boundary. |
| ACP submit gate | `MistralACPRuntimeField` and modal, M6:559–581,608–610,275–279,467–472 | Install status and selected mode | Block reason | Both modal controls consume the child reason. | The handler checks the same reason for non-button form submission. |
| Tooltip text, geometry, and viewport | Component watchers and native `getTooltipPosition`, M6:762–815, P:2583–2639 | DOM refs, text, viewport | Visible tooltip position | Each component owns its own DOM and listeners. | Scroll, resize, focus, and unmount change geometry or lifetime. |

## 5. Concurrency, Lock, Goroutine, and Channel Ownership

### Lock hierarchy

There is no general nested mutex hierarchy among the Go owners. Take one owner lock, copy or claim its state, then unlock before another owner operation.

| Lock | Protected state | Order and non-nesting |
| --- | --- | --- |
| `acpInstallMu` | Three per-root maps and active job status | Do not hold it across smoke, stat, download, waiting, or child `wait`. `cancelACPInstall` invokes `job.cancel()` while locked, then waits unlocked. M2:280–305,538–555. |
| `acpStderrBuf.mu` | One worker's bounded stderr bytes | Standalone writer (memory copy only, 4096 B tail). Do not hold it across `m.mu` or child locks. M2:1326–1350, M3:1058–1061. |
| Unix child `stateMu` | Process-group `waited` and kill | Child `wait` and `kill` serialize the OS identity transition. M2:1507–1541. |
| Windows child `jobMu` | Job-object close versus terminate | Child `wait` and `kill` serialize access to the handle. M2:1606–1623,1672–1688. |
| `mistralRuntime.mu` | Lazy manager pointer, per-attempt `(ready, result, cancel)`, close state | Release before manager construction, manager close, or `cancelACPInstall`. Separate from `m.mu` (manager does not exist during startup). M4:85–158. |
| `m.mu` | **Single M3 state mutex**: `workers` slice, reservations, worker state/RPC/models/`closing`/plain `session`, session state/MCP batch/`promptCanceled`/`closed`, and `acpStep` (`stepActive`, `inFlight`, `drainDone`, `attempts`, `failure`) | Eliminates `w.mu`, `s.mu`, `w.session` `atomic.Pointer`, `w.removed`/`w.ready` atomics, `w.closeOnce`, `s.stopPrompt`, and `s.abortOnce`. Never hold across I/O, `crypto/rand.Read`, `m.cancelClosing()`, child-context creation, `stdin.Close()`, blocking channel ops, or `cancel()` calls. Hot-path lock pairs: chat 4→2, MCP 3→2, resume 2→1, park 6→2. |
| `mistralRequestState.mu` | Concurrent fields only: `firstTokenMs` (producer-local bool skips after 1st token), `turn`, `usedACP`, `upstreamModel`, `retry`, `walletFallback` | `started`, `model`, `accountTest` are immutable after init; `returnedHTTPError` is caller-only (no lock). Do not hold across transport, manager, or session calls. |
| PostgreSQL row locks | Proxy identity, then account row | Take proxy lock before account `FOR NO KEY UPDATE`. Merge, observation comparison, update, and outbox share the transaction. M5:231–263,282–306. |

`w.session` is a plain `*acpSession` read and written under `m.mu`. The immutable `mcpToken` is initialized before publishing the session under `m.mu`. Methods and goroutines on workers and sessions receive `m` directly (no `w.manager` or `s.worker` back-pointers).

**`mistralRuntime` closure-tuple rules**: Under `rt.mu`, capture both `ready` and `result`. Each attempt allocates local `done`, `mgr`, `err`, and `cancel`, sets `rt.ready = done`, `rt.result = func() (*mistralACPManager, error) { return mgr, err }`, `rt.cancel = cancel`. Publish `mgr` and `err` before `close(done)`; clear the matching tuple under `rt.mu` after `close(done)` (keeping it reachable until `done` closes so concurrent `Close()` callers wait on the same cleanup). If startup succeeds after close, close the manager before signaling `done` without publishing it. After a successful wait, recheck `closed` under `rt.mu`. Do not cancel the startup parent immediately after successful publication. A canceled waiter returns its own `ctx.Err()` without canceling the shared attempt.

### Goroutines and callbacks

Counts below cover plugin-owned goroutines and registered callbacks. The Go HTTP server and transport may own additional internal goroutines.

| Goroutine or callback | Count and scope | Spawner | Cancel signal | Join or waiter | Leak or deadlock guard |
| --- | --- | --- | --- | --- | --- |
| Lazy manager startup | At most one per gateway startup attempt | M4:96–120 | Runtime shutdown context | `mistralRuntime.ready` | Publish under `rt.mu`. Close `ready` after any late manager cleanup. |
| Admin install job | At most one active per root | M2:440–478 | Ten-minute context or `cancelACPInstall` | Job `done` | `acpInstallMu` rechecks active ownership before start. |
| Lazy install job | At most one active per root | Manager startup via M2:486–534 | Manager install context or shutdown | Job `done` for joiners | It shares the same per-root active job. It may execute in the startup goroutine. |
| Smoke stdout and stderr drains | Two per smoke | M2:1353–1383 | Smoke context and child pipe close | Copy wait group and `copied` | Bound captured output. Close pipes after 200 ms and wait for drains. |
| Smoke drain waiter | One per smoke | M2:1371–1372 | Pipe close releases both readers | `copied` close | The caller joins it before returning. |
| Child kill callback | At most one per active smoke or worker | M2:1363, M3:1415–1425 → `context.AfterFunc` | Child context | Child waiter | Stop the callback on normal exit. Unix process-group and Windows job-object locks serialize concurrent kill and wait. |
| Local server | One per manager, plus HTTP server handlers | M3:1218–1224 | Manager shutdown or startup failure | `server.Close` and manager cleanup | Bind loopback and bound HTTP header time and size. |
| Worker stdout | One per worker | M3:1399–1403 | Worker context and pipe close | `stdoutDone` | Process wait runs concurrently. |
| Worker stderr | One per worker | M3:1394–1398 | Worker context and pipe close | `stderrDone` | Retain only the last 4096 bytes. |
| Worker writer | One per worker | M3:1426–1442 | Worker context | Worker shutdown | Buffered acknowledgments prevent an abandoned caller from blocking the writer. |
| Worker waiter | One per worker | M3:1407–1413 | Process exit or kill callback | `w.done` | Wait for process and both readers. Then close transport and publish `done`. |
| MCP batch timer | At most one active timer per session | M3:604–625 | Session close or batch freeze | `m.mu` serializes callback | Check the current sequence and absolute deadline. Stop or reset under the lock. |
| Park timer | At most one per parked worker | M3:2674–2685 | Claim, cleanup, or manager close | Cleanup worker | Lease generation rejects an obsolete timer. |
| Worker cleanup | One per claimed cleanup | M3:2313–2316,2578–2615,2689–2691 | Cleanup context and manager closing | `m.wg` | Claim under `m.mu`, then perform RPC and process work unlocked. |
| Manager close coordinator | One per manager close | M3:2752–2797 | Closing context, then manager context | `closedDone` | Wait for tracked cleanup before closing the server and canceling manager context. |
| Stream producer | One per streaming turn | M4:672–818 | Caller or emit context | `mistralACPBody.done` | Pipe close unblocks writes. Body close waits at most ten seconds. |
| Stream delta cancel callback | At most one per active `writeDelta` call | M4:694–702 → `context.AfterFunc` | `emitCtx` | Owning `writeDelta` stops callback via `defer stop()` | Calls `writer.CloseWithError(err)` to unblock a stalled `io.Pipe` write. |
| Egress client-disconnect callback | One per active `serveChat` upstream call | M3:179–180 → `context.AfterFunc` | `r.Context()` | Owning request stops callback via `defer stop()` | Cancels the upstream request context when the loopback client disconnects. |
| Egress body-close callback | One per active upstream response with non-nil `resp.Body` | `context.AfterFunc` | Egress `ctx` | Owning request stops callback via `defer stop()` | Calls `resp.Body.Close()` for any non-nil body (including non-200 64 KiB error-body reads). |
| Quota HTTP fetch | One spawned goroutine (budget) plus caller (subscription) | M5:720–757 | Shared `callCtx` timeout | `sync.WaitGroup` (`wg.Wait()`) | Each side returns `(status, body)` into distinct local variables (no `observation`, no `budgetCh`/`subCh`). |
| Quota body-close callback | At most one per fetch | M5:746–750 | Probe timeout | Fetch stops callback | Cancellation releases a blocked bounded read. |
| Spawn/setup cancel callbacks | At most one per spawn or setup | M3:2377–2381,2426–2431 | `m.closingCtx` | Owner stops callback | Shutdown interrupts new work before manager context ends. |

The old per-step waiter at M3:2644–2648 disappears. The last admitted attempt closes the lazy `step.drainDone` channel under `m.mu`.
The old worker exit observer at M3:1276–1281 and kill watcher at M3:1415–1425 also disappear.

### Channels

| Channel | Owner | Capacity | Sender or closer | Receiver | Happens-before guarantee |
| --- | --- | ---: | --- | --- | --- |
| `acpInstallJob.done` | Installer job | 0 | Job closes once after result publication | `ensureACPRuntime` joiners and shutdown | Close publishes `cmd`, `err`, and final status. GET only reads a status snapshot. |
| Smoke `copied` | Smoke operation | 0 | Drain waiter closes after both copies | Smoke caller | Close follows both readers. |
| `mistralRuntime.ready` | Startup attempt | 0 | Startup goroutine closes after result and late cleanup | Gateway callers and shutdown | Close publishes the startup outcome. |
| `m.availCh` | Manager | 0 | Manager closes and replaces under `m.mu` | Pool waiters | Close signals a pool change. Waiter reacquires `m.mu` and rechecks. |
| `m.closedDone` | Manager | 0 | Close coordinator closes | Shutdown callers | Close follows tracked cleanup and server close. |
| `w.write` | Worker | 1024 | RPC callers send. No close. | Worker writer | Send publishes the frame to the writer. Context stops abandoned senders. |
| `acpWrite.ack` | One write | 1 | Worker writer sends once. No close. | RPC caller | Receive observes the write result. Capacity permits caller cancellation. |
| `w.done` | Worker | 0 | Process waiter closes once | Worker close and cleanup | Close follows child wait, both drains, and transport closure. |
| `stdoutDone`, `stderrDone` | Worker | 0 each | Each pipe reader closes its own channel | Process waiter | Close follows that reader's final bytes and pipe close. |
| `acpRPCResult.done`, including `s.prompt.done` | RPC result | 0 | RPC transport closes once after setting reply or error | RPC caller or turn loop | Close publishes reply and error. A `session/new` result also publishes the installed session ID. |
| `s.notify` | Session | 1 | Session updates and batch freeze send nonblocking. No close. | Turn loop | Each receive causes the loop to recheck state under `m.mu`. Signals can coalesce. |
| `s.abortCh` | Session | 0 | Session close closes once | Pending MCP handlers | Close broadcasts session teardown. |
| `acpPendingCall.reply` | Pending MCP call | 1 | Resumed step sends one reply. No close. | MCP handler | Receive publishes the selected tool result. Capacity avoids a blocked sender after cancellation. |
| `step.drainDone` | Current `acpStep` | 0, created only if needed | Last in-flight attempt closes under `m.mu` | Step finisher | Close follows all admitted attempt writes for that `*acpStep`. |
| Stream `ready` | Stream turn | 1 | Producer sends once. No close. | Gateway caller | Receive publishes initial success or failure. |
| Stream `done` | Stream turn | 0 | Producer closes on exit | `mistralACPBody.Close` | Close follows producer completion. |

`io.Pipe` is a synchronous byte stream with its own close semantics. It exists only for streaming ACP responses.
Context `Done` channels and timer channels remain owned by the Go runtime. The plugin receives them but does not close them.

### Test-only concurrency

The source also contains test-only concurrency. These owners do not add production worker goroutines or runtime channels.

| Fixture | Source and scope | Synchronization and lifetime |
| --- | --- | --- |
| Fake agent stdout | A:162–169,218–220 | One local mutex serializes JSON output. The scanner owns the session map. Each prompt starts one goroutine. |
| Fake prompt cancellation | A:153–156,195,242–249 | Each fake session owns an unbuffered `cancel` channel. `sync.Once` closes it on session cancellation. One prompt goroutine observes it or the prompt context. |
| Fake MCP calls | A:255–275 | One goroutine per requested tool. A local `WaitGroup` joins them. `callMu` protects the cancellation flag. |
| Runtime assertions and service stub | A:331–340,413–421, S:25–42,53–67,497–504 | Per-test mutexes protect captured request data, the shared stub, hold state, and the two-attempt count. |
| Install barriers | A:1049–1050,1082–1084,1135–1141,1190–1197,1238–1241,1285–1286,1472–1474 | Each test owns its release and buffered result channels. Cleanup releases blocked HTTP handlers or waiters. The implementation plan removes obsolete GET-probe cases. |

H, R, U, Q, and the frozen installer test I do not declare additional mutexes, channels, or explicit goroutines in the inspected files.

## 6. Frozen Stage 1 Contract and Remaining-Redundancy Check

The following are the Stage 1 contract for implementation. A change to one of these decisions requires the coordinator to stop and ask the user.

1. The Mistral patches remain file-disjoint and acyclic (20/5/3/13/8/25). M5 depends only on M1.
2. M2 has three structs (`acpCommand{executable, loader, internalDir}`, `MistralACPInstallStatus`, `acpInstallJob`) and `acpWriterFunc`; `startACPChild` / `acpCommand.start` return a 6-tuple (no `acpChild`). One lock (`acpInstallMu`) guards the three installer maps; preflight reuses one `LookPath`.
3. The ACP status wire object has the six fields in section 1. Status and zero progress always serialize.
4. Active runtime resolution checks PATH first. GET remains read-only. Managed private GLIBC remains supported with captured `internalDir`.
5. Quota state uses `extra.mistral_usage_snapshot`. Clean cutover leaves the nine flat keys inert. `queryMistralQuota` joins via `sync.WaitGroup` and `(status, body)` tuples (no `observation`, no `budgetCh`/`subCh`). `MistralQuotaCell.vue` uses one `flush: 'sync'` watcher and `isCurrent() = reqGen === generation`.
6. Each modal owns `MistralAccountFields` visibility and the ACP child mount. Create and Edit keep their distinct PayG payloads.
7. `serveChat` owns direct streaming, observation, and attempt settlement, preserving unchanged bytes and closing any non-nil `resp.Body` via `context.AfterFunc`.
8. M3 uses one manager state mutex `m.mu` (plus standalone `w.stderr.mu`), zero atomics, one `sync.Once` (`m.closeOnce`), a single `m.workers []*acpWorker` 6-state slice, direct locked parked reads (`s.prefixHash`/`s.frozenBatch`), and a compact 9-field fresh-per-turn `acpStep` (pointer equality replaces `stepGen`; borrows `turn *acpTurn`; `s.step = nil` after drain). `s.toolCalls` is cleared to `nil` on close.
9. Each worker has four long-lived goroutines. Kill uses `context.AfterFunc`. Waiter closes `w.done` before waiting on `m.availCh` when `starting`.
10. Non-stream ACP runs synchronously. Stream ACP uses the pipe and closeable body. `runTurn` and the producer share one owned `*acpTurn` and clear `buildColdPrompt`/`prompt`/`resumeResults` after consumption.
11. Scheme 1C classifies each upstream error once (`(**mistralUpstreamError)(nil)` slot in `ctx` and `c.Request.Context()`, restored in finalizer; `forwardViaMistralACP` returns 3-tuple; `acpAttempt.classified *mistralUpstreamError`; `Retry-After` parsed at consumption; zero new interfaces/upstream files). `mistralRuntime` uses a per-attempt `(ready, result)` closure tuple.
12. The runtime field has one `view` computed value preserving all 16 `runtime × starting` cells and gate behavior. The v0.2.30 video route, scheduler projection, bulk invalidation, and Decisions import order remain intact.

### Source-verified findings reconciled and locked in `design.md`

1. **Manager startup root creation order (reconciled in `design.md` §2.2).** `newMistralACPManager` (`M3:1206`) previously called `os.MkdirAll` before `ensureACPRuntime` (`M3:1227`). Stage 2 resolves `ensureACPRuntime` BEFORE creating or sweeping the worker root, and creates the root afterward for worker homes (same `M3` file, DAG unchanged).
2. **Full 16-cell `runtime × starting` UI projection (reconciled in `design.md` §3).** The DTO has 7 statuses plus `null` (16 cells, shown in section 3). `view` preserves `M6:583–594` action-label precedence (so `starting` shows `acpDownloadingButton` across all non-ready cells) and `not_installed`/`failed` block-reason override, matching the baseline 100% across all 16 combinations.
3. **`acpRPCResult.installSession` replacing `beforePublish` (reconciled in `design.md` §2.2 & §4).** Removing `beforePublish` without synchronous reader-side installation would allow `session/request_permission` (`M3:2873–2905`) to race ahead of `installID` and fail. Using typed `acpRPCResult.installSession *acpSession` with `startCall(ctx, method, params, result)` lets the stdout reader validate and install `s.id` before closing `done` or reading the next frame, while preserving the captured owner if setup is canceled. Covered by 1 targeted test for consecutive `session/new` + permission callback (plus late reply after canceled setup).
4. **Shared test stub returning transport errors (reconciled in `design.md` §4).** `mistralSvcUpstream` in `S` uses `respond func(int, *http.Request) (*http.Response, error)` and restores `r.Body` before invoking the callback; `S` callbacks return `(resp, nil)`.

The historical managed-marker identity limit and proxy-record snapshot invalidation boundary described in sections 1 and 3 remain existing behavior and do not add a second owner.

## Caveats and validation

This document records a proposed after-state and cites the current source for its before-state. The after-state has not been implemented.
The census was checked with declaration and patch-section searches. The data-flow and lock claims were checked against the cited source and planning documents.
No Go build, vet, or test ran. No patch application, browser run, or database test ran for this research.
Implementation must complete the task's existing build, frontend, visual, database, and patch-composition checks.
