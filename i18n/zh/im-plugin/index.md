---
layout: default
title: 管理索引
nav_order: 15
has_children: true
has_toc: false
redirect_from:
  - /im-plugin/
  - /im-plugin/index/
---

# 管理索引

在 OpenSearch 中，索引让你能够存储和组织数据以便快速检索和分析。

## 索引

OpenSearch *索引*是一组相关文档的集合，这些文档存储为 JSON 对象。每个文档由*字段*组成，字段是包含数据的键值对。OpenSearch 使用称为 Apache Lucene 的反向索引数据结构来索引字段，以支持快速全文搜索。每个索引的设置定义了分片数量、复制品数量和刷新率等属性。要了解更多关于索引设置的信息，请参阅[索引设置]({{site.url}}{{site.baseurl}}/im-plugin/index-settings/)。

## 索引命名约定

以下是 OpenSearch 中索引命名的约定和规则：

- 仅限小写字母
- 不能以连字符（`-`）或下划线（`_`）开头
- 不能包含空格、逗号或以下字符：`:`、`"`、`+`、`/`、`\`、`|`、`?`、`#`、`>`、`<`

## 主分片和副本分片

索引被分割成分片，以实现可扩展性。每个分片是一个独立的索引，包含存储在索引中的文档子集，可以存储在集群中的任何节点上。

分片有两种类型：*主分片*和*副本分片*。每个文档首先在主分片上索引，然后在所有副本分片上索引。副本分片是主分片的副本，提供高可用性和增加的读取吞吐量。要平衡性能和成本效益，你可以选择副本分片的数量，并且可以随时更改分配给索引的副本分片数量。副本分片对任何读取请求都有帮助，因为允许读取请求由任何副本分片或主分片本身处理。

默认情况下，OpenSearch 创建一个主分片和一个副本分片。要更改此行为，你可以在请求中指定分片数量。

## 读取和写入文档

每个索引操作首先在主分片上执行，然后在所有副本分片上执行。OpenSearch 通过将文档路由到特定分片来索引文档。默认情况下，文档使用以下公式进行路由：`shard_num = hash(_routing) % num_primary_shards`。`_routing` 的默认值是文档的 `_id`。用于将文档路由到特定分片的哈希函数可能会导致分片大小不均匀，所以 OpenSearch 允许自定义路由值来提供更均匀的分片分布或按特定模式对数据进行分组。

读取请求由[协调节点]({{site.url}}{{site.baseurl}}/opensearch/cluster/)处理，协调节点将请求路由到持有相关分片的节点。搜索可以由主分片或任何副本分片处理，以通过将负载分布在分片之间来提高读取吞吐量。

## 索引一个文档

要将文档索引到现有索引中，你可以使用索引文档 API：

```json
PUT sample-index/_doc/1
{
  "text_field": "some text",
  "integer_field": 1,
  "boolean_field": true,
  "keyword_field": "some more text"
}
```
{% include copy-curl.html %}

## 动态和显式映射

在上面的索引请求中，映射由 OpenSearch 推断（`text_field` 映射为 `text` 字段，`integer_field` 映射为 `integer` 字段等）。这种动态映射对于实验和初始探索很方便，但对于生产用途，我们建议你创建显式映射，让你能够配置文本分析和控制资源使用。

在索引任何数据之前，你需要创建一个索引并定义其映射。静态映射，也称为*显式映射*，在创建索引时指定，定义了文档的结构，特别是字段名称和类型。动态映射会自动检测和添加新字段，这对于需要灵活性的数据很有用。

## 创建索引

要创建索引，请使用 Create Index API：

```json
PUT sample-index
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "text_field": {
        "type": "text"
      },
      "keyword_field": {
        "type": "keyword"
      },
      "integer_field": {
        "type": "integer"
      },
      "boolean_field": {
        "type": "boolean"
      },
      "date_field": {
        "type": "date",
        "format": "yyyy-MM-dd"
      }
    }
  }
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "acknowledged": true,
  "shards_acknowledged": true,
  "index": "sample-index"
}
```

## 读取索引

要查看索引，请使用 Get Index API：

```json
GET sample-index
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "sample-index": {
    "aliases": {},
    "mappings": {
      "properties": {
        "boolean_field": {
          "type": "boolean"
        },
        "date_field": {
          "type": "date",
          "format": "yyyy-MM-dd"
        },
        "integer_field": {
          "type": "integer"
        },
        "keyword_field": {
          "type": "keyword"
        },
        "text_field": {
          "type": "text"
        }
      }
    },
    "settings": {
      "index": {
        "creation_date": "1686326747830",
        "number_of_shards": "1",
        "number_of_replicas": "1",
        "uuid": "xnQCNGXbQcGXWRVo-yBhaA",
        "version": {
          "created": "136317827"
        },
        "provided_name": "sample-index"
      }
    }
  }
}
```

## 更新索引

更新映射只能用于向现有索引添加新字段：

```json
PUT sample-index/_mapping
{
  "properties": {
    "new_text_field": {
      "type": "text"
    }
  }
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "acknowledged": true
}
```

## 删除索引

要删除索引，请使用 Delete Index API：

```json
DELETE sample-index
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "acknowledged": true
}
```

## 更多信息

要了解更多关于 OpenSearch 中索引管理的信息，请参阅以下资源：

- [索引 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/index/)
- [索引设置]({{site.url}}{{site.baseurl}}/im-plugin/index-settings/)
- [索引模板]({{site.url}}{{site.baseurl}}/im-plugin/index-templates/)
- [数据流]({{site.url}}{{site.baseurl}}/im-plugin/data-streams/)
- [索引状态管理]({{site.url}}{{site.baseurl}}/im-plugin/ism/index/)
