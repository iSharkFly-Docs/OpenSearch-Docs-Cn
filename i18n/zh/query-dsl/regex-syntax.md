---
layout: default
title: 正则表达式语法
nav_order: 95
---

# 正则表达式语法

[正则表达式](https://en.wikipedia.org/wiki/Regular_expression)（regex）是一种使用特殊符号和运算符定义搜索模式的方法。这些模式允许您匹配字符串中的字符序列。

在 OpenSearch 中，您可以在以下查询类型中使用正则表达式：

* [`regexp`]({{site.url}}{{site.baseurl}}/query-dsl/term/regexp/)
* [`query_string`]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/)

OpenSearch 使用 [Apache Lucene](https://lucene.apache.org/core/) 正则表达式引擎，它有自己的语法和限制。它**不**使用 [Perl 兼容正则表达式 (PCRE)](https://en.wikipedia.org/wiki/Perl_Compatible_Regular_Expressions)，因此一些熟悉的正则表达式功能可能行为不同或不受支持。
{: .note}

## 在 regexp 和 query_string 查询之间选择

`regexp` 和 `query_string` 查询都支持正则表达式，但它们的行为不同，适用于不同的用例。

| 特性                   | `regexp` 查询                                     | `query_string` 查询                                |
| ------------------------- | -------------------------------------------------- | --------------------------------------------------- |
| 模式匹配   | 正则表达式模式必须匹配整个字段值            | 正则表达式模式可以匹配字段的任何部分                  |
| `flags` 支持           | `flags` 启用可选的正则表达式运算符                 | 不支持 `flags`                        |
| 查询类型                   | 词项级查询（不评分）       | 全文查询（评分和解析）           |
| 最佳用例             | 对关键字或精确字段进行严格模式匹配 | 使用支持正则表达式模式的灵活查询字符串在分析字段中搜索       |
| 复杂查询组合 | 仅限于正则表达式模式                         | 支持 `AND`、`OR`、通配符、字段、提升和其他功能。请参阅 [Query string query]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/)。 |


## 保留字符

Lucene 的正则表达式引擎支持所有 Unicode 字符。但是，以下字符被视为特殊运算符：

```
. ? + * | { } [ ] ( ) " \
```

根据启用的指定[可选运算符](#可选运算符)的 `flags`，以下字符也可能被保留：

```
@ & ~ < >
```

要字面匹配这些字符，请使用反斜杠（`\`）转义它们或将整个字符串用双引号括起来：

- `\&`：匹配字面 `&`
- `\\`：匹配字面反斜杠（`\`）
- `"hello@world"`：匹配完整字符串 `hello@world`


## 标准正则表达式运算符

Lucene 支持一组核心正则表达式运算符：

- `.` – 匹配任何单个字符。**示例**：`f.n` 匹配 `f` 后跟任何字符然后是 `n`（例如，`fan` 或 `fin`）。

- `?` – 匹配零个或一个前面的字符。**示例**：`colou?r` 匹配 `color` 和 `colour`。

- `+` – 匹配一个或多个前面的字符。**示例**：`go+` 匹配 `g` 后跟一个或多个 `o`（`go`、`goo`、`gooo` 等）。

- `*` – 匹配零个或多个前面的字符。**示例**：`lo*se` 匹配 `l` 后跟零个或多个 `o` 然后是 `se`（`lse`、`lose`、`loose`、`loooose` 等）。

- `{min,max}` – 匹配特定范围的重复次数。如果省略 `max`，则匹配的字符数没有上限。**示例**：`x{3}` 精确匹配 3 个 `x`（`xxx`）；`x{2,4}` 匹配 2 到 4 个 `x`（`xx`、`xxx` 或 `xxxx`）；`x{3,}` 匹配 3 个或更多 `x`（`xxx`、`xxxx`、`xxxxx` 等）。

- `|` – 作为逻辑 `OR`。**示例**：`apple|orange` 匹配 `apple` 或 `orange`。

- `( )` – 将字符分组为子模式。**示例**：`ab(cd)?` 匹配 `ab` 和 `abcd`。

- `[ ]` – 匹配集合或范围中的一个字符。**示例**：`[aeiou]` 匹配任何元音字母。
    - `-` – 在括号内提供时，表示范围，除非被转义或是括号内的第一个字符。**示例**：`[a-z]` 匹配任何小写字母；`[-az]` 匹配 `-`、`a` 或 `z`；`[a\\-z]` 匹配 `a`、`-` 或 `z`。
    - `^` – 在括号内提供时，作为逻辑 `NOT`，否定字符范围或集合中的任何字符。**示例**：`[^az]` 匹配除 `a` 或 `z` 之外的任何字符；`[^a-z]` 匹配除小写字母之外的任何字符；`[^-az]` 匹配除 `-`、`a` 和 `z` 之外的任何字符；`[^a\\-z]` 匹配除 `a`、`-` 和 `z` 之外的任何字符。


## 可选运算符

您可以使用 `flags` 参数启用其他正则表达式运算符。使用 `|` 分隔多个标志。

以下是可用的标志：

- `ALL`（默认）– 启用所有可选运算符。

{% comment %}
<!-- COMPLEMENT is deprecated and doesn't work. Leaving it here until https://github.com/opensearch-project/OpenSearch/issues/18397 is resolved. -->
{% endcomment %}

- `COMPLEMENT` – 启用 `~`，它否定最短的后续表达式。**示例**：`d~ef` 匹配 `dgf`、`dxf`，但不匹配 `def`。

- `INTERSECTION` – 启用 `&` 作为 `AND` 逻辑运算符。**示例**：`ab.+&.+cd` 匹配开头包含 `ab` 结尾包含 `cd` 的字符串。

- `INTERVAL` – 启用 `<min-max>` 语法来匹配数字范围。**示例**：`id<10-12>` 匹配 `id10`、`id11` 和 `id12`。

- `ANYSTRING` – 启用 `@` 来匹配任何字符串。您可以将此与 `~` 和 `&` 结合使用进行排除。**示例**：`@&.*error.*&.*[0-9]{3}.*` 匹配同时包含单词"error"和三位数字序列的字符串。

## 不支持的功能

Lucene 的引擎不支持以下常用的正则表达式锚点：

- `^` – 行首
- `$` – 行尾

相反，您的模式必须匹配整个字符串才能产生匹配。

## 示例

要尝试正则表达式，请将以下文档索引到 `logs` 索引中：

```json
PUT /logs/_doc/1
{
  "message": "error404"
}
```
{% include copy-curl.html %}

```json
PUT /logs/_doc/2
{
  "message": "error500"
}
```
{% include copy-curl.html %}

```json
PUT /logs/_doc/3
{
  "message": "error1a"
}
```
{% include copy-curl.html %}

### 示例：包含正则表达式的基本查询

以下 `regexp` 查询返回 `message` 字段的整个值匹配模式"error"后跟一个或多个数字的文档。如果值仅包含该模式作为子字符串，则不匹配：

```json
GET /logs/_search
{
  "query": {
    "regexp": {
      "message": {
        "value": "error[0-9]+"
      }
    }
  }
}
```
{% include copy-curl.html %}

此查询匹配 `error404` 和 `error500`：


```json
{
  "took": 28,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "logs",
        "_id": "1",
        "_score": 1,
        "_source": {
          "message": "error404"
        }
      },
      {
        "_index": "logs",
        "_id": "2",
        "_score": 1,
        "_source": {
          "message": "error500"
        }
      }
    ]
  }
}
```

### 示例：使用可选运算符

以下查询匹配 `message` 字段精确匹配以"error"开头后跟 400 到 500（包括）之间数字的字符串的文档。`INTERVAL` 标志启用 `<min-max>` 语法用于数字范围：

```json
GET /logs/_search
{
  "query": {
    "regexp": {
      "message": {
        "value": "error<400-500>",
        "flags": "INTERVAL"
      }
    }
  }
}
```
{% include copy-curl.html %}

此查询匹配 `error404` 和 `error500`：

```json
{
  "took": 22,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "logs",
        "_id": "1",
        "_score": 1,
        "_source": {
          "message": "error404"
        }
      },
      {
        "_index": "logs",
        "_id": "2",
        "_score": 1,
        "_source": {
          "message": "error500"
        }
      }
    ]
  }
}
```

### 示例：使用 ANYSTRING

当启用 `ANYSTRING` 标志时，`@` 运算符匹配整个字符串。当与交集（`&`）结合使用时，这很有用，因为它允许您构建在特定条件下匹配完整字符串的查询。

以下查询匹配同时包含单词"error"和三位数字序列的消息。使用 `ANYSTRING` 来断言整个字段必须匹配两个模式的交集：

```json
GET /logs/_search
{
  "query": {
    "regexp": {
      "message.keyword": {
        "value": "@&.*error.*&.*[0-9]{3}.*",
        "flags": "ANYSTRING|INTERSECTION"
      }
    }
  }
}
```
{% include copy-curl.html %}

此查询匹配 `error404` 和 `error500`：

```json
{
  "took": 20,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "logs",
        "_id": "1",
        "_score": 1,
        "_source": {
          "message": "error404"
        }
      },
      {
        "_index": "logs",
        "_id": "2",
        "_score": 1,
        "_source": {
          "message": "error500"
        }
      }
    ]
  }
}
```

请注意，此查询还将匹配 `xerror500`、`error500x` 和 `errorxx500`。
