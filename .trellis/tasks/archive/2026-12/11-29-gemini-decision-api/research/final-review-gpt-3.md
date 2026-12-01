# Independent review, round 3

The refactor meets the main ownership and retry contracts. One response media-type defect blocks acceptance. One error-type dependency needs structural cleanup.

I read all 689 patch lines and all five Decisions test files. I compared the applied code with both upstream System One files.
The review used pristine Sub2API `v0.2.26`, commit `9494105c7e350937a61bd78b3f913a5a10867f58`.

## Blocking

### B1. The handler can serve upstream HTML from the gateway origin

Location: `plugins/gemini-decisions/patches/gemini-decisions.patch:237` and `plugins/gemini-decisions/patches/gemini-decisions.patch:241`.

The handler accepts any nonempty upstream `Content-Type`. `ParseUsage` checks JSON syntax and usage, but permits HTML inside JSON strings.
For example, this accepted response reaches `c.Data` with its `text/html` media type:

```http
HTTP/1.1 200 OK
Content-Type: text/html

{"answers":{"q":"<script>alert(document.domain)</script>"},"usage":{}}
```

A browser that renders this response executes the script under the gateway origin. JSON validation does not prevent HTML execution.
The header filter does not solve this. The handler explicitly sets the supplied media type after filtering.

The upstream template prevents this at `backend/internal/service/gateway_systemone.go:185`. It permits JSON media types and changes other types to `application/json`.
For this JSON-only endpoint, emit `application/json`. Keep the upstream status and body bytes unchanged.

The current header test omits upstream `Content-Type`, so it checks only the default.
Evidence: `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:168` and `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:188`.

## Structural or redundancy

### S1. Terminal Decisions errors depend on the explicit-cache error contract

Location: `plugins/gemini-decisions/patches/gemini-decisions.patch:685` and `plugins/gemini-decisions/patches/gemini-decisions.patch:223`.

`GeminiCachedContentUpstreamError` carries more than a status and body.
Its `UpstreamGateway` field, `NotFound` method, and `RetryableOnOtherAccount` method describe explicit-cache resource behavior.
Its `Error` method identifies the request as cached content.

Upstream evidence: `backend/internal/service/gemini_cached_content.go:593`, `backend/internal/service/gemini_cached_content.go:600`, and `backend/internal/service/gemini_cached_content.go:624`.

The current Decisions caller reads only status and body, so this coupling does not currently alter its control flow.
However, the endpoint now depends on an unrelated resource contract and exposes misleading error identity.
System One uses its own `SystemOneUpstreamError` at `backend/internal/service/gateway_systemone.go:24`.
Use a small Decisions terminal error with status and body. Keep the handler as the response owner.

`GeminiDecisionsForwardResult` is appropriate reuse. It adds required HTTP response fields to shared billing metadata.
Its shape matches `SystemOneForwardResult` without an unused `ContentType` field.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:524` and upstream `backend/internal/service/gateway_systemone.go:17`.

## Nitpick

### N1. The handler tests do not directly exercise the switch-budget limit

Location: `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:108` and `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:138`.

The first test checks one failure followed by success. The second checks a pool with one account.
Neither proves that remaining eligible accounts stay unused after the switch budget ends.
An optional three-account case with `maxAccountSwitches = 1` and repeated failures would check exactly two attempts.

The implementation retains the correct budget check through `HandleFailoverError`.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:209` and upstream `backend/internal/handler/failover_loop.go:245`.

## Verified clean

### Response ownership and accepted-response failures

- The service makes one `httpUpstream.Do` call and has no retry loop or backoff. Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:587`.
- The service never writes a client response. Its bounded reader receives a nil write callback. Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:597`.
- Accepted transport errors, read errors, oversized bodies, non-object bodies, and malformed usage converge on one fixed `response_error` event.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:606` and `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:249`.
- This path returns no `UpstreamFailoverError`. The handler therefore cannot replay an accepted response.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:625` and `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:195`.
- The handler writes successful bytes and terminal upstream errors. The response media-type defect is B1.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:225` and `plugins/gemini-decisions/patches/gemini-decisions.patch:241`.

### Eligibility and failover

- The three-part account predicate excludes OAuth, Code Assist, Vertex SA, Vertex Express API Key, and Antigravity.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:531` and `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:105`.
- Exclusions resolve the effective group before listing accounts. They remain separate from failed accounts and do not spend switch attempts.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:536`, `plugins/gemini-decisions/patches/gemini-decisions.patch:143`, and `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:81`.
- Exactly one post-selection eligibility check follows account refresh and profit admission. The service does not repeat it.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:179` and `plugins/gemini-decisions/patches/gemini-decisions.patch:192`.
- The handler passes a zero same-account retry limit. It never calls `HandleSelectionExhausted`, so a 503 cannot clear failed IDs.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:147` and `plugins/gemini-decisions/patches/gemini-decisions.patch:209`.
- This deliberate difference from System One preserves one attempt per account. Failed accounts remain excluded until the request ends.
  Evidence: `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:108` and `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:138`.

### Each model-prefix removal has an independent input

| Input | Exact patch location | Reason to keep it |
| --- | --- | --- |
| Client body model | `plugins/gemini-decisions/patches/gemini-decisions.patch:75` | Establish the bare internal request model. Keep the original value only for rewrite comparison. |
| Composite route lookup | `plugins/gemini-decisions/patches/gemini-decisions.patch:439` | Route middleware runs before the handler boundary. Restore the original body after lookup. |
| Composite configuration target | `plugins/gemini-decisions/patches/gemini-decisions.patch:97` | A configured target can independently contain `models/`. |
| Channel configuration target | `plugins/gemini-decisions/patches/gemini-decisions.patch:101` | Normalize channel mapping output before scheduling and usage fields. |
| Account mapping target | `plugins/gemini-decisions/patches/gemini-decisions.patch:562` | Normalize the last mapping output before forwarding and upstream billing metadata. |

These five operations do not repeat normalization of one unchanged value. Each boundary can introduce a new prefixed name.
Removing a configuration-output operation can leave a prefixed billing model that misses the exact fallback price.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:466` and `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:297`.

The body model is parsed once for the forwarding decision. Rewriting preserves opaque fields and exact JSON numbers.
Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:74` and `plugins/gemini-decisions/tests/test_gemini_decisions_protocol_test.go:29`.

### Error policy, billing, and diagnostics

- HTTP 400/413/422 bypass account-state policy and failover. Tests check preserved bodies, one attempt, and unchanged policy counters.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:666` and `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:161`.
- Other HTTP errors invoke native policy once. Failover errors carry the actual response body and headers.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:669` and `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:204`.
- Transport classification receives the original transport error. Persistent DNS failure and transient EOF produce different native account-state outcomes.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:593` and `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:420`.
- Complete responses retain usage after cancellation. Mandatory recording captures a copied `ForwardResult`, without the response body.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:244` and `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:342`.
- Input usage subtracts cached tokens with a zero floor. Output usage includes thought tokens.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:340` and `plugins/gemini-decisions/tests/test_gemini_decisions_protocol_test.go:58`.
- Input and cache-read fallback prices both equal $0.10 per million tokens. Dynamic, channel, and group prices retain priority.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:454` and `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:295`.
- Bare requested models, mapped pricing, and both Decisions endpoint fields reach real usage records.
  Evidence: `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:81`, `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:206`, and `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:304`.
- New diagnostic fields contain account and proxy attribution. The patch adds no API-key, request-body, or prompt-text log field.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:614`, `plugins/gemini-decisions/patches/gemini-decisions.patch:655`, and `plugins/gemini-decisions/patches/gemini-decisions.patch:271`.

### Scope, reuse, and test quality

- The shared text walker serves moderation and prompt audit. It excludes media data and URIs.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:345`, `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:447`, and `plugins/gemini-decisions/tests/test_gemini_decisions_prompt_audit_test.go:11`.
- Route tests exercise Google authentication, public-model authorization, Composite lookup, body restoration, and endpoint metadata.
  Evidence: `plugins/gemini-decisions/tests/test_gemini_decisions_routes_test.go:54`, `plugins/gemini-decisions/tests/test_gemini_decisions_routes_test.go:110`, and `plugins/gemini-decisions/tests/test_gemini_decisions_routes_test.go:164`.
- Pure-helper, service, and handler assertions check different contracts. Their shared scenarios verify both behavior and call-site integration.
  Evidence: `plugins/gemini-decisions/tests/test_gemini_decisions_protocol_test.go:58`, `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:119`, and `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:81`.
- No new test contains a sleep. Cancellation tests use reader callbacks. The handler reuses the native billing fixture and its existing usage wait.
  Evidence: `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:329`, `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go:378`, and upstream `backend/internal/handler/gemini_cached_contents_billing_test.go:393`.
- Apart from S1, I found no unused new field, unused parameter, pass-through wrapper, removed-feature residue, or helper that needs a new abstraction.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:298`, `plugins/gemini-decisions/patches/gemini-decisions.patch:311`, and `plugins/gemini-decisions/patches/gemini-decisions.patch:556`.
- Production patch targets contain no test files and do not overlap existing plugin targets.
  Evidence: `plugins/gemini-decisions/patches/gemini-decisions.patch:1`, `plugins/gemini-decisions/patches/gemini-decisions.patch:281`, and `plugins/gemini-decisions/patches/gemini-decisions.patch:502`.

### Independent check results

`git apply --binary --check`, patch application, and `git diff --check` passed on the pristine commit.
`gofmt -l` reported no files among the three new production files and five Decisions test files.

Both commands below exited 0 in the patched tree's `backend` directory:

```sh
go test -mod=readonly -tags=unit -count=1 -run 'Test(GeminiDecisions|Decisions)' ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit
go vet -mod=readonly -tags=unit ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit
```

All five focused package results passed. These checks do not exercise B1's HTML media type.
The assignment excluded full build scripts. This review supplies no new standalone or combined executable-build evidence.

The temporary source tree moved to `~/.Trash/gemini-decisions-review3` after the checks.
