# Gemini Plugins

## Gemini Decisions API

Owner: `plugins/gemini-decisions/patches/gemini-decisions.patch`.
Serve `POST /v1beta/decisions` and Gemini-group `POST /v1/systemone` only on Gemini Developer API key accounts.
Exclude Vertex AI, Gemini OAuth, Code Assist, and Antigravity accounts.
Keep native TypeSafe routes, model listing endpoints, and database schemas unchanged.
Keep existing frontend controls and Wire files unchanged as well.

Restore the request body after composite model inspection so downstream handlers read complete bytes.
Route `POST /v1/systemone` to Decisions only when the effective group resolves to Gemini.
Keep mixed or ambiguous Composite groups containing an eligible TypeSafe account on native System One.
Reject streaming, media attachments, and blank or padded raw client models with client validation errors.
Reject unknown keys and invalid state or criteria shapes with client validation errors too.

Exclude ineligible accounts before selection so exclusions never spend the switch budget, and use zero same-account replay.
Run deferred legacy moderation immediately after account selection, releasing any acquired slot once and stopping with HTTP 403 on rejection.
Keep the raw public model key in `GeminiDecisionsOwnershipModel` for Composite lookup, stripping `models/` only on mapping targets and billed keys.
Never apply bridge alias rules to native `/v1beta/decisions` requests, and never forward System One bridge aliases upstream to Google.
Keep `/v1/systemone` free of hardcoded model allowlists and pass body bytes alone to `TranslateSystemOneRequest` because `/v1` Composite middleware rewrites the body model, while native `/v1beta/decisions` keeps reading `ResolvedUpstreamModelFromContext`.
Pass pre-channel `baseModel` to `tokenInflightEstimate` so upstream resolves channel mapping once, and pass bare `requestedBillingModel` as `displayModel` on no-account errors so bridged Composite 404 replies show the public alias.

Never write `c.Writer` inside the service layer, and submit one mandatory usage task before writing any 2xx response.
Project only requested question IDs on bridged replies, dropping extra upstream answers.
Return upstream client validation errors directly before calling `RateLimitService.HandleUpstreamError` so client mistakes never penalize accounts.
On official API-key rate limits, fall back to subsecond reset parsing only when primary parsing returns no time.
Classify bridged empty answers as a client safety block only when `prompt_feedback` carries a non-blank `block_reason`.
Treat empty or null `prompt_feedback` without answers as a gateway error without replay.

Price uncached and cached Decisions input tokens at the same fallback rate under group and channel precedence.
Register exact fallback pricing only for verified Decisions models (`gemini-decision-1` and `gemini-decision-2`) without wildcard prefix matching.
Extract non-media text fields for both semantic and keyword moderation.

## Gemini Native Signature Rectifier

Owner: `plugins/gemini-signature-rectifier/patches/gemini-signature-rectifier.patch`.
Gate proactive normalization and recovery behind a dedicated default-off setting independent of other signature toggles.
Read the gate once through the existing settings service without changing constructors or `wire_gen.go`.
Clean only direct `contents[].parts[]` metadata via raw JSON so nested arguments and large integers stay exact.
Accept bare-Tink envelopes on Vertex targets only and bypass tokens only on the first call of a retained parallel group.
Roll back if cleanup removes all Contents, and keep cleanup idempotent.

Activate recovery only on an explicit thought-signature match after cached-content and error-policy handling, never on unrelated client errors.
Perform at most one sanitized recovery resend outside the ordinary transient retry budget, rebuilding through the selected builder.
Never fabricate local `countTokens` results after a second signature rejection, and never mutate prior request state on skip or exhaust.

Wrong: classify empty `prompt_feedback: {}` as a client safety block, or charge a rectifier resend against the ordinary retry budget.
Correct: require non-blank `block_reason` for safety blocks, and track the single recovery resend with an independent flag.
