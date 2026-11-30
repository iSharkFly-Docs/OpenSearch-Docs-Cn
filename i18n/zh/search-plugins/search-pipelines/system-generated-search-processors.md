---
layout: default
title: 系统生成的搜索处理器
nav_order: 50
has_children: false
parent: 搜索管道
---

# 系统生成的搜索处理器
**3.3 版本引入**
{: .label .label-purple }

系统生成的搜索处理器是 OpenSearch 根据搜索请求自动创建的处理器。与您在管道中手动配置的[用户定义处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/search-processors/)不同，系统生成的处理器在使用某些功能时会自动触发，从而无需手动配置处理器。

## 启用系统生成的搜索处理器

要启用系统生成的搜索处理器创建，请将 `cluster.search.enabled_system_generated_factories` 集群设置设置为 `*`（所有工厂）或明确列出要启用的工厂。以下示例启用 `mmr_over_sample_factory`、`mmr_rerank_factory` 和 `semantic-highlighter`：

```json
PUT _cluster/settings
{
  "persistent": {
    "cluster.search.enabled_system_generated_factories": [
      "mmr_over_sample_factory",
      "mmr_rerank_factory",
      "semantic-highlighter"
    ]
  }
}
```
{% include copy-curl.html %}

## 处理器类型

OpenSearch 支持以下类型的系统生成处理器：

* [搜索请求处理器](#系统生成的搜索请求处理器)
* [搜索响应处理器](#系统生成的搜索响应处理器)

每个系统生成的处理器在固定的执行阶段运行，要么在同一类型的用户定义处理器之前运行，要么在之后运行。
{: .note}

### 系统生成的搜索请求处理器

下表列出了可用的系统生成搜索请求处理器。

| 处理器名称    | 处理器工厂名称    | 执行阶段     | 触发条件                                          | 描述                                                                                                                                         |
| ----------------- | ------------------------- | ------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mmr_over_sample` | `mmr_over_sample_factory` | 在任何用户定义的请求处理器之后运行。 | 当搜索请求在 `ext` 对象中包含 `mmr` 参数时触发。请参阅[使用 MMR 重排序的向量搜索]({{site.url}}{{site.baseurl}}/vector-search/specialized-operations/vector-search-mmr/)。 | 调整 `knn` 或 `neural` 查询的查询大小和 `k` 值，以过采样候选项用于最大边际相关性（MMR）重排序。 |
| `knn_default_excludes` | `knn_default_excludes_factory` | 在任何用户定义的请求处理器之前运行。 | 对于每个搜索请求触发，除非请求已通过将 `_source` 设置为 `true` 或 `false` 或将 `stored_fields` 设置为 `_none_` 来指定如何返回源。仅适用于包含启用 `_source` 的 `knn_vector` 字段的索引。请参阅[自动从搜索结果中排除向量]({{site.url}}{{site.baseurl}}/vector-search/performance-tuning-search/#automatically-exclude-vectors-from-search-results)。 | 将所有 `knn_vector` 字段添加到 `_source.excludes`，以便默认情况下从搜索响应中省略向量。请求的 `_source.includes` 或 `_source.excludes` 中已列出的字段保持不变。 |

### 系统生成的搜索响应处理器

下表列出了可用的系统生成搜索响应处理器。

| 处理器名称 | 处理器工厂名称 | 执行阶段    | 触发条件                                          | 描述                                                                                                                               |
| -------------- | ---------------------- | ------------------ | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `mmr_rerank`   | `mmr_rerank_factory`   | 在任何用户定义的响应处理器之前运行。 | 当搜索请求在 `ext` 对象中包含 `mmr` 参数时触发。请参阅[使用 MMR 重排序的向量搜索]({{site.url}}{{site.baseurl}}/vector-search/specialized-operations/vector-search-mmr/)。 | 使用 MMR 对过采样结果进行重排序，并将其减少到原始查询大小。  |
| `semantic-highlighter` | `semantic-highlighter` | 在任何用户定义的响应处理器之后运行。 | 当搜索请求包含 `type` 设置为 `semantic` 的 `highlight` 对象并在 `ext` 对象中包含 `semantic_highlighting_batch` 参数时触发。请参阅 [`semantic` 高亮器]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/highlight/#the-semantic-highlighter)。 | 执行语义高亮的批量推理处理。 |

## 限制

以下限制适用于系统生成的处理器：

- OpenSearch 对于给定的搜索请求，**每个处理器类型和执行阶段仅支持一个系统生成的处理器**。由于每个处理器类型（请求和响应）可以在两个执行阶段（用户定义处理器之前或之后）运行，因此单个搜索请求可以包含多个系统生成的处理器，只要它们是不同类型或在不同执行阶段运行。此限制确保确定性执行顺序和可预测的行为。

## 相关文档

- [使用 MMR 重排序的向量搜索]({{site.url}}{{site.baseurl}}/vector-search/specialized-operations/vector-search-mmr/)
- [自动从搜索结果中排除向量]({{site.url}}{{site.baseurl}}/vector-search/performance-tuning-search/#automatically-exclude-vectors-from-search-results)
