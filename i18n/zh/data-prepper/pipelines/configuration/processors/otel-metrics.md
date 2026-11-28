---
layout: default
title: otel_metrics
parent: 处理器
grand_parent: 管道
nav_order: 72
---

# otel_metrics 

`otel_metrics` 处理器将从 [OTel 指标源]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/otel-metrics-source/)发送的 `ExportMetricsServiceRequest` 记录集合序列化为字符串记录集合。

## 用法

要开始使用，请将以下处理器添加到你的 `pipeline.yaml` 配置文件：

``` yaml
processor:
    - otel_metrics_raw_processor:
```
{% include copy.html %}

## 配置

你可以使用以下可选参数配置直方图桶及其默认值。直方图通过将数据分组到桶中来显示数值数据。你可以使用直方图桶查看按总事件计数和所有事件的聚合总和组织的事件集。有关更多详细信息，请参阅 [OpenTelemetry Histograms](https://opentelemetry.io/docs/reference/specification/metrics/data-model/#histogram)。

| 参数 | 默认值 | 描述 |
| :---    | :---    | :---    |
| `calculate_histogram_buckets` | `True` | 是否计算直方图桶。 |
| `calculate_exponential_histogram_buckets` | `True` | 是否计算指数直方图桶。 |
| `exponential_histogram_max_allowed_scale` | `10` | 指数直方图计算中允许的最大比例。 | 
| `flatten_attributes` | `False` | 是否在 JSON 数据中展平 `attributes` 字段。 |

### calculate_histogram_buckets

如果 `calculate_histogram_buckets` 未设置为 `false`，则以下 `JSON` 文件将添加到每个直方图 JSON。如果 `flatten_attributes` 设置为 `false`，指标的 `JSON` 字符串格式不会更改 attributes 字段。如果 `flatten_attributes` 设置为 `true`，attributes 字段中的值将放置在父 `JSON` 对象中。默认值为 `true`。请参阅以下 `JSON` 示例：

```json
 "buckets": [
    {
      "min": 0.0,
      "max": 5.0,
      "count": 2
    },
    {
      "min": 5.0,
      "max": 10.0,
      "count": 5
    }
  ]
```

你可以创建直方图桶及其边界的详细表示。你可以通过在 `pipeline.yaml` 文件中使用以下参数来控制此功能：

```yaml
  processor:
    - otel_metrics_raw_processor:
        calculate_histogram_buckets: true
        calculate_exponential_histogram_buckets: true
        exponential_histogram_max_allowed_scale: 10
        flatten_attributes: false
```
{% include copy.html %}

每个数组元素描述一个桶。每个桶包含下边界、上边界及其值计数。这是由 `otel_metrics` 处理器创建的 `JSON` 输出的一部分，是更详细的 OpenTelemetry 表示的特定形式。请参阅以下 `JSON` 文件，它由 `otel_metrics` 处理器添加到每个 `JSON` 直方图：

```json
 "explicitBounds": [
    5.0,
    10.0
  ],
   "bucketCountsList": [
    2,
    5
  ]
```



### calculate_exponential_histogram_buckets

如果 `calculate_exponential_histogram_buckets` 设置为 `true`（默认设置），以下 `JSON` 值将添加到每个 `JSON` 直方图：

```json

    "negativeBuckets": [
        {
        "min": 0.0,
        "max": 5.0,
        "count": 2
        },
        {
        "min": 5.0,
        "max": 10.0,
        "count": 5
        }
    ],
...
    "positiveBuckets": [
        {
        "min": 0.0,
        "max": 5.0,
        "count": 2
        },
        {
        "min": 5.0,
        "max": 10.0,
        "count": 5
        }
    ],
```

以下 `JSON` 文件是由负桶和正桶、比例参数、偏移量和桶计数列表组成的更详细的 OpenTelemetry 表示形式：


```json
    "negative": [
        1,
        2,
        3
    ],
    "positive": [
        1,
        2,
        3
    ],
    "scale" : -3,
    "negativeOffset" : 0,
    "positiveOffset" : 1
```


### exponential_histogram_max_allowed_scale

`exponential_histogram_max_allowed_scale` 参数定义指数直方图允许的最大比例。如果增加此参数，将增加潜在的内存消耗。有关指数直方图及其计算复杂性的更多信息，请参阅 [OpenTelemetry 规范](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/metrics/v1/metrics.proto)。

所有比例高于配置参数（默认值为 `10`）的指数直方图都会被丢弃并以错误级别记录。你可以检查 Data Prepper 创建的日志以查看 `ERROR` 日志消息。

比例的绝对值用于比较，因此等同于 `11` 处理的 `-11` 比例超过配置值 `10`，可能被丢弃。
{: .note}

## 指标

下表描述了所有处理器通用的指标。

| 指标名称 | 类型 | 描述 |
| ------------- | ---- | -----------|
| `recordsIn` | 计数器 | 表示进入记录数量的指标。 |
| `recordsOut` | 计数器 | 表示输出记录数量的指标。 |
| `timeElapsed` | 计时器 | 表示记录执行期间经过时间的指标。 |
