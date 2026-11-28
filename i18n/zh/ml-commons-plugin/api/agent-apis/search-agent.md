---
layout: default
title: 搜索代理
parent: 代理 API
grand_parent: ML Commons API
nav_order: 30
---

# 搜索代理
**2.12 版本引入**
{: .label .label-purple }

这是一项实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想提供反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/ml-commons/issues/1161)。
{: .warning}

使用此命令搜索您已创建的代理。您可以在请求体中提供任何 OpenSearch 搜索查询。

## 路径和 HTTP 方法

```json
GET /_plugins/_ml/agents/_search
POST /_plugins/_ml/agents/_search
```

#### 请求示例：搜索所有代理

```json
POST /_plugins/_ml/agents/_search
{
  "query": {
    "match_all": {}
  },
  "size": 1000
}
```
{% include copy-curl.html %}

#### 请求示例：搜索特定类型的代理

```json
POST /_plugins/_ml/agents/_search
{
  "query": {
    "term": {
      "type": {
        "value": "flow"
      }
    }
  }
}
```
{% include copy-curl.html %}

#### 示例：按描述搜索代理

```json
GET _plugins/_ml/agents/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "match": {
            "description": "test agent"
          }
        }
      ]
    }
  },
  "size": 1000
}
```
{% include copy-curl.html %}

#### 响应示例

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
      "value": 6,
      "relation": "eq"
    },
    "max_score": 0.15019803,
    "hits": [
      {
        "_index": ".plugins-ml-agent",
        "_id": "8HXlkI0BfUsSoeNTP_0P",
        "_version": 1,
        "_seq_no": 17,
        "_primary_term": 2,
        "_score": 0.13904166,
        "_source": {
          "created_time": 1707532959502,
          "last_updated_time": 1707532959502,
          "name": "Test_Agent_For_RagTool",
          "description": "this is a test flow agent",
          "type": "flow",
          "tools": [
            {
              "description": "A description of the tool",
              "include_output_in_agent_response": false,
              "type": "RAGTool",
              "parameters": {
                "inference_model_id": "gnDIbI0BfUsSoeNT_jAw",
                "embedding_model_id": "Yg7HZo0B9ggZeh2gYjtu_2",
                "input": "${parameters.question}",
                "source_field": """["text"]""",
                "embedding_field": "embedding",
                "index": "my_test_data",
                "query_type": "neural",
                "prompt": """

Human:You are a professional data analyst. You will always answer question based on the given context first. If the answer is not directly shown in the context, you will analyze the data and find the answer. If you don't know the answer, just say don't know. 

 Context:
${parameters.output_field}

Human:${parameters.question}

Assistant:"""
              }
            }
          ]
        }
      }
    ]
  }
}
```

## 响应字段

有关响应字段的描述，请参阅[注册代理 API 请求字段]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent#request-fields)。
