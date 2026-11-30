---
layout: default
title: gRPC APIs
has_children: true
has_toc: false
nav_order: 140
description: "OpenSearch gRPC API 参考文档，包括使用 protocol buffers 进行高性能通信的批量操作和 k-NN 搜索操作。"
redirect_from:
  - /api-reference/grpc-apis/
---

# gRPC APIs
**3.0 版本引入**
{: .label .label-purple }

**批量操作和 k-NN 搜索在 3.2 版本正式发布**
{: .label .label-green }

gRPC [批量 API]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/bulk/) 和 [k-NN 搜索查询]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/knn/) 现已正式发布。这些 API 使用 [protobuf 版本 1.2.0](https://github.com/opensearch-project/opensearch-protobufs/releases/tag/1.2.0)。但是，随着功能在未来版本中的成熟，protobuf 结构可能会有更新。其他 gRPC 搜索功能仍处于实验阶段，不建议在生产环境中使用。有关这些功能进展的更新或留下反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/OpenSearch/issues/16787)。
{: .note}

OpenSearch gRPC 功能提供了一种替代的高性能传输层，使用 [gRPC](https://grpc.io/) 与 OpenSearch 进行通信。它通过 gRPC 使用 protocol buffers，降低开销并加快序列化速度。这减少了开销，加快了序列化，并根据初步基准测试结果改善了请求端延迟。有关更多信息，请参阅[性能优势](#grpc-performance-benefits)。

## 支持的 API

支持以下 gRPC API：
- [批量操作]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/bulk/) **3.2 版本正式发布**
- [k-NN]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/knn/) **3.2 版本正式发布**
- [搜索]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/search/)（针对特定查询类型）
- [流式预测模型]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/predict-model-stream/)
- [流式执行代理]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/execute-agent-stream/)

## 如何使用 gRPC API

要使用 gRPC API，请按照以下步骤操作：
1. 通过配置必要的 [gRPC 设置](#grpc-settings)启用 gRPC 传输。

2. 要提交 gRPC 请求，您必须在客户端拥有一组 protobuf。您可以通过以下方式获取 protobuf。

| 语言 | 分发方式 | 说明 |
| :------- | :------------------ | :----------- |
| Java | Maven Central 仓库 | 从 [Maven Central 仓库](https://repo1.maven.org/maven2/org/opensearch/protobufs/1.2.0) 下载 `opensearch-protobufs` jar。 |
| Python | PyPI 仓库 | 从 [PyPI 仓库](https://pypi.org/project/opensearch-protobufs/1.2.0) 下载 `opensearch-protobufs` 包。 |
| 其他语言 | GitHub 仓库（原始 protobuf） | 从 [OpenSearch Protobufs GitHub 仓库 (v1.2.0)](https://github.com/opensearch-project/opensearch-protobufs/releases/tag/1.2.0) 下载原始 protobuf schema。然后，您可以使用 protocol buffer 编译器为[支持的语言](https://grpc.io/docs/languages/)生成客户端代码。 |


## gRPC 设置

`transport-grpc` 模块默认包含在 OpenSearch 安装中。要启用它，请将以下设置添加到 `opensearch.yml`：

```yaml
aux.transport.types: [transport-grpc]
aux.transport.transport-grpc.port: '9400-9500' // 可选
```
{% include copy.html %}

或者，使用以下设置配置安全传输协议：

```yaml
aux.transport.types: [secure-transport-grpc]
aux.transport.transport-grpc.port: '9400-9500' // 可选
```
{% include copy.html %}

如果需要，配置其他设置（参阅[高级 gRPC 设置](#advanced-grpc-settings)）：

```yaml
grpc.host: localhost
grpc.publish_host: 10.74.124.163
grpc.bind_host: 0.0.0.0
```
{% include copy.html %}

### 高级 gRPC 设置

OpenSearch 支持以下 gRPC 通信的高级设置。这些设置可以在 `opensearch.yml` 中配置。

| 设置名称 | 描述 | 示例值 | 默认值 |
| :---- | :---- | :---- | :---- |
| `grpc.publish_port` | 此节点用于向对等节点发布自身以进行 gRPC 传输的外部端口号。 | `9400` | `-1`（禁用） |
| `grpc.host` | gRPC 服务器将绑定的地址列表。 | `["0.0.0.0"]` | `[]` |
| `grpc.bind_host` | 用于绑定 gRPC 服务器的地址列表。可以与发布主机不同。 | `["0.0.0.0", "::"]` | `grpc.host` 的值 |
| `grpc.publish_host` | 发布给对等节点以供客户端连接的主机名或 IP 列表。 | `["thisnode.example.com"]` | `grpc.host` 的值 |
| `grpc.netty.worker_count` | gRPC 服务器的 Netty 工作线程数。控制并发性和并行性。 | `2` | 处理器数量 |
| `grpc.netty.executor_count` | fork-join 池中用于处理 gRPC 服务调用的线程数。控制请求处理并行性。 | `32` | `2 * 处理器数量` |
| `grpc.netty.max_concurrent_connection_calls` | 每个客户端连接允许的最大同时进行中请求数。 | `200` | `100` |
| `grpc.netty.max_connection_age` | 连接在被优雅关闭之前可以达到的最大存活时间。支持时间单位，如 `ms`、`s` 或 `m`。请参阅[时间单位]({{site.url}}{{site.baseurl}}/api-reference/units/#time-units)。 | `500ms` | 未设置（无限制） |
| `grpc.netty.max_connection_idle` | 连接在被关闭之前可以保持空闲的最大持续时间。支持时间单位，如 `ms`、`s` 或 `m`。请参阅[时间单位]({{site.url}}{{site.baseurl}}/api-reference/units/#time-units)。 | `2m` | 未设置（无限制） |
| `grpc.netty.keepalive_timeout` | 在关闭连接之前等待 `keepalive` ping 确认的时间。支持[时间单位]({{site.url}}{{site.baseurl}}/api-reference/units/#time-units)。 | `1s` | 未设置 |
| `grpc.netty.max_msg_size` | gRPC 请求的最大入站消息大小。支持单位，如 `b`、`kb`、`mb` 或 `gb`。请参阅[支持的单位]({{site.url}}{{site.baseurl}}/api-reference/units/)。 | `10mb` 或 `10485760` | `10mb` |

### 示例配置

以下是 `opensearch.yml` 中完整的 gRPC 配置示例：

```yaml
# 基本 gRPC 传输配置
aux.transport.types: [transport-grpc]
aux.transport.transport-grpc.port: '9400-9500'

# 高级 gRPC 设置
grpc.host: ["0.0.0.0"]
grpc.bind_host: ["0.0.0.0", "::"]
grpc.publish_host: ["thisnode.example.com"]
grpc.publish_port: 9400
grpc.netty.worker_count: 4
grpc.netty.max_concurrent_connection_calls: 200
grpc.netty.max_connection_age: 500ms
grpc.netty.max_connection_idle: 2m
grpc.netty.keepalive_timeout: 1s
grpc.netty.max_msg_size: 10mb
```
{% include copy.html %}

这些设置类似于 [HTTP 网络设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/network-settings/#advanced-http-settings)，但专门应用于 gRPC 通信。


## gRPC 性能优势

使用 gRPC API 相比 HTTP API 具有以下几个优势：

- **降低延迟**：二进制 protocol buffers 消除了 JSON 解析开销。
- **更高吞吐量**：对于高频查询更有效地利用网络。
- **更低的 CPU 使用率**：降低序列化和反序列化成本。
- **类型安全**：protocol buffer schema 提供编译时验证。
- **更小的有效负载大小**：二进制编码减少网络流量。

### 额外的性能提示
将文档索引为支持的二进制格式（如 SMILE）通常会比将它们作为 JSON 索引/搜索产生更低的延迟。索引和搜索延迟都应该降低。
