---
layout: default
title: 网络搜索工具
has_children: false
has_toc: false
nav_order: 130
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# 网络搜索工具
**3.0 版本引入**
{: .label .label-purple }
<!-- vale on -->

`WebSearchTool` 根据用户的问题检索搜索结果。它支持 [Google](#using-google-as-a-search-engine)、Bing 和 [DuckDuckGo](#using-duckduckgo-as-a-search-engine) 作为搜索引擎，或者可以使用[自定义 API](#using-a-custom-api-as-a-search-engine) 执行搜索。

## 使用 DuckDuckGo 作为搜索引擎

要将 DuckDuckGo 作为搜索引擎与 `WebSearchTool` 一起使用，请按照以下步骤操作。

### 步骤 1：注册将运行 WebSearchTool 的流式代理

流式代理按顺序运行一系列工具，并返回最后一个工具的输出。要创建流式代理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_WebSearch_tool",
  "type": "flow",
  "description": "this is a test agent for the WebSearchTool",
  "tools": [
    {
      "type": "WebSearchTool",
      "name": "DuckduckgoWebSearchTool",
      "parameters": {
        "engine": "duckduckgo",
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

### 步骤 2：运行代理

然后，通过发送以下请求运行代理（DuckDuckGo 不需要任何凭据）：

```json
POST /_plugins/_ml/agents/9X7xWI0Bpc3sThaJdY9i/_execute
{
  "parameters": {
    "question": "How to create a index pattern in OpenSearch?"
  }
}
```
{% include copy-curl.html %} 

OpenSearch 返回网络搜索结果：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": """
            {
                "next_page": "https://html.duckduckgo.com/html?q=how+to+create+index+pattern+in+OpenSearch&ia=web&dc=11",
                "items": [
                  {
                    "url": "http://someurl",
                    "title": "the page result title",
                    "content": "the page content..."
                  },
                  {
                    "url": "https://anotherurl",
                    "title": "the page result title",
                    "content": "the page content..."
                  }
                  ...
                ]
            }
          """
        }
      ]
    }
  ]
}
```

## 使用 Google 作为搜索引擎

要将 Google 作为搜索引擎与 `WebSearchTool` 一起使用，请按照以下步骤操作。

### 步骤 1：注册将运行 WebSearchTool 的流式代理

流式代理按顺序运行一系列工具，并返回最后一个工具的输出。要创建流式代理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_WebSearch_tool",
  "type": "flow",
  "description": "this is a test agent for the WebSearchTool",
  "tools": [
    {
      "type": "WebSearchTool",
      "name": "GoogleWebSearchTool",
      "parameters": {
        "engine": "google",
        "engine_id": "${your_google_engine_id}",
        "api_key": "${your_google_api_key}",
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

### 步骤 2：运行代理

在运行代理之前，请确保您已获得以编程方式访问 Google 搜索所需的凭据。

然后，通过发送以下请求运行代理：

```json
POST /_plugins/_ml/agents/9X7xWI0Bpc3sThaJdY9i/_execute
{
  "parameters": {
    "question": "How to create a index pattern in OpenSearch?"
  }
}
```
{% include copy-curl.html %} 

OpenSearch 返回网络搜索结果：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": """
            {
                "next_page": "https://customsearch.googleapis.com/customsearch/v1?q=how+to+create+index+pattern+in+OpenSearch&start=10",
                "items": [
                  {
                    "url": "http://someurl",
                    "title": "the page result title",
                    "content": "the page content..."
                  },
                  {
                    "url": "https://anotherurl",
                    "title": "the page result title",
                    "content": "the page content..."
                  }
                  ...
                ]
            }
          """
        }
      ]
    }
  ]
}
```

## 使用自定义 API 作为搜索引擎

要将自定义 API 作为搜索引擎与 `WebSearchTool` 一起使用，请按照以下步骤操作。

### 步骤 1：注册将运行 WebSearchTool 的流式代理

要使用自定义端点进行搜索，您需要配置以下参数：

- `Authorization`：用于身份验证
- `endpoint`：用于 API 连接
- `custom_res_url_jsonpath`：用于解析 JSON 响应并提取链接

您的 API 必须以 JSON 格式返回响应。API 返回的链接必须可以使用 [JSONPath](https://en.wikipedia.org/wiki/JSONPath) 表达式检索。其他参数（如 `query_key`、`offset_key` 和 `limit_key`）是可选的，但如果您的 API 使用不同于默认值的值，则应指定。

要创建流式代理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_WebSearch_tool",
  "type": "flow",
  "description": "this is a test agent for the WebSearchTool",
  "tools": [
    {
      "type": "WebSearchTool",
      "name": "CustomWebSearchTool",
      "parameters": {
        "engine": "custom",
        "endpoint": "${your_custom_endpoint}",
        "custom_res_url_jsonpath": "$.data[*].link",
        "Authorization": "Bearer xxxx",
        "query_key": "q",
        "offset_key": "offset",
        "limit_key": "limit"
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

### 步骤 2：运行代理

在运行代理之前，请确保您已获得以编程方式访问自定义搜索 API 所需的凭据。

然后，通过发送以下请求运行代理：

```json
POST /_plugins/_ml/agents/9X7xWI0Bpc3sThaJdY9i/_execute
{
  "parameters": {
    "question": "How to create a index pattern in OpenSearch?"
  }
}
```
{% include copy-curl.html %} 

OpenSearch 返回网络搜索结果：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": """
            {
                "next_page": "{your_custom_endpoint}?q=how+to+create+index+pattern+in+OpenSearch&offset=10&limit=10",
                "items": [
                  {
                    "url": "http://someurl",
                    "title": "the page result title",
                    "content": "the page content..."
                  },
                  {
                    "url": "https://anotherurl",
                    "title": "the page result title",
                    "content": "the page content..."
                  }
                  ...
                ]
            }
          """
        }
      ]
    }
  ]
}
```



## 注册参数

下表列出了注册代理时可用的所有工具参数。



| 参数 | 类型 | 必需/可选 | 描述 |
|:---|:---|:---|:---|
| `engine` | 字符串 | 可选 | 要使用的搜索引擎。有效值为 `google`、`bing`、`duckduckgo` 或 `custom`。默认为 `google`。 |
| `engine_id` | 字符串 | 可选 | Google 的自定义搜索引擎 ID。当 `engine` 设置为 `google` 时必需。 |
| `api_key` | 字符串 | 可选 | 用于身份验证的 API 密钥。当 `engine` 设置为 `google` 或 `bing` 时必需。 |
| `endpoint` | 字符串 | 可选 | 自定义搜索 API 的 URL 端点。当 `engine` 设置为 `custom` 时必需。 |
| `Authorization` | 字符串 | 可选 | 自定义 API 的授权标头值。当 `engine` 设置为 `custom` 时必需。 |
| `query_key` | 字符串 | 可选 | 自定义 API URL 中搜索查询的参数名称（例如，`${endpoint}?my_query_key=${question}`）。默认为 `q`。 |
| `offset_key` | 字符串 | 可选 | 自定义 API URL 中分页偏移量的参数名称（例如，`${endpoint}?q=${question}&start=10`）。默认为 `offset`。 |
| `limit_key` | 字符串 | 可选 | 自定义 API URL 中结果限制的参数名称（例如，`${endpoint}?q=${question}&start=10&limit=10`）。默认为 `limit`。 |
| `custom_res_url_jsonpath` | 字符串 | 可选 | 用于从自定义 API 响应中提取 URL 的 JSONPath 表达式（例如，`$[*].link`）。当 `engine` 设置为 `custom` 时必需。 |

## 执行参数

下表列出了运行代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`question` | 字符串 | 必需 | 要发送给 LLM 的自然语言问题。
`next_page` | 字符串 | 可选 | 下一页搜索结果的 URL，在上一个响应的 `next_page` 字段中返回。如果提供，工具将返回该页的结果，而不是运行新的搜索。

## 测试工具

您可以将此工具作为代理工作流程的一部分运行，也可以使用 [Execute Tool API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/execute-tool/) 独立运行。Execute Tool API 对于测试单个工具或执行独立操作很有用。
