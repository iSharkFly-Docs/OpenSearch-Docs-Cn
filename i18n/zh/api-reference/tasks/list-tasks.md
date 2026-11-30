---
layout: default
title: List tasks
parent: Tasks APIs
nav_order: 10
---

# 列出任务 API
**引入版本 1.0**
{: .label .label-purple }

列出任务 API 返回集群中正在运行的任务列表。

<!-- spec_insert_start
api: tasks.list
component: endpoints
-->
## 端点
```json
GET /_tasks
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: tasks.list
component: query_parameters
-->
## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 | 默认值 |
| :--- | :--- | :--- | :--- |
| `actions` | List or String | 应返回的以逗号分隔的操作列表。保持为空以返回所有操作。 | 无 |
| `detailed` | Boolean | 当为 `true` 时，响应包含有关分片恢复的详细信息。 | `false` |
| `group_by` | String | 按父/子关系或节点对任务进行分组。<br>有效值为：`nodes`、`none` 和 `parents`。 | `nodes` |
| `nodes` | List | 用于限制返回信息的以逗号分隔的节点 ID 或名称列表。使用 `_local` 返回您正在连接的节点的信息，指定节点名称以获取特定节点的信息，或保持参数为空以获取所有节点的信息。 | 无 |
| `parent_task_id` | String | 返回具有指定父任务 ID（`node_id:task_number`）的任务。保持为空或设置为 -1 以返回所有任务。 | 无 |
| `timeout` | String | 等待响应的时间。 | 无 |
| `wait_for_completion` | Boolean | 等待匹配的任务完成。当为 `true` 时，请求将被阻塞，直到任务完成。 | `false` |

<!-- spec_insert_end -->

## 示例请求

以下请求返回当前在名为 `opensearch-node1` 的节点上运行的任务：

<!-- spec_insert_start
component: example_code
rest: GET /_tasks?nodes=opensearch-node1
-->
{% capture step1_rest %}
GET /_tasks?nodes=opensearch-node1
{% endcapture %}

{% capture step1_python %}


response = client.tasks.list(
  params = { "nodes": "opensearch-node1" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

以下响应提供有关正在运行的任务的信息：

```json
{
  "nodes": {
    "Mgqdm0r9SEGClWxp_RbnaQ": {
      "name": "opensearch-node1",
      "transport_address": "sample_address",
      "host": "sample_host",
      "ip": "sample_ip",
      "roles": [
        "data",
        "ingest",
        "master",
        "remote_cluster_client"
      ],
      "tasks": {
        "Mgqdm0r9SEGClWxp_RbnaQ:24578": {
          "node": "Mgqdm0r9SEGClWxp_RbnaQ",
          "id": 24578,
          "type": "transport",
          "action": "cluster:monitor/tasks/lists",
          "start_time_in_millis": 1611612517044,
          "running_time_in_nanos": 638700,
          "cancellable": false,
          "headers": {}
        },
        "Mgqdm0r9SEGClWxp_RbnaQ:24579": {
          "node": "Mgqdm0r9SEGClWxp_RbnaQ",
          "id": 24579,
          "type": "direct",
          "action": "cluster:monitor/tasks/lists[n]",
          "start_time_in_millis": 1611612517044,
          "running_time_in_nanos": 222200,
          "cancellable": false,
          "parent_task_id": "Mgqdm0r9SEGClWxp_RbnaQ:24578",
          "headers": {}
        }
      }
    }
  }
}
```

### `resource_stats` 对象

`resource_stats` 对象仅对支持资源跟踪的任务更新。这些统计信息是基于已调度的线程执行计算的，包括已完成任务工作的线程和当前正在处理任务的线程。由于同一线程可能被多次调度来处理同一任务，因此将给定线程被调度来处理给定任务的每个实例视为单个线程执行。

下表列出了 `resource_stats` 对象中的所有响应字段。

响应字段 | 描述 |
:--- | :--- |
`average` | 所有已调度线程执行的平均资源使用量。 |
`total` | 所有已调度线程执行的总资源使用量。 |
`min` | 所有已调度线程执行的最小资源使用量。 |
`max` | 所有已调度线程执行的最大资源使用量。 |
`thread_info` | 与线程计数相关的统计信息。|
`thread_info.active_threads` | 当前正在处理任务的线程数。 |
`thread_info.thread_executions` | 已被调度来处理任务的线程数。 |

## 所需权限

如果您使用 Security 插件，请确保您具有适当的权限：`cluster:monitor/tasks/list`。
