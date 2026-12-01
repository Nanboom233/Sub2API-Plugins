# Independent Cross-Check Review (DeepSeek): `POST /v1/systemone` → Gemini Decisions

Read-only review of the GLM-5.4 bridge implementation. I did not read `research/bridge-review-gpt.md`, and I did not rely on `implementation-report-bridge.md`; every finding below comes from the files and from a controlled patch/test run.

## 0. Method and evidence

- Read `prd.md`, `design.md`, `implement.md`, `check.jsonl`, `research/plan-audit-gpt.md`, all 1,210 lines of `plugins/gemini-decisions/patches/gemini-decisions.patch`, and all five `plugins/gemini-decisions/tests/test_gemini_decisions_*_test.go` files.
- Copied a verified pristine `v0.2.26` tree (`9494105c7e350937a61bd78b3f913a5a10867f58`) to `/tmp/sub2api-v026-bridge-review-ds`, applied the patch, copied the five flat tests into their `// sub2api-package:` directories, and ran:
  - `git apply --binary --check` → pass.
  - `go test -tags=unit -count=1 ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit` → **exit 1**; `internal/server/routes` fails the upstream prompt-audit route manifest. The other four packages pass (`geminidecisions` 0.292s, `service` 277.699s, `handler` 66.805s, `securityaudit` 1.086s).
  - `go test -tags=unit -count=1 -run '^(TestGeminiDecisions|TestDecisions)' ...` → all five packages pass. The five plugin suites themselves are green.
  - `gofmt -l` on the eight production files and five test files → empty. `git diff --check` → clean.
- Exact current sizes: `decisions.go` is **453 lines** (`@@ -0,0 +1,453 @@`), not 432; `gemini_decisions_handler.go` is **393 lines** (`@@ -0,0 +1,393 @@`), not 379. The task's counts are stale.

## 1. Blocking Bugs

### B1. The new `/v1beta/decisions` route is not classified in the upstream prompt-audit route manifest; the required five-package test gate fails

- The patch registers `gemini.POST("/decisions", h.Gateway.GeminiV1BetaDecisions)` at `plugins/gemini-decisions/patches/gemini-decisions.patch:928`.
- The upstream test `backend/internal/server/routes/prompt_audit_route_coverage_test.go:20-73` parses every gateway `POST` route from `gateway.go`, then requires every route to be in the hardcoded `audited` map (`:30-54`) or the `excluded` map (`:55-60`). `require.Empty(t, unclassified, ...)` is at `:73`.
- Actual failure on the patched tree:

```text
--- FAIL: TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage
    prompt_audit_route_coverage_test.go:73:
        Error: Should be empty, but was [/decisions]
        Messages: new gateway POST routes must be audited or explicitly classified with a no-prompt reason
FAIL github.com/Wei-Shaw/sub2api/internal/server/routes
```

- Why this is blocking: `implement.md:52` explicitly requires the five-package `go test -tags=unit` gate before accepting the bridge. That gate exits 1. The plugin's own build runner hides the failure because `plugins/gemini-decisions/tests/support.py:61-63` runs `go test -run '^(Test…)$'` with only the plugin test function names; the upstream meta-test is not in that filter. A green plugin build is therefore not evidence that the required five-package gate is green.
- Fix: add `"/decisions": {"gemini_decisions_handler.go"}` to the `audited` map. The handler contains `checkSecurityAudit` for both entry points (`patch:104` for native Decisions, `patch:158` for the bridge), so the file check at `prompt_audit_route_coverage_test.go:78-82` passes. Also add `gemini_decisions_handler.go` to the existing `/systemone` entry, because the Gemini dispatch now audits in that file too.
- Constraint: AC1 requires zero test code in the production patch. Do not put this in `gemini-decisions.patch`. Put it in the plugin's flat tests as a same-name replacement for `prompt_audit_route_coverage_test.go` (`// sub2api-package: backend/internal/server/routes`), which `support.py:57-60` copies over the upstream file and `:66` removes after the run. Do not work around it by registering the route with a verb the regex misses; that would bypass a safety manifest the route actually satisfies.

No other blocking bug was found. The bridge behavior itself is green under the five plugin suites and the four other full packages.

## 2. Structural Redundancy / Bloat to Cut

### Verdict on the 453-line `decisions.go`

The +353 lines are **not** a duplicate Google schema validator, a custom token walker, or a second JSON parser:

- It explicitly delegates Google's 1,000-question cap, 2–255 choice/score counts, question-ID syntax, and value ranges (`patch:505-511`).
- It uses stdlib `json.Unmarshal` into exact-key `map[string]json.RawMessage` trees and `json.Compact` for state; there is no recursive key walker. Duplicate keys are delegated to `RejectConflictingRequestFields` (`plan-audit-gpt.md` R1).
- The 453 lines break down roughly as: native Decisions helpers `ExtractModel`/`RewriteModel`/`ParseUsage`/`ExtractText` ≈ 93 lines (`patch:445-489`, `patch:836-882`); model/stream/state admission ≈ 60 lines (`patch:512-607`); question and criteria translation ≈ 135 lines (`patch:610-751`); response projection ≈ 75 lines (`patch:753-824`); sorted-key plumbing ≈ 60 lines (`patch:826-833` and `ExtractText`). This is the mandated representability contract, not schema duplication.

The concrete mechanical cuts below total **≈ 25–30 lines** (≈ 6%), not 200+. The file is large but cohesive; an optional split into `decisions.go` (native helpers + text extraction) and `systemone_bridge.go` (translation) improves navigation without reducing lines.

### S1. Replace `sortedKeys` and two manual sort blocks with `slices.Sorted(maps.Keys(...))` — ≈ 17 lines

- Current: `sortedKeys` at `patch:826-833`; the question-key block at `patch:859-863`; the criteria-label block at `patch:869-873`; `sort` import.
- `backend/go.mod` is `go 1.27.4`, so this is available:

```go
import "maps"

for _, key := range slices.Sorted(maps.Keys(questions)) { … }
for _, label := range slices.Sorted(maps.Keys(criteria)) { … }
```

- Remove `sortedKeys` (8 lines), the two 5-line collection/sort blocks, and the `sort` import; add the `maps` import. Net **≈ 17 lines**, one key-order mechanism instead of three.

### S2. Build questions with a wire struct instead of `map[string]json.RawMessage` plus a per-question marshal — ≈ 5–8 lines and N allocations

- Current: `TranslateSystemOneRequest` marshals the whole questions map at `patch:538-542`; `translateSystemOneQuestions` builds a `map[string]json.RawMessage` and calls `json.Marshal(question)` per question at `patch:622-624`; `translateSystemOneQuestion` builds a map literal and conditionally adds `criteria` at `patch:665-668`.
- Cleaner structure:

```go
type systemOneWireQuestion struct {
    Type         string          `json:"type"`
    Instructions json.RawMessage `json:"instructions"`
    Criteria     json.RawMessage `json:"criteria,omitempty"`
}

func translateSystemOneQuestions(raw json.RawMessage) (map[string]systemOneWireQuestion, map[string]string, error) {
    …
    wire[id] = systemOneWireQuestion{Type: typ, Instructions: question["instructions"], Criteria: criteria}
}
```

Use `Questions map[string]systemOneWireQuestion` in the request body. This removes the per-question `json.Marshal` and its error branch, one map allocation per question, and the `len(criteria) > 0` conditional. Exact numbers remain exact because `Instructions` and `Criteria` stay `json.RawMessage`. Net **≈ 5–8 lines** plus one fewer marshal per question.

### S3. Wrap `question %q:` once instead of repeating it in every criteria error — readability, ≈ 0–5 lines

- `translateSystemOneQuestion` repeats `question %q` at `patch:634,638,644,648,660`; the three criteria helpers repeat it in ≈ 10 more errors (`patch:674-751`).
- Wrap once in `translateSystemOneQuestions`:

```go
if err != nil {
    return nil, nil, fmt.Errorf("question %q: %w", id, err)
}
```

and let the helpers return bare errors. The line count barely changes, but the duplicated format strings and inconsistent prefixes go away.

### S4. Response answers are decoded twice — ≈ 4 lines and one unmarshal per requested answer, but keep unless the error contract changes

- `TranslateDecisionsResponse` decodes `answers` into `map[string]json.RawMessage` (`patch:756-760`); `projectSystemOneAnswer` decodes each requested answer again (`patch:801-804`). For 1,000 questions that is 1,000 extra unmarshals.
- A one-pass `map[string]map[string]json.RawMessage` decode removes ≈ 4 lines and the extra unmarshal, but changes the per-ID error `answer "n" must be an object` (asserted at `test_gemini_decisions_protocol_test.go:313-314`) into a generic map error. Keep the current shape if that diagnostic is part of the contract; otherwise take the cut.

### S5. Handler 393 lines: the shared core is sound; only the entry preamble duplicates

- `GeminiV1BetaDecisions` (`patch:67-110`) and `SystemOneDecisions` (`patch:122-170`) duplicate ≈ 20 lines of auth/subject/request-logger/body-read. Factoring it would require an envelope parameter and would obscure the deliberate Google-vs-System-One error split. Not recommended.
- There is **no** second scheduling/billing loop. `serveDecisions` (`patch:174-379`) owns one loop; the bridge adds the entry point and response/error projection, not a duplicate loop. `decisionsError` (`patch:383-389`), `decisionsExhausted` (`patch:392-402`), and `writeSystemOneDecisions` (`patch:405-420`) are small, used, and cohesive. The +143-line jump is the bridge entry point plus the refactor, not bloat.
- The only `req.systemOne` branches are the four necessary ones: user concurrency (`patch:185-192`), account concurrency (`patch:258-265`), terminal upstream error (`patch:319-326`), and success projection (`patch:372-375`). No sprawl.

### S6. `gemini_decisions` is a literal in three places

- `patch:104` (handler), `patch:900` (`content_moderation_input.go`), `patch:1000` (`prompt_snapshot.go`). The codebase has a constants block for other protocols (`backend/internal/service/content_moderation.go:54-59`). A constant would prevent silent moderation/audit drift, but it expands the patch from eight to nine upstream files. If the literal stays, add a consistency assertion in the tests. Nitpick, not a line cut.

### S7. Outdated comments after the bridge

- `patch:10`: `EndpointGeminiV1BetaDecisions identifies native Gemini Decisions requests` — it now also identifies bridged System One requests.
- `patch:430`: `Package geminidecisions reads only gateway metadata from native Decisions payloads` — it now also translates the System One protocol.
- Two-line fix; no behavior change.

### S8. Misleading model error for Composite-resolved models

- `patch:560` always says `model must be jev-latest or gemini-decision-1`, even when the accepted value is a Composite `resolvedModel`. A Composite admin debugging a rejected body sees the wrong hint. Include the resolved model in the message when non-empty; update the assertions at `test_gemini_decisions_protocol_test.go:198-205`.

## 3. Nitpicks

### N1. Extra unknown answers are copied unvalidated

- `TranslateDecisionsResponse` copies every upstream answer into `projected` (`patch:766-769`) and only type/value-checks the requested IDs. The protocol test deliberately preserves an extra answer (`test_gemini_decisions_protocol_test.go:272-275`). Google does not emit extras, but a relay could inject a malformed extra answer into a System One client. Recommend dropping extras or validating them; this is a product/robustness choice, not a current test failure.

### N2. `prompt_feedback:{}` with empty answers is classified as a request-scoped safety block

- `patch:763` treats any non-null `prompt_feedback` object as a block, including `{}`. The test locks this in (`test_gemini_decisions_protocol_test.go:344-358`). An empty object is more likely a malformed/empty upstream response than a safety block; marking it `MarkOpsRequestScopedError` removes it from upstream SLA attribution and returns 400. Recommend requiring a non-empty `block_reason` (or a known key) before the block path; `{}` should fall through to the missing-answer 502 + `RecordDecisionsResponseError`.

### N3. Exhaustion masking is native, not fixed 502

- Terminal `*GeminiDecisionsUpstreamError` uses status-preserving 400/413/422 and fixed 502 for the rest (`patch:317-330`), but failover exhaustion uses `h.handleFailoverExhausted` (`patch:392-401`), so a 429 exhaustion returns 429 `rate_limit_error` and a passthrough rule can expose the upstream message (`test_gemini_decisions_handler_test.go:549-593`). This matches the task's check #4 and the design's "native exhaustion mapping", but it contradicts a strict reading of "others → 502 fixed message". Document the distinction: terminal non-failover errors are fixed-masked; exhaustion preserves native mapping/passthrough. The plan audit (`plan-audit-gpt.md` P1) already flagged this tension.

### N4. Native `/v1beta/decisions` behavior changes from the shared-core refactor

- Inflight estimate now uses `req.baseModel` (`patch:209`) instead of the old `model`. For a pure Gemini group they are identical; for a Composite group the reserve now uses the resolved upstream model instead of the public model. This is intentional per `plan-audit-gpt.md` R4, but there is no test asserting the reserve amount for a Composite decisions request.
- Usage is now submitted before `c.Data` (`patch:345-376`) instead of after. Semantics are equivalent; the native handler tests still pass. Note the order change in the spec.
- `channelUsageFields.OriginalModel` now strips `models/` (`patch:344`); this is a fix, and it does not affect `jev-latest`.
- `googleErrorWithType`, the single-attempt loop, the zero same-account retry limit, and the absence of a 503 exclusion reset are preserved. Verified against the old behavior at `patch:120-171` and `patch:300-330`.

### N5. Test gaps

- **Ambiguous Composite ownership**: the route table (`test_gemini_decisions_routes_test.go:241-264`) covers empty/wildcard/exact-Gemini/any-route/detector, but not both platforms claiming exact `jev-latest`. The logic is correct (ambiguous → no resolved platform → native → detector TypeSafe), but the plan audit explicitly requested this case. Add it.
- **No full-stack bridge 200**: the route test stops at the dispatch probe (`test_gemini_decisions_routes_test.go:230-272`); the end-to-end test calls `SystemOneDecisions` directly (`test_gemini_decisions_handler_test.go:430-459`). No test runs `POST /v1/systemone` through `RegisterGatewayRoutes` + middleware + handler + synthetic upstream to a translated 200. A routing/body-rewrite/context regression could slip between the two tests. Add one.
- **Weak native regression assertion**: `TestGeminiDecisionsSystemOneNativeShapesStayNative` asserts only `NotEqual(400)` for the native handler (`test_gemini_decisions_handler_test.go:595-617`). A 502 also passes; it proves the native validator admits the shapes, not that the native forwarder runs. Use a TypeSafe account fixture or assert the specific native outcome.
- **Uncovered edge cases**: `state:""` (valid TypeSafe string, forwarded as empty `input`), `noul.criteria {"true":null,"false":null}` (criteria omitted), empty `choice.criteria`, one-level `score.criteria` (delegated to Google), and `response_model` billing source for the bridge. Add them if those edges are contractual.
- **Test setup duplication**: `useDecisionsResolverBilling` (`test_gemini_decisions_handler_test.go:684-695`) duplicates the inline resolver setup at `:276-284`. Minor.

## 4. Verified Clean

### Patch, composition, and native isolation

- `git apply --binary --check` passes on pristine `9494105c`; the patch touches exactly eight files (`endpoint.go`, `gemini_decisions_handler.go`, `decisions.go`, `prompt_snapshot.go`, `gateway.go`, `billing_service.go`, `content_moderation_input.go`, `gemini_decisions_service.go`), contains zero `_test.go` content, and has zero intersection with the `codex-candy-eval`, `gemini-signature-rectifier`, and `sub2api-quota-extension` patch file sets.
- Zero edits to `backend/internal/handler/gateway_systemone.go`, `backend/internal/service/gateway_systemone.go`, and `backend/internal/pkg/typesafe/*`.
- `endpoint.go` keeps the `PlatformTypeSafe` branch before the Gemini branch (`patch:16-21`); `/v1/systemone` + TypeSafe still derives `/v1/systemone`, and Gemini derives `/v1beta/decisions` (`test_gemini_decisions_routes_test.go:323-327`).
- Route dispatch is the 6-line wrapper at `patch:914-920`: pure TypeSafe, mixed Composite with empty/wildcard Gemini mapping, and non-Gemini platforms stay on `GatewayHandler.SystemOne` (`test_gemini_decisions_routes_test.go:248-283`); pure Gemini, exact Gemini ownership, explicit `any` route, and `gemini-*` detection dispatch to `SystemOneDecisions` (`:249-263`). The ambiguous-ownership logic is correct by code inspection; only the test is missing (N5).
- The task's literal "0 edits to `billing_service.go`, `content_moderation_input.go`, `prompt_snapshot.go`" is **not** what the patch does: it edits those three files for the pre-existing R6/R7 native Decisions features (`patch:960-973`, `patch:996-1005`, `patch:897-905`). The bridge adds no new edits to them, and the native `jev-latest` price and `typesafe_systemone` protocol cases are untouched. If a literal 0-edit requirement is binding, it conflicts with R6/R7; the PRD/design require these edits.

### Protocol translation

- Model admission: exact `jev-latest`, `gemini-decision-1`, `models/gemini-decision-1`, and a `models/`-stripped value equal to the Composite `resolvedModel`; padded/blank/unknown models are 400 (`patch:551-568`; tests `:123-155`, `:198-205`).
- `state`: string verbatim; object/array compacted with exact big integers/floats; missing/null/primitive 400 (`patch:587-607`; tests `:132-137`, `:212-215`). Exact numbers `9007199254740993`, `1.50`, `-0.0`, `1e300` survive (`test_gemini_decisions_protocol_test.go:132-137`).
- Questions: `noul`/`choice`/`score` only; non-blank string `instructions`; `noul` `true`/`false` → `true_description`/`false_description` with `""` kept, `null` omitted, extra/non-string rejected; `choice` object with `null` → `""` and `""` kept; `score` non-empty array of non-blank strings (`patch:610-751`; tests `:113-265`). Google's counts/ranges/ID syntax are delegated, not duplicated.
- `stream`: absent/null/false dropped; true returns the exact `typesafe system one does not support streaming`; non-boolean 400 (`patch:570-584`; tests `:209-211`). `assets` and unknown top-level/question/criteria keys 400; lone `MODEL`/`TYPE`/`TRUE` 400; trailing documents/garbage 400 (`patch:517-521`, `patch:636-640`, `patch:674-709`; tests `:192-208`).
- Response: exact numbers via `json.RawMessage`; `type` verified if present and synthesized if omitted; `noul`/`score` require a JSON number token, `choice` a non-empty string (`patch:753-824`; tests `:267-342`).
- `prompt_feedback` non-null object + empty answers → `ErrDecisionsPromptBlocked`; handler returns 400, calls `MarkOpsRequestScopedError`, records no `response_error` (`patch:763`, `patch:412-416`; tests `:344-358`, handler `:620-635`). `prompt_feedback:null` + empty answers → 502 + one `response_error` + mandatory usage (`handler:637-662`).
- Usage is taken from `result.Usage`, not re-parsed (`patch:410-411`); input is `InputTokens + CacheReadInputTokens`, output is `OutputTokens` (which already includes thought tokens), matching `ParseUsage`.
- Extra answers with a non-null `prompt_feedback` and non-empty answers are passed through; the critical edge is covered at `test_gemini_decisions_protocol_test.go:272-275`. Extra unknown answers are preserved unvalidated (N1).

### Billing, usage, ops, non-replay

- Mandatory usage is submitted before response projection on every accepted 2xx (`patch:345-371`, before `patch:372-375`), including prompt-block 400, answer-mismatch 502, and client-cancel-after-read (handler tests `:620-682`). `HashUsageRequestPayload` uses `req.clientBody`, not `req.wireBody` (`patch:342`). `OriginalModel` strips `models/` (`patch:344`).
- Default bridge billing is `result.Model = effectiveModel` = `gemini-decision-1` at `$0.10/1M`, with `RequestedModel = jev-latest`, `InboundEndpoint=/v1/systemone`, `UpstreamEndpoint=/v1beta/decisions`, `QuotaPlatform=gemini` (handler `:430-459`). Group/channel pricing and the actual group's `requested`/`channel_mapped`/`upstream` source policy are honored, including the $0.042 alias outcomes (`handler:697-752`). No hidden billing-source override; `ChannelHasExplicitModelPricing` and `setActualUpstreamEndpoint` are absent from the patch.
- Terminal `*GeminiDecisionsUpstreamError`: 400/413/422 preserve status with a fixed message; other non-failover terminal statuses (e.g. 404) become 502 with a fixed message; the upstream text stays in ops (`patch:317-330`; handler `:513-529`). Failover exhaustion is nil-guarded: `handleFailoverExhausted` when the error exists, `handleFailoverExhaustedSimple` otherwise (`patch:392-402`; handler `:549-593`).
- Non-replay: one attempt per account, zero same-account retry limit, no 503 exclusion reset, and no replay after an accepted 2xx whose projection fails (handler `:637-662`). `ForwardDecisions` returns a complete result even after a client cancel and the handler records usage (`handler:664-682`).
- Ops: `RecordDecisionsResponseError` shares one fixed `response_error` event (`service:1074-1088`); prompt blocks use the request-scoped mark and no response_error. No new log field carries the API key, request body, or prompt text; the added fields are user/API-key/account IDs and the fixed component name (`patch:80-81`, `:135-136`, `:365-369`).
- No `time.Sleep` in the five suites. `gofmt -l` is clean for all eight production files and all five test files; `git diff --check` is clean; no trailing whitespace.

### Test hygiene

- All five plugin test files declare `//go:build unit` and a matching `// sub2api-package:` header (`protocol:1-3`, `service:1-3`, `handler:1-3`, `routes:1-5`, `prompt:1-3`). Zero test files are in the patch. The five plugin suites pass in all five packages under the filtered run.
- The full five-package run is green except B1. The blocking failure is a missing upstream test-manifest entry, not a bridge behavior failure.

## 5. Bottom line

- **Ship-blocking:** B1 only. The required five-package test gate fails because `/decisions` is unclassified in the upstream prompt-audit route manifest. Fix it in the plugin's flat test overlay (not the production patch), then rerun the full five-package gate.
- **Structural:** the implementation is not the suspected 200-line schema duplication. The translator delegates Google's limits and uses stdlib JSON; the shared handler core avoids a second loop. The concrete cuts (S1–S4) total ≈ 25–30 lines, plus comment/message fixes.
- **Behavioral:** protocol translation, billing policy, mandatory usage, endpoint metadata, non-replay, and native TypeSafe isolation all check out against the PRD/design and the five plugin suites. The remaining risks are the extra-answer passthrough (N1), the empty `prompt_feedback` classification (N2), the exhaustion-vs-fixed-mask contract wording (N3), and the test gaps in N5.
