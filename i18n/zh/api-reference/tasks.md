---
layout: default
title: 任务
nav_order: 85
redirect_from:
 - /opensearch/rest-api/tasks/
---

# 任务
**1.0 版本引入**
{: .label .label-purple }

任务是你在集群中运行的任何操作。例如，在你的书籍数据集中搜索标题或作者名就是一个任务。当你运行 OpenSearch 时，会自动创建一个任务来监控集群的健康状况和性能。有关集群中当前执行的所有任务的更多信息，你可以使用 `tasks` API 操作。

以下请求返回有关所有任务的信息：

```
GET _tasks
```
{% include copy-curl.html %}

通过包含任务 ID，你可以获取特定任务的信息。请注意，任务 ID 由节点的标识字符串和任务的数字 ID 组成。例如，如果你的节点的标识字符串是 `nodestring`，任务的数字 ID 是 `1234`，那么你的任务 ID 是 `nodestring:1234`。你可以通过运行 `tasks` 操作来找到此信息：

```
GET _tasks/<task_id>
```
{% include copy-curl.html %}

请注意，如果任务已完成运行，它不会作为请求的一部分返回。对于需要更长时间才能完成的任务示例，你可以在较大的文档上运行 [`_reindex`]({{site.url}}{{site.baseurl}}/opensearch/reindex-data) API 操作，然后运行 `tasks`。

#### 示例响应
```json
{
  "nodes": {
    "Mgqdm0r9SEGClWxp_RbnaQ": {
      "name": "opensearch-node1",
      "transport_address": "172.18.0.3:9300",
      "host": "172.18.0.3",
      "ip": "172.18.0.3:9300",
      "roles": [
        "data",
        "ingest",
        "master",
        "remote_cluster_client"
      ],
      "tasks": {
        "Mgqdm0r9SEGClWxp_RbnaQ:17416": {
          "node": "Mgqdm0r9SEGClWxp_RbnaQ",
          "id": 17416,
          "type": "transport",
          "action": "cluster:monitor/tasks/lists",
          "start_time_in_millis": 1613599752458,
          "running_time_in_nanos": 994000,
          "cancellable": false,
          "headers": {}
          }
        },
        "Mgqdm0r9SEGClWxp_RbnaQ:17413": {
          "node": "Mgqdm0r9SEGClWxp_RbnaQ",
          "id": 17413,
          "type": "transport",
          "action": "indices:data/write/bulk",
          "start_time_in_millis": 1613599752286,
          "running_time_in_nanos": 172846500,
          "cancellable": false,
          "parent_task_id": "Mgqdm0r9SEGClWxp_RbnaQ:17366",
          "headers": {}
        },
        "Mgqdm0r9SEGClWxp_RbnaQ:17366": {
          "node": "Mgqdm0r9SEGClWxp_RbnaQ",
          "id": 17366,
          "type": "transport",
          "action": "indices:data/write/reindex",
          "start_time_in_millis": 1613599750929,
          "running_time_in_nanos": 1529733100,
          "cancellable": true,
          "headers": {}
        }
      }
    }
  }
}
```

你还可以在查询中使用以下参数。

参数 | 数据类型 | 描述 |
:--- | :--- | :---
`nodes` | 列表 | 逗号分隔的节点 ID 或名称列表，用于限制返回的信息。使用 `_local` 返回你正在连接的节点的信息，指定节点名称以获取特定节点的信息，或保持参数为空以获取所有节点的信息。
`actions` | 列表 | 应返回的操作的逗号分隔列表。保持为空以返回所有操作。
`detailed` | 布尔值 | 返回详细的任务信息。（默认：false）
`parent_task_id` | 字符串 | 返回具有指定父任务 ID（node_id:task_number）的任务。保持为空或设置为 -1 以返回所有任务。
`wait_for_completion` | 布尔值 | 等待匹配的任务完成。（默认：false）
`group_by` | 枚举 | 按父/子关系或节点对任务进行分组。（默认：nodes）
`timeout` | 时间 | 显式操作超时。（默认：30 秒）
`cluster_manager_timeout` | 时间 | 等待连接到主节点的时间。（默认：30 秒）

例如，此请求返回当前在名为 `opensearch-node1` 的节点上运行的任务：

#### 示例请求

```json
GET /_tasks?nodes=opensearch-node1
```
{% include copy-curl.html %}

#### 示例响应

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

以下请求返回有关活动搜索任务的详细信息：

#### 示例请求

```bash
curl -XGET "localhost:9200/_tasks?actions=*search&detailed
```
{% include copy.html %}

#### 示例响应

```json
{
  "nodes" : {
    "CRqNwnEeRXOjeTSYYktw-A" : {
      "name" : "runTask-0",
      "transport_address" : "127.0.0.1:9300",
      "host" : "127.0.0.1",
      "ip" : "127.0.0.1:9300",
      "roles" : [
        "cluster_manager",
        "data",
        "ingest",
        "remote_cluster_client"
      ],
      "attributes" : {
        "testattr" : "test",
        "shard_indexing_pressure_enabled" : "true"
      },
      "tasks" : {
        "CRqNwnEeRXOjeTSYYktw-A:677" : {
          "node" : "CRqNwnEeRXOjeTSYYktw-A",
          "id" : 677,
          "type" : "transport",
          "action" : "indices:data/read/search",
          "description" : "indices[], search_type[QUERY_THEN_FETCH], source[{\"query\":{\"query_string\":<QUERY_STRING>}}]",
          "start_time_in_millis" : 1660106254525,
          "running_time_in_nanos" : 1354236,
          "cancellable" : true,
          "cancelled" : false,
          "headers" : { },
          "resource_stats" : {
            "average" : {
              "cpu_time_in_nanos" : 0,
              "memory_in_bytes" : 0
            },
            "total" : {
              "cpu_time_in_nanos" : 0,
              "memory_in_bytes" : 0
            },
            "min" : {
              "cpu_time_in_nanos" : 0,
              "memory_in_bytes" : 0
            },
            "max" : {
              "cpu_time_in_nanos" : 0,
              "memory_in_bytes" : 0
            },
            "thread_info" : {
              "thread_executions" : 0,
              "active_threads" : 0
            }
          }
        }
      }
    }
  }
}

```

### `resource_stats` 对象

`resource_stats` 对象仅针对支持资源跟踪的任务进行更新。这些统计信息基于已调度的线程执行计算，包括已完成任务工作的线程和当前正在处理任务的线程。由于同一线程可能被多次调度来处理同一任务，因此给定线程被调度来处理给定任务的每个实例都被视为单个线程执行。

下表列出了 `resource_stats` 对象中的所有响应字段。

响应字段 | 描述 |
:--- | :--- |
`average` | 所有已调度线程执行的平均资源使用量。 |
`total` | 所有已调度线程执行的资源使用量总和。 |
`min` | 所有已调度线程执行的最小资源使用量。 |
`max` | 所有已调度线程执行的最大资源使用量。 |
`thread_info` | 与线程计数相关的统计信息。|
`thread_info.active_threads` | 当前正在处理任务的线程数。 |
`thread_info.thread_executions` | 已调度来处理任务的线程数。 |

## 任务取消

获取任务列表后，你可以使用以下请求取消所有可取消的任务：

```
POST _tasks/_cancel
```
{% include copy-curl.html %}

请注意，并非所有任务都是可取消的。要查看任务是否可取消，请参阅 `tasks` API 请求响应中的 `cancellable` 字段。

你还可以通过包含特定任务 ID 来取消任务。

```
POST _tasks/<task_id>/_cancel
```
{% include copy-curl.html %}

`cancel` 操作支持与 `tasks` 操作相同的参数。以下示例显示如何取消多个节点上的所有可取消任务。

```
POST _tasks/_cancel?nodes=opensearch-node1,opensearch-node2
```
{% include copy-curl.html %}

## 将标头附加到任务

为了将请求与任务关联以便更好地跟踪，你可以在 `curl` 命令的 HTTPS 请求读取器中提供 `X-Opaque-Id:<ID_number>` 标头。API 将在返回的结果中附加指定的标头。

用法：

```bash
curl -i -H "X-Opaque-Id: 111111" "https://localhost:9200/_tasks" -u 'admin:<custom-admin-password>' --insecure
```
{% include copy.html %}

`_tasks` 操作返回以下结果。

```json
HTTP/1.1 200 OK
X-Opaque-Id: 111111
content-type: application/json; charset=UTF-8
content-length: 768

{
  "nodes": {
    "Mgqdm0r9SEGClWxp_RbnaQ": {
      "name": "opensearch-node1",
      "transport_address": "172.18.0.4:9300",
      "host": "172.18.0.4",
      "ip": "172.18.0.4:9300",
      "roles": [
        "data",
        "ingest",
        "master",
        "remote_cluster_client"
      ],
      "tasks": {
        "Mgqdm0r9SEGClWxp_RbnaQ:30072": {
          "node": "Mgqdm0r9SEGClWxp_RbnaQ",
          "id": 30072,
          "type": "direct",
          "action": "cluster:monitor/tasks/lists[n]",
          "start_time_in_millis": 1613166701725,
          "running_time_in_nanos": 245400,
          "cancellable": false,
          "parent_task_id": "Mgqdm0r9SEGClWxp_RbnaQ:30071",
          "headers": {
            "X-Opaque-Id": "111111"
          }
        },
        "Mgqdm0r9SEGClWxp_RbnaQ:30071": {
          "node": "Mgqdm0r9SEGClWxp_RbnaQ",
          "id": 30071,
          "type": "transport",
          "action": "cluster:monitor/tasks/lists",
          "start_time_in_millis": 1613166701725,
          "running_time_in_nanos": 658200,
          "cancellable": false,
          "headers": {
            "X-Opaque-Id": "111111"
          }
        }
      }
    }
  }
}
```
此操作支持与 `tasks` 操作相同的参数。以下示例显示如何将 `X-Opaque-Id` 与特定任务关联：

```bash
curl -i -H "X-Opaque-Id: 123456" "https://localhost:9200/_tasks?nodes=opensearch-node1" -u 'admin:<custom-admin-password>' --insecure
```
{% include copy.html %}
