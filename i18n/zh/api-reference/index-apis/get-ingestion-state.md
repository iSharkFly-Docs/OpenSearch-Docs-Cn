---
layout: default
title: 获取摄取状态
parent: 拉取式摄取管理
grand_parent: 索引 API
nav_order: 30
---

# 获取摄取状态 API
**引入版本 3.0**
{: .label .label-purple }

返回使用[拉取式摄取]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/index/)的一个或多个索引中每个分片的当前摄取状态。此 API 支持分页。

## 端点

```json
GET /{index}/ingestion/_state
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `index` | String | 必需 | 要返回摄取状态的索引。可以是多个索引名称的逗号分隔列表。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `size` | Integer | 每页返回的结果数量。 |
| `next_token` | String | 用于检索下一页结果的令牌。使用前一个响应中的 `next_page_token` 值。 |
| `timeout` | Time units | 等待集群响应的时间量。默认为 `30s`。 |

## 示例请求：检索摄取状态

要获取 `my-index` 的摄取状态，请发送以下请求：

<!-- spec_insert_start
component: example_code
rest: GET /my-index/ingestion/_state
-->
{% capture step1_rest %}
GET /my-index/ingestion/_state
{% endcapture %}

{% capture step1_python %}


response = client.ingestion.get_state(
  index = "my-index"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

响应包含 `my-index` 中每个分片的摄取状态。如果分片无法返回其状态，则失败将列在 `_shards.failures` 中：

```json
{
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "ingestion_state": {
    "my-index": [
      {
        "shard": 0,
        "poller_state": "POLLING",
        "error_policy": "DROP",
        "poller_paused": false,
        "write_block_enabled": false,
        "batch_start_pointer": "KafkaOffset{offset=17735361}",
        "is_primary": true,
        "node": "node-a"
      }
    ]
  }
}
```

## 示例请求：分页结果

要每页返回 20 个结果，请发送以下请求：

<!-- spec_insert_start
component: example_code
rest: GET /my-index/ingestion/_state?size=20
-->
{% capture step1_rest %}
GET /my-index/ingestion/_state?size=20
{% endcapture %}

{% capture step1_python %}


response = client.ingestion.get_state(
  index = "my-index",
  params = { "size": "20" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

如果有更多可用结果，响应将包含 `next_page_token` 字段。要检索下一页，在 `next_token` 查询参数中提供其值：

<!-- spec_insert_start
component: example_code
rest: GET /my-index/ingestion/_state?size=20&next_token=<next_page_token>
-->
{% capture step1_rest %}
GET /my-index/ingestion/_state?size=20&next_token=<next_page_token>
{% endcapture %}

{% capture step1_python %}


response = client.ingestion.get_state(
  index = "my-index",
  params = { "size": "20", "next_token": "<next_page_token>" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 响应正文字段

下表列出了所有响应正文字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `_shards` | Object | 返回或未能返回其摄取状态的分片数量。参见[分片](#分片)。 |
| `ingestion_state` | Object | 每个请求索引的摄取状态。每个键都是索引名称，其值是包含该索引中每个分片状态的数组。参见[分片摄取状态](#分片摄取状态)。 |
| `next_page_token` | String | 用于检索下一页结果的令牌。在 `next_token` 查询参数中传递此值。仅在有更多可用结果时返回。 |

### 分片

`_shards` 对象包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `total` | Integer | 请求摄取状态的分片总数。 |
| `successful` | Integer | 返回其摄取状态的分片数量。 |
| `failed` | Integer | 未能返回其摄取状态的分片数量。 |
| `failures` | 对象数组 | 分片失败列表。仅在至少有一个分片失败时返回。参见[分片失败](#分片失败)。 |

### 分片失败

`_shards.failures` 数组中的每个对象都包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `shard` | Integer | 分片编号。 |
| `index` | String | 包含分片的索引名称。 |
| `status` | String | 失败的 HTTP 状态，例如 `INTERNAL_SERVER_ERROR`。 |
| `reason` | Object | 失败原因，包含错误 `type`（例如，`timeout_exception`）和 `reason` 中的错误消息。 |

### 分片摄取状态

`ingestion_state` 数组中的每个对象都包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `shard` | Integer | 分片编号。 |
| `poller_state` | String | 分片轮询器的当前状态。有效值为 `NONE`、`POLLING`、`PROCESSING`、`PAUSED` 和 `CLOSED`。 |
| `error_policy` | String | 处理失败消息的策略：`DROP` 或 `BLOCK`。参见[更新错误策略]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/index/#updating-the-error-policy)。 |
| `poller_paused` | Boolean | 分片的摄取是否已暂停。 |
| `write_block_enabled` | Boolean | 是否为分片启用了写入块。 |
| `batch_start_pointer` | String | 源中轮询器在分片恢复期间恢复的位置，例如 Kafka 偏移量或 Kinesis 序列号。 |
| `is_primary` | Boolean | 分片副本是否是主分片。 |
| `node` | String | 托管分片副本的节点名称。 |
