---
layout: default
title: 索引名称语法
nav_order: 155
---

# 索引名称语法

许多 OpenSearch REST API 在请求路径中接受一个或多个索引名称。您可以在一个请求中定位多个索引，使用日期数学按日期选择索引，并防止请求在请求体中指定索引。

## 定位多个索引

大多数在路径中接受索引名称的 API 可以一次在多个索引上运行。通过以下方式之一指定目标索引：

- 逗号分隔的名称列表，例如 `app-logs-2026.10.12,app-logs-2026.10.13`。
- 通配符模式，例如 `app-logs-*` 或 `*-logs-*`。
- `_all` 或 `*` 以定位所有索引。
- 排除，从前面的模式中删除索引。在名称或模式前加上 `-`，例如 `app-logs-*,-app-logs-2026.10.11`。排除必须跟在至少一个包含的名称或模式之后。仅包含 `-app-logs-2026.10.11` 的路径被解释为字面索引名称 `-app-logs-2026.10.11`。

以下请求计算 2026 年创建的所有 `app-logs-` 索引中的文档，但 `app-logs-2026.10.11` 除外：

```json
GET /app-logs-2026*,-app-logs-2026.10.11/_count
```
{% include copy-curl.html %}

在单个文档或单个索引上操作的 API，例如[索引文档 API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/index-document/)，不接受多个索引。这些 API 路径中的逗号分隔列表被拒绝为无效的索引名称。

支持多个索引的 API 接受以下查询参数，这些参数控制 OpenSearch 如何解析目标索引。默认值取决于 API。

参数 | 数据类型 | 描述
:--- | :--- | :---
`ignore_unavailable` | Boolean | 如果为 `true`，OpenSearch 忽略按名称列出的缺失或关闭的索引。如果为 `false`，命名缺失或关闭索引的请求将失败。
`allow_no_indices` | Boolean | 如果为 `true`，当通配符模式、别名或 `_all` 不匹配任何索引时，请求成功。如果为 `false`，请求失败。例如，使用默认的 `true`，对 `nomatch-*` 的计数 API 请求返回计数 `0`。
`expand_wildcards` | String | 通配符模式可以匹配的索引类型。接受以下值的逗号分隔列表：<br> - `open`：打开的索引。<br> - `closed`：关闭的索引。<br> - `hidden`：隐藏的索引，它们启用了 [`index.hidden`]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/) 设置。必须与 `open`、`closed` 或两者结合使用。<br> - `all`：所有索引，包括隐藏索引。<br> - `none`：没有索引。通配符模式不会展开。<br><br>对于大多数 API，默认值为 `open`，因此通配符模式不匹配隐藏索引，例如名称以 `.` 开头的索引。指定 `expand_wildcards=open,hidden` 以包含它们。

## 索引名称中的日期数学

如果您为时间序列数据每天或每月创建一个索引，则可以在请求路径中使用日期数学按日期选择索引。例如，请求可以仅定位本月和上月的销售索引，而无需客户端计算它们的名称，OpenSearch 只读取这些索引。大多数在路径中接受索引名称的 API 都支持日期数学。例如，您可以使用日期数学来命名滚动创建的索引。有关更多信息，请参阅[在索引滚动中使用日期数学]({{site.url}}{{site.baseurl}}/api-reference/index-apis/rollover/#using-date-math-with-index-rollovers)。

日期数学索引名称具有以下格式：

```
<static_name{date_math_expression{date_format|time_zone}}>
```

下表描述了日期数学索引名称的组成部分。

组成部分 | 描述
:--- | :---
`static_name` | 名称的固定部分，例如 `app-logs-`。
`date_math_expression` | 相对于 `now` 计算日期的表达式，例如 `now/d`（今天向下舍入到一天的开始）或 `now/d-1d`（昨天）。有关表达式语法，请参阅[日期数学]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/date/#date-math)。
`date_format` | 可选。计算的日期写入索引名称的格式。默认为 `yyyy.MM.dd`。格式模式区分大小写：`MM` 是月份，`mm` 是分钟，而 `HH` 是 24 小时制的小时，`hh` 是 12 小时制的小时。有关更多信息，请参阅[自定义格式]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/date/#custom-formats)。
`time_zone` | 可选。用于计算日期的时区，作为偏移量，例如 `+12:00`，或 ID，例如 `America/Los_Angeles`。默认为 UTC。

整个表达式必须用尖括号括起来。要在名称的静态部分使用 `{` 或 `}`，请使用反斜杠（`\`）转义字符。

如果当前时间是 2026 年 10 月 13 日 UTC 时间 18:00，下表显示表达式如何解析。

表达式 | 解析为
:--- | :---
`<app-logs-{now/d}>` | `app-logs-2026.10.13`
`<app-logs-{now/d-1d}>` | `app-logs-2026.10.12`
`<app-logs-{now/w}>` | `app-logs-2026.10.12`（周从星期一开始）
`<app-logs-{now-1h/h{yyyy.MM.dd.HH}}>` | `app-logs-2026.10.13.17`
`<app-logs-{now/d{yyyy.MM.dd\|Asia/Tokyo}}>` | `app-logs-2026.10.14`
`<sales-{now/M{yyyy-MM}}>` | `sales-2026-10`
`<app\{prod\}-{now/M}>` | `app{prod}-2026.10.01`

OpenSearch 使用公历解析日期数学，不管语言环境如何。

在请求 URL 中，您必须对日期数学表达式中的特殊字符进行百分比编码。OpenSearch 拒绝包含这些字符而不编码的 URL。下表列出了每个字符的编码值。

字符 | 编码值
:--- | :---
`<` | `%3C`
`>` | `%3E`
`/` | `%2F`
`{` | `%7B`
`}` | `%7D`
`\|` | `%7C`
`+` | `%2B`
`:` | `%3A`
`,` | `%2C`

以下请求计算当前月和上个月的月度 `sales-` 索引中 `west` 地区的总销售额。在编码之前，路径的索引部分是 `<sales-{now/M-1M{yyyy-MM}}>,<sales-{now/M{yyyy-MM}}>`：

```json
GET /%3Csales-%7Bnow%2FM-1M%7Byyyy-MM%7D%7D%3E%2C%3Csales-%7Bnow%2FM%7Byyyy-MM%7D%7D%3E/_search
{
  "size": 0,
  "query": {
    "term": {
      "region": "west"
    }
  },
  "aggs": {
    "total_sales": {
      "sum": {
        "field": "amount"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 限制请求体中的索引

批量、多获取和多搜索 API 允许请求体中的每个项目指定自己的目标索引，覆盖请求路径中的索引。如果您根据请求 URL 控制对索引的访问，例如使用代理，则用户可以通过在请求体中命名不同的索引来绕过该控制。

为了防止这种情况，请在每个节点的 `opensearch.yml` 中将 `rest.action.multi.allow_explicit_index` 设置为 `false`。这是一个静态设置，因此您必须重新启动节点才能使其生效。默认为 `true`。当设置为 `false` 时，这些 API 拒绝任何其正文指定索引的请求，即使它与路径中的索引匹配。在请求路径中指定目标索引：

```json
POST /orders/_bulk
{ "index": {} }
{ "product": "Trail running shoes" }
```
{% include copy-curl.html %}

## 相关文档

- [常用 REST 参数]({{site.url}}{{site.baseurl}}/api-reference/common-parameters/)
- [支持的单位]({{site.url}}{{site.baseurl}}/api-reference/units/)
- [Cron 表达式]({{site.url}}{{site.baseurl}}/api-reference/cron-expressions/)
