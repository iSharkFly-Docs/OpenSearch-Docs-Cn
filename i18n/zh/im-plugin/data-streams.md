---
layout: default
title: 数据流
nav_order: 13
redirect_from:
  - /opensearch/data-streams/
  - /im-plugin/data-streams/
---

# 数据流

如果你向 OpenSearch 摄取持续生成的时间序列数据，如日志、事件或指标，可以将数据存储在数据流中。数据流是索引的抽象层，简化了时间序列数据的管理，并增强了相关 API 的功能。

数据流由多个后备索引组成。搜索请求被路由到所有后备索引，而索引请求被路由到最新的*写入索引*。后备索引的滚动可以通过[索引状态管理]({{site.url}}{{site.baseurl}}/im-plugin/ism/index/)策略或数据流 API 自动触发。

---

#### 目录
1. TOC
{:toc}


---

## 开始使用数据流

### 步骤 1：创建索引模板

要创建数据流，首先创建一个索引模板，该模板配置一组匹配的索引作为数据流。`index_patterns` 属性指定模板适用的数据流名称。在此示例中，名称以 `my-data-stream` 开头的任何数据流都将匹配此模板。

你必须将 `data_stream` 属性设置为空对象 `{}`，表示匹配此模板模式的索引应成为数据流的一部分。如果模板用于常规索引而不是数据流，则省略此属性。

```json
PUT _index_template/my-data-stream-template
{
  "index_patterns": [
    "my-data-stream-*"
  ],
  "data_stream": {},
  "priority": 200,
  "template": {
    "settings": {
      "number_of_shards": 2,
      "number_of_replicas": 1
    }
  }
}
```
{% include copy-curl.html %}

在这个例子中，每个后备索引有两个主分片和一个副本。

### 步骤 2：创建数据流

创建数据流请求将自动创建与模式匹配的后备索引：

```json
PUT _data_stream/my-data-stream-1
```
{% include copy-curl.html %}

### 步骤 3：索引文档

索引请求自动写入最新的写入索引。数据流中的文档必须有一个 `@timestamp` 字段：

```json
POST my-data-stream-1/_doc
{
  "@timestamp": "2099-03-08T11:06:07.000Z",
  "user": {
    "id": "8a4f500d"
  },
  "message": "Login successful"
}
```
{% include copy-curl.html %}

### 步骤 4：搜索数据流

搜索请求路由到数据流的所有后备索引：

```json
GET my-data-stream-1/_search
{
  "query": {
    "match": {
      "user.id": "8a4f500d"
    }
  }
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "took": 5,
  "timed_out": false,
  "_shards": {
    "total": 2,
    "successful": 2,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 0.2876821,
    "hits": [
      {
        "_index": ".ds-my-data-stream-1-000001",
        "_id": "xSN0p4gBgoLz0N1bYxpM",
        "_score": 0.2876821,
        "_source": {
          "@timestamp": "2099-03-08T11:06:07.000Z",
          "user": {
            "id": "8a4f500d"
          },
          "message": "Login successful"
        }
      }
    ]
  }
}
```

### 步骤 5：滚动数据流

要手动滚动数据流的写入索引，请使用滚动 API：

```json
POST my-data-stream-1/_rollover
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "acknowledged": true,
  "shards_acknowledged": true,
  "old_index": ".ds-my-data-stream-1-000001",
  "new_index": ".ds-my-data-stream-1-000002",
  "rolled_over": true,
  "dry_run": false,
  "conditions": {}
}
```

滚动后，新文档被索引到新的写入索引，而搜索请求继续在所有后备索引上运行。

### 步骤 6：管理数据保留

你可以使用 ISM 策略来管理数据保留。以下示例在索引达到 30 天后删除它：

```json
PUT _plugins/_ism/policies/delete_policy
{
  "policy": {
    "description": "Delete old backing indexes",
    "default_state": "hot",
    "states": [
      {
        "name": "hot",
        "actions": [],
        "transitions": [
          {
            "state_name": "delete",
            "conditions": {
              "min_index_age": "30d"
            }
          }
        ]
      },
      {
        "name": "delete",
        "actions": [
          {
            "delete": {}
          }
        ]
      }
    ],
    "ism_template": {
      "index_patterns": [
        "my-data-stream-*"
      ],
      "priority": 100
    }
  }
}
```
{% include copy-curl.html %}

### 步骤 7：删除数据流

删除数据流会删除其后备索引。以下请求删除一个数据流：

```json
DELETE _data_stream/my-data-stream-1
```
{% include copy-curl.html %}

## 数据流 API

以下数据流 API 可用。

### 创建数据流

```json
PUT _data_stream/<data_stream_name>
```
{% include copy-curl.html %}

### 获取数据流

```json
GET _data_stream/<data_stream_name>
```
{% include copy-curl.html %}

### 删除数据流

```json
DELETE _data_stream/<data_stream_name>
```
{% include copy-curl.html %}

### 数据流统计信息

```json
GET _data_stream/<data_stream_name>/_stats
```
{% include copy-curl.html %}

## 数据流设置

下表列出了可以在索引模板中指定以配置数据流行为的设置。

设置 | 描述
:--- | :---
`index.lifecycle.name` | 应用于数据流的 ISM 策略名称。
`index.hidden` | 如果设置为 `true`，则隐藏数据流。
