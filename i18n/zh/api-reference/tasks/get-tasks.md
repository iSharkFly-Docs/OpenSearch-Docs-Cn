---
layout: default
title: Get task
parent: Tasks APIs
nav_order: 20
---

# 获取任务 API
**引入版本 1.0**
{: .label .label-purple }

获取任务 API 返回单个一般 OpenSearch 任务（例如搜索、重新索引或批量操作）的详细信息。

此 API 与[获取 ML 任务 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/tasks-apis/get-task/) 不同，后者跟踪机器学习任务并具有不同的响应格式。
{: .important }

<!-- spec_insert_start
api: tasks.get
component: endpoints
-->
## 端点
```json
GET /_tasks/{task_id}
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: tasks.get
component: path_parameters
-->
## 路径参数

下表列出了可用的路径参数。

| 参数 | 必需 | 数据类型 | 描述 |
| :--- | :--- | :--- | :--- |
| `task_id` | **必需** | String | 任务 ID。 |

<!-- spec_insert_end -->

<!-- spec_insert_start
api: tasks.get
component: query_parameters
-->
## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 | 默认值 |
| :--- | :--- | :--- | :--- |
| `timeout` | String | 等待响应的时间。 | `30s` |
| `wait_for_completion` | Boolean | 等待匹配的任务完成。当为 `true` 时，请求将被阻塞，直到任务完成。 | `false` |

<!-- spec_insert_end -->

API 返回当前正在运行的任务的信息。任务完成后，仅当任务结果存储在 `.tasks` 索引中时，API 才会返回其信息。OpenSearch 仅为使用 `wait_for_completion=false` 启动的操作存储任务结果。对于已完成但未存储其结果的任务，API 会返回错误。

## 示例请求

要获取任务 ID，请使用 `wait_for_completion=false` 启动长时间运行的操作，例如重新索引或按查询更新。以下请求启动限流重新索引操作：

```json
POST /_reindex?wait_for_completion=false&requests_per_second=50
{
  "source": {
    "index": "my-source-index"
  },
  "dest": {
    "index": "my-dest-index"
  }
}
```
{% include copy-curl.html %}

响应包含任务 ID：

```json
{
  "task": "6It0uQ1AR06IDC4nMstPQw:1822891"
}
```

或者，使用[列出任务 API]({{site.url}}{{site.baseurl}}/api-reference/tasks/list-tasks/) 查找正在运行的任务的 ID，例如 `GET /_tasks?actions=*reindex`。

以下请求返回有关该任务的信息：

```json
GET /_tasks/<task_id>
```
{% include copy-curl.html %}

## 示例响应

当任务正在运行时，响应包含 `"completed": false` 和当前任务状态：

```json
{
  "completed": false,
  "task": {
    "node": "6It0uQ1AR06IDC4nMstPQw",
    "id": 1822891,
    "type": "transport",
    "action": "indices:data/write/reindex",
    "status": {
      "total": 2000,
      "updated": 0,
      "created": 1000,
      "deleted": 0,
      "batches": 1,
      "version_conflicts": 0,
      "noops": 0,
      "retries": {
        "bulk": 0,
        "search": 0
      },
      "throttled_millis": 0,
      "requests_per_second": 50.0,
      "throttled_until_millis": 16963
    },
    "description": "reindex from [my-source-index] to [my-dest-index]",
    "start_time_in_millis": 1792185761839,
    "running_time_in_nanos": 3241833543,
    "cancellable": true,
    "cancelled": false,
    "headers": {},
    "resource_stats": {
      "average": {
        "cpu_time_in_nanos": 0,
        "memory_in_bytes": 0
      },
      "total": {
        "cpu_time_in_nanos": 0,
        "memory_in_bytes": 0
      },
      "min": {
        "cpu_time_in_nanos": 0,
        "memory_in_bytes": 0
      },
      "max": {
        "cpu_time_in_nanos": 0,
        "memory_in_bytes": 0
      },
      "thread_info": {
        "thread_executions": 0,
        "active_threads": 0
      }
    }
  }
}
```

任务完成后，响应包含 `"completed": true` 和 `response` 对象中操作的存储结果：

<details markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta}

```json
{
  "completed": true,
  "task": {
    "node": "6It0uQ1AR06IDC4nMstPQw",
    "id": 1822891,
    "type": "transport",
    "action": "indices:data/write/reindex",
    "status": {
      "total": 2000,
      "updated": 0,
      "created": 2000,
      "deleted": 0,
      "batches": 2,
      "version_conflicts": 0,
      "noops": 0,
      "retries": {
        "bulk": 0,
        "search": 0
      },
      "throttled_millis": 39999,
      "requests_per_second": 50.0,
      "throttled_until_millis": 0
    },
    "description": "reindex from [my-source-index] to [my-dest-index]",
    "start_time_in_millis": 1792185761839,
    "running_time_in_nanos": 40289441643,
    "cancellable": true,
    "cancelled": false,
    "headers": {}
  },
  "response": {
    "took": 40286,
    "timed_out": false,
    "total": 2000,
    "updated": 0,
    "created": 2000,
    "deleted": 0,
    "batches": 2,
    "version_conflicts": 0,
    "noops": 0,
    "retries": {
      "bulk": 0,
      "search": 0
    },
    "throttled": "39.9s",
    "throttled_millis": 39999,
    "requests_per_second": 50.0,
    "throttled_until": "0s",
    "throttled_until_millis": 0,
    "failures": []
  }
}
```
</details>

## 响应体字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `completed` | Boolean | 任务是否已完成。 |
| `task` | Object | 有关任务的信息。请参阅 [`task` 对象](#the-task-object)。 |
| `response` | Object | 操作的结果。仅对已完成或已取消且其结果已存储的任务返回。对象内容取决于操作。例如，重新索引任务返回与[重新索引 API]({{site.url}}{{site.baseurl}}/api-reference/document-apis/reindex/) 响应相同的字段。对于已取消的任务，该对象还包含一个 `canceled` 字段，指定取消的原因。 |
| `error` | Object | 导致任务失败的错误。仅对失败且其结果已存储的任务返回。 |

### `task` 对象

`task` 对象包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `node` | String | 运行任务的节点的 ID。 |
| `id` | Integer | 节点上的任务 ID。完整任务 ID 的格式为 `<node>:<id>`。 |
| `type` | String | 任务类型，例如 `transport`。 |
| `action` | String | 任务执行的操作，例如 `indices:data/write/reindex`。 |
| `status` | Object | 任务的当前状态。对象内容取决于操作。例如，重新索引任务报告已处理的文档数和限流信息。并非所有操作都返回。 |
| `description` | String | 任务的描述，例如重新索引操作的源索引和目标索引。 |
| `start_time_in_millis` | Long | 任务开始的时间，以自纪元以来的毫秒数表示。 |
| `running_time_in_nanos` | Long | 任务已运行的时间，以纳秒为单位。 |
| `cancellable` | Boolean | 任务是否可以取消。 |
| `cancelled` | Boolean | 任务是否已被取消。 |
| `cancellation_time_millis` | Long | 任务被取消的时间，以自纪元以来的毫秒数表示。仅对已取消的任务返回。 |
| `parent_task_id` | String | 父任务的 ID。仅对子任务返回，例如切片重新索引操作的切片。 |
| `headers` | Object | 启动任务的请求的跟踪请求标头，例如 `X-Opaque-Id`。不包括其他请求标头。 |
| `resource_stats` | Object | 任务的资源使用统计信息。仅对支持资源跟踪的正在运行的任务返回。请参阅 [`resource_stats` 对象](#the-resource_stats-object)。 |

### `resource_stats` 对象

`resource_stats` 对象仅对支持资源跟踪的任务更新。这些统计信息是基于已调度的线程执行计算的，包括已完成任务工作的线程和当前正在处理任务的线程。由于同一线程可能被多次调度来处理同一任务，因此将给定线程被调度来处理给定任务的每个实例视为单个线程执行。

`resource_stats` 对象包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `average` | Object | 所有已调度线程执行的平均资源使用量。 |
| `total` | Object | 所有已调度线程执行的总资源使用量。 |
| `min` | Object | 所有已调度线程执行的最小资源使用量。 |
| `max` | Object | 所有已调度线程执行的最大资源使用量。 |
| `thread_info` | Object | 与线程计数相关的统计信息。 |

每个 `average`、`total`、`min` 和 `max` 对象包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `cpu_time_in_nanos` | Long | 使用的 CPU 时间，以纳秒为单位。 |
| `memory_in_bytes` | Long | 使用的内存量，以字节为单位。 |

`thread_info` 对象包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `thread_executions` | Integer | 已被调度来处理任务的线程数。 |
| `active_threads` | Integer | 当前正在处理任务的线程数。 |

## 所需权限

如果您使用 Security 插件，请确保您具有适当的权限：`cluster:monitor/tasks/get`。
