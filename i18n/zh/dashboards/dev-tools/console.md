---
layout: default
title: 控制台
parent: 使用开发工具
grand_parent: 探索数据
nav_order: 10
---

# 开发工具控制台

使用**开发工具**中的**控制台**选项卡向 OpenSearch 发送 REST API 请求，包括 [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/) 搜索查询、索引管理操作和集群管理命令。

控制台支持所有 OpenSearch REST API。例如，您可以使用控制台执行以下常见操作:

- 使用 [`match`]({{site.url}}{{site.baseurl}}/query-dsl/full-text/match/)、[`term`]({{site.url}}{{site.baseurl}}/query-dsl/term/term/)、[`range`]({{site.url}}{{site.baseurl}}/query-dsl/term/range/) 和其他查询类型搜索文档。
- 使用 [`match_all`]({{site.url}}{{site.baseurl}}/query-dsl/match-all/) 查询从索引中检索所有文档。
- 使用 [`_count`]({{site.url}}{{site.baseurl}}/api-reference/search-apis/count/) 端点计算匹配文档的数量而不检索它们。
- 使用[聚合]({{site.url}}{{site.baseurl}}/aggregations/)计算数据的指标、统计数据和摘要。
- 通过[将查询与过滤器组合]({{site.url}}{{site.baseurl}}/query-dsl/query-filter-context/)来缩小搜索结果范围。

## 编写和发送请求

在控制台左侧的编辑器窗格中编写查询。例如，输入以下请求，将一个文档索引到 `students` 索引中:

```json
PUT students/_doc/1
{
  "name": "John Doe",
  "gpa": 3.89,
  "grad_year": 2022
}
```
{% include copy-curl.html %}

对于长查询，您可以通过选择行号旁边的小三角形来折叠和展开查询的部分。
{: .tip}

要向 OpenSearch 发送查询，请通过将光标放在查询文本中的任意位置来选择查询。然后选择请求右上角的播放图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dev-tools/play-icon.png" class="inline-icon" alt="播放图标"/>{:/}) 或按 `Ctrl/Cmd+Enter`，如下图所示。

![发送请求]({{site.url}}{{site.baseurl}}/images/dev-tools/dev-tools-send.png)

OpenSearch 在控制台右侧的响应窗格中显示响应。对于索引请求，响应确认文档已创建，如下图所示。

![响应窗格]({{site.url}}{{site.baseurl}}/images/dev-tools/dev-tools-response.png)

要搜索您索引的文档，请输入以下请求:

```json
GET students/_search
{
  "query": {
    "match": {
      "name": "John Doe"
    }
  }
}
```
{% include copy-curl.html %}

响应在 `hits` 数组中包含匹配的文档，如下图所示。

![搜索响应]({{site.url}}{{site.baseurl}}/images/dev-tools/dev-tools-search-response.png)

### 使用 cURL 和控制台格式

控制台使用比 `curl` 命令更简单的语法来格式化 REST 请求。

例如，以下 `curl` 命令运行搜索查询:

```bash
curl -XGET http://localhost:9200/students/_search?pretty -H 'Content-Type: application/json' -d'
{
  "query": {
    "match": {
      "name": "John Doe"
    }
  }
}'
```
{% include copy.html %}

相同的查询在控制台格式中有更简单的语法:

```json
GET students/_search
{
  "query": {
    "match": {
      "name": "John Doe"
    }
  }
}
```
{% include copy-curl.html %}

如果您直接将 `curl` 命令粘贴到控制台中，该命令会自动转换为控制台使用的格式。要将控制台中的查询转换为 cURL 格式，请参阅[将查询复制为 cURL](#copying-a-query-as-curl)。

### 在查询中使用三引号

在编写包含引号 (`"`) 和反斜杠 (`\`) 字符的查询时，您可以使用三引号 (`"""`) 来避免转义字符。这种格式提高了可读性，并有助于在编写大型或复杂字符串时避免转义字符，尤其是在处理深度嵌套的 JSON 字符串时。

您可以通过用反斜杠转义每个特殊字符来索引包含特殊字符的文档:

```json
PUT /testindex/_doc/1
{
  "test_query": "{ \"query\": { \"query_string\": { \"query\": \"host:\\\"127.0.0.1\\\"\" } } }"
}
```
{% include copy-curl.html %}

或者，您可以使用三引号获得更简单的格式:

```json
PUT /testindex/_doc/1
{
  "test_query": """{ "query": { "query_string": { "query": "host:\"127.0.0.1\"" } } }"""
}
```
{% include copy-curl.html %}

三引号仅在控制台中支持---在 `curl` 或其他 HTTP 客户端中不支持。要将包含三引号的查询转换为其他客户端接受的格式，请使用**复制为 cURL**。
{: .tip}

如果响应包含 `\n`、`\t`、`\` 或 `"` 特殊字符，控制台会使用三引号格式化响应。要关闭此行为，请从顶部菜单中选择**设置**并切换 **JSON 语法**。
{: .tip}

### 提交长时间运行的操作

在向 OpenSearch 提交长时间运行的操作(如重新索引或快照创建)时，您可以通过提供 `wait_for_completion=false` 查询参数使请求异步。如果未指定此参数，请求将同步运行。在这种情况下，如果操作超过 OpenSearch 请求超时值，客户端可能会发送新请求，这可能导致意外行为。如果 API 不支持通过查询参数进行异步执行，请考虑使用 cURL 直接运行请求。

## 使用请求选项菜单

要打开请求选项菜单，请选择请求右上角的扳手图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dev-tools/wrench-icon.png" class="inline-icon" alt="扳手图标"/>{:/})，如下图所示。

![控制台工具]({{site.url}}{{site.baseurl}}/images/dev-tools/dev-tools-tools.png){: width="640" }

### 将查询复制为 cURL

要以 cURL 格式复制查询，请选择查询并从请求选项菜单中选择**复制为 cURL**。然后，您可以在终端中运行复制的命令或将其粘贴到另一个 HTTP 客户端中。

### 查看文档

要查看所选请求的 OpenSearch 文档，请从请求选项菜单中选择**打开文档**。

### 自动缩进

要使用自动缩进，请选择要格式化的查询并从请求选项菜单中选择**自动缩进**。

自动缩进折叠的查询会将其展开。

自动缩进格式良好的查询会将请求正文放在一行上。这对于使用[批量 API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/) 很有用。
{: .tip}

## 使用顶部菜单

顶部菜单提供了重用查询、配置编辑器和查看键盘快捷键的选项。

### 查看请求历史记录

您可以查看 OpenSearch 成功运行的最多 500 个最近的请求。要查看请求历史记录，请从顶部菜单中选择**历史记录**。如果您从左窗格中选择要查看的请求，查询将显示在右窗格中。

要将查询复制到编辑器窗格，请选择查询文本，然后选择**应用**。

要清除历史记录，请选择**清除**。

### 导出和导入查询

要将编辑器窗格中的查询保存到文件，请从顶部菜单中选择**导出**。控制台将查询下载为 `sense.json` 文件。

要从文件加载查询，请从顶部菜单中选择**导入**，选择文件，然后选择以下导入选项之一:

- **与现有查询合并**: 将导入的查询添加到编辑器窗格中已有的查询。
- **覆盖现有查询**: 用导入的查询替换编辑器窗格的内容。

选择**导入**以完成导入。

### 更新控制台设置

要更新您的首选项，请从顶部菜单中选择**设置**。您可以配置以下设置:

- **字体大小**: 设置编辑器字体大小。
- **自动换行**: 换行超出编辑器宽度的行。
- **JSON 语法**: 对于包含特殊字符的响应，在响应窗格中使用三引号。
- **自动完成**: 打开或关闭**字段**、**索引和别名**以及**模板**的自动完成建议。
- **自动刷新自动完成建议**: 通过查询 OpenSearch 刷新自动完成建议。如果您有大型集群或网络限制，自动刷新可能会出现问题。要手动刷新建议，请选择**刷新自动完成建议**。

### 使用键盘快捷键

要查看所有可用的键盘快捷键，请从顶部菜单中选择**帮助**。

## 后续步骤

- 要尝试在控制台中运行更多查询，请参阅[摄取数据]({{site.url}}{{site.baseurl}}/getting-started/ingest-data/)和[搜索数据]({{site.url}}{{site.baseurl}}/getting-started/search-data/)。
- 有关编写查询的信息，请参阅 [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/)。
