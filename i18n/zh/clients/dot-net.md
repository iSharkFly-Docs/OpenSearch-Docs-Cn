---
layout: default
title: .NET 客户端
nav_order: 75
has_children: true
has_toc: false
---

# .NET 客户端

OpenSearch 有两个 .NET 客户端：一个低级的 [OpenSearch.Net]({{site.url}}{{site.baseurl}}/clients/OpenSearch-dot-net/) 客户端和一个高级的 [OpenSearch.Client]({{site.url}}{{site.baseurl}}/clients/OSC-dot-net/) 客户端。

[OpenSearch.Net]({{site.url}}{{site.baseurl}}/clients/OpenSearch-dot-net/) 是一个低级 .NET 客户端，提供与 OpenSearch 通信的基础层。它没有依赖项，可以处理轮询负载均衡、传输以及基本的请求/响应周期。OpenSearch.Net 包含所有 OpenSearch API 端点的方法。

[OpenSearch.Client]({{site.url}}{{site.baseurl}}/clients/OSC-dot-net/) 是基于 OpenSearch.Net 的高级 .NET 客户端。它提供强类型的请求和响应以及查询 DSL。它通过提供自动解析和序列化/反序列化请求和响应的模型，使你无需构建原始 JSON 请求和解析原始 JSON 响应。如果需要，OpenSearch.Client 还公开了 OpenSearch.Net 低级客户端。OpenSearch.Client 包括以下高级功能：

- 自动映射：给定一个 C# 类型，OpenSearch.Client 可以推断出要发送到 OpenSearch 的正确映射。
- 查询中的运算符重载。
- 类型和索引推断。

你可以在控制台程序、.NET core、ASP.NET core 或 worker 服务中使用这两个 .NET 客户端。

要开始使用 OpenSearch.Client，请按照[高级 .NET 客户端入门]({{site.url}}{{site.baseurl}}/clients/OSC-dot-net#installing-opensearchclient)中的说明操作，或参阅[高级 .NET 客户端的更多高级功能]({{site.url}}{{site.baseurl}}/clients/OSC-example)以获得更深入的指南。
