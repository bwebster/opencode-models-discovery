# Bifrost Inline Model Metadata Enrichment

## Context

This document describes the problem and proposed solution for supporting [Bifrost](https://getbifrost.ai) as a provider in this plugin with working context and cost metadata.

Bifrost is an OpenAI-compatible AI gateway that aggregates multiple upstream providers (OpenAI, Anthropic, Bedrock, etc.) behind a single endpoint. Users configuring Bifrost as an `@ai-sdk/openai-compatible` provider find that model discovery works — models are injected correctly — but context window sizes and cost information are never populated in OpenCode. This document explains why, and proposes a new `modelInfoFormat: "bifrost"` option to address it.

Reference: [Bifrost List Models API](https://docs.getbifrost.ai/api-reference/models/list-available-models)

---

## Problem Statement

Bifrost uses compound model IDs in the format `provider/model`, for example:

- `bedrock/anthropic.claude-sonnet-4-6`
- `openai/gpt-4o`
- `anthropic/claude-3-opus`

The existing `modelInfoFormat: "models.dev"` enrichment cannot match these IDs. The matcher strips the outer provider prefix (the Bifrost provider ID in `opencode.json`) but the remaining segment is still a compound `provider/model` string — which does not match any entry in the models.dev catalog, which uses single-segment model IDs like `claude-sonnet-4-5` or `gpt-4o`.

The existing `modelInfoFormat: "litellm"` option is not viable either. It requires a `/v1/model/info` endpoint on the provider, which Bifrost's standard `/v1` path does not expose.

The core issue is that Bifrost already returns the metadata the plugin needs — context length, token limits, and pricing — as inline fields on each model object in the `/v1/models` response. The plugin has no enricher that reads from this location.

### Bifrost `/v1/models` Response Shape

Each model entry in Bifrost's `/v1/models` response includes (per Bifrost's [OpenAPI spec](https://docs.getbifrost.ai/api-reference/models/list-available-models), abridged to the fields this enricher uses):

```json
{
  "id": "bedrock/anthropic.claude-sonnet-4-6",
  "name": "Claude Sonnet 4.6",
  "normalized_name": "Claude Sonnet 4.5",
  "context_length": 200000,
  "max_input_tokens": 200000,
  "max_output_tokens": 8192,
  "pricing": {
    "prompt": "0.000003",
    "completion": "0.000015",
    "input_cache_read": "0.0000003",
    "input_cache_write": "0.00000375"
  }
}
```

Bifrost's `pricing` object also includes `request`, `image`, `web_search`, and `internal_reasoning` fields, and the model object includes other fields (`top_provider`, `architecture`, `supported_parameters`, etc.) not relevant to this enricher. All fields consumed by this enricher are optional in the Bifrost schema. An enricher must handle absent or non-numeric values gracefully, consistent with how `vllm.ts` handles `max_model_len`.

---

## Proposed Solution

Add a new `modelInfoFormat: "bifrost"` option that reads `context_length`, `max_input_tokens`, `max_output_tokens`, and `name`/`normalized_name` directly from each model's raw `/v1/models` entry, without making any secondary metadata request.

This follows the same pattern as the existing `"vllm"` format, which also reads inline fields from the raw model object rather than from a separate endpoint.

### Token Limits

The enricher should map Bifrost fields to OpenCode's `limit` object as follows:

- `limit.context` — prefer `max_input_tokens`; fall back to `context_length` when absent.
- `limit.input` — set from `max_input_tokens` when present.
- `limit.output` — set from `max_output_tokens` when present.

`context_length` and `max_input_tokens` are not a total-window/input-only split. Inspection of Bifrost's source (`core/schemas/models.go`, `transports/bifrost-http/handlers/inference.go`) shows Bifrost's primary metadata source is a LiteLLM-format pricing datasheet that has no `context_length` field at all — Bifrost populates `context_length` by falling back to `max_input_tokens` whenever a provider doesn't supply one natively. `max_output_tokens` is a cap on generation *within* the context window, not additive to it (e.g. OpenRouter's `anthropic/claude-sonnet-4.5` reports `context_length: 1000000` and `max_completion_tokens: 64000` — 64k is a slice of the 1M window, not on top of it). The one exception is Gemini, where Bifrost computes `context_length = max_input_tokens + max_output_tokens` before the model reaches `/v1/models`. Given `context_length` and `max_input_tokens` are usually redundant proxies for the same total-window figure, preferring `max_input_tokens` (the more universally populated field) and falling back to `context_length` is a reasonable, low-risk default — this matches the convention in `litellm.ts`.

OpenCode's schema requires `limit.context` and `limit.output` together (`limit.input` is optional). The `limit` object should therefore only be set when both a usable `context` value (from `max_input_tokens` or `context_length`) and a usable `max_output_tokens` value are present; there is no fallback source for `limit.output`. Zero and negative values should be ignored, consistent with other enrichers.

### Model Names

Bifrost includes both `name` and `normalized_name` fields. `normalized_name` is Bifrost's canonical human-readable label derived from its pricing catalog (e.g. `"Claude Sonnet 4.5"`). When `smartModelName` is enabled, the enricher should use `normalized_name` in preference to `name`, and fall back to the plugin's existing `formatModelName` behavior when neither is present.

Supporting `normalized_name` requires the `getModelName` hook to receive the raw model object alongside the model ID, so it can read fields beyond what is available from the ID alone. The existing `getModelName?(modelId: string)` signature will be extended to `getModelName?(modelId: string, rawModel?: Record<string, unknown>)`. This is a backwards-compatible change — existing enrichers that only use `modelId` can safely ignore the second argument. `normalized_name` support is included in the initial implementation rather than deferred, since it's the main reason `smartModelName` is useful for Bifrost.

### Pricing

OpenCode's model config schema supports a `cost` object (`cost.input` and `cost.output`, both required together; `cost.cache_read` and `cost.cache_write` optional), expressed in dollars per million tokens.

Bifrost's `/v1/models` response includes pricing as string-encoded per-token costs under `pricing.prompt`, `pricing.completion`, `pricing.input_cache_read`, and `pricing.input_cache_write` (e.g. `"0.000003"`). To populate `cost`, the enricher must:

1. Parse each string to a number.
2. Multiply by 1,000,000 to convert from per-token to per-million-token pricing.
3. Map `pricing.prompt` → `cost.input`, `pricing.completion` → `cost.output`, `pricing.input_cache_read` → `cost.cache_read`, `pricing.input_cache_write` → `cost.cache_write`.

`cost` should only be set when both `pricing.prompt` and `pricing.completion` parse to usable positive numbers, consistent with `cost.input`/`cost.output` being required together in the schema. `cost.cache_read` and `cost.cache_write` are optional and set independently, only when their respective Bifrost fields parse to usable positive numbers.

### No Secondary Request

Unlike `"litellm"`, this enricher requires no secondary HTTP request. All data comes from the same `/v1/models` response the plugin already fetches during discovery. This also means the enricher receives no constructor data — it reads everything from `rawModel` passed to `applyModelInfo` at enrichment time.

---

## Configuration

```json
{
  "provider": {
    "bifrost": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Bifrost",
      "options": {
        "baseURL": "https://your-bifrost-instance.example.com/v1",
        "apiKey": "{env:BIFROST_VIRTUAL_KEY}",
        "modelsDiscovery": {
          "enabled": true,
          "modelInfoFormat": "bifrost",
          "smartModelName": true
        }
      }
    }
  }
}
```

---

## Acceptance Criteria

- `modelInfoFormat: "bifrost"` populates `limit.context`, `limit.input`, and `limit.output` from Bifrost's inline response fields.
- `limit` is only set when both `limit.context` and `limit.output` resolve to usable positive numbers, consistent with the OpenCode schema requiring both together.
- `modelInfoFormat: "bifrost"` populates `cost.input` and `cost.output` (converted from Bifrost's per-token pricing to per-million-token pricing) when both `pricing.prompt` and `pricing.completion` are present and parse to usable positive numbers.
- `cost.cache_read` and `cost.cache_write` are populated from `pricing.input_cache_read` and `pricing.input_cache_write` respectively, independently of each other and of `cost.input`/`cost.output`.
- When `smartModelName` is enabled, `normalized_name` is used as the display name where available.
- No secondary HTTP request is made when `modelInfoFormat: "bifrost"` is configured.
- Discovery continues normally when token limit or pricing fields are absent.
- All existing tests pass.
