---
layout: default
title: 使用 MCP 工具
parent: 代理和工具
has_children: true
nav_order: 30
redirect_from:
  - /ml-commons-plugin/agents-tools/mcp/
---

# 使用 MCP 工具
**3.0 版本引入**
{: .label .label-purple }

[模型上下文协议（MCP）](https://modelcontextprotocol.io/introduction)是一个开放协议标准，为 AI 模型连接到外部数据源和工具提供了标准化的方式。OpenSearch 与 MCP 集成，使代理能够通过 MCP 服务器使用外部工具和数据源。

连接到外部 MCP 服务器可扩展代理的能力，包括以下功能：

- 使用 MCP 服务器提供的工具
- 根据应用程序需求过滤可用工具
- 为工具访问实现安全的身份验证和授权
- 通过一致的标准化接口与各种工具交互

要开始使用 MCP，请参阅[连接到外部 MCP 服务器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/mcp/mcp-connector/)。

本节介绍集群内 MCP 连接器，它允许 OpenSearch 代理调用托管在外部 MCP 服务器上的工具。

OpenSearch 还提供一个 MCP 服务器，将 OpenSearch API 暴露给外部 AI 助手。与集群内 MCP 连接器不同，OpenSearch MCP 服务器允许外部客户端查询 OpenSearch，而不是让 OpenSearch 代理调用外部工具。有关更多信息，请参阅 [OpenSearch MCP 服务器]({{site.url}}{{site.baseurl}}/ai-agent-integrations/mcp-server/)。
{: .note}
