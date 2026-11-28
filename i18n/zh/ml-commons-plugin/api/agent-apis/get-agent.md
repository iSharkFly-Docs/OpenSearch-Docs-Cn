---
layout: default
title: 获取代理
parent: 代理 API
grand_parent: ML Commons API
nav_order: 20
---

# 获取代理
**2.12 版本引入**
{: .label .label-purple }

这是一项实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想提供反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/ml-commons/issues/1161)。
{: .warning}

您可以使用 `agent_id` 检索代理信息。

## 路径和 HTTP 方法

```json
GET /_plugins/_ml/agents/<agent_id>
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `agent_id` | 字符串 | 要检索的代理的代理 ID。 |


#### 请求示例

```json
GET /_plugins/_ml/agents/N8AE1osB0jLkkocYjz7D
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "name": "Test_Agent_For_RAG",
  "type": "flow",
  "description": "this is a test agent",
  "tools": [
    {
      "type": "VectorDBTool",
      "parameters": {
        "input": "${parameters.question}",
        "source_field": """["text"]""",
        "embedding_field": "embedding",
        "index": "my_test_data",
        "model_id": "zBRyYIsBls05QaITo5ex"
      },
      "include_output_in_agent_response": false
    },
    {
      "type": "MLModelTool",
      "description": "A general tool to answer any question",
      "parameters": {
        "model_id": "ygAzT40Bdo8gePIqxk0H",
        "prompt": """

Human:You are a professional data analyst. You will always answer question based on the given context first. If the answer is not directly shown in the context, you will analyze the data and find the answer. If you don't know the answer, just say don't know. 

 Context:
${parameters.VectorDBTool.output}

Human:${parameters.question}

Assistant:"""
      },
      "include_output_in_agent_response": false
    }
  ],
  "created_time": 1706821658743,
  "last_updated_time": 1706821658743
}
```

## 响应字段

有关响应字段的描述，请参阅[注册代理 API 请求字段]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent#request-fields)。