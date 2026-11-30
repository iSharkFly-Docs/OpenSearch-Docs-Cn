---
layout: default
title: 索引段
parent: 索引操作
grand_parent: 索引 API
nav_order: 90
---

# 索引段 API
**引入版本 1.0**
{: .label .label-purple }

段 API 提供有关索引分片内 Lucene 段的详细信息以及数据流的后备索引信息。


## 端点

```json
GET /{index}/_segments
GET /_segments
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

参数 | 数据类型 | 描述 
:--- | :--- | :--- 
`index` | String | 应用该操作的索引、数据流或索引别名的逗号分隔列表。支持通配符表达式（`*`）。使用 `_all` 或 `*` 指定集群中的所有索引和数据流。 |

## 查询参数

所有查询参数都是可选的。

参数 | 数据类型 | 描述
:--- | :--- | :---
`allow_no_indices` | Boolean | 是否忽略不匹配任何索引的通配符。默认值为 `true`。
`expand_wildcards` | String | 指定通配符表达式可以匹配的索引类型。支持逗号分隔的值。有效值为 `all`（匹配任何索引）、`open`（匹配打开的非隐藏索引）、`closed`（匹配关闭的非隐藏索引）、`hidden`（匹配隐藏索引）和 `none`（拒绝通配符表达式）。默认值为 `open`。
`ignore_unavailable` | Boolean | 当为 `true` 时，OpenSearch 忽略缺失或关闭的索引。如果为 `false`，则强制合并操作遇到缺失或关闭的索引时，OpenSearch 返回错误。默认值为 `false`。
`verbose` | Boolean | 当为 `true` 时，提供有关 Lucene 内存使用情况的信息。默认值为 `false`。


## 示例请求

以下示例请求展示了如何使用段 API。

### 特定数据流或索引

<!-- spec_insert_start
component: example_code
rest: GET /index1/_segments
-->
{% capture step1_rest %}
GET /index1/_segments
{% endcapture %}

{% capture step1_python %}


response = client.indices.segments(
  index = "index1"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 多个数据流和索引

<!-- spec_insert_start
component: example_code
rest: GET /index1,index2/_segments
-->
{% capture step1_rest %}
GET /index1,index2/_segments
{% endcapture %}

{% capture step1_python %}


response = client.indices.segments(
  index = "index1,index2"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 集群中的所有数据流和索引

<!-- spec_insert_start
component: example_code
rest: GET /_segments
-->
{% capture step1_rest %}
GET /_segments
{% endcapture %}

{% capture step1_python %}

response = client.indices.segments()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

```json
{
  "_shards": ...
  "indices": {
    "test": {
      "shards": {
        "0": [
          {
            "routing": {
              "state": "STARTED",
              "primary": true,
              "node": "zDC_RorJQCao9xf9pg3Fvw"
            },
            "num_committed_segments": 0,
            "num_search_segments": 1,
            "segments": {
              "_0": {
                "generation": 0,
                "num_docs": 1,
                "deleted_docs": 0,
                "size_in_bytes": 3800,
                "memory_in_bytes": 1410,
                "committed": false,
                "search": true,
                "version": "7.0.0",
                "compound": true,
                "attributes": {
                }
              }
            }
          }
        ]
      }
    }
  }
}
```

## 响应体字段

参数 | 数据类型 | 描述 
 :--- | :--- | :--- 
`segment` | String | 用于在分片目录中创建内部文件名的段名称。 
`generation` | Integer | 生成编号，例如 `0`，为每个写入的段递增，并用于命名段。 
`num_docs` | Integer | 从 Lucene 获取的文档数量。嵌套文档与其父文档分开计数。已删除的文档以及尚未分配给段的最近索引的文档被排除在外。
`deleted_docs` | Integer | 从 Lucene 获取的已删除文档数量，可能与执行的实际删除操作数量不匹配。尚未分配给段的最近删除的文档被排除在外。已删除的文档会在适当时自动合并。OpenSearch 偶尔会删除额外的文档以跟踪最近的分片操作。
`size_in_bytes` | Integer | 段使用的磁盘空间量，例如 `50kb`。 
`memory_in_bytes` | Integer | 保存在内存中以促进高效搜索操作的段数据量（以字节为单位），例如 `1264`。值 `-1` 表示 OpenSearch 无法计算此数字。 
`committed` | Boolean | 当为 `true` 时，段已同步到磁盘。同步到磁盘的段可以在硬重启后存活。如果为 `false`，则未提交的段数据也存储在事务日志中，以便在下次启动时可以重放更改。 
`search` | Boolean | 当为 `true` 时，段搜索已启用。当为 `false` 时，段可能已写入磁盘，需要刷新才能可搜索。
`version` | String | 用于写入段的 Lucene 版本。 
`compound` | Boolean | 当为 `true` 时，表示 Lucene 将所有段文件合并为一个文件，以节省文件描述符。
`attributes` | Object | 显示是否启用了高压缩。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:monitor/segments`。
