---
layout: default
title: 随机化查询
nav_order: 65
has_math: true
redirect_from:
  - /benchmark/user-guide/optimizing-benchmarks/randomizing-queries/
---

# 随机化查询

默认情况下，OpenSearch Benchmark 在多次基准测试迭代中运行相同的查询。但是，重复运行相同的查询并不适用于每种测试场景。例如，对相同查询进行多次迭代来模拟真实世界的缓存会导致一次缓存未命中，然后是多次命中。OpenSearch Benchmark 允许您以可配置的方式随机化查询。

例如，更改以下 `nyc_taxis` 操作中的 `"gte"` 和 `"lt"` 会创建不同的查询，从而产生唯一的缓存条目：

```json
{
    "name": "range",
    "operation-type": "search",
    "body": {
    "query": {
        "range": {
        "total_amount": {
            "gte": 5,
            "lte": 15
        }
        }
    }
    }
}
```

您不能完全随机化值，因为缓存不会获得任何命中。要在随机化的同时获得缓存命中，缓存有时必须遇到相同的值。为了在随机化时考虑相同的值，OpenSearch Benchmark 在基准测试开始时为每个随机化操作生成数量为 $$N$$ 的值对。OpenSearch Benchmark 将这些值存储在已保存的列表中，其中每对被分配一个从 $$1$$ 到 $$N$$ 的索引。

每次 OpenSearch 发送查询时，OpenSearch Benchmark 都会决定是否在查询中使用此已保存列表中的一对值。它在称为_重复频率_ (`rf`) 的可配置时间分数内执行此操作。如果 OpenSearch 之前遇到过该值对，这可能会导致缓存命中。例如，如果 `rf` = 0.7，缓存命中率可能高达 70%。此比率是否会导致命中取决于基准测试的持续时间和缓存大小。

OpenSearch Benchmark 使用 Zipf 概率分布选择已保存的值对，其中选择对 $$i$$ 的概率与 $$1 \over i^\alpha$$ 成正比。在此公式中，$$i$$ 表示已保存值对的索引，$$\alpha$$ 控制分布的集中程度。此分布反映在实际缓存中观察到的使用模式。具有较低 $$i$$ 值（接近 $$1$$）的对被选择得更频繁，而具有较高 $$i$$ 值（接近 $$N$$）的对被选择得较少。

在其他 $$1 -$$ `rf` 时间分数内，会生成新的随机值对。由于 OpenSearch Benchmark 之前没有遇到过这些值对，因此这些对应该错过缓存。

## 用法

要在工作负载中使用此功能，您必须对 `workload.py` 进行一些更改，并在运行 OpenSearch Benchmark 时提供一些 CLI 标志。

### 修改 `workload.py`

通过为每个操作注册"标准值源"来指定如何生成已保存的值对。此 Python 函数不接受任何参数并返回一个字典。这些键镜像输入查询中的键但被随机化。最后，更改 `register()` 方法，使其使用操作名称和字段名称（已随机化）注册此函数。

例如，用于随机化前述 `"range"` 操作中的 `"total_amount"` 字段的标准值源可能类似于以下函数：

```py
def random_money_values(max_value):
    gte_cents = random.randrange(0, max_value*100)
    lte_cents = random.randrange(gte_cents, max_value*100)
    return {
        "gte":gte_cents/100,
        "lte":lte_cents/100
    }

def range_query_standard_value_source():
    return random_money_values(120.00)
```

同样，您可以使用以下函数随机化注册行为：

```py
def register(registry):
    registry.register_standard_value_source("range", "total_amount", range_query_standard_value_source)
```

此函数可能已经包含代码。如果是这样，请保留它。如果 `workload.py` 不存在或缺少 `register(registry)` 函数，您可以创建它们。

#### 随机化非范围查询

默认情况下，OpenSearch Benchmark 假设要随机化的查询是具有值 `"gte"`/`"gt"`、`"lte"`/`"lt"` 和可选的 `"format"` 的 `"range"` 查询。如果不是这种情况，您可以配置它以使用不同的查询类型名称和不同的值。

例如，要随机化以下工作负载操作：

```json
{
  "name": "bbox", 
  "operation-type": "search", 
  "index": "nyc_taxis",
  "body": { 
    "size": 0,
    "query": {
      "geo_bounding_box": {
        "pickup_location": {
          "top_left": [-74.27, 40.92],
          "bottom_right": [-73.68, 40.49]
        }
      }
    }
  }
}
```

您将在 `workload.py` 中注册以下函数：

```py
registry.register_query_randomization_info("bbox", "geo_bounding_box", [["top_left"], ["bottom_right"]], [])
```

第一个参数 `"bbox"` 是操作的名称。

第二个参数 `"geo_bounding_box"` 是查询类型名称。

第三个参数是一个列表的列表：`[["top_left"], ["bottom_right"]]`。外部列表的条目指定用于随机化的参数，因为可能存在表示大致相同参数的相同名称的不同版本，例如 `"gte"` 或 `"gt"`。这里，每个参数名称只有一个选项。为了随机化查询，原始查询中必须存在每个参数名称的至少一个版本。

最后一个参数是可选参数列表。如果随机标准值源中存在可选参数，则 OpenSearch Benchmark 将该参数插入查询的随机化版本中。如果它不在源中，则会被忽略。以下示例中没有可选参数，但典型的用例是范围查询中的 `"format"`。

如果没有注册，则使用默认注册：`registry.register_query_randomization_info(<operation_name>, "range", [["gte", "gt"], ["lte", "lt"]], ["format"])`。


标准值源返回的 `dict` 应该与您要随机化的参数名称匹配。例如，以下是前述示例的标准值源：

```py
def bounding_box_source(): 
    top_longitude = random.uniform(-74.27, -73.68)
    top_latitude = random.uniform(40.49, 40.92)

    bottom_longitude = random.uniform(top_longitude, -73.68)
    bottom_latitude = random.uniform(40.49, top_latitude)

    return { 
        "top_left":[top_longitude, top_latitude],
        "bottom_right":[bottom_longitude, bottom_latitude]
    }
```



### CLI 标志

使用以下 CLI 标志自定义随机化：

- `--randomization-enabled` 打开和关闭随机化。如果未启用随机化，则不会应用任何随机化标志。

- `--randomization-repeat-frequency` 或 `-rf` 设置从基准测试开始时生成的已保存值对中抽取的对的分数。该值应介于 `0.0` 和 `1.0` 之间。默认值为 `0.3`。

- `--randomization-n` 设置为每个操作生成的值对的数量 `N`。默认值为 `5000`。

- `--randomization-alpha` 设置控制 `Zipf` 分布扩散的 `alpha` 参数。该值应该 `>=0`。较低的值会增加分布的扩散。默认值为 `1.0`。
