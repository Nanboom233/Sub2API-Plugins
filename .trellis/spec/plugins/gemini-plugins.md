# Gemini Plugins

## Gemini Decisions API

Owner: `plugins/gemini-decisions/patches/gemini-decisions.patch`.
Serve `POST /v1beta/decisions` and Gemini-group `POST /v1/systemone` only on Gemini Developer API key accounts, excluding Vertex AI, Gemini OAuth, Code Assist, and Antigravity accounts.
Keep native TypeSafe routes, model listing endpoints, database schemas, frontend controls, and Wire files unchanged.

Restore the request body after composite model inspection so downstream handlers read complete bytes.
Route `POST /v1/systemone` to Decisions only when the effective group resolves to Gemini, keeping mixed or ambiguous Composite groups with an eligible TypeSafe account on native System One.
Never write `c.Writer` inside the service layer, and submit one mandatory usage task before writing any 2xx response.
Return upstream client validation errors directly before calling `RateLimitService.HandleUpstreamError` so client mistakes never penalize accounts.
Classify bridged empty answers as a client safety block only when `prompt_feedback` carries a non-blank `block_reason`.
Register exact fallback pricing only for verified Decisions models without wildcard prefix matching.

## Gemini Native Signature Rectifier

Owner: `plugins/gemini-signature-rectifier/patches/gemini-signature-rectifier.patch`.
Gate proactive normalization and recovery behind a dedicated default-off setting read through the existing settings service without changing constructors or `wire_gen.go`.
Clean only direct `contents[].parts[]` metadata via raw JSON so nested arguments and large integers stay exact, rolling back if cleanup removes all Contents and keeping cleanup idempotent.
Activate recovery only on an explicit thought-signature match after cached-content and error-policy handling, performing at most one sanitized recovery resend outside the ordinary transient retry budget.
Never fabricate local `countTokens` results after a second signature rejection, and never mutate prior request state on skip or exhaust.

Wrong: classify empty `prompt_feedback: {}` as a client safety block, or charge a rectifier resend against the ordinary retry budget.
Correct: require non-blank `block_reason` for safety blocks, and track the single recovery resend with an independent flag.
