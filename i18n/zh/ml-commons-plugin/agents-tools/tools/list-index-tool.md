---
layout: default
title: 列出索引工具
has_children: false
has_toc: false
nav_order: 35
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# 列出索引工具
**3.0 版本引入**
{: .label .label-purple }
<!-- vale on -->

`ListIndexTool` 检索 OpenSearch 集群的索引信息，类似于 [List Indices API]({{site.url}}{{site.baseurl}}/api-reference/list/list-indices/)。

从 OpenSearch 3.0 版本开始，`ListIndexTool` 取代了 `CatIndexTool`。
{: .note}

## 步骤 1：注册将运行 ListIndexTool 的流式代理

流式代理按顺序运行一系列工具，并返回最后一个工具的输出。要创建流式代理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_ListIndex_tool",
  "type": "flow",
  "description": "this is a test agent for the ListIndexTool",
  "tools": [
    {
      "type": "ListIndexTool",
      "name": "DemoListIndexTool",
      "parameters": {
        "input": "${parameters.question}"
      }
    }
  ]
}
```
{% include copy-curl.html %} 

有关参数描述，请参阅[注册参数](#register-parameters)。

OpenSearch 返回一个代理 ID：

```json
{
  "agent_id": "9X7xWI0Bpc3sThaJdY9i"
}
```

## 步骤 2：运行代理

在运行代理之前，请确保您已添加示例 OpenSearch Dashboards 的 `Sample eCommerce orders` 数据集。要了解更多信息，请参阅[添加示例数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/#add-sample-data)。

然后，通过发送以下请求运行代理：

```json
POST /_plugins/_ml/agents/9X7xWI0Bpc3sThaJdY9i/_execute
{
  "parameters": {
    "question": "How many indices do I have?"
  }
}
```
{% include copy-curl.html %} 

OpenSearch 返回索引信息：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": """row,health,status,index,uuid,pri(number of primary shards),rep(number of replica shards),docs.count(number of available documents),docs.deleted(number of deleted documents),store.size(store size of primary and replica shards),pri.store.size(store size of primary shards)
1,green,open,.plugins-ml-model-group,lHgGEgJhT_mpADyOZoXl2g,1,0,9,2,16.7kb,16.7kb
2,green,open,.plugins-ml-config,G7gxGQB7TZeQzBasHd5PUg,1,0,1,0,3.9kb,3.9kb
3,green,open,sample-ecommerce,UPYOQcAfRGqFAlSxcZlRjw,1,0,40320,0,2mb,2mb
4,green,open,.plugins-ml-model,WYcjBHcnRuSDHeVWPVupoA,1,0,191,45,2.1gb,2.1gb
5,green,open,opensearch_dashboards_sample_data_ecommerce,wnE6r7OvSPqc5YHj8wHSLA,1,0,4675,0,4.9mb,4.9mb
...
"""
        }
      ]
    }
  ]
}
```

## 注册参数

下表列出了注册代理时可用的所有工具参数。

<!-- vale off -->
参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`indices` | 数组 | 可选 | 要在其上运行列出索引操作的一个或多个索引的数组，指定为 JSON 数组（例如，`["index1", "index2"]`）。默认为空数组，表示所有索引。
`local` | 布尔值 | 可选 | 当为 `true` 时，仅从本地节点检索信息，而不是从集群管理器节点检索。默认为 `false`。
`page_size` | 整数 | 可选 | 指定使用 List Indices API 时每页返回的索引结果数。API 以分页方式检索索引状态。默认为 `100`。
`include_unloaded_segments` | 布尔值 | 可选 | 当为 `true` 时，索引统计信息包括未加载到内存中的段的信息。默认为 `false`。
<!-- vale on -->

## 执行参数

下表列出了运行代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`question` | 字符串 | 必需 | 要发送给 LLM 的自然语言问题。

## 测试工具

您可以将此工具作为代理工作流程的一部分运行，也可以使用 [Execute Tool API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/execute-tool/) 独立运行。Execute Tool API 对于测试单个工具或执行独立操作很有用。
