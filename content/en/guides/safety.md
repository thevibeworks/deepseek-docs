---
title: "Model Content Safety"
description: "The API includes built-in content moderation for model input and output, and you can adjust the moderation level with safetycheck. safetycheck is an object, and the level is passed in its level field. Omitting safety_check is the same as low."
source: https://api-docs.deepseek.com/guides/safety/
fetched: 2027-01-02
---

# Model Content Safety

The API includes built-in content moderation for model input and output, and you can adjust the moderation level with `safety_check`. `safety_check` is an object, and the level is passed in its `level` field. Omitting `safety_check` is the same as `low`.

| Level | Moderation |
| --- | --- |
| `low` | The default content moderation of the API for input and output |
| `high` | Stricter content moderation for input and output, for scenarios where you offer a product or service to the public |

Example requests:

**[Messages]**

```bash
curl https://api.deepseek.com/anthropic/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${DEEPSEEK_API_KEY}" \
  -d '{
    "model": "deepseek-flash",
    "safety_check": {"level": "high"},
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

**[Responses]**

```bash
curl https://api.deepseek.com/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${DEEPSEEK_API_KEY}" \
  -d '{
    "model": "deepseek-flash",
    "safety_check": {"level": "high"},
    "input": "Hello"
  }'
```

**[Chat Completions]**

```bash
curl https://api.deepseek.com/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${DEEPSEEK_API_KEY}" \
  -d '{
    "model": "deepseek-flash",
    "safety_check": {"level": "high"},
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

---

## Handle Refusals

When a request does not pass the review, it may end in one of two ways:

### Request Blocked

The request is blocked and returns `400 Content Exists Risk`.

### Response Ends with a Refusal

The request returns normally, but after the model finishes generating, the DeepSeek service may still review the complete output; the connection stays open during the review, and if the output does not pass the review, the response ends with a refusal.

Thinking, text or tool calls that have already been streamed cannot be withdrawn, **so when a response ends with a refusal, remove the displayed answer and show your refusal message.**

A refused response ends differently in each protocol:

**[Messages]**

`stop_reason` is `refusal` and `stop_details.type` is `refusal`.

Streaming: these fields are in the `delta` of the `message_delta` event, which ends the response:

```json
{
  "type": "message_delta",
  "delta": {
    "stop_reason": "refusal",
    "stop_details": {"type": "refusal", "category": null, "explanation": null}
  }
}
```

Non-streaming: `content` contains only one empty `text` block. Response example:

```json
{
  "content": [{"type": "text", "text": ""}],
  "stop_reason": "refusal",
  "stop_details": {"type": "refusal", "category": null, "explanation": null}
}
```

**[Responses]**

`status` is `incomplete`, `incomplete_details.reason` is `content_filter`, and `output` is empty.

```json
{
  "status": "incomplete",
  "incomplete_details": {"reason": "content_filter"},
  "output": []
}
```

**[Chat Completions]**

`finish_reason` is `content_filter`, and `message.content` is an empty string.

```json
{
  "choices": [
    {
      "index": 0,
      "message": {"role": "assistant", "content": ""},
      "finish_reason": "content_filter"
    }
  ]
}
```

---

## Billing

- When model safety moderation is triggered, tokens produced by the safety review are billed as output tokens. They are included in the output tokens in `usage` and reported separately as `safety_tokens`:
  - Messages and Responses: `usage.output_tokens_details.safety_tokens`
  - Chat Completions: `usage.completion_tokens_details.safety_tokens`
- When a response ends with a refusal, tokens consumed before the refusal are billed as usual.

---

## Compliance Requirements

- The API includes built-in content moderation for model input and output, and you can adjust the moderation level with `safety_check`. The basic moderation we provide does not relieve you of your obligations as a service provider, including content safety review, large model registration and AI labeling.
- Please comply with our Open Platform Terms of Service: [DeepSeek Open Platform Terms of Service](https://cdn.deepseek.com/policies/en-US/deepseek-open-platform-terms-of-service.html).
