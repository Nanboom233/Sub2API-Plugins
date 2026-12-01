# Overall Verdict

**MINOR_FINDINGS**

The production patch has no material redundancy that warrants another code revision.
The active specs contain factual drift and small style violations. Correct the factual drift before declaring the spec sync complete.

This audit read all 1,357 patch lines and all 2,473 business-test lines.
It also read all 12 active backend specs, all three thinking guides, and the six requested task files.
No Go test, build, executable version probe, or new checkout ran.
The runtime acceptance evidence remains the PASS in [bridge-recheck3-gpt.md](bridge-recheck3-gpt.md).

Source references below use applied upstream line numbers unless they name a repository file.
The applied files exist as additions in `plugins/gemini-decisions/patches/gemini-decisions.patch`.
Test references use the flat files under `plugins/gemini-decisions/tests/`.

# Anti-Redundancy Audit

## Cuttable / Real Redundancy

All savings below are estimates. They are not cumulative when the affected setup overlaps.

| ID | Exact source | Finding and possible cut | Estimated saving | Class and action |
| --- | --- | --- | ---: | --- |
| R1 | `test_gemini_decisions_handler_test.go:757`, `:774`, `:783` | The first ownership test repeats setup now available through `decisionsOwnedFixture`, `serveOwnedSystemOne`, and `decisionsJSONModel`. Retain its platform/source assertions and all six cases. | 15–25 lines | Test. Minor. Use the existing helpers during the next test edit. |
| R2 | `test_gemini_decisions_handler_test.go:278` | The pricing test repeats the gateway construction that `useDecisionsGateway` owns at line 717. Pass its channel through `decisionsGatewayOptions`. | 8 lines | Test. Minor. No new helper is needed. |
| R3 | `test_gemini_decisions_handler_test.go:734`, `:1095` | `useDecisionsResolverBilling` has one caller and only forwards to `useDecisionsGateway`. Call the latter directly. | 5 lines | Test. Cosmetic. Defer. |
| R4 | `test_gemini_decisions_handler_test.go:476`, `:540`, `:770`, `:1096` | Four success-response closures duplicate `decisionsSystemOneResponse` at line 802. Use that function. Keep line 439 because its `text/html` header tests header isolation. | 8 lines | Test. Minor. Defer. R1 can absorb one occurrence. |
| R5 | `test_gemini_decisions_handler_test.go:897`, `:1010`, `:1054` | Three identical local price-card constructors can share one package-private fixture. | About 6 lines net | Test. Cosmetic. Defer. |
| R6 | `service/gemini_decisions_service.go:84`, `:90`, `:248` | Bridge forwarding computes the native account target, then replaces it through a helper that repeats the same account lookup. Select the native or bridge branch before resolving the target. | 0–2 lines | Production. Minor repeated work. No current correctness effect. Defer. |
| R7 | `pkg/geminidecisions/decisions.go:221`, `:227` | These private branches handle invalid string/object/array JSON after the sole production caller already decoded valid `json.RawMessage` values. Their syntax-error returns cannot run through that caller. | About 4 lines | Production. Cosmetic. Defer. Keep missing/null/primitive state checks. |

R7 does not justify ignoring errors in public helpers.
`ExtractModel`, `RewriteModel`, `ParseUsage`, and both exported translators accept bytes from external boundaries.
Their input errors remain necessary.

## Audited & Earned

| Boundary | Why it earns its lines |
| --- | --- |
| Shared `serveDecisions` core | Both protocols share concurrency, billing, eligibility, account waits, profit admission, forwarding, and mandatory usage. Entry-specific envelopes remain explicit. |
| `clientBody`, `wireBody`, and `wireModel` | Audit and payload hashing need original bytes. Google needs translated bytes. The original model spelling determines whether rewriting is necessary. |
| Model normalization at Composite, channel, and account outputs | These are distinct configuration inputs. Each can introduce a new prefix after request admission. Removing one boundary can break scheduling or pricing. |
| Raw ownership key versus bare billing key | Account ownership matches the exact configured public key. Restrictions and usage need the bare price key. The prefixed-key regressions establish this distinction. |
| Handler line 163 versus lines 328–329 | The early strip prepares restriction context. The later strips normalize fields returned by `clientRequestedUsageFields`, which can restore the raw public context value. Deleting the later strips breaks prefixed billing. |
| Repeated ownership lookup | Selection needs the raw key before choosing an account. Forwarding needs its claim after choosing an account. Passing mutable selection details through more layers would add coupling. |
| Pre-selection exclusions and post-hydration eligibility | The first avoids spending switch budget on unsuitable accounts. The second checks the account that will actually receive the request. |
| Empty-target and alias guards | A native account target can normalize to empty. The bridge must also reject `jev-latest` as a Google target. The inner empty-effective fallback adds no separate branch body worth cutting. |
| `writeSystemOneDecisions` model fallback | A successful current forwarder supplies `UpstreamModel`. The two-line fallback keeps the projection boundary explicit and matches the documented result contract. It offers no material cut. |
| `decisionsError` and `decisionsExhausted` | These helpers have multiple callers and keep protocol envelope differences out of the shared loop. |
| Service exports | The handler uses the eligibility, exclusions, ownership, restriction-context, forwarding, result, and response-error APIs across packages. No unused public testing API was found. |
| Typed bridge context and two `gateway_forward.go` hooks | Both scheduler modes use existing native restriction functions. The context gates preserve native requests. A parallel scheduler would duplicate much more code. |
| `typesafe.JevLatestModel` import | The service reuses the established alias constant. The protocol package keeps its private literal to retain its standard-library-only boundary. Neither adds TypeSafe transport behavior. |
| Exact fallback-price branch | Registration alone does not select that price through the native fallback lookup. The exact branch avoids generic Gemini-family guessing. |
| Accepted-response handling | A complete valid result records mandatory usage even after cancellation. An unreadable accepted response records a fixed error and never replays. These are distinct outcomes. |
| Protocol, service, handler, route, and audit suites | They test different boundaries. Translator tests cannot prove billing, middleware dispatch, account health, response-body closure, or audit integration. |
| Both scheduler modes | Earlier ownership and restriction failures depended on scheduler behavior. These cases are necessary regressions. |
| Handler HTTP flow and registered-route HTTP flow | The handler fixture tests billing and failover. The registered route tests authentication, dispatch, body restoration, and middleware contracts. |
| Package-local stubs | Each suite retains native private-package access. Sharing them across packages would require a new testing interface. |

The patch adds no braceless block, crowded statement chain, retry framework, response-writing service, or schema-validation framework.
Its explicit error paths and body closure points remain readable.
Some contract comments repeat the spec because they explain the local model and non-replay boundaries.

One comment needs more precise wording.
At `handler/gemini_decisions_handler.go:144`, the comment says the inflight estimate uses the effective model.
The call at line 193 uses `tokenInflightEstimate(req.baseModel, req.wireBody)`, before channel mapping changes the model.
The implementation matches the task. The comment should name the base model.

## Test inventory

| Suite | Lines | Top-level tests |
| --- | ---: | ---: |
| Handler | 1,110 | 28 |
| Protocol | 369 | 9 |
| Service | 486 | 15 |
| Routes | 456 | 9 |
| Prompt audit | 52 | 2 |
| Total | 2,473 | 63 |

All five suites use the unit build tag and native package annotations.
The task also records 227 subtests. This static audit did not re-execute or recertify that runtime total.
No complete top-level test duplicates another test enough to justify removal.
The useful cuts concern setup, not assertions or coverage.

# Full Active-Spec Compliance Matrix

## Factual findings

### D1. Distinguish the restricted target, usage model, and billed model

`backend/gemini-decisions.md:138` overstates alignment between all restriction sources and actual billing.
Line 178 calls `UsageLog.Model` the concrete served model.
The service sets `ForwardResult.Model` to the effective pre-account model and `UpstreamModel` to the actual target.

The custom-claim case at `test_gemini_decisions_handler_test.go:928` makes the difference explicit.
With source `upstream`, the restriction checks `custom-decision-1` against its configured price card.
The request forwards that target, but native usage billing still costs $0.10 through `result.Model = gemini-decision-1`.
The configured custom price would cost $2.00 if it controlled this usage charge.
The ownership test at lines 792–795 also asserts distinct usage and upstream models.

The table at spec line 145 correctly names the restricted target.
Add the billing nuance beside that table and in the pricing section.
Describe `UsageLog.Model` as the effective pre-account model. Describe `UpstreamModel` as the actual forwarded target.

The same broad alignment claim appears in `design.md:112` and `prd.md:41`.
The design already documents the preserved native billing behavior at lines 117–118.
Reconcile the broad wording with that more precise description.
This finding concerns documentation. It does not request a billing-policy change.

### D2. Qualify routing and target fallback

At `backend/gemini-decisions.md:101`, mixed Composite groups without one exact Gemini claim do not always stay native.
An explicit route or platform detection can already resolve them to Gemini.
Line 100 and PRD R9 correctly describe that route priority.
Qualify lines 101–102 as ownership fallback when no earlier route resolves the request.

At spec line 159, the bridge guard does not always select the canonical model.
`service/gemini_decisions_service.go:257` first restores `effectiveModel`.
It selects the canonical model only when that effective model is empty or `jev-latest`.
A custom effective model therefore remains custom after an unusable alias target.

### D3. Narrow byte-preservation and projection claims

At `backend/gemini-decisions.md:266`, an unmapped native request preserves its body only if model normalization requires no rewrite.
A body containing `models/gemini-decision-1` still requires a bare outbound model.
The rewrite condition at service line 93 establishes this exception.

At spec line 184, “drops extra unknown upstream keys” is too broad.
The translator drops extra answer IDs and top-level fields.
`projectSystemOneAnswer` keeps additional fields inside each requested answer object.
Use “drops extra answer IDs” to match the implementation and the N1 requirement.

At spec line 105, “in one pass” means one initial root decode, not one decode of the complete payload.
The translator decodes nested questions, criteria, and state separately.
The same phrase appears in PRD R9, `design.md:98`, and `implement.md:46`.
Describe the root decode and raw nested values directly.
The design also places resolved-model normalization in the handler. The translator owns that normalization at protocol line 141.

### D4. Resolve the existing-fixture exception consistently

`backend/minimal-linux-delivery.md:73` says production patches contain no tests.
`backend/directory-structure.md:85` and `backend/quality-guidelines.md:12` permit necessary edits to existing upstream fixtures.
The Decisions patch uses that exception correctly for `prompt_audit_route_coverage_test.go`.

PRD R1 at line 33 still says zero test code in the patch.
`implement.md:19` still marks an export with zero test files as complete.
AC1 and implementation step 6 correctly permit the existing fixture update.
Update the older statements and `check.jsonl:1` to use the same exception.
The patch should keep the existing fixture edit.

### D5. Separate new STE findings from inherited style debt

The new `gemini-decisions.md` has zero semicolons, contractions, or prose apostrophes outside code.
Its prose paragraphs stay within six sentences. Its instructions stay within 20 words.
Its handler-suite table description at line 279 has 26 words and exceeds the 25-word description limit by one.
The routes description has 21 words and passes. Table delimiters and path columns do not count as sentence words.

The modified index retains an existing semicolon at line 34 and a possessive apostrophe at line 39.
The directory guide retains an existing possessive apostrophe at line 140.
These do not originate in the Decisions additions, but they fail the requested whole-file punctuation check.
Existing long prose paragraphs also remain in index lines 5–15 and 60–67 and directory lines 47–52, 58–66, and 84–93.
Their sentence totals exceed six.

The new index row and directory addition pass these sentence and punctuation checks.
D1 requires distinct names for the effective model, upstream target, restricted model, and billed model.
That terminology fix matters more than the one-word table excess.

## One row per active file

Paths in this table are relative to `.trellis/spec/`, except the task rows.

| File | Result | Evidence or required correction |
| --- | --- | --- |
| `backend/index.md` | Minor style debt | Correct plugin row, baseline, and links. Inherited STE issues in D5. |
| `backend/directory-structure.md` | Conforms for this change | Three new files, six production edits, one existing fixture edit, five flat suites, and plugin ownership match. Inherited STE issues in D5. |
| `backend/gemini-decisions.md` | Factual corrections required | D1–D3 and D5. All listed signatures, constants, error text, file counts, and suite counts otherwise match. |
| `backend/minimal-linux-delivery.md` | Contract wording conflict | D4. Prior standalone/combined build evidence establishes delivery. No new delivery inputs changed. |
| `backend/error-handling.md` | Conforms | One attempt per account, bounded reads, body closure, cancellation before account mutation, no accepted-response replay, and native error owners. |
| `backend/logging-guidelines.md` | Conforms | No new secret/body/prompt log fields. Fixed response-error messages. Native sanitized upstream diagnostics retain their documented boundary. |
| `backend/quality-guidelines.md` | Conforms | Flat native suites, existing fixture exception, synthetic fixtures, focused gates, and reused unchanged evidence. No commit occurred. |
| `backend/database-guidelines.md` | Conforms | No schema, repository, history, or settings write path added. Usage recording uses the existing gateway owner. |
| `backend/runtime-installation.md` | No affected contract | Decisions does not edit administrator evaluation sending, state, history, page, or authentication. |
| `backend/native-inspection.md` | No affected contract | No inspection scheduler, participation, verdict, model-control, or persistence change. |
| `backend/api-key-quota.md` | No affected contract | No quota probe, custom script, identity guard, account write-back, or quota UI change. |
| `backend/gemini-signature-rectifier.md` | No affected contract | No `ForwardNative`, rectifier policy, settings, or native signature recovery change. |
| `guides/index.md` | Conforms | Authorized report only. Read-only Python uses `-B`. No credential use, dependency change, or license change. |
| `guides/code-reuse-thinking-guide.md` | Minor test cleanup | Shared protocol/text owners and the handler core prevent production duplication. R1–R5 identify local fixture cleanup. |
| `guides/cross-layer-thinking-guide.md` | Documentation alignment required | Actual model flow remains explicit. D1–D3 correct its description. The guide itself contains inherited repeated checklist sections. |
| STE across the three changed specs | Partial | D5 lists exact findings. No new long paragraph, passive-voice pattern, or contraction was found in the added Decisions prose. |
| `task.json` | Valid, minor title drift | JSON parses. Status remains `in_progress`. The description mentions only the native route and can also name the bridge. |
| `prd.md` | Corrections required | D1, D3, and D4. AC1 already contains the fixture exception. R9 correctly includes explicit route and detection dispatch. |
| `design.md` | Corrections required | D1 and D3. The ten-file boundary and native TypeSafe preservation match the patch. |
| `implement.md` | Corrections required | D3 and D4. Step 6 reflects the final ten-file boundary and required unfiltered gates. |
| `implement.jsonl` | Valid | All 16 JSON records parse and all 16 file paths exist. No broken context path. |
| `check.jsonl` | Valid with stale reason | All 14 JSON records parse and all 14 file paths exist. Record 1 needs the existing-fixture exception. |

All 36 local links in the three changed specs resolve.
The four local anchor references also match their destination headings.
The added signatures match the patch, including both translator return contracts and the two bridge context APIs.
`GeminiDecisionsModel`, `ErrDecisionsPromptBlocked`, and `EndpointGeminiV1BetaDecisions` match their exact values.

The error matrix matches the implementation, including safety-block 400, empty feedback 502, terminal masking, and failover exhaustion.
N1 projects only requested answer IDs. N2 requires a non-blank string block reason and no answers.
Mandatory usage precedes projection. Native forwarding keeps its separate account-mapping path.

The build description at spec line 285 is accurate.
`tests/support.py:62` filters Go tests by discovered names.
`scripts/build.py:228` vets only server, routes, and web.
The prior unfiltered five-package test and vet evidence therefore remains relevant.

# Recommended Action

Correct D1–D4 and the handler contract comment before marking spec synchronization complete.
Use the existing native billing behavior as the source of truth. Do not change prices to make the prose true.
Shorten the 26-word suite description. Treat inherited STE cleanup as a separate small documentation edit.

Defer R1–R7 until the affected files next change.
The estimated savings do not justify reopening the verified production candidate now.
Keep every behavior case, both scheduler modes, the existing route fixture, and the raw ownership key.

The next owner is terminal `t1w2`. Completion requires accurate spec wording, consistent task claims, and valid local references.
Documentation-only corrections require no new Go test or build under the active quality contract.
