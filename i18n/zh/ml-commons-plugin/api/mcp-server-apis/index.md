---
title: MCP 服务器 API
---

# MCP 服务器 API
<Badge type="tip" text="3.0 版本引入" />

使用这些 API 来管理集群内的[模型上下文协议 (MCP)](https://modelcontextprotocol.io/introduction) 服务器，该服务器允许外部 MCP 客户端发现并调用在您的集群中注册的[工具](/ml-commons-plugin/agents-tools/tools/)。

::: info NOTE
集群内 MCP 服务器使用可流式 HTTP 传输协议与客户端进行通信。有关传输的详细信息，请参阅[官方 MCP 文档](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports)。
:::

有关设置 MCP 服务器和连接客户端的说明，请参阅[使用集群内 MCP 服务器](/ml-commons-plugin/mcp/in-cluster-mcp-server)。

集群内 MCP 服务器支持以下 API：

- [注册 MCP 工具](/ml-commons-plugin/api/mcp-server-apis/register-mcp-tools)
- [更新 MCP 工具](/ml-commons-plugin/api/mcp-server-apis/update-mcp-tools)
- [列出 MCP 工具](/ml-commons-plugin/api/mcp-server-apis/list-mcp-tools)
- [移除 MCP 工具](/ml-commons-plugin/api/mcp-server-apis/remove-mcp-tools)
- [MCP 可流式 HTTP 服务器](/ml-commons-plugin/api/mcp-server-apis/mcp-server)

## 已移除的 API

以下实验性 API 在 OpenSearch 3.3 中被移除，改为使用可流式 HTTP 传输：

- MCP SSE 消息 API
- MCP SSE 会话 API
