---
layout: default
title: 配置 Data Prepper
parent: 管理 Data Prepper
nav_order: 5
redirect_from:
 - /clients/data-prepper/data-prepper-reference/
 - /monitoring-plugins/trace/data-prepper-reference/
---

# 配置 Data Prepper

你可以通过编辑 Data Prepper 安装中的 `data-prepper-config.yaml` 文件来自定义 Data Prepper 配置。以下配置选项独立于管道配置选项。


## Data Prepper 配置

使用以下选项自定义 Data Prepper 配置。

选项 | 是否必需 | 类型 | 描述 
:--- | :--- |:--- | :---
ssl | 否 | 布尔值 | 指示是否应为服务器 API 使用 TLS。默认为 true。
keyStoreFilePath | 否 | 字符串 | .jks 或 .p12 密钥库文件的路径。如果 `ssl` 为 true 则必需。
keyStorePassword | 否 | 字符串 | 密钥库的密码。可选，默认为空字符串。
privateKeyPassword | 否 | 字符串 | 密钥库中私钥的密码。可选，默认为空字符串。
serverPort | 否 | 整数 | 用于服务器 API 的端口号。默认为 4900。
metricRegistries | 否 | 列表 | 用于发布生成指标的指标注册表。目前支持 Prometheus 和 Amazon CloudWatch。默认为 Prometheus。
metricTags | 否 | 映射 | 作为指标注册表公共指标标签的键值对映射。最大对数为三。请注意，`serviceName` 是保留的标签键，`DataPrepper` 是默认标签值。或者，管理员可以通过环境变量 `DATAPREPPER_SERVICE_NAME` 设置此值。如果在 `metricTags` 中定义了 `serviceName`，该值将覆盖通过上述方法设置的值。
authentication | 否 | 对象 | 身份验证配置。有效选项是带有 `username` 和 `password` 属性的 `http_basic`。如果未定义，服务器不执行身份验证。
processorShutdownTimeout | 否 | 持续时间 | 给予 processor 清除任何正在处理的数据并正常关闭的时间。默认为 30s。
sinkShutdownTimeout | 否 | 持续时间 | 给予 sink 清除任何正在处理的数据并正常关闭的时间。默认为 30s。
peer_forwarder | 否 | 对象 | Peer forwarder 配置。有关更多详细信息，请参阅 [Peer forwarder 选项](#peer-forwarder-选项)。
circuit_breakers | 否 | [circuit_breakers](#断路器) | 配置传入数据的断路器。
extensions | 否 | 对象 | 管道扩展插件配置。有关更多详细信息，请参阅[扩展插件](#扩展插件)。

### Peer forwarder 选项

以下部分详细介绍 peer forwarder 的各种配置选项。

#### Peer forwarding 的常规选项

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
port | 否 | 整数 | peer forwarding 服务器端口。有效选项在 0 到 65535 之间。默认为 4994。
request_timeout | 否 | 整数 | peer forwarder HTTP 服务器的请求超时（以毫秒为单位）。默认为 10000。
server_thread_count | 否 | 整数 | peer forwarder 服务器使用的线程数。默认为 200。
client_thread_count | 否 | 整数 | peer forwarder 客户端使用的线程数。默认为 200。
max_connection_count | 否 | 整数 | peer forwarder 服务器的最大打开连接数。默认为 500。
max_pending_requests | 否 | 整数 | ScheduledThreadPool 工作队列中允许的最大任务数。默认为 1024。
discovery_mode | 否 | 字符串 | 要使用的对等发现模式。有效选项为 `local_node`、`static`、`dns` 或 `aws_cloud_map`。默认为 `local_node`，在本地处理事件。
static_endpoints | 有条件 | 列表 | 包含所有 Data Prepper 实例端点的列表。如果 `discovery_mode` 设置为 static 则必需。
domain_name | 有条件 | 字符串 | 用于查询 DNS 的单个域名。通常通过为同一域创建多个 DNS A 记录来使用。如果 `discovery_mode` 设置为 dns 则必需。
aws_cloud_map_namespace_name | 有条件 | 字符串 | 使用 AWS Cloud Map 服务发现时的 Cloud Map 命名空间。如果 `discovery_mode` 设置为 `aws_cloud_map` 则必需。
aws_cloud_map_service_name | 有条件 | 字符串 | 使用 AWS Cloud Map 服务发现时的 Cloud Map 服务名称。如果 `discovery_mode` 设置为 `aws_cloud_map` 则必需。
aws_cloud_map_query_parameters | 否 | 映射 | 用于根据附加到实例的自定义属性过滤结果的键值对映射。只返回匹配所有指定键值对的实例。
buffer_size | 否 | 整数 | 缓冲区接受的未检查记录的最大数量。未检查记录数是写入缓冲区的记录数与尚未由 Checkpointing API 检查的正在处理记录数之和。默认为 512。
batch_size | 否 | 整数 | 缓冲区在读取时返回的最大记录数。默认为 48。
aws_region | 有条件 | 字符串 | 与 ACM、S3 或 AWS Cloud Map 一起使用的 AWS 区域。如果 `use_acm_certificate_for_ssl` 设置为 true 或 `ssl_certificate_file` 和 `ssl_key_file` 是 AWS S3 路径或 `discovery_mode` 设置为 `aws_cloud_map` 则必需。
drain_timeout | 否 | 持续时间 | peer forwarder 在关闭前等待完成数据处理的时间。默认为 `10s`。

#### Peer forwarder 的 TLS/SSL 选项

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
ssl | 否 | 布尔值 | 启用 TLS/SSL。默认为 `true`。
ssl_certificate_file | 有条件 | 字符串 | SSL 证书链文件路径或 AWS S3 路径。S3 路径示例 `s3://<bucketName>/<path>`。如果 `ssl` 为 true 且 `use_acm_certificate_for_ssl` 为 false 则必需。默认为 `config/default_certificate.pem`，这是默认证书文件。在[此处](https://github.com/opensearch-project/data-prepper/tree/main/examples/certificates)阅读有关如何生成证书文件的更多信息。
ssl_key_file | 有条件 | 字符串 | SSL 密钥文件路径或 AWS S3 路径。S3 路径示例 `s3://<bucketName>/<path>`。如果 `ssl` 为 true 且 `use_acm_certificate_for_ssl` 为 false 则必需。默认为 `config/default_private_key.pem`，这是默认私钥文件。在[此处](https://github.com/opensearch-project/data-prepper/tree/main/examples/certificates)阅读有关如何生成默认私钥文件的更多信息。
ssl_insecure_disable_verification | 否 | 布尔值 | 禁用服务器 TLS 证书链的验证。默认为 false。
ssl_fingerprint_verification_only | 否 | 布尔值 | 禁用服务器 TLS 证书链的验证，仅验证证书指纹。默认为 false。
use_acm_certificate_for_ssl | 否 | 布尔值 | 使用 AWS Certificate Manager (ACM) 的证书和私钥启用 TLS/SSL。默认为 false。
acm_certificate_arn | 有条件 | 字符串 | ACM 证书 ARN。ACM 证书优先于 S3 或本地文件系统证书。如果 `use_acm_certificate_for_ssl` 设置为 true 则必需。
acm_private_key_password | 否 | 字符串 | 解密私钥的 ACM 私钥密码。如果未提供，Data Prepper 生成随机密码。
acm_certificate_timeout_millis | 否 | 整数 | ACM 获取证书的超时时间（以毫秒为单位）。默认为 120000。
aws_region | 有条件 | 字符串 | 使用 ACM、S3 或 AWS Cloud Map 的 AWS 区域。如果 `use_acm_certificate_for_ssl` 设置为 true 或 `ssl_certificate_file` 和 `ssl_key_file` 是 AWS S3 路径或 `discovery_mode` 设置为 `aws_cloud_map` 则必需。

#### Peer forwarder 的身份验证选项

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
authentication | 否 | 映射 | 要使用的身份验证方法。有效选项为 `mutual_tls`（使用 mTLS）或 `unauthenticated`（无身份验证）。默认为 `unauthenticated`。

### 断路器

Data Prepper 提供断路器来帮助防止 Java 内存耗尽。当管道具有有状态 processor 时非常有用，因为这些可以在缓冲区之外保留内存使用。

当断路器跳闸时，Data Prepper 拒绝路由到缓冲区的传入数据。


选项 | 是否必需 | 类型 | 描述
:--- | :--- |:---| :---
heap | 否 | [heap](#堆断路器) | 启用堆断路器。默认情况下未启用。


#### 堆断路器

配置 Data Prepper 在 JVM 堆达到指定使用阈值时触发断路器跳闸。

选项 | 是否必需 | 类型 | 描述
:--- |:---|:---| :---
usage | 是 | 字节 | 指定触发断路器跳闸的 JVM 堆使用量。如果当前 Java 堆使用量超过此值，则断路器将打开。这可以是像 `6.5gb` 这样的值。
reset | 否  | 持续时间 | 触发断路器跳闸后，在此时间过后才进行新的检查。这有效地设置了断路器保持打开以允许清除内存的最短时间。默认为 `1s`。
check_interval | 否 | 持续时间 | 指定堆大小检查之间的时间。默认为 `500ms`。

### 扩展插件

从 Data Prepper 2.5 开始，Data Prepper 提供对用户可配置扩展插件的支持。扩展插件是在管道插件之间共享的通用配置，例如 [sources、buffers、processors 和 sinks]({{site.url}}{{site.baseurl}}/data-prepper/index/#concepts)。

### AWS 扩展插件

要使用 AWS 扩展插件，请在 `data-prepper-config.yaml` 中的 `aws` 下添加以下设置。

选项 | 是否必需 | 类型 | 描述
:--- |:---|:---| :---
aws | 否  | 对象 | AWS 扩展插件配置。

#### AWS secrets 扩展插件

AWS secrets 扩展插件配置 [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) 以在管道插件配置中引用，如以下示例所示：

```json
extensions:
  aws:
    secrets:
      <YOUR_SECRET_CONFIG_ID_1>:
        secret_id: <YOUR_SECRET_ID_1>
        region: <YOUR_REGION_1>
        sts_role_arn: <YOUR_STS_ROLE_ARN_1>
        refresh_interval: <YOUR_REFRESH_INTERVAL>
      <YOUR_SECRET_CONFIG_ID_2>:
        ...
```

要使用 secrets 扩展插件，请在 `pipeline.yaml` 中的 `extensions` > `aws` 下添加以下设置。

选项 | 是否必需 | 类型 | 描述
:--- |:---|:---| :---
secrets | 否  | 对象 | AWS Secrets Manager 扩展插件配置。有关更多详细信息，请参阅 [Secrets](#secrets)。

### Secrets

在 `secrets` 扩展设置下使用以下设置。


选项 | 是否必需 | 类型 | 描述
:--- |:---|:---| :---
secret_id  | 是 | 字符串 | AWS 密钥名称或 ARN。                                                                                                                                                                                              |
region | 否 | 字符串   | 密钥的 AWS 区域。默认为 `us-east-1`。                                                                                                                                                                            
sts_role_arn | 否 | 字符串   | 要为 AWS Secrets Manager 请求假设的 AWS Security Token Service (AWS STS) 角色。默认为 `null`，它将使用[标准 SDK 凭证行为](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html)。
refresh_interval | 否 | 持续时间 | AWS secrets 扩展插件轮询新密钥值的刷新间隔。默认为 `PT1H`。有关详细信息，请参阅[自动刷新密钥](#自动刷新密钥)。                             

#### 引用密钥

在 `pipelines.yaml` 中，可以使用以下格式在管道插件中引用密钥值：

* 纯文本：`{% raw %}${{aws_secrets:<YOUR_SECRET_CONFIG_ID>}}{% endraw %}`。
* JSON（键值对）：`{% raw %}${{aws_secrets:<YOUR_SECRET_CONFIG_ID>:<YOUR_KEY>}}{% endraw %}`

 
将 `<YOUR_SECRET_CONFIG_ID>` 替换为 `/extensions/aws/secrets` 下对应的密钥配置 ID。将 `<YOUR_KEY>` 替换为密钥 JSON 值中的所需键。密钥值引用字符串格式可以解释为以下插件设置数据类型：

* String
* Number
* Long
* Short
* Integer
* Double
* Float
* Boolean
* Character

以下 `data-prepper-config.yaml` 示例部分命名了两个密钥配置 ID，`host-secret-config` 和 `credential-secret-config`：


```json
extensions:
  aws:
    secrets:
      host-secret-config:
        secret_id: <YOUR_SECRET_ID_1>
        region: <YOUR_REGION_1>
        sts_role_arn: <YOUR_STS_ROLE_ARN_1>
        refresh_interval: <YOUR_REFRESH_INTERVAL_1>
      credential-secret-config:
        secret_id: <YOUR_SECRET_ID_2>
        region: <YOUR_REGION_2>
        sts_role_arn: <YOUR_STS_ROLE_ARN_2>
        refresh_interval: <YOUR_REFRESH_INTERVAL_2>
```

配置 `<YOUR_SECRET_CONFIG_ID>` 后，你可以在 `pipelines.yaml` 中引用 ID：

```
sink:
    - opensearch:
        hosts: [ {% raw %}"${{aws_secrets:host-secret-config}}"{% endraw %} ]
        username: {% raw %}"${{aws_secrets:credential-secret-config:username}}"{% endraw %}
        password: {% raw %}"${{aws_secrets:credential-secret-config:password}}"{% endraw %}
        index: "test-migration"
```


#### 自动刷新密钥

对于每个单独的密钥配置，定期轮询最新的密钥值以支持在 AWS Secrets Manager 中刷新密钥。刷新后的密钥值由某些管道插件用于刷新其组件，例如与后端服务的连接和身份验证。

对于多个密钥配置，在初始密钥轮询期间将在所有配置中应用 `60s` 内的抖动。
