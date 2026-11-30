---
layout: default
title: 索引恢复
parent: 索引操作
grand_parent: 索引 API
nav_order: 50
---

# 索引恢复 API
**引入版本 1.0**
{: .label .label-purple }

恢复 API 提供关于一个或多个索引的任何已完成或正在进行的分片恢复的信息。如果列出了数据流，API 将返回关于该数据流的后备索引的信息。

分片恢复涉及创建分片副本以从快照恢复主分片或同步副本分片。分片恢复过程完成后，恢复的分片可用于搜索和索引操作。

分片恢复在以下场景中自动发生：

- 节点启动，称为本地存储恢复
- 主分片的复制
- 将分片重新定位到同一集群内的不同节点
- 恢复快照
- 克隆、收缩或拆分操作

恢复 API 仅报告当前存储在集群中的分片副本的已完成恢复。它仅报告每个分片副本的最近恢复，不包括关于以前恢复的历史信息或关于不再存在的分片副本的恢复信息。因此，如果分片副本完成恢复后随后被重新定位到不同的节点，则原始恢复的信息不会显示在恢复 API 中。


## 端点

```json
GET /_recovery
GET /{index}/_recovery/
```

## 路径参数

参数 | 数据类型 | 描述 
:--- | :--- 
`index` |  String | 应用操作的索引、数据流或索引别名的逗号分隔列表。支持通配符表达式（`*`）。使用 `_all` 或 `*` 指定集群中的所有索引和数据流。 |


## 查询参数

以下所有查询参数都是可选的。

参数 | 数据类型 | 描述 
:--- | :--- | :---  
`active_only` | Boolean | 当为 `true` 时，响应仅包括活动分片恢复。默认为 `false`。
`detailed` | Boolean | 当为 `true` 时，提供关于分片恢复的详细信息。默认为 `false`。
`index`  | String | 用于限制请求的索引名称的逗号分隔列表或通配符表达式。


## 示例请求

以下示例演示如何使用恢复 API 恢复信息。

### 从多个或所有索引恢复信息

以下示例请求以[人类可读格式]({{site.url}}{{site.baseurl}}/api-reference/common-parameters/#human-readable-output)返回多个索引的恢复信息：

<!-- spec_insert_start
component: example_code
rest: GET /index1,index2/_recovery?human
-->
{% capture step1_rest %}
GET /index1,index2/_recovery?human
{% endcapture %}

{% capture step1_python %}


response = client.indices.recovery(
  index = "index1,index2",
  params = { "human": "true" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

以下示例请求以人类可读格式返回所有索引的恢复信息：

<!-- spec_insert_start
component: example_code
rest: GET /_recovery?human
-->
{% capture step1_rest %}
GET /_recovery?human
{% endcapture %}

{% capture step1_python %}


response = client.indices.recovery(
  params = { "human": "true" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 恢复详细信息

以下示例请求返回详细的恢复信息：

<!-- spec_insert_start
component: example_code
rest: GET /_recovery?human&detailed=true
-->
{% capture step1_rest %}
GET /_recovery?human&detailed=true
{% endcapture %}

{% capture step1_python %}


response = client.indices.recovery(
  params = { "human": "true", "detailed": "true" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

以下响应返回关于名为 `shakespeare` 的索引的详细恢复信息：

```json
{
  "shakespeare": {
    "shards": [
      {
        "id": 0,
        "type": "EXISTING_STORE",
        "stage": "DONE",
        "primary": true,
        "start_time": "2024-07-01T18:06:47.415Z",
        "start_time_in_millis": 1719857207415,
        "stop_time": "2024-07-01T18:06:47.538Z",
        "stop_time_in_millis": 1719857207538,
        "total_time": "123ms",
        "total_time_in_millis": 123,
        "source": {
          "bootstrap_new_history_uuid": false
        },
        "target": {
          "id": "uerS7REgRQCbBF3ImY8wOQ",
          "host": "172.18.0.3",
          "transport_address": "172.18.0.3:9300",
          "ip": "172.18.0.3",
          "name": "opensearch-node2"
        },
        "index": {
          "size": {
            "total": "17.8mb",
            "total_in_bytes": 18708764,
            "reused": "17.8mb",
            "reused_in_bytes": 18708764,
            "recovered": "0b",
            "recovered_in_bytes": 0,
            "percent": "100.0%"
          },
          "files": {
            "total": 7,
            "reused": 7,
            "recovered": 0,
            "percent": "100.0%",
            "details": [
              {
                "name": "_1.cfs",
                "length": "9.8mb",
                "length_in_bytes": 10325945,
                "reused": true,
                "recovered": "0b",
                "recovered_in_bytes": 0
              },
              {
                "name": "_0.cfe",
                "length": "479b",
                "length_in_bytes": 479,
                "reused": true,
                "recovered": "0b",
                "recovered_in_bytes": 0
              },
              {
                "name": "_0.si",
                "length": "333b",
                "length_in_bytes": 333,
                "reused": true,
                "recovered": "0b",
                "recovered_in_bytes": 0
              },
              {
                "name": "_1.cfe",
                "length": "479b",
                "length_in_bytes": 479,
                "reused": true,
                "recovered": "0b",
                "recovered_in_bytes": 0
              },
              {
                "name": "_1.si",
                "length": "333b",
                "length_in_bytes": 333,
                "reused": true,
                "recovered": "0b",
                "recovered_in_bytes": 0
              },
              {
                "name": "_0.cfs",
                "length": "7.9mb",
                "length_in_bytes": 8380790,
                "reused": true,
                "recovered": "0b",
                "recovered_in_bytes": 0
              },
              {
                "name": "segments_3",
                "length": "405b",
                "length_in_bytes": 405,
                "reused": true,
                "recovered": "0b",
                "recovered_in_bytes": 0
              }
            ]
          },
          "total_time": "6ms",
          "total_time_in_millis": 6,
          "source_throttle_time": "-1",
          "source_throttle_time_in_millis": 0,
          "target_throttle_time": "-1",
          "target_throttle_time_in_millis": 0
        },
        "translog": {
          "recovered": 0,
          "total": 0,
          "percent": "100.0%",
          "total_on_start": 0,
          "total_time": "113ms",
          "total_time_in_millis": 113
        },
        "verify_index": {
          "check_index_time": "0s",
          "check_index_time_in_millis": 0,
          "total_time": "0s",
          "total_time_in_millis": 0
        }
      },
      {
        "id": 0,
        "type": "PEER",
        "stage": "DONE",
        "primary": false,
        "start_time": "2024-07-01T18:06:47.693Z",
        "start_time_in_millis": 1719857207693,
        "stop_time": "2024-07-01T18:06:47.744Z",
        "stop_time_in_millis": 1719857207744,
        "total_time": "50ms",
        "total_time_in_millis": 50,
        "source": {
          "id": "uerS7REgRQCbBF3ImY8wOQ",
          "host": "172.18.0.3",
          "transport_address": "172.18.0.3:9300",
          "ip": "172.18.0.3",
          "name": "opensearch-node2"
        },
        "target": {
          "id": "HFYKietmTO6Ud9COgP0k9Q",
          "host": "172.18.0.2",
          "transport_address": "172.18.0.2:9300",
          "ip": "172.18.0.2",
          "name": "opensearch-node1"
        },
        "index": {
          "size": {
            "total": "0b",
            "total_in_bytes": 0,
            "reused": "0b",
            "reused_in_bytes": 0,
            "recovered": "0b",
            "recovered_in_bytes": 0,
            "percent": "0.0%"
          },
          "files": {
            "total": 0,
            "reused": 0,
            "recovered": 0,
            "percent": "0.0%",
            "details": []
          },
          "total_time": "1ms",
          "total_time_in_millis": 1,
          "source_throttle_time": "-1",
          "source_throttle_time_in_millis": 0,
          "target_throttle_time": "-1",
          "target_throttle_time_in_millis": 0
        },
        "translog": {
          "recovered": 0,
          "total": 0,
          "percent": "100.0%",
          "total_on_start": -1,
          "total_time": "42ms",
          "total_time_in_millis": 42
        },
        "verify_index": {
          "check_index_time": "0s",
          "check_index_time_in_millis": 0,
          "total_time": "0s",
          "total_time_in_millis": 0
        }
      }
    ]
  }
}
```

## 响应正文字段

API 以以下关于恢复分片的信息响应。

参数 | 数据类型 | 描述 
:--- | :--- | :--- 
`id` | Integer | 分片的 ID。 
`type` | String | 分片的恢复源。返回值包括：<br> - `EMPTY_STORE`：空存储。表示新的主分片或使用集群重新路由 API 强制分配的空主分片。<br> - `EXISTING_STORE`：现有主分片的存储。表示恢复与节点启动或现有主分片的分配有关。<br> - `LOCAL_SHARDS`：属于同一节点上另一个索引的分片。表示恢复与克隆、收缩或拆分操作有关。<br> - `PEER`：另一个节点上的主分片。表示恢复与分片复制有关。<br> - `SNAPSHOT`：快照。表示恢复与快照恢复操作有关。 
`STAGE` | String | 恢复阶段。返回值可以包括：<br> - `INIT`：恢复未开始。<br> - `INDEX`：读取索引元数据并从源复制字节到目标。<br> - `VERIFY_INDEX`：验证索引的完整性。<br> - `TRANSLOG`：重放事务日志。<br> - `FINALIZE`：清理。<br> - `DONE`：完成。 
`primary` | Boolean | 当为 `true` 时，分片是主分片。 
`start_time` | String | 表示恢复开始时间的时间戳。 
`stop_time` | String | 表示恢复完成时间的时间戳。 
`total_time_in_millis` | String | 恢复分片所用的总时间量（以毫秒为单位）。 
`source` | Object | 恢复源。这可以包括仓库的描述（如果恢复来自快照）或源节点的描述。 
`target` | Object | 目标节点。 
`index` | Object | 关于物理索引恢复的统计信息。 
`translog` | Object | 关于事务日志恢复的统计信息。 
 `start` | Object | 关于打开和启动索引所用时间量的统计信息。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:monitor/recovery`。
