---
layout: default
title: 集群健康
nav_order: 40
parent: 集群 API
has_children: false
redirect_from: 
 - /api-reference/cluster-health/
 - /opensearch/rest-api/cluster-health/
---

# 集群健康
**1.0 版本引入**
{: .label .label-purple }

最基本的集群健康请求返回集群健康状况的简单状态。OpenSearch 用三种颜色表示集群健康状况：绿色、黄色和红色。绿色状态表示所有主分片及其副本都已分配到节点。黄色状态表示所有主分片都已分配到节点，但某些副本未分配。红色状态表示至少有一个主分片未分配到任何节点。

要获取特定索引的状态，请提供索引名称。

## 示例

此请求等待 50 秒让集群达到黄色状态或更好：

```
GET _cluster/health?wait_for_status=yellow&timeout=50s
```
{% include copy-curl.html %}

如果集群健康在 50 秒内变为黄色或绿色，它会立即返回响应。否则，它会在超时后立即返回响应。

## 路径和 HTTP 方法

```
GET _cluster/health
GET _cluster/health/<index>
```

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
expand_wildcards | 枚举 | 将通配符表达式展开为具体索引。用逗号组合多个值。支持的值为 `all`、`open`、`closed`、`hidden` 和 `none`。默认为 `open`。
level | 枚举 | 返回的健康信息的详细级别。支持的值为 `cluster`、`indices`、`shards` 和 `awareness_attributes`。默认为 `cluster`。
awareness_attribute | 字符串 | 要返回集群健康的感知属性名称（例如，`zone`）。仅当 `level` 设置为 `awareness_attributes` 时适用。
local | 布尔值 | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认为 false。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。
timeout | 时间 | 等待响应的时间量。如果超时，请求失败。默认为 30 秒。
wait_for_active_shards | 字符串 | 等待指定数量的分片处于活动状态后再返回响应。`all` 表示所有分片。默认为 `0`。
wait_for_nodes | 字符串 | 等待 N 个节点。使用 `12` 进行精确匹配，使用 `>12` 和 `<12` 进行范围匹配。
wait_for_events | 枚举 | 等待直到所有具有给定优先级的当前排队事件被处理。支持的值为 `immediate`、`urgent`、`high`、`normal`、`low` 和 `languid`。
wait_for_no_relocating_shards | 布尔值 | 是否等待直到集群中没有正在重新定位的分片。默认为 false。
wait_for_no_initializing_shards | 布尔值 | 是否等待直到集群中没有正在初始化的分片。默认为 false。
wait_for_status | 枚举 | 等待直到集群健康达到指定状态或更好。支持的值为 `green`、`yellow` 和 `red`。
weights | JSON 对象 | 在 PUT 请求的请求正文中为属性分配权重。权重可以设置为任何比例，例如 2:3:5。在三个区域的 2:3:5 比例中，对于发送到集群的每 100 个请求，每个区域将以随机顺序接收 20、30 或 50 个搜索请求。当分配的权重为 `0` 时，该区域不会接收任何搜索流量。

#### 示例请求

以下示例请求检索集群中所有索引的集群健康状况：

```json
GET _cluster/health
```
{% include copy-curl.html %}

#### 示例响应

响应包含集群健康信息：

```json
{
  "cluster_name" : "opensearch-cluster",
  "status" : "green",
  "timed_out" : false,
  "number_of_nodes" : 2,
  "number_of_data_nodes" : 2,
  "discovered_master" : true,
  "active_primary_shards" : 6,
  "active_shards" : 12,
  "relocating_shards" : 0,
  "initializing_shards" : 0,
  "unassigned_shards" : 0,
  "delayed_unassigned_shards" : 0,
  "number_of_pending_tasks" : 0,
  "number_of_in_flight_fetch" : 0,
  "task_max_waiting_in_queue_millis" : 0,
  "active_shards_percent_as_number" : 100.0
}
```

## 响应字段

下表列出了所有响应字段。

|字段 |数据类型 |描述 |
|:---	|:---	|:---	|
|cluster_name | 字符串 | 集群的名称。 |
|status	| 字符串 | 集群健康状态，表示集群中分片分配的状态。可能是 `green`、`yellow` 或 `red`。 |
|number_of_nodes | 整数 | 集群中的节点数。 |
|number_of_data_nodes | 整数 | 集群中的数据节点数。 |
|discovered_cluster_manager | 布尔值 | 指定是否发现了集群管理器。 |
|active_primary_shards | 整数 | 活动主分片数。 |
|active_shards | 整数 | 活动分片总数，包括主分片和副本分片。 |
|relocating_shards | 整数 | 正在重新定位的分片数。 |
|initializing_shards | 整数 | 正在初始化的分片数。 |
|unassigned_shards | 整数 | 未分配的分片数。 |
|delayed_unassigned_shards | 整数 | 延迟未分配的分片数。 |
|number_of_pending_tasks | 整数 | 集群中待处理任务的数量。 |
|number_of_in_flight_fetch | 整数 | 未完成的获取操作数。 |
|task_max_waiting_in_queue_millis | 整数 | 所有等待执行的任务的最大等待时间，以毫秒为单位。 |
|active_shards_percent_as_number | 双精度 | 集群中活动分片的百分比。 |
|awareness_attributes | 对象 | 包含每个感知属性的集群健康信息。 |

## 按感知属性返回集群健康

要按感知属性（例如，区域或机架）检查集群健康，请在 `level` 查询参数中指定 `awareness_attributes`：

```json
GET _cluster/health?level=awareness_attributes
```
{% include copy-curl.html %}

响应包含按感知属性分区的集群健康指标：

```json
{
  "cluster_name": "runTask",
  "status": "green",
  "timed_out": false,
  "number_of_nodes": 3,
  "number_of_data_nodes": 3,
  "discovered_master": true,
  "discovered_cluster_manager": true,
  "active_primary_shards": 0,
  "active_shards": 0,
  "relocating_shards": 0,
  "initializing_shards": 0,
  "unassigned_shards": 0,
  "delayed_unassigned_shards": 0,
  "number_of_pending_tasks": 0,
  "number_of_in_flight_fetch": 0,
  "task_max_waiting_in_queue_millis": 0,
  "active_shards_percent_as_number": 100,
  "awareness_attributes": {
    "zone": {
      "zone-3": {
        "active_shards": 0,
        "initializing_shards": 0,
        "relocating_shards": 0,
        "unassigned_shards": 0,
        "data_nodes": 1,
        "weight": 1
      },
      "zone-1": {
        "active_shards": 0,
        "initializing_shards": 0,
        "relocating_shards": 0,
        "unassigned_shards": 0,
        "data_nodes": 1,
        "weight": 1
      },
      "zone-2": {
        "active_shards": 0,
        "initializing_shards": 0,
        "relocating_shards": 0,
        "unassigned_shards": 0,
        "data_nodes": 1,
        "weight": 1
      }
    },
    "rack": {
      "rack-3": {
        "active_shards": 0,
        "initializing_shards": 0,
        "relocating_shards": 0,
        "unassigned_shards": 0,
        "data_nodes": 1,
        "weight": 1
      },
      "rack-1": {
        "active_shards": 0,
        "initializing_shards": 0,
        "relocating_shards": 0,
        "unassigned_shards": 0,
        "data_nodes": 1,
        "weight": 1
      },
      "rack-2": {
        "active_shards": 0,
        "initializing_shards": 0,
        "relocating_shards": 0,
        "unassigned_shards": 0,
        "data_nodes": 1,
        "weight": 1
      }
    }
  }
}
```

如果你对特定的感知属性感兴趣，可以将感知属性的名称作为查询参数包含：

```json
GET _cluster/health?level=awareness_attributes&awareness_attribute=zone
```
{% include copy-curl.html %}

对于上述请求，OpenSearch 仅返回 `zone` 感知属性的集群健康信息。

只有在集群启动之前或集群启动之后但在任何索引请求之前为感知属性[启用副本计数强制执行]({{site.url}}{{site.baseurl}}/opensearch/cluster#replica-count-enforcement)和[配置强制感知]({{site.url}}{{site.baseurl}}/opensearch/cluster#forced-awareness)，未分配分片信息才会准确。如果在集群接收索引请求后启用副本强制执行，未分配分片信息可能不准确。如果你不配置副本计数强制执行和强制感知，`unassigned_shards` 字段将包含 -1。
{: .warning}

## 所需权限

如果你使用安全插件，请确保你有适当的权限：
`cluster:monitor/health`。
