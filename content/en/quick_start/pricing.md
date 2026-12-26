---
title: "Models & Pricing"
description: "Model prices are listed per 1M tokens. A token, the smallest unit of text that the model recognizes, can be a word, a number, or even a punctuation mark. We bill model usage based on the total number of input and output tokens by the model."
source: https://api-docs.deepseek.com/quick_start/pricing/
fetched: 2026-12-25
---

# Models & Pricing

Model prices are listed per 1M tokens. A token, the smallest unit of text that the model recognizes, can be a word, a number, or even a punctuation mark. We bill model usage based on the total number of input and output tokens by the model.

---

## Model Details

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| MODEL | | | deepseek-flash(1) | deepseek-v4-pro |
| BASE URL (OpenAI Format) | | | <https://api.deepseek.com> | |
| BASE URL (Anthropic Format) | | | <https://api.deepseek.com/anthropic> | |
| MODEL VERSION | | | DeepSeek-V4.1-Flash-1214 | DeepSeek-V4-Pro-0813 |
| THINKING MODE | | | Supports both non-thinking and thinking (default) modes See [Thinking Mode](../guides/thinking_mode.md) for how to switch | |
| CONTEXT LENGTH | | | 1M | |
| MAX OUTPUT | | | MAXIMUM: 384K | |
| FEATURES | [Json Output](../guides/json_mode.md) | | ✓ | ✓ |
| [Tool Calls](../guides/tool_calls.md) | | ✓ | ✓ |
| [Responses API](../guides/responses_api.md) | | ✓ | ✓ |
| [Anthropic API](../guides/anthropic_api.md) | | ✓ | ✓ |
| [Chat Prefix Completion（Beta）](../guides/chat_prefix_completion.md) | | ✓ | ✓ |
| [FIM Completion（Beta）](../guides/fim_completion.md) | | Non-thinking mode only | Non-thinking mode only |
| [Vision](../guides/vision.md) | | ✓ | Not supported |
| PRICING(2) | 1M INPUT TOKENS (CACHE HIT) | OFF-PEAK | $0.003 | $0.022 |
| PEAK | $0.006 | $0.044 |
| 1M INPUT TOKENS (CACHE MISS) | OFF-PEAK | $0.15 | $0.66 |
| PEAK | $0.3 | $1.32 |
| 1M OUTPUT TOKENS | OFF-PEAK | $0.6 | $1.98 |
| PEAK | $1.2 | $3.96 |
| Concurrency Limit(3) | | | 2500 | 500 |

(1) Use `deepseek-flash` as the model name. It is now served by DeepSeek-V4.1-Flash-1214, and the calling method remains unchanged. The legacy names `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` are still accepted, but the corresponding models have been retired, their requests are served by the DeepSeek-V4.1-Flash-1214 model and billed at the Flash price.

(2) Off-peak rates are half of the peak rates. Peak hours are 01:00 - 04:00 and 06:00 - 10:00 UTC, Monday through Friday, excluding Chinese public holidays. All other hours are off-peak, including weekends and Chinese public holidays in full.

(3) For more details on concurrency limits, please refer to [Rate Limit & Isolation](rate_limit.md).

---

## Search & Fetch API Pricing

The [Search](../guides/search.md) and [Fetch](../guides/fetch.md) APIs are billed per use.

| Item | Unit | Price |
| --- | --- | --- |
| Search API (text and image search) | Per 1,000 successful requests | $0.75 |
| Fetch API | Per 1,000 successful requests | $0.75 |

For the billing rules, see [Web Search](../guides/search.md#billing) and [Web Fetch](../guides/fetch.md#billing).

Starting 12:00 on November 18, 2026 (Beijing Time, UTC+8), the server-side search and web fetch tool calls triggered when calling the model are no longer billed; the results they return are appended to the model context and billed as model token usage. Server-side search is triggered when you use the [web tools](../guides/web_tools.md), the [`web_search` tool in the Anthropic API](../guides/anthropic_api.md#server-tool-usage) or the [`web_search` tool in the Responses API](../guides/responses_api.md#tools).

---

## File Parsing & OCR Pricing

| Item | Unit | Price |
| --- | --- | --- |
| [File parsing](../guides/document_parsing.md), [OCR API](../guides/ocr.md) | Per 1,000 pages | $0.225 |

## Speech Pricing

| API | Unit | List price | Limited-time price (50% off) |
| --- | --- | --- | --- |
| [Text to Speech (TTS)](../guides/tts.md) | Per 10,000 characters | $0.45 | $0.225 |
| [Speech to Text (ASR)](../guides/asr.md) | Per hour of audio | $0.116 | $0.058 |

---

## Deduction Rules

For model usage, the expense = number of tokens × price. Search API and Fetch API calls are charged per use at the rates above.
The corresponding fees will be directly deducted from your topped-up balance or granted balance, with a preference for using the granted balance first when both balances are available.

Product prices may vary and DeepSeek reserves the right to adjust them. We recommend topping up based on your actual usage and regularly checking this page for the most recent pricing information.
