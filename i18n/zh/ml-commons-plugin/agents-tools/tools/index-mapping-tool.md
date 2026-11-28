---
title: Index Mapping 工具
---

<!-- vale off -->
# Index Mapping 工具
<Badge type="tip" text="2.12 版本引入" />

<!-- vale on -->

::: danger WARNING
这是一项实验性功能，不建议在生产环境中使用。如需了解该功能的最新进展或提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/ml-commons/issues/1161)。    
:::

`IndexMappingTool` 检索集群中索引的映射和设置信息。

## 步骤 1：注册将运行 IndexMappingTool 的流程代理

流程代理按顺序运行一系列工具并返回最后一个工具的输出。要创建流程代理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_IndexMapping_tool",
  "type": "flow",
  "description": "this is a test agent for the IndexMappingTool",
  "tools": [
      {
      "type": "IndexMappingTool",
      "name": "DemoIndexMappingTool",
      "parameters": {
        "index": "${parameters.index}",
        "input": "${parameters.question}"
      }
    }
  ]
}
```

有关参数描述，请参阅[注册参数](#注册参数)。

OpenSearch 返回代理 ID：

```json
{
  "agent_id": "9X7xWI0Bpc3sThaJdY9i"
}
```

## 步骤 2：运行代理

在运行代理之前，请确保添加示例 OpenSearch Dashboards `Sample eCommerce orders` 数据集。要了解更多信息，请参阅[添加示例数据](/dashboards/quickstart#adding-sample-data)。

然后，通过发送以下请求来运行代理，提供索引名称和问题：

```json
POST /_plugins/_ml/agents/9X7xWI0Bpc3sThaJdY9i/_execute
{
  "parameters": {
    "index": [ "sample-ecommerce" ],
    "question": "What fields are in the sample-ecommerce index?"
  }
}
```

OpenSearch 返回指定索引的映射和设置：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": """index: sample-ecommerce

mappings:
properties={items_purchased_failure={type=integer}, items_purchased_success={type=integer}, order_id={type=integer}, timestamp={type=date}, total_revenue_usd={type=integer}}

settings:
index.creation_date=1706752839713
index.number_of_replicas=1
index.number_of_shards=1
index.provided_name=sample-ecommerce
index.replication.type=DOCUMENT
index.uuid=UPYOQcAfRGqFAlSxcZlRjw
index.version.created=137217827

"""
        }
      ]
    }
  ]
}
```

## 注册参数

下表列出了注册代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`input` | String | 必需 | 用于返回索引信息的用户输入。
`index` | Array | 必需 | 要获取映射和设置信息的一个或多个索引的逗号分隔列表。默认为空列表，表示所有索引。
`local` | Boolean | 可选 | 是否仅从本地节点返回信息，而不是从集群管理器节点返回（默认为 `false`）。

## 执行参数

下表列出了运行代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`question` | String | 必需 | 发送给 LLM 的自然语言问题。
`index` | Array | 可选 | 要获取映射和设置信息的一个或多个索引的逗号分隔列表。默认为空列表，表示所有索引。
