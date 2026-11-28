---
layout: default
title: 获取快照
parent: 快照 API
nav_order: 6
---

# 获取快照
**1.0 版本引入**
{: .label .label-purple }

检索有关快照的信息。

## 路径参数

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| repository | 字符串 | 包含要检索的快照的存储库。 |
| snapshot | 字符串 | 要检索的快照。

## 查询参数

| 参数 | 数据类型 | 描述 | 
:--- | :--- | :---
| verbose | 布尔值 | 是否显示所有或仅基本快照信息。如果为 `true`，返回所有信息。如果为 `false`，省略开始/结束时间、失败和分片等信息。可选，默认为 `true`。|
| ignore_unavailable | 布尔值 | 如何处理不可用（损坏或其他原因暂时无法返回）的快照。如果为 `true` 且快照不可用，请求不返回快照。如果为 `false` 且快照不可用，请求返回错误。可选，默认为 `false`。|

#### 示例请求

以下请求检索位于 `my-opensearch-repo` 存储库中的 `my-first-snapshot` 的信息：

````json
GET _snapshot/my-opensearch-repo/my-first-snapshot
````
{% include copy-curl.html %}

#### 示例响应

成功后，响应返回快照信息：

````json
{
  "snapshots" : [
    {
      "snapshot" : "my-first-snapshot",
      "uuid" : "3P7Qa-M8RU6l16Od5n7Lxg",
      "version_id" : 136217927,
      "version" : "2.0.1",
      "indices" : [
        ".opensearch-observability",
        ".opendistro-reports-instances",
        ".opensearch-notifications-config",
        "shakespeare",
        ".opendistro-reports-definitions",
        "opensearch_dashboards_sample_data_flights",
        ".kibana_1"
      ],
      "data_streams" : [ ],
      "include_global_state" : true,
      "state" : "SUCCESS",
      "start_time" : "2022-08-11T20:30:00.399Z",
      "start_time_in_millis" : 1660249800399,
      "end_time" : "2022-08-11T20:30:14.851Z",
      "end_time_in_millis" : 1660249814851,
      "duration_in_millis" : 14452,
      "failures" : [ ],
      "shards" : {
        "total" : 7,
        "failed" : 0,
        "successful" : 7
      }
    }
  ]
}
````
## 响应字段

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- | 
| snapshot | 字符串 | 快照名称。 |
| uuid | 字符串 | 快照的通用唯一标识符（UUID）。 |
| version_id | 整数 | 创建快照的 OpenSearch 版本的构建 ID。 |
| version | 浮点数 | 创建快照的 OpenSearch 版本。 |
| indices | 数组 | 快照中的索引。 |
| data_streams | 数组 | 快照中的数据流。 |
| include_global_state | 布尔值 | 当前集群状态是否包含在快照中。 |
| start_time | 字符串 | 快照创建过程开始的日期/时间。 |
| start_time_in_millis | 长整数 | 快照创建过程开始的时间（以毫秒为单位）。 |
| end_time | 字符串 | 快照创建过程结束的日期/时间。 |
| end_time_in_millis | 长整数 | 快照创建过程结束的时间（以毫秒为单位）。 |
| duration_in_millis | 长整数 | 快照创建过程持续的总时间（以毫秒为单位）。 |
| failures | 数组 | 快照创建期间发生的失败（如果有）。 |
| shards | 对象 | 创建的分片总数以及成功和失败的分片数。 |
| state | 字符串 | 快照状态。可能的值：`IN_PROGRESS`、`SUCCESS`、`FAILED`、`PARTIAL`。 |
