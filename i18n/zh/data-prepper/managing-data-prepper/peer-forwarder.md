---
layout: default
title: Peer forwarder
nav_order: 12
parent: 管理 Data Prepper
---

# Peer forwarder

Peer forwarder 是一个 HTTP 服务，用于在 Data Prepper 节点之间执行 `event` 的对等转发以进行聚合。此 HTTP 服务使用哈希环方法来聚合事件，并在重新路由到该节点之前确定应由哪个 Data Prepper 节点处理给定的追踪。目前，peer forwarder 由 `aggregate`、`service_map_stateful` 和 `otel_traces_raw` [processors]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/processors/) 支持。

Peer Forwarder 根据支持的 processor 提供的标识键对事件进行分组。对于 `service_map_stateful` 和 `otel_traces_raw`，默认标识键为 `traceId`，不可配置。`aggregate` processor 使用 `identification_keys` 配置选项进行配置。从这里，你可以指定 Peer Forwarder 要使用的键。有关标识键的更多信息，请参阅 [Aggregate Processor 页面](https://github.com/opensearch-project/data-prepper/tree/main/data-prepper-plugins/aggregate-processor#identification_keys)。

对等发现允许 Data Prepper 查找它将与之通信的其他节点。目前，对等发现由静态列表、DNS 记录查找或 AWS Cloud Map 提供。

## 发现模式

以下部分提供有关发现模式的信息。

### 静态

静态发现模式允许 Data Prepper 节点使用 IP 地址或域名列表发现节点。有关静态发现模式的示例，请参阅以下 YAML 文件：

```yaml
peer_forwarder:4
  discovery_mode: static
  static_endpoints: ["data-prepper1", "data-prepper2"]
```

### DNS 查找

在扩展 Data Prepper 集群时，DNS 发现优于静态发现。DNS 发现配置 DNS 提供程序，以便在给定单个域名时返回 Data Prepper 主机列表。此列表由 [DNS A 记录](https://www.cloudflare.com/learning/dns/dns-records/dns-a-record/)和给定域的 IP 地址列表组成。有关 DNS 查找的示例，请参阅以下 YAML 文件：

```yaml
peer_forwarder:
  discovery_mode: dns
  domain_name: "data-prepper-cluster.my-domain.net"
```

### AWS Cloud Map

[AWS Cloud Map](https://docs.aws.amazon.com/cloud-map/latest/dg/what-is-cloud-map.html) 提供基于 API 的服务发现以及基于 DNS 的服务发现。

Peer forwarder 可以使用 AWS Cloud Map 中基于 API 的服务发现。要支持此功能，你必须有一个为 API 实例发现配置的现有命名空间。你可以按照 [AWS Cloud Map 文档](https://docs.aws.amazon.com/cloud-map/latest/dg/working-with-namespaces.html)提供的说明创建新的命名空间。

你的 Data Prepper 配置需要包括以下内容：
* `aws_cloud_map_namespace_name` – 设置为你的 AWS Cloud Map 命名空间名称。
* `aws_cloud_map_service_name` – 设置为指定命名空间内的服务名称。
* `aws_region` – 设置为命名空间所在的 AWS 区域。
* `discovery_mode` – 设置为 `aws_cloud_map`。

你的 Data Prepper 配置可以选择性地包括以下内容：
* `aws_cloud_map_query_parameters` – 键值对用于根据附加到实例的自定义属性过滤结果。结果仅包括匹配所有指定键值对的实例。

#### 示例配置

有关 AWS Cloud Map 配置的示例，请参阅以下 YAML 文件：

```yaml
peer_forwarder:
  discovery_mode: aws_cloud_map
  aws_cloud_map_namespace_name: "my-namespace"
  aws_cloud_map_service_name: "data-prepper-cluster"
  aws_cloud_map_query_parameters:
    instance_type: "r5.xlarge"
  aws_region: "us-east-1"
```

### 具有必要权限的 IAM 策略

Data Prepper 还必须以必要的权限运行。以下 AWS Identity and Access Management (IAM) 策略显示了必要的权限：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "CloudMapPeerForwarder",
            "Effect": "Allow",
            "Action": "servicediscovery:DiscoverInstances",
            "Resource": "*"
        }
    ]
}
```


## 配置

下表提供了可选的配置值。


| 值 | 类型 | 描述 |
| ----  | --- |  ----------- |
| `port` | 整数 | 表示 peer forwarder 服务器运行的端口的 0 到 65535 之间的值。默认值为 `4994`。 |
| `request_timeout` | 整数 | 表示 peer forwarder HTTP 服务器的请求超时持续时间（以毫秒为单位）。默认值为 `10000`。 |
| `server_thread_count` | 整数 | 表示 peer forwarder 服务器使用的线程数。默认值为 `200`。|
| `client_thread_count` | 整数 | 表示 peer forwarder 客户端使用的线程数。默认值为 `200`。|
| `maxConnectionCount`  | 整数 | 表示 peer forwarder 服务器的最大打开连接数。默认值为 `500`。 |
| `discovery_mode` | 字符串 | 表示要使用的对等发现模式。允许的值为 `local_node`、`static`、`dns` 和 `aws_cloud_map`。默认为 `local_node`，在本地处理事件。 |
| `static_endpoints` | 列表 | 包含所有 Data Prepper 实例的端点。如果 `discovery_mode` 设置为 `static` 则必需。 |
|  `domain_name` | 字符串 | 表示用于查询 DNS 的单个域名。通常通过为同一域创建多个 [DNS A 记录](https://www.cloudflare.com/learning/dns/dns-records/dns-a-record/)来使用。如果 `discovery_mode` 设置为 `dns` 则必需。 |
| `aws_cloud_map_namespace_name`  | 字符串 | 表示使用 AWS Cloud Map 服务发现时的 AWS Cloud Map 命名空间。如果 `discovery_mode` 设置为 `aws_cloud_map` 则必需。  |
| `aws_cloud_map_service_name` | 字符串 | 表示使用 AWS Cloud Map 服务发现时的 AWS Cloud Map 服务。如果 `discovery_mode` 设置为 `aws_cloud_map` 则必需。 |
| `aws_cloud_map_query_parameters`  | 映射 | 用于根据附加到实例的自定义属性过滤结果的键值对。只返回匹配所有指定键值对的实例。 |
| `buffer_size` | 整数 | 表示缓冲区接受的未检查记录的最大数量（未检查记录数等于写入缓冲区的记录数加上仍在处理中尚未由 Checkpointing API 检查的记录数）。默认为 `512`。 |
| `batch_size` |  整数 | 表示缓冲区在读取时返回的最大记录数。默认为 `48`。 |
|  `aws_region` |  字符串 | 表示使用 `ACM`、`Amazon S3` 或 `AWS Cloud Map` 的 AWS 区域，当满足以下任何条件时必需：<br> - `use_acm_certificate_for_ssl` 设置为 `true`。<br> - `ssl_certificate_file` 或 `ssl_key_file` 指定 Amazon Simple Storage Service (Amazon S3) URI（例如，s3://mybucket/path/to/public.cert）。<br> - `discovery_mode` 设置为 `aws_cloud_map`。 |
| `drain_timeout`  | 持续时间 | 表示 peer forwarder 在关闭前等待完成数据处理的时间量。 |

## SSL 配置

下表提供了可选的 SSL 配置值，允许你为 peer forwarder 客户端设置信任管理器以连接到其他 Data Prepper 实例。

| 值 | 类型 | 描述 |
| ----- | ---- | ----------- |
| `ssl` | 布尔值 | 启用 TLS/SSL。默认值为 `true`。 |
| `ssl_certificate_file`| 字符串 | 表示 SSL 证书链文件路径或 Amazon S3 路径。以下是 Amazon S3 路径的示例：`s3://<bucketName>/<path>`。默认为默认证书文件 `config/default_certificate.pem`。有关如何生成证书的更多信息，请参阅[默认证书](https://github.com/opensearch-project/data-prepper/tree/main/examples/certificates)。 |
| `ssl_key_file`| 字符串 | 表示 SSL 密钥文件路径或 Amazon S3 路径。Amazon S3 路径示例：`s3://<bucketName>/<path>`。默认为 `config/default_private_key.pem`，这是默认私钥文件。有关如何生成私钥文件的更多信息，请参阅[默认证书](https://github.com/opensearch-project/data-prepper/tree/main/examples/certificates)。 |
| `ssl_insecure_disable_verification` | 布尔值 | 禁用服务器 TLS 证书链的验证。默认值为 `false`。 |
| `ssl_fingerprint_verification_only` | 布尔值 | 禁用服务器 TLS 证书链的验证，仅验证证书指纹。默认值为 `false`。 |
| `use_acm_certificate_for_ssl` | 布尔值 | 使用 AWS Certificate Manager (ACM) 的证书和私钥启用 TLS/SSL。默认值为 `false`。 |
| `acm_certificate_arn`| 字符串 | 表示 ACM 证书 Amazon Resource Name (ARN)。ACM 证书优先于 Amazon S3 或本地文件系统证书。如果 `use_acm_certificate_for_ssl` 设置为 `true` 则必需。 |
| `acm_private_key_password` | 字符串 | 表示将用于解密私钥的 ACM 私钥密码。如果未提供，将生成随机密码。 |
| `acm_certificate_timeout_millis` | 整数 | 表示 ACM 获取证书所需的超时时间（以毫秒为单位）。默认值为 `120000`。 |
| `aws_region` | 字符串 | 表示使用 ACM、Amazon S3 或 AWS Cloud Map 的 AWS 区域。如果 `use_acm_certificate_for_ssl` 设置为 `true` 或 `ssl_certificate_file` 则必需。当 `ssl_key_file` 设置为使用 Amazon S3 路径或 `discovery_mode` 设置为 `aws_cloud_map` 时也必需。 |

#### 示例配置

以下 YAML 文件提供示例配置：

```yaml
peer_forwarder:
  ssl: true
  ssl_certificate_file: "<cert-file-path>"
  ssl_key_file: "<private-key-file-path>"
```

## 身份验证

`Authentication` 是可选的，是启用双向 TLS (mTLS) 的 `Map`。它可以是 `mutual_tls` 或 `unauthenticated`。默认值为 `unauthenticated`。以下 YAML 文件提供身份验证示例：

```yaml
peer_forwarder:
  authentication:
    mutual_tls:
```

## 指标

核心 peer forwarder 引入以下自定义指标。所有指标都以 `core.peerForwarder` 为前缀。

### Timer

Peer forwarder 的计时器功能提供以下信息：

- `requestForwardingLatency`：测量 peer forwarder 客户端转发请求的延迟。
- `requestProcessingLatency`：测量 peer forwarder 服务器处理请求的延迟。

### Counter

下表提供计数器指标选项。

| 值 | 描述 |
| ----- | ----------- |
| `requests`| 测量转发请求的总数。 |
| `requestsFailed`| 测量失败请求的总数。适用于 HTTP 响应代码不是 `200` 的请求。 |
| `requestsSuccessful`|  测量成功请求的总数。适用于 HTTP 响应代码为 `200` 的请求。 |
| `requestsTooLarge`| 测量因太大而无法写入 peer forwarder 缓冲区的请求总数。适用于 HTTP 响应代码为 `413` 的请求。 |
| `requestTimeouts`| 测量在向 peer forwarder 缓冲区写入内容时超时的请求总数。适用于 HTTP 响应代码为 `408` 的请求。 |
| `requestsUnprocessable`| 测量因不可处理实体而失败的请求总数。适用于 HTTP 响应代码为 `422` 的请求。 |
| `badRequests`| 测量请求格式错误的请求总数。适用于 HTTP 响应代码为 `400` 的请求。 |
| `recordsSuccessfullyForwarded`| 测量成功转发的记录总数。 |
| `recordsFailedForwarding`| 测量转发失败的记录总数。 |
| `recordsToBeForwarded` | 测量要转发的记录总数。 |
| `recordsToBeProcessedLocally` | 测量要在本地处理的记录总数。 |
| `recordsActuallyProcessedLocally`| 测量实际在本地处理的记录总数。此值是 `recordsToBeProcessedLocally` 和 `recordsFailedForwarding` 的总和。 |
| `recordsReceivedFromPeers`| 测量从远程对等方接收的记录总数。 |

### Gauge

`peerEndpoints` 测量动态发现的对等 Data Prepper 端点数量。对于 `static` 模式，大小是固定的。
