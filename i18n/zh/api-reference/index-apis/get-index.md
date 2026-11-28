---
layout: default
title: 获取索引
parent: 索引 API
nav_order: 40
redirect_from:
  - /opensearch/rest-api/index-apis/get-index/
---

# 获取索引
**1.0 版本引入**
{: .label .label-purple }

你可以使用获取索引 API 操作返回有关索引的信息。

## 示例

```json
GET /sample-index
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET /<index-name>
```

## URL 参数

所有参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
allow_no_indices | 布尔值 | 是否忽略不匹配任何索引的通配符。默认为 true。
expand_wildcards | 字符串 | 将通配符表达式扩展到不同的索引。用逗号组合多个值。可用值为 all（匹配所有索引）、open（匹配打开的索引）、closed（匹配关闭的索引）、hidden（匹配隐藏索引）和 none（不接受通配符表达式），none 必须与 open、closed 或两者一起使用。默认为 open。
flat_settings | 布尔值 | 是否以平面形式返回设置，这可以提高可读性，特别是对于深度嵌套的设置。例如，"index": { "creation_date": "123456789" } 的平面形式是 "index.creation_date": "123456789"。
include_defaults | 布尔值 | 是否将默认设置作为响应的一部分包含。此参数对于识别要更新的设置的名称和当前值很有用。
ignore_unavailable | 布尔值 | 如果为 true，OpenSearch 不在响应中包含缺失或关闭的索引。
local | 布尔值 | 是否仅从本地节点而不是从集群管理器节点返回信息。默认为 false。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间。默认为 `30s`。


## 响应
```json
{
  "sample-index1": {
    "aliases": {},
    "mappings": {},
    "settings": {
      "index": {
        "creation_date": "1633044652108",
        "number_of_shards": "2",
        "number_of_replicas": "1",
        "uuid": "XcXA0aZ5S0aiqx3i1Ce95w",
        "version": {
          "created": "135217827"
        },
        "provided_name": "sample-index1"
      }
    }
  }
}
```

## 响应正文字段

字段 | 描述
:--- | :---
aliases | 与索引关联的任何别名。
mappings | 索引中的任何映射。
settings | 索引的设置
creation_date | 创建索引的 Unix 纪元时间。
number_of_shards | 索引有多少分片。
number_of_replicas | 索引有多少副本。
uuid | 索引的 uuid。
created | 创建索引时的 OpenSearch 版本。
provided_name | 索引的名称。
