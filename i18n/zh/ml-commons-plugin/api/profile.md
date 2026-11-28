---
layout: default
title: 性能分析
parent: ML Commons API
nav_order: 40
---

# 性能分析

性能分析 API 操作返回 ML 任务和模型的运行时信息。性能分析操作可以帮助在运行时调试模型问题。

## 返回的请求数量

默认情况下，性能分析 API 监控最近 100 个请求。要更改监控请求的数量，请更新以下集群设置：

```json
PUT _cluster/settings
{
  "persistent" : {
    "plugins.ml_commons.monitoring_request_count" : 1000000 
  }
}
```

要清除所有监控请求，请将 `plugins.ml_commons.monitoring_request_count` 设置为 `0`。

## 路径和 HTTP 方法

```json
GET /_plugins/_ml/profile
GET /_plugins/_ml/profile/models
GET /_plugins/_ml/profile/models/<model_id>
GET /_plugins/_ml/profile/tasks
GET /_plugins/_ml/profile/tasks/<task_id>
```

## 路径参数

参数 | 数据类型 | 描述
:--- | :--- | :---
`model_id` | 字符串 | 返回特定模型的运行时数据。您可以提供多个模型 ID（以逗号分隔）来检索多个模型的性能分析信息。
`task_id`| 字符串 | 返回特定任务的运行时数据。您可以提供多个任务 ID（以逗号分隔）来检索多个任务的性能分析信息。

### 请求字段

所有性能分析请求体字段都是可选的。

字段 | 数据类型 | 描述
:--- | :--- | :--- 
`node_ids` | 字符串 | 返回特定节点的所有任务和性能分析信息。
`model_ids` | 字符串 | 返回特定模型的运行时数据。您可以串联多个模型 ID 来返回多个模型的性能分析信息。
`task_ids` | 字符串 | 返回特定任务的运行时数据。您可以串联多个任务 ID 来返回多个任务的性能分析信息。
`return_all_tasks` | 布尔值 | 确定请求是否返回所有任务。设置为 `false` 时，响应中将不包含任务性能分析信息。
`return_all_models` | 布尔值 | 确定性能分析请求是否返回所有模型。设置为 `false` 时，响应中将不包含模型性能分析信息。

#### 请求示例：返回特定节点上的所有任务和模型

```json
GET /_plugins/_ml/profile
{
  "node_ids": ["KzONM8c8T4Od-NoUANQNGg"],
  "return_all_tasks": true,
  "return_all_models": true
}
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "nodes" : {
    "qTduw0FJTrmGrqMrxH0dcA" : { # 节点 ID
      "models" : {
        "WWQI44MBbzI2oUKAvNUt" : { # 模型 ID
          "worker_nodes" : [ # 路由表
            "KzONM8c8T4Od-NoUANQNGg"
          ]
        }
      }
    },
    ...
    "KzONM8c8T4Od-NoUANQNGg" : { # 节点 ID
      "models" : {
        "WWQI44MBbzI2oUKAvNUt" : { # 模型 ID
          "model_state" : "DEPLOYED", # 模型状态
          "predictor" : "org.opensearch.ml.engine.algorithms.text_embedding.TextEmbeddingModel@592814c9",
          "worker_nodes" : [ # 路由表
            "KzONM8c8T4Od-NoUANQNGg"
          ],
          "predict_request_stats" : { # 此节点上的预测请求统计
            "count" : 2, # 此节点上的总预测请求数
            "max" : 89.978681, # 最大延迟（毫秒）
            "min" : 5.402,
            "average" : 47.6903405,
            "p50" : 47.6903405,
            "p90" : 81.5210129,
            "p99" : 89.13291418999998
          }
        }
      }
    },
    ...
  }
}
```
