---
layout: default
title: 索引排序
parent: 调优索引
nav_order: 20
---


# 索引排序

OpenSearch 允许您在索引创建时配置文档在每个段内的组织方式。默认情况下，Lucene 不对文档应用排序。`index.sort.*` 设置指定文档在每个段内的组织方式。

排序行为由 `index.sort.field`、`index.sort.order`、`index.sort.mode` 和 `index.sort.missing` 设置控制。有关更多信息，请参阅[静态索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/#index-sort-settings)。

索引排序只能在索引创建期间配置，之后无法修改。此功能会影响索引性能，因为在刷新和合并操作期间必须对文档进行排序。我们建议在生产中实施之前测试排序的性能影响。
{: .note}

## 按单个字段排序

以下示例按 `timestamp` 字段以降序对索引进行排序：

```json
PUT /sample-index
{
  "settings": {
    "index": {
      "sort.field": "timestamp",
      "sort.order": "desc"
    }
  },
  "mappings": {
    "properties": {
      "timestamp": {
        "type": "date"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 按多个字段排序

您还可以按多个字段排序，优先级给予第一个字段。以下示例首先按 `category` 升序对文档排序，然后按 `timestamp` 降序排序：

```json
PUT /multi-sort-index
{
  "settings": {
    "index": {
      "sort.field": [
        "category",
        "timestamp"
      ],
      "sort.order": [
        "asc",
        "desc"
      ]
    }
  },
  "mappings": {
    "properties": {
      "category": {
        "type": "keyword",
        "doc_values": true
      },
      "timestamp": {
        "type": "date"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 按嵌套字段排序
**3.3 版本引入**
{: .label .label-purple }

您可以在映射包含嵌套字段的索引上配置索引排序。按索引的顶级字段排序；嵌套字段可以出现在映射中，但不能出现在 `sort.field` 中。以下示例对具有 `comments` 嵌套字段的索引按顶级 `user_id` 和 `created_at` 字段进行排序：

```json
PUT /nested-index
{
  "settings": {
    "index": {
      "sort.field": [
        "user_id",
        "created_at"
      ],
      "sort.order": [
        "asc",
        "desc"
      ]
    }
  },
  "mappings": {
    "properties": {
      "user_id": {
        "type": "keyword"
      },
      "created_at": {
        "type": "date"
      },
      "comments": {
        "type": "nested",
        "properties": {
          "message": { "type": "text" },
          "timestamp": { "type": "date" }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

索引排序不能应用于嵌套对象内的字段，这使嵌套文档在结构上保持完整。命名一个字段（例如 `comments.timestamp`）将被拒绝，返回 `400`。
{: .note}

## 通过提前终止优化搜索

当您的索引排序配置与搜索排序条件匹配时，OpenSearch 可以通过限制每个段检查的文档数量来优化查询性能。这种优化对于检索排名靠前的结果特别有效。

考虑按时间戳降序排序的索引：

```json
PUT /events
{
  "settings": {
    "index": {
      "sort.field": "timestamp",
      "sort.order": "desc"
    }
  },
  "mappings": {
    "properties": {
      "timestamp": {
        "type": "date"
      }
    }
  }
}
```
{% include copy-curl.html %}

向其添加一些事件：

```json
POST /events/_bulk?refresh=true
{ "index": {} }
{ "timestamp": "2025-01-01T00:00:00" }
{ "index": {} }
{ "timestamp": "2025-01-02T00:00:00" }
{ "index": {} }
{ "timestamp": "2025-01-03T00:00:00" }
```
{% include copy-curl.html %}

要检索最近的 10 个事件，请使用以下请求：

```json
GET /events/_search
{
  "size": 10,
  "sort": [
    {
      "timestamp": "desc"
    }
  ]
}
```
{% include copy-curl.html %}

OpenSearch 识别到段文档已经排序，并且只检查每个段的前 10 个文档，同时仍然收集剩余文档以计算总数和聚合。

如果您不需要总命中数，请禁用命中跟踪以获得最大性能：

```json
GET /events/_search
{
    "size": 10,
    "sort": [
        { "timestamp": "desc" }
    ],
    "track_total_hits": false
}
```
{% include copy-curl.html %}

这允许 OpenSearch 在找到每个段所需的文档数量后终止收集。

无论 `track_total_hits` 设置如何，聚合都会处理所有匹配的文档。
{: .note}

## 优化合取查询

索引排序可以通过组织文档 ID 以分组匹配相似条件的文档来提高合取查询（AND 操作）的性能。这种组织有助于跳过不匹配查询条件的大范围文档。

这种技术最适合在过滤器中频繁使用的低基数字段。排序优先级应偏向基数低且过滤频率高的字段。排序方向（升序或降序）对此优化无关紧要。

例如，在索引车辆列表时，您可以按燃料类型、车身样式、制造商、年份以及最后里程数进行排序，以优化常见的过滤器组合。
