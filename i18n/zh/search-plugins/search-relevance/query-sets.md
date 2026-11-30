---
layout: default
title: 查询集
nav_order: 3
parent: 搜索相关性工作台
grand_parent: 优化搜索质量
has_children: false
---

# 查询集

查询集是查询的集合。这些查询用于搜索相关性评估实验。搜索相关性工作台提供不同的采样技术，用于从符合[用户行为洞察（UBI）]({{site.url}}{{site.baseurl}}/search-plugins/ubi/schemas/)规范的真实用户数据创建查询集。
此外，搜索相关性工作台允许您导入查询集。

## 创建查询集

如果您使用 UBI 规范跟踪用户行为，您可以从不同的采样方法中选择，这些方法可以基于存储在 `ubi_queries` 索引中的真实用户查询创建查询集。使用 `ubiQueriesIndex` 参数从不同名称的索引中采样。

搜索相关性工作台支持三种采样方法：
* Random：随机抽取所有查询的样本。
* [Probability-Proportional-to-Size Sampling](https://opensourceconnections.com/blog/2022/10/13/how-to-succeed-with-explicit-relevance-evaluation-using-probability-proportional-to-size-sampling/)：获取所有查询的频率加权样本以获得代表性样本。
* Top N：获取最频繁的 N 个查询。

### 端点

```json
POST _plugins/_search_relevance/query_sets
```

### 请求正文字段

下表列出了可用的输入参数。

字段 | 数据类型 | 描述
:---  | :--- | :---
`name` | 字符串 | 查询集的名称。最大长度为 50 个字符。
`description` | 字符串 | 查询集的简短描述。最大长度为 250 个字符。
`sampling` | 字符串 | 定义使用哪个采样器。有效值为 `pptss`（Probability-Proportional-to-Size-Sampling）、`random`、`topn`（最频繁的查询）和 `manual`。
`querySetSize` | 整数 | 查询集中查询的目标数量。根据 `ubi_queries` 中唯一查询的数量，生成的查询集可能包含较少的查询。必须是正整数。
`ubiQueriesIndex` | 字符串 | 包含要采样的 UBI 查询的索引的可选名称。默认为 `ubi_queries`。当您的 UBI 查询存储在不同名称的索引中时，请指定此参数。

### 示例请求：使用 Top N 采样器采样 20 个查询

```json
POST _plugins/_search_relevance/query_sets
{
  "name": "Top 20",
  "description": "Top 20 most frequent queries sourced from user searches.",
  "sampling": "topn",
  "querySetSize": 20
}
```

### 示例请求：手动上传查询集

```json
PUT _plugins/_search_relevance/query_sets
{
   	"name": "TVs",
   	"description": "TV queries",
   	"sampling": "manual",
   	"querySetQueries": [
      {
        "queryText": "tv"
      },
      {
        "queryText": "led tv"
      }
    ]
}
```

## 查询集格式

搜索相关性工作台支持两种查询集格式，每种格式针对不同的用例设计。两种格式都是用户查询的集合，但它们的区别在于是否包含预期答案。

* **基本查询集**：没有任何附加信息的用户查询列表。这对于没有特定预期答案的一般相关性测试很有用。

* **带参考答案的查询集**：用户查询列表，其中每个查询都与其预期答案配对。此格式对于评估旨在提供特定答案的应用程序（如问答系统）特别有用。

### 字段

所有查询集包含一个或多个条目。每个条目是一个包含以下字段的 JSON 对象。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `queryText` | 字符串 | 用户查询字符串。必需。 |
| `referenceAnswer` | 字符串 | 用户查询的预期或正确答案。此字段用于生成判断，特别是使用大型语言模型（LLM）时。可选。 |
| 自定义字段 | 字符串 | 除 `queryText` 和 `referenceAnswer` 之外的任何字段都作为自定义字段存储在条目中。您可以在搜索配置中通过字段名作为 [Mustache 模板变量]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/search-configurations/#using-mustache-templates)引用自定义字段。可选。 |

### 基本查询集示例

基本查询集仅包含每个条目的 `queryText` 字段。它适用于不存在单一"正确"答案的一般相关性测试。

#### 没有参考答案的示例查询集

```json
{"queryText": "t towels kitchen"}
{"queryText": "table top bandsaw for metal"}
{"queryText": "tan strappy heels for women"}
{"queryText": "tank top plus size women"}
{"queryText": "tape and mudding tools"}
```

### 带参考答案的查询集示例

在此格式中，每个条目将 `queryText` 与 `referenceAnswer` 配对。使用它来评估返回特定答案的应用程序，如聊天机器人或问答系统。

#### 带参考答案的示例查询集

```json
{"queryText": "What is the capital of France?", "referenceAnswer": "Paris"}
{"queryText": "Who wrote 'Romeo and Juliet'?", "referenceAnswer": "William Shakespeare"}
{"queryText": "What is the chemical symbol for water?", "referenceAnswer": "H2O"}
{"queryText": "What is the highest mountain in the world?", "referenceAnswer": "Mount Everest"}
{"queryText": "When was the first iPhone released?", "referenceAnswer": "June 29, 2007"}
```

当使用 [LLM 生成判断]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/judgments/)时，`referenceAnswer` 字段特别有用。LLM 可以使用参考答案作为基准真值与检索到的搜索结果进行比较，从而准确评分响应的相关性。

### 带自定义字段的查询集示例

除了 `queryText`，每个条目还可以包含自定义字段。您可以在[搜索配置]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/search-configurations/#using-mustache-templates)中将这些字段作为 Mustache 模板变量引用，以便一个搜索配置可以对每个查询应用不同的过滤器或参数。

#### 带自定义字段的示例查询集

在以下示例中，每个条目包含一个 `category` 自定义字段。如果搜索配置在其查询中引用 `{{category}}`，它将按相应条目中的 `category` 值过滤每个查询的结果：

```json
{"queryText": "phone", "category": "electronics"}
{"queryText": "steel", "category": "materials"}
{"queryText": "keyboard", "category": "electronics"}
```

## 管理查询集

您可以使用以下 API 检索或删除查询集。

### 检索查询集

此 API 检索可用的查询集。

#### 端点

```json
GET _plugins/_search_relevance/query_sets
GET _plugins/_search_relevance/query_sets/{query_set_id}
```

#### 示例响应

```json
{
  "took": 2,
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
        "_index": "search-relevance-queryset",
        "_id": "bb45c4c4-48ce-461b-acbc-f154c0a17ec9",
        "_score": null,
        "_source": {
          "id": "bb45c4c4-48ce-461b-acbc-f154c0a17ec9",
          "name": "TVs",
          "description": "Some TVs that people might want",
          "sampling": "manual",
          "timestamp": "2025-06-11T13:43:26.676Z",
          "querySetQueries": [
            {
              "queryText": "tv"
            },
            {
              "queryText": "led tv"
            }
          ]
        },
        "sort": [
          1749649406676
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
| `query_set_id` | 字符串 | 要检索的查询集的 ID。为空时检索所有查询集。 |

### 删除查询集

您可以使用查询集 ID 删除查询集。

#### 端点

```json
DELETE _plugins/_search_relevance/query_sets/{query_set_id}
```

#### 示例请求

```json
DELETE _plugins/_search_relevance/query_sets/bb45c4c4-48ce-461b-acbc-f154c0a17ec9
```

#### 示例响应

```json
{
  "_index": "search-relevance-queryset",
  "_id": "bb45c4c4-48ce-461b-acbc-f154c0a17ec9",
  "_version": 2,
  "result": "deleted",
  "forced_refresh": true,
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 17,
  "_primary_term": 1
}
```

### 搜索查询集

您可以使用查询 DSL 搜索可用的查询集。

#### 端点

```json
GET _plugins/_search_relevance/query_sets/_search
POST _plugins/_search_relevance/query_sets/_search
```

#### 示例请求

搜索包含短语 `lamp without cord` 的查询的查询集：

```json
GET _plugins/_search_relevance/query_sets/_search
{
  "query": {
    "nested": {
      "path": "querySetQueries",
      "query": {
        "match_phrase": {
          "querySetQueries.queryText": "lamp without cord"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

#### 示例响应

响应包含匹配的查询集，因为 `wall lamp without cord` 包含部分搜索词 `lamp without cord`：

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
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "search-relevance-queryset",
        "_id": "4622775e-9099-4375-af7f-f970dae25f09",
        "_score": 1,
        "_source": {
          "id": "4622775e-9099-4375-af7f-f970dae25f09",
          "name": "ESCI Queries",
          "description": "Queries from the ESCI ranking task",
          "sampling": "manual",
          "timestamp": "2026-01-20T12:49:35.940Z",
          "querySetQueries": [
            {
              "queryText": "tv"
            },
            {
              "queryText": "wall lamp without cord"
            }
          ]
        }
      }
    ]
  }
}
```
