---
layout: default
title: 神经稀疏查询两阶段
nav_order: 60
parent: 用户定义的搜索处理器
grand_parent: 搜索管道
---

# 神经稀疏查询两阶段处理器
**2.15 版本引入**
{: .label .label-purple }

`neural_sparse_two_phase_processor` 搜索处理器旨在为[神经稀疏搜索]({{site.url}}{{site.baseurl}}/search-plugins/neural-sparse-search/)提供更快的搜索管道。它通过将使用所有令牌对所有文档评分的原始方法分为两个步骤来加速神经稀疏查询：

1. 高权重令牌对文档评分并过滤出排名靠前的文档。
2. 低权重令牌对排名靠前的文档重新评分。

## 请求正文字段

下表列出了所有可用的请求字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`enabled` | 布尔值 | 控制是否启用两阶段处理器。默认为 `true`。
`two_phase_parameter` | 对象 | 表示两阶段参数及其关联值的键值对映射。您可以指定 `prune_ratio`、`expansion_rate`、`max_window_size` 的值或这三个参数的任意组合。可选。
`two_phase_parameter.prune_type` | 字符串 | 分离高权重和低权重令牌的剪枝策略。默认为 `max_ratio`。有关有效值，请参阅[剪枝稀疏向量]({{site.url}}{{site.baseurl}}/api-reference/ingest-apis/processors/sparse-encoding/#pruning-sparse-vectors)。
`two_phase_parameter.prune_ratio` | 浮点数 | 此比率定义如何分离高权重和低权重令牌。阈值通过将令牌的最大分数乘以其 `prune_ratio` 来计算。当 `prune_type` 设置为 `max_ratio` 时，有效值在 [0,1] 范围内。默认为 `0.4`。
`two_phase_parameter.expansion_rate` | 浮点数 | 文档在第二阶段进行微调的速率。第二阶段文档数等于查询大小（默认为 10）乘以其扩展率。有效范围大于 1.0。默认为 `5.0`。
`two_phase_parameter.max_window_size` | 整数 | 可以使用两阶段处理器处理的最大文档数。有效范围大于 50。默认为 `10000`。
`tag` | 字符串 | 处理器的标识符。可选。
`description` | 字符串 | 处理器的描述。可选。

## 示例

以下示例创建一个带有 `neural_sparse_two_phase_processor` 搜索请求处理器的搜索管道。

### 创建搜索管道

以下示例请求创建一个带有 `neural_sparse_two_phase_processor` 搜索请求处理器的搜索管道。处理器在索引级别设置自定义模型 ID，并为两个特定的索引字段提供不同的默认模型 ID：

```json
PUT /_search/pipeline/two_phase_search_pipeline
{
  "request_processors": [
    {
      "neural_sparse_two_phase_processor": {
        "tag": "neural-sparse",
        "description": "This processor is making two-phase processor.",
        "enabled": true,
        "two_phase_parameter": {
          "prune_ratio": custom_prune_ratio,
          "expansion_rate": custom_expansion_rate,
          "max_window_size": custom_max_window_size
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

### 设置搜索管道

创建两阶段管道后，将要使用两阶段管道的索引的 `index.search.default_pipeline` 设置设置为管道的名称：

```json
PUT /index-name/_settings 
{
  "index.search.default_pipeline" : "two_phase_search_pipeline"
}
```
{% include copy-curl.html %}

## 限制

`neural_sparse_two_phase_processor` 有以下限制。

### 版本支持

`neural_sparse_two_phase_processor` 只能与 OpenSearch 2.15 或更高版本一起使用。

### 复合查询支持

仅支持布尔[复合查询]({{site.url}}{{site.baseurl}}/query-dsl/compound/index/)。

还支持带有 boost 参数的神经稀疏查询和布尔查询（不是提升查询）。

## 示例

以下示例显示支持的查询类型的神经稀疏查询。

### 单个神经稀疏查询

```
GET /my-nlp-index/_search
{
  "query": {
    "neural_sparse": {
      "passage_embedding": {
        "query_text": "Hi world"
        "model_id": <model-id>
      }
    }
  }
}
```
{% include copy-curl.html %}

### 嵌套在布尔查询中的神经稀疏查询

```
GET /my-nlp-index/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "neural_sparse": {
            "passage_embedding": {
              "query_text": "Hi world",
              "model_id": <model-id>
            },
            "boost": 2.0
          }
        }
      ]
    }
  }
}
```
{% include copy-curl.html %}
  
## P99 延迟指标
使用在三个 m5.4xlarge Amazon Elastic Compute Cloud (Amazon EC2) 实例上设置的 OpenSearch 集群，OpenSearch 在超过 10 个数据集对应的索引上进行神经稀疏查询 P99 延迟测试。

### 仅文档模式延迟指标

在仅文档模式下，两阶段处理器可以显著降低查询延迟，如以下延迟指标所示：

- 不使用两阶段处理器的平均延迟：53.56 毫秒
- 使用两阶段处理器的平均延迟：38.61 毫秒

这导致整体延迟降低约 27.92%。大多数索引在使用两阶段处理器时显示出显著的延迟降低，降低幅度从 5.14% 到 84.6%。具体的延迟优化值取决于索引内的数据分布。

### 双编码器模式延迟指标

在双编码器模式下，两阶段处理器可以显著降低查询延迟，如以下延迟指标所示：
- 不使用两阶段处理器的平均延迟：300.79 毫秒
- 使用两阶段处理器的平均延迟：121.64 毫秒

这导致整体延迟降低约 59.56%。大多数索引在使用两阶段处理器时显示出显著的延迟降低，降低幅度从 1.56% 到 82.84%。具体的延迟优化值取决于索引内的数据分布。
