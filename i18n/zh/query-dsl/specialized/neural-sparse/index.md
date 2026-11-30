---
layout: default
title: Neural sparse
parent: AI 和向量搜索查询
has_children: true
nav_order: 55
redirect_from:
  - /query-dsl/specialized/neural-sparse/
---

# Neural sparse 查询
**2.11 版本引入**
{: .label .label-purple }

`neural_sparse` 查询对向量字段执行 neural sparse 功能的搜索。您可以在两种类型的向量字段上运行此查询：

- **`rank_features` 字段**：用于传统的 [neural sparse 搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-search/)
- **`sparse_vector` 字段**：用于 [neural sparse ANN 搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-ann/)

## Neural sparse 搜索

在 `rank_features` 字段上使用 neural sparse 搜索，以利用倒排索引效率进行传统的稀疏向量搜索。

您可以使用原始稀疏向量或文本运行 neural sparse 搜索。文本可以由内置分析器或分词器模型进行分词。

### 使用原始稀疏向量

直接提供稀疏向量嵌入进行匹配：

```json
"neural_sparse": {
  "<rank_features_field>": {
    "query_tokens": {
      "<token>": <weight>,
      ...
    }
  }
}
```

有关更多信息，请参阅 [Neural sparse search using raw vectors]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-with-raw-vectors/)。

### 使用内置分析器处理文本

提供文本以使用内置深度学习模型分析器进行分词：

```json
"neural_sparse": {
  "<rank_features_field>": {
    "query_text": "<input text>",
    "analyzer": "bert-uncased"
  }
}
```

### 使用自定义模型处理文本

提供文本以使用自定义分词器模型进行分词：

```json
"neural_sparse": {
  "<rank_features_field>": {
    "query_text": "<input text>",
    "model_id": "<model ID>"
  }
}
```

有关更多信息，请参阅 [Generating sparse vector embeddings automatically]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-with-pipelines/)。

## Neural sparse ANN 搜索
**3.3 版本引入**
{: .label .label-purple }

在 `sparse_vector` 字段上使用 neural sparse ANN 搜索以获得更好的查询性能和高召回率。有关更多信息，请参阅 [Neural sparse ANN search]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-ann/)。

Neural sparse ANN 搜索支持两种引擎：Lucene 引擎和原生引擎。您可以通过设置 `method.engine` 在字段映射中选择引擎。两种引擎的查询语法和所有支持的查询参数都相同。有关更多信息，请参阅 [Engines]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-ann/#engines)。

您可以使用原始稀疏向量或文本运行 neural sparse 搜索。

### 使用原始稀疏向量

```json
"neural_sparse": {
  "<sparse_vector_field>": {
    "query_tokens": {
      "<token>": <weight>,
      ...
    },
    "method_parameters": {
      "top_n": 10,
      "heap_factor": 1.0,
      "k": 10
    }
  }
}
```

### 使用模型处理文本

```json
"neural_sparse": {
  "<sparse_vector_field>": {
    "query_text": "<input text>",
    "model_id": "<model ID>",
    "method_parameters": {
      "top_n": 10,
      "heap_factor": 1.0,
      "k": 10
    }
  }
}
```

## 请求正文字段

顶级字段名称指定要对其运行搜索查询的向量字段。您必须指定 `query_text` 或 `query_tokens` 来定义输入。

### 通用字段

这些字段同时支持 `rank_features` 和 `sparse_vector` 字段类型。

| 字段 | 数据类型 | 必需/可选 | 描述 |
|:--- |:--- |:--- |:--- |
| `query_text` | String | 可选 | 要转换为稀疏向量嵌入的查询文本。必须指定 `query_text` 或 `query_tokens`。 |
| `query_tokens` | Map of token (string) to weight (float) | 可选 | 以词元及其权重形式表示的原始稀疏向量。用作 `query_text` 的替代方案，用于直接向量输入。必须指定 `query_text` 或 `query_tokens`。 |
| `model_id` | String | 可选 | 与 `query_text` 一起使用。用于从查询文本生成向量嵌入的稀疏编码模型（用于双编码器模式）或分词器（用于仅文档模式）的 ID。模型/分词器必须在 OpenSearch 中部署后才能用于 neural sparse 搜索。有关更多信息，请参阅 [Using custom models within OpenSearch]({{site.url}}{{site.baseurl}}/ml-commons-plugin/using-ml-models/) 和 [Generating sparse vector embeddings automatically]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-with-pipelines/)。有关在 neural sparse 查询中设置默认模型 ID 的信息，请参阅 [`neural_query_enricher`]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/neural-query-enricher/)。不能与 `analyzer` 同时指定。 |
| `max_token_score` | Float | 可选 |（已弃用）此参数自 OpenSearch 2.12 起已弃用。它仅用于向后兼容，不再影响功能。该参数仍可在请求中提供，但其值没有任何影响。以前用作词汇表中所有词元分数的理论上限。|

### 仅适用于 rank_features 的字段

| 字段 | 数据类型 | 必需/可选 | 描述 |
|:--- |:--- |:--- |:--- |
| `analyzer` | String | 可选 | 与 `query_text` 一起使用。指定用于分词查询文本的内置深度学习模型分析器。有效值为 `bert-uncased` 和 `mbert-uncased`。默认值为 `bert-uncased`。如果既未指定 `model_id` 也未指定 `analyzer`，则使用默认分析器（`bert-uncased`）对文本进行分词。不能与 `model_id` 同时指定。有关更多信息，请参阅 [DL model analyzers]({{site.url}}{{site.baseurl}}/analyzers/supported-analyzers/dl-model-analyzers/)。 |

### 仅适用于 sparse_vector 的字段

| 字段 | 数据类型 | 必需/可选 | 描述 |
|:--- |:--- |:--- |:--- |
| `method_parameters.top_n` | Integer | 可选 | 指定为近似稀疏查询保留的具有最高权重的查询词元数量。 |
| `method_parameters.heap_factor` | Float | 可选 | 控制召回率和性能之间的权衡。较高的值会增加召回率但降低查询速度；较低的值会降低召回率但提高查询速度。 |
| `method_parameters.k` | Integer | 可选 | 指定 [neural sparse ANN 搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-ann/)返回的最高结果数量。 |
| `method_parameters.filter` | Object | 可选 | 对查询结果应用过滤器。过滤器的应用方式取决于为字段配置的引擎。请参阅 [Filtering in neural sparse ANN search]({{site.url}}{{site.baseurl}}/vector-search/filter-search-knn/filtering-in-sparse-search/)。 |

如果过滤器匹配的文档数少于 `k`，两种引擎都会对过滤后的文档运行精确搜索。超过该点后，Lucene 引擎在近似检索后应用过滤器，因此选择性过滤器可能产生少于 `k` 个结果，而原生引擎在过滤集内进行检索，可以返回完整的 `k` 个结果。这种差异由字段映射中配置的引擎决定。
{: .note}

## 示例

以下示例演示了使用 `neural_sparse` 查询。

### 在 rank_features 字段上进行 neural sparse 搜索

您可以在 `rank_features` 字段上使用分析器或模型分词的文本或使用原始向量运行 neural sparse 搜索。

#### 使用分析器分词的文本

要使用分析器分词的文本运行搜索，请在请求中指定 `analyzer`。分析器必须与您在摄取时用于文本分析的模型兼容：

```json
GET my-nlp-index/_search
{
  "query": {
    "neural_sparse": {
      "passage_embedding": {
        "query_text": "Hi world",
        "analyzer": "bert-uncased"
      }
    }
  }
}
```
{% include copy-curl.html %}

有关更多信息，请参阅 [DL model analyzers]({{site.url}}{{site.baseurl}}/analyzers/supported-analyzers/dl-model-analyzers/)。

如果未指定分析器，则使用默认的 `bert-uncased` 分析器：

```json
GET my-nlp-index/_search
{
  "query": {
    "neural_sparse": {
      "passage_embedding": {
        "query_text": "Hi world"
      }
    }
  }
}
```
{% include copy-curl.html %}

#### 使用模型分词的文本

要使用分词器模型分词的文本进行搜索，请在请求中提供模型 ID：

```json
GET my-nlp-index/_search
{
  "query": {
    "neural_sparse": {
      "passage_embedding": {
        "query_text": "Hi world",
        "model_id": "aP2Q8ooBpBj3wT4HVS8a"
      }
    }
  }
}
```
{% include copy-curl.html %}

#### 使用原始向量

要使用稀疏向量进行搜索，请在 `query_tokens` 参数中提供稀疏向量：

```json
GET my-nlp-index/_search
{
  "query": {
    "neural_sparse": {
      "passage_embedding": {
        "query_tokens": {
          "hi" : 4.338913,
          "planets" : 2.7755864,
          "planet" : 5.0969057,
          "mars" : 1.7405145,
          "earth" : 2.6087382,
          "hello" : 3.3210192
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

### 在 sparse_vector 字段上进行 neural sparse ANN 搜索

您可以在 `sparse_vector` 字段上使用文本或原始向量运行 neural sparse ANN 搜索。

#### 使用文本

要使用自然语言进行搜索，请提供 `query_text` 和已部署的稀疏编码模型 ID：

```json
GET sparse-vector-index/_search
{
  "query": {
    "neural_sparse": {
      "sparse_embedding": {
        "query_text": "<input text>",
        "model_id": "<model ID>",
        "method_parameters": {
          "k": 10,
          "top_n": 10,
          "heap_factor": 1.0
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

#### 使用带有方法参数的原始向量

要使用预计算的稀疏向量进行搜索，请在 `query_tokens` 字段中提供向量：

```json
GET sparse-vector-index/_search
{
  "query": {
    "neural_sparse": {
      "sparse_embedding": {
        "query_tokens": {
          "1055": 5.5
        },
        "method_parameters": {
          "heap_factor": 1.0,
          "top_n": 10,
          "k": 10
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

## 后续步骤

- 有关 neural sparse 搜索的更多信息，请参阅 [Neural sparse search]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-search/)。
- 有关 neural sparse ANN 搜索的更多信息，请参阅 [Neural sparse ANN search]({{site.url}}{{site.baseurl}}/vector-search/ai-search/neural-sparse-ann/)。
- 有关字段类型信息，请参阅 [Rank features]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/rank/) 和 [Sparse vector]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/sparse-vector/)。
- 有关过滤 `neural_sparse` 查询结果的信息，请参阅 [Filtering in neural sparse ANN search]({{site.url}}{{site.baseurl}}/vector-search/filter-search-knn/filtering-in-sparse-search/)。
