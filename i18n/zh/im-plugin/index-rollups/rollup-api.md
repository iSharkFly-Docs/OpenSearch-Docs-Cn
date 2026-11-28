---
layout: default
title: 索引滚动 API
parent: 索引滚动
nav_order: 9
---

# 索引滚动 API

使用索引滚动操作可以通过编程方式管理索引滚动作业。

---

#### 目录
- TOC
{:toc}


---

## 创建或更新索引滚动作业
引入版本 1.0
{: .label .label-purple }

创建或更新索引滚动作业。
你必须提供 `seq_no` 和 `primary_term` 参数。

#### 请求

```json
PUT _plugins/_rollup/jobs/<rollup_id> // 创建
PUT _plugins/_rollup/jobs/<rollup_id>?if_seq_no=1&if_primary_term=1 // 更新
{
  "rollup": {
    "source_index": "nyc-taxi-data",
    "target_index": "rollup-nyc-taxi-data",
    "schedule": {
      "interval": {
        "period": 1,
        "unit": "Days"
      }
    },
    "description": "示例滚动作业",
    "enabled": true,
    "page_size": 200,
    "delay": 0,
    "roles": [
      "rollup_all",
      "nyc_taxi_all",
      "example_rollup_index_all"
    ],
    "continuous": false,
    "dimensions": [
      {
        "date_histogram": {
          "source_field": "tpep_pickup_datetime",
          "fixed_interval": "1h",
          "timezone": "America/Los_Angeles"
        }
      },
      {
        "terms": {
          "source_field": "PULocationID"
        }
      }
    ],
    "metrics": [
      {
        "source_field": "passenger_count",
        "metrics": [
          {
            "avg": {}
          },
          {
            "sum": {}
          },
          {
            "max": {}
          },
          {
            "min": {}
          },
          {
            "value_count": {}
          }
        ]
      }
    ]
  }
}
```

你可以指定以下选项。

选项 | 描述 | 类型 | 必需
:--- | :--- |:--- |:--- |
`source_index` | 检测器的名称。 | 字符串 | 是
`target_index` | 指定滚动数据摄取到的目标索引。你可以创建新的目标索引或使用现有索引。目标索引不能是原始数据和滚动数据的组合。此字段支持动态生成的索引名称，如 {% raw %}`rollup_{{ctx.source_index}}`{% endraw %}，其中 `source_index` 不能包含通配符。 | 字符串 | 是
`schedule` | 索引滚动作业的计划，可以是间隔或 cron 表达式。 | 对象 | 是
`schedule.interval` | 指定滚动作业的执行频率。 | 对象 | 否
`schedule.interval.start_time` | 间隔的开始时间。 | 时间戳 | 是
`schedule.interval.period` | 定义间隔周期。 | 字符串 | 是
`schedule.interval.unit` | 指定间隔的时间单位。 | 字符串 | 是
`schedule.interval.cron` | 可选地，指定一个 cron 表达式来定义滚动频率。 | 列表 | 否
`schedule.interval.cron.expression` | 指定 Unix cron 表达式。 | 字符串 | 是
`schedule.interval.cron.timezone` | 按 IANA 时区数据库定义指定时区。默认为 UTC。 | 字符串 | 否
`description` | 可选地，描述滚动作业。 | 字符串 | 否
`enabled` | 当为 true 时，索引滚动作业被调度。默认为 true。 | 布尔值 | 是
`continuous` | 指定索引滚动作业是永久持续滚动数据还是只执行一次当前数据集然后停止。默认为 false。 | 布尔值 | 是
`error_notification` | 设置错误通知的 Mustache 消息模板。例如，如果索引滚动作业失败，系统会向 Slack 频道发送消息。 | 对象 | 否
`page_size` | 指定滚动期间每次分页的桶数。 | 数字 | 是
`delay` | 延迟索引滚动作业执行的毫秒数。 | 长整数 | 否
`dimensions` | 指定聚合以创建滚动时间窗口的维度。支持的组有 `terms`、`histogram` 和 `date_histogram`。有关更多信息，请参阅[桶聚合]({{site.url}}{{site.baseurl}}/opensearch/bucket-agg)。 | 数组 | 是
`metrics` | 指定表示你要计算的字段和指标的对象列表。支持的指标有 `sum`、`max`、`min`、`value_count` 和 `avg`。有关更多信息，请参阅[指标聚合]({{site.url}}{{site.baseurl}}/opensearch/metric-agg)。 | 数组 | 否


#### 示例响应

```json
{
  "_id": "<rollup_id>",
  "_version": 3,
  "_seq_no": 1,
  "_primary_term": 1,
  "rollup": {
    "rollup_id": "<rollup_id>",
    "enabled": true,
    "schedule": {
      "interval": {
        "start_time": 1680159934649,
        "period": 1,
        "unit": "Days",
        "schedule_delay": 0
      }
    },
    "last_updated_time": 1680159934649,
    "enabled_time": 1680159934649,
    "description": "示例滚动作业",
    "schema_version": 17,
    "source_index": "nyc-taxi-data",
    "target_index": "rollup-nyc-taxi-data",
    "metadata_id": null,
    "page_size": 200,
    "delay": 0,
    "continuous": false,
    "dimensions": [
      {
        "date_histogram": {
          "fixed_interval": "1h",
          "source_field": "tpep_pickup_datetime",
          "target_field": "tpep_pickup_datetime",
          "timezone": "America/Los_Angeles"
        }
      },
      {
        "terms": {
          "source_field": "PULocationID",
          "target_field": "PULocationID"
        }
      }
    ],
    "metrics": [
      {
        "source_field": "passenger_count",
        "metrics": [
          {
            "avg": {}
          },
          {
            "sum": {}
          },
          {
            "max": {}
          },
          {
            "min": {}
          },
          {
            "value_count": {}
          }
        ]
      }
    ]
  }
}
```


## 获取索引滚动作业
引入版本 1.0
{: .label .label-purple }

根据 `rollup_id` 返回索引滚动作业的所有信息。

#### 请求

```json
GET _plugins/_rollup/jobs/<rollup_id>
```


#### 示例响应

```json
{
  "_id": "my_rollup",
  "_seqNo": 1,
  "_primaryTerm": 1,
  "rollup": { ... }
}
```


---

## 删除索引滚动作业
引入版本 1.0
{: .label .label-purple }

根据 `rollup_id` 删除索引滚动作业。

#### 请求

```json
DELETE _plugins/_rollup/jobs/<rollup_id>
```

#### 示例响应

```json
200 OK
```

---


## 启动或停止索引滚动作业
引入版本 1.0
{: .label .label-purple }

启动或停止索引滚动作业。

#### 请求

```json
POST _plugins/_rollup/jobs/<rollup_id>/_start
POST _plugins/_rollup/jobs/<rollup_id>/_stop
```


#### 示例响应

```json
200 OK
```


---

## 解释索引滚动作业
引入版本 1.0
{: .label .label-purple }

返回有关索引滚动作业及其当前进度的详细元数据信息。

#### 请求

```json
GET _plugins/_rollup/jobs/<rollup_id>/_explain
```


#### 示例响应

```json
{
  "example_rollup": {
    "rollup_id": "example_rollup",
    "last_updated_time": 1602014281,
    "continuous": {
      "next_window_start_time": 1602055591,
      "next_window_end_time": 1602075591
    },
    "status": "running",
    "failure_reason": null,
    "stats": {
      "pages_processed": 342,
      "documents_processed": 489359,
      "rollups_indexed": 3420,
      "index_time_in_ms": 30495,
      "search_time_in_ms": 584922
    }
  }
}
```
