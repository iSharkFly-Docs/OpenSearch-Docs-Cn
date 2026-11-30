---
layout: default
title: 使用特征
nav_order: 30
parent: 学习排序
grand_parent: 优化搜索质量
has_children: false
---

# 使用特征

以下部分描述了学习排序插件提供的特定功能。此信息将帮助您为学习排序（LTR）系统构建和上传特征。有关学习排序插件的角色和功能的更多信息，请参阅 [ML 排序核心概念]({{site.url}}{{site.baseurl}}/search-plugins/ltr/core-concepts/)和[插件范围]({{site.url}}{{site.baseurl}}/search-plugins/ltr/fits-in/)。

## 了解特征在学习排序插件中的作用

学习排序插件将_特征_定义为 _OpenSearch 查询_。当您使用搜索词和其他相关参数执行 OpenSearch 查询时，结果分数是可以在训练数据中使用的值。例如，特征可能包括字段上的基本 `match` 查询，例如 `title`：

```json
{
    "query": {
        "match": {
            "title": "{% raw %}{{keywords}}{% endraw %}"
        }
    }
}
```
{% include copy-curl.html %}

除了简单的基于查询的特征外，您还可以使用文档属性（例如 `popularity`）作为特征。例如，您可以使用 function score 查询来获取平均电影评分：

```json
{
    "query": {
        "function_score": {
            "functions": {
                "field": "vote_average"
            },
            "query": {
                "match_all": {}
            }
        }
    }
}
```
{% include copy-curl.html %}

另一个例子是基于位置的查询，例如地理距离过滤器：

```json
{
    "query": {
        "bool" : {
            "must" : {
                "match_all" : {}
            },
            "filter" : {
                "geo_distance" : {
                    "distance" : "200km",
                    "pin.location" : {
                        "lat" : "{% raw %}{{users_lat}}{% endraw %}",
                        "lon" : "{% raw %}{{users_lon}}{% endraw %}"
                    }
                }
            }
        }
    }
}
```
{% include copy-curl.html %}

这些类型的查询是您正在训练的排序 `f` 函数的构建块，它们在数学上组合以确定相关性分数。

## 在 LTR 查询中使用 Mustache 模板

LTR 查询中的特征使用 Mustache 模板。这允许您将变量插入搜索查询中。例如，您可以有一个使用 `{% raw %}{{keywords}}{% endraw %}` 插入搜索词的查询。或者您可以使用 `{% raw %}{{users_lat}}{% endraw %}` 和 `{% raw %}{{users_lon}}{% endraw %}` 来包含位置。这使您能够灵活地个性化搜索。

## 上传和命名特征

学习排序插件使您能够创建和修改特征。定义特征后，您可以记录它们以用于模型训练。通过将记录的特征数据与判断列表结合，您可以训练模型。模型准备好后，您可以上传它，然后将其应用于搜索查询。

## 初始化默认特征存储

学习排序插件使用特征存储来存储有关特征和模型的元数据。通常，每个主要搜索实现有一个特征存储，例如 [Wikipedia](http://wikipedia.org) 与 [Wikitravel](http://wikitravel.org) 相比。

对于大多数用例，您可以使用默认特征存储并避免管理多个特征存储。要初始化默认特征存储，请运行以下请求：

```
PUT _ltr
```
{% include copy-curl.html %}

如果需要从头开始，可以使用以下操作删除默认特征存储：

```
DELETE _ltr
```
{% include copy-curl.html %}

删除特征存储会删除所有现有的特征和模型数据。
{: .warning}

本指南的其余部分使用默认特征存储。

## 使用特征和特征集

_特征集_是已分组在一起的特征集合。您可以使用特征集记录多个特征值以进行离线训练。创建新模型时，您将相关特征集复制到模型定义中。

## 创建特征集

要创建特征集，您可以发送 POST 请求。创建特征集时，您提供一个名称和一个可选的特征列表，如以下示例请求所示：

```json
POST _ltr/_featureset/more_movie_features
{
    "featureset": {
        "features": [
            {
                "name": "title_query",
                "params": [
                    "keywords"
                ],
                "template_language": "mustache",
                "template": {
                    "match": {
                        "title": "{% raw %}{{keywords}}{% endraw %}"
                    }
                }
            },
            {
                "name": "title_query_boost",
                "params": [
                    "some_multiplier"
                ],
                "template_language": "derived_expression",
                "template": "title_query * some_multiplier"
            },
            {
                "name": "custom_title_query_boost",
                "params": [
                    "some_multiplier"
                ],
                "template_language": "script_feature",
                "template": {
                    "lang": "painless",
                    "source": "params.feature_vector.get('title_query') * (long)params.some_multiplier",
                    "params": {
                        "some_multiplier": "some_multiplier"
                    }
                }
            }
        ]
    }
}
```
{% include copy-curl.html %}

## 管理特征集

要获取特定的特征集，您可以使用以下请求：

```
GET _ltr/_featureset/more_movie_features
```
{% include copy-curl.html %}

要查看所有定义的特征集的列表，您可以使用以下请求：

```
GET _ltr/_featureset
```
{% include copy-curl.html %}

如果您有许多特征集，可以使用前缀过滤列表，如以下示例请求所示：

```
GET _ltr/_featureset?prefix=mor
```
{% include copy-curl.html %}

这仅返回名称以 `mor` 开头的特征集。

如果需要重新开始，可以使用以下请求删除特征集：

```
DELETE _ltr/_featureset/more_movie_features
```
{% include copy-curl.html %}

## 验证特征

添加新特征时，您应该验证特征是否按预期工作。您可以通过在特征创建请求中添加 `validation` 块来执行此操作。这允许学习排序插件在添加特征之前运行查询，及早发现任何问题。如果您不运行此验证，您可能直到后来才发现查询（虽然是有效的 JSON）包含格式错误的 OpenSearch 查询。

要运行验证，您可以指定测试参数和要使用的索引，如以下示例验证块所示：

```json
"validation": {
    "params": {
        "keywords": "rambo"
    },
    "index": "tmdb"
},
```
{% include copy-curl.html %}

将验证块放在特征集定义旁边。在以下示例中，`match` 查询格式不正确（Mustache 模板中缺少花括号）。验证失败，返回错误：

```json
{
    "validation": {
      "params": {
          "keywords": "rambo"
      },
      "index": "tmdb"
    },
    "featureset": {
        "features": [
            {
                "name": "title_query",
                "params": [
                    "keywords"
                ],
                "template_language": "mustache",
                "template": {
                    "match": {
                        "title": "{% raw %}{{keywords{% endraw %}"
                    }
                }
            }
        ]
    }
}
```
{% include copy-curl.html %}

## 扩展特征集

您最初可能不知道哪些特征最有用。在这些情况下，您可以稍后向现有特征集添加新特征以进行记录和模型评估。例如，如果要创建 `user_rating` 特征，可以使用特征集追加 API，如以下示例请求所示：

```json
POST /_ltr/_featureset/my_featureset/_addfeatures
{
    "features": [{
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
    }]
}
```
{% include copy-curl.html %}

## 强制唯一特征名称

学习排序插件强制每个特征具有唯一名称。这是因为某些模型训练库按名称引用特征。在前面的示例中，您不能添加新的 `user_rating` 特征而不导致错误，因为该特征名称已被使用。

## 将特征集视为列表

特征集更像是有序列表而不是简单的集合。每个特征都有名称和序数位置。一些 LTR 训练应用程序（例如 RankLib）按其序数位置引用特征（例如，第 1 个特征、第 2 个特征）。其他可能使用特征名称。在处理记录的特征时，您可能需要同时处理序数和名称，因为序数会被保留以维护列表顺序。

## 后续步骤

了解[特征工程]({{site.url}}{{site.baseurl}}/search-plugins/ltr/feature-engineering/)和[高级功能]({{site.url}}{{site.baseurl}}/search-plugins/ltr/advanced-functionality/)。
