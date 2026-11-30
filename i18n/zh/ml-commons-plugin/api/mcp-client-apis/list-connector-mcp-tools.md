---
layout: default
title: 列出连接器 MCP 工具
parent: MCP 客户端 API
grand_parent: ML API
nav_order: 10
---

# 列出连接器 MCP 工具 API
**3.8 版本引入**
{: .label .label-purple }

使用此 API 通过已注册的 MCP 连接器列出外部 MCP 服务器上可用的所有工具。响应包括每个工具的名称、类型、描述和输入架构。

流式代理和对话流式代理需要在代理注册期间预先定义工具。使用此 API 在将 MCP 工具添加到代理配置之前发现可用的工具及其参数。有关更多信息，请参阅[注册代理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/)。

此 API 与[列出 MCP 工具 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/mcp-server-apis/list-mcp-tools/) 不同，后者列出在 OpenSearch 自己的 MCP 服务器上注册的工具。
{: .note}

## 先决条件

在使用此 API 之前，请完成以下步骤：

1. 通过将 `plugins.ml_commons.mcp_connector_enabled` 设置为 `true` 来启用 MCP 连接器。
2. 在 `plugins.ml_commons.trusted_connector_endpoints_regex` 中配置受信任的 MCP 服务器端点。
3. 使用协议 `mcp_sse` 或 `mcp_streamable_http` 创建 MCP 连接器。

有关设置说明，请参阅[连接到外部 MCP 服务器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/mcp/mcp-connector/)。

## 端点

```json
GET /_plugins/_ml/connectors/{connector_id}/tools
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 必需/可选 | 说明 |
| :--- | :--- | :--- | :--- |
| `connector_id` | String | 必需 | MCP 连接器的 ID。从[创建连接器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/create-connector/) 响应中获取此 ID。连接器必须使用 `mcp_sse` 或 `mcp_streamable_http` 协议。 |

## 示例请求

以下示例列出 ID 为 `1MlVyZwBBtWLSsWgaB6w` 的 MCP 连接器的工具：

```json
GET /_plugins/_ml/connectors/1MlVyZwBBtWLSsWgaB6w/tools
```
{% include copy-curl.html %}

## 示例响应

OpenSearch 通过指定的连接器连接到外部 MCP 服务器并返回可用的工具：

```json
{
  "tools": [
    {
      "name": "search_documents",
      "type": "McpStreamableHttpTool",
      "description": "Search a document repository for relevant content.",
      "input_schema": "{\"type\":\"object\",\"properties\":{\"query\":{\"type\":\"string\",\"description\":\"The search query.\"},\"limit\":{\"type\":\"integer\",\"description\":\"The maximum number of results to return.\",\"minimum\":1,\"maximum\":100}},\"required\":[\"query\"]}"
    },
    {
      "name": "get_weather",
      "type": "McpStreamableHttpTool",
      "description": "Retrieve current weather conditions for a specified location.",
      "input_schema": "{\"type\":\"object\",\"properties\":{\"location\":{\"type\":\"string\",\"description\":\"The city or geographic location.\"},\"units\":{\"type\":\"string\",\"description\":\"The temperature unit system.\",\"enum\":[\"celsius\",\"fahrenheit\"]}},\"required\":[\"location\"]}"
    }
  ]
}
```

如果 MCP 服务器没有公开任何工具，OpenSearch 将返回一个空的 `tools` 数组：

```json
{
  "tools": []
}
```

## 响应体字段

下表列出了顶级响应字段。

| 字段 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `tools` | Array | 外部 MCP 服务器上可用的工具列表。如果 MCP 服务器没有公开任何工具，则返回空数组。 |

`tools` 数组中的每个对象包含以下字段。

| 字段 | 数据类型 | 必需/可选 | 说明 |
| :--- | :--- | :--- | :--- |
| `name` | String | 必需 | 外部 MCP 服务器定义的工具名称。在代理中配置 MCP 工具时，使用此值作为 `name` 字段。 |
| `type` | String | 必需 | 用于执行 MCP 工具的 OpenSearch 工具类型。对于使用协议 `mcp_streamable_http` 的连接器，有效值为 `McpStreamableHttpTool`；对于使用协议 `mcp_sse` 的连接器，有效值为 `McpSseTool`。在代理中配置 MCP 工具时，使用此值作为 `type` 字段。 |
| `description` | String | 可选 | 外部 MCP 服务器提供的工具用途的人类可读描述。当 MCP 服务器不提供描述时，从响应中省略。 |
| `input_schema` | String | 可选 | 描述工具输入参数的 JSON 架构字符串。架构遵循 [JSON 架构](https://json-schema.org/)格式，并定义属性、类型、描述和必需字段。当 MCP 服务器不提供输入架构时，从响应中省略。 |

## 错误响应

下表描述了常见的错误响应。

| HTTP 状态 | 条件 | 示例错误消息 |
| :--- | :--- | :--- |
| `400` | 连接器存在但不是 MCP 连接器（例如，HTTP 或 Amazon Bedrock 连接器）。 | `Connector with ID {connector_id} is not of type McpConnector or McpStreamableHttpConnector` |
| `404` | 连接器 ID 不存在。 | `Failed to find connector` |
| `500` | MCP 连接器已禁用、外部 MCP 服务器不可达或发生其他内部错误。 | `The MCP connector is not enabled. To enable, please update the setting plugins.ml_commons.mcp_connector_enabled` |
