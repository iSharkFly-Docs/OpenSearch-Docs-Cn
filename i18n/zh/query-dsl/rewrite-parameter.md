---
layout: default
title: Rewrite
nav_order: 85
---

# Rewrite 参数

多词项查询如 `wildcard`、`prefix`、`regexp`、`fuzzy` 和 `range` 在内部扩展为词项集合。`rewrite` 参数允许您控制这些词项扩展如何执行和评分。

当多词项查询扩展为许多词项时（例如，`prefix: "error*"` 匹配数百个词项），它们在内部被转换为 `term` 查询。此过程可能有以下缺点：

* 超过 `indices.query.bool.max_clause_count` 限制（默认为 `1024`）。
* 影响匹配文档的分数计算方式。
* 根据使用的重写方法影响内存和延迟。

`rewrite` 参数使您可以控制多词项查询在内部的行为方式。

| 模式                        | 分数                                 | 性能 | 备注                                         |
| --------------------------- | -------------------------------------- | ----------- | --------------------------------------------- |
| `constant_score`            | 所有匹配项分数相同             | 最佳        | 默认模式，适用于过滤器               |
| `scoring_boolean`           | 基于 TF/IDF                           | 中等    | 完整相关性评分                        |
| `constant_score_boolean`    | 分数相同但具有布尔结构 | 中等    | 与 `must_not` 或 `minimum_should_match` 一起使用 |
| `top_terms_N`               | 对前 N 个词项进行 TF/IDF                  | 高效   | 截断扩展                           |
| `top_terms_boost_N`         | 静态提升                          | 快速        | 准确性较低                                 |
| `top_terms_blended_freqs_N` | 混合分数                          | 平衡    | 最佳的评分/效率权衡              |


## 可用的重写方法

下表总结了可用的重写方法。

| 重写方法 | 描述 |
| [`constant_score`](#constant-score) | （默认）所有扩展的词项作为单个单元一起评估，为每个匹配分配相同的分数。匹配的文档不会单独评分，使其对过滤用例非常高效。 |
| [`scoring_boolean`](#scoring-boolean) | 将查询分解为布尔 `should` 子句，每个匹配一个词项查询。每个结果根据相关性单独评分。 |
| [`constant_score_boolean`](#constant-score-boolean) | 类似于 `scoring_boolean`，但所有文档无论词项频率如何都获得固定分数。在没有 TF/IDF 权重的情况下保持布尔结构。 |
| [`top_terms_N`](#top-terms-n) | 将评分和执行限制为 N 个最频繁的词项。减少资源使用并防止子句过载。 |
| [`top_terms_boost_N`](#top-terms-boost-n) | 类似于 `top_terms_N`，但使用静态提升而不是完整评分。通过简化的相关性提供性能改进。 |
| [`top_terms_blended_freqs_N`](#top-terms-blended-frequencies-n) | 选择前 N 个匹配词项并平均其文档频率进行评分。在没有完整词项扩展的情况下产生平衡的分数。 |

## 基于布尔的重写限制

所有基于布尔的重写，如 `scoring_boolean`、`constant_score_boolean` 和 `top_terms_*`，都受以下索引动态[集群设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/cluster-settings-for-indexes/#dynamic-settings)的约束：

```json
indices.query.bool.max_clause_count
```

此设置控制允许的布尔 `should` 子句的最大数量（默认为 `1024`）。如果您的查询扩展的子句数量超过此限制，它将被拒绝，并返回 `too_many_clauses` 错误作为 HTTP 400 Bad Request 响应。同样，如果您的查询_及其所有子查询累计_扩展的子句总数超过此限制，它将被拒绝，并返回 `too_many_nested_clauses` 错误作为 HTTP 400 Bad Request 响应。

例如，通配符如"error*"可能扩展为数百或数千个匹配词项，其中可能包括"error"、"errors"、"error_log"、"error404"等。这些词项中的每一个都变成一个单独的 `term` 查询。如果词项数量超过 `indices.query.bool.max_clause_count` 限制，查询将失败：

```json
POST /logs/_search
{
  "query": {
    "wildcard": {
      "message": {
        "value": "error*",
        "rewrite": "scoring_boolean"
      }
    }
  }
}
```
{% include copy-curl.html %}

查询在内部扩展如下：

```json
{
  "bool": {
    "should": [
      { "term": { "message": "error" } },
      { "term": { "message": "errors" } },
      { "term": { "message": "error_log" } },
      { "term": { "message": "error404" } },
      ...
    ]
  }
}
```

## Constant score 

默认的 `constant_score` 重写方法将所有扩展的词项包装成单个查询并完全跳过评分阶段。此方法具有以下特点：

* 将所有词项匹配作为单个[位数组](https://en.wikipedia.org/wiki/Bit_array)查询执行。
* 完全忽略评分；每个文档获得 `1.0` 的 `_score`。
* 最快的选项；适用于过滤。

以下示例使用默认的 `constant_score` 重写方法运行 `wildcard` 查询，以高效地过滤 `message` 字段中匹配模式 `warning*` 的文档：

```json
POST /logs/_search
{
  "query": {
    "wildcard": {
      "message": {
        "value": "warning*"
      }
    }
  }
}
```
{% include copy-curl.html %}

## Scoring Boolean

`scoring_boolean` 重写方法将扩展的词项分解为在布尔 `should` 子句下组合的单独 `term` 查询。此方法的工作方式如下：

* 将通配符扩展为布尔 `should` 子句内的单独 `term` 查询。
* 每个文档的分数反映它匹配了多少词项以及词项的频率。

以下示例使用 `scoring_boolean` 重写配置：

```json
POST /logs/_search
{
  "query": {
    "wildcard": {
      "message": {
        "value": "warning*",
        "rewrite": "scoring_boolean"
      }
    }
  }
}
```
{% include copy-curl.html %}

## Constant score Boolean

`constant_score_boolean` 重写方法使用与 `scoring_boolean` 相同的布尔结构，但禁用评分，当需要子句逻辑但不需要相关性排名时很有用。此方法具有以下特点：

* 与 `scoring_boolean` 结构类似，但文档不排名。
* 所有匹配的文档获得相同的分数。
* 保留布尔子句灵活性，例如使用 `must_not`，而不进行排名。

以下示例查询使用 `must_not` 布尔子句：

```json
POST /logs/_search
{
  "query": {
    "bool": {
      "must_not": {
        "wildcard": {
          "message": {
            "value": "error*",
            "rewrite": "constant_score_boolean"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

此查询在内部扩展如下：

```json
{
  "bool": {
    "must_not": {
      "bool": {
        "should": [
          { "term": { "message": "error" } },
          { "term": { "message": "errors" } },
          { "term": { "message": "error_log" } },
          ...
        ]
      }
    }
  }
}
```

## Top terms N

`top_terms_N` 方法是几种重写选项之一，旨在扩展多词项查询时平衡评分准确性和性能。它的工作方式如下：

* 仅选择 N 个最频繁匹配的词项并评分。
* 当您预期大量词项扩展并希望限制负载时很有用。
* 其他有效词项被忽略以保持性能。

以下查询使用 `top_terms_2` 重写方法仅对 `message` 字段中匹配 `warning*` 模式的两个最频繁词项进行评分：

```json
POST /logs/_search
{
  "query": {
    "wildcard": {
      "message": {
        "value": "warning*",
        "rewrite": "top_terms_2"
      }
    }
  }
}
```
{% include copy-curl.html %}

## Top terms boost N

`top_terms_boost_N` 重写方法选择前 N 个匹配词项并应用静态 `boost` 值而不是计算完整的相关性分数。它的工作方式如下：

* 像 `top_terms_N` 一样将扩展限制为前 N 个词项。
* 不计算 TF/IDF，而是为每个词项分配预设的提升值。
* 提供更快的执行和可预测的相关性权重。

以下示例使用 `top_terms_boost_2` 重写参数：

```json
POST /logs/_search
{
  "query": {
    "wildcard": {
      "message": {
        "value": "warning*",
        "rewrite": "top_terms_boost_2"
      }
    }
  }
}
```
{% include copy-curl.html %}

## Top terms blended frequencies N

`top_terms_blended_freqs_N` 重写方法选择前 N 个匹配词项并混合其文档频率以产生更平衡的相关性分数。此方法具有以下特点：

* 选择前 N 个匹配词项并对所有词项应用混合频率。
* 混合使频率不同的词项之间的评分更加平滑。
* 当您希望性能与真实评分兼得时是个好的权衡。

以下示例使用 `top_terms_blended_freqs_2` 重写参数：

```json
POST /logs/_search
{
  "query": {
    "wildcard": {
      "message": {
        "value": "warning*",
        "rewrite": "top_terms_blended_freqs_2"
      }
    }
  }
}
```
{% include copy-curl.html %}
