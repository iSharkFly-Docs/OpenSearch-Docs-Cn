---
layout: default
title: 集群重新路由
nav_order: 47
parent: 集群 API
has_children: false
---

# 集群重新路由 API
**1.0 版本引入**
{: .label .label-purple }

`/_cluster/reroute` API 允许您手动控制集群内单个分片的分配。这包括移动、分配或取消分片分配。它通常用于高级场景，例如手动恢复或自定义负载均衡。

分片移动受集群分配决策器的约束。在生产环境中应用重新路由命令之前，请始终使用 `dry_run=true` 进行测试。使用 `explain=true` 参数可获得有关分配决策的详细见解，这有助于理解为什么特定的重新路由请求可能被允许或不被允许。如果由于先前的问题或集群不稳定导致分片分配失败，您可以使用 `retry_failed=true` 参数重新尝试分配。

有关分片分布和集群健康的更多信息，请参阅[集群健康]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-health/)和[集群分配说明]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-allocation/)。

## 端点

```json
POST /_cluster/reroute
```

## 查询参数

| 参数        | 数据类型 | 描述                                                                                        |
| ---------------- | --------- | -------------------------------------------------------------------------------------------------- |
| `dry_run` | Boolean | 如果为 `true`，则验证并模拟重新路由请求而不实际应用。默认为 `false`。    |
| `explain` | Boolean | 如果为 `true`，则返回命令被接受或拒绝原因的解释。默认为 `false`。 |
| `retry_failed` | Boolean | 如果为 `true`，则重试先前失败的分片分配。默认为 `false`。                |
| `metric` | String | 限制返回的元数据。请参阅[指标选项](#metric-options)以获取可用选项列表。默认为 `_all`。 |
| `cluster_manager_timeout` | Time | 连接到集群管理器节点的超时时间。默认为 `30s`。                              |
| `timeout` | Time | 整体请求超时时间。默认为 `30s`。                                                         |

### 指标选项

`metric` 参数过滤重新路由 API 返回的集群状态值。这对于减少响应大小或检查集群状态的特定部分很有用。此参数支持以下值：

- `_all` _（默认）_：返回所有可用的集群状态部分。
- `blocks`：包含有关集群中读写级别块的信息。
- `cluster_manager_node`：显示当前充当集群管理器的节点。
- `metadata`：返回索引设置、映射和别名。如果指定了特定索引，则仅返回它们的元数据。
- `nodes`：包含集群中所有节点及其元数据。
- `routing_table`：返回所有分片和副本的路由信息。
- `version`：显示集群状态版本号。

您可以在逗号分隔的列表中组合值，例如 `metric=metadata,nodes,routing_table`。

## 请求体字段

请求体中的 `commands` 数组定义要应用于分片分配的操作。它支持以下操作。

### 移动

`move` 命令将已启动的分片（主分片或副本）从一个节点移动到另一个节点。这可用于平衡负载或在维护前清空节点。分片必须处于 `STARTED` 状态。主分片和副本分片都可以使用此命令移动。

`move` 命令需要以下参数：

* `index`：索引的名称。
* `shard`：分片编号。
* `from_node`：要从中移动分片的节点名称。
* `to_node`：要将分片移动到的节点名称。

### 取消

`cancel` 命令取消分片的分配（包括恢复）。此命令通过取消现有分配并让系统重新初始化它们来强制重新同步。默认情况下可以取消副本分片分配，但取消主分片需要 `allow_primary=true` 以防止意外的数据中断。

`cancel` 命令需要以下参数：

* `index`：索引的名称。
* `shard`：分片编号。
* `node`：要在其上执行操作的节点名称或节点 ID。
* `allow_primary` _（可选）_：如果为 `true`，则允许取消主分片分配。默认为 `false`。

### 分配副本

`allocate_replica` 命令将未分配的副本分配给指定的节点。此操作遵循分配决策器。当自动分配失败时，使用此命令手动触发副本的分配。

`allocate_replica` 命令需要以下参数：

* `index`：索引的名称。
* `shard`：分片编号。
* `node`：要在其上执行操作的节点名称或节点 ID。

### 分配陈旧主分片

`allocate_stale_primary` 命令强制将主分片分配给持有陈旧副本的节点。

此命令应极其谨慎使用。它绕过安全检查，可能导致**数据丢失**，特别是如果另一个暂时离线的节点上存在更新的分片副本。如果该节点稍后重新加入集群，其数据将被删除或替换为被强制提升的陈旧副本。
{: .warning}

仅当没有最新副本可用且您无法恢复原始数据时才使用此命令。
{: .tip}

`allocate_stale_primary` 命令需要以下参数：

* `index`：索引的名称。
* `shard`：分片编号。
* `node`：要在其上执行操作的节点名称或节点 ID。
* `accept_data_loss`：必须设置为 `true`。

### 分配空主分片

`allocate_empty_primary` 命令强制将新的空主分片分配给节点。此操作初始化一个没有任何现有数据的新主分片。

分片的任何先前数据都将**永久丢失**。如果稍后具有该分片有效数据的节点重新加入集群，其副本将被擦除。此命令用于灾难恢复，当**不存在有效的分片副本**且无法从备份或快照恢复时使用。
{: .warning}

`allocate_empty_primary` 命令需要以下参数：

* `index`：索引的名称。
* `shard`：分片编号。
* `node`：要在其上执行操作的节点名称或节点 ID。
* `accept_data_loss`：必须设置为 `true`。

## 示例

以下是使用集群重新路由 API 的示例。

### 移动分片

创建一个示例索引：

```json
PUT /test-cluster-index
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1
  }
}
```
{% include copy-curl.html %}

运行以下重新路由命令，将索引 `test-cluster-index` 的分片 `0` 从节点 `node1` 移动到节点 `node2`：

<!-- spec_insert_start
component: example_code
rest: POST /_cluster/reroute
body: |
{
  "commands": [
    {
      "move": {
        "index": "test-cluster-index",
        "shard": 0,
        "from_node": "node1",
        "to_node": "node2"
      }
    }
  ]
}
-->
{% capture step1_rest %}
POST /_cluster/reroute
{
  "commands": [
    {
      "move": {
        "index": "test-cluster-index",
        "shard": 0,
        "from_node": "node1",
        "to_node": "node2"
      }
    }
  ]
}
{% endcapture %}

{% capture step1_python %}


response = client.cluster.reroute(
  body =   {
    "commands": [
      {
        "move": {
          "index": "test-cluster-index",
          "shard": 0,
          "from_node": "node1",
          "to_node": "node2"
        }
      }
    ]
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 模拟重新路由

要模拟重新路由而不执行它，请设置 `dry_run=true`：

<!-- spec_insert_start
component: example_code
rest: POST /_cluster/reroute?dry_run=true
body: |
{
  "commands": [
    {
      "move": {
        "index": "test-cluster-index",
        "shard": 0,
        "from_node": "node1",
        "to_node": "node2"
      }
    }
  ]
}
-->
{% capture step1_rest %}
POST /_cluster/reroute?dry_run=true
{
  "commands": [
    {
      "move": {
        "index": "test-cluster-index",
        "shard": 0,
        "from_node": "node1",
        "to_node": "node2"
      }
    }
  ]
}
{% endcapture %}

{% capture step1_python %}


response = client.cluster.reroute(
  params = { "dry_run": "true" },
  body =   {
    "commands": [
      {
        "move": {
          "index": "test-cluster-index",
          "shard": 0,
          "from_node": "node1",
          "to_node": "node2"
        }
      }
    ]
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 重试失败的分配

如果某些分片由于先前的问题而无法分配，您可以重新尝试分配：

<!-- spec_insert_start
component: example_code
rest: POST /_cluster/reroute?retry_failed=true
-->
{% capture step1_rest %}
POST /_cluster/reroute?retry_failed=true
{% endcapture %}

{% capture step1_python %}


response = client.cluster.reroute(
  params = { "retry_failed": "true" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 解释重新路由决策

要理解为什么重新路由命令被接受或拒绝，请添加 `explain=true`：

<!-- spec_insert_start
component: example_code
rest: POST /_cluster/reroute?explain=true
body: |
{
  "commands": [
    {
      "move": {
        "index": "test-cluster-index",
        "shard": 0,
        "from_node": "node1",
        "to_node": "node2"
      }
    }
  ]
}
-->
{% capture step1_rest %}
POST /_cluster/reroute?explain=true
{
  "commands": [
    {
      "move": {
        "index": "test-cluster-index",
        "shard": 0,
        "from_node": "node1",
        "to_node": "node2"
      }
    }
  ]
}
{% endcapture %}

{% capture step1_python %}


response = client.cluster.reroute(
  params = { "explain": "true" },
  body =   {
    "commands": [
      {
        "move": {
          "index": "test-cluster-index",
          "shard": 0,
          "from_node": "node1",
          "to_node": "node2"
        }
      }
    ]
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

这将返回一个 `decisions` 数组来解释结果：

```json
"decisions": [
        {
          "decider": "max_retry",
          "decision": "YES",
          "explanation": "shard has no previous failures"
        },
        {
          "decider": "replica_after_primary_active",
          "decision": "YES",
          "explanation": "shard is primary and can be allocated"
        },
        ...
        {
          "decider": "remote_store_migration",
          "decision": "YES",
          "explanation": "[none migration_direction]: primary shard copy can be relocated to a non-remote node for strict compatibility mode"
        }
      ]
```

## 响应体字段

响应包括集群状态元数据，如果使用了 `explain=true`，还可能包括 `decisions` 数组。

| 字段                        | 数据类型 | 描述                                                             |
| ---------------------------- | --------- | ----------------------------------------------------------------------- |
| `acknowledged` | Boolean | 说明重新路由请求是否被确认。                           |
| `state.cluster_uuid` | String | 集群的唯一标识符。                                       |
| `state.version` | Integer | 集群状态的版本。                                           |
| `state.state_uuid` | String | 此特定状态版本的 UUID。                                   |
| `state.master_node` | String | 与 `cluster_manager_node` 一样，这是为了向后兼容性而保留的。                                 |
| `state.cluster_manager_node` | String | 当选集群管理器节点的 ID。  |
| `state.blocks` | Object | 任何全局或索引级别的集群块。                               |
| `state.nodes` | Object | 集群节点的元数据，包括其名称和地址。                      |
| `state.routing_table` | Object | 每个索引的分片路由信息。                               |
| `state.routing_nodes` | Object | 按节点组织的分片分配。                                     |
| `commands` | List | 已处理的重新路由命令列表。                                   |
| `explanations` | List | 如果为 `explain=true`，则包含结果的详细解释。          |

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:admin/reroute`。
