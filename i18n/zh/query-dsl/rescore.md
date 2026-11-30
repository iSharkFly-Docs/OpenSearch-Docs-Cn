---
layout: default
title: Rescore
nav_order: 90
---

# Rescore 参数

`rescore` 参数通过仅重新排序从初始查询返回的最高排名文档来提高搜索精度。重评分不是将昂贵的算法应用于索引中的所有文档，而是将计算资源集中在使用辅助评分方法对较小窗口的顶部结果进行重新排名。

当您在搜索请求中包含 `rescore` 参数时，OpenSearch 按以下顺序处理结果：

1. **初始搜索**：主查询和任何后置过滤器在所有相关文档中执行。
2. **分片级重评分**：每个分片将重评分算法应用于其顶部结果。
3. **最终协调**：协调节点合并来自所有分片的重评分结果。

这种方法在保持可接受性能的同时提供更好的相关性。

使用 `rescore` 参数时，请注意以下重要事项：

- 您不能将显式排序（除了降序的 `_score`）与重评分一起使用。如果您尝试将自定义排序与重评分查询结合使用，OpenSearch 将返回错误。

- 在实现分页时，请在所有页面中保持相同的 `window_size`。在页面之间更改窗口大小可能会导致用户浏览搜索结果时出现结果不一致。

- 当将重评分与通过搜索管道运行的[混合查询]({{site.url}}{{site.baseurl}}/query-dsl/compound/hybrid/#rescoring-hybrid-queries)一起使用时，重评分查询在归一化和组合之前在分片级别独立应用于每个子查询的结果。当混合查询在[融合模式]({{site.url}}{{site.baseurl}}/vector-search/ai-search/hybrid-search/fusion-mode/#rescoring)下运行时，重评分查询在归一化和组合之后应用于组合排名。

## 查询重评分

查询重评分应用辅助查询来细化排名靠前的文档的分数。您可以使用 `window_size` 参数（默认为 `10`）控制每个分片检查多少文档。

### 基本重评分语法

```json
POST /_search
{
  "query": {
    "match": {
      "content": {
        "query": "OpenSearch query optimization",
        "operator": "or"
      }
    }
  },
  "rescore": {
    "window_size": 100,
    "query": {
      "rescore_query": {
        "match_phrase": {
          "content": {
            "query": "OpenSearch query optimization",
            "slop": 1
          }
        }
      },
      "query_weight": 0.8,
      "rescore_query_weight": 1.3
    }
  }
}
```
{% include copy-curl.html %}

### 重评分参数

`rescore` 对象支持以下参数。

参数 | 类型 | 描述
--- | --- | ---
`window_size` | Integer | 每个分片要重评分的顶部文档数。默认值为 `10`。
`query_weight` | Float | 应用于原始查询分数的权重。默认值为 `1.0`。
`rescore_query_weight` | Float | 应用于重评分查询分数的权重。默认值为 `1.0`。
`score_mode` | String | 组合原始分数和重评分查询分数的方法。默认值为 `total`。请参阅[分数组合模式](#分数组合模式)。

### 分数组合模式

`score_mode` 参数确定 OpenSearch 如何将原始分数与重评分查询分数组合。此参数接受以下值。

模式 | 描述 | 用例
--- | --- | ---
`total` | 将原始分数 + 重评分分数相加 | 一般相关性改进（默认）
`multiply` | 将原始分数 × 重评分分数相乘 | 对返回 0 和 1 之间值的函数查询有效
`avg` | 对两个分数取平均值 | 当两个分数同等重要时的平衡方法
`max` | 使用两个分数中较高的一个 | 确保在任一查询中得分较高的文档排名靠前
`min` | 使用两个分数中较低的一个 | 要求两个查询都同意的保守方法

## 多阶段重评分

您可以链接多个重评分操作以应用越来越复杂的排名算法：

```json
POST /_search
{
  "query": {
    "match": {
      "title": {
        "query": "search engine technology",
        "operator": "or"
      }
    }
  },
  "rescore": [
    {
      "window_size": 200,
      "query": {
        "rescore_query": {
          "match_phrase": {
            "title": {
              "query": "search engine technology",
              "slop": 2
            }
          }
        },
        "query_weight": 0.6,
        "rescore_query_weight": 1.4
      }
    },
    {
      "window_size": 50,
      "query": {
        "score_mode": "multiply",
        "rescore_query": {
          "function_score": {
            "script_score": {
              "script": {
                "source": "Math.log10(doc['popularity'].value + 2)"
              }
            }
          }
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

在此多阶段示例中：
1. **第一重评分阶段**检查每个分片 200 个文档，应用短语匹配以提高相关性。
2. **第二重评分阶段**从第一阶段获取前 50 个结果，并使用对数函数应用基于流行度的评分。

每个阶段处理上一阶段的结果，创建一个细化管道，其中计算成本高的操作仅在最有希望的候选者上运行。
