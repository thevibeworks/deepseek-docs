---
title: "网页搜索"
description: "搜索网页或图片，返回结构化的结果列表。支持文本搜索与图片搜索。请求字段、搜索语法、图片外链、错误处理和计费说明请参考[网页搜索指南](/zh-cn/guides/search)。"
source: https://api-docs.deepseek.com/zh-cn/api/search/
fetched: 2026-12-25
---

# 网页搜索

```
POST /v1/tools/search
```

搜索网页或图片，返回结构化的结果列表。支持文本搜索与图片搜索。请求字段、搜索语法、图片外链、错误处理和计费说明请参考[网页搜索指南](../guides/search.md)。

## Request

**[application/json]**

**Bodyrequired**

**type** string

**Possible values:** `text`, `text_to_image`, `image_to_image`

**Default value:** `text`

搜索类型：`text` 为文本搜索，`text_to_image` 为以文搜图，`image_to_image` 为以图搜图。默认为 `text`。

**query** string

**最少字符数：** `1`

**最多字符数：** `10000`

搜索词。`text` 与 `text_to_image` 必填，`image_to_image` 可选（作为辅助检索文本）。必须为 1～10000 个 Unicode 字符，且不能全为空白。`text` 支持 `site:`、`-site:`、引号等搜索语法。

**image**

object

`image_to_image` 的查询图片。`type` 为 `image_to_image` 时必填，其它类型不接受该字段。`url` 与 `base64` 必须且只能传一个。

**url** string

**最多字符数：** `8192`

查询图片地址。不超过 8192 个字符，必须为含 host 的 HTTP/HTTPS URL，且不能携带用户名或密码。

**base64** string

查询图片的纯 Base64（标准字母表），不接受 `data:` 前缀；解码后不超过 32 MiB。

**region**

object

查询图片中参与搜索的区域，使用相对坐标，取值 0～1。默认使用整张图片；设置后只使用裁剪出的区域。要求 `x_max > x_min`、`y_max > y_min`。

**x\_min** number

**Possible values:** `>= 0` and `<= 1`

**Default value:** `0`

区域左边界，默认为 0。

**y\_min** number

**Possible values:** `>= 0` and `<= 1`

**Default value:** `0`

区域上边界，默认为 0。

**x\_max** number

**Possible values:** `>= 0` and `<= 1`

**Default value:** `1`

区域右边界，默认为 1。

**y\_max** number

**Possible values:** `>= 0` and `<= 1`

**Default value:** `1`

区域下边界，默认为 1。

**count** integer

**Possible values:** `>= 1` and `<= 50`

**Default value:** `10`

返回条数，取值在 1 到 50 之间，默认为 10。

**ori\_question** stringnullable

**最少字符数：** `1`

**最多字符数：** `10000`

触发搜索的用户原始问题，1～10000 个字符。提供该字段有助于更好地理解搜索意图；传 `null` 视为未提供。

**localization** string

**Default value:** `""`

用于优先返回本地化搜索结果的 IP 地址，默认为空字符串。

**need\_content** boolean

**Default value:** `false`

是否在 `content` 中返回网页正文。默认为 `false`；为 `false` 时，文本搜索的 `content` 为空字符串，图片搜索的 `content` 为空数组。

## Responses

- 200

OK, 返回搜索结果。

**[application/json]**

- Schema
- Example

**[Schema]**

**Schema**

**type** stringrequired

**Possible values:** `text`, `text_to_image`, `image_to_image`

本次请求的搜索类型。

**results**

object[]

required

搜索结果；没有匹配结果时为空数组。

- Array [

**rerank\_score** floatrequired

**Possible values:** `>= 0` and `<= 3`

排序分数，0～3 分，综合考虑相关性、权威性、时效性等维度。大于等于 1.5 分为优质结果。

**title** stringrequired

搜索结果标题。

**url** stringrequired

搜索结果链接；图片搜索时为图片所在来源页的链接。

**snippet** stringrequired

短摘要，与 query 相关，通常为 100～200 字符，适用于前端展现。

**summary** stringrequired

长摘要，与 query 相关，通常为 600～800 字符，适用于给模型阅读。

**content** string | object[]

required

网页正文。文本搜索时为字符串，`need_content` 为 `false` 或正文缺失时为空字符串；图片搜索时为按原顺序排列的文字与图片分段数组，`need_content` 为 `false` 时为空数组。

oneOf

- MOD1
- MOD2

**[Example]**

string

**[MOD1]**

图片搜索响应中 `content` 的一个分段。`text` 分段包含 `text`；`image` 分段包含 `img_url` 与 `img_alt`。

- Array [

**type** stringrequired

**Possible values:** `text`, `image`

分段类型。

**text** string

`text` 分段的文字内容。

**img\_url** string

`image` 分段的图片地址。

**img\_alt** string

`image` 分段的图片替代文本。

- ]

**site\_name** stringnullablerequired

站点名称；缺失时为 `null`。

**site\_icon** stringnullablerequired

站点图标 URL；缺失时为 `null`。

**date** date-timenullablerequired

发布时间，统一为东八区的 RFC 3339 格式（`+08:00`）；未知时为 `null`。

**authority** integerrequired

**Possible values:** `>= -1` and `<= 4`

网页权威性，0～4（`-1` 表示未知）；大于等于 3 为极权威结果。

**image**

object

网页中最匹配的图片，仅在图片搜索时返回。

**originurl** string

网页中最匹配图片的原图地址。该字段可能不存在，也不保证能访问。

**image\_alt** stringrequired

网页中最匹配图片的替代文本（对应 `originurl` 的图片 `alt`）；缺失或未匹配时为空字符串。

**url** stringnullablerequired

原图的临时链接，不可用时为 `null`。见[网页搜索指南](../guides/search.md#image-links)中的「图片外链」一节。

**thumbnail\_url** stringnullablerequired

缩略图的临时链接，不可用时为 `null`。见[网页搜索指南](../guides/search.md#image-links)中的「图片外链」一节。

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
