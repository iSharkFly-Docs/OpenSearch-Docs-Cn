---
layout: default
title: Cancel tasks
parent: Tasks APIs
nav_order: 40
---

# 取消任务 API
**引入版本 1.0**
{: .label .label-purple }

取消任务 API 用于取消任务，停止其在集群中运行。并非所有任务都可以取消。要确定任务是否可取消，请检查取消任务 API 响应中的 `cancellable` 字段。


<!-- spec_insert_start
api: tasks.cancel
component: endpoints
-->
## 端点
```json
POST /_tasks/_cancel
POST /_tasks/{task_id}/_cancel
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: tasks.cancel
component: path_parameters
-->
## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `task_id` | String | 任务 ID。 |

<!-- spec_insert_end -->

<!-- spec_insert_start
api: tasks.cancel
component: query_parameters
-->
## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `actions` | List or String | 应返回的以逗号分隔的操作列表。保持为空以返回所有操作。 |
| `nodes` | List | 用于限制返回信息的以逗号分隔的节点 ID 或名称列表。使用 `_local` 返回您正在连接的节点的信息，指定节点名称以获取特定节点的信息，或保持参数为空以获取所有节点的信息。 |
| `parent_task_id` | String | 返回具有指定父任务 ID（`node_id:task_number`）的任务。保持为空或设置为 -1 以返回所有任务。 |
| `wait_for_completion` | Boolean | 等待匹配的任务完成。当为 `true` 时，请求将被阻塞，直到任务完成。_（默认值：`false`）_ |

<!-- spec_insert_end -->

## 示例请求

以下请求取消当前在 `opensearch-node1` 和 `opensearch-node2` 上运行的任何任务：

<!-- spec_insert_start
component: example_code
rest: POST /_tasks/_cancel?nodes=opensearch-node1,opensearch-node2
-->
{% capture step1_rest %}
POST /_tasks/_cancel?nodes=opensearch-node1,opensearch-node2
{% endcapture %}

{% capture step1_python %}


response = client.tasks.cancel(
  params = { "nodes": "opensearch-node1,opensearch-node2" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

以下响应显示批量写入和更新任务已取消，没有节点失败，并提供有关已取消任务的其他信息：

```json
{
  "node_failures": [],
  "nodes": {
    "JzrCxdtFTCO_RaINw8ckNA": {
      "name": "opensearch-node1",
      "transport_address": "127.0.0.1:9300",
      "host": "127.0.0.1",
      "ip": "127.0.0.1:9300",
      "roles": [
        "data",
        "ingest",
        "cluster_manager",
        "remote_cluster_client"
      ],
      "attributes": {},
      "tasks": {
        "JzrCxdtFTCO_RaINw8ckNA:54": {
          "node": "JzrCxdtFTCO_RaINw8ckNA",
          "id": 54,
          "type": "transport",
          "action": "indices:data/write/bulk",
          "status": "cancelled",
          "description": "bulk request to [test_index]",
          "start_time_in_millis": 1625145678901,
          "running_time_in_nanos": 2345678,
          "cancellable": true,
          "cancelled": true
        }
      }
    },
    "K8iyDdtGQCO_SbJNw9dkMB": {
      "name": "opensearch-node2",
      "transport_address": "127.0.0.1:9301",
      "host": "127.0.0.1",
      "ip": "127.0.0.1:9301",
      "roles": [
        "data",
        "ingest",
        "master",
        "remote_cluster_client"
      ],
      "attributes": {},
      "tasks": {
        "K8iyDdtGQCO_SbJNw9dkMB:78": {
          "node": "K8iyDdtGQCO_SbJNw9dkMB",
          "id": 78,
          "type": "transport",
          "action": "indices:data/write/update",
          "status": "cancelled",
          "description": "updating document in [another_index]",
          "start_time_in_millis": 1625145679012,
          "running_time_in_nanos": 1234567,
          "cancellable": true,
          "cancelled": true
        }
      }
    }
  }
}
```

## 所需权限

如果您使用 Security 插件，请确保您具有适当的权限：`cluster:admin/tasks/cancel`。
