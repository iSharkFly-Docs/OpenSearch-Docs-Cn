---
layout: default
title: 预测 API
parent: 预测
nav_order: 100
---

# 预测 API

使用这些操作可以通过编程方式创建和管理预测器，以便对时间序列数据生成预测。

---

## 目录
- TOC
{:toc}

---

## 创建预测器

**3.1 版本引入**
{: .label .label-purple }

创建一个用于生成时间序列预测的预测器。预测器可以是单流（不带类别字段）或高基数（带一个或多个类别字段）。

创建预测器时，您需要定义源索引、预测间隔和范围、要预测的特征以及可选参数（如类别字段和自定义结果索引）。


### 端点

```
POST _plugins/_forecast/forecasters
```

### 请求正文字段

此 API 支持以下请求正文字段。

| 字段                         | 数据类型           | 必需 | 描述                                                                                                                                  |
| :---------------------------- | :------------------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                        | String              | 必需 | 预测器名称。                                                                                                                         |
| `description`                 | String              | 可选 | 预测器的自由格式描述。                                                                                                   |
| `time_field`                  | String              | 必需 | 源文档的时间戳字段。                                                                                                |
| `indices`                     | String 或 string\[] | 必需 | 一个或多个源索引或索引别名。                                                                                                 |
| `feature_attributes`          | Array of objects    | 必需 | 要预测的特征。仅支持一个特征。每个对象必须包含 `feature_name` 和 `aggregation_query`。                  |
| `forecast_interval`           | Object              | 必需 | 生成预测的间隔。                                                                                             |
| `horizon`                     | Integer             | 可选 | 要预测的未来间隔数。                                                                                                  |
| `window_delay`                | Object              | 可选 | 为考虑摄取延迟而添加的延迟。                                                                                              |
| `category_field`              | String          | 可选 | 用于按实体对预测进行分组的一个或两个字段。                                                                                         |
| `result_index`                | String              | 可选 | 用于存储预测结果的自定义索引别名。必须以 `opensearch-forecast-result-` 开头。默认为 `opensearch-forecast-results`。 |
| `suggested_seasonality`       | Integer             | 可选 | 以间隔为单位的季节性模式长度。预期范围：8-256。                                                                             |
| `recency_emphasis`            | Integer             | 可选 | 控制最近数据对预测的影响程度。默认为 `2560`。                                                                      |
| `history`                     | Integer             | 可选 | 用于模型训练的过去间隔数。                                                                                        |
| `result_index_min_size`       | Integer             | 可选 | 触发索引滚动所需的最小主分片大小（以 MB 为单位）。                                                                                |
| `result_index_min_age`        | Integer             | 可选 | 触发索引滚动所需的最小索引年龄（以天为单位）。                                                                                             |
| `result_index_ttl`            | Integer             | 可选 | 滚动后的索引在删除前的最短保留时间（以天为单位）。                                                                                |
| `flatten_custom_result_index` | Boolean             | 可选 | 如果为 `true`，则展平自定义结果索引中的嵌套字段以便于聚合。                                                         |
| `shingle_size`                | Integer             | 可选 | 用于影响预测的过去间隔数。默认为 `8`。建议范围：4-128。                                      |


### 示例请求：单流预测器

以下示例为 `network-requests` 索引创建单流预测器。预测器每 3 分钟预测 `deny` 字段的最大值，使用前 300 个间隔进行训练。`window_delay` 设置通过将预测窗口延迟 3 分钟来考虑摄取延迟：


```json
POST _plugins/_forecast/forecasters
{
    "name": "Second-Test-Forecaster-7",
    "description": "ok rate",
    "time_field": "@timestamp",
    "indices": [
        "network-requests"
    ],
    "feature_attributes": [
        {
            "feature_id": "deny_max",
            "feature_name": "deny max",
            "feature_enabled": true,
            "importance": 1,
            "aggregation_query": {
                "deny_max": {
                    "max": {
                        "field": "deny"
                    }
                }
            }
        }
    ],
    "window_delay": {
        "period": {
            "interval": 3,
            "unit": "MINUTES"
        }
    },
    "forecast_interval": {
        "period": {
            "interval": 3,
            "unit": "MINUTES"
        }
    },
    "schema_version": 2,
    "horizon": 3,
    "history": 300
}
```
{% include copy-curl.html %}

#### 示例响应 

```json
{
  "_id": "4WnXAYoBU2pVBal92lXD",
  "_version": 1,
  "forecaster": {
    "...": "Configuration (omitted)"
  }
}
```

### 示例请求：高基数预测器

以下示例创建一个按 `host_nest.host2` 字段对预测进行分组的高基数预测器。与单流示例一样，它以 3 分钟的间隔使用历史数据预测 `deny` 字段的最大值。此设置支持跨不同主机的特定实体预测：

```json
POST _plugins/_forecast/forecasters
{
    "name": "Second-Test-Forecaster-7",
    "description": "ok rate",
    "time_field": "@timestamp",
    "indices": [
        "network-requests"
    ],
    "feature_attributes": [
        {
            "feature_id": "deny_max",
            "feature_name": "deny max",
            "feature_enabled": true,
            "importance": 1,
            "aggregation_query": {
                "deny_max": {
                    "max": {
                        "field": "deny"
                    }
                }
            }
        }
    ],
    "window_delay": {
        "period": {
            "interval": 3,
            "unit": "MINUTES"
        }
    },
    "forecast_interval": {
        "period": {
            "interval": 3,
            "unit": "MINUTES"
        }
    },
    "schema_version": 2,
    "horizon": 3,
    "history": 300,
    "category_field": ["host_nest.host2"],
}
```
{% include copy-curl.html %}

#### 示例响应 

```json
{
  "_id": "4WnXAYoBU2pVBal92lXD",
  "_version": 1,
  "forecaster": {
    "...": "Configuration (omitted)"
  }
}
```


---


## 验证预测器

**3.1 版本引入**
{: .label .label-purple }

使用此 API 验证预测器配置是否有效。您可以执行两种类型的验证：

- **仅配置验证**：检查配置在语法上是否正确并引用现有字段。
- **训练可行性验证**：执行全面验证以确保可以使用指定配置训练预测器。


### 端点

以下端点可用于验证预测器。

**仅配置验证**：

```http
POST _plugins/_forecast/forecasters/_validate
```

**训练可行性验证**：

```http
POST _plugins/_forecast/forecasters/_validate/model
```

### 请求正文

请求正文与用于创建预测器的请求正文相同。它必须至少包含以下必需字段：`name`、`time_field`、`indices`、`feature_attributes` 和 `forecast_interval`。

如果配置有效，响应返回一个空对象（`{}`）。如果配置无效，响应包含详细的错误消息。


### 示例请求：缺少 `forecast_interval`

以下请求显示了一个省略 `forecast_interval` 的无效预测器配置：

```json
POST _plugins/_forecast/forecasters/_validate
{
  "name": "invalid-forecaster",
  "time_field": "@timestamp",
  "indices": ["network-requests"],
  "feature_attributes": [
    {
      "feature_id": "deny_max",
      "feature_name": "deny max",
      "feature_enabled": true,
      "aggregation_query": {
        "deny_max": {
          "max": {
            "field": "deny"
          }
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

### 示例响应

```json
{
  "forecaster": {
    "forecast_interval": {
      "message": "Forecast interval should be set"
    }
  }
}
```


---

## 建议配置

**3.1 版本引入**
{: .label .label-purple }

根据数据的节奏和密度，返回一个或多个预测器参数（`forecast_interval`、`horizon`、`history`、`window_delay`）的适当值。


### 端点

```
POST _plugins/_forecast/forecasters/_suggest/<comma‑separated-types>
```

`types` 必须是 `forecast_interval`、`horizon`、`history` 或 `window_delay` 中的一个或多个。


### 示例请求：建议间隔

以下请求分析源数据并根据平均事件频率为预测器建议适当的 `forecast_interval` 值：

```
POST _plugins/_forecast/forecasters/_suggest/forecast_interval
{
  "name": "interval‑suggest",
  "time_field": "@timestamp",
  "indices": ["network-requests"],
  ...
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "interval": {
    "period": { "interval": 1, "unit": "Minutes" }
  }
}
```

---

## 获取预测器

**3.1 版本引入**
{: .label .label-purple }

检索预测器及其最近任务（可选）。

### 端点

```
GET _plugins/_forecast/forecasters/{forecaster_id}[?task=(true|false)]
```

### 示例请求：包含任务

以下请求返回有关预测器的元数据，以及（如果指定）有关其关联任务的详细信息：

```json
GET _plugins/_forecast/forecasters/d7-r1YkB_Z-sgDOKo3Z5?task=true
```
{% include copy-curl.html %}

响应包括 `forecaster`、`realtime_task` 和 `run_once_task` 部分。

---

## 更新预测器

**3.1 版本引入**
{: .label .label-purple }

更新现有预测器的配置。在进行更新之前，您必须停止任何活动的预测作业。

任何影响模型的更改（例如修改 `category_field`、`result_index` 或 `feature_attributes`）都会使 OpenSearch Dashboards 中显示的先前结果失效。

### 端点

```
PUT _plugins/_forecast/forecasters/{forecaster_id}
```


### 示例请求：更新名称、结果索引和类别字段

以下显示预测器 `forecaster-i1nwqooBLXq6T-gGbXI-` 的定义：

```json
{
    "_index": ".opensearch-forecasters",
    "_id": "forecaster-i1nwqooBLXq6T-gGbXI-",
    "_version": 1,
    "_seq_no": 0,
    "_primary_term": 1,
    "_score": 1.0,
    "_source": {
        "category_field": [
            "service"
        ],
        "description": "ok rate",
        "feature_attributes": [{
            "feature_id": "deny_max",
            "feature_enabled": true,
            "feature_name": "deny max",
            "aggregation_query": {
                "deny_max": {
                    "max": {
                        "field": "deny"
                    }
                }
            }
        }],
        "forecast_interval": {
            "period": {
                "unit": "Minutes",
                "interval": 1
            }
        },
        "schema_version": 2,
        "time_field": "@timestamp",
        "last_update_time": 1695084997949,
        "horizon": 24,
        "indices": [
            "network-requests"
        ],
        "window_delay": {
            "period": {
                "unit": "Seconds",
                "interval": 20
            }
        },
        "transform_decay": 1.0E-4,
        "name": "Second-Test-Forecaster-3",
        "filter_query": {
            "match_all": {
                "boost": 1.0
            }
        },
        "shingle_size": 8,
        "result_index": "opensearch-forecast-result-a"
    }
}
```

以下请求更新预测器的 `name`、`result_index` 和 `category_field` 属性：

```json
PUT localhost:9200/_plugins/_forecast/forecasters/forecast-i1nwqooBLXq6T-gGbXI-
{
    "name": "Second-Test-Forecaster-1",
    "description": "ok rate",
    "time_field": "@timestamp",
    "indices": [
        "network-requests"
    ],
    "feature_attributes": [
        {
            "feature_id": "deny_max",
            "feature_name": "deny max",
            "feature_enabled": true,
            "importance": 1,
            "aggregation_query": {
                "deny_max": {
                    "max": {
                        "field": "deny"
                    }
                }
            }
        }
    ],
    "window_delay": {
        "period": {
            "interval": 20,
            "unit": "SECONDS"
        }
    },
    "forecast_interval": {
        "period": {
            "interval": 1,
            "unit": "MINUTES"
        }
    },
    "ui_metadata": {
        "aabb": {
            "ab": "bb"
        }
    },
    "schema_version": 2,
    "horizon": 24,
    "category_field": ["service", "host"]
}
```
{% include copy-curl.html %}

---


## 删除预测器

**3.1 版本引入**  
{: .label .label-purple }

删除预测器配置。在删除之前，您必须停止任何关联的实时或一次性预测作业。如果作业仍在运行，API 返回 `400` 错误。

### 端点

```http
DELETE _plugins/_forecast/forecasters/{forecaster_id}
```

### 示例请求：删除预测器

以下请求使用其唯一 ID 删除预测器配置：

```http
DELETE _plugins/_forecast/forecasters/forecast-i1nwqooBLXq6T-gGbXI-
```
{% include copy-curl.html %}

---

## 启动预测器作业

**3.1 版本引入**  
{: .label .label-purple }

开始对预测器进行实时预测。

### 端点

```http
POST _plugins/_forecast/forecasters/{forecaster_id}/_start
```

### 示例请求：启动预测器作业

以下请求为指定的预测器启动实时预测：

```bash
POST _plugins/_forecast/forecasters/4WnXAYoBU2pVBal92lXD/_start
```
{% include copy-curl.html %}

#### 示例响应

```json
{ "_id": "4WnXAYoBU2pVBal92lXD" }
```

---

## 停止预测器作业

**3.1 版本引入**  
{: .label .label-purple }

停止对预测器进行实时预测。

### 端点
```http
POST _plugins/_forecast/forecasters/{forecaster_id}/_stop
```

### 示例请求：停止预测器作业

以下请求停止指定预测器的实时预测作业：

```bash
POST _plugins/_forecast/forecasters/4WnXAYoBU2pVBal92lXD/_stop
```
{% include copy-curl.html %}


---

## 运行一次分析

**3.1 版本引入**
{: .label .label-purple }

运行回测（历史）预测。在实时作业处于活动状态时无法运行。

### 端点
```http
POST _plugins/_forecast/forecasters/{forecaster_id}/_run_once
```

### 示例请求：运行回测预测

以下请求为指定的预测器启动一次性预测分析：

```bash
POST _plugins/_forecast/forecasters/{forecaster_id}/_run_once
```
{% include copy-curl.html %}

#### 示例响应

响应返回分配给一次性作业的任务 ID：

```json
{ "taskId": "vXZG85UBAlM4LplcKI0f" }
```

### 示例请求：按任务 ID 搜索预测结果

使用返回的 `taskId` 查询 `opensearch-forecast-results*` 索引以获取历史预测输出：

```json
GET opensearch-forecast-results*/_search?pretty
{
  "sort": {
    "data_end_time": "desc"
  },
  "size": 10,
  "query": {
    "bool": {
      "filter": [
        { "term": { "task_id": "vXZG85UBAlM4LplcKI0f" } },
        {
          "range": {
            "data_end_time": {
              "format": "epoch_millis",
              "gte": 1742585746033
            }
          }
        }
      ]
    }
  },
  "track_total_hits": true
}
```
{% include copy-curl.html %}

此查询返回与指定任务 ID 匹配的 10 个最新预测结果。


---

## 搜索预测器

**3.1 版本引入**  
{: .label .label-purple }

在存储预测器配置的 `.opensearch-forecasters` 系统索引上提供标准 `_search` 功能。您必须使用此 API 直接查询 `.opensearch-forecasters`，因为该索引是系统索引，无法通过常规 OpenSearch 查询访问。

### 端点

```http
GET _plugins/_forecast/forecasters/_search
```

### 示例请求：按索引进行通配符搜索

以下请求使用前导锚定通配符搜索源索引名称以 `network` 开头的预测器：

```json
GET _plugins/_forecast/forecasters/_search
{
  "query": {
    "wildcard": {
      "indices": {
        "value": "network*"
      }
    }
  }
}
```
{% include copy-curl.html %}

`network*` 匹配 `network`、`network-metrics`、`network_2025-06` 和类似的索引名称。

#### 示例响应

```json
{
  "took": 5,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [{
      "_index": ".opensearch-forecasters",
      "_id": "forecast-i1nwqooBLXq6T-gGbXI-",
      "_version": 1,
      "_seq_no": 0,
      "_primary_term": 1,
      "_score": 1.0,
      "_source": {
        "category_field": ["server"],
        "description": "ok rate",
        "feature_attributes": [{
          "feature_id": "deny_max",
          "feature_enabled": true,
          "feature_name": "deny max",
          "aggregation_query": {
            "deny_max": {
              "max": {
                "field": "deny"
              }
            }
          }
        }],
        "forecast_interval": {
          "period": {
            "unit": "Minutes",
            "interval": 1
          }
        },
        "schema_version": 2,
        "time_field": "@timestamp",
        "last_update_time": 1695084997949,
        "horizon": 24,
        "indices": ["network-requests"],
        "window_delay": {
          "period": {
            "unit": "Seconds",
            "interval": 20
          }
        },
        "transform_decay": 1.0E-4,
        "name": "Second-Test-Forecaster-3",
        "filter_query": {
          "match_all": {
            "boost": 1.0
          }
        },
        "shingle_size": 8
      }
    }]
  }
}
```

---

## 搜索任务

**3.1 版本引入**
{: .label .label-purple }

查询 `.opensearch-forecast-state` 索引中的任务。

### 端点

```http
GET _plugins/_forecast/forecasters/tasks/_search
```

### 示例请求：搜索之前的一次性任务

以下请求检索特定预测器的以前的一次性任务（不包括最近的任务），并按 `execution_start_time` 降序排序：

```json
GET _plugins/_forecast/forecasters/tasks/_search
{
  "from": 0,
  "size": 1000,
  "query": {
    "bool": {
      "filter": [
        { "term": { "forecaster_id": { "value": "m5apnooBHh7Wss2wewfW", "boost": 1.0 }}},
        { "term": { "is_latest": { "value": false, "boost": 1.0 }}},
        { "terms": {
            "task_type": [
              "RUN_ONCE_FORECAST_SINGLE_STREAM",
              "RUN_ONCE_FORECAST_HC_FORECASTER"
            ],
            "boost": 1.0
        }}
      ],
      "adjust_pure_negative": true,
      "boost": 1.0
    }
  },
  "sort": [
    { "execution_start_time": { "order": "desc" }}
  ]
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "took": 3,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": { "value": 1, "relation": "eq" },
    "max_score": null,
    "hits": [
      {
        "_index": ".opensearch-forecast-state",
        "_id": "4JaunooBHh7Wss2wOwcw",
        "_version": 3,
        "_seq_no": 5,
        "_primary_term": 1,
        "_score": null,
        "_source": {
          "last_update_time": 1694879344264,
          "execution_start_time": 1694879333168,
          "forecaster_id": "m5apnooBHh7Wss2wewfW",
          "state": "TEST_COMPLETE",
          "task_type": "RUN_ONCE_FORECAST_SINGLE_STREAM",
          "is_latest": false,
          "forecaster": {
            "description": "ok rate",
            "ui_metadata": { "aabb": { "ab": "bb" }},
            "feature_attributes": [
              {
                "feature_id": "deny_max",
                "feature_enabled": true,
                "feature_name": "deny max",
                "aggregation_query": {
                  "deny_max": {
                    "max": { "field": "deny" }
                  }
                }
              }
            ],
            "forecast_interval": {
              "period": {
                "unit": "Minutes",
                "interval": 1
              }
            },
            "schema_version": 2,
            "time_field": "@timestamp",
            "last_update_time": 1694879022036,
            "horizon": 24,
            "indices": [ "network-requests" ],
            "window_delay": {
              "period": {
                "unit": "Seconds",
                "interval": 20
              }
            },
            "transform_decay": 1.0E-4,
            "name": "Second-Test-Forecaster-5",
            "filter_query": { "match_all": { "boost": 1.0 }},
            "shingle_size": 8
          }
        },
        "sort": [ 1694879333168 ]
      }
    ]
  }
}
```

---

## 顶级预测器
**3.1 版本引入**
{: .label .label-purple }

根据内置或自定义指标，返回给定时间戳范围内的 *top-k* 实体。

### 端点

```http
POST _plugins/_forecast/forecasters/{forecaster_id}/results/_topForecasts
```

### 查询参数

支持以下查询参数。

| 名称                    | 类型        | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `split_by` | String | 必需 | 要分组的字段（例如 `service`）。 |
| `forecast_from` | Epoch‑ms | 必需 | 评估窗口中第一个预测的 `data_end_time`。 |
| `size` | Integer | 可选 | 要返回的桶数。默认为 `5`。 |
| `filter_by` | Enum | 必需 | 指定是使用内置查询还是自定义查询。必须是 `BUILD_IN_QUERY` 或 `CUSTOM_QUERY`。 |
| `build_in_query` | Enum | 可选 | 以下内置排名标准之一是必需的：<br> `MIN_CONFIDENCE_INTERVAL_WIDTH` -- 按最窄的预测置信区间（最精确）排序。<br> `MAX_CONFIDENCE_INTERVAL_WIDTH` -- 按最宽的预测置信区间（最不精确）排序。<br> `MIN_VALUE_WITHIN_THE_HORIZON` -- 按预测窗口内观察到的最低预测值排序。<br> `MAX_VALUE_WITHIN_THE_HORIZON` -- 按预测窗口内观察到的最高预测值排序。<br> `DISTANCE_TO_THRESHOLD_VALUE` -- 按预测值与用户定义阈值之间的差异排序。 |
| `threshold`、`relation_to_threshold` | Mixed | 条件性 | 仅在 `build_in_query` 为 `DISTANCE_TO_THRESHOLD_VALUE` 时才需要。 |
| `filter_query` | Query DSL | 可选 | 当 `filter_by=CUSTOM_QUERY` 时使用的自定义查询。 |
| `subaggregations` | Array | 可选 | 用于在每个桶内计算附加指标的嵌套聚合和排序选项列表。 |

### 示例请求：窄置信区间的内置查询

以下请求返回按最窄置信区间排名的顶级预测实体：

```json
POST _plugins/_forecast/forecasters/AG_3t4kBkYqqimCe86bP/results/_topForecasts
{
  "split_by": "service",
  "filter_by": "BUILD_IN_QUERY",
  "build_in_query": "MIN_CONFIDENCE_INTERVAL_WIDTH",
  "forecast_from": 1691008679297
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "buckets": [
    {
      "key": { "service": "service_6" },
      "doc_count": 1,
      "bucket_index": 0,
      "MIN_CONFIDENCE_INTERVAL_WIDTH": 27.655361
    },
    ...
  ]
}
```

### 示例请求：具有最窄置信区间的内置查询

以下请求返回预测值具有最窄置信区间的实体的排序列表。结果根据 `MIN_CONFIDENCE_INTERVAL_WIDTH` 指标按升序排列：

```json
POST _plugins/_forecast/forecasters/AG_3t4kBkYqqimCe86bP/results/_topForecasts
{
  "split_by": "service",
  "filter_by": "BUILD_IN_QUERY",
  "build_in_query": "MIN_CONFIDENCE_INTERVAL_WIDTH",
  "forecast_from": 1691008679297
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
    "buckets": [
        {
            "key": {
                "service": "service_6"
            },
            "doc_count": 1,
            "bucket_index": 0,
            "MIN_CONFIDENCE_INTERVAL_WIDTH": 27.655361
        },
        {
            "key": {
                "service": "service_4"
            },
            "doc_count": 1,
            "bucket_index": 1,
            "MIN_CONFIDENCE_INTERVAL_WIDTH": 1324.7734
        },
        {
            "key": {
                "service": "service_0"
            },
            "doc_count": 1,
            "bucket_index": 2,
            "MIN_CONFIDENCE_INTERVAL_WIDTH": 2211.0781
        },
        {
            "key": {
                "service": "service_2"
            },
            "doc_count": 1,
            "bucket_index": 3,
            "MIN_CONFIDENCE_INTERVAL_WIDTH": 3372.0469
        },
        {
            "key": {
                "service": "service_3"
            },
            "doc_count": 1,
            "bucket_index": 4,
            "MIN_CONFIDENCE_INTERVAL_WIDTH": 3980.2812
        }
    ]
}
```

### 示例请求：低于阈值距离的内置查询

以下请求根据 `DISTANCE_TO_THRESHOLD_VALUE` 指标返回预测值离指定阈值最远的顶级实体：

```http
POST _plugins/_forecast/AG_3t4kBkYqqimCe86bP/results/_topForecasts
{
  "split_by": "service",                      // 按"service"实体字段对预测进行分组
  "filter_by": "BUILD_IN_QUERY",              // 使用内置排名指标
  "build_in_query": "DISTANCE_TO_THRESHOLD_VALUE",
  "forecast_from": 1691008679297,             // 范围内第一个预测的 data_end_time
  "threshold": -82561.8,                      // 用户提供的阈值
  "relation_to_threshold": "LESS_THAN"        // 仅保留低于阈值的预测
}
```

#### 示例响应

`DISTANCE_TO_THRESHOLD_VALUE` 指标计算 `forecast_value – threshold`。由于 `relation_to_threshold` 为 `LESS_THAN`，API 仅返回负距离并按升序排序（最负的在前）。每个桶包括以下值：

- `doc_count`：匹配的预测点数。
- `DISTANCE_TO_THRESHOLD_VALUE`：预测范围内距阈值的最大距离。

以下响应返回 `DISTANCE_TO_THRESHOLD_VALUE`：

```json
{
  "buckets": [
    {
      "key": { "service": "service_5" },
      "doc_count": 18,
      "bucket_index": 0,
      "DISTANCE_TO_THRESHOLD_VALUE": -330387.12
    },
    ...
    {
      "key": { "service": "service_0" },
      "doc_count": 1,
      "bucket_index": 4,
      "DISTANCE_TO_THRESHOLD_VALUE": -83561.8
    }
  ]
}
```

### 示例请求：自定义查询和嵌套聚合

以下请求使用自定义查询按名称匹配服务，并按最高预测值对它们进行排名：

```json
POST _plugins/_forecast/AG_3t4kBkYqqimCe86bP/results/_topForecasts
{
  "split_by": "service",
  "forecast_from": 1691018993776,
  "filter_by": "CUSTOM_QUERY",
  "filter_query": {
    "nested": {
      "path": "entity",
      "query": {
        "bool": {
          "must": [
            { "term": { "entity.name": "service" } },
            { "wildcard": { "entity.value": "User*" } }
          ]
        }
      }
    }
  },
  "subaggregations": [
    {
      "aggregation_query": {
        "forecast_value_max": {
          "max": { "field": "forecast_value" }
        }
      },
      "order": "DESC"
    }
  ]
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "buckets": [
    {
      "key": { "service": "UserAuthService" },
      "doc_count": 24,
      "bucket_index": 0,
      "forecast_value_max": 269190.38
    },
    ...
  ]
}
```
---

## 预测器配置文件

**3.1 版本引入**  
{: .label .label-purple }

返回执行时状态，例如初始化进度、按实体的模型元数据和错误。此 API 对于在运行时检查预测器间隔非常有用。

### 端点

```http
GET _plugins/_forecast/forecasters/{forecaster_id}/_profile[/{type1},{type2}][?_all=true]
```

您可以检索特定的配置文件类型，或使用 `_all` 查询参数请求所有可用类型。

支持以下配置文件类型：

- `state`
- `error`
- `coordinating_node`
- `total_size_in_bytes`
- `init_progress`
- `models`
- `total_entities`
- `active_entities`
- `forecast_task`

如果在请求正文中包含 `entity` 数组，则配置文件仅限于该实体。

### 示例请求：具有实体过滤器的默认配置文件

以下请求返回指定实体的默认配置文件类型（`state` 和 `error`）：

```http
GET _plugins/_forecast/forecasters/tLch1okBCBjX5EchixQ8/_profile
{
  "entity": [
    {
      "name": "service",
      "value": "app_1"
    },
    {
      "name": "host",
      "value": "server_2"
    }
  ]
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "state": "RUNNING"
}
```

### 示例请求：多种配置文件类型

以下请求检索 `init_progress`、`error`、`total_entities` 和 `state` 配置文件类型：

```http
GET _plugins/_forecast/forecasters/mZ6P0okBTUNS6IWgvpwo/_profile/init_progress,error,total_entities,state
```
{% include copy-curl.html %}

### 示例请求：所有配置文件类型

以下请求返回所有可用的配置文件类型：

```http
GET _plugins/_forecast/forecasters/d7-r1YkB_Z-sgDOKo3Z5/_profile?_all=true&pretty
```
{% include copy-curl.html %}


---

## 预测器统计信息
**3.1 版本引入**  
{: .label .label-purple }

返回集群级别或节点级别的统计信息，包括预测器数量、模型计数、请求计数器以及内部预测索引的健康状况。

### 端点

```http
GET _plugins/_forecast/stats
GET _plugins/_forecast/{node_id}/stats
GET _plugins/_forecast/stats/{stat_name}
```

### 示例请求：检索所有统计信息

以下请求检索所有预测器的集群级别统计信息，包括计数、模型信息和索引状态：

```http
GET _plugins/_forecast/stats
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "hc_forecaster_count": 1,
  "forecast_results_index_status": "yellow",
  "forecast_models_checkpoint_index_status": "yellow",
  "single_stream_forecaster_count": 1,
  "forecastn_state_status": "yellow",
  "forecaster_count": 2,
  "job_index_status": "yellow",
  "config_index_status": "yellow",
  "nodes": {
    "8B2S4ClnRFK3GTjO45bwrw": {
      "models": [
        {
          "model_type": "rcf_caster",
          "last_used_time": 1692245336895,
          "model_id": "Doj0AIoBEU5Xd2ccoe_9_entity_SO2kPi_PAMsvThWyE-zYHg",
          "last_checkpoint_time": 1692233157256,
          "entity": [
            { "name": "host_nest.host2", "value": "server_2" }
          ]
        }
      ],
      "forecast_hc_execute_request_count": 204,
      "forecast_model_corruption_count": 0,
      "forecast_execute_failure_count": 0,
      "model_count": 4,
      "forecast_execute_request_count": 409,
      "forecast_hc_execute_failure_count": 0
    }
  }
}
```

### 示例请求：检索特定节点的统计信息

以下请求检索由节点 ID 标识的特定节点的预测器统计信息：

```http
GET _plugins/_forecast/8B2S4ClnRFK3GTjO45bwrw/stats
```
{% include copy-curl.html %}

### 示例请求：检索高基数请求的总数

以下请求检索所有节点上高基数预测器请求的总数：

```http
GET _plugins/_forecast/stats/forecast_hc_execute_request_count
```
{% include copy-curl.html %}

### 示例请求：检索特定节点的高基数请求计数

以下请求检索特定节点执行的高基数预测器请求数：

```http
GET _plugins/_forecast/0ZpL8WEYShy-qx7hLJQREQ/stats/forecast_hc_execute_request_count/
```
{% include copy-curl.html %}


---

## 预测器信息
**3.1 版本引入**
{: .label .label-purple }

返回表示集群中预测器配置总数的单个整数，或检查是否存在满足给定搜索条件的预测器。


### 端点
```http
GET _plugins/_forecast/forecasters/count
GET _plugins/_forecast/forecasters/match?name={forecaster_name}
```

### 示例请求：计算预测器

以下请求返回当前存储在集群中的预测器配置数：

```http
GET _plugins/_forecast/forecasters/count
```
{% include copy-curl.html %}

### 示例响应

```json
{
  "count": 2,
  "match": false
}
```

### 示例请求：匹配预测器名称

以下请求查找名为 `Second-Test-Forecaster-3` 的预测器：

```http
GET _plugins/_forecast/forecasters/match?name=Second-Test-Forecaster-3
```
{% include copy-curl.html %}

### 示例响应：找到匹配

```json
{
  "count": 0,
  "match": true
}
```

### 示例响应：未找到匹配

```json
{
  "count": 0,
  "match": false
}
```
