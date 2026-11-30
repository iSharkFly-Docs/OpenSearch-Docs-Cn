---
layout: default
title: MCP 服务器和客户端
nav_order: 25
has_children: true
has_toc: false
redirect_from:
  - /ml-commons-plugin/mcp/
---

# MCP 服务器和客户端

[模型上下文协议（MCP）](https://modelcontextprotocol.io/introduction)是一个开放标准，定义了 AI 应用程序如何发现和调用工具。OpenSearch 使用以下组件支持 MCP。

| 组件 | 用例 | 运行位置 |
| :--- | :--- | :--- |
| [MCP 连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/mcp/) | 让 OpenSearch 代理调用托管在外部 MCP 服务器上的工具。OpenSearch 充当 MCP 客户端。 | 在您的集群中 |
| [集群内 MCP 服务器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/mcp/in-cluster-mcp-server/) | 让外部 MCP 客户端调用在您的集群中注册的工具。OpenSearch 充当 MCP 服务器。 | 在您的集群中 |
| [独立 MCP 服务器]({{site.url}}{{site.baseurl}}/ai-agent-integrations/mcp-server/) | 让外部 AI 助手使用其 REST API 查询 OpenSearch。 | 在您的集群外 |

独立 MCP 服务器是开源 [OpenSearch MCP 服务器](https://github.com/opensearch-project/opensearch-mcp-server-py)项目。

## 选择 MCP 服务器

要让外部 AI 应用程序访问 OpenSearch，请根据您的要求选择 MCP 服务器。

| 要求 | 集群内 MCP 服务器 | 独立 MCP 服务器 |
| :--- | :--- | :--- |
| 设置 | 启用 `plugins.ml_commons.mcp_server_enabled` 设置。不需要安装。 | 安装服务器并将其作为单独的进程运行。 |
| 暴露的工具 | 您在集群中注册的工具 | 服务器提供的工具，调用 OpenSearch REST API |
| 传输 | 可流式 HTTP | 标准输入/输出（`stdio`）、可流式 HTTP 和旧版服务器发送事件（SSE） |
| 集群 | 运行服务器的集群 | 一个或多个集群，包括 Amazon OpenSearch Service 域和 Amazon OpenSearch Serverless 集合 |
