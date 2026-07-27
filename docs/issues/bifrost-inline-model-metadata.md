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

Each model entry in Bifrost's `/v1/models` response includes:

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
    "completion": "0.000015"
  }
}
```

All fields are optional in the Bifrost schema. An enricher must handle absent or non-numeric values gracefully, consistent with how `vllm.ts` handles `max_model_len`.

---

## Proposed Solution

Add a new `modelInfoFormat: "bifrost"` option that reads `context_length`, `max_input_tokens`, `max_output_tokens`, and `name`/`normalized_name` directly from each model's raw `/v1/models` entry, without making any secondary metadata request.

This follows the same pattern as the existing `"vllm"` format, which also reads inline fields from the raw model object rather than from a separate endpoint.

### Token Limits

The enricher should map Bifrost fields to OpenCode's `limit` object as follows:

- `limit.context` — prefer `max_input_tokens`; fall back to `context_length` when absent. This matches the convention in `litellm.ts`, which prefers `max_input_tokens` over the general context window size.
- `limit.input` — set from `max_input_tokens` when present.
- `limit.output` — set from `max_output_tokens` when present.

The `limit` object should only be set when at least one usable value is present. Zero and negative values should be ignored, consistent with other enrichers.

### Model Names

Bifrost includes both `name` and `normalized_name` fields. `normalized_name` is Bifrost's canonical human-readable label derived from its pricing catalog (e.g. `"Claude Sonnet 4.5"`). When `smartModelName` is enabled, the enricher should use `normalized_name` in preference to `name`, and fall back to the plugin's existing `formatModelName` behavior when neither is present.

Supporting `normalized_name` requires the `getModelName` hook to receive the raw model object alongside the model ID, so it can read fields beyond what is available from the ID alone. The existing `getModelName?(modelId: string)` signature would need to be extended to `getModelName?(modelId: string, rawModel?: Record<string, unknown>)`. This is a backwards-compatible change — existing enrichers that only use `modelId` can safely ignore the second argument.

### Pricing

Bifrost's `/v1/models` response includes `pricing.prompt` and `pricing.completion` as string-encoded per-token costs. These are not mapped in the initial implementation because OpenCode's model config schema does not currently expose a cost field that this plugin populates. This should be revisited if that changes.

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

## Open Questions

### 1. Does OpenCode support a cost field on model config?

Bifrost includes `pricing.prompt` and `pricing.completion` inline in the model list response. If OpenCode exposes a cost field in its model config schema, the `"bifrost"` enricher would be a natural place to populate it, since Bifrost is one of the few providers that makes pricing available at discovery time. This should be checked before finalising the enricher.

### 2. Is `context_length` semantically distinct from `max_input_tokens` in Bifrost?

Both fields are present in Bifrost's schema. The plan above treats `max_input_tokens` as the primary source for `limit.context`. If Bifrost defines `context_length` as the total window (input + output) and `max_input_tokens` as the usable input portion, using `max_input_tokens` for `limit.context` is correct. This assumption should be confirmed against the Bifrost schema before implementation.

### 3. Should `normalized_name` support be deferred?

Extending the `getModelName` signature is a minor interface change touching all enrichers. If the scope feels too broad for an initial PR, `normalized_name` support could be deferred and the enricher could rely solely on `name` — which `formatModelName` already extracts from the raw model object in certain cases.

---

## Acceptance Criteria

- `modelInfoFormat: "bifrost"` populates `limit.context`, `limit.input`, and `limit.output` from Bifrost's inline response fields.
- Absent or non-positive values are ignored and do not produce a `limit` object.
- When `smartModelName` is enabled, `normalized_name` is used as the display name where available.
- No secondary HTTP request is made when `modelInfoFormat: "bifrost"` is configured.
- Discovery continues normally when token limit fields are absent.
- All existing tests pass.
