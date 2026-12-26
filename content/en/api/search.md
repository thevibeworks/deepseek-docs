---
title: "Web Search"
description: "Search the web or images and return a ranked list of structured results. Supports text search and image search. See the [Web Search guide](/guides/search) for request fields, query operators, image links, error handling, and billing."
source: https://api-docs.deepseek.com/api/search/
fetched: 2026-12-25
---

# Web Search

```
POST /v1/tools/search
```

Search the web or images and return a ranked list of structured results. Supports text search and image search. See the [Web Search guide](../guides/search.md) for request fields, query operators, image links, error handling, and billing.

## Request

**[application/json]**

**Bodyrequired**

**type** string

**Possible values:** `text`, `text_to_image`, `image_to_image`

**Default value:** `text`

The search type: `text` for text search, `text_to_image` for text-to-image search, or `image_to_image` for image-to-image search. Defaults to `text`.

**query** string

**Minimum characters:** `1`

**Maximum characters:** `10000`

The search query. Required for `text` and `text_to_image`, optional for `image_to_image` (an auxiliary text query). Must contain 1 to 10000 Unicode characters and cannot be all whitespace. For `text` search, supports operators such as `site:`, `-site:`, and quoted phrases.

**image**

object

The query image for `image_to_image`. Required when `type` is `image_to_image` and not accepted for other types. Exactly one of `url` and `base64` must be provided.

**url** string

**Maximum characters:** `8192`

The URL of the query image. Must be at most 8192 characters, an HTTP or HTTPS URL with a host, and must not contain a username or password.

**base64** string

The query image in standard base64, without a `data:` prefix. The decoded image must be at most 32 MiB.

**region**

object

The region of the query image to search, in relative coordinates from 0 to 1. By default the whole image is used. When set, only the cropped region is used for the search. Requires `x_max > x_min` and `y_max > y_min`.

**x\_min** number

**Possible values:** `>= 0` and `<= 1`

**Default value:** `0`

The left edge of the region. Defaults to 0.

**y\_min** number

**Possible values:** `>= 0` and `<= 1`

**Default value:** `0`

The top edge of the region. Defaults to 0.

**x\_max** number

**Possible values:** `>= 0` and `<= 1`

**Default value:** `1`

The right edge of the region. Defaults to 1.

**y\_max** number

**Possible values:** `>= 0` and `<= 1`

**Default value:** `1`

The bottom edge of the region. Defaults to 1.

**count** integer

**Possible values:** `>= 1` and `<= 50`

**Default value:** `10`

The number of results to return, between 1 and 50. Defaults to 10.

**ori\_question** stringnullable

**Minimum characters:** `1`

**Maximum characters:** `10000`

The user's original question that triggered the search, between 1 and 10000 characters. Providing it can improve query understanding. `null` is treated as not provided.

**localization** string

**Default value:** `""`

An optional IP address used to localize search results. Defaults to an empty string.

**need\_content** boolean

**Default value:** `false`

Whether to return page content in `content`. Defaults to `false`; when `false`, `content` is an empty string for text search and an empty array for image search.

## Responses

- 200

OK, returns the search results.

**[application/json]**

- Schema
- Example

**[Schema]**

**Schema**

**type** stringrequired

**Possible values:** `text`, `text_to_image`, `image_to_image`

The search type of the request.

**results**

object[]

required

The search results. Empty when the query matches no results.

- Array [

**rerank\_score** floatrequired

**Possible values:** `>= 0` and `<= 3`

A relevance score from 0 to 3 that combines signals such as relevance, authority, and freshness. Scores of 1.5 or above are considered high-quality results.

**title** stringrequired

The title of the search result.

**url** stringrequired

The URL of the search result. For image search, the URL of the page where the image appears.

**snippet** stringrequired

A short summary related to the query, typically 100 to 200 characters, intended for display in a UI.

**summary** stringrequired

A long summary related to the query, typically 600 to 800 characters, intended to be read by a model.

**content** string | object[]

required

The page content. For text search, a string, empty when `need_content` is `false` or when the content is unavailable. For image search, an array of text and image segments in order, empty when `need_content` is `false`.

oneOf

- MOD1
- MOD2

**[Example]**

string

**[MOD1]**

A segment of the page content returned in `content` for image search. A `text` segment has `text`; an `image` segment has `img_url` and `img_alt`.

- Array [

**type** stringrequired

**Possible values:** `text`, `image`

The segment type.

**text** string

The text of a `text` segment.

**img\_url** string

The image URL of an `image` segment.

**img\_alt** string

The image alt text of an `image` segment.

- ]

**site\_name** stringnullablerequired

The name of the site, or `null` when unavailable.

**site\_icon** stringnullablerequired

The URL of the site icon, or `null` when unavailable.

**date** date-timenullablerequired

The publication time in UTC+8, formatted as RFC 3339 (`+08:00`), or `null` when unknown.

**authority** integerrequired

**Possible values:** `>= -1` and `<= 4`

The authority tier of the page, 0 to 4 (`-1` means unknown). Values of 3 or above indicate highly authoritative sources.

**image**

object

The best matching image on the page. Returned only for image search.

**originurl** string

The URL of the original image on the source page. May be omitted and is not guaranteed to be reachable.

**image\_alt** stringrequired

Alternative text of the best matching image (the `alt` of the image at `originurl`). Empty string when missing or unmatched.

**url** stringnullablerequired

A temporary link to the original image, or `null` when unavailable. See the [Image Links](../guides/search.md#image-links) section in the Web Search guide.

**thumbnail\_url** stringnullablerequired

A temporary link to the thumbnail, or `null` when unavailable. See the [Image Links](../guides/search.md#image-links) section in the Web Search guide.

- ]

**[MOD2]**

```json
{
  "type": "text",
  "results": [
    {
      "rerank_score": 2.4,
      "title": "DeepSeek V4 model released",
      "url": "https://example.com/deepseek-v4",
      "snippet": "DeepSeek V4 is now available, with tool calling and long-context support.",
      "summary": "DeepSeek has released the V4 model. The release adds improved tool calling and long-context support for agent workflows.",
      "content": "",
      "site_name": "Example News",
      "site_icon": "https://example.com/favicon.ico",
      "date": "2026-06-01T08:00:00+08:00",
      "authority": 3
    }
  ]
}
```

Loading...
