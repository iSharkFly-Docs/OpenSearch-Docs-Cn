---
layout: default
title: 高级功能
nav_order: 80
parent: 学习排序
grand_parent: 优化搜索质量
has_children: false
---

# 高级 LTR 功能

OpenSearch 学习排序（LTR）提供额外的功能。建议您在使用这些功能之前对 OpenSearch LTR 有基础的了解。

## 可重用特征

[构建特征]({{site.url}}{{site.baseurl}}/search-plugins/ltr/working-with-features/)涉及上传特征列表。为了避免在多个集合中重复常见特征，您可以维护一个可重用特征库。
	
例如，如果标题字段查询经常在您的特征集中使用，则可以使用特征 API 创建一个可重用的标题查询：

```json
    POST _ltr/_feature/titleSearch
    {
        "feature":
        {
            "params": [
            "keywords"
            ],
            "template": {
            "match": {
                "title": "{{keywords}}"
            }
            }
        }
    }
```
{% include copy-curl.html %}

正常的 CRUD 操作适用，因此您可以使用以下操作删除特征：

```json
DELETE _ltr/_feature/titleSearch
```
{% include copy-curl.html %}


要获取单个特征，您可以使用以下请求：

```json
GET _ltr/_feature/titleSearch
```
{% include copy-curl.html %}

要查看按名称前缀过滤的所有特征的列表，您可以使用以下请求：

```json
GET /_ltr/_feature?prefix=t
```
{% include copy-curl.html %}

要创建或更新特征集，您可以使用以下请求引用 `titleSearch` 特征：

```json
POST /_ltr/_featureset/my_featureset/_addfeatures/titleSearch
```
{% include copy-curl.html %}

这将 `titleSearch` 特征添加到 `my_featureset` 特征集中的下一个序数位置。

## 派生特征

派生特征是建立在其他特征之上的特征。这些可以表示为 [Lucene 表达式](http://lucene.apache.org/core/{{site.lucene_version}}/expressions/index.html?org/apache/lucene/expressions/js/package-summary.html)，并通过 `"template_language": "derived_expression"` 标识。

此外，派生特征可以接受类型为 [`Number`](https://docs.oracle.com/javase/8/docs/api/java/lang/Number.html) 的查询时变量，如[创建特征集]({{site.url}}{{site.baseurl}}/search-plugins/ltr/working-with-features#creating-feature-sets)中所述。

### 脚本特征

脚本特征是一种[派生特征](#派生特征)。这些特征可以访问 `feature_vector`，但它们被实现为原生或 Painless OpenSearch 脚本，而不是 [Lucene 表达式](http://lucene.apache.org/core/{{site.lucene_version}}/expressions/index.html?org/apache/lucene/expressions/js/package-summary.html)。

要标识这些特征，请设置 `"template_language": "script_feature""`。自定义脚本可以通过 [Java Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) 访问 `feature_vector`，如[创建特征集]({{site.url}}{{site.baseurl}}/search-plugins/ltr/working-with-features#creating-feature-sets)中所述。

基于脚本的特征可能会影响 OpenSearch 集群的性能，因此如果您需要高性能查询，最好避免使用它们。
{: .warning}

### 脚本特征参数

脚本特征是 LTR 上下文中的原生或 Painless 脚本。有关更多信息，请参阅 [Painless 脚本语言]({{site.url}}{{site.baseurl}}/scripting/painless/)。这些脚本特征可以接受参数，如 [OpenSearch 脚本文档]({{site.url}}{{site.baseurl}}/api-reference/script-apis/index/)中所述。在使用 LTR 脚本时，您可以覆盖参数值和名称。参数化的优先级按递增顺序如下：

- 参数名称和值直接传递给源脚本，但不在 LTR 脚本参数中。这些不能在查询时配置。
- 参数名称传递给 `sltr` 查询和源脚本，允许在查询时覆盖脚本参数值。
- LTR 脚本参数名称到原生脚本参数名称的间接引用允许您在 LTR 特征定义中使用与底层原生脚本中不同的参数名称。这使您在 LTR 上下文中定义和使用脚本时具有灵活性。

例如，要设置一种可自定义的方式来对搜索结果中的电影进行排名，同时考虑标题匹配和其他可调因素，您可以使用以下请求：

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
            "title": "{{keywords}}"
          }
        }
      },
      {
        "name": "custom_title_query_boost",
        "params": [
          "some_multiplier",
          "ltr_param_foo"
        ],
        "template_language": "script_feature",
        "template": {
          "lang": "painless",
          "source": "(long)params.default_param * params.feature_vector.get('title_query') * (long)params.some_multiplier * (long) params.param_foo",
          "params": {
            "default_param": 10,
            "some_multiplier": "some_multiplier",
            "extra_script_params": {
              "ltr_param_foo": "param_foo"
            }
          }
        }
      }
    ]
  }
}
```
{% include copy-curl.html %}

## 多特征存储

特征存储对应于一个独立的 LTR 系统，包括由单个索引和缓存支持的特征、特征集和模型。特征存储通常代表单个搜索问题或应用程序，例如 Wikipedia 或 Wikitravel。要在 OpenSearch 集群中使用多个特征存储，您可以使用提供的 API 创建和管理它们。

例如，首先创建 `wikipedia` 特征存储：

```json
PUT _ltr/wikipedia
```
{% include copy-curl.html %}

然后在该存储中创建特征集：

```json
POST _ltr/wikipedia/_featureset/attempt_1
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
            "title": "{{keywords}}"
          }
        }
      }
    ]
  }
}
```
{% include copy-curl.html %}

在记录特征时，您可以使用查询 `sltr` 部分中的 `store` 参数指定特征存储，如以下示例结构所示。如果您不提供 `store` 参数，则使用默认存储来查找特征集。

```json
{
  "sltr": {
    "_name": "logged_featureset",
    "featureset": "attempt_1",
    "store": "wikipedia",
    "params": {
      "keywords": "star"
    }
  }
}
```
{% include copy-curl.html %}

要删除特征集，您可以使用以下操作：

```json
DELETE _ltr/wikipedia/_featureset/attempt_1
```
{% include copy-curl.html %}

## 模型缓存

模型缓存插件使用内部缓存来存储编译的模型。要强制重新编译模型，您可以清除特征存储的缓存：

```json
POST /_ltr/_clearcache
```
{% include copy-curl.html %}

要获取特定存储的集群范围缓存统计信息，请使用以下请求：

```json
GET /_ltr/_cachestats
```
{% include copy-curl.html %}

您可以使用以下节点设置控制内部缓存的特性：

```
# 将缓存使用限制为 12 兆字节（默认为 10mb 或 max_heap/10 如果更低）ltr.caches.max_mem: 12mb
# 插入 10 分钟后驱逐缓存条目（默认为 1 小时，设置为 0 禁用）ltr.caches.expire_after_write: 10m
# 访问 10 分钟后驱逐缓存条目（默认为 1 小时，设置为 0 禁用）ltr.caches.expire_after_read: 10m
```
{% include copy.html %}

## 额外记录

如[记录特征]({{site.url}}{{site.baseurl}}/search-plugins/ltr/logging-features/)中所述，您可以使用记录扩展返回每个文档的特征值。对于原生脚本，您还可以返回额外的任意信息以及记录的特征。

对于原生脚本，`extra_logging` 参数被注入到脚本参数中。此参数是一个 [`Supplier<Map<String,Object>>`](https://docs.oracle.com/javase/8/docs/api/java/util/function/Supplier.html)，仅在记录获取阶段提供非空 `Map<String,Object>`。您添加到此映射的任何值都会与记录的特征一起返回：

```java
{
    @Override
    public double runAsDouble() {
    ...
        Map<String,Object> extraLoggingMap = ((Supplier<Map<String,Object>>) getParams().get("extra_logging")).get();
        if (extraLoggingMap != null) {
            extraLoggingMap.put("extra_float", 10.0f);
            extraLoggingMap.put("extra_string", "additional_info");
        }
    ...
    }
}
```
{% include copy-curl.html %}

如果访问了额外记录映射，它将作为记录特征的附加条目返回。记录特征的格式（包括额外记录信息）将类似于以下示例：

```json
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
        },
        {
            "name": "extra_logging",
            "value": {
                "extra_float": 10.0,
                "extra_string": "additional_info"
            }
        }
    ]
}
```
{% include copy-curl.html %}

## 特征分数缓存

默认情况下，特征分数缓存插件为模型推理和特征分数记录计算特征分数。例如，如果您编写一个查询来重新评分前 100 个文档并返回前 10 个带特征分数的文档，则插件会为模型推理计算前 100 个文档的特征分数，然后计算并记录前 10 个文档的分数。

以下查询显示此行为：

```json
POST tmdb/_search
{
    "size": 10,
    "query": {
        "match": {
            "_all": "rambo"
        }
    },
    "rescore": {
        "window_size" : 100,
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
    },
    "ext": {
        "ltr_log": {
            "log_specs": {
                "name": "log_entry1",
                "rescore_index": 0
            }
        }
    }
}
```
{% include copy-curl.html %}

在某些环境中，缓存模型推理的特征分数并将它们重用于记录可能更快。要启用特征分数缓存，请在作为特征分数记录目标的 `sltr` 查询中添加 `cache: "true"` 标志，如以下示例所示：

```json
{
   "sltr":{
      "cache":true,
      "params":{
         "keywords":"rambo"
      },
      "model":"my_model"
   }
}
```
{% include copy-curl.html %}

## 统计信息

您可以使用统计 API 检索插件的整体状态和统计信息。要执行此操作，请发送以下请求：

```json
GET /_plugins/_ltr/stats
```
{% include copy-curl.html %}

响应包括有关集群、配置的存储、各种插件组件的缓存统计信息以及请求计数的信息：

```json
{
   "_nodes":{
      "total":1,
      "successful":1,
      "failed":0
   },
   "cluster_name":"es-cluster",
   "stores":{
      "_default_":{
         "model_count":10,
         "featureset_count":1,
         "feature_count":0,
         "status":"green"
      }
   },
   "status":"green",
   "nodes":{
      "2QtMvxMvRoOTymAsoQbxhw":{
         "cache":{
            "feature":{
               "eviction_count":0,
               "miss_count":0,
               "hit_count":0,
               "entry_count":0,
               "memory_usage_in_bytes":0
            },
            "featureset":{
               "eviction_count":0,
               "miss_count":0,
               "hit_count":0,
               "entry_count":0,
               "memory_usage_in_bytes":0
            },
            "model":{
               "eviction_count":0,
               "miss_count":0,
               "hit_count":0,
               "entry_count":0,
               "memory_usage_in_bytes":0
            }
         },
         "request_total_count": 0,
         "request_error_count": 0
      }
   }
}
```
{% include copy-curl.html %}

您可以使用过滤器通过发送以下请求检索单个统计信息：

```json
GET /_plugins/_ltr/stats/{stat}
```
{% include copy-curl.html %}

下表列出了可用的 `stat` 值。

统计 | 描述
:--- | :---
`stores` | 有关配置的特征存储的信息。
`status` | 插件的整体状态。
`cache` | 各种插件组件（特征、特征集和模型）的每节点缓存统计信息。
`request_total_count` | 执行的 LTR 查询数量的每节点计数器。
`request_error_count` | 失败的 LTR 查询数量的每节点计数器。

您可以通过发送以下请求将信息限制为集群中的单个节点：

```json
GET /_plugins/_ltr/{nodeId}/stats
GET /_plugins/_ltr/{nodeId}/stats/{stat}
```

## TermStat 查询
实验性
{: .label .label-red }

`TermStatQuery` 处于实验阶段，领域特定语言（DSL）可能会随着代码的推进而改变。有关稳定的术语统计访问，请参阅 [`ExplorerQuery`]({{site.url}}{{site.baseurl}}/search-plugins/ltr/feature-engineering/#getting-raw-term-statistics)。

`TermStatQuery` 是旧版 `ExplorerQuery` 的重新设计版本。它提供了一种更清晰的方式来指定术语，并为实验提供了更大的灵活性。此查询返回与 `ExplorerQuery` 相同的数据，但允许您指定自定义 Lucene 表达式来检索所需的数据，如以下示例所示：

```json
POST tmdb/_search
{
    "query": {
        "term_stat": {
            "expr": "df",
            "aggr": "max",
            "terms": ["rambo", "rocky"],
            "fields": ["title"]
        }
    }
}
```
{% include copy-curl.html %}

`expr` 参数用于指定 Lucene 表达式。此表达式按每个术语运行。表达式可以是简单的统计类型或包含多个统计类型的自定义公式，例如 `(tf * idf) / 2`。Lucene 表达式上下文中可用的统计类型列在下表中。

类型 | 描述
:---| :---
`df` | 术语的直接文档频率。例如，如果 `rambo` 在多个文档的三个电影标题中出现，则值将为 `3`。
`idf` | 使用公式 `log((NUM_DOCS+1)/(raw_df+1)) + 1` 的逆文档频率（IDF）计算。
`tf` | 文档的术语频率。例如，如果 `rambo` 在同一文档的电影简介中出现三次，则值将为 `3`。
`tp` | 文档的术语位置。可以为单个术语返回多个位置，因此您应该查看 `pos_aggr` 参数的行为。
`ttf` | 索引中术语的总术语频率。例如，如果 `rambo` 在所有文档的 `overview` 字段中总共被提及 100 次，则值将为 `100`。

`aggr` 参数指定要应用于从 `expr` 收集的统计信息的聚合类型。例如，如果您指定术语 `rambo` 和 `rocky`，则查询会收集两个术语的统计信息。因为您只能返回单个值，所以您需要决定使用哪个统计计算。可用的聚合类型有 `min`、`max`、`avg`、`sum` 和 `stddev`。查询还提供以下计数：`matches`（当前文档中匹配的术语数）和 `unique`（查询中传递的唯一术语数）。

`terms` 参数指定要收集统计信息的术语数组。仅支持单个术语，不支持短语或跨度查询。如果您的字段是分词的，您可以在数组中的一个字符串中传递多个术语。

`fields` 参数指定要检查指定 `terms` 的字段。如果未指定 `analyzer`，则使用每个字段配置的 `search_analyzer`。

可选参数列在下表中。

类型 | 描述
:---| :---
`analyzer` | 如果指定，则使用此分析器而不是每个字段配置的 `search_analyzer`。
`pos_aggr` | 因为每个术语可以有多个位置，您可以使用此参数指定应用于术语位置的聚合。这支持与 `aggr` 参数相同的值，默认为 `avg`。

### 脚本注入

脚本注入提供了将术语统计信息注入脚本上下文的能力。在使用 `ScriptFeatures` 时，您可以传递一个带有 `terms`、`fields` 和 `analyzer` 参数的 `term_stat` 对象。然后，名为 `termStats` 的注入变量提供对自定义脚本中原始值的访问。这通过让您访问所有底层数据来启用高级特征工程。

要访问匹配令牌的计数，请使用 `params.matchCount.get`。要访问唯一令牌计数，请使用 `params.uniqueTerms`。

您可以在脚本定义中硬编码 `term_stat` 参数，或传递要在查询时设置的参数。例如，以下示例查询定义了一个特征集，其中脚本特征使用硬编码的 `term_stat` 参数：

```json
POST _ltr/_featureset/test
{
   "featureset": {
     "features": [
       {
         "name": "injection",
         "template_language": "script_feature",
         "template": {
           "lang": "painless",
           "source": "params.termStats['df'].size()",
           "params": {
             "term_stat": {
                "analyzer": "!standard",
                "terms": ["rambo rocky"],
                "fields": ["overview"]
             }
           }
         }
       }
     ]
   }
}
```
{% include copy-curl.html %}

在本地指定分析器名称时必须以感叹号(!)为前缀。否则，它们将被视为参数查找值。
{: .note}

要设置参数查找，您可以传递要从中提取值的参数名称，如以下示例请求所示：

```json
POST _ltr/_featureset/test
{
   "featureset": {
     "features": [
       {
         "name": "injection",
         "template_language": "script_feature",
         "template": {
           "lang": "painless",
           "source": "params.termStats['df'].size()",
           "params": {
             "term_stat": {
                "analyzer": "analyzerParam",
                "terms": "termsParam",
                "fields": "fieldsParam"
             }
           }
         }
       }
     ]
   }
}
```
{% include copy-curl.html %}

或者，您可以将 `term_stat` 参数作为查询时参数传递，如以下请求所示：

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
                        "featureset": "test",
                        "params": {
                          "analyzerParam": "standard",
                          "termsParam": ["troutman"],
                          "fieldsParam": ["overview"]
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
