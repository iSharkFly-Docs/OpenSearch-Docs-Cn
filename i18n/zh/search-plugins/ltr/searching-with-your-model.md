---
layout: default
title: 使用 LTR 优化搜索
nav_order: 70
parent: 学习排序
grand_parent: 优化搜索质量
has_children: false
---

# 使用 LTR 优化搜索

训练模型后，您可以使用 `sltr` 查询来执行它。但是，不建议直接在整个索引上运行查询，因为它可能是 CPU 密集型的，并且会影响 OpenSearch 集群的性能。该查询允许您将训练的模型应用于搜索结果，如以下示例所示：

```json
    POST tmdb/_search
    {
        "query": {
            "sltr": {
                    "params": {
                        "keywords": "rambo"
                    },
                    "model": "my_model"
                }
        }
    }
```
{% include copy-curl.html %}

## 重新评分前 N 个结果

要更有效地执行模型，您可以使用内置的重新评分功能将模型应用于基线相关性查询的前 N 个结果，如以下示例查询所示：

```json
    POST tmdb/_search
    {
        "query": {
            "match": {
                "_all": "rambo"
            }
        },
        "rescore": {
            "window_size": 1000,
            "query": {
                "rescore_query": {
                    "sltr": {
                        "params": {
                            "keywords": "rambo"
                        },
                        "model": "my_model"
                    }
                }
            }
        }
    }
```
{% include copy-curl.html %}

首先对术语 `rambo` 执行 `match`，然后将 `my_model` 应用于前 1,000 个结果。此基线查询用于生成初始结果集，然后使用默认相似性 BM25 概率排名框架对这些结果进行评分以计算相关性分数。

## 重新评分特征子集

您可以通过在 `sltr` 查询中指定 `active_features` 来选择性地对特征子集进行评分，如以下示例所示。这允许您将模型的评分集中在所选特征上，而任何未指定的特征都标记为缺失。您只需要指定与 `active_features` 相关的 `params`。如果您请求的特征名称不是分配的特征集的一部分，则查询会抛出错误。

```json
    POST tmdb/_search
    {
        "query": {
            "match": {
                "_all": "rambo"
            }
        },
        "rescore": {
            "window_size": 1000,
            "query": {
                "rescore_query": {
                    "sltr": {
                        "params": {
                            "keywords": "rambo"
                        },
                        "model": "my_model",
                        "active_features": ["title_query"]
                    }
                }
            }
        }
    }
```
{% include copy-curl.html %}

应用 `my_model` 模型，但仅对 `title_query` 特征进行评分。

## 将 `sltr` 与其他 OpenSearch 功能结合使用

`sltr` 查询可以与以下 OpenSearch 功能和功能集成，以创建更复杂和定制的搜索解决方案，超越将模型应用于您的结果：

-   在应用模型之前使用 OpenSearch 过滤器根据业务规则过滤结果
-   链接多个重新评分以优化结果的相关性
-   使用 `sltr` 重新评分一次以解决相关性问题，第二次处理业务问题
-   在基线查询中降低相关但低质量内容的权重，以防止其被重新评分

## 后续步骤

了解[高级功能]({{site.url}}{{site.baseurl}}/search-plugins/ltr/advanced-functionality/)。
