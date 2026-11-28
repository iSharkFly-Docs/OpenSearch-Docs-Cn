---
layout: default
title: 创建快照
parent: 快照 API
nav_order: 5
---

# 创建快照
**1.0 版本引入**
{: .label .label-purple }

在现有存储库中创建快照。

* 要了解有关快照的更多信息，请参阅[快照]({{site.url}}{{site.baseurl}}/opensearch/snapshots/index)。

* 要查看存储库列表，请参阅[获取快照存储库]({{site.url}}{{site.baseurl}}/api-reference/snapshots/get-snapshot-repository)。

## 路径和 HTTP 方法

```json
PUT /_snapshot/<repository>/<snapshot>
POST /_snapshot/<repository>/<snapshot>
```

## 路径参数

参数 | 数据类型 | 描述
:--- | :--- | :---
repository | 字符串 | 包含快照的存储库名称。 |
snapshot | 字符串 | 要创建的快照名称。 |

## 查询参数

参数 | 数据类型 | 描述
:--- | :--- | :---
wait_for_completion | 布尔值 | 是否等待快照创建完成后再继续。如果包含此参数，完成后返回快照定义。 |

## 请求字段

请求正文是可选的。

字段 | 数据类型 | 描述
:--- | :--- | :---
`indices` | 字符串 | 要包含在快照中的索引。可以使用 `,` 创建索引列表，`*` 指定索引模式，`-` 排除某些索引。各项之间不要有空格。默认为所有索引。
`ignore_unavailable` | 布尔值 | 如果 `indices` 列表中的索引不存在，是否忽略它而不是使快照失败。默认为 false。
`include_global_state` | 布尔值 | 是否在快照中包含集群状态。默认为 true。
`partial` | 布尔值 | 是否允许部分快照。默认为 false，如果一个或多个分片存储失败，则整个快照失败

#### 示例请求

##### 无请求正文的请求

以下请求在名为 `my-s3-repository` 的 S3 存储库中创建名为 `my-first-snapshot` 的快照。请求正文未包含，因为它是可选的。

```json
POST _snapshot/my-s3-repository/my-first-snapshot
```
{% include copy-curl.html %}

##### 带请求正文的请求

你还可以添加请求正文以包含或排除某些索引或指定其他设置：

```json
PUT _snapshot/my-s3-repository/2
{
  "indices": "opensearch-dashboards*,my-index*,-my-index-2016",
  "ignore_unavailable": true,
  "include_global_state": false,
  "partial": false
}
```
{% include copy-curl.html %}

#### 示例响应

成功后，响应内容取决于是否包含 `wait_for_completion` 查询参数。

##### 未包含 `wait_for_completion`

```json
{
  "accepted": true
}
```

要验证快照已创建，请使用[获取快照]({{site.url}}{{site.baseurl}}/api-reference/snapshots/get-snapshot) API，将快照名称作为 `snapshot` 路径参数传递。
{: .note}

##### 包含 `wait_for_completion`

返回快照定义。

```json
{
  "snapshot" : {
    "snapshot" : "5",
    "uuid" : "ZRH4Zv7cSnuYev2JpLMJGw",
    "version_id" : 136217927,
    "version" : "2.0.1",
    "indices" : [
      ".opendistro-reports-instances",
      ".opensearch-observability",
      ".kibana_1",
      "opensearch_dashboards_sample_data_flights",
      ".opensearch-notifications-config",
      ".opendistro-reports-definitions",
      "shakespeare"
    ],
    "data_streams" : [ ],
    "include_global_state" : true,
    "state" : "SUCCESS",
    "start_time" : "2022-08-10T16:52:15.277Z",
    "start_time_in_millis" : 1660150335277,
    "end_time" : "2022-08-10T16:52:18.699Z",
    "end_time_in_millis" : 1660150338699,
    "duration_in_millis" : 3422,
    "failures" : [ ],
    "shards" : {
      "total" : 7,
      "failed" : 0,
      "successful" : 7
    }
  }
}
```

#### 响应字段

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
| remote_store_index_shallow_copy | 布尔值 | 远程存储索引的快照是否作为浅拷贝捕获。默认为 `false`。 |
