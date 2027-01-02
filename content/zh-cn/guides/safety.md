---
title: "模型内容安全"
description: "API 自带对模型输入与输出的内容审核，并可通过 safetycheck 调整审核级别。safetycheck 是一个对象，级别通过其中的 level 字段传入。不传 safety_check 等同于 low。"
source: https://api-docs.deepseek.com/zh-cn/guides/safety/
fetched: 2027-01-02
---

# 模型内容安全

API 自带对模型输入与输出的内容审核，并可通过 `safety_check` 调整审核级别。`safety_check` 是一个对象，级别通过其中的 `level` 字段传入。不传 `safety_check` 等同于 `low`。

| 级别 | 审核 |
| --- | --- |
| `low` | API 默认的输入与输出内容审核 |
| `high` | 更严格的输入与输出内容审核，适用于对外提供产品或服务的场景 |

请求示例：

**[Messages]**

```bash
curl https://api.deepseek.com/anthropic/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${DEEPSEEK_API_KEY}" \
  -d '{
    "model": "deepseek-flash",
    "safety_check": {"level": "high"},
    "messages": [{"role": "user", "content": "你好"}]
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
    "input": "你好"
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
    "messages": [{"role": "user", "content": "你好"}]
  }'
```

---

## 处理拒答

请求未通过审核时，可能有两种结果：

### 请求被拦截

直接返回 `400 Content Exists Risk`。

### 响应以拒答结束

请求正常返回，但模型输出结束后，DeepSeek 服务端可能还会对完整输出进行审核，审核期间连接保持打开，如果未通过审核，响应会以拒答结束。

已经流式下发的思考、文本或工具调用无法撤回，**因此响应以拒答结束时，请删除已展示的回答，改为展示你的拒答文案。**

被拒答的响应在各协议中的结束方式不同：

**[Messages]**

`stop_reason` 为 `refusal`，`stop_details.type` 为 `refusal`。

流式：这两个字段位于 `message_delta` 事件的 `delta` 中，响应以该事件结束：

```json
{
  "type": "message_delta",
  "delta": {
    "stop_reason": "refusal",
    "stop_details": {"type": "refusal", "category": null, "explanation": null}
  }
}
```

非流式：`content` 中只有一个空的 `text` 块。响应示例：

```json
{
  "content": [{"type": "text", "text": ""}],
  "stop_reason": "refusal",
  "stop_details": {"type": "refusal", "category": null, "explanation": null}
}
```

**[Responses]**

`status` 为 `incomplete`，`incomplete_details.reason` 为 `content_filter`，`output` 为空。

```json
{
  "status": "incomplete",
  "incomplete_details": {"reason": "content_filter"},
  "output": []
}
```

**[Chat Completions]**

`finish_reason` 为 `content_filter`，`message.content` 为空字符串。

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

## 计费

- 当触发模型安全审核时，安全审核产生的 Token 按输出 Token 计费。它们会包含在 `usage` 的输出 Token 中，并单独列在 `safety_tokens` 里：
  - Messages 与 Responses：`usage.output_tokens_details.safety_tokens`
  - Chat Completions：`usage.completion_tokens_details.safety_tokens`
- 响应以拒答结束时，拒答前已消耗的 Token 照常计费。

---

## 合规要求

- API 自带对模型输入与输出的内容审核，并可通过 `safety_check` 调整审核级别。我们提供的基础审核能力并不免除你作为服务提供者应承担的内容安全审核、大模型登记、AI 标识等义务。
- 请遵守我们的开放平台服务协议：[DeepSeek 开放平台服务协议](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-terms-of-service.html)。
