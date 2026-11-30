---
layout: default
title: HTML 剥离
parent: 字符过滤器
nav_order: 100
---

# HTML 剥离字符过滤器

`html_strip` 字符过滤器从输入文本中删除 HTML 标签（例如 `<div>`、`<p>` 和 `<a>`）并呈现纯文本。可以配置该过滤器以保留某些标签或将特定 HTML 实体（例如 `&nbsp;`）解码为空格。

## 示例

以下请求将 `html_strip` 字符过滤器应用于提供的文本：

```json
GET /_analyze
{
  "tokenizer": "keyword",
  "char_filter": [
    "html_strip"
  ],
  "text": "<p>Commonly used calculus symbols include &alpha;, &beta; and &theta; </p>"
}
```
{% include copy-curl.html %}

响应包含 HTML 字符已转换为其解码值的词元：

```json
{
  "tokens": [
    {
      "token": """
Commonly used calculus symbols include α, β and θ 
""",
      "start_offset": 0,
      "end_offset": 74,
      "type": "word",
      "position": 0
    }
  ]
}
```

## 参数

`html_strip` 字符过滤器可以使用以下参数进行配置。

| 参数       | 是否必需 | 数据类型 | 描述    |
|:---|:---|:---|:---|
| `escaped_tags` | 可选 | 字符串数组 | HTML 元素名称数组，不包含尖括号（`< >`）。从文本中剥离 HTML 时，过滤器不会删除此列表中的元素。例如，将数组设置为 `["b", "i"]` 将防止剥离 `<b>` 和 `<i>` 元素。|

## 示例：带有小写过滤器的自定义分析器

以下示例请求创建一个自定义分析器，该分析器使用 `html_strip` 分析器和 `lowercase` 过滤器剥离 HTML 标签并将纯文本转换为小写：

```json
PUT /html_strip_and_lowercase_analyzer
{
  "settings": {
    "analysis": {
      "char_filter": {
        "html_filter": {
          "type": "html_strip"
        }
      },
      "analyzer": {
        "html_strip_analyzer": {
          "type": "custom",
          "char_filter": ["html_filter"],
          "tokenizer": "standard",
          "filter": ["lowercase"]
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

使用以下请求检查使用该分析器生成的词元：

```json
GET /html_strip_and_lowercase_analyzer/_analyze
{
  "analyzer": "html_strip_analyzer",
  "text": "<h1>Welcome to <strong>OpenSearch</strong>!</h1>"
}
```
{% include copy-curl.html %}

在响应中，HTML 标签已被删除，纯文本已转换为小写：

```json
{
  "tokens": [
    {
      "token": "welcome",
      "start_offset": 4,
      "end_offset": 11,
      "type": "<ALPHANUM>",
      "position": 0
    },
    {
      "token": "to",
      "start_offset": 12,
      "end_offset": 14,
      "type": "<ALPHANUM>",
      "position": 1
    },
    {
      "token": "opensearch",
      "start_offset": 23,
      "end_offset": 42,
      "type": "<ALPHANUM>",
      "position": 2
    }
  ]
}
```

## 示例：保留 HTML 标签的自定义分析器

以下示例请求创建一个保留 HTML 标签的自定义分析器：

```json
PUT /html_strip_preserve_analyzer
{
  "settings": {
    "analysis": {
      "char_filter": {
        "html_filter": {
          "type": "html_strip",
          "escaped_tags": ["b", "i"]
        }
      },
      "analyzer": {
        "html_strip_analyzer": {
          "type": "custom",
          "char_filter": ["html_filter"],
          "tokenizer": "keyword"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

使用以下请求检查使用该分析器生成的词元：

```json
GET /html_strip_preserve_analyzer/_analyze
{
  "analyzer": "html_strip_analyzer",
  "text": "<p>This is a <b>bold</b> and <i>italic</i> text.</p>"
}
```
{% include copy-curl.html %}

在响应中，`italic` 和 `bold` 标签已保留，如自定义分析器请求中所指定：

```json
{
  "tokens": [
    {
      "token": """
This is a <b>bold</b> and <i>italic</i> text.
""",
      "start_offset": 0,
      "end_offset": 52,
      "type": "word",
      "position": 0
    }
  ]
}
```
