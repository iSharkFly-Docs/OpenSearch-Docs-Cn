---
layout: default
title: 暂停摄取
parent: 基于拉取的摄取管理
grand_parent: 索引 API
nav_order: 10
---

# 暂停摄取 API
**引入版本 3.0**
{: .label .label-purple }

暂停一个或多个索引的摄取。暂停后，OpenSearch 停止从流源消费指定索引中所有分片的数据。要重启摄取，使用[恢复摄取 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/resume-ingestion/)。

## 端点

```json
POST /{index}/ingestion/_pause
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `index` | String | 必需 | 要暂停的索引。可以是逗号分隔的多个索引名称列表。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- | 
| `cluster_manager_timeout` | Time units | 等待与集群管理节点连接的时间量。默认为 `30s`。 |
| `timeout` | Time units | 等待集群响应的时间量。默认为 `30s`。 |

## 示例请求

<!-- spec_insert_start
component: example_code
rest: POST /my-index/ingestion/_pause
-->
{% capture step1_rest %}
POST /my-index/ingestion/_pause
{% endcapture %}

{% capture step1_python %}


response = client.ingestion.pause(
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

## 响应正文字段

下表列出了所有响应正文字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `acknowledged` | Boolean | 是否确认暂停请求。 |
| `shards_acknowledged` | Boolean | 各个分片是否确认暂停请求。 |
| `failures` | Array of objects | 分片级别失败列表。请参阅[失败](#failures)。 |
| `error` | String | 请求级别错误消息（如果有）。 |

### 失败

`failures` 数组中的每个对象包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `shard` | Integer | 分片编号。 |
| `error` | String | 分片级别错误消息。 |
