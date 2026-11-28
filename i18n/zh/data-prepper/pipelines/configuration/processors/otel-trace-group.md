---
layout: default
title: otel_trace_group
parent: 处理器
grand_parent: 管道
nav_order: 73
---

# otel_trace_group 

`otel_trace_group` 处理器通过查找 OpenSearch 后端来补全 [span](https://github.com/opensearch-project/data-prepper/blob/834f28fdf1df6d42a6666e91e6407474b88e7ec6/data-prepper-api/src/main/java/org/opensearch/dataprepper/model/trace/Span.java) 记录集合中缺失的跟踪组相关字段。`otel_trace_group` 处理器通过查找存储在 OpenSearch 中的根 `span` 中的相关字段来识别 `spanId` 缺失的跟踪组信息。

## OpenSearch

当你使用用户名和密码连接到 OpenSearch 集群时，使用以下示例 `pipeline.yaml` 文件配置 `otel_trace_group` 处理器：

``` YAML
pipeline:
  ...
  processor:
    - otel_trace_group:
        hosts: ["https://localhost:9200"]
        cert: path/to/cert
        username: YOUR_USERNAME_HERE
        password: YOUR_PASSWORD_HERE
```

有关需要哪些 OpenSearch 凭证和权限以及如何为 OTel 跟踪组处理器配置这些凭证的更详细说明，请参阅 [OpenSearch 安全]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sinks/opensearch/#opensearch-cluster-security)。

### Amazon OpenSearch Service

当你使用 [Amazon OpenSearch Service]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sinks/opensearch/#amazon-opensearch-service-domain-security) 时，使用以下示例 `pipeline.yaml` 文件配置 `otel_trace_group` 处理器：

``` YAML
pipeline:
  ...
  processor:
    - otel_trace_group:
        hosts: ["https://your-amazon-opensearch-service-endpoint"]
        aws_sigv4: true
        cert: path/to/cert
        insecure: false
```

## 配置

你可以使用以下选项配置 `otel_trace_group` 处理器。

| 名称 | 描述 | 默认值 |
| -----| ----| -----------|
| `hosts`| OpenSearch 节点的 IP 地址列表。必需。 | 无默认值。 | 
| `cert` | PEM 编码的证书颁发机构 (CA) 证书。接受 .pem 或 .crt。这使客户端能够信任签署 OpenSearch 正在使用的证书的 CA。 | `null` |
| `aws_sigv4` | 用于使用 AWS 凭证签署 HTTP 请求的布尔标志。仅适用于 Amazon OpenSearch Service。有关详细信息，请参阅 [OpenSearch 安全](https://github.com/opensearch-project/data-prepper/blob/129524227779ee35a327c27c3098d550d7256df1/data-prepper-plugins/opensearch/security.md)。 | `false`。 |
| `aws_region` | 表示 Amazon OpenSearch Service 域的 AWS 区域的字符串，例如 `us-west-2`。仅适用于 Amazon OpenSearch Service。 | `us-east-1` |
| `aws_sts_role_arn`| sink 插件假设用于签署对 Amazon OpenSearch Service 的请求的 AWS Identity and Access Management (IAM) 角色。如果未提供，插件使用[默认凭证](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/auth/credentials/DefaultCredentialsProvider.html)。 | `null` |
| `aws_sts_header_overrides` | IAM 角色为 sink 插件假设的标头覆盖映射。 | `null` |
| `insecure` | 用于关闭 SSL 证书验证的布尔标志。如果设置为 `true`，CA 证书验证将关闭并发送不安全的 HTTP 请求。 | `false` |
| `username` | 包含用户名的字符串，在 OpenSearch 集群的[内部用户](https://opensearch.org/docs/latest/security/access-control/users-roles/) `YAML` 配置文件中使用。 | `null` |
| `password` | 包含密码的字符串，在 OpenSearch 集群的[内部用户](https://opensearch.org/docs/latest/security/access-control/users-roles/) `YAML` 配置文件中使用。 | `null` |

## 配置选项示例

你可以在 `aws_sts_header_overrides` 选项中定义配置选项值。请参阅以下示例：

```
aws_sts_header_overrides:
  x-my-custom-header-1: my-custom-value-1
  x-my-custom-header-2: my-custom-value-2
```

## 指标

下表描述了特定于 `otel_trace_group` 处理器的自定义指标。

| 指标名称 | 类型 | 描述 |
| ------------- | ---- | ----------- |
| `recordsInMissingTraceGroup` | 计数器 | 缺少跟踪组字段的进入记录数。 |
| `recordsOutFixedTraceGroup` | 计数器 | 成功补全跟踪组字段的输出记录数。 |
| `recordsOutMissingTraceGroup` | 计数器 | 缺少跟踪组字段的输出记录数。 |
