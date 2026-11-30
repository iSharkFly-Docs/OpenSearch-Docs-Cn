---
layout: default
title: 稀有词
parent: 桶聚合
nav_order: 155
---

# 稀有词聚合

`rare_terms` 聚合是一种桶聚合，用于识别数据集中不频繁的词项。与查找最常见词项的 `terms` 聚合相反，`rare_terms` 聚合查找出现频率最低的词项。`rare_terms` 聚合适用于异常检测、长尾分析和异常报告等应用。

可以使用 `terms` 通过按升序计数排序返回的值（`"order": {"count": "asc"}`）来搜索不频繁的值。但是，我们强烈不建议这种做法，因为在涉及多个分片时可能导致不准确的结果。全局不频繁的词项可能不会在每个单独的分片上显示为不频繁，或者可能完全不在某些分片返回的最不频繁结果中。相反，在一个分片上不频繁出现的词项可能在另一个分片上很常见。在这两种情况下，稀有词都可能在分片级聚合期间被遗漏，导致整体结果不正确。我们建议使用专门设计来更准确地处理这些情况的 `rare_terms` 聚合，而不是 `terms` 聚合。
{: .warning}

## 近似结果

为 `rare_terms` 聚合计算精确结果需要编译所有分片上值的完整映射，这需要过多的运行时内存。因此，`rare_terms` 聚合结果是近似的。

`rare_terms` 计算中的大多数错误都是_假阴性_或"遗漏"值，这定义了聚合检测测试的_灵敏度_。`rare_terms` 聚合使用 CuckooFilter 算法来实现适当灵敏度和可接受内存使用之间的平衡。有关 CuckooFilter 算法的描述，请参阅[本文](https://www.cs.cmu.edu/~dga/papers/cuckoo-conext2014.pdf)。

## 控制灵敏度

`rare_terms` 聚合算法中的灵敏度误差以遗漏的稀有值的分数来衡量，即 `假阴性/目标值`。例如，如果聚合在包含 5,000 个稀有值的数据集中遗漏了 100 个稀有值，则灵敏度误差为 `100/5000 = 0.02`，即 2%。

您可以调整 `rare_terms` 聚合中的 `precision` 参数来控制灵敏度和内存使用之间的权衡。

这些因素也会影响灵敏度-内存权衡：

- 唯一值的总数
- 数据集中稀有项的分数

以下指南可以帮助您决定使用哪个 `precision` 值。

### 计算内存使用

运行时内存使用以绝对术语描述，通常以 MB RAM 为单位。

内存使用随唯一项数量线性增加。线性缩放因子根据 `precision` 参数从每百万个唯一值大约 1.0 到 2.5 MB 不等。对于默认 `precision` 为 `0.001`，内存成本约为每百万个唯一值 1.75 MB。

### 管理灵敏度误差

灵敏度误差随唯一值的总数线性增加。有关估计唯一值数量的信息，请参阅[基数聚合]({{site.url}}{{site.baseurl}}/aggregations/metric/cardinality/)。

即使对于具有 10-20 百万个唯一值的数据集，在默认 `precision` 下，灵敏度误差也很少超过 2.5%。对于 `precision` 为 `0.00001`，灵敏度误差很少高于 0.6%。但是，非常低的绝对稀有值数量可能会导致错误率出现大的差异（如果只有两个稀有值，遗漏其中一个会导致 50% 的错误率）。


## 与其他聚合的兼容性

`rare_terms` 聚合使用广度优先收集模式，与某些需要在某些子聚合和嵌套配置中使用深度优先收集模式的聚合不兼容。

有关 OpenSearch 中广度优先搜索的更多信息，请参阅[收集模式]({{site.url}}{{site.baseurl}}/aggregations/bucket/terms#collect-mode)。


## 参数

`rare_terms` 聚合接受以下参数。

| 参数             | 必需/可选 | 数据类型       | 描述 |
| :--                   | :--               | :--             | :--         |
| `field`               | 必需          | String          | 要分析稀有词的字段。必须是数值类型或具有 `keyword` 映射的文本类型。 |
| `max_doc_count`       | 可选          | Integer         | 为了使词项被视为稀有所需的最大文档计数。默认值为 `1`。最大值为 `100`。 |
| `precision`           | 可选          | Integer         | 控制用于识别稀有词的算法的精度。较高的值提供更精确的结果，但消耗更多内存。默认值为 `0.001`。最小值（允许的最精确）为 `0.00001`。 |
| `include`             | 可选          | Array/regex     | 要包含在结果中的词项。可以是正则表达式或值数组。 |
| `exclude`             | 可选          | Array/regex     | 要从结果中排除的词项。可以是正则表达式或值数组。 |
| `missing`             | 可选          | String          | 用于没有被聚合字段值的文档的值。 |


## 示例

以下请求返回 OpenSearch Dashboards 示例航班数据中仅出现一次的所有目的地机场代码：

```json
GET /opensearch_dashboards_sample_data_flights/_search
{
  "size": 0,
  "aggs": {
    "rare_destination": {
      "rare_terms": {
        "field": "DestAirportID",
        "max_doc_count": 1
      }
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

响应显示有两个机场符合在数据中仅出现一次的标准：

```json
{
  "took": 12,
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
    "rare_destination": {
      "buckets": [
        {
          "key": "ADL",
          "doc_count": 1
        },
        {
          "key": "BUF",
          "doc_count": 1
        }
      ]
    }
  }
}
```


## 文档计数限制

使用 `max_doc_count` 参数指定 `rare_terms` 聚合可以返回的最大文档计数。`rare_terms` 返回的词项数量没有限制，因此大的 `max_doc_count` 值可能会返回非常大的结果集。因此，`100` 是允许的最大 `max_doc_count`。

以下请求返回 OpenSearch Dashboards 示例航班数据中最多出现两次的所有目的地机场代码：

```json
GET /opensearch_dashboards_sample_data_flights/_search
{
  "size": 0,
  "aggs": {
    "rare_destination": {
      "rare_terms": {
        "field": "DestAirportID",
        "max_doc_count": 2
      }
    }
  }
}
```
{% include copy-curl.html %}

响应显示有七个目的地机场代码符合出现在两个或更少文档中的标准，包括前面示例中的两个：

```json
{
  "took": 6,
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
    "rare_destination": {
      "buckets": [
        {
          "key": "ADL",
          "doc_count": 1
        },
        {
          "key": "BUF",
          "doc_count": 1
        },
        {
          "key": "ABQ",
          "doc_count": 2
        },
        {
          "key": "AUH",
          "doc_count": 2
        },
        {
          "key": "BIL",
          "doc_count": 2
        },
        {
          "key": "BWI",
          "doc_count": 2
        },
        {
          "key": "MAD",
          "doc_count": 2
        }
      ]
    }
  }
}
```


## 过滤（包含和排除）

使用 `include` 和 `exclude` 参数过滤 `rare_terms` 聚合返回的值。两个参数都可以包含在同一聚合中。`exclude` 过滤器优先；任何排除的值都会从结果中删除，无论它们是否被明确包含。

`include` 和 `exclude` 的参数可以是正则表达式（regex），包括字符串字面量或数组。混合正则表达式和数组参数会导致错误。例如，不允许以下组合：

```json
"rare_terms": {
  "field": "DestAirportID",
  "max_doc_count": 2,
  "exclude": ["ABQ", "AUH"],
  "include": "A.*"
}
```


### 示例：过滤

以下示例修改了前面的示例，以包含所有以"A"开头的机场代码，但排除"ABQ"机场代码：

```json
GET /opensearch_dashboards_sample_data_flights/_search
{
  "size": 0,
  "aggs": {
    "rare_destination": {
      "rare_terms": {
        "field": "DestAirportID",
        "max_doc_count": 2,
        "include": "A.*",
        "exclude": "ABQ"
      }
    }
  }
}
```
{% include copy-curl.html %}

响应显示符合过滤要求的两个机场代码：

```json
{
  "took": 4,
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
    "rare_destination": {
      "buckets": [
        {
          "key": "ADL",
          "doc_count": 1
        },
        {
          "key": "AUH",
          "doc_count": 2
        }
      ]
    }
  }
}
```


### 示例：使用数组输入进行过滤

以下示例返回 OpenSearch Dashboards 示例航班数据中最多出现两次的所有目的地机场代码，但指定要排除的机场代码数组：

```json
GET /opensearch_dashboards_sample_data_flights/_search
{
  "size": 0,
  "aggs": {
    "rare_destination": {
      "rare_terms": {
        "field": "DestAirportID",
        "max_doc_count": 2,
        "exclude": ["ABQ", "BIL", "MAD"]
      }
    }
  }
}
```
{% include copy-curl.html %}

响应省略了排除的机场代码：

```json
{
  "took": 6,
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
    "rare_destination": {
      "buckets": [
        {
          "key": "ADL",
          "doc_count": 1
        },
        {
          "key": "BUF",
          "doc_count": 1
        },
        {
          "key": "AUH",
          "doc_count": 2
        },
        {
          "key": "BWI",
          "doc_count": 2
        }
      ]
    }
  }
}
```
