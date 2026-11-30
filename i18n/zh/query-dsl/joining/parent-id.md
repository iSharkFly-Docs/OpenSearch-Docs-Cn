---
layout: default
title: Parent ID
parent: 连接查询
nav_order: 40
---

# Parent ID 查询

`parent_id` 查询返回其父文档具有指定 ID 的子文档。您可以使用 [join]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/join/) 字段类型在同一索引中的文档之间建立父/子关系。

## 示例

在运行 `parent_id` 查询之前，您的索引必须包含 [join]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/join/) 字段以建立父/子关系。此示例使用 `testindex1` 索引，其 `product_to_brand` join 字段将 `brand` 文档定义为父文档，将 `product` 文档定义为子文档：

```json
PUT testindex1
{
  "mappings": {
    "properties": {
      "product_to_brand": {
        "type": "join",
        "relations": {
          "brand": "product"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

按照 [`has_child` 查询示例]({{site.url}}{{site.baseurl}}/query-dsl/joining/has-child/)中所述索引品牌和产品文档。

要搜索特定父文档的子文档，请使用 `parent_id` 查询。以下查询返回父文档 ID 为 `1` 的子文档（产品）：

```json
GET testindex1/_search
{
  "query": {
    "parent_id": {
      "type": "product",
      "id": "1"
    }
  }
}
```
{% include copy-curl.html %}

响应返回子产品：

```json
{
  "took": 57,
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
    "max_score": 0.87546873,
    "hits": [
      {
        "_index": "testindex1",
        "_id": "3",
        "_score": 0.87546873,
        "_routing": "1",
        "_source": {
          "name": "Mechanical watch",
          "sales_count": 150,
          "product_to_brand": {
            "name": "product",
            "parent": "1"
          }
        }
      }
    ]
  }
}
```

## 参数

下表列出了 `parent_id` 查询支持的所有顶级参数。

| 参数  | 必需/可选 | 描述  |
|:---|:---|:---|
| `type` | 必需 | 指定 `join` 字段映射中定义的子关系名称。 |
| `id` | 必需 | 父文档的 ID。查询返回与此父文档关联的子文档。 |
| `ignore_unmapped` | 可选 | 指示是否忽略未映射的 `type` 字段并不返回文档而不是抛出错误。当查询多个索引时可以提供此参数，其中一些可能不包含 `type` 字段。默认值为 `false`。 |
