---
layout: default
title: 记录特征分数
nav_order: 50
parent: 学习排序
grand_parent: 优化搜索质量
has_children: false
---

# 记录特征分数

需要记录特征值才能训练模型。这是学习排序插件的关键组件——当您搜索时，来自特征集的特征值会被记录，以便它们可以用于训练。这使得能够发现有效地使用该特征集预测相关性的模型。

<!-- vale off -->
## sltr 查询
<!-- vale on -->

`sltr` 查询是运行特征和评估模型的主要方法。在记录时，使用 `sltr` 查询执行每个特征查询并检索特征分数。以下示例请求显示了与 [`hello-ltr`](https://github.com/o19s/hello-ltr) 演示架构一起使用的特征集结构：

```json
PUT _ltr/_featureset/more_movie_features
{
    "name": "more_movie_features",
    "features": [
        {
            "name": "body_query",
            "params": [
                "keywords"
                ],
            "template": {
                "match": {
                    "overview": "{% raw %}{{keywords}}{% endraw %}"
                }
            }
        },
        {
            "name": "title_query",
            "params": [
                "keywords"
            ],
            "template": {
                "match": {
                    "title": "{% raw %}{{keywords}}{% endraw %}"
                }
            }
        }
    ]
}
```
{% include copy-curl.html %}

## 常见用例

以下部分描述了记录特征集的常见用例。

### 将特征值与判断列表连接

如果判断列表已经可用，您可以为每个关键字/文档对连接特征值以创建完整的训练集。例如，考虑以下判断列表：

```
grade,keywords,docId
4,rambo,7555
3,rambo,1370
3,rambo,1369
4,rocky,4241
```
{% include copy-curl.html %}

需要为每个搜索词检索所有具有判断的文档的特征值，一次一个搜索词。例如，从 `rambo` 搜索开始，可以为相关文档创建过滤器，如下所示：

```json
{
    "filter": [
        {"terms": {
                "_id": ["7555", "1370", "1369"]
        }}
    ]
}
```
{% include copy-curl.html %}

学习排序插件必须指向要记录的特征。插件的一部分 `sltr` 查询可用于此目的。`sltr` 查询有一个 `_name`（命名查询特征）用于引用它，引用先前创建的特征集 `more_movie_features`，并传递搜索关键字 `rambo` 和任何其他必需的参数，如以下示例查询所示：

```json
{
    "sltr": {
        "_name": "logged_featureset",
        "featureset": "more_movie_features",
        "params": {
            "keywords": "rambo"
        }
    }
}
```
{% include copy-curl.html %}

[使用 LTR 搜索]({{site.url}}{{site.baseurl}}/search-plugins/ltr/searching-with-your-model/)提供了用于执行模型的 `sltr` 查询。此 `sltr` 查询用作指导学习排序插件到需要记录的特征集的机制。
{: .note}    

为了避免影响分数，`sltr` 查询作为过滤器注入，如以下示例所示：

```json
{
    "query": {
        "bool": {
            "filter": [
                {
                    "terms": {
                        "_id": [
                            "7555",
                            "1370",
                            "1369"
                        ]
                    }
                },
                {
                    "sltr": {
                        "_name": "logged_featureset",
                        "featureset": "more_movie_features",
                        "params": {
                            "keywords": "rambo"
                        }
                    }
                }
            ]
        }
    }
}
```
{% include copy-curl.html %}

执行此查询将返回三个预期的命中。下一步是启用特征记录以引用要记录的 `sltr` 查询。

记录识别 `sltr` 查询，运行特征集的查询，对每个文档进行评分，并将这些分数作为每个文档的计算字段返回，如以下示例记录结构所示：

```json
"ext": {
    "ltr_log": {
        "log_specs": {
            "name": "log_entry1",
            "named_query": "logged_featureset"
        }
    }
}
```
{% include copy-curl.html %}

日志扩展支持以下参数：

- `name`：从每个文档获取的日志条目的名称。
- `named_query`：对应于 `sltr` 查询的命名查询。
- `rescore_index`：如果 `sltr` 查询在重新评分阶段，则这是重新评分列表中查询的索引。
- `missing_as_zero`：为缺失的特征（当特征不匹配时）生成 `0`。默认为 `false`。
  
要使日志能够定位 `sltr` 查询（无论是在正常查询阶段还是在重新评分期间），必须设置 `named_query` 或 `rescore_index`。
{: .note}

完整示例请求如下：

```json
POST tmdb/_search
{
    "query": {
        "bool": {
            "filter": [
                {
                    "terms": {
                        "_id": ["7555", "1370", "1369"]
                    }
                },
                {
                    "sltr": {
                        "_name": "logged_featureset",
                        "featureset": "more_movie_features",
                        "params": {
                            "keywords": "rambo"
                        }
                }}
            ]
        }
    },
    "ext": {
        "ltr_log": {
            "log_specs": {
                "name": "log_entry1",
                "named_query": "logged_featureset"
            }
        }
    }
}
```
{% include copy-curl.html %}

每个文档现在包含一个日志条目，如以下示例所示：

```json
{
    "_index": "tmdb",
    "_type": "movie",
    "_id": "1370",
    "_score": 20.291,
    "_source": {
        ...
    },
    "fields": {
        "_ltrlog": [
            {
                "log_entry1": [
                    {"name": "title_query"
                     "value": 9.510193},
                    {"name": "body_query
                     "value": 10.7808075}
                ]
            }
        ]
    },
    "matched_queries": [
        "logged_featureset"
    ]
}
```
{% include copy-curl.html %}

判断列表可以与特征值连接以生成训练集。对于关键字 `rambo` 对应文档 `1370` 的行，可以添加以下内容：

```
> 4 qid:1 1:9.510193 2:10.7808075
```
{% include copy-curl.html %}

对所有查询重复此过程。

对于大型判断列表，建议批量记录多个查询的日志。您可以为此目的使用[多搜索]({{site.url}}{{site.baseurl}}/api-reference/multi-search/)功能。
{: .note}

### 记录实时特征集的值

如果您在生产环境中运行，并且在 `sltr` 查询中执行模型，则实时模型可能类似于以下示例请求：

```json
POST tmdb/_search
{
    "query": {
        "match": {
            "_all": "rambo"
        }
    },
    "rescore": {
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

有关模型执行的信息，请参阅[使用 LTR 搜索]({{site.url}}{{site.baseurl}}/search-plugins/ltr/searching-with-your-model/)。
{: .note}

要记录查询的特征值，请应用适当的记录规范以引用 `sltr` 查询，如以下示例所示：

```json
"ext": {
    "ltr_log": {
        "log_specs": {
            "name": "log_entry1",
            "rescore_index": 0
        }
    }
}
```
{% include copy-curl.html %}

该示例在响应中记录特征，从而使用相同的特征集进行未来的模型重新训练。

### 修改和记录现有特征集

特征集可以扩展。例如，如以下示例请求所示，如果需要合并新特征（例如 `user_rating`），可以将其添加到现有特征集 `more_movie_features`：

``` json
PUT _ltr/_feature/user_rating/_addfeatures
{
    "features": [
        "name": "user_rating",
        "params": [],
        "template_language": "mustache",
        "template" : {
            "function_score": {
                "functions": {
                    "field": "vote_average"
                },
                "query": {
                    "match_all": {}
                }
            }
        }
    ]
}
```
{% include copy-curl.html %}

有关更多信息，请参阅[使用特征]({{site.url}}{{site.baseurl}}/search-plugins/ltr/working-with-features/)。
{: .note}

执行记录时，新特征包含在输出中，如以下示例所示：

``` json
{
    "log_entry1": [
        {
            "name": "title_query",
            "value": 9.510193
        },
        {
            "name": "body_query",
            "value": 10.7808075
        },
        {
            "name": "user_rating",
            "value": 7.8
        }
    ]
}
```
{% include copy-curl.html %}

### 记录建议特征集的值

您可以创建一个全新的特征集用于实验目的，例如 `other_movie_features`，如以下示例请求所示：

```json
PUT _ltr/_featureset/other_movie_features
{
    "name": "other_movie_features",
    "features": [
        {
            "name": "cast_query",
            "params": [
                "keywords"
            ],
            "template": {
                "match": {
                    "cast.name": "{% raw %}{{keywords}}{% endraw %}"
                }
            }
        },
        {
            "name": "genre_query",
            "params": [
                "keywords"
            ],
            "template": {
                "match": {
                    "genres.name": "{% raw %}{{keywords}}{% endraw %}"
                }
            }
        }
    ]
}
```
{% include copy-curl.html %}

通过将特征集 `other_movie_features` 附加为另一个过滤器，可以与实时生产集 `more_movie_features` 一起记录，如以下示例请求所示：

```json
POST tmdb/_search
{
"query": {
    "bool": {
        "filter": [
            { "sltr": {
                "_name": "logged_featureset",
                "featureset": "other_movie_features",
                "params": {
                    "keywords": "rambo"
                }
    }},
            {"match": {
                "_all": "rambo"
            }}
        ]
    }
},
"rescore": {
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

您可以继续根据需要添加任意数量的特征集进行记录。

## 记录场景

一旦您掌握了基础知识，就可以考虑一些现实生活中的特征记录场景。

首先，记录用于从用户分析中开发判断列表，以在交互的精确时间捕获特征的确切值。例如，您可能想知道用户交互精确时间的最近性、标题分数和其他值。这将帮助您分析在训练时哪些特征或因素具有相关性。为此，您可以为将来的实验构建一个综合特征集。

其次，记录可用于重新训练您已有信心的模型。您可能希望使模型与不断变化的索引保持同步，因为模型会随着时间的推移失去效果。您可能已经有 A/B 测试或正在监控业务指标，并注意到模型性能的逐渐下降。

第三，记录在模型开发期间使用。您可能有一个判断列表，但想要与 OpenSearch 的本地副本进行大量迭代。这允许对新特征进行广泛的实验，根据需要向特征集添加和删除它们。虽然此过程可能导致与实时索引略有不同步，但目标是达到一组令人满意的模型参数。一旦实现这一点，就可以使用生产数据训练模型以确认性能水平保持可接受。

## 后续步骤

在[上传训练模型]({{site.url}}{{site.baseurl}}/search-plugins/ltr/training-models/)文档中了解有关训练模型的更多信息。
