---
layout: default
title: .NET 客户端注意事项
nav_order: 20
has_children: false
parent: .NET 客户端
---

# .NET 客户端注意事项和最佳实践

以下部分提供有关使用 .NET 客户端的注意事项和最佳实践的信息。

## 将 OpenSearch.Client 注册为单例

通常，你应该将 OpenSearch.Client 设置为单例。OpenSearch.Client 管理与服务器的连接以及集群中节点的状态。此外，每个客户端的设置都需要大量配置。因此，创建一个 OpenSearch.Client 实例并将其重用于所有 OpenSearch 操作是有益的。客户端是线程安全的，因此同一个实例可以被多个线程共享。

## 异常

以下是 .NET 客户端可能抛出的异常类型：

- `OpenSearchClientException` 是在请求管道（例如，超时）或 OpenSearch 中（例如，格式错误的查询）发生的已知异常。如果是 OpenSearch 异常，`ServerError` 响应属性包含 OpenSearch 返回的错误。
- `UnexpectedOpenSearchClientException` 是未知异常（例如，反序列化期间的错误），是 OpenSearchClientException 的子类。
- 系统异常在 API 使用不当时抛出。

## 节点

要创建节点，请将 `Uri` 对象传递给其构造函数：

```cs
var uri = new Uri("http://example.org/opensearch");
var node = new Node(uri);
```
{% include copy.html %}

首次创建时，节点符合主节点资格，其 `HoldsData` 属性设置为 true。
上面创建的节点的 `AbsolutePath` 属性是 `"/opensearch/"`：附加了尾部斜杠以便路径可以轻松组合。如果未指定，默认 `Port` 为 80。

如果节点具有相同的端点，则被视为相等。检查节点是否相等时不考虑元数据。
{: .note}

## 连接池

连接池是 `IConnectionPool` 的实例，负责管理 OpenSearch 集群中的节点。我们建议创建具有单个 `ConnectionSettings` 对象的[单例客户端](#将-opensearchclient-注册为单例)。客户端及其 `ConnectionSettings` 的生命周期是应用程序的生命周期。

以下是连接池类型。

- **SingleNodeConnectionPool**

`SingleNodeConnectionPool` 是默认连接池，如果没有向 `ConnectionSettings` 构造函数传递连接池，则使用此连接池。如果集群中只有一个节点，或者集群有负载均衡器作为入口点，请使用 `SingleNodeConnectionPool`。`SingleNodeConnectionPool` 不支持嗅探或 ping，也不将节点标记为死或活。

- **CloudConnectionPool**

`CloudConnectionPool` 是 `SingleNodeConnectionPool` 的子类，接受 Cloud ID 和凭据。与 `SingleNodeConnectionPool` 一样，`CloudConnectionPool` 不支持嗅探或 ping。

- **StaticConnectionPool**

`StaticConnectionPool` 用于不想启用嗅探来了解集群拓扑的小型集群。`StaticConnectionPool` 不支持嗅探，但可以支持 ping。

- **SniffingConnectionPool**

`SniffingConnectionPool` 是 `StaticConnectionPool` 的子类。它是线程安全的，支持嗅探和 ping。`SniffingConnectionPool` 可以在运行时重新播种，你可以在播种时指定节点角色。

- **StickyConnectionPool**

`StickyConnectionPool` 设置为返回第一个活动节点，然后在请求之间持久化。可以使用 `Uri` 或 `Node` 对象的枚举进行播种。`StickyConnectionPool` 不支持嗅探但支持 ping。

- **StickySniffingConnectionPool**

`StickySniffingConnectionPool` 是 `SniffingConnectionPool` 的子类。与 `StickyConnectionPool` 一样，它返回第一个活动节点，然后在请求之间持久化。`StickySniffingConnectionPool` 支持嗅探和排序，以便应用程序的每个实例可以偏好不同的节点。节点有与之关联的权重，可以按权重排序。

## 重试

如果请求不成功，它将自动重试。默认情况下，重试次数是 OpenSearch.Client 知道的集群中的节点数。重试次数也受超时参数限制，因此 OpenSearch.Client 在超时时间内尽可能多地重试请求。

要设置最大重试次数，请在 `ConnectionSettings` 对象上的 `MaximumRetries` 属性中指定次数。

```cs
var settings = new ConnectionSettings(connectionPool).MaximumRetries(5);
```
{% include copy.html %}

你还可以设置 `RequestTimeout` 来指定单个请求的超时时间，以及 `MaxRetryTimeout` 来指定所有重试尝试的时间限制。在下面的示例中，`RequestTimeout` 设置为 4 秒，`MaxRetryTimeout` 设置为 12 秒，因此查询的最大尝试次数为 3。

```cs
var settings = new ConnectionSettings(connectionPool)
            .RequestTimeout(TimeSpan.FromSeconds(4))
            .MaxRetryTimeout(TimeSpan.FromSeconds(12));
```
{% include copy.html %}

## 故障转移

如果你使用具有多个节点的连接池，当请求返回 502（Bad Gateway）、503（Service Unavailable）或 504（Gateway Timeout）HTTP 错误响应码时，将重试请求。如果响应码是 400–501 或 505–599 范围内的错误码，则不会重试请求。

如果响应码在 2xx 范围内或响应码具有此请求的预期值之一，则响应被视为有效。例如，404（Not Found）对于检查索引是否存在的请求是有效响应。
