---
layout: default
title: 创建或更新映射
parent: 索引 API
nav_order: 27
redirect_from:
  - /opensearch/rest-api/index-apis/update-mapping/
  - /opensearch/rest-api/update-mapping/
---

# 创建或更新映射
**1.0 版本引入**
{: .label .label-purple }

如果你想为索引创建或添加映射和字段，可以使用 put mapping API 操作。对于现有映射，此操作会更新映射。

你不能使用此操作来更新已映射到索引中现有数据的映射。你必须首先使用所需的映射创建新索引，然后使用[重新索引 API 操作]({{site.url}}{{site.baseurl}}/opensearch/reindex-data)将所有文档从旧索引映射到新索引。如果你不希望在重新索引期间有任何停机时间，可以使用[别名]({{site.url}}{{site.baseurl}}/opensearch/index-alias)。


## 必需路径参数

唯一必需的路径参数是要与映射关联的索引。如果你不指定索引，你将收到错误。你可以指定单个索引，或用逗号分隔的多个索引，如下所示：

```
PUT /<target-index>/_mapping
PUT /<target-index1>,<target-index2>/_mapping
```

## 必需请求正文字段

请求正文必须包含 `properties`，其中包含你要创建或更新的所有映射。

```json
{
  "properties":{
    "color":{
      "type": "text"
    },
    "year":{
      "type": "integer"
    }
  }
}
```

## 可选请求正文字段

### dynamic

你可以通过将 `dynamic` 请求正文字段设置为 `strict` 来使文档结构与索引映射的结构匹配，如以下示例所示：

```json
{
  "dynamic": "strict",
  "properties":{
    "color":{
      "type": "text"
    }
  }
}
```

## 可选查询参数

可选地，你可以添加查询参数来发出更具体的请求。例如，要在响应中跳过任何缺失或关闭的索引，你可以在请求中添加 `ignore_unavailable` 查询参数，如下所示：

```json
PUT /sample-index/_mapping?ignore_unavailable
```

下表定义了 put mapping 查询参数：

参数 | 数据类型 | 描述
:--- | :--- | :---
allow_no_indices | 布尔值 | 是否忽略不匹配任何索引的通配符。默认为 `true`。
expand_wildcards | 字符串 | 将通配符表达式扩展到不同的索引。用逗号组合多个值。可用值为 `all`（匹配所有索引）、`open`（匹配打开的索引）、`closed`（匹配关闭的索引）、`hidden`（匹配隐藏索引）和 `none`（不接受通配符表达式），none 必须与 `open`、`closed` 或两者一起使用。默认为 `open`。
ignore_unavailable | 布尔值 | 如果为 true，OpenSearch 不在响应中包含缺失或关闭的索引。
ignore_malformed | 布尔值 | 将此参数与 `ip_range` 数据类型一起使用，指定 OpenSearch 应忽略格式错误的字段。如果为 `true`，OpenSearch 不在响应中包含不匹配索引中指定 IP 范围的条目。默认为 `false`。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间。默认为 `30s`。
timeout | 时间 | 等待响应返回的时间。默认为 `30s`。
write_index_only | 布尔值 | OpenSearch 是否应仅将映射更新应用于写入索引。

#### 示例请求

以下请求为 `sample-index` 索引创建新映射：

```json
PUT /sample-index/_mapping

{
  "properties": {
    "age": {
      "type": "integer"
    },
    "occupation":{
      "type": "text"
    }
  }
}
```
{% include copy-curl.html %}

#### 示例响应

成功后，响应返回 `"acknowledged": true`。

```json
{
    "acknowledged": true
}
```
