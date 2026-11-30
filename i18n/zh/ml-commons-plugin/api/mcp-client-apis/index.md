---
title: MCP 客户端 API
---

# MCP 客户端 API
<Badge type="tip" text="3.8 版本引入" />

当 OpenSearch 通过 MCP 连接器连接到外部[模型上下文协议（MCP）](https://modelcontextprotocol.io/introduction)服务器时，它充当 MCP 客户端。这些 API 允许您在配置代理之前发现和检查外部 MCP 服务器公开的工具。

这与 [MCP 服务器 API](/ml-commons-plugin/api/mcp-server-apis/) 不同，后者是 OpenSearch 将自己的工具公开给外部 MCP 客户端。有关使用外部 MCP 服务器与代理的概念信息，请参阅[连接到外部 MCP 服务器](/ml-commons-plugin/agents-tools/mcp/mcp-connector)。

OpenSearch 支持以下 MCP 客户端 API：

- [列出连接器 MCP 工具](/ml-commons-plugin/api/mcp-client-apis/list-connector-mcp-tools)
