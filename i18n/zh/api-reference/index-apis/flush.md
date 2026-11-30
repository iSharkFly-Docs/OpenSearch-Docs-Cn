---
layout: default
title: 刷新
parent: 索引操作
grand_parent: 索引 API
nav_order: 30
---

# 刷新 API

**引入版本 1.0**
{: .label .label-purple }

刷新 API 将所有内存中的操作存储到磁盘上的段中。刷新到索引段的操作在集群重启期间不再需要在事务日志中，因为这些操作现在存储在 Lucene 索引中。

OpenSearch 根据事务日志大小等条件在后台自动执行刷新，该条件由 `index.translog.flush_threshold_size` 设置控制。谨慎使用刷新 API，例如用于手动重启或释放内存。

有关刷新与事务日志、刷新和合并操作的关系的更多信息，请参阅 OpenSearch 概念中的[刷新]({{site.url}}{{site.baseurl}}/getting-started/concepts/#flush)。

## 端点

刷新 API 支持以下路径：

```json
GET /_flush
POST /_flush
GET /{index}/_flush
POST /{index}/_flush
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `<index>` | String | 应用操作的索引、数据流或索引别名的逗号分隔列表。支持通配符表达式（`*`）。使用 `_all` 或 `*` 指定集群中的所有索引和数据流。 |

## 查询参数

所有参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `allow_no_indices` | Boolean | 当为 `false` 时，如果任何通配符表达式或索引别名针对任何关闭或缺失的索引，则请求返回错误。默认为 `true`。 |
| `expand_wildcards` | String | 指定通配符表达式可以扩展到的索引类型。支持逗号分隔的值。有效值为：<br> - `all`：扩展到所有打开和关闭的索引，包括隐藏索引。<br> - `open`：扩展到打开的索引。<br> - `closed`：扩展到关闭的索引。<br> - `hidden`：在扩展时包括隐藏索引。必须与 `open`、`closed` 或两者结合使用。<br> - `none`：不接受通配符表达式。<br> 默认为 `open`。<br> 刷新 API 无法刷新关闭的索引。如果通配符表达式扩展到关闭的索引，则请求失败，除非 `ignore_unavailable` 为 `true`，在这种情况下会跳过关闭的索引。 |
| `force` | Boolean | 当为 `true` 时，即使索引内存中不存在更改，也强制进行刷新。如果为 `true`，则 `wait_if_ongoing` 也必须为 `true`；否则，请求将被拒绝。默认为 `false`。 |
| `ignore_unavailable` | Boolean | 当为 `true` 时，OpenSearch 忽略缺失或关闭的索引。如果为 `false`，当刷新操作遇到缺失或关闭的索引时，OpenSearch 返回错误。默认为 `false`。 |
| `wait_if_ongoing` | Boolean | 当为 `true` 时，如果正在进行另一个刷新，OpenSearch 会等待其完成，然后执行刷新。当为 `false` 时，如果另一个刷新已经在分片上运行，该分片会跳过刷新而不返回错误。默认为 `true`。 |

## 示例请求：刷新特定索引

以下示例刷新名为 `shakespeare` 的索引：

<!-- spec_insert_start
component: example_code
rest: POST /shakespeare/_flush
body: 
-->
{% capture step1_rest %}
POST /shakespeare/_flush

{% endcapture %}

{% capture step1_python %}


response = client.indices.flush(
  index = "shakespeare"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->


## 示例请求：刷新所有索引

以下示例刷新集群中的所有索引：

<!-- spec_insert_start
component: example_code
rest: POST /_flush
body: 
-->
{% capture step1_rest %}
POST /_flush

{% endcapture %}

{% capture step1_python %}

response = client.indices.flush()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

OpenSearch 响应刷新请求针对的分片副本数量（包括未分配的副本）、完成请求的分片副本数量以及失败的分片副本数量：

```json
{
  "_shards": {
    "total": 10,
    "successful": 10,
    "failed": 0
  }
}
```

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/flush` 和 `indices:admin/flush*`。
