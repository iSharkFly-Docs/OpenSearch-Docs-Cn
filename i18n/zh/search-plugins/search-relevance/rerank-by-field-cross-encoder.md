---
layout: default
title: 使用交叉编码器按字段重排序
parent: 重排序搜索结果
grand_parent: 优化搜索质量
has_children: false
nav_order: 30
---

# 使用交叉编码器模型按字段重排序
**2.18 版本引入**
{: .label .label-purple }

在本教程中，您将学习如何使用托管在 Amazon SageMaker 上的交叉编码器模型重排序搜索结果并提高搜索相关性。

要重排序文档，您需要配置一个在查询时处理搜索结果的搜索管道。管道拦截搜索结果并将它们传递给 [`ml_inference` 搜索响应处理器]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/ml-inference-search-response/)，该处理器调用交叉编码器模型。模型生成用于[按字段]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/rerank-by-field/)重排序匹配文档的分数。

## 先决条件：在 Amazon SageMaker 上部署模型

运行以下代码在 Amazon SageMaker 上部署模型。在此示例中，您将使用托管在 Amazon SageMaker 上的 [`ms-marco-MiniLM-L-6-v2`](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L-6-v2) Hugging Face 交叉编码器模型。我们建议使用 GPU 以获得更好的性能：

```python
import sagemaker
import boto3
from sagemaker.huggingface import HuggingFaceModel

sess = sagemaker.Session()
role = sagemaker.get_execution_role()

hub = {
    'HF_MODEL_ID':'cross-encoder/ms-marco-MiniLM-L-6-v2',
    'HF_TASK':'text-classification'
}
huggingface_model = HuggingFaceModel(
    transformers_version='4.37.0',
    pytorch_version='2.1.0',
    py_version='py310',
    env=hub,
    role=role, 
)
predictor = huggingface_model.deploy(
    initial_instance_count=1, # number of instances
    instance_type='ml.m5.xlarge' # ec2 instance type
)
```
{% include copy.html %}

部署模型后，您可以通过进入 AWS 管理控制台中的 Amazon SageMaker 控制台并在左侧选项卡上选择 **Inference > Endpoints** 来找到模型端点。记下创建的模型的 URL；您将使用它来创建连接器。

## 使用重排序运行搜索

要使用重排序运行搜索，请按照以下步骤操作：

1. [创建连接器](#步骤-1创建连接器)。
1. [注册模型](#步骤-2注册模型)。
1. [将文档摄取到索引中](#步骤-3将文档摄取到索引中)。
1. [创建搜索管道](#步骤-4创建搜索管道)。
1. [使用重排序进行搜索](#步骤-5使用重排序进行搜索)。

## 步骤 1：创建连接器

通过在 `actions.url` 参数中提供模型 URL 来创建到交叉编码器模型的连接器：

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "SageMaker cross-encoder model",
  "description": "Test connector for SageMaker cross-encoder hosted model",
  "version": 1,
  "protocol": "aws_sigv4",
  "credential": {
		"access_key": "<YOUR_ACCESS_KEY>",
		"secret_key": "<YOUR_SECRET_KEY>",
		"session_token": "<YOUR_SESSION_TOKEN>"
  },
  "parameters": {
    "region": "<REGION>",
    "service_name": "sagemaker"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "url": "<YOUR_SAGEMAKER_ENDPOINT_URL>",
      "headers": {
        "content-type": "application/json"
      },
      "request_body": "{ \"inputs\": { \"text\": \"${parameters.text}\", \"text_pair\": \"${parameters.text_pair}\" }}"
    }
  ]
}
```
{% include copy-curl.html %}

记下响应中包含的连接器 ID；您将在下一步中使用它。

## 步骤 2：注册模型

要注册模型，请在 `connector_id` 参数中提供连接器 ID：

```json
POST /_plugins/_ml/models/_register
{
  "name": "Cross encoder model",
  "version": "1.0.1",
  "function_name": "remote",
  "description": "Using a SageMaker endpoint to apply a cross encoder model",
  "connector_id": "<YOUR_CONNECTOR_ID>"
} 
```
{% include copy-curl.html %}


## 步骤 3：将文档摄取到索引中

创建索引并摄取包含纽约市各区信息的示例文档：

```json
POST /nyc_areas/_bulk
{ "index": { "_id": 1 } }
{ "borough": "Queens", "area_name": "Astoria", "description": "Astoria is a neighborhood in the western part of Queens, New York City, known for its diverse community and vibrant cultural scene.", "population": 93000, "facts": "Astoria is home to many artists and has a large Greek-American community. The area also boasts some of the best Mediterranean food in NYC." } 
{ "index": { "_id": 2 } }
{ "borough": "Queens", "area_name": "Flushing", "description": "Flushing is a neighborhood in the northern part of Queens, famous for its Asian-American population and bustling business district.", "population": 227000, "facts": "Flushing is one of the most ethnically diverse neighborhoods in NYC, with a large Chinese and Korean population. It is also home to the USTA Billie Jean King National Tennis Center." } 
{ "index": { "_id": 3 } }
{ "borough": "Brooklyn", "area_name": "Williamsburg", "description": "Williamsburg is a trendy neighborhood in Brooklyn known for its hipster culture, vibrant art scene, and excellent restaurants.", "population": 150000, "facts": "Williamsburg is a hotspot for young professionals and artists. The neighborhood has seen rapid gentrification over the past two decades." } 
{ "index": { "_id": 4 } }
{ "borough": "Manhattan", "area_name": "Harlem", "description": "Harlem is a historic neighborhood in Upper Manhattan, known for its significant African-American cultural heritage.", "population": 116000, "facts": "Harlem was the birthplace of the Harlem Renaissance, a cultural movement that celebrated Black culture through art, music, and literature." } 
{ "index": { "_id": 5 } }
{ "borough": "The Bronx", "area_name": "Riverdale", "description": "Riverdale is a suburban-like neighborhood in the Bronx, known for its leafy streets and affluent residential areas.", "population": 48000, "facts": "Riverdale is one of the most affluent areas in the Bronx, with beautiful parks, historic homes, and excellent schools." } 
{ "index": { "_id": 6 } }
{ "borough": "Staten Island", "area_name": "St. George", "description": "St. George is the main commercial and cultural center of Staten Island, offering stunning views of Lower Manhattan.", "population": 15000, "facts": "St. George is home to the Staten Island Ferry terminal and is a gateway to Staten Island, offering stunning views of the Statue of Liberty and Ellis Island." }
```
{% include copy-curl.html %}

## 步骤 4：创建搜索管道

接下来，创建用于重排序的搜索管道。在搜索管道配置中，`input_map` 和 `output_map` 定义了如何为交叉编码器模型准备输入数据以及如何解释模型的输出以进行重排序：

- `input_map` 指定搜索文档和查询中的哪些字段应用作模型输入：
    - `text` 字段映射到索引文档中的 `facts` 字段。它提供模型将分析的文档特定内容。
    - `text_pair` 字段从搜索请求中动态检索搜索查询文本（`multi_match.query`）。

    `text`（文档 `facts`）和 `text_pair`（搜索 `query`）的组合允许交叉编码器模型比较文档与查询的相关性，考虑它们的语义关系。

- `output_map` 字段指定模型的输出如何映射到响应中的字段：
    - 响应中的 `rank_score` 字段将存储模型的相关性分数，该分数将用于执行重排序。
    
使用 `by_field` 重排序类型时，`rank_score` 字段将包含与 `_score` 字段相同的分数。要从搜索结果中删除 `rank_score` 字段，请将 `remove_target_field` 设置为 `true`。

比较原始分数和重排序分数可以帮助您评估搜索相关性的改进。要将原始 BM25 分数与重排序分数进行比较，请将 `keep_previous_score` 设置为 `true`。原始分数包含在搜索结果中用于调试目的，默认存储在 `previous_score` 字段中。如果您的索引已经包含名为 `previous_score` 的文档字段，请将 `previous_score_field` 设置为不同的名称，以便重排序处理器不会覆盖现有字段。

    
要创建搜索管道，请发送以下请求：

```json
PUT /_search/pipeline/my_pipeline
{
  "response_processors": [
    {
      "ml_inference": {
        "tag": "ml_inference",
        "description": "This processor runs ml inference during search response",
        "model_id": "<model_id_from_step_3>",
        "function_name": "REMOTE",
        "input_map": [
          {
            "text": "facts",
            "text_pair":"$._request.query.multi_match.query"
          }
        ],
        "output_map": [
          {
            "rank_score": "$.score"
          }
        ],
        "full_response_path": false,
        "model_config": {},
        "ignore_missing": false,
        "ignore_failure": false,
        "one_to_one": true
      },
       
      "rerank": {
        "by_field": {
          "target_field": "rank_score",
          "remove_target_field": true,
          "keep_previous_score": true,
          "previous_score_field": "original_query_score"
        }
      }
    
    }
  ]
}
```
{% include copy-curl.html %}

## 步骤 5：使用重排序进行搜索

使用以下请求搜索索引文档并使用交叉编码器模型重排序。该请求检索 `description` 或 `facts` 字段中包含任何指定术语的文档。然后使用这些术语来比较和重排序匹配的文档：

```json
POST /nyc_areas/_search?search_pipeline=my_pipeline
{
  "query": {
    "multi_match": {
      "query": "artists art creative community",
      "fields": ["description", "facts"]
    }
  }
}
```
{% include copy-curl.html %}

在响应中，`original_query_score` 字段包含文档的 BM25 分数，这是如果您没有应用管道文档将获得的分数。请注意，虽然 BM25 将"Astoria"排名最高，但交叉编码器模型优先考虑"Harlem"，因为它匹配了更多的搜索术语：

```json
{
  "took": 4,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 3,
      "relation": "eq"
    },
    "max_score": 0.03418137,
    "hits": [
      {
        "_index": "nyc_areas",
        "_id": "4",
        "_score": 0.03418137,
        "_source": {
          "area_name": "Harlem",
          "description": "Harlem is a historic neighborhood in Upper Manhattan, known for its significant African-American cultural heritage.",
          "original_query_score": 1.6489418,
          "borough": "Manhattan",
          "facts": "Harlem was the birthplace of the Harlem Renaissance, a cultural movement that celebrated Black culture through art, music, and literature.",
          "population": 116000
        }
      },
      {
        "_index": "nyc_areas",
        "_id": "1",
        "_score": 0.0090838,
        "_source": {
          "area_name": "Astoria",
          "description": "Astoria is a neighborhood in the western part of Queens, New York City, known for its diverse community and vibrant cultural scene.",
          "original_query_score": 2.519608,
          "borough": "Queens",
          "facts": "Astoria is home to many artists and has a large Greek-American community. The area also boasts some of the best Mediterranean food in NYC.",
          "population": 93000
        }
      },
      {
        "_index": "nyc_areas",
        "_id": "3",
        "_score": 0.0032599436,
        "_source": {
          "area_name": "Williamsburg",
          "description": "Williamsburg is a trendy neighborhood in Brooklyn known for its hipster culture, vibrant art scene, and excellent restaurants.",
          "original_query_score": 1.5632852,
          "borough": "Brooklyn",
          "facts": "Williamsburg is a hotspot for young professionals and artists. The neighborhood has seen rapid gentrification over the past two decades.",
          "population": 150000
        }
      }
    ]
  },
  "profile": {
    "shards": []
  }
}
```

## 后续步骤

- 有关使用 Cohere Rerank 按字段重排序结果的教程，请参阅[使用 Cohere Rerank 按字段重排序搜索结果]({{site.url}}{{site.baseurl}}/tutorials/reranking/reranking-by-field/)。
