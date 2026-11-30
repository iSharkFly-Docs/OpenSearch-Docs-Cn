---
layout: default
title: OpenSearch 集群配置
parent: OpenSearch Kubernetes 操作器
grand_parent: 安装 OpenSearch
nav_order: 20
---

# OpenSearch 集群配置

操作器部署和管理 OpenSearch 集群。可以配置节点池、TLS 证书、插件、密钥库 Secret 和其他集群特定的设置。

## 节点池和扩展

OpenSearch 集群由一个或多个节点池组成。每个节点池是具有相同[角色]({{site.url}}{{site.baseurl}}/tuning-your-cluster/creating-a-cluster/#nodes)的节点的逻辑组，并且可以拥有自己的资源。对于每个配置的节点池，操作器会创建一个 Kubernetes `StatefulSet` 和 `Service`，允许与特定节点池通信：

```yaml
spec:
  nodePools:
    - component: masters
      replicas: 3 # 副本数
      diskSize: "30Gi" # 要使用的磁盘大小
      resources: # 该节点池的资源请求和限制
        requests:
          memory: "2Gi"
          cpu: "500m"
        limits:
          memory: "2Gi"
          cpu: "500m"
      roles: # 节点应具有的角色
        - "cluster_manager"
        - "data"
    - component: nodes
      replicas: 3
      diskSize: "10Gi"
      nodeSelector:
      resources:
        requests:
          memory: "2Gi"
          cpu: "500m"
        limits:
          memory: "2Gi"
          cpu: "500m"
      roles:
        - "data"
```
{% include copy.html %}

有关其他节点池配置选项（如存储、安全上下文、标签和亲和性规则），请参阅 [Kubernetes 部署自定义]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-kubernetes-custom/)。

## 配置 opensearch.yml

操作器根据您提供的集群 `spec` 中的参数自动生成 `opensearch.yml` 配置文件（例如，传输层安全（TLS）配置）。要添加自定义设置，请在集群 `spec` 中使用 `additionalConfig` 字段：

```yaml
spec:
  general:
    # ...
    additionalConfig:
      some.config.option: somevalue
  # ...
nodePools:
  - component: masters
    # ...
    additionalConfig:
      some.other.config: foobar
```
{% include copy.html %}

使用 `spec.general.additionalConfig` 添加应用于所有集群节点的设置。操作器将这些设置存储在共享 `ConfigMap` 中并将其挂载到所有节点池。

对于特定于节点池的配置，请使用 `nodePools[].additionalConfig`。操作器将这些设置与该节点池的 `spec.general.additionalConfig` 合并，节点池设置优先。当节点池定义了 `additionalConfig` 时，它会收到自己的 `ConfigMap`，其中包含合并的配置。

使用平面形式将所有设置作为字符串映射提供。对于非字符串值（例如，布尔值或数值），请用引号括起来：`"true"` 或 `"1234"`。

操作器将其生成的设置与您提供的自定义设置合并。您无法使用 `additionalConfig` 覆盖基本设置，如 `node.name`、`node.roles`、`cluster.name` 以及网络和发现设置。

更改任何 `additionalConfig` 都会触发集群的滚动重启。要避免重启，请使用[集群设置 API]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/) 在运行时更改设置。
{: .note}

## TLS

出于安全原因，与 OpenSearch 集群通信以及集群节点之间的通信都需要加密。如果不配置任何加密，OpenSearch 会使用包含的演示 TLS 证书，这些证书不适用于生产部署。

根据需求，操作器提供以下管理 TLS 证书的方式：

- **操作器生成的证书（推荐）**：操作器生成自己的证书颁发机构（CA）并使用该 CA 为所有节点签署证书。除非希望直接在 Kubernetes 集群外部公开 OpenSearch 集群，或者组织对内部通信使用自签名证书有规定，否则请使用此选项。
- **您自己的证书**：提供您自己的证书。

当操作器生成证书时，可以使用 `duration` 字段控制证书有效期（例如，`"720h"`、`"17520h"`）。如果省略，默认为一年（`"8760h"`）。
{: .note}

TLS 证书用于以下端点（每个端点可以独立配置）：

- [节点传输](#节点传输)
- [节点 HTTP REST API](#节点-http-rest-api)
- [OpenSearch Dashboards HTTP]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-dashboards-config/#opensearch-dashboards-http)

### 节点传输

OpenSearch 集群节点使用 OpenSearch 传输协议（默认端口 9300）相互通信。此端点不对外公开，因此在几乎所有情况下，操作器生成的证书都足够了。

要配置节点传输安全性，可以在 `OpenSearchCluster` 自定义资源中使用以下字段：

```yaml
# ...
spec:
  security:
    tls: # 与 TLS 配置相关的所有内容
      transport: # 传输端点的配置
        enabled: true # 为传输启用 TLS（默认：如果传输配置存在则为 true）
        generate: true # 让操作器生成并签署证书
        perNode: true # 每个节点单独的证书
        # 生成的证书有效期（默认：8760h = 1 年）
        duration: "8760h"
        secret:
          name: # 包含提供的证书的 Secret 名称
        caSecret:
          name: # 包含操作器应使用的 CA 的 Secret 名称
        nodesDn: [] # 允许连接的证书 DN 列表
# ...
```
{% include copy.html %}

要让操作器生成证书，请将 `generate` 和 `perNode` 设置为 `true`（可以省略其他字段）。操作器会生成 CA 证书，为每个节点颁发一个证书，并对其进行签名。证书默认有效期为一年，可以使用 `duration` 配置。如果设置了 `rotateDaysBeforeExpiry`，操作器支持在接近过期时重新颁发证书来实现轮换。

或者，可以自己提供证书（例如，如果组织有内部 CA）。可以提供一个供所有节点使用的证书，或为每个节点提供证书（推荐）。在此模式下，根据是否提供每个节点的证书，将 `generate: false` 和 `perNode` 设置为 `true` 或 `false`。

如果仅提供一个证书，请将其放在 Kubernetes TLS Secret 中（带有字段 `ca.crt`、`tls.key` 和 `tls.crt`，全部为 PEM 编码），并将 Secret 名称作为 `secret.name` 提供。要将 CA 证书单独保存，请将其放在单独的 Secret 中并将其作为 `caSecret.name` 提供。如果为每个节点提供证书，请将所有证书放入一个 Secret（包括 `ca.crt`），每个节点都有 `<hostname>.key` 和 `<hostname>.crt`。主机名定义为 `<cluster-name>-<nodepool-component>-<index>`（例如，`my-first-cluster-masters-0`）。

如果自己提供证书，还必须在 `nodesDn` 中提供证书专有名称（DN）列表。可以使用通配符（例如，`"CN=my-first-cluster-*,OU=my-org"`）。

### 节点 HTTP REST API

每个 OpenSearch 集群节点使用 HTTPS（默认端口 9200）公开 REST API。

要配置 HTTP API 安全性，`OpenSearchCluster` 自定义资源中可用以下字段：

```yaml
# ...
spec:
  security:
    tls: # 与 TLS 配置相关的所有内容
      http: # HTTP 端点的配置
        enabled: true # 为 HTTP 启用 TLS（默认：如果 http 配置存在则为 true，false 表示禁用）
        generate: true # 让操作器生成并签署证书
        customFQDN: "opensearch.example.com" # 可选：证书的自定义 FQDN
        # 生成的证书有效期（默认：8760h = 1 年）
        duration: "8760h"
        secret:
          name: # 包含提供的证书的 Secret 名称
        caSecret:
          name: # 包含操作器应使用的 CA 的 Secret 名称
# ...
```
{% include copy.html %}

可以让操作器生成并签署证书，或提供自己的证书。节点传输证书和节点 HTTP REST API 证书之间唯一的区别是 HTTP REST API 不支持每个节点的证书。否则，两者的工作方式相同。

`enabled` 字段控制是否为 HTTP 端点启用 TLS。如果 `enabled` 设置为 `false`，集群使用 HTTP 而不是 HTTPS。如果 `enabled` 为 `nil`（未设置），当 HTTP 配置存在时，默认启用 TLS。要显式禁用 TLS，请设置 `enabled: false`。
{: .note}

使用生成的证书时，可以选择指定 `customFQDN` 字段，以在证书的主题备用名称（SAN）中包含自定义域以及默认集群 DNS 名称。

如果提供自己的证书，请将以下名称添加为 SAN：`<cluster-name>`、`<cluster-name>.<namespace>`、`<cluster-name>.<namespace>.svc`、`<cluster-name>.<namespace>.svc.cluster.local`。

不建议直接在 Kubernetes 集群外部公开节点 HTTP 端口。相反，请配置 ingress。然后 ingress 可以提供来自认可 CA（例如 Let's Encrypt）的证书，并隐藏内部使用的自签名证书。在此配置中，在内部为节点提供正确签名的证书。

如果提供自己的节点证书，还必须提供操作器可用于管理集群的管理员证书：

```yaml
spec:
  security:
    config:
      adminSecret:
        name: my-first-cluster-admin-cert # Secret 必须有键 tls.crt 和 tls.key
```
{% include copy.html %}

确保证书的 DN 在 `adminDn` 字段中设置。

## 添加插件

可以使用[插件]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/plugins/#available-plugins)扩展 OpenSearch 功能。常用的插件包括用于外部备份的快照仓库插件（例如，到 Amazon S3 或 Microsoft Azure Blob Storage）。操作器支持在设置期间自动安装插件。

要为 OpenSearch 安装插件，请将其添加到 `general.pluginsList`：

```yaml
general:
  version: 3.0.0
  httpPort: 9200
  vendor: opensearch
  serviceName: my-cluster
  pluginsList:
    [
      "repository-s3",
      "https://github.com/opensearch-project/opensearch-prometheus-exporter/releases/download/3.0.0.0/prometheus-exporter-3.0.0.0.zip",
    ]
```
{% include copy.html %}

要为 OpenSearch Dashboards 安装插件，请将其添加到 `dashboards.pluginsList`：

```yaml
dashboards:
  enable: true
  version: 3.0.0
  pluginsList:
    - sample-plugin-name
```
{% include copy.html %}

要为引导 Pod 安装插件，请将其添加到 `bootstrap.pluginsList`：

```yaml
bootstrap:
  pluginsList: ["repository-s3"]
```
{% include copy.html %}

请注意以下注意事项：

- [捆绑插件]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/plugins/#bundled-plugins)会自动安装，无需添加到列表中。
- 可以提供插件名称或插件 ZIP 文件的完整 URL。您提供的项目会传递给 `bin/opensearch-plugin install <plugin-name>` 命令。
- 更新已安装集群的插件列表会触发所有 OpenSearch 节点的滚动重启。
- 如果插件需要额外的配置，请在 `additionalConfig`（参见[配置 opensearch.yml](#配置-opensearchyml)）中提供，或作为 OpenSearch 密钥库中的 Secret（参见[向密钥库添加 Secret](#向密钥库添加-secret)）。

## 向密钥库添加 Secret

某些 OpenSearch 功能（例如，快照仓库插件）需要敏感配置。OpenSearch 使用 OpenSearch 密钥库处理此问题。可以使用 Kubernetes Secret 填充此密钥库。

在 `general.keystore` 部分下添加 Secret：

```yaml
general:
  # ...
  keystore:
    - secret:
        name: credentials
    - secret:
        name: some-other-secret
```
{% include copy.html %}

使用此配置，Secret 的所有键都成为密钥库中的键。

如果只想从 Secret 加载某些键或重命名现有键，可以将键映射添加为映射：

```yaml
general:
  # ...
  keystore:
    - secret:
        name: many-secret-values
      keyMappings:
        # 仅从 Secret 读取"sensitive-value"，保留其名称。
        sensitive-value: sensitive-value
    - secret:
        name: credentials
      keyMappings:
        # 将 Secret 中的键 accessKey 重命名为密钥库中的 s3.client.default.access_key
        accessKey: s3.client.default.access_key
        password: s3.client.default.secret_key
```
{% include copy.html %}

仅从 Secret 加载提供的键。未指定的任何键都会被忽略。
{: .note}

要填充引导 Pod 的密钥库，请在 `bootstrap.keystore` 部分下添加 Secret：

```yaml
bootstrap:
  # ...
  keystore:
    - secret:
        name: credentials
    - secret:
        name: some-other-secret
```
{% include copy.html %}

## SmartScaler

SmartScaler 是操作器中内置的机制，可以安全地从集群中移除节点。当从集群中移除节点时，安全清空过程确保在节点脱机之前将其所有数据传输到集群中的其他节点。这可以防止在未先将节点的数据传输到其他节点的情况下关闭或断开节点连接时可能发生的任何数据丢失或损坏。

在安全清空过程中，要移除的节点被标记为"清空中"，这意味着它不再接收新请求。相反，它只处理未完成的请求，直到其工作负载完成。一旦处理完所有请求，节点就开始将其数据传输到集群中的其他节点。安全清空过程继续进行，直到传输所有数据并且节点不再是集群的一部分。只有在那之后，操作器才会关闭节点。

## 设置 Java 堆大小

要配置分配给 OpenSearch 节点的内存量，请使用 `jvm` 字段设置堆大小。此操作没有停机时间，集群保持运行。

将堆大小设置为内存请求的一半。
{: .note}

```yaml
spec:
  nodePools:
    - component: nodes
      replicas: 3
      diskSize: "10Gi"
      jvm: -Xmx1024M -Xms1024M
      resources:
        requests:
          memory: "2Gi"
          cpu: "500m"
        limits:
          memory: "2Gi"
          cpu: "500m"
      roles:
        - "data"
```
{% include copy.html %}

如果未提供 `jvm`，Java 堆大小设置为 `resources.requests.memory` 的一半，这是数据节点的推荐值。

如果未提供 `jvm` 且 `resources.requests.memory` 不存在，则该值为 `-Xmx512M -Xms512M`。

## 配置 `vm.max_map_count`

OpenSearch 要求 Linux 内核 `vm.max_map_count` 选项[至少设置为 262144]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/index/#important-settings)。操作器默认使用每个 OpenSearch Pod 的初始化容器将此选项设置为 `262144`。如果已使用 `sysctl` 在 Kubernetes 主机上设置了此选项，并且不希望操作器更改它，请通过在集群 `spec` 中添加以下选项来禁用它：

```yaml
spec:
  general:
    setVMMaxMapCount: false
```
{% include copy.html %}

默认情况下，初始化容器使用 `busybox` 镜像。要更改此设置（例如，使用私有注册表中的镜像），请参阅[自定义初始化帮助器]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-kubernetes-custom/#自定义初始化帮助器)。

## 配置快照仓库

可以使用操作器为 OpenSearch 集群配置快照仓库。`general.snapshotRepositories` 字段支持多个快照仓库。配置快照仓库后，用户可以在 OpenSearch Dashboards 中创建自定义 ISM 策略来备份索引。

```yaml
spec:
  general:
    snapshotRepositories:
      - name: my_s3_repository_1
        type: s3
        settings:
          bucket: opensearch-s3-snapshot
          region: us-east-1
          base_path: os-snapshot
      - name: my_s3_repository_3
        type: s3
        settings:
          bucket: opensearch-s3-snapshot
          region: us-east-1
          base_path: os-snapshot_1
```
{% include copy.html %}

### 配置快照仓库的前提条件

在为集群配置 `snapshotRepositories` 之前，请确保满足以下先决条件：

1. 安装了适当的云提供商原生插件。例如：

   ```yaml
   spec:
     general:
       pluginsList: ["repository-s3"]
   ```
   {% include copy.html %}

2. 预先创建了后端云所需的角色/权限。以下示例显示为 Kubernetes 节点添加了 Amazon Web Services（AWS）身份和访问管理（IAM）角色，以便可以将快照发布到 `opensearch-s3-snapshot` S3 存储桶：

   ```json
   {
     "Statement": [
       {
         "Action": [
           "s3:ListBucket",
           "s3:GetBucketLocation",
           "s3:ListBucketMultipartUploads",
           "s3:ListBucketVersions"
         ],
         "Effect": "Allow",
         "Resource": ["arn:aws:s3:::opensearch-s3-snapshot"]
       },
       {
         "Action": [
           "s3:GetObject",
           "s3:PutObject",
           "s3:DeleteObject",
           "s3:AbortMultipartUpload",
           "s3:ListMultipartUploadParts"
         ],
         "Effect": "Allow",
         "Resource": ["arn:aws:s3:::opensearch-s3-snapshot/*"]
       }
     ],
     "Version": "2012-10-17"
   }
   ```
   {% include copy.html %}
