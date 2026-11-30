---
layout: default
title: 相似度
parent: 调优索引
nav_order: 40
---

# 相似度

相似度定义了在搜索操作期间如何对匹配的文档进行评分和排名。OpenSearch 使用相似度算法计算相关性分数，以确定搜索结果的顺序。

每个字段都可以有自己的相似度配置，从而对不同类型的内容如何评分进行精细控制。您可以在索引级别的索引设置中定义自定义相似度算法。配置后，您可以使用 [`similarity` 映射参数]({{site.url}}{{site.baseurl}}/mappings/mapping-parameters/similarity/)将这些算法应用于特定字段。

配置自定义相似度设置是一项高级功能。内置的相似度对于大多数用例来说已经足够了。

## 在索引级别配置相似度

OpenSearch 使用 BM25 作为所有字段的默认相似度。您可以更改索引的默认相似度，以将单一相似度算法应用于该索引中的所有字段。

### 在索引创建时设置默认相似度

您可以在创建索引时设置默认相似度：

```json
PUT /product_catalog
{
  "settings": {
    "index": {
      "similarity": {
        "default": {
          "type": "boolean"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

当您使用特殊的 `default` 名称时，相似度会自动应用于索引中的所有字段。您无需在各个字段映射中指定相似度。

### 在索引创建后更改默认相似度

相似度设置不是动态的，因此在打开的索引上更新它们会失败。要在索引创建后更改默认相似度，请关闭索引、更新设置，然后重新打开它。

首先，关闭索引：

```json
POST /product_catalog/_close
```
{% include copy-curl.html %}

接下来，更新默认相似度：

```json
PUT /product_catalog/_settings
{
  "index": {
    "similarity": {
      "default": {
        "type": "DFR",
        "basic_model": "g",
        "after_effect": "l",
        "normalization": "h2",
        "normalization.h2.c": "3.0"
      }
    }
  }
}
```
{% include copy-curl.html %}

最后，重新打开索引：

```json
POST /product_catalog/_open
```
{% include copy-curl.html %}

要验证默认相似度是否已更改，请发送以下请求：

```json
GET /product_catalog/_settings
```
{% include copy-curl.html %}

响应确认默认相似度已更新：

```json
{
  "product_catalog": {
    "settings": {
      "index": {
        "replication": {
          "type": "DOCUMENT"
        },
        "number_of_shards": "1",
        "provided_name": "product_catalog",
        "similarity": {
          "default": {
            "basic_model": "g",
            "type": "DFR",
            "normalization": "h2",
            "after_effect": "l",
            "normalization.h2": {
              "c": "3.0"
            }
          }
        },
        "creation_date": "1761328470322",
        "number_of_replicas": "1",
        "uuid": "YFr9ts8VSaSV-YkHZP3mYQ",
        "version": {
          "created": "137227827"
        }
      }
    }
  }
}
```

### 更改相似度类型时的参数持久性

从一种相似度类型更改为另一种时，OpenSearch 会保留先前配置的参数。如果新的相似度类型不支持这些参数，更新将失败。

例如，将默认相似度从 `DFR` 更改为 `boolean`。首先，关闭索引：

```json
POST /product_catalog/_close
```
{% include copy-curl.html %}

然后更新默认相似度：

```json
PUT /product_catalog/_settings
{
  "index": {
    "similarity": {
      "default": {
        "type": "boolean"
      }
    }
  }
}
```
{% include copy-curl.html %}

请求失败，因为 `DFR` 参数仍然设置：

```json
{
  "error": {
    "root_cause": [
      {
        "type": "illegal_argument_exception",
        "reason": "Unknown settings for similarity of type [boolean]: [normalization.h2.c, normalization, after_effect, basic_model]"
      }
    ],
    "type": "illegal_argument_exception",
    "reason": "Unknown settings for similarity of type [boolean]: [normalization.h2.c, normalization, after_effect, basic_model]"
  },
  "status": 400
}
```

要解决此问题，请在同一请求中将旧参数显式设置为 `null`：

```json
PUT /product_catalog/_settings
{
  "index": {
    "similarity": {
      "default": {
        "type": "boolean",
        "basic_model": null,
        "after_effect": null,
        "normalization": null,
        "normalization.h2.c": null
      }
    }
  }
}
```
{% include copy-curl.html %}

然后重新打开索引：

```json
POST /product_catalog/_open
```
{% include copy-curl.html %}

## 在字段级别配置内置相似度

OpenSearch 提供可以直接在字段映射中使用的内置相似度算法（`BM25` 和 `boolean`）。要在字段级别配置相似度，请在创建索引时将其应用于字段。以下示例将 `boolean` 相似度应用于 `content` 字段：

```json
PUT /blog_posts_2/
{
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "similarity": "boolean"
      }
    }
  }
}
```
{% include copy-curl.html %}

在此示例中，只有 `content` 字段使用 `boolean` 相似度。索引中的其他字段将使用默认的 `BM25` 相似度。

## 配置自定义相似度

对于更高级的用例，您可以定义可应用于特定字段的命名自定义相似度。当索引中的不同字段需要不同的评分算法时，此方法提供了更大的灵活性。

配置命名自定义相似度需要两步过程：

1. 在索引设置中使用自定义名称定义相似度。
2. 在映射中将相似度应用于特定字段。

### 步骤 1：定义自定义相似度

以下示例创建具有自定义 `DFR` 相似度配置的索引：

```json
PUT /blog_posts
{
  "settings": {
    "index": {
      "similarity": {
        "blog_similarity": {
          "type": "DFR",
          "basic_model": "g",
          "after_effect": "l",
          "normalization": "h2",
          "normalization.h2.c": "3.0"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

### 步骤 2：将自定义相似度应用于字段

定义相似度后，您必须在映射中将其显式应用于特定字段。与默认相似度不同，自定义相似度不会自动应用于所有字段：

```json
PUT /blog_posts/_mapping
{
  "properties": {
    "content": {
      "type": "text",
      "similarity": "blog_similarity"
    }
  }
}
```
{% include copy-curl.html %}

在此示例中，只有 `content` 字段使用自定义 `blog_similarity`。索引中的其他字段（如果有）继续使用默认的 `BM25` 相似度，除非另有明确配置。

## 可用的相似度类型

OpenSearch 支持以下相似度类型。

### BM25 相似度（默认）

`BM25` 相似度基于 TF/IDF，包括内置的词频归一化。它适用于大多数文本字段，特别是较短的字段，如标题和名称。

`BM25` 相似度支持以下参数。

| 参数 | 描述 | 默认值 | 必需 |
|-----------|-------------|---------|----------|
| `k1` | 控制非线性词频归一化（饱和度）。 | `1.2` | 否 |
| `b` | 控制文档长度归一化词频值的程度。 | `0.75` | 否 |
| `discount_overlaps` | 确定在计算规范时是否忽略重叠标记（位置增量为 0 的标记）。 | `true`（计算规范时忽略重叠标记） | 否 |

### Boolean 相似度

内置的 `boolean` 相似度为所有匹配的文档分配相同的常量分数，当您只需要确定文档是否匹配而不是它们的相关性时很有用。此相似度忽略词频、文档长度和其他评分因素。

`boolean` 相似度不支持参数。

### DFR 相似度

`DFR` 相似度实现了用于文档评分的[偏离随机性](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/DFRSimilarity.html)框架。

`DFR` 相似度支持以下参数。

| 参数 | 描述 | 有效值 | 必需 |
|-----------|-------------|------------------|----------|
| `basic_model` | DFR 框架的基本模型。 | [`g`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/BasicModelG.html)、[`if`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/BasicModelIF.html)、[`in`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/BasicModelIn.html)、[`ine`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/BasicModelIne.html) | 是 |
| `after_effect` | DFR 框架的后效模型。 | [`b`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/AfterEffectB.html)、[`l`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/AfterEffectL.html) | 是 |
| `normalization` | DFR 框架的归一化模型。`h1`、`h2` 和 `h3` 接受可选的 `c` 参数，指定为 `normalization.h1.c`、`normalization.h2.c` 或 `normalization.h3.c`。`z` 接受可选的 `z` 参数，指定为 `normalization.z.z`，其值必须大于 0 且小于 0.5。`no` 不接受参数。 | [`no`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/Normalization.NoNormalization.html)、[`h1`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/NormalizationH1.html)、[`h2`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/NormalizationH2.html)、[`h3`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/NormalizationH3.html)、[`z`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/NormalizationZ.html) | 是 |

### DFI 相似度

`DFI` 相似度实现了[偏离独立性（DFI）](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/DFISimilarity.html)模型。

`DFI` 相似度支持以下参数。

| 参数 | 描述 | 有效值 | 必需 |
|-----------|-------------|------------------|----------|
| `independence_measure` | DFI 模型的独立性度量。 | [`standardized`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/IndependenceStandardized.html)、[`saturated`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/IndependenceSaturated.html)、[`chisquared`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/IndependenceChiSquared.html) | 是 |

使用 `DFI` 相似度时，避免删除停用词以获得最佳相关性。频率低于预期的术语将获得 0 分。

### IB 相似度

`IB` 相似度使用[基于信息的模型](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/IBSimilarity.html)，该模型分析符号分布中基本元素的重复使用。

`IB` 相似度支持以下参数。

| 参数 | 描述 | 有效值 | 必需 |
|-----------|-------------|------------------|----------|
| `distribution` | `IB` 框架的分布模型。 | [`ll`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/DistributionLL.html)、[`spl`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/DistributionSPL.html) | 是 |
| `lambda` | `IB` 框架的 lambda 模型。 | [`df`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/LambdaDF.html)、[`ttf`](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/LambdaTTF.html) | 是 |
| `normalization` | `IB` 框架的归一化模型。 | 与 `DFR` 相似度相同的选项 | 是 |

<!-- vale off -->
### LM Dirichlet 相似度
<!-- vale on -->

`LMDirichlet` 相似度使用带有 Dirichlet 平滑的[语言模型相似度](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/LMDirichletSimilarity.html)。

`LMDirichlet` 相似度支持以下参数。

| 参数 | 描述 | 默认值 | 必需 |
|-----------|-------------|---------|----------|
| `mu` | 平滑参数。 | `2000` | 否 |

出现次数少于语言模型预测的术语将获得 0 分。

<!-- vale off -->
### LM Jelinek Mercer 相似度
<!-- vale on -->

`LMJelinekMercer` 相似度使用带有 Jelinek-Mercer 平滑的[语言模型相似度](https://lucene.apache.org/core/{{site.lucene_version}}/core/org/apache/lucene/search/similarities/LMJelinekMercerSimilarity.html)。

`LMJelinekMercer` 相似度支持以下参数。

| 参数 | 描述 | 默认值 | 必需 |
|-----------|-------------|---------|----------|
| `lambda` | 插值参数。对于标题查询，大约 `0.1` 的值效果良好，而对于较长的查询，`0.7` 更好。 | `0.1` | 否 |

### 脚本化相似度

`scripted` 相似度允许使用 OpenSearch 的脚本功能自定义评分逻辑。

在为 `scripted` 相似度编写脚本时，您可以访问以下变量。这些变量允许您基于词频、文档频率、字段统计信息和文档特征实现自定义评分算法。

| 变量 | 描述 |
|----------|-------------|
| `weight` | 文档无关的权重（如果提供了 `weight_script`，则从中获取，否则为 `1.0`）。 |
| `query.boost` | 应用于术语的查询级提升因子。 |
| `field.docCount` | 具有此字段的文档总数。 |
| `field.sumDocFreq` | 此字段中所有术语的文档频率之和。 |
| `field.sumTotalTermFreq` | 此字段中所有术语的总词频之和。 |
| `term.docFreq` | 包含此特定术语的文档数。 |
| `term.totalTermFreq` | 此术语在所有文档中的总出现次数。 |
| `doc.freq` | 此术语在当前文档中的频率。 |
| `doc.length` | 当前文档中的术语总数。 |

为确保正确的搜索行为，`scripted` 相似度必须遵循以下规则：

- 返回的分数必须为正数。
- 当 `doc.freq` 增加而所有其他变量保持不变时，分数不得降低。
- 当 `doc.length` 增加而所有其他变量保持不变时，分数不得增加。

以下示例显示了自定义 TF-IDF 实现。

首先，创建索引并定义脚本来计算相似度：

```json
PUT /research_papers
{
  "settings": {
    "number_of_shards": 1,
    "similarity": {
      "custom_tfidf": {
        "type": "scripted",
        "script": {
          "source": "double tf = Math.sqrt(doc.freq); double idf = Math.log((field.docCount+1.0)/(term.docFreq+1.0)) + 1.0; double norm = 1/Math.sqrt(doc.length); return query.boost * tf * idf * norm;"
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "abstract": {
        "type": "text",
        "similarity": "custom_tfidf"
      }
    }
  }
}
```
{% include copy-curl.html %}

索引示例文档：

```json
PUT /research_papers/_doc/1
{
  "abstract": "machine learning algorithms data mining"
}
```
{% include copy-curl.html %}

```json
PUT /research_papers/_doc/2
{
  "abstract": "data analysis statistical methods"
}
```
{% include copy-curl.html %}

刷新索引：

```json
POST /research_papers/_refresh
```
{% include copy-curl.html %}

现在您可以搜索索引并请求评分解释：

```json
GET /research_papers/_search?explain=true
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "abstract": "machine"
          }
        }
      ],
      "boost": 2.0
    }
  }
}
```
{% include copy-curl.html %}

响应显示自定义 TF-IDF 计算，匹配文档的分数为 `1.2570862`。`_explanation` 部分显示脚本可用的所有变量及其在此特定搜索中的值：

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
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.2570862,
    "hits": [
      {
        "_shard": "[research_papers][0]",
        "_node": "KfEEGG7_SsKZVFqI4ko2FA",
        "_index": "research_papers",
        "_id": "1",
        "_score": 1.2570862,
        "_source": {
          "abstract": "machine learning algorithms data mining"
        },
        "_explanation": {
          "value": 1.2570862,
          "description": "weight(abstract:machine in 0) [PerFieldSimilarity], result of:",
          "details": [
            {
              "value": 1.2570862,
              "description": "score from ScriptedSimilarity(weightScript=[null], script=[Script{type=inline, lang='painless', idOrCode='double tf = Math.sqrt(doc.freq); double idf = Math.log((field.docCount+1.0)/(term.docFreq+1.0)) + 1.0; double norm = 1/Math.sqrt(doc.length); return query.boost * tf * idf * norm;', options={}, params={}}]) computed from:",
              "details": [
                {
                  "value": 1.0,
                  "description": "weight",
                  "details": []
                },
                {
                  "value": 2.0,
                  "description": "query.boost",
                  "details": []
                },
                {
                  "value": 2,
                  "description": "field.docCount",
                  "details": []
                },
                {
                  "value": 9,
                  "description": "field.sumDocFreq",
                  "details": []
                },
                {
                  "value": 9,
                  "description": "field.sumTotalTermFreq",
                  "details": []
                },
                {
                  "value": 1,
                  "description": "term.docFreq",
                  "details": []
                },
                {
                  "value": 1,
                  "description": "term.totalTermFreq",
                  "details": []
                },
                {
                  "value": 1.0,
                  "description": "doc.freq",
                  "details": []
                },
                {
                  "value": 5,
                  "description": "doc.length",
                  "details": []
                }
              ]
            }
          ]
        }
      }
    ]
  }
}
```

您可以通过将文档无关的计算分离到名为 `weight_script` 的另一个脚本中来提高性能。对于匹配许多文档的查询，`weight_script` 对每个术语运行一次，而主 `script` 对每个文档运行一次。`weight_script` 生成的分数在 `weight` 变量中可用：

```json
PUT /research_papers_optimized
{
  "settings": {
    "number_of_shards": 1,
    "similarity": {
      "optimized_tfidf": {
        "type": "scripted",
        "weight_script": {
          "source": "double idf = Math.log((field.docCount+1.0)/(term.docFreq+1.0)) + 1.0; return query.boost * idf;"
        },
        "script": {
          "source": "double tf = Math.sqrt(doc.freq); double norm = 1/Math.sqrt(doc.length); return weight * tf * norm;"
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "abstract": {
        "type": "text",
        "similarity": "optimized_tfidf"
      }
    }
  }
}
```
{% include copy-curl.html %}

将相同的示例文档索引到 `research_papers_optimized`，刷新索引，然后运行相同的查询。响应显示优化后的相似度如何工作：

```json
{
  "took": 2,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.2570862,
    "hits": [
      {
        "_shard": "[research_papers_optimized][0]",
        "_node": "KfEEGG7_SsKZVFqI4ko2FA",
        "_index": "research_papers_optimized",
        "_id": "1",
        "_score": 1.2570862,
        "_source": {
          "abstract": "machine learning algorithms data mining"
        },
        "_explanation": {
          "value": 1.2570862,
          "description": "weight(abstract:machine in 0) [PerFieldSimilarity], result of:",
          "details": [
            {
              "value": 1.2570862,
              "description": "score from ScriptedSimilarity(weightScript=[Script{type=inline, lang='painless', idOrCode='double idf = Math.log((field.docCount+1.0)/(term.docFreq+1.0)) + 1.0; return query.boost * idf;', options={}, params={}}], script=[Script{type=inline, lang='painless', idOrCode='double tf = Math.sqrt(doc.freq); double norm = 1/Math.sqrt(doc.length); return weight * tf * norm;', options={}, params={}}]) computed from:",
              "details": [
                {
                  "value": 2.8109303,
                  "description": "weight",
                  "details": []
                },
                {
                  "value": 2.0,
                  "description": "query.boost",
                  "details": []
                },
                {
                  "value": 2,
                  "description": "field.docCount",
                  "details": []
                },
                {
                  "value": 9,
                  "description": "field.sumDocFreq",
                  "details": []
                },
                {
                  "value": 9,
                  "description": "field.sumTotalTermFreq",
                  "details": []
                },
                {
                  "value": 1,
                  "description": "term.docFreq",
                  "details": []
                },
                {
                  "value": 1,
                  "description": "term.totalTermFreq",
                  "details": []
                },
                {
                  "value": 1.0,
                  "description": "doc.freq",
                  "details": []
                },
                {
                  "value": 5,
                  "description": "doc.length",
                  "details": []
                }
              ]
            }
          ]
        }
      }
    ]
  }
}
```

在此优化示例中：

- `weight_script` 计算分数 `2.8109303`（IDF + 查询提升，对所有文档相同）。
- 主 `script` 使用预先计算的 `weight` 值计算文档特定因子。
- 最终分数为 `1.2570862`（与单脚本方法相同，但效率更高）。

`weight_script` 参数名称是保留的，不能更改。结果始终在主脚本中的 `weight` 变量中可用。
{: .note}

## 相关文档

- [`similarity` 映射参数]({{site.url}}{{site.baseurl}}/mappings/mapping-parameters/similarity/)
