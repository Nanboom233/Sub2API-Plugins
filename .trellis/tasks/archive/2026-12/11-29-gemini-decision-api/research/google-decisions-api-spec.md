# Google Gemini Decisions API Official Specification (Primary Sources)

Verified on 2026-11-29 from primary Google AI Studio documentation:
- [Decisions API Guide](https://aistudio.google.com/docs/decisions-api)
- [Create Decision API Reference](https://aistudio.google.com/api-reference/decisions/create-decision)
- [Gemini Decision 1 Model Page](https://aistudio.google.com/docs/models/gemini-decision-1)
- [Google Launch Blog](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/)

## Endpoint & Availability

- **Method & Path**: `POST https://generativelanguage.googleapis.com/v1beta/decisions`
- **Auth**: `x-goog-api-key: <GEMINI_API_KEY>` (standard Gemini Developer API authentication)
- **Content-Type**: `application/json` (synchronous non-streaming JSON request/response; no SSE streaming)
- **Availability**: Gemini Developer API (`v1beta`) only as of Nov 2026. Vertex AI / Google Cloud is listed as "coming soon" and not live. No Batch API, context caching, Flex, or Priority inference support.
- **Model code**: `gemini-decision-1` (launched Nov 11, 2026; context window `262,144` tokens; output token limit `0`; 1–1,000 questions per request).

## Request Schema

```json
{
  "model": "gemini-decision-1",
  "input": "string | DecisionInputContent | DecisionInputContent[]",
  "questions": {
    "<question_id>": {
      "type": "noul | choice | score",
      "instructions": "string | TextContent | TextContent[]",
      "criteria": {}
    }
  }
}
```

- `model` (`string`, required): model identifier (e.g. `"gemini-decision-1"`).
- `input` (required): non-empty string, single `DecisionInputContent`, or array of `DecisionInputContent` (`text`, `image`, `audio`, `video`, `document` blocks following Interactions API schema, each object requiring `"type"`; inline base64 up to 100 MB / 50 MB PDF, Files API URI, or HTTPS URL; no YouTube or `gs://`).
- `questions` (required): object map of 1–1,000 questions; keys 1–64 ASCII chars `[A-Za-z0-9_-]+`; `instructions` required on all three types (`string | TextContent | TextContent[]`):
  - `noul`: optional `criteria` object `{"true_description": "<string>", "false_description": "<string>"}`.
  - `choice`: required `criteria` object mapping 2–255 option IDs (`1–128` chars) to string descriptions (empty string allowed).
  - `score`: required `criteria` array of 2–255 non-empty level description strings (0-based ordered rubric).

## Response Schema

```json
{
  "answers": {
    "<noul_id>": {
      "type": "noul",
      "noul": 0.99,
      "confidence": 0.99
    },
    "<choice_id>": {
      "type": "choice",
      "choice": "replacements",
      "probabilities": { "replacements": 0.98, "billing": 0.02 },
      "confidence": 0.98
    },
    "<score_id>": {
      "type": "score",
      "score": 1.12,
      "legend": { "0": "Cosmetic", "1": "Workaround", "2": "Blocked" },
      "probabilities": { "0": 0.03, "1": 0.83, "2": 0.14 },
      "confidence": 0.83
    }
  },
  "usage": {
    "total_input_tokens": 152,
    "initial_input_tokens": 152,
    "input_tokens_by_modality": [{ "modality": "text", "tokens": 152 }],
    "total_cached_tokens": 0,
    "total_output_tokens": 0,
    "total_thought_tokens": 0,
    "total_tokens": 152
  },
  "prompt_feedback": {
    "block_reason": "safety",
    "block_reason_message": "..."
  }
}
```

- **CRITICAL difference from `generateContent`**: token usage is returned under top-level `usage` (Interactions API `Usage` schema, snake_case `total_input_tokens`, `total_output_tokens`, `total_cached_tokens`, `total_thought_tokens`, `total_tokens`), NOT `usageMetadata` (`promptTokenCount`, `candidatesTokenCount`).
- `total_output_tokens` is always `0` for `gemini-decision-1`.
- Error shape (e.g. HTTP 400 safety block or validation error): `{"error": {"code": "<string>", "message": "<string>"}}`.

## Pricing & Rate Limits (Primary Docs)

- **Paid pricing**: `$0.10 / 1M input tokens` (`$0.0000001 / token`) across all modalities (text, image, audio, video, PDF), `$0 / 1M output tokens`. Shared `input` is billed once per request.
- **Rate limits (per project)**: Free 200 RPM / 50k TPM / 10k RPD; Tier 1 1,500 RPM / 1M TPM / 50k RPD; Tier 2 5,000 RPM / 4M TPM / Unlimited RPD; Tier 3 15,000 RPM / 10M TPM / Unlimited RPD.

## Upstream `Wei-Shaw/sub2api` GitHub Status

- No existing PR or issue in `Wei-Shaw/sub2api` implements `POST /v1beta/decisions` or `gemini-decision-1`.
- Related OpenAI/TypeSafe decision items:
  - PR #7922 (`feat(openai): add Decisions API with OpenRouter support`): `POST /v1/decisions` (`gpt-6-luna`), OpenAI native & OpenRouter (`/api/alpha/decisions`), new `decisions` endpoint capability, excludes OAuth/PAT/Codex, prompt audit & moderation, 404 failover.
  - Issue #7929 + PR #7948: bidirectional `POST /v1/decisions` ↔ `POST /v1/systemone` bridge.
  - Issue #7942: synthesized Chat Completions compatibility fallback for OpenAI Decisions.
