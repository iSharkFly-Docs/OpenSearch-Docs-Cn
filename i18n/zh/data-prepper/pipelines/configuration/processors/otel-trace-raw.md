---
layout: default
title: otel_trace 
parent: 处理器
grand_parent: 管道
nav_order: 75
---

# otel_trace

`otel_trace` 处理器通过状态缓存每个 `traceId` 的根 span 信息来补全所有传入 Data Prepper span 记录中的跟踪组相关字段。

## 参数

此处理器包括以下参数。

* `traceGroup`：根 span 名称
* `endTime`：整个跟踪的结束时间，采用国际标准化组织 (ISO) 8601 格式
* `durationInNanos`：整个跟踪的持续时间（以纳秒为单位）
* `statusCode`：整个跟踪的状态代码（以纳秒为单位）

## 配置

下表描述了可用于配置 `otel_trace` 处理器的选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
trace_flush_interval | 否 | 整数 | 表示刷新所有没有任何根 span 的后代 span 的时间间隔（以秒为单位）。默认值为 180。


## 指标

下表描述了常见的 [Abstract processor](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-api/src/main/java/org/opensearch/dataprepper/model/processor/AbstractProcessor.java) 指标。

| 指标名称 | 类型 | 描述 |
| ------------- | ---- | -----------|
| `recordsIn` | 计数器 | 表示进入管道组件的记录的指标。 |
| `recordsOut` | 计数器 | 表示从管道组件输出的记录的指标。 |
| `timeElapsed` | 计时器 | 表示管道组件执行期间经过时间的指标。 |

`otel_trace` 处理器包括以下自定义指标：

* `traceGroupCacheCount`：跟踪组缓存中的跟踪组数量。
* `spanSetCount`：span 集合中的 span 集数量。
