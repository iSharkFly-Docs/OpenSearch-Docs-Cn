---
layout: default
title: 移动函数
parent: 管道聚合
nav_order: 130
---

# 移动函数聚合

`moving_fn` 聚合是一种父管道聚合，它在滑动窗口上执行脚本。滑动窗口在从父 `histogram` 或 `date histogram` 聚合中提取的值序列上移动。窗口从左向右每次移动一个桶；`moving_fn` 在窗口每次移动时运行脚本。

使用 `moving_fn` 聚合可以在滑动窗口内的数据上编写任何数值计算脚本。您可以将 `moving_fn` 用于以下目的：

- 趋势分析
- 异常值检测
- 自定义时间序列分析
- 自定义平滑算法
- 数字信号处理（DSP）


## 参数

`moving_fn` 聚合接受以下参数。

| 参数             | 必需/可选 | 数据类型       | 描述 |
| :--                   | :--               |  :--            | :--         |
| `buckets_path`        | 必需          | String          | 包含要处理的指标值的聚合桶的路径。请参阅[桶路径]({{site.url}}{{site.baseurl}}/aggregations/pipeline/index#buckets-path)。 |
| `script`              | 必需          | String 或 Object | 为每个数据窗口计算值的脚本。可以是内联脚本、存储脚本或脚本文件。脚本可以访问 `buckets_path` 参数中定义的变量名称。 |
| `window`              | 必需          | Integer         | 滑动窗口中的桶数量。必须是正整数。 |
| `gap_policy`          | 可选          | String          | 应用于缺失数据的策略。有效值为 `skip` 和 `insert_zeros`。默认值为 `skip`。请参阅[数据间隙]({{site.url}}{{site.baseurl}}/aggregations/pipeline/#data-gaps)。 |
| `format`              | 可选          | String          | [DecimalFormat](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/text/DecimalFormat.html) 格式化字符串。在聚合的 `value_as_string` 属性中返回格式化输出。 |
| `shift`               | 可选          | Integer         | 窗口移动的桶数。可以是正数（向右移动到未来的桶）或负数（向过去的桶）。默认值为 `0`，它将窗口放置在当前桶的左侧。请参阅[移动窗口](#shifting-the-window)。 |


## 移动函数的工作原理

`moving_fn` 聚合在有序的桶序列上的滑动窗口上操作。从父聚合中的第一个桶开始，`moving_fn` 执行以下操作：

1. 收集由 `window` 和 `shift` 参数指定的桶中的子序列（窗口）值。
2. 将这些值作为数组传递给 `script` 指定的函数。
3. 使用 `script` 从数组中计算单个值。
4. 将此值作为当前桶的结果返回。
5. 向前移动一个桶并重复此过程。

"过去"和"未来"值暗示时间序列数据，这是移动窗口函数最常见的用例。更一般地说，它们分别指任何有序数据序列中的先前和即将到来的值。
{: .note}

`moving_fn` 应用的脚本可以是[预定义函数](#predefined-functions)或[自定义脚本](#custom-scripts)。桶值在 `values` 数组中提供给脚本。脚本返回一个双精度值作为结果。允许结果值 `NaN` 和 `+/- Inf`，但不允许 `null`。


### 窗口大小

`window` 参数指定定义窗口大小的桶数量。

传递给 `script` 函数的数组是零索引的。其值在脚本中作为 `values[0]` 到 `values[n]` 访问，其中 `n = values.length - 1`。


### 移动窗口

`shift` 参数控制移动窗口相对于当前桶的位置。根据您的分析是否需要历史上下文、当前数据或未来预测来设置 `shift`。默认值为 `0`，它仅显示过去的值（不包括当前桶）。

`shift` 的一些常用值如下：

| `shift` | 窗口描述                            |                     |
| :--           | :--                                           | :--                 |
| `0`           | 仅过去的值。不包括当前值。 | `--[-----]x----`    |
| `1`           | 过去的值，包括当前值。     | `--[----x]-----`    |
| `window/2`    | 将窗口居中于当前值周围。  | `--[--x--]-----`    |
| `window`      | 未来的值，包括当前值。   | `--[x----]-----`    |

当窗口在序列开头或结尾超出可用数据时，`window` 会自动缩小以仅使用可用点：

```
[x----]--
-[x----]-
--[x----]
---[x---]
----[x--]
-----[x-]
------[x]
```


## 预定义函数

`moving_fn` 聚合支持许多预定义函数，可以使用这些函数代替自定义脚本。这些函数可从 `MovingFunctions` 上下文访问。例如，您可以通过 `MovingFunctions.max(values)` 访问 `max` 函数。

下表描述了预定义函数。

| 函数                              | 模型关键字        | 描述                      |
|:--                                    | :--                  |:--                               |
| Max                                   | `max`                | 窗口中的最大值。 |
| Min                                   | `min`                | 窗口中的最小值。 |
| Sum                                   | `sum`                | 窗口中值的总和。 |
| Unweighted average                    | `unweightedAvg`      | 窗口中所有值的未加权平均值，等于 `sum` / `window`。 |
| Linear weighted average               | `linearWeightedAvg`  | 使用权重线性衰减的加权平均值，更重视最近的值。 |
| Exponentially Weighted Moving Average | `ewma`               | 使用指数衰减权重的加权平均值，更重视最近的值。 |
| Holt                                  | `holt`               | 使用第二个指数项来平滑长期趋势的加权平均值。 |
| Holt-Winters                          | `holt_wimnters`      | 使用第三个指数项来平滑周期性（季节性）效应的加权平均值。 |
| Standard deviation                    | `stdDev`             | 窗口中值的总和。 |

所有预定义函数都将 `values` 数组作为第一个参数。对于接受额外参数的函数，请在 `values` 之后按顺序传递这些参数。例如，通过将 `script` 值设置为 `MovingFunctions.stdDev(values, MovingFunctions.unweightedAvg(values))` 来调用 `stdDev` 函数。

下表显示了每个模型所需的设置。

| 函数            | 额外参数   | 允许值  | 默认值 | 描述 |
| :--                 | :--                | :--             | :--     | :--         |
| `max`               | None               |   Numeric array   |   None   |  窗口的最大值。 |
| `min`               | None               |    Numeric array   |   None   | 窗口的最小值。 |
| `sum`               | None               |    Numeric array |   None    | 窗口中所有值的总和。 |
| `unweightedAvg`     | None               |    Numeric array  |   None   | 窗口中所有值的算术平均值。 |
| `linearWeightedAvg` | None               |    Numeric array  |   None    | 窗口中所有值的加权平均值，最近的值权重更高。|
| `ewma`              | `alpha`            | [0, 1] | 0.3     | 衰减参数。较高的值会给最近的数据点更多权重。 |
| `holt`              | `alpha`            | [0, 1] | 0.3     | 水平分量的衰减参数。 |
|              | `beta`             | [0, 1] | 0.1     | 趋势分量的衰减参数。|
| `holt_winters`      | `alpha`            | [0, 1] | 0.3     | 水平分量的衰减参数。  |
|       | `beta`             | [0, 1] | 0.3     | 趋势分量的衰减参数。 |
|       | `gamma`            | [0, 1] | 0.3     | 季节分量的衰减参数。  |
|       | `type`             | `add`, `mult`   | `add`   | 定义季节性如何建模：加法或乘法。 |
|       | `period`           | Integer         | 1       | 组成周期的桶数量。 |
|      | `pad`              | Boolean         | true    | 对于 `mult` 类型模型，是否向 `0` 值添加小偏移量以避免除以零错误。 |
| `stdDev`            | `avg`              | Any double      | None    | 窗口的标准差。要计算有意义的标准差，请使用滑动窗口数组的平均值，通常为 `MovingFunctions.unweightedAvg(values)`。 |

预定义函数不支持缺少参数的函数签名。因此，即使使用默认值，您也必须提供额外的参数。
{: .important}  


### 示例：预定义函数

以下示例使用 OpenSearch Dashboards 日志示例数据创建一个间隔为一周的日期直方图。`sum` 子聚合计算每周记录的所有字节的总和。最后，`moving_fn` 聚合使用 `window` 大小为 `5`、默认 `shift` 为 `0` 和未加权平均值来计算字节总和的标准差：

```json
POST /opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "timestamp",
        "calendar_interval": "week"
      },
      "aggs": {
        "the_sum": {
          "sum": { "field": "bytes" }
        },
        "the_movavg": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 5,
            "script": "MovingFunctions.stdDev(values, MovingFunctions.unweightedAvg(values))"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

响应显示从第二个桶开始的移动窗口的标准差，初始值为零。`stdDev` 函数对于空窗口或仅包含无效值（`null` 或 `NaN`）的窗口返回 `0`：

<details open markdown="block">
  <summary>
    响应
  </summary>

```json
{
  "took": 15,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 10000,
      "relation": "gte"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "my_date_histo": {
      "buckets": [
        {
          "key_as_string": "2025-03-24T00:00:00.000Z",
          "key": 1742774400000,
          "doc_count": 249,
          "the_sum": {
            "value": 1531493
          },
          "the_movavg": {
            "value": null
          }
        },
        {
          "key_as_string": "2025-03-31T00:00:00.000Z",
          "key": 1743379200000,
          "doc_count": 1617,
          "the_sum": {
            "value": 9213161
          },
          "the_movavg": {
            "value": 0
          }
        },
        {
          "key_as_string": "2025-04-07T00:00:00.000Z",
          "key": 1743984000000,
          "doc_count": 1610,
          "the_sum": {
            "value": 9188671
          },
          "the_movavg": {
            "value": 3840834
          }
        },
        {
          "key_as_string": "2025-04-14T00:00:00.000Z",
          "key": 1744588800000,
          "doc_count": 1610,
          "the_sum": {
            "value": 9244851
          },
          "the_movavg": {
            "value": 3615414.498228507
          }
        },
        {
          "key_as_string": "2025-04-21T00:00:00.000Z",
          "key": 1745193600000,
          "doc_count": 1609,
          "the_sum": {
            "value": 9061045
          },
          "the_movavg": {
            "value": 3327358.65618917
          }
        },
        {
          "key_as_string": "2025-04-28T00:00:00.000Z",
          "key": 1745798400000,
          "doc_count": 1554,
          "the_sum": {
            "value": 8713507
          },
          "the_movavg": {
            "value": 3058812.9440705855
          }
        },
        {
          "key_as_string": "2025-05-05T00:00:00.000Z",
          "key": 1746403200000,
          "doc_count": 1710,
          "the_sum": {
            "value": 9544718
          },
          "the_movavg": {
            "value": 195603.33146038183
          }
        },
        {
          "key_as_string": "2025-05-12T00:00:00.000Z",
          "key": 1747008000000,
          "doc_count": 1610,
          "the_sum": {
            "value": 9155820
          },
          "the_movavg": {
            "value": 270085.92336040025
          }
        },
        {
          "key_as_string": "2025-05-19T00:00:00.000Z",
          "key": 1747612800000,
          "doc_count": 1610,
          "the_sum": {
            "value": 9025078
          },
          "the_movavg": {
            "value": 269477.75659701484
          }
        },
        {
          "key_as_string": "2025-05-26T00:00:00.000Z",
          "key": 1748217600000,
          "doc_count": 895,
          "the_sum": {
            "value": 5047345
          },
          "the_movavg": {
            "value": 267356.5422566652
          }
        }
      ]
    }
  }
}
```
</details>


## 自定义脚本

您可以提供任意自定义脚本来计算 `moving_fn` 结果。自定义脚本使用 Painless 脚本语言。有关更多信息，请参阅 [Painless 脚本语言]({{site.url}}{{site.baseurl}}/scripting/painless/)。

### 示例：自定义脚本

以下示例使用 OpenSearch Dashboards 电子商务示例数据创建一个间隔为一周的日期直方图。`sum` 子聚合计算每周所有应税收入的总和。然后 `moving_fn` 脚本返回当前值之前的两个值中较大的一个，或者如果两个值不可用则返回 `NaN`：

```json
POST /opensearch_dashboards_sample_data_ecommerce/_search
{
  "size": 0,
  "aggs": {
    "my_date_histo": {
      "date_histogram": {
        "field": "order_date",
        "calendar_interval": "week"
      },
      "aggs": {
        "the_sum": {
          "sum": { "field": "taxful_total_price" }
        },
        "the_movavg": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 2,
            "script": "return (values.length < 2 ? Double.NaN : (values[0]>values[1] ? values[0] : values[1]))"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

该示例从第三个桶开始返回计算结果，此时存在足够的先前数据来执行计算：

<details open markdown="block">
  <summary>
    响应
  </summary>

```json
{
  "took": 7,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 4675,
      "relation": "eq"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "my_date_histo": {
      "buckets": [
        {
          "key_as_string": "2025-03-24T00:00:00.000Z",
          "key": 1742774400000,
          "doc_count": 582,
          "the_sum": {
            "value": 41455.5390625
          },
          "the_movavg": {
            "value": null
          }
        },
        {
          "key_as_string": "2025-03-31T00:00:00.000Z",
          "key": 1743379200000,
          "doc_count": 1048,
          "the_sum": {
            "value": 79448.60546875
          },
          "the_movavg": {
            "value": null
          }
        },
        {
          "key_as_string": "2025-04-07T00:00:00.000Z",
          "key": 1743984000000,
          "doc_count": 1048,
          "the_sum": {
            "value": 78208.4296875
          },
          "the_movavg": {
            "value": 79448.60546875
          }
        },
        {
          "key_as_string": "2025-04-14T00:00:00.000Z",
          "key": 1744588800000,
          "doc_count": 1073,
          "the_sum": {
            "value": 81277.296875
          },
          "the_movavg": {
            "value": 79448.60546875
          }
        },
        {
          "key_as_string": "2025-04-21T00:00:00.000Z",
          "key": 1745193600000,
          "doc_count": 924,
          "the_sum": {
            "value": 70494.2578125
          },
          "the_movavg": {
            "value": 81277.296875
          }
        }
      ]
    }
  }
}
```
</details>


## 示例：移动平均

`moving_fn` 聚合替代了已弃用的 `moving_avg` 聚合。`moving_fn` 聚合与 `moving_avg` 聚合类似，但更通用，因为它计算任意函数而不仅仅是平均值。所有预定义的 `moving_avg` 函数也在 `moving_fn` 中实现。

`holt` 模型是一种移动平均值，使用由 `alpha` 和 `beta` 参数控制的指数衰减权重。以下示例使用 OpenSearch Dashboards 日志示例数据创建一个间隔为一周的日期直方图。`sum` 子聚合计算每周所有字节的总和。最后，`moving_fn` 聚合使用 Holt 模型计算字节总和的加权平均值，`window` 大小为 `6`，默认 `shift` 为 `0`，`alpha` 值为 `0.3`，`beta` 值为 `0.1`：

```json
POST /opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "my_date_histogram": {
      "date_histogram": {
        "field": "timestamp",
        "calendar_interval": "week"
      },
      "aggs": {
        "the_sum": {
          "sum": { "field": "bytes" }
        },
        "the_movavg": {
          "moving_fn": {
            "buckets_path": "the_sum",
            "window": 6,
            "script": "MovingFunctions.holt(values, 0.3, 0.1)"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

聚合从第二个桶开始返回移动 `holt` 平均值：

<details open markdown="block">
  <summary>
    响应
  </summary>

```json
{
  "took": 16,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 10000,
      "relation": "gte"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "my_date_histogram": {
      "buckets": [
        {
          "key_as_string": "2025-03-24T00:00:00.000Z",
          "key": 1742774400000,
          "doc_count": 249,
          "the_sum": {
            "value": 1531493
          },
          "the_movavg": {
            "value": null
          }
        },
        {
          "key_as_string": "2025-03-31T00:00:00.000Z",
          "key": 1743379200000,
          "doc_count": 1617,
          "the_sum": {
            "value": 9213161
          },
          "the_movavg": {
            "value": 1531493
          }
        },
        {
          "key_as_string": "2025-04-07T00:00:00.000Z",
          "key": 1743984000000,
          "doc_count": 1610,
          "the_sum": {
            "value": 9188671
          },
          "the_movavg": {
            "value": 3835993.3999999994
          }
        },
        {
          "key_as_string": "2025-04-14T00:00:00.000Z",
          "key": 1744588800000,
          "doc_count": 1610,
          "the_sum": {
            "value": 9244851
          },
          "the_movavg": {
            "value": 5603111.707999999
          }
        },
        {
          "key_as_string": "2025-04-21T00:00:00.000Z",
          "key": 1745193600000,
          "doc_count": 1609,
          "the_sum": {
            "value": 9061045
          },
          "the_movavg": {
            "value": 6964515.302359998
          }
        },
        {
          "key_as_string": "2025-04-28T00:00:00.000Z",
          "key": 1745798400000,
          "doc_count": 1554,
          "the_sum": {
            "value": 8713507
          },
          "the_movavg": {
            "value": 7930766.089341199
          }
        },
        {
          "key_as_string": "2025-05-05T00:00:00.000Z",
          "key": 1746403200000,
          "doc_count": 1710,
          "the_sum": {
            "value": 9544718
          },
          "the_movavg": {
            "value": 8536788.607547803
          }
        },
        {
          "key_as_string": "2025-05-12T00:00:00.000Z",
          "key": 1747008000000,
          "doc_count": 1610,
          "the_sum": {
            "value": 9155820
          },
          "the_movavg": {
            "value": 9172269.837272028
          }
        },
        {
          "key_as_string": "2025-05-19T00:00:00.000Z",
          "key": 1747612800000,
          "doc_count": 1610,
          "the_sum": {
            "value": 9025078
          },
          "the_movavg": {
            "value": 9166173.88436614
          }
        },
        {
          "key_as_string": "2025-05-26T00:00:00.000Z",
          "key": 1748217600000,
          "doc_count": 895,
          "the_sum": {
            "value": 5047345
          },
          "the_movavg": {
            "value": 9123157.830417283
          }
        }
      ]
    }
  }
}
```
</details>

