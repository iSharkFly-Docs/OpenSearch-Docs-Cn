---
layout: default
title: User agent（用户代理）
parent: 摄取处理器
nav_order: 330
---

# User agent 处理器

`user_agent` 处理器用于从用户代理字符串中提取信息，例如客户端使用的浏览器、设备和操作系统。`user_agent` 处理器对于分析用户行为和根据用户设备、操作系统和浏览器识别趋势特别有用。它还可以帮助排除特定于某些用户代理配置的问题。

以下是 `user_agent` 处理器的语法：

```json
{
  "user_agent": {
    "field": "user_agent",
    "target_field": "user_agent_info"
  }
}
```
{% include copy.html %}

## 参数

下表列出了 `user_agent` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述 |
|-----------|-----------|-----------|
`field` | 必需 | 包含用户代理字符串的字段。
`target_field` | 可选 | 用于存储提取的用户代理信息的字段。如果未指定，则信息存储在 `user_agent` 字段中。
`ignore_missing`  | 可选  | 指定处理器是否应忽略不包含指定 `field` 的文档。如果设置为 `true`，则如果 `field` 不存在或为 `null`，处理器不会修改文档。默认为 `false`。 |
`regex_file` | 可选 | 包含用于解析用户代理字符串的正则表达式模式的文件名称，例如 `custom-regexes.yml`。该文件必须位于 `config/ingest-user-agent` 目录中。如果未指定，则处理器使用 OpenSearch 捆绑的正则表达式。有关更多信息，请参阅[使用自定义正则表达式文件](#使用自定义正则表达式文件)。
`properties` | 可选 | 要从用户代理字符串中提取并添加到 `target_field` 的属性列表。有效值为 `name`、`version`、`os`、`device` 和 `original`。如果未指定，则提取所有这些属性。
`description`  | 可选  | 处理器的简要描述。  |
`if` | 可选 | 运行处理器的条件。 |
`ignore_failure` | 可选 | 指定处理器即使遇到错误也继续运行。如果设置为 `true`，则忽略失败。默认为 `false`。 |
`on_failure` | 可选 | 如果处理器失败则运行的处理器列表。 |
`tag` | 可选 | 处理器的标识符标签。用于调试，以便区分相同类型的处理器。有关更多信息，请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。 |

## 使用处理器

按照以下步骤在管道中使用该处理器。

### 步骤 1：创建管道

以下查询创建一个名为 `user_agent_pipeline` 的管道，该管道使用 `user_agent` 处理器提取用户代理信息：

```json
PUT _ingest/pipeline/user_agent_pipeline
{
  "description": "User agent pipeline",
  "processors": [
    {
      "user_agent": {
        "field": "user_agent",
        "target_field": "user_agent_info"
      }
    }
  ]
}
```
{% include copy-curl.html %}

### 步骤 2（可选）：测试管道

建议在摄取文档之前测试管道。
{: .tip}

要测试管道，请运行以下查询：

```json
POST _ingest/pipeline/user_agent_pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.3"
      }
    }
  ]
}
```
{% include copy-curl.html %}

以下示例响应确认管道按预期工作：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.3",
          "user_agent_info": {
            "name": "Chrome",
            "original": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.3",
            "os": {
              "name": "Windows",
              "version": "10",
              "full": "Windows 10"
            },
            "device": {
              "name": "Other"
            },
            "version": "58.0.3029.110"
          }
        },
        "_ingest": {
          "timestamp": "2024-04-25T21:41:28.744407425Z"
        }
      }
    }
  ]
}
```

### 步骤 3：摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=user_agent_pipeline
{
  "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.3"
}
```
{% include copy-curl.html %}

前面的请求将 `user_agent` 字符串解析为其组件，并将文档（包括解析的组件）索引到 `testindex1` 索引中，如以下响应所示：

```json
{
  "_index": "testindex1",
  "_id": "1",
  "_version": 66,
  "result": "updated",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 65,
  "_primary_term": 47
}
```

### 步骤 4（可选）：检索文档

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}

响应包含已摄取的文档，如步骤 2 中的响应所示进行转换。

## 使用自定义正则表达式文件

要使用您自己的正则表达式解析用户代理字符串，请创建一个正则表达式文件并在 `regex_file` 参数中指定其名称。该文件必须满足以下要求：

- 文件具有 `.yml` 扩展名。
- 文件位于每个节点的 `config/ingest-user-agent` 目录中。
- 节点启动时文件存在。OpenSearch 仅在启动时加载正则表达式文件，因此对现有文件的更改和新文件仅在重新启动节点后才会生效。

捆绑的正则表达式基于 uap-core 项目的 [`regexes.yaml`](https://github.com/ua-parser/uap-core/blob/master/regexes.yaml) 文件。自定义正则表达式文件通常是此文件的较新版本或修改版本。

## 设置

`user_agent` 处理器缓存解析结果。节点上的所有 `user_agent` 处理器共享一个缓存。您可以在 `opensearch.yml` 中使用以下静态设置配置缓存：

- `ingest.user_agent.cache_size`（静态，long）：要缓存的最大解析结果数。默认为 `1000`。
