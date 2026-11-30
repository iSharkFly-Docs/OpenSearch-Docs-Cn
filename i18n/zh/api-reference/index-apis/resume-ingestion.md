---
layout: default
title: 恢复摄取
parent: 基于拉取的摄取管理
grand_parent: 索引 API
nav_order: 20
---

# 恢复摄取 API
**引入版本 3.0**
{: .label .label-purple }

恢复使用[暂停摄取 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/pause-ingestion/) 暂停的一个或多个索引的摄取。恢复后，OpenSearch 继续从流源消费指定索引中所有分片的数据。

作为恢复操作的一部分，您可以选择重置流消费者以从特定偏移量或时间戳开始读取。如果指定了重置设置，所选分片的所有消费者在恢复操作应用于索引之前都会被重置。重置消费者还会触发内部刷新以保留更改。

## 端点

```json
POST /{index}/ingestion/_resume
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `index` | String | 必需 | 要恢复摄取的索引。可以是逗号分隔的多个索引名称列表。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `cluster_manager_timeout` | Time units | 等待与集群管理节点连接的时间量。默认为 `30s`。 |
| `timeout` | Time units | 等待集群响应的时间量。默认为 `30s`。 |

## 请求正文字段

下表列出了可用的请求正文字段。

| 字段 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `reset_settings` | Array of objects | 可选 | 重置设置列表，每个要重置的分片一个。如果未提供，OpenSearch 从指定索引中每个分片的当前位置恢复摄取。请参阅[重置设置](#reset-settings)。 |

### 重置设置

`reset_settings` 数组中的每个对象包含以下字段。

| 字段 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `shard` | Integer | 必需 | 要重置的分片。 |
| `mode` | String | 必需 | 重置模式。有效值为 `offset`（正整数偏移量）和 `timestamp`（Unix 时间戳，以毫秒为单位）。 |
| `value` | String | 必需 | &ensp;&#x2022; `offset`：Apache Kafka 偏移量或 Amazon Kinesis 序列号<br>&ensp;&#x2022; `timestamp`：Unix 时间戳（以毫秒为单位）。 |

## 示例请求：从当前位置恢复摄取

要在不指定重置设置的情况下恢复摄取，发送以下请求：

<!-- spec_insert_start
component: example_code
rest: POST /my-index/ingestion/_resume
-->
{% capture step1_rest %}
POST /my-index/ingestion/_resume
{% endcapture %}

{% capture step1_python %}


response = client.ingestion.resume(
  index = "my-index"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

```json
{
  "acknowledged": true,
  "shards_acknowledged": true
}
```

## 示例请求：从特定偏移量恢复摄取

要在恢复摄取时将分片 `0` 重置为偏移量 `1`，发送以下请求：

<!-- spec_insert_start
component: example_code
rest: POST /my-index/ingestion/_resume
body: |
{
  "reset_settings": [
    {
      "shard": 0,
      "mode": "offset",
      "value": "1"
    }
  ]
}
-->
{% capture step1_rest %}
POST /my-index/ingestion/_resume
{
  "reset_settings": [
    {
      "shard": 0,
      "mode": "offset",
      "value": "1"
    }
  ]
}
{% endcapture %}

{% capture step1_python %}


response = client.ingestion.resume(
  index = "my-index",
  body =   {
    "reset_settings": [
      {
        "shard": 0,
        "mode": "offset",
        "value": "1"
      }
    ]
  }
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
| `acknowledged` | Boolean | 是否确认恢复请求。 |
| `shards_acknowledged` | Boolean | 各个分片是否确认恢复请求。 |
| `failures` | Array of objects | 分片级别失败列表。请参阅[失败](#failures)。 |
| `error` | String | 请求级别错误消息（如果有）。 |

### 失败

`failures` 数组中的每个对象包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `shard` | Integer | 分片编号。 |
| `error` | String | 分片级别错误消息。 |
