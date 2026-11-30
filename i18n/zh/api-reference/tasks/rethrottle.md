---
layout: default
title: Rethrottle task
parent: Tasks APIs
nav_order: 50
---

# 重新限流任务 API
**引入版本 1.0**
{: .label .label-purple }

您可以使用以下 API 动态更改已经运行的 [`_reindex`]({{site.url}}{{site.baseurl}}/api-reference/document-apis/reindex/)、[`_update_by_query`]({{site.url}}{{site.baseurl}}/api-reference/document-apis/update-by-query/) 或 [`_delete_by_query`]({{site.url}}{{site.baseurl}}/api-reference/document-apis/delete-by-query/) 操作的 `requests_per_second`。

## 端点

```json
POST /_delete_by_query/{task_id}/_rethrottle
POST /_reindex/{task_id}/_rethrottle
POST /_update_by_query/{task_id}/_rethrottle
```

## 路径参数

参数 | 数据类型 | 描述
:--- | :--- | :---
`task_id` | String | 要重新限流的正在运行的任务的唯一标识符。

## 查询参数

参数 | 数据类型 | 描述
:--- | :--- | :---
`requests_per_second` | Float | 要应用于任务的新限流值。使用 `-1` 禁用限流。可选。

### 示例请求：重新限流正在运行的按查询删除任务

<!-- spec_insert_start
component: example_code
rest: POST /_delete_by_query/<YOUR_TASK_ID>/_rethrottle?requests_per_second=10
-->
{% capture step1_rest %}
POST /_delete_by_query/<YOUR_TASK_ID>/_rethrottle?requests_per_second=10
{% endcapture %}

{% capture step1_python %}


response = client.delete_by_query_rethrottle(
  task_id = "<YOUR_TASK_ID>",
  params = { "requests_per_second": "10" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->


### 示例请求：重新限流正在运行的重新索引任务

<!-- spec_insert_start
component: example_code
rest: POST /_reindex/<YOUR_TASK_ID>/_rethrottle?requests_per_second=20
-->
{% capture step1_rest %}
POST /_reindex/<YOUR_TASK_ID>/_rethrottle?requests_per_second=20
{% endcapture %}

{% capture step1_python %}


response = client.reindex_rethrottle(
  task_id = "<YOUR_TASK_ID>",
  params = { "requests_per_second": "20" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 示例请求：重新限流正在运行的按查询更新任务

<!-- spec_insert_start
component: example_code
rest: POST /_update_by_query/<YOUR_TASK_ID>/_rethrottle?requests_per_second=5
-->
{% capture step1_rest %}
POST /_update_by_query/<YOUR_TASK_ID>/_rethrottle?requests_per_second=5
{% endcapture %}

{% capture step1_python %}


response = client.update_by_query_rethrottle(
  task_id = "<YOUR_TASK_ID>",
  params = { "requests_per_second": "5" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

以下响应提供有关活动的 `update_by_query` 任务的详细信息：

```
{
  "nodes": {
    "bvv8SKpiRhOhF9_Bu8gZ7w": {
      "name": "opensearch-node1",
      "transport_address": "172.18.0.4:9300",
      "host": "172.18.0.4",
      "ip": "172.18.0.4:9300",
      "roles": [
        "cluster_manager",
        "data",
        "ingest",
        "remote_cluster_client"
      ],
      "attributes": {
        "shard_indexing_pressure_enabled": "true"
      },
      "tasks": {
        "bvv8SKpiRhOhF9_Bu8gZ7w:640": {
          "node": "bvv8SKpiRhOhF9_Bu8gZ7w",
          "id": 640,
          "type": "transport",
          "action": "indices:data/write/update/byquery",
          "status": {
            "total": 4785,
            "updated": 1000,
            "created": 0,
            "deleted": 0,
            "batches": 1,
            "version_conflicts": 0,
            "noops": 0,
            "retries": {
              "bulk": 0,
              "search": 0
            },
            "throttled_millis": 0,
            "requests_per_second": 50,
            "throttled_until_millis": 2146
          },
          "description": "update-by-query [test-rethrottle] updated with Script{type=inline, lang='painless', idOrCode='ctx._source.new_field = 'updated'', options={}, params={}}",
          "start_time_in_millis": 1751310547697,
          "running_time_in_nanos": 9567425129,
          "cancellable": true,
          "cancelled": false,
          "headers": {
            "X-Opaque-Id": "1b911516-44cd-4920-8c1e-79368ea7cdfd"
          },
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
    }
  }
}
```

## 响应体字段

响应提供有关重新限流操作的详细任务和节点级别信息。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `nodes` | Object | 节点 ID 到每个节点上任务详细信息的映射。 |
| `nodes.<node_id>.name` | String | 运行任务的节点的名称。 |
| `nodes.<node_id>.transport_address` | String | 节点的传输地址。 |
| `nodes.<node_id>.host` | String | 主机 IP 地址。 |
| `nodes.<node_id>.ip` | String | IP 地址和端口。 |
| `nodes.<node_id>.roles` | Array | 分配给节点的角色。 |
| `nodes.<node_id>.attributes` | Object | 节点级别的属性。 |
| `nodes.<node_id>.tasks` | Object | 任务 ID 到每个任务详细信息的映射。 |
| `nodes.<node_id>.tasks.<task_id>.type` | String | 任务类型，例如 `transport`。 |
| `nodes.<node_id>.tasks.<task_id>.action` | String | 正在执行的特定操作（例如，`reindex`）。 |
| `nodes.<node_id>.tasks.<task_id>.status` | Object | 任务的当前状态。 |
| `nodes.<node_id>.tasks.<task_id>.status.total` | Integer | 要处理的文档总数。 |
| `nodes.<node_id>.tasks.<task_id>.status.created` | Integer | 创建的文档数。 |
| `nodes.<node_id>.tasks.<task_id>.status.updated` | Integer | 更新的文档数。 |
| `nodes.<node_id>.tasks.<task_id>.status.deleted` | Integer | 删除的文档数。 |
| `nodes.<node_id>.tasks.<task_id>.status.batches` | Integer | 已处理的批次数。 |
| `nodes.<node_id>.tasks.<task_id>.status.version_conflicts` | Integer | 版本冲突的数量。 |
| `nodes.<node_id>.tasks.<task_id>.status.noops` | Integer | 无操作更新的数量。 |
| `nodes.<node_id>.tasks.<task_id>.status.retries` | Object | 批量和搜索操作的重试统计信息。 |
| `nodes.<node_id>.tasks.<task_id>.status.requests_per_second` | Float | 当前每秒请求数的限流速率。 |
| `nodes.<node_id>.tasks.<task_id>.status.throttled_millis` | Integer | 任务被限流的时间（以毫秒为单位）。 |
| `nodes.<node_id>.tasks.<task_id>.status.throttled_until_millis` | Integer | 任务预计保持限流的时间（以毫秒为单位）。 |
| `nodes.<node_id>.tasks.<task_id>.description` | String | 任务的人类可读描述。 |
| `nodes.<node_id>.tasks.<task_id>.start_time_in_millis` | Integer | 任务开始时间（纪元毫秒）。 |
| `nodes.<node_id>.tasks.<task_id>.running_time_in_nanos` | Integer | 任务运行时间（纳秒）。 |
| `nodes.<node_id>.tasks.<task_id>.cancellable` | Boolean | 任务是否可以取消。 |
| `nodes.<node_id>.tasks.<task_id>.cancelled` | Boolean | 任务是否已被取消。 |
| `nodes.<node_id>.tasks.<task_id>.headers` | Object | 与任务关联的可选 HTTP 标头。 |
| `nodes.<node_id>.tasks.<task_id>.resource_stats` | Object | 有关资源使用的统计信息。 |
