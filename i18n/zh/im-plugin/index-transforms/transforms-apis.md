---
layout: default
title: 转换 API
nav_order: 45
parent: 索引转换
has_toc: true
---

# 转换 API

除了使用 OpenSearch Dashboards，你还可以使用 REST API 创建、启动、停止和完成与转换作业相关的其他操作。

#### 目录
- TOC
{:toc}

## 创建转换作业
引入版本 1.0
{: .label .label-purple }

创建转换作业。

### 请求格式

```json
PUT _plugins/_transform/<transform_id>
```

### 路径参数

参数 | 数据类型 | 描述
:--- | :--- | :---
transform_id | 字符串 | 转换 ID |

### 请求体字段

你可以在 HTTP 请求体中指定以下选项：

选项 | 数据类型 | 描述 | 必需
:--- | :--- | :--- | :---
enabled | 布尔值 | 如果为 true，转换作业在创建时启用。 | 否
continuous | 布尔值 | 指定转换作业是否应为连续。连续作业根据 `schedule` 字段每次调度时执行，并基于新转换的桶以及添加到源索引的任何新数据运行。非连续作业只执行一次。默认为 false。 | 否
schedule | 对象 | 转换作业的计划。 | 是
start_time | 整数 | 转换作业开始时间的 Unix 纪元时间。 | 是
description | 字符串 | 描述转换作业。 | 否
metadata_id | 字符串 | 任何与转换作业关联的元数据。 | 否
source_index | 字符串 | 包含要转换数据的源索引。 | 是
target_index | 字符串 | 新转换数据添加到的目标索引。你可以创建新索引或更新现有索引。 | 是
data_selection_query | 对象 | 用于过滤转换作业源索引子集的查询 DSL。有关更多信息，请参阅[查询领域特定语言(DSL)]({{site.url}}{{site.baseurl}}/opensearch/query-dsl)。 | 是
page_size | 整数 | IM 并发处理和索引的桶数。较高的数字会导致更好的性能，但需要更多内存。如果你的机器内存不足，索引管理（IM）会自动调整此字段并重试直到操作成功。 | 是
groups | 数组 | 指定转换作业中使用的分组。支持的组有 `terms`、`histogram` 和 `date_histogram`。有关更多信息，请参阅[桶聚合]({{site.url}}{{site.baseurl}}/opensearch/bucket-agg)。 | 是（如果不使用聚合）
source_field | 字符串 | 要转换的字段。 | 是
aggregations | 对象 | 转换作业中使用的聚合。支持的聚合有 `sum`、`max`、`min`、`value_count`、`avg`、`scripted_metric` 和 `percentiles`。有关更多信息，请参阅[指标聚合]({{site.url}}{{site.baseurl}}/opensearch/metric-agg)。 | 是（如果不使用分组）

#### 示例请求

以下请求创建一个 id 为 `sample` 的转换作业：

```json
PUT _plugins/_transform/sample
{
  "transform": {
    "enabled": true,
    "continuous": true,
    "schedule": {
      "interval": {
        "period": 1,
        "unit": "Minutes",
        "start_time": 1602100553
      }
    },
    "description": "示例转换作业",
    "source_index": "sample_index",
    "target_index": "sample_target",
    "data_selection_query": {
      "match_all": {}
    },
    "page_size": 1,
    "groups": [
      {
        "terms": {
          "source_field": "customer_gender",
          "target_field": "gender"
        }
      },
      {
        "terms": {
          "source_field": "day_of_week",
          "target_field": "day"
        }
      }
    ],
    "aggregations": {
      "quantity": {
        "sum": {
          "field": "total_quantity"
        }
      }
    }
  }
}
```

#### 示例响应

```json
{
  "_id": "sample",
  "_version": 7,
  "_seq_no": 13,
  "_primary_term": 1,
  "transform": {
    "transform_id": "sample",
    "schema_version": 7,
    "continuous": true,
    "schedule": {
      "interval": {
        "start_time": 1621467964243,
        "period": 1,
        "unit": "Minutes"
      }
    },
    "metadata_id": null,
    "updated_at": 1621467964243,
    "enabled": true,
    "enabled_at": 1621467964243,
    "description": "示例转换作业",
    "source_index": "sample_index",
    "data_selection_query": {
      "match_all": {
        "boost": 1.0
      }
    },
    "target_index": "sample_target",
    "roles": [],
    "page_size": 1,
    "groups": [
      {
        "terms": {
          "source_field": "customer_gender",
          "target_field": "gender"
        }
      },
      {
        "terms": {
          "source_field": "day_of_week",
          "target_field": "day"
        }
      }
    ],
    "aggregations": {
      "quantity": {
        "sum": {
          "field": "total_quantity"
        }
      }
    }
  }
}
```

## 更新转换作业
引入版本 1.0
{: .label .label-purple }

如果 `transform_id` 已存在则更新转换作业。对于此请求，你必须指定要更新的转换的序列号和主要术语。要获取这些，请使用[获取转换作业详情](#获取转换作业详情) API 调用。

### 请求格式

```json
PUT _plugins/_transform/<transform_id>?if_seq_no=<seq_no>&if_primary_term=<primary_term>
```

### 查询参数

更新操作支持以下查询参数：

参数 | 描述 | 必需
:---| :--- | :---
`seq_no` | 仅当更改转换作业的最后操作具有指定序列号时才执行转换操作。 | 是
`primary_term` | 仅当更改转换作业的最后操作具有指定序列术语时才执行转换操作。 | 是

### 请求体字段

你可以更新以下字段。

选项 | 数据类型 | 描述
:--- | :--- | :---
schedule | 对象 | 转换作业的计划。包含 `interval.start_time`、`interval.period` 和 `interval.unit` 字段。
start_time | 整数 | 转换作业的 Unix 纪元开始时间。
period | 整数 | 执行转换作业的频率。
unit | 字符串 | 与执行周期关联的时间单位。可用选项有 `Minutes`、`Hours` 和 `Days`。
description | 整数 | 描述转换作业。
page_size | 整数 | IM 并发处理和索引的桶数。较高的数字会导致更好的性能，但需要更多内存。如果你的机器内存不足，IM 会自动调整此字段并重试直到操作成功。

## 获取转换作业详情
引入版本 1.0
{: .label .label-purple }

返回转换作业的详情。

### 请求格式

```json
GET _plugins/_transform/<transform_id>
```

#### 示例请求

以下请求返回 id 为 `sample` 的转换作业的详情：

```json
GET _plugins/_transform/sample
```

#### 示例响应

```json
{
  "_id": "sample",
  "_version": 7,
  "_seq_no": 13,
  "_primary_term": 1,
  "transform": {
    "transform_id": "sample",
    "schema_version": 7,
    "continuous": true,
    "schedule": {
      "interval": {
        "start_time": 1621467964243,
        "period": 1,
        "unit": "Minutes"
      }
    },
    ...
  }
}
```

## 启动转换作业
引入版本 1.0
{: .label .label-purple }

使用 API 创建的转换作业会自动启用，但如果你需要启用作业，可以使用启动 API 操作。

### 请求格式

```
POST _plugins/_transform/<transform_id>/_start
```

#### 示例请求

以下请求启动 ID 为 `sample` 的转换作业：

```json
POST _plugins/_transform/sample/_start
```

#### 示例响应

```json
{
  "acknowledged": true
}
```

## 停止转换作业
引入版本 1.0
{: .label .label-purple }

停止转换作业。

### 请求格式

```
POST _plugins/_transform/<transform_id>/_stop
```

#### 示例请求

以下请求停止 ID 为 `sample` 的转换作业：

```json
POST _plugins/_transform/sample/_stop
```

#### 示例响应

```json
{
  "acknowledged": true
}
```

## 获取转换作业的状态
引入版本 1.0
{: .label .label-purple }

返回转换作业的状态和元数据。

### 请求格式

```
GET _plugins/_transform/<transform_id>/_explain
```

#### 示例请求

以下请求返回 ID 为 `sample` 的转换作业的详情：

```json
GET _plugins/_transform/sample/_explain
```

#### 示例响应

```json
{
  "sample": {
    "metadata_id": "PzmjweME5xbgkenl9UpsYw",
    "transform_metadata": {
      "continuous_stats": {
        "last_timestamp": 1621883525672,
        "documents_behind": {
          "sample_index": 72
          }
      },
      "transform_id": "sample",
      "last_updated_at": 1621883525873,
      "status": "finished",
      "failure_reason": "null",
      "stats": {
        "pages_processed": 0,
        "documents_processed": 0,
        "documents_indexed": 0,
        "index_time_in_millis": 0,
        "search_time_in_millis": 0
      }
    }
  }
}
```

## 预览转换作业的结果
引入版本 1.0
{: .label .label-purple }

返回转换后的索引会是什么样子的预览。

#### 示例请求

```json
POST _plugins/_transform/_preview

{
  "transform": {
  "enabled": false,
  "schedule": {
    "interval": {
    "period": 1,
    "unit": "Minutes",
    "start_time": 1602100553
    }
  },
  "description": "测试转换",
  "source_index": "sample_index",
  "target_index": "sample_target",
  "data_selection_query": {
    "match_all": {}
  },
  "page_size": 10,
  "groups": [
    {
    "terms": {
      "source_field": "customer_gender",
      "target_field": "gender"
    }
    },
    {
    "terms": {
      "source_field": "day_of_week",
      "target_field": "day"
    }
    }
  ],
  "aggregations": {
    "quantity": {
    "sum": {
      "field": "total_quantity"
    }
    }
  }
  }
}
```

#### 示例响应

```json
{
  "documents" : [
  {
    "quantity" : 862.0,
    "gender" : "FEMALE",
    "day" : "Friday"
  },
  {
    "quantity" : 682.0,
    "gender" : "FEMALE",
    "day" : "Monday"
  },
  ...
  ]
}
```

## 删除转换作业
引入版本 1.0
{: .label .label-purple }

删除转换作业。此操作不会删除源索引或目标索引。

### 请求格式

```
DELETE _plugins/_transform/<transform_id>
```

#### 示例请求

以下请求删除 ID 为 `sample` 的转换作业：

```json
DELETE _plugins/_transform/sample
```

#### 示例响应

```json
{
  "took": 205,
  "errors": false,
  "items": [
    {
      "delete": {
        "_index": ".opensearch-ism-config",
        "_id": "sample",
        "_version": 4,
        "result": "deleted",
        "forced_refresh": true,
        "_shards": {
          "total": 2,
          "successful": 1,
          "failed": 0
        },
        "_seq_no": 6,
        "_primary_term": 1,
        "status": 200
      }
    }
  ]
}
```
