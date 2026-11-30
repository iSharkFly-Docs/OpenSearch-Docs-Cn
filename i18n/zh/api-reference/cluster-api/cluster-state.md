---
layout: default
title: 集群状态
nav_order: 55
parent: 集群 API
---

# Cluster State API
**1.0 版本引入**
{: .label .label-purple }

`/_cluster/state` API 检索集群的当前状态，包括元数据、路由表、节点和其他组件。此 API 主要用于监控、调试和内部目的。它提供了集群管理节点维护的集群状态各个部分的快照。

## 端点

```json
GET /_cluster/state
GET /_cluster/state/{metric}
GET /_cluster/state/{metric}/{target}
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数   | 数据类型         | 描述 |
| ----------- | ----------------- | ----------- |
| `metric` | String 或 List | 要包含在响应中的指标的逗号分隔列表。有关可用选项列表，请参阅[指标选项](#metric-options)。默认为 `_all`。 |
| `target` | String 或 List | 用于限制响应范围的索引名称、数据流和索引别名的逗号分隔列表。 |

## 指标选项

您可以使用 `metric` 路径参数限制 API 返回的信息。可用选项如下：

- `_all` _（默认）_：返回所有指标。
- `blocks`：包含有关索引级和全局块的信息。
- `metadata`：返回集群元数据，包括设置、索引映射和模板。
- `nodes`：返回有关集群中节点的信息。
- `routing_table`：提供所有分片的路由信息。
- `cluster_manager_node`：显示当前选定的集群管理节点的 ID。
- `version`：显示当前集群状态版本。

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数        | 数据类型 | 描述 |
| ---------------- | --------- | ----------- |
| `local` | Boolean | 如果为 `true`，则从本地节点而不是集群管理节点检索状态。默认为 `false`。 |
| `cluster_manager_timeout` | Time | 连接到集群管理节点的超时持续时间。默认为 `30s`。 |
| `flat_settings` | Boolean | 如果为 `true`，则以平面格式返回设置。默认为 `false`。 |
| `wait_for_metadata_version` | Integer | 等待直到元数据版本等于或大于此值后再响应。 |
| `wait_for_timeout` | Time | 指定使用 `wait_for_metadata_version` 时等待的时间。默认为 `30s`。 |
| `ignore_unavailable` | Boolean | 是否忽略缺失或关闭的索引。默认为 `false`。 |
| `expand_wildcards` | String | 指定通配符表达式可以匹配的索引类型。支持逗号分隔的值。<br> 有效值为：<br> - `all`：匹配任何索引，包括隐藏索引。<br> - `closed`：匹配关闭的非隐藏索引。<br> - `hidden`：匹配隐藏索引。必须与 `open`、`closed` 或两者结合使用。<br> - `none`：不接受通配符表达式。<br> - `open`：匹配打开的非隐藏索引。<br> 默认为 `open`。 |
| `allow_no_indices` | Boolean | 如果通配符表达式或索引别名未解析为任何索引，是否失败。默认为 `true`。 |



## 示例请求

检索完整的集群状态：

<!-- spec_insert_start
component: example_code
rest: GET /_cluster/state
-->
{% capture step1_rest %}
GET /_cluster/state
{% endcapture %}

{% capture step1_python %}

response = client.cluster.state()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

检索特定索引的元数据和路由表：

<!-- spec_insert_start
component: example_code
rest: GET /_cluster/state/metadata,routing_table/my-index
-->
{% capture step1_rest %}
GET /_cluster/state/metadata,routing_table/my-index
{% endcapture %}

{% capture step1_python %}


response = client.cluster.state(
  metric = "metadata,routing_table",
  index = "my-index"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

仅检索当前选定的集群管理节点：

<!-- spec_insert_start
component: example_code
rest: GET /_cluster/state/cluster_manager_node
-->
{% capture step1_rest %}
GET /_cluster/state/cluster_manager_node
{% endcapture %}

{% capture step1_python %}


response = client.cluster.state(
  metric = "cluster_manager_node"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 响应字段

下表列出了所有响应字段。

| 字段                  | 数据类型 | 描述                                                                       |
| ---------------------- | --------- | --------------------------------------------------------------------------------- |
| `cluster_name` | String | 集群的名称。                                                          |
| `cluster_uuid` | String | 集群的唯一标识符。                                                |
| `version` | Integer | 集群状态的当前版本。                                             |
| `state_uuid` | String | 此状态版本的唯一标识符。                                  |
| `master_node` | String | 与 `cluster_manager_node` 一样，为了向后兼容而保留。                                    |
| `cluster_manager_node` | String | 选定的集群管理节点的节点 ID。 |
| `blocks` | Object | 索引级块设置。                                                       |
| `metadata` | Object | 索引映射、设置和别名。                                            |
| `nodes` | Object | 集群中所有节点的详细信息。                                              |
| `routing_table` | Object | 每个索引的分片到节点的分配。                                               |
| `routing_nodes` | Object | 分配给每个节点的分片列表。                                            |
| `indices` | Object | 特定于索引的状态元数据。                                                    |

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:monitor/state`。
