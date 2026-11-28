---
layout: default
title: opensearch 
parent: Sinks
grand_parent: 管道
nav_order: 50
---

# opensearch

你可以使用 `opensearch` sink 插件将数据发送到 OpenSearch 集群、旧版 Elasticsearch 集群或 Amazon OpenSearch Service 域。

该插件支持 OpenSearch 1.0 及更高版本和 Elasticsearch 7.3 及更高版本。

## 用法

要配置 `opensearch` sink，请在管道配置中指定 `opensearch` 选项：

```yaml
pipeline:
  ...
  sink:
    opensearch:
      hosts: ["https://localhost:9200"]
      cert: path/to/cert
      username: YOUR_USERNAME
      password: YOUR_PASSWORD
      index_type: trace-analytics-raw
      dlq_file: /your/local/dlq-file
      max_retries: 20
      bulk_size: 4
```

要配置 [Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html) sink，请将域端点指定为 `hosts` 选项，如以下示例所示：

```yaml
pipeline:
  ...
  sink:
    opensearch:
      hosts: ["https://your-amazon-opensearch-service-endpoint"]
      aws_sigv4: true
      cert: path/to/cert
      insecure: false
      index_type: trace-analytics-service-map
      bulk_size: 4
```

## 配置选项

下表描述了可以为 `opensearch` sink 配置的选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
hosts | 是 | 列表 | 要写入的 OpenSearch 主机列表（例如，`["https://localhost:9200", "https://remote-cluster:9200"]`）。
cert | 否 | 字符串 | 如果集群使用 OpenSearch Security 插件，则为安全证书的路径（例如，`"config/root-ca.pem"`）。
username | 否 | 字符串 | HTTP 基本身份验证的用户名。
password | 否 | 字符串 | HTTP 基本身份验证的密码。
aws_sigv4 | 否 | 布尔值 | 默认值为 false。是否使用 AWS Identity and Access Management (IAM) 签名连接到 Amazon OpenSearch Service 域。对于访问密钥、密钥和可选的会话令牌，Data Prepper 使用默认凭证链（环境变量、Java 系统属性、`~/.aws/credential` 等）。
aws_region | 否 | 字符串 | 如果你连接到 Amazon OpenSearch Service，则为域的 AWS 区域（例如，`"us-east-1"`）。
aws_sts_role_arn | 否 | 字符串 | 插件用于签署发送到 Amazon OpenSearch Service 的请求的 IAM 角色。如果未提供此信息，插件将使用默认凭证。
[max_retries](#配置-max_retries) | 否 | 整数 | OpenSearch sink 在将其视为失败之前应尝试将数据推送到 OpenSearch 服务器的最大次数。默认为 `Integer.MAX_VALUE`。如果未提供，sink 将无限期地尝试将数据推送到 OpenSearch 服务器，因为默认值很高，指数退避会增加重试前的等待时间。
socket_timeout | 否 | 整数 | 等待数据返回的超时时间（以毫秒为单位）（或两个连续数据包之间的最大不活动期）。超时值为零被解释为无限超时。如果此超时值为负或未设置，则底层 Apache HttpClient 将依赖操作系统设置来管理套接字超时。
connect_timeout | 否 | 整数 | 从连接管理器请求连接时使用的超时时间（以毫秒为单位）。超时值为零被解释为无限超时。如果此超时值为负或未设置，则底层 Apache HttpClient 将依赖操作系统设置来管理连接超时。
insecure | 否 | 布尔值 | 是否验证 SSL 证书。如果设置为 true，则禁用证书颁发机构 (CA) 证书验证，改为发送不安全的 HTTP 请求。默认值为 `false`。
proxy | 否 | 字符串 | [正向 HTTP 代理服务器](https://en.wikipedia.org/wiki/Proxy_server)的地址。格式为"&lt;主机名或 IP&gt;:&lt;端口&gt;"。示例："example.com:8100"、"http://example.com:8100"、"112.112.112.112:8100"。端口号不能省略。
index | 有条件 | 字符串 | 导出索引的名称。仅当 `index_type` 为 `custom` 时适用且必需。
index_type | 否 | 字符串 | 此索引类型告诉 Sink 插件它正在处理什么类型的数据。有效值：`custom`、`trace-analytics-raw`、`trace-analytics-service-map`、`management-disabled`。默认值为 `custom`。
template_type | 否 | 字符串 | 定义要使用的 OpenSearch 模板类型。可用选项为 `v1` 和 `index-template`。默认值为 `v1`，它使用 `_template` API 端点上可用的原始 OpenSearch 模板。`index-template` 选项使用可组合的[索引模板]({{site.url}}{{site.baseurl}}/opensearch/index-templates/)，可通过 OpenSearch 的 `_index_template` API 获取。可组合索引类型提供比默认更大的灵活性，并且当 OpenSearch 集群已有现有索引模板时是必需的。可组合模板适用于所有版本的 OpenSearch 和一些较新版本的 Elasticsearch。当 `distribution_version` 设置为 `es6` 时，Data Prepper 强制 `template_type` 为 `v1`。
template_file | 否 | 字符串 | 当 `index_type` 设置为 `custom` 时，JSON [索引模板]({{site.url}}{{site.baseurl}}/opensearch/index-templates/)文件的路径，例如 `/your/local/template-file.json`。有关示例模板文件，请参阅 [otel-v1-apm-span-index-template.json](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-plugins/opensearch/src/main/resources/otel-v1-apm-span-index-template.json)。如果提供模板文件，它必须匹配 `template_type` 参数指定的模板格式。
document_id_field | 否 | 字符串 | 如果 `index_type` 为 `custom`，用于 OpenSearch 文档 ID 的源数据字段（例如，`"my-field"`）。
dlq_file | 否 | 字符串 | 首选死信队列文件的路径（例如，`/your/local/dlq-file`）。当 Data Prepper 无法在 OpenSearch 集群上索引文档时，它会写入此文件。
dlq | 否 | N/A | DLQ 配置。有关详细信息，请参阅[死信队列]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/dlq/)。如果 `dlq_file` 选项也可用，sink 将失败。
bulk_size | 否 | 整数（长整型） | 发送到 OpenSearch 集群的批量请求的最大大小（以 MiB 为单位）。低于 0 的值表示无限大小。如果单个文档超过最大批量请求大小，Data Prepper 会单独发送它。默认值为 5。
ism_policy_file | 否 | 字符串 | ISM（Index State Management）策略 JSON 文件的绝对文件路径。此策略文件仅在索引类型没有内置策略文件时有效。例如，`custom` 索引类型目前是唯一没有内置策略文件的索引类型，因此如果通过此参数提供，它将使用此处的策略文件。有关更多信息，请参阅 [ISM 策略]({{site.url}}{{site.baseurl}}/im-plugin/ism/policies/)。
number_of_shards | 否 | 整数 | 目标 OpenSearch 服务器上索引应具有的主分片数。此参数仅在 `template_file` 在 Sink 配置中明确提供或内置时有效。如果设置此参数，它将覆盖索引模板文件中的值。有关更多信息，请参阅[创建索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/create-index/)。
number_of_replicas | 否 | 整数 | 目标 OpenSearch 服务器上每个主分片应具有的副本分片数。例如，如果你有 4 个主分片并将 number_of_replicas 设置为 3，则索引有 12 个副本分片。此参数仅在 `template_file` 在 Sink 配置中明确提供或内置时有效。如果设置此参数，它将覆盖索引模板文件中的值。有关更多信息，请参阅[创建索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/create-index/)。
distribution_version | 否 | 字符串 | 指示 sink 后端版本是 Elasticsearch 6 还是更高版本。`es6` 表示 Elasticsearch 6。`default` 表示最新的兼容后端版本，如 Elasticsearch 7.x、OpenSearch 1.x 或 OpenSearch 2.x。默认为 `default`。
enable_request_compression | 否 | 布尔值 | 向 OpenSearch 发送请求时是否启用压缩。当 `distribution_version` 设置为 `es6` 时，默认为 `false`。对于所有其他发行版本，默认为 `true`。
serverless | 否 | 布尔值 | 确定 OpenSearch 后端是否为 Amazon OpenSearch Serverless。当 `opensearch` sink 的目标是 Amazon OpenSearch Serverless 集合时，将此值设置为 `true`。默认为 `false`。
serverless_options | 否 | 对象 | 当 `opensearch` sink 的后端设置为 Amazon OpenSearch Serverless 时可用的网络配置选项。有关更多信息，请参阅 [Serverless 选项](#serverless-选项)。

### Serverless 选项

以下选项可以在 `serverless_options` 对象中使用。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :---| :---
network_policy_name | 是 | 字符串 | 要创建的网络策略的名称。
collection_name | 是 | 字符串 | 要配置的 Amazon OpenSearch Serverless 集合的名称。
vpce_id | 是 | 字符串 | source 连接的虚拟私有云 (VPC) 端点。

### 配置 max_retries

你可以在管道配置中包含 `max_retries` 选项，以使用指数退避控制源尝试写入 sink 的次数。如果不包含此选项，管道将永远继续重试。

如果你指定 `max_retries` 并且管道配置了[死信队列 (DLQ)]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/dlq/)，管道将继续尝试写入 sink，直到达到最大重试次数，此时它开始将失败的数据发送到 DLQ。

如果不指定 `max_retries`，只有被 sink 拒绝的数据才会写入 DLQ。管道继续尝试将所有其他数据写入 sink。

## OpenSearch 集群安全

要使用 `opensearch` sink 插件将数据发送到 OpenSearch 集群，你必须在管道配置中指定用户名和密码。以下示例 `pipelines.yaml` 文件演示了如何指定管理员安全凭证：

```yaml
sink:
  - opensearch:
      username: "admin"
      password: "admin"
      ...
```

或者，你可以指定映射到具有以下部分中列出的最低权限的角色的用户的凭证，而不是管理员凭证。

### 集群权限

- `cluster_all`
- `indices:admin/template/get`
- `indices:admin/template/put`

### 索引权限

- 索引：`otel-v1*`；索引权限：`indices_all`
- 索引：`.opendistro-ism-config`；索引权限：`indices_all`
- 索引：`*`；索引权限：`manage_aliases`

有关如何将用户映射到角色的说明，请参阅[将用户映射到角色]({{site.url}}{{site.baseurl}}/security/access-control/users-roles/#map-users-to-roles)。

## Amazon OpenSearch Service 域安全

`opensearch` sink 插件可以将数据发送到使用 IAM 进行安全验证的 [Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html) 域。该插件使用默认凭证链。使用 [AWS Command Line Interface (AWS CLI)](https://aws.amazon.com/cli/) 运行 `aws configure` 来设置凭证。

确保配置的凭证具有所需的 IAM 权限。以下域访问策略演示了最低必需权限：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<AccountId>:user/data-prepper-user"
      },
      "Action": "es:ESHttp*",
      "Resource": [
        "arn:aws:es:us-east-1:<AccountId>:domain/<domain-name>/otel-v1*",
        "arn:aws:es:us-east-1:<AccountId>:domain/<domain-name>/_template/otel-v1*",
        "arn:aws:es:us-east-1:<AccountId>:domain/<domain-name>/_plugins/_ism/policies/raw-span-policy",
        "arn:aws:es:us-east-1:<AccountId>:domain/<domain-name>/_alias/otel-v1*",
        "arn:aws:es:us-east-1:<AccountId>:domain/<domain-name>/_alias/_bulk"
      ]
    },
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<AccountId>:user/data-prepper-user"
      },
      "Action": "es:ESHttpGet",
      "Resource": "arn:aws:es:us-east-1:<AccountId>:domain/<domain-name>/_cluster/settings"
    }
  ]
}
```

有关如何配置域访问策略的说明，请参阅 Amazon OpenSearch Service 文档中的[基于资源的策略](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ac.html#ac-types-resource)。

### 细粒度访问控制

如果你的 OpenSearch Service 域使用[细粒度访问控制](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)，`opensearch` sink 插件需要一些额外的配置。

#### IAM ARN 作为主用户

如果你使用 IAM Amazon Resource Name (ARN) 作为主用户，请在 sink 配置中包含 `aws_sigv4` 选项：

```yaml
...
sink:
    opensearch:
      hosts: ["https://your-fgac-amazon-opensearch-service-endpoint"]
      aws_sigv4: true
```

使用 AWS CLI 运行 `aws configure` 以使用主 IAM 用户凭证。如果你不想使用主用户，可以使用 `aws_sts_role_arn` 选项指定不同的 IAM 角色。然后插件将使用此角色签署发送到域 sink 的请求。你指定的 ARN 必须包含在[域访问策略]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sinks/opensearch/#amazon-opensearch-service-domain-security)中。

#### 内部用户数据库中的主用户

如果你的域在内部用户数据库中使用主用户，请指定主用户名和密码以及 `aws_sigv4` 选项：

```yaml
sink:
    opensearch:
      hosts: ["https://your-fgac-amazon-opensearch-service-endpoint"]
      aws_sigv4: false
      username: "master-username"
      password: "master-password"
```

有关更多信息，请参阅 Amazon OpenSearch Service 文档中的[推荐配置](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html#fgac-recommendations)。

***注意***：你可以创建具有 `all_access` 权限的新 IAM 角色或内部用户数据库用户，并使用它而不是主用户。

## OpenSearch Serverless 集合安全

`opensearch` sink 插件可以将数据发送到 [Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless.html) 集合。

OpenSearch Serverless 集合 sink 有以下限制：

- 你无法写入使用虚拟私有云 (VPC) 访问的集合。集合必须可从公共网络访问。
- OTel trace group processor 目前不支持集合 sink。

### 创建管道角色

首先，创建管道将承担的 IAM 角色以写入集合。该角色必须具有以下最低权限：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "aoss:BatchGetCollection"
            ],
            "Resource": "*"
        }
    ]
}
```

该角色必须具有以下信任关系，允许管道承担它：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::<AccountId>:root"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

### 创建集合

接下来，使用以下设置创建集合：

- 对 OpenSearch 端点和 OpenSearch Dashboards 的公共[网络访问](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-network.html)。
- 以下[数据访问策略](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html)，向管道角色授予所需权限：

  ```json
  [
   {
      "Rules":[
         {
            "Resource":[
               "index/collection-name/*"
            ],
            "Permission":[
               "aoss:CreateIndex",
               "aoss:UpdateIndex",
               "aoss:DescribeIndex",
               "aoss:WriteDocument"
            ],
            "ResourceType":"index"
         }
      ],
      "Principal":[
         "arn:aws:iam::<AccountId>:role/PipelineRole"
      ],
      "Description":"Pipeline role access"
   }
  ]
  ```

  ***重要***：确保将 `Principal` 元素中的 ARN 替换为你在上一步中创建的管道角色的 ARN。

  有关如何创建集合的说明，请参阅 Amazon OpenSearch Service 文档中的[创建集合](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-manage.html#serverless-create)。

### 创建管道

在 `pipelines.yaml` 文件中，将 OpenSearch Serverless 集合端点指定为 `hosts` 选项。此外，你必须将 `serverless` 选项设置为 `true`。在 `sts_role_arn` 选项中指定管道角色：

```yaml
log-pipeline:
  source:
    http:
  processor:
    - date:
        from_time_received: true
        destination: "@timestamp"
  sink:
    - opensearch:
        hosts: [ "https://<serverless-public-collection-endpoint>" ]
        index: "my-serverless-index"
        aws:
          serverless: true
          sts_role_arn: "arn:aws:iam::<AccountId>:role/PipelineRole"
          region: "us-east-1"
```
