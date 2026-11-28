---
layout: default
title: service_map 
parent: 处理器
grand_parent: 管道
nav_order: 95
---

# service_map

`service_map` 处理器使用 OpenTelemetry 数据创建分布式服务映射，以便在 OpenSearch Dashboards 中进行可视化。

## 配置

下表描述了可用于配置 `service_map` 处理器的选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
window_duration | 否 | 整数 | 表示评估服务映射关系的固定时间窗口（以秒为单位）。默认值为 180。

<!---## Configuration

Content will be added to this section.--->

## 指标

下表描述了常见的 [Abstract processor](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-api/src/main/java/org/opensearch/dataprepper/model/processor/AbstractProcessor.java) 指标。

| 指标名称 | 类型 | 描述 |
| ------------- | ---- | -----------|
| `recordsIn` | 计数器 | 表示进入管道组件的记录的指标。 |
| `recordsOut` | 计数器 | 表示从管道组件输出的记录的指标。 |
| `timeElapsed` | 计时器 | 表示管道组件执行期间经过时间的指标。 |

`service-map-stateful` 处理器包括以下自定义指标：

* `traceGroupCacheCount`：跟踪组缓存中的跟踪组数量。
* `spanSetCount`：span 集合中的 span 集数量。
