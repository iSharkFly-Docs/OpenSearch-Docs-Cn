---
layout: default
title: 集群待处理任务
nav_order: 46
parent: 集群 API
has_children: false
---

# Cluster Pending Tasks API
**1.0 版本引入**
{: .label .label-purple }

`/_cluster/pending_tasks` API 返回尚未执行的集群级更改列表。这些待处理任务通常是排队的操作，例如创建索引、更新模板、分片分配更改和其他集群状态更新。

此 API 对于监控集群状态和诊断集群状态更新延迟非常有用，尤其是在任务积压或卡住时。

## 端点

```json
GET /_cluster/pending_tasks
```

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数        | 数据类型 | 描述                                                                                                             |
| ---------------- | --------- | ----------------------------------------------------------------------------------------------------------------------- |
| `local` | Boolean | 是否仅从本地节点返回信息，而不是从选定的集群管理节点返回。默认为 `false`。 |
| `cluster_manager_timeout` | Time | 指定连接到集群管理节点的超时时间。默认为 `30s`。                                     |

## 示例请求

以下请求返回当前待处理的集群状态更新任务列表：

<!-- spec_insert_start
component: example_code
rest: GET /_cluster/pending_tasks
-->
{% capture step1_rest %}
GET /_cluster/pending_tasks
{% endcapture %}

{% capture step1_python %}

response = client.cluster.pending_tasks()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 示例响应

```json
{
  "tasks": [
    {
      "insert_order": 1234,
      "priority": "HIGH",
      "source": "create-index [logs-2025.07.15]",
      "executing": false,
      "time_in_queue_millis": 28,
      "time_in_queue": "28ms"
    },
    {
      "insert_order": 1235,
      "priority": "URGENT",
      "source": "shard-started shard id [logs-2025.07.15][0]",
      "executing": true,
      "time_in_queue_millis": 3,
      "time_in_queue": "3ms"
    }
  ]
}
```

`_cluster/pending_tasks` API 通常返回一个空数组，因为任务通常处理得太快而无法包含在响应中。
{: .note}  

## 响应字段

下表列出了所有响应字段。

| 字段                           | 数据类型 | 描述                                                        |
| ------------------------------- | --------- | ------------------------------------------------------------------ |
| `tasks` | Array | 待处理的集群状态更新任务列表。                        |
| `tasks[n].insert_order` | Integer | 任务添加到队列中的顺序。                    |
| `tasks[n].priority` | String | 任务的优先级级别（例如，`HIGH`、`URGENT`）。               |
| `tasks[n].source` | String | 提交任务的操作的描述。              |
| `tasks[n].executing` | Boolean | 确认任务当前是否正在执行。                      |
| `tasks[n].time_in_queue_millis` | Integer | 任务在队列中等待的时间（以毫秒为单位）。 |
| `tasks[n].time_in_queue` | String | `time_in_queue_millis` 的人类可读版本。                  |

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:monitor/task`。
