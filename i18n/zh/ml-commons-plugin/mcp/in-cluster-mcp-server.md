---
layout: default
title: 集群内 MCP 服务器
parent: MCP 服务器和客户端
nav_order: 10
---

# 使用集群内 MCP 服务器
**3.3 版本引入**
{: .label .label-purple }

集群内模型上下文协议（MCP）服务器允许外部 MCP 客户端（例如 AI 助手和代理框架）发现并调用 OpenSearch 集群中的工具。服务器在 OpenSearch 内部运行，因此不需要额外安装。服务器在 `/_plugins/_ml/mcp` 端点暴露，并使用[可流式 HTTP 传输](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports)。客户端只能调用您注册的工具。

服务器是无状态的：所有通信都通过单独的 HTTP `POST` 请求进行，服务器不会打开服务器发送事件（SSE）流。如果客户端发送 `GET` 请求（通常是为了打开 SSE 流），服务器返回 `405 Method Not Allowed` 响应，客户端继续使用 `POST` 请求。

要比较集群内 MCP 服务器和独立 MCP 服务器，请参阅[选择 MCP 服务器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/mcp/#choosing-an-mcp-server)。

## 步骤 1：启用 MCP 服务器

MCP 服务器默认情况下是禁用的。要启用它，请更新 `plugins.ml_commons.mcp_server_enabled` 设置：

```json
PUT /_cluster/settings
{
  "persistent": {
    "plugins.ml_commons.mcp_server_enabled": "true"
  }
}
```
{% include copy-curl.html %}

## 步骤 2：注册工具

注册您希望 MCP 客户端调用的工具。每个工具定义包含以下字段。

| 字段 | 数据类型 | 必需/可选 | 描述 |
| :--- | :--- | :--- | :--- |
| `type` | String | 必需 | 工具类型，例如 `ListIndexTool`。有关工具类型列表，请参阅[工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index/)。 |
| `name` | String | 可选 | 客户端用于调用工具的名称。默认为 `type` 值。要注册同一类型的多个工具，请为每个工具提供不同的名称。 |
| `description` | String | 可选 | 工具的描述。客户端中的大型语言模型（LLM）使用描述来决定何时调用工具。 |
| `parameters` | Object | 可选 | 工具参数。某些工具类型需要参数。有关每种工具类型的参数，请参阅相应的[工具文档]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index/)。 |
| `attributes` | Object | 可选 | 工具属性。使用 `input_schema` 属性提供 JSON 模式，定义工具接受的参数。客户端将此模式发送给 LLM，以便 LLM 可以提供格式正确的参数。 |

以下请求注册[列出索引工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/list-index-tool/)和[搜索索引工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/search-index-tool/)：

```json
POST /_plugins/_ml/mcp/tools/_register
{
  "tools": [
    {
      "name": "ListIndexTool",
      "type": "ListIndexTool",
      "description": "This tool returns information about indices in the OpenSearch cluster along with the index `health`, `status`, `index`, `uuid`, `pri`, `rep`, `docs.count`, `docs.deleted`, `store.size`, `pri.store. size `, `pri.store.size`, `pri.store`. Optional arguments: 1. `indices`, a comma-delimited list of one or more indices to get information from (default is an empty list meaning all indices). Use only valid index names. 2. `local`, whether to return information from the local node only instead of the cluster manager node (Default is false)",
      "attributes": {
        "input_schema": {
          "type": "object",
          "properties": {
            "indices": {
              "type": "array",
              "items": {
                "type": "string"
              },
              "description": "OpenSearch index name list, separated by comma. for example: [\"index1\", \"index2\"], use empty array [] to list all indices in the cluster"
            }
          },
          "additionalProperties": false
        }
      }
    },
    {
      "name": "SearchIndexTool",
      "type": "SearchIndexTool",
      "description": "Searches an index. Provide the index name and a query written in OpenSearch query domain-specific language (DSL).",
      "attributes": {
        "input_schema": {
          "type": "object",
          "properties": {
            "index": {
              "type": "string",
              "description": "The name of the index to search."
            },
            "query": {
              "type": "object",
              "description": "The search request body, for example, {\"query\": {\"match\": {\"field\": \"value\"}}}."
            }
          },
          "required": ["index", "query"],
          "additionalProperties": false
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

对于每个节点，响应包含节点 ID 和注册状态：

```json
{
  "6It0uQ1AR06IDC4nMstPQw": {
    "created": true
  }
}
```

## 步骤 3：连接 MCP 客户端

要连接 MCP 客户端，配置客户端使用可流式 HTTP 传输并提供 MCP 服务器 URL：

```
http://<host>:<port>/_plugins/_ml/mcp
```

以下 Python 示例使用 [FastMCP](https://gofastmcp.com/) 客户端列出已注册的工具，然后在 `opensearch_dashboards_sample_data_ecommerce` 示例索引上调用两个工具：

```python
import asyncio
from fastmcp import Client

async def main():
    async with Client("http://localhost:9200/_plugins/_ml/mcp") as client:
        for tool in await client.list_tools():
            print(tool.name)

        result = await client.call_tool(
            "ListIndexTool",
            {"indices": ["opensearch_dashboards_sample_data_ecommerce"]},
        )
        print(result.content[0].text)

        result = await client.call_tool(
            "SearchIndexTool",
            {
                "index": "opensearch_dashboards_sample_data_ecommerce",
                "query": {
                    "size": 1,
                    "_source": ["customer_full_name", "products.product_name", "taxful_total_price"],
                    "query": {"match": {"products.product_name": "jacket"}},
                },
            },
        )
        print(result.content[0].text)

asyncio.run(main())
```
{% include copy.html %}

脚本打印工具名称、索引信息和搜索结果：

```
ListIndexTool
SearchIndexTool
row,health,status,index,uuid,pri(number of primary shards),rep(number of replica shards),docs.count(number of available documents),docs.deleted(number of deleted documents),store.size(store size of primary and replica shards),pri.store.size(store size of primary shards)
1,green,open,opensearch_dashboards_sample_data_ecommerce,ryn25tMCTDex530BrUVmfw,1,0,4675,0,4mb,4mb

{"_index":"opensearch_dashboards_sample_data_ecommerce","_source":{"customer_full_name":"Sultan Al Mccarthy","products":[{"product_name":"Summer jacket - navy"},{"product_name":"Light jacket - khaki"}],"taxful_total_price":86.98},"_id":"eWBchqABedeO5z2s7srO","_score":1.6412048}
```

### 对使用安全插件的集群进行身份验证

如果您的集群使用安全插件，客户端必须对每个请求进行身份验证。在请求头中传递凭证。例如，要在 FastMCP 中使用基本身份验证，请使用 `Authorization` 头配置传输。如果您的集群使用由您自己的证书颁发机构（CA）签名的证书，请在 `verify` 参数中提供 CA 证书的路径：

```python
import asyncio, base64
from fastmcp import Client
from fastmcp.client.transports import StreamableHttpTransport

credentials = base64.b64encode(b"<username>:<password>").decode()
transport = StreamableHttpTransport(
    "https://localhost:9200/_plugins/_ml/mcp",
    headers={"Authorization": f"Basic {credentials}"},
    verify="<path-to-root-ca.pem>",
)

async def main():
    async with Client(transport) as client:
        print([tool.name for tool in await client.list_tools()])

asyncio.run(main())
```
{% include copy.html %}

用户必须具有[权限](#permissions)中描述的权限。

## 手动发送 MCP 请求

MCP 客户端使用 [JSON-RPC](https://www.jsonrpc.org/specification) 消息与服务器通信。要在没有客户端的情况下调试客户端或测试服务器，可以自己向 MCP 端点发送相同的消息。以下步骤显示了典型 MCP 客户端发送的请求序列。

### 步骤 1：初始化连接

发送包含您的客户端信息和能力的 `initialize` 请求。`protocolVersion` 必须与支持的 MCP 规范版本匹配：

```json
POST /_plugins/_ml/mcp
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-03-26",
    "capabilities": {
      "roots": {
        "listChanged": true
      },
      "sampling": {}
    },
    "clientInfo": {
      "name": "test-client",
      "version": "1.0.0"
    }
  }
}
```
{% include copy-curl.html %}

服务器响应其能力和服务器信息。`tools.listChanged` 能力表示服务器支持动态工具发现：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-03-26",
    "capabilities": {
      "logging": {},
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "subscribe": false,
        "listChanged": false
      },
      "tools": {
        "listChanged": true
      }
    },
    "serverInfo": {
      "name": "OpenSearch-MCP-Stateless-Server",
      "version": "0.1.0"
    },
    "instructions": "OpenSearch MCP Stateless Server - provides access to ML tools without sessions"
  }
}
```

### 步骤 2：发送初始化完成通知

发送通知以指示初始化已完成：

```json
POST /_plugins/_ml/mcp
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized",
  "params": {}
}
```
{% include copy-curl.html %}

服务器返回 `202 Accepted` 状态，响应体为空。

### 步骤 3：列出可用工具

使用 `tools/list` 方法发现可用工具：

```json
POST /_plugins/_ml/mcp
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list",
  "params": {}
}
```
{% include copy-curl.html %}

服务器返回已注册的工具，包括每个工具的名称、描述和输入模式（`inputSchema`）：

<details markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta}

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "ListIndexTool",
        "description": "This tool returns information about indices in the OpenSearch cluster along with the index `health`, `status`, `index`, `uuid`, `pri`, `rep`, `docs.count`, `docs.deleted`, `store.size`, `pri.store. size `, `pri.store.size`, `pri.store`. Optional arguments: 1. `indices`, a comma-delimited list of one or more indices to get information from (default is an empty list meaning all indices). Use only valid index names. 2. `local`, whether to return information from the local node only instead of the cluster manager node (Default is false)",
        "inputSchema": {
          "type": "object",
          "properties": {
            "indices": {
              "description": "OpenSearch index name list, separated by comma. for example: [\"index1\", \"index2\"], use empty array [] to list all indices in the cluster",
              "type": "array",
              "items": {
                "type": "string"
              }
            }
          },
          "additionalProperties": false
        }
      },
      {
        "name": "SearchIndexTool",
        "description": "Searches an index. Provide the index name and a query written in OpenSearch query domain-specific language (DSL).",
        "inputSchema": {
          "type": "object",
          "properties": {
            "query": {
              "description": "The search request body, for example, {\"query\": {\"match\": {\"field\": \"value\"}}}.",
              "type": "object"
            },
            "index": {
              "description": "The name of the index to search.",
              "type": "string"
            }
          },
          "required": [
            "index",
            "query"
          ],
          "additionalProperties": false
        }
      }
    ]
  }
}
```
</details>

### 步骤 4：调用工具

使用 `tools/call` 方法调用工具。提供与工具输入模式匹配的工具名称和参数：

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

服务器运行工具并在 `content` 数组中返回结果。`isError` 字段指示工具是否成功运行：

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

## 管理已注册的工具

要查看已注册的工具，请发送以下请求：

```json
GET /_plugins/_ml/mcp/tools/_list
```
{% include copy-curl.html %}

要更新工具，请提供工具名称和要更改的字段。您省略的字段保持其当前值。例如，以下请求仅更新 `SearchIndexTool` 工具的描述：

```json
POST /_plugins/_ml/mcp/tools/_update
{
  "tools": [
    {
      "name": "SearchIndexTool",
      "description": "Searches an index of ecommerce orders. Provide the index name and a query written in OpenSearch query DSL."
    }
  ]
}
```
{% include copy-curl.html %}

要删除工具，请提供工具名称数组：

```json
POST /_plugins/_ml/mcp/tools/_remove
["ListIndexTool", "SearchIndexTool"]
```
{% include copy-curl.html %}

有关更多信息，请参阅 [MCP 服务器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/mcp-server-apis/)。

## 权限

如果您的集群使用安全插件，以下权限控制对 MCP 服务器的访问。

| 权限 | 允许 |
| :--- | :--- |
| `cluster:admin/opensearch/ml/mcp/server` | 连接到 MCP 服务器、使用 `tools/list` 方法列出工具以及调用工具 |
| `cluster:admin/opensearch/ml/mcp_tools/list` | 列出已注册的工具 |
| `cluster:admin/opensearch/ml/mcp_tools/register` | 注册工具 |
| `cluster:admin/opensearch/ml/mcp_tools/update` | 更新工具 |
| `cluster:admin/opensearch/ml/mcp_tools/remove` | 删除工具 |

`ml_full_access` 预定义角色包括所有这些权限。`ml_read_access` 角色不包括任何这些权限。

工具使用客户端进行身份验证的用户的权限运行。要调用访问索引数据的工具，用户还需要相应的索引权限。例如，要调用[步骤 2](#step-2-register-tools) 中注册的 `SearchIndexTool` 工具，用户需要对工具搜索的索引具有 `read` 权限。`ml_full_access` 角色不授予对您的索引的权限。

有关更多信息，请参阅[权限]({{site.url}}{{site.baseurl}}/security/access-control/permissions/)。

## 后续步骤

- [MCP 服务器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/mcp-server-apis/)。
