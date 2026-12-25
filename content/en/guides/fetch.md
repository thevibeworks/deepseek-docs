---
title: "Web Fetch"
description: "The Fetch API retrieves a single web page and returns its title and content as Markdown."
source: https://api-docs.deepseek.com/guides/fetch/
fetched: 2026-12-25
---

# Web Fetch

The Fetch API retrieves a single web page and returns its title and content as Markdown.

The Fetch API is a raw JSON API and uses the same bearer authentication as the DeepSeek API.

`POST https://api.deepseek.com/v1/tools/fetch`

See the [Fetch API Reference](../api/fetch.md) for the complete request and response schemas.

---

## Authentication

Send your API key and the JSON content type in the request headers:

| Header | Required | Value |
| --- | --- | --- |
| `Authorization` | Yes | `Bearer <DeepSeek API Key>` |
| `Content-Type` | Yes | `application/json` |

---

## Request

Request fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | Yes | The page URL to fetch, which must be at most 8192 characters, an HTTP or HTTPS URL with a host, and must not contain a username or password. |

**[curl]**

```bash
curl https://api.deepseek.com/v1/tools/fetch \
  -H "Authorization: Bearer <DeepSeek API Key>" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/"
  }'
```

**[python]**

```python
import requests

response = requests.post(
    "https://api.deepseek.com/v1/tools/fetch",
    headers={
        "Authorization": "Bearer <DeepSeek API Key>",
    },
    json={"url": "https://example.com/"},
)
response.raise_for_status()

page = response.json()
print(page["title"])
print(page["content"])
```

---

## Response

| Field | Type | Description |
| --- | --- | --- |
| `title` | string | The title of the page, empty when the title is unavailable. |
| `content` | string | The fetched page content as Markdown text. |

```json
{
  "title": "Example article",
  "content": "# Example article\n\nArticle content."
}
```

Fetching is subject to the target site's availability and access policies.

---

## Errors

Errors follow the OpenAI-compatible error format. The `param` field is always `null`.

```json
{
  "error": {
    "message": "failed to fetch URL",
    "type": "not_found_error",
    "param": null,
    "code": "not_found_error"
  }
}
```

| HTTP Status | Description |
| --- | --- |
| 400 | The request headers or body are invalid, including malformed JSON or an invalid field value. |
| 401 | The API key is missing or invalid. |
| 402 | The account has insufficient balance. |
| 403 | The Fetch request was rejected by the security policy. |
| 404 | Fetch could not retrieve usable page content, for example due to an unavailable URL, a URL blocked by site policy, an error from the target site, an unsupported content type, or a page with no extractable Markdown content. |
| 408 | Reading the request body timed out. |
| 413 | The request body is too large. |
| 429 | The Fetch QPS limit was exceeded. |
| 500 | An internal server error occurred. |
| 504 | A downstream request timed out. |

The Fetch API is read-only. For HTTP 408, 429, or 5xx errors, wait and retry. For HTTP 402, top up your account before retrying. Do not retry other 4xx errors without changing the request.

---

## Billing

The Fetch API is billed per successful request, not by tokens or by page size:

| API | Unit | Price |
| --- | --- | --- |
| Fetch API | Per 1,000 successful requests | $0.75 |

A request is billable only when it returns HTTP 200 and page content. Failed requests and timeouts are not billed. For billing of searches and server-side tool calls, see [Web Search](search.md#billing).

---

## Rate Limits

For each account, the Fetch QPS limit is:

| API | QPS Limit |
| --- | --- |
| Fetch | 25 |

The QPS (requests per second) limit is calculated at the account level, regardless of which API key is used, and is separate from the model concurrency limits. Requests above the account-level QPS limit receive HTTP 429. In addition to the account-level limit, Fetch is also subject to a per-domain QPS limit, and requests above that limit also receive HTTP 429.
