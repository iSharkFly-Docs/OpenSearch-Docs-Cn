---
layout: default
title: MCP 可流式 HTTP 服务器
parent: MCP 服务器 API
grand_parent: ML API
nav_order: 50
---

# MCP 可流式 HTTP 服务器 API
**3.3 版本引入**
{: .label .label-purple }

集群内模型上下文协议 (MCP) 服务器通过 `/_plugins/_ml/mcp` 端点公开，并实现了[可流式 HTTP 传输](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports)。MCP 客户端使用此端点发现并调用在您的集群中注册的工具。

该服务器是无状态的：所有通信都通过单独的 HTTP `POST` 请求进行，服务器不会打开服务器发送事件 (SSE) 流。如果客户端发送 `GET` 请求，服务器将返回 `405 Method Not Allowed` 响应。

要使用此端点，请启用 `plugins.ml_commons.mcp_server_enabled` 设置。有关设置说明和示例请求，请参阅[使用集群内 MCP 服务器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/mcp/in-cluster-mcp-server/)。

## 端点

```json
POST /_plugins/_ml/mcp
```

## 请求体字段

请求体是一个 [JSON-RPC 2.0](https://www.jsonrpc.org/specification) 消息。下表列出了请求体字段。

| 字段 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `jsonrpc` | 字符串 | 必需 | JSON-RPC 版本。必须是 `2.0`。 |
| `id` | 整数或字符串 | 可选 | 请求 ID，服务器将在响应中返回。对于通知，省略 ID。 |
| `method` | 字符串 | 必需 | MCP 方法。客户端使用 `initialize` 和 `notifications/initialized` 建立连接，使用 `tools/list` 发现工具，使用 `tools/call` 调用工具。服务器还响应 `ping`，并为 `prompts/list` 和 `resources/list` 返回空列表，因为它仅提供工具。 |
| `params` | 对象 | 可选 | 方法参数。例如，`tools/call` 请求提供工具 `name` 和 `arguments`。 |

## 示例请求

以下请求调用 `ListIndexTool` 工具：

```json
POST /_plugins/_ml/mcp
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "ListIndexTool",
    "arguments": {
      "indices": ["opensearch_dashboards_sample_data_ecommerce"]
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

服务器在 `content` 数组中返回工具输出：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "row,health,status,index,uuid,pri(number of primary shards),rep(number of replica shards),docs.count(number of available documents),docs.deleted(number of deleted documents),store.size(store size of primary and replica shards),pri.store.size(store size of primary shards)\n1,green,open,opensearch_dashboards_sample_data_ecommerce,ryn25tMCTDex530BrUVmfw,1,0,4675,0,4mb,4mb\n"
      }
    ],
    "isError": false,
    "_meta": {}
  }
}
```

有关 MCP 客户端发送的完整请求序列，请参阅[手动发送 MCP 请求]({{site.url}}{{site.baseurl}}/ml-commons-plugin/mcp/in-cluster-mcp-server/#sending-mcp-requests-manually)。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:admin/opensearch/ml/mcp/server`。工具使用调用用户的权限运行，因此调用访问索引数据的工具还需要相应的索引权限。有关更多信息，请参阅[权限]({{site.url}}{{site.baseurl}}/ml-commons-plugin/mcp/in-cluster-mcp-server/#permissions)。
