---
layout: default
title: 处理管道失败
nav_order: 15
redirect_from:
  - /api-reference/ingest-apis/pipeline-failures/
---

# 处理管道失败
**1.0 版本引入**
{: .label .label-purple }

每个摄取管道由一系列按顺序应用于文档的处理器组成。如果某个处理器失败，整个管道将失败。你有两个选项来处理失败：

- **使整个管道失败：**如果某个处理器失败，整个管道将失败，文档将不会被索引。
- **使当前处理器失败并继续执行下一个处理器：**如果你希望即使其中一个处理器失败也能继续处理文档，这会很有用。

默认情况下，如果某个处理器失败，摄取管道会停止。如果你希望管道在处理器失败时继续运行，可以在创建管道时将该处理器的 `ignore_failure` 参数设置为 `true`：

```json
PUT _ingest/pipeline/my-pipeline/
{
  "description": "将 'provider' 字段重命名为 'cloud.provider'",
  "processors": [
    {
      "rename": {
        "field": "provider",
        "target_field": "cloud.provider",
        "ignore_failure": true
      }
    }
  ]
}
```
{% include copy-curl.html %}

你可以指定 `on_failure` 参数，使其在处理器失败后立即运行。如果你指定了 `on_failure`，即使 `on_failure` 配置为空，OpenSearch 也会运行管道中的其他处理器：

```json
PUT _ingest/pipeline/my-pipeline/
{
  "description": "向文档添加时间戳",
  "processors": [
    {
      "date": {
        "field": "timestamp_field",
        "formats": ["yyyy-MM-dd HH:mm:ss"],
        "target_field": "@timestamp",
        "on_failure": [
          {
            "set": {
              "field": "ingest_error",
              "value": "failed"
            }
          }
        ]
      }
    }
  ]
}
```
{% include copy-curl.html %}

如果处理器失败，OpenSearch 会记录失败并继续运行搜索管道中的所有剩余处理器。要检查是否有任何失败，可以使用[摄取管道指标]({{site.url}}{{site.baseurl}}/api-reference/ingest-apis/pipeline-failures/#ingest-pipeline-metrics)。
{: tip}

## 摄取管道指标

要查看摄取管道指标，请使用[节点统计 API]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/nodes-stats/)：

```json
GET /_nodes/stats/ingest?filter_path=nodes.*.ingest
```
{% include copy-curl.html %}

响应包含所有摄取管道的统计信息，例如：

```json
 {
  "nodes": {
    "iFPgpdjPQ-uzTdyPLwQVnQ": {
      "ingest": {
        "total": {
          "count": 28,
          "time_in_millis": 82,
          "current": 0,
          "failed": 9
        },
        "pipelines": {
          "user-behavior": {
            "count": 5,
            "time_in_millis": 0,
            "current": 0,
            "failed": 0,
            "processors": [
              {
                "append": {
                  "type": "append",
                  "stats": {
                    "count": 5,
                    "time_in_millis": 0,
                    "current": 0,
                    "failed": 0
                  }
                }
              }
            ]
          },
           "remove_ip": {
            "count": 5,
            "time_in_millis": 9,
            "current": 0,
            "failed": 2,
            "processors": [
              {
                "remove": {
                  "type": "remove",
                  "stats": {
                    "count": 5,
                    "time_in_millis": 8,
                    "current": 0,
                    "failed": 2
                  }
                }
              }
            ]
          }
        }
      }
    }
  }
}
```

**排查摄取管道失败：**你应该做的第一件事是检查日志，看看是否有任何错误或警告可以帮助你确定失败的原因。OpenSearch 日志包含有关失败的摄取管道的信息，包括失败的处理器和失败原因。
{: .tip}
