---
layout: default
title: 列出 MCP 工具
parent: MCP 服务器 API
grand_parent: ML API
nav_order: 30
---

# 列出 MCP 工具 API
**3.1 版本引入**
{: .label .label-purple }

使用此 API 按名称列出所有基于模型上下文协议 (MCP) 的工具。

## 端点

```json
GET /_plugins/_ml/mcp/tools/_list
```

## 示例请求

```json
GET /_plugins/_ml/mcp/tools/_list
```
{% include copy-curl.html %}

## 示例响应

OpenSearch 返回 MCP 工具列表：

```json
{
    "tools": [
        {
            "type": "WebSearchTool",
            "name": "GoogleSearchTool",
            "description": "This tool can be used to perform search via google engine and parse the content of the searched results",
            "attributes": {
                "input_schema": {
                    "type": "object",
                    "properties": {
                        "next_page": {
                            "description": "The search result's next page link. If this is provided, the WebSearchTool will fetch the next page results using this link and crawl the links on the page.",
                            "type": "string"
                        },
                        "engine": {
                            "description": "The search engine that will be used by the tool.",
                            "type": "string"
                        },
                        "query": {
                            "description": "The search query parameter that will be used by the engine to perform the search.",
                            "type": "string"
                        }
                    },
                    "required": [
                        "engine",
                        "query"
                    ]
                },
                "strict": false
            },
            "create_time": 1749864622040
        }
    ]
}
```

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:admin/opensearch/ml/mcp_tools/list`。
