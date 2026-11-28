---
layout: default
title: 核心 API
parent: 管理 Data Prepper
nav_order: 15
---

# 核心 API

所有 Data Prepper 实例都会公开一个带有一些控制 API 的服务器。默认情况下，此服务器在端口 4900 上运行。某些插件，特别是 source 插件，可能会公开在不同端口上运行的其他服务器。这些插件的配置独立于核心 API。例如，要关闭 Data Prepper，你可以运行以下 curl 请求：

```
curl -X POST http://localhost:4900/shutdown
```

## API

下表列出了可用的 API。

| 名称 | 描述 |
| --- | --- | 
| ```GET /list```<br>```POST /list``` | 返回正在运行的管道列表。 |
| ```POST /shutdown``` | 启动 Data Prepper 的正常关闭。 |
| ```GET /metrics/prometheus```<br>```POST /metrics/prometheus``` | 返回 Prometheus 文本格式的 Data Prepper 指标抓取。此 API 在 Data Prepper 配置文件 `data-prepper-config.yaml` 中作为 `metricsRegistries` 参数可用，并且在注册表中包含 `Prometheus`。
| ```GET /metrics/sys```<br>```POST /metrics/sys``` | 返回 Prometheus 文本格式的 JVM 指标。此 API 在 Data Prepper 配置文件 `data-prepper-config.yaml` 中作为 `metricsRegistries` 参数可用，并且在注册表中包含 `Prometheus`。

## 配置服务器

你可以通过 `data-prepper-config.yaml` 文件配置 Data Prepper 核心 API。

### SSL/TLS 连接

本项目的许多入门指南在端点上禁用 SSL：

```yaml
ssl: false
```

要在 Data Prepper 端点上启用 SSL，请使用以下选项配置 `data-prepper-config.yaml` 文件：

```yaml
ssl: true
keyStoreFilePath: "/usr/share/data-prepper/keystore.p12"
keyStorePassword: "secret"
privateKeyPassword: "secret"
```

有关使用 SSL 配置 Data Prepper 服务器的更多信息，请参阅[服务器配置](https://github.com/opensearch-project/data-prepper/blob/main/docs/configuration.md#server-configuration)。如果你使用的是自签名证书，可以在请求中添加 `-k` 标志以快速测试带有 SSL 的核心 API。使用以下 `shutdown` 请求测试带有 SSL 的核心 API：

```
curl -k -X POST https://localhost:4900/shutdown 
```

### 身份验证

Data Prepper 核心 API 支持 HTTP 基本身份验证。你可以在 `data-prepper-config.yaml` 文件中使用以下配置设置用户名和密码：

```yaml
authentication:
  http_basic:
    username: "myuser"
    password: "mys3cr3t"
```

你可以使用以下配置禁用核心端点的身份验证。请谨慎使用，因为关闭 API 和其他 API 将可供任何具有 Data Prepper 实例网络访问权限的人访问。

```yaml
authentication:
  unauthenticated:
```

### Peer Forwarder

可以配置 Peer Forwarder 以在多个 Data Prepper 节点之间启用有状态聚合。有关配置 Peer Forwarder 的更多信息，请参阅 [Peer forwarder]({{site.url}}{{site.baseurl}}/data-prepper/managing-data-prepper/peer-forwarder/)。它由 `service_map_stateful`、`otel_traces_raw` 和 `aggregate` processor 支持。

### 关闭超时

当你运行 Data Prepper `shutdown` API 时，进程会正常关闭并清除 `ExecutorService` sink 和 `ExecutorService` processor 的任何剩余数据。两个进程关闭的默认超时时间为 10 秒。你可以使用以下可选的 `data-prepper-config.yaml` 文件参数配置超时：

```yaml
processorShutdownTimeout: "PT15M"
sinkShutdownTimeout: 30s
```

这些参数的值通过 [Data Prepper Duration Deserializer](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-pipeline-parser/src/main/java/org/opensearch/dataprepper/pipeline/parser/DataPrepperDurationDeserializer.java) 解析为 `Duration` 对象。
