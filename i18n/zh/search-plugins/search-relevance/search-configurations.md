---
layout: default
title: 搜索配置
nav_order: 5
parent: 搜索相关性工作台
grand_parent: 优化搜索质量
has_children: false
---

# 搜索配置

搜索配置定义用于运行实验的查询模式，指定应如何构造和执行查询。

## 创建搜索配置

您可以定义搜索配置来描述查询集的每个查询如何运行。每个搜索配置都有一个名称，由查询正文（OpenSearch 查询领域特定语言 [DSL] 中的查询）和目标索引组成。您可以选择为搜索配置定义搜索管道。

### 端点

```json
PUT _plugins/_search_relevance/search_configurations
```

### 请求正文字段

下表列出了可用的输入参数。

字段 | 数据类型 | 描述
:---  | :--- | :---
`name` | 字符串 | 搜索配置的名称。
`description` | 字符串 | 搜索配置的描述。
`query` | 对象 | 以 OpenSearch 查询 DSL 定义查询，以 JSON 字符串形式提供，内部引号需要转义（例如，`"query": "{\"query\":{\"multi_match\":{...}}}"`）。使用 `%queryText%` 占位符或 [Mustache](https://mustache.github.io/) 模板变量（如 {% raw %}`{{queryText}}`{% endraw %}）在运行时替换查询集值。有关更多信息，请参阅[使用 Mustache 模板](#使用-mustache-模板)。
`index` | 字符串 | 此搜索配置查询的目标索引。
`searchPipeline` | 字符串 | 指定现有的搜索管道。可选。

### 示例请求：创建搜索配置

```json
PUT _plugins/_search_relevance/search_configurations
{
  "name": "baseline",
  "query": "{\"query\":{\"multi_match\":{\"query\":\"%queryText%\",\"fields\":[\"id\",\"title\",\"category\",\"bullets\",\"description\",\"attrs.Brand\",\"attrs.Color\"]}}}",
  "description": "Current production algorithm",
  "index": "ecommerce"
}
```

### 使用 Mustache 模板

除了 `%queryText%` 占位符，您可以在查询中使用 [Mustache](https://mustache.github.io/) 模板变量。如果 `query` 参数包含双大括号（{% raw %}`{{}}`{% endraw %}），OpenSearch 将 `query` 渲染为 Mustache 模板；否则，OpenSearch 替换 `%queryText%` 占位符。现有的 `%queryText%` 配置继续正常工作。

当 OpenSearch 渲染模板时，以下变量可用：

- {% raw %}`{{queryText}}`{% endraw %}：当前查询集条目中的 `queryText` 值。
- {% raw %}`{{<field_name>}}`{% endraw %}：查询集条目中的任何自定义字段，通过其字段名引用（例如，{% raw %}`{{category}}`{% endraw %}）。有关更多信息，请参阅[查询集]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/query-sets/)。

OpenSearch 自动转义替换的值，因此包含引号或其他特殊字符的查询文本在 JSON 中保持有效。

不支持 Mustache 部分（{% raw %}`{{>...}}`{% endraw %}），使用它们会导致查询被拒绝。
{: .note}

例如，以下请求创建一个搜索配置，将用户查询与 `title` 字段匹配，并按每个查询集条目中的 `category` 自定义字段过滤结果：

```json
PUT _plugins/_search_relevance/search_configurations
{
  "name": "mustache_filter",
  "query": "{\"query\":{\"bool\":{\"must\":[{\"match\":{\"title\":\"{% raw %}{{queryText}}{% endraw %}\"}}],\"filter\":[{\"term\":{\"category\":\"{% raw %}{{category}}{% endraw %}\"}}]}}}",
  "description": "Title match filtered by a category custom field",
  "index": "ecommerce"
}
```
{% include copy-curl.html %}

## 管理搜索配置

您可以使用以下 API 检索或删除配置。

### 检索搜索配置

此 API 检索搜索配置。

#### 端点

```json
GET _plugins/_search_relevance/search_configurations
GET _plugins/_search_relevance/search_configurations/{search_configuration_id}
```

#### 示例响应

```json
{
  "took": 3,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": null,
    "hits": [
      {
        "_index": "search-relevance-search-config",
        "_id": "92810080-9c5a-470f-a0ff-0eb85e7b818c",
        "_score": null,
        "_source": {
          "id": "92810080-9c5a-470f-a0ff-0eb85e7b818c",
          "name": "baseline",
          "description": "Current production algorithm",
          "timestamp": "2025-06-12T08:23:03.305Z",
          "index": "ecommerce",
          "query": """{"query":{"multi_match":{"query":"%queryText%","fields":["id","title","category","bullets","description","attrs.Brand","attrs.Color"]}}}""",
          "searchPipeline": ""
        },
        "sort": [
          1749716583305
        ]
      }
    ]
  }
}
```

### 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `search_configuration_id` | 字符串 | 要检索的搜索配置的 ID。为空时检索所有搜索配置。 |

### 删除搜索配置

您可以使用搜索配置 ID 删除搜索配置。

#### 端点

```json
DELETE _plugins/_search_relevance/search_configurations/{search_configuration_id}
```

#### 示例请求

```json
DELETE _plugins/_search_relevance/search_configurations/bb45c4c4-48ce-461b-acbc-f154c0a17ec9
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "_index": "search-relevance-search-config",
  "_id": "92810080-9c5a-470f-a0ff-0eb85e7b818c",
  "_version": 2,
  "result": "deleted",
  "forced_refresh": true,
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 9,
  "_primary_term": 1
}
```

### 搜索搜索配置

您可以使用查询 DSL 搜索可用的搜索配置。

#### 端点

```json
GET _plugins/_search_relevance/search_configurations/_search
POST _plugins/_search_relevance/search_configurations/_search
```

#### 示例请求：搜索所有搜索配置

```json
GET _plugins/_search_relevance/search_configurations/_search
{
  "query":
  {
    "match_all": {}
  }
}
```
{% include copy-curl.html %}

#### 示例请求：按名称搜索搜索配置

```json
GET _plugins/_search_relevance/search_configurations/_search
{
  "query": {
    "match": {
      "name": "baseline"
    }
  }
}
```
{% include copy-curl.html %}

请注意，存储搜索配置的索引包含多个 `keyword` 类型的字段，需要精确匹配。
{: .note}

#### 示例请求：使用多个条件搜索搜索配置

按特定目标索引和查询模式搜索搜索配置：

```json
GET _plugins/_search_relevance/search_configurations/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "term": {
            "index": "ecommerce"
          }
        },
        {
          "match": {
            "query": "multi_match"
          }
        }
      ]
    }
  },
  "size": 10
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "took": 1,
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
    "max_score": 1.2086178,
    "hits": [
      {
        "_index": "search-relevance-search-config",
        "_id": "c86af6ed-a91e-450d-a630-aa2a3c525618",
        "_score": 1.2086178,
        "_source": {
          "id": "c86af6ed-a91e-450d-a630-aa2a3c525618",
          "name": "baseline",
          "description": "Current production algorithm",
          "timestamp": "2026-01-26T12:11:47.657Z",
          "index": "ecommerce",
          "query": """{"query":{"multi_match":{"query":"%queryText%","fields":["asin","title","category","bullet_points","description","brand","color"]}}}""",
          "searchPipeline": ""
        }
      },
      {
        "_index": "search-relevance-search-config",
        "_id": "a4697191-744e-404a-b869-bbefb7e753ed",
        "_score": 1.2015147,
        "_source": {
          "id": "a4697191-744e-404a-b869-bbefb7e753ed",
          "name": "baseline with title weight",
          "timestamp": "2026-01-26T12:11:48.199Z",
          "index": "ecommerce",
          "query": """{"query":{"multi_match":{"query":"%queryText%","fields":["asin","title^25","category","bullet_points","description","brand","color"]}}}""",
          "searchPipeline": ""
        }
      }
    ]
  }
}
```
