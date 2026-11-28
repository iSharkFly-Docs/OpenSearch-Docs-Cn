---
layout: default
title: aggregate
parent: 处理器
grand_parent: 管道
nav_order: 41
---

# aggregate

`aggregate` 处理器根据 `identification_keys` 的值对事件进行分组。然后，处理器对每个组执行操作，帮助减少不必要的日志量并随时间创建聚合日志。你可以使用现有操作或使用 Java 代码创建自己的自定义聚合。


## 配置

下表描述了可用于配置 `aggregate` 处理器的选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
identification_keys | 是 | 列表 | 用于对事件进行分组的无序列表。具有与这些键相同值的事件被放入同一组。如果事件不包含某个 `identification_keys`，则该键的值被视为等于 `null`。至少需要一个 identification_key（例如 `["sourceIp", "destinationIp", "port"]`）。
action | 是 | AggregateAction | 要对每个组执行的操作。必须提供[可用聚合操作](#可用聚合操作)之一，或者你可以创建自定义聚合操作。`remove_duplicates` 和 `put_all` 是可用的操作。有关更多信息，请参阅[创建新的聚合操作](https://github.com/opensearch-project/data-prepper/tree/main/data-prepper-plugins/aggregate-processor#creating-new-aggregate-actions)。
group_duration | 否 | 字符串 | 组在自动结束之前应存在的时间量。支持 ISO_8601 表示法字符串（"PT20.345S"、"PT15M" 等）以及秒（`"60s"`）和毫秒（`"1500ms"`）的简单表示法。默认值为 `180s`。

## 可用聚合操作

使用以下聚合操作确定 `aggregate` 处理器如何处理每个组中的事件。

### remove_duplicates 

`remove_duplicates` 操作立即处理组的第一个事件，并丢弃源中与第一个事件重复的任何事件。例如，当使用 `identification_keys: ["sourceIp", "destination_ip"]` 时：

1. `remove_duplicates` 操作处理 `{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "status": 200 }`，这是源中的第一个事件。
2. Data Prepper 丢弃 `{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "bytes": 1000 }` 事件，因为 `sourceIp` 和 `destinationIp` 与源中的第一个事件匹配。
3. `remove_duplicates` 操作处理下一个事件 `{ "sourceIp": "127.0.0.2", "destinationIp": "192.168.0.1", "bytes": 1000 }`。因为 `sourceIp` 与组的第一个事件不同，Data Prepper 基于该事件创建一个新组。

### put_all

`put_all` 操作通过覆盖现有键和添加新键来组合属于同一组的事件，类似于 Java 的 `Map.putAll`。该操作丢弃组成合并事件的所有事件。例如，当使用 `identification_keys: ["sourceIp", "destination_ip"]` 时，`put_all` 操作处理以下三个事件：

```
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "status": 200 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "bytes": 1000 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "http_verb": "GET" }
```

然后该操作将事件合并为一个。管道接着使用以下合并后的事件：

```
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "status": 200, "bytes": 1000, "http_verb": "GET" }
```

### count

`count` 事件计算属于同一组的事件，并生成一个包含 `identification_keys` 值和计数（表示新事件数量）的新事件。你可以使用以下配置选项自定义处理器：


 * `count_key`：用于存储计数的键。默认名称为 `aggr._count`。
* `start_time_key`：用于存储开始时间的键。默认名称为 `aggr._start_time`。
* `output_format`：聚合事件的格式。
     * `otel_metrics`：默认输出格式。以 OTel 指标 SUM 类型输出，计数作为值。
    * `raw` - 生成一个 JSON 对象，`count_key` 字段的值为计数，`start_time_key` 字段的值为聚合开始时间。

例如，当使用 `identification_keys: ["sourceIp", "destination_ip"]` 时，`count` 操作计数并处理以下事件：

```json
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "status": 200 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "status": 503 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "status": 400 }
```

处理器创建以下事件：

```json
{"isMonotonic":true,"unit":"1","aggregationTemporality":"AGGREGATION_TEMPORALITY_DELTA","kind":"SUM","name":"count","description":"Number of events","startTime":"2022-12-02T19:29:51.245358486Z","time":"2022-12-02T19:30:15.247799684Z","value":3.0,"sourceIp":"127.0.0.1","destinationIp":"192.168.0.1"}
```

### histogram

`histogram` 操作聚合属于同一组的事件，并基于配置的 `key` 生成一个包含 `identification_keys` 值和聚合事件直方图的新事件。直方图包含事件数量、总和、桶、桶计数，以及可选的对应于 `key` 的值的最小值和最大值。该操作丢弃组成合并事件的所有事件。

你可以使用以下配置选项自定义处理器：

* `key`：直方图生成的事件中字段的名称。
* `generated_key_prefix`：聚合事件中创建的所有字段使用的 `key_prefix`。有前缀可确保直方图事件的名称不与事件中的字段名称冲突。
* `units`：`key` 中值的单位。
* `record_minmax`：布尔值，指示直方图是否应包含聚合中值的最小值和最大值。
* `buckets`：指示直方图中桶的桶列表（`double` 类型的值）。
* `output_format`：聚合事件的格式。
    * `otel_metrics`：默认输出格式。以 OTel 指标 SUM 类型输出，计数作为值。
    * `raw`：生成一个 JSON 对象，`count_key` 字段的值为计数，`start_time_key` 字段的值为聚合开始时间。


例如，当使用 `identification_keys: ["sourceIp", "destination_ip", "request"]`、`key: latency` 和 `buckets: [0.0, 0.25, 0.5]` 时，`histogram` 操作处理以下事件：

```
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "request" : "/index.html", "latency": 0.2 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "request" : "/index.html", "latency": 0.55}
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "request" : "/index.html", "latency": 0.25 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "request" : "/index.html", "latency": 0.15 }
```

然后处理器创建以下事件：

```json
{"max":0.55,"kind":"HISTOGRAM","buckets":[{"min":-3.4028234663852886E38,"max":0.0,"count":0},{"min":0.0,"max":0.25,"count":2},{"min":0.25,"max":0.50,"count":1},{"min":0.50,"max":3.4028234663852886E38,"count":1}],"count":4,"bucketCountsList":[0,2,1,1],"description":"Histogram of latency in the events","sum":1.15,"unit":"seconds","aggregationTemporality":"AGGREGATION_TEMPORALITY_DELTA","min":0.15,"bucketCounts":4,"name":"histogram","startTime":"2022-12-14T06:43:40.848762215Z","explicitBoundsCount":3,"time":"2022-12-14T06:44:04.852564623Z","explicitBounds":[0.0,0.25,0.5],"request":"/index.html","sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "key": "latency"}
```

### rate_limiter

`rate_limiter` 操作控制每秒聚合的事件数量。默认情况下，如果 `rate_limiter` 接收到的事件超过配置允许的数量，它会阻止 `aggregate` 处理器运行。你可以使用 `when_exceeds` 配置选项覆盖触发 `rate_limited` 的事件数量。

你可以使用以下配置选项自定义处理器：

* `events_per_second`：每秒允许的事件数量。
* `when_exceeds`：指示当接收到的事件数量大于每秒允许的事件数量时 `rate_limiter` 采取的操作。默认值为 `block`，它在达到每秒允许的最大事件数量后阻止处理器运行，直到下一秒。或者，`drop` 选项丢弃该秒内接收到的多余事件。

例如，如果 `events_per_second` 设置为 `1` 且 `when_exceeds` 设置为 `drop`，该操作在一秒时间间隔内接收到以下事件时尝试处理：

```json
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "status": 200 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "bytes": 1000 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "http_verb": "GET" }
```

以下事件被处理，但所有其他事件被忽略，因为 `rate_limiter` 阻止了它们：

```json
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "status": 200 }
```

如果 `when_exceeds` 设置为 `drop`，所有三个事件都会被处理。

### percent_sampler

`percent_sampler` 操作根据事件的百分比控制聚合的事件数量。该操作丢弃未包含在百分比中的任何事件。

你可以使用 `percent` 配置设置事件的百分比，它指示在一秒间隔内处理的事件百分比（0%--100%）。

例如，如果 percent 设置为 `50`，该操作在一秒间隔内尝试处理以下事件：

```
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "bytes": 2500 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "bytes": 500 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "bytes": 1000 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "bytes": 3100 }
```

管道处理 50% 的事件，丢弃其他事件，并且不生成新事件：

```
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "bytes": 500 }
{ "sourceIp": "127.0.0.1", "destinationIp": "192.168.0.1", "bytes": 3100 }
```

## 指标

下表描述了常见的 [Abstract processor](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-api/src/main/java/org/opensearch/dataprepper/model/processor/AbstractProcessor.java) 指标。

| 指标名称 | 类型 | 描述 |
| ------------- | ---- | -----------|
| `recordsIn` | 计数器 | 表示进入管道组件的记录的指标。 |
| `recordsOut` | 计数器 | 表示从管道组件输出的记录的指标。 |
| `timeElapsed` | 计时器 | 表示管道组件执行期间经过时间的指标。 |


`aggregate` 处理器包括以下自定义指标。

**计数器**

* `actionHandleEventsOut`：从 `handleEvent` 调用返回到配置的[操作](https://github.com/opensearch-project/data-prepper/tree/main/data-prepper-plugins/aggregate-processor#action)的事件数量。
* `actionHandleEventsDropped`：未从 `handleEvent` 调用返回到配置的[操作](https://github.com/opensearch-project/data-prepper/tree/main/data-prepper-plugins/aggregate-processor#action)的事件数量。
* `actionHandleEventsProcessingErrors`：对配置的[操作](https://github.com/opensearch-project/data-prepper/tree/main/data-prepper-plugins/aggregate-processor#action)的 `handleEvent` 调用导致错误的次数。
* `actionConcludeGroupEventsOut`：从 `concludeGroup` 调用返回到配置的[操作](https://github.com/opensearch-project/data-prepper/tree/main/data-prepper-plugins/aggregate-processor#action)的事件数量。
* `actionConcludeGroupEventsDropped`：未从 `condludeGroup` 调用返回到配置的[操作](https://github.com/opensearch-project/data-prepper/tree/main/data-prepper-plugins/aggregate-processor#action)的事件数量。
* `actionConcludeGroupEventsProcessingErrors`：对配置的[操作](https://github.com/opensearch-project/data-prepper/tree/main/data-prepper-plugins/aggregate-processor#action)的 `concludeGroup` 调用导致错误的次数。

**仪表**

* `currentAggregateGroups`：当前组的数量。当组结束时此仪表减少，当事件启动创建新组时增加。
