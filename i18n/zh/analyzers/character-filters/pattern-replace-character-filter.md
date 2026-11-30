---
layout: default
title: 模式替换
parent: 字符过滤器
nav_order: 130
---

# 模式替换字符过滤器

`pattern_replace` 字符过滤器允许您使用正则表达式来定义匹配和替换输入文本中字符的模式。对于高级文本转换，特别是在处理复杂字符串模式时，它是一个灵活的工具。

此过滤器用指定的替换字符串替换模式的所有实例，从而允许轻松替换、删除或复杂修改输入文本。您可以使用它在分词之前规范化输入。

## 示例 

要标准化电话号码，您将使用正则表达式 `[\\s()-]+`：

- `[ ]`：定义**字符类**，这意味着它将匹配括号内的**任何一个**字符。
- `\\s`：匹配任何**空白**字符，例如空格、制表符或换行符。
- `()`：匹配文字**括号**（`(` 或 `)`）。
- `-`：匹配文字**连字符**（`-`）。
- `+`：指定模式应匹配前面字符的**一次或多次**出现。

模式 `[\\s()-]+` 将匹配一个或多个空白字符、括号或连字符的任何序列，并将其从输入文本中删除。这确保电话号码被规范化并且只包含数字。

以下请求通过删除空格、破折号和括号来标准化电话号码：

```json
GET /_analyze
{
  "tokenizer": "standard",
  "char_filter": [
    {
      "type": "pattern_replace",
      "pattern": "[\\s()-]+",
      "replacement": ""
    }
  ],
  "text": "(555) 123-4567"
}
```
{% include copy-curl.html %}

响应包含生成的词元：

```json
{
  "tokens": [
    {
      "token": "5551234567",
      "start_offset": 1,
      "end_offset": 14,
      "type": "<NUM>",
      "position": 0
    }
  ]
}
```
 
## 参数

`pattern_replace` 字符过滤器支持以下参数。

| 参数   | 是否必需 | 数据类型 | 描述    |
|:---|:---|:---|:---|
| `pattern`   | 必需 | 字符串 | 用于匹配输入文本部分的正则表达式。过滤器识别并匹配此模式以执行替换。 |
| `replacement` | 可选 | 字符串 | 替换模式匹配的字符串。使用空字符串（`""`）删除匹配的文本。替换可以将 `pattern` 中的捕获组引用为 `$1`、`$2` 等。有关示例，请参阅[使用捕获组](#using-capturing-groups)。默认值为空字符串（`""`）。   |
| `flags` | 可选 | 字符串 | 一个或多个修改 `pattern` 匹配方式的 [Java 正则表达式标志](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html#field.summary)，例如 `CASE_INSENSITIVE`。要指定多个标志，请用管道字符（`\|`）分隔它们，例如 `"CASE_INSENSITIVE\|COMMENTS"`。 |

编写不当的正则表达式可能会使分析非常慢，在极端情况下会导致 `StackOverflowError` 停止节点。避免可以以多种方式匹配相同文本的模式，例如嵌套量词如 `(a+)+`，并使用 [Analyze API]({{site.url}}{{site.baseurl}}/api-reference/analyze-apis/) 在代表性文本上测试新模式。
{: .warning}

如果替换更改了文本的长度，搜索结果不受影响，但[高亮显示]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/highlight/)可能不准确。OpenSearch 调整词元的字符偏移量以匹配原始文本，但对于替换旁边的词元，调整可能不精确。例如，如果过滤器从 `Call (555) 123-4567 today` 中删除括号和连字符，对 `555` 的搜索会高亮显示 `(<em>555)</em>`，包括右括号。如果您需要精确的高亮显示，请在您的数据上测试结果。
{: .note}

## 创建自定义分析器

以下请求创建一个带有配置了 `pattern_replace` 字符过滤器的自定义分析器的索引。该过滤器从数字中删除货币符号和千位分隔符（欧洲 `.` 和美国 `,`）：

```json
PUT /my_index
{
  "settings": {
    "analysis": {
      "analyzer": {
        "my_analyzer": {
          "tokenizer": "standard",
          "char_filter": [
            "pattern_char_filter"
          ]
        }
      },
      "char_filter": {
        "pattern_char_filter": {
          "type": "pattern_replace",
          "pattern": "[$€,.]",
          "replacement": ""
        }
      }
    }
  }
}
```

{% include copy-curl.html %}

使用以下请求检查使用该分析器生成的词元：

```json
POST /my_index/_analyze
{
  "analyzer": "my_analyzer",
  "text": "Total: $ 1,200.50 and € 1.100,75"
}
```
{% include copy-curl.html %}

响应包含生成的词元：

```json
{
  "tokens": [
    {
      "token": "Total",
      "start_offset": 0,
      "end_offset": 5,
      "type": "<ALPHANUM>",
      "position": 0
    },
    {
      "token": "120050",
      "start_offset": 9,
      "end_offset": 17,
      "type": "<NUM>",
      "position": 1
    },
    {
      "token": "and",
      "start_offset": 18,
      "end_offset": 21,
      "type": "<ALPHANUM>",
      "position": 2
    },
    {
      "token": "110075",
      "start_offset": 24,
      "end_offset": 32,
      "type": "<NUM>",
      "position": 3
    }
  ]
}
```

## 使用捕获组

您可以在 `replacement` 参数中使用捕获组。例如，以下请求创建一个自定义分析器，该分析器使用 `pattern_replace` 字符过滤器将电话号码中的连字符替换为点：

```json
PUT /my_index
{
  "settings": {
    "analysis": {
      "analyzer": {
        "my_analyzer": {
          "tokenizer": "standard",
          "char_filter": [
            "pattern_char_filter"
          ]
        }
      },
      "char_filter": {
        "pattern_char_filter": {
          "type": "pattern_replace",
          "pattern": "(\\d+)-(?=\\d)",
          "replacement": "$1."
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

使用以下请求检查使用该分析器生成的词元：

```json
POST /my_index/_analyze
{
  "analyzer": "my_analyzer",
  "text": "Call me at 555-123-4567 or 555-987-6543"
}
```
{% include copy-curl.html %}

响应包含生成的词元：

```json
{
  "tokens": [
    {
      "token": "Call",
      "start_offset": 0,
      "end_offset": 4,
      "type": "<ALPHANUM>",
      "position": 0
    },
    {
      "token": "me",
      "start_offset": 5,
      "end_offset": 7,
      "type": "<ALPHANUM>",
      "position": 1
    },
    {
      "token": "at",
      "start_offset": 8,
      "end_offset": 10,
      "type": "<ALPHANUM>",
      "position": 2
    },
    {
      "token": "555.123.4567",
      "start_offset": 11,
      "end_offset": 23,
      "type": "<NUM>",
      "position": 3
    },
    {
      "token": "or",
      "start_offset": 24,
      "end_offset": 26,
      "type": "<ALPHANUM>",
      "position": 4
    },
    {
      "token": "555.987.6543",
      "start_offset": 27,
      "end_offset": 39,
      "type": "<NUM>",
      "position": 5
    }
  ]
}
```
