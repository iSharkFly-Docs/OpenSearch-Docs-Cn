---
layout: default
title: Snowball
parent: 词元过滤器
nav_order: 380
---

# Snowball token filter

The `snowball` token filter is a stemming filter based on the [Snowball](https://snowballstem.org/) algorithm. It supports many languages and is more efficient and accurate than the Porter stemming algorithm.

## 参数

The `snowball` token filter can be configured with a `language` parameter that accepts the following values:

- `Arabic`
- `Armenian`
- `Basque`
- `Catalan`
- `Danish`
- `Dutch`
- `English` (default)
- `Estonian`
- `Finnish`
- `French`
- `German`
- `German2` 
- `Hungarian`
- `Italian`
- `Irish`
- `Kp`
- `Lithuanian`
- `Lovins`
- `Norwegian`
- `Porter`
- `Portuguese`
- `Romanian`
- `Russian`
- `Spanish`
- `Swedish`
- `Turkish`

## 示例

The following example request creates a new index named `my-snowball-index` and configures an analyzer with a `snowball` filter:

```json
PUT /my-snowball-index
{
  "settings": {
    "analysis": {
      "filter": {
        "my_snowball_filter": {
          "type": "snowball",
          "language": "English"
        }
      },
      "analyzer": {
        "my_snowball_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": [
            "lowercase",
            "my_snowball_filter"
          ]
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

## 生成的词元

使用以下请求检查使用该分析器生成的词元：

```json
GET /my-snowball-index/_analyze
{
  "analyzer": "my_snowball_analyzer",
  "text": "running runners"
}
```
{% include copy-curl.html %}

响应包含 the generated tokens:

```json
{
  "tokens": [
    {
      "token": "run",
      "start_offset": 0,
      "end_offset": 7,
      "type": "<ALPHANUM>",
      "position": 0
    },
    {
      "token": "runner",
      "start_offset": 8,
      "end_offset": 15,
      "type": "<ALPHANUM>",
      "position": 1
    }
  ]
}
```