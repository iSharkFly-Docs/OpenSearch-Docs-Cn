---
layout: default
title: OpenSearch Dashboards 配置
parent: OpenSearch Kubernetes 操作器
grand_parent: 安装 OpenSearch
nav_order: 30
---

# OpenSearch Dashboards 配置

操作器可以自动部署和管理 OpenSearch Dashboards 实例。要启用它，请在集群 `spec` 中添加以下部分：

```yaml
# ...
spec:
  dashboards:
    enable: true # 设置为 true 以启用 OpenSearch Dashboards 部署
    version: 3.0.0 # 要部署的 OpenSearch Dashboards 版本。这应该与 OpenSearch 集群版本匹配
    replicas: 1 # 要部署的副本数
```
{% include copy.html %}

## 配置 opensearch_dashboards.yml

可以使用 `OpenSearchCluster` 自定义资源的 dashboards 部分中的 `additionalConfig` 字段自定义 OpenSearch Dashboards 配置（`opensearch_dashboards.yml`）：

```yaml
apiVersion: opensearch.org/v1
kind: OpenSearchCluster
#...
spec:
  dashboards:
    additionalConfig:
      opensearch_security.auth.type: "proxy"
      opensearch.requestHeadersWhitelist: |
        ["securitytenant","Authorization","x-forwarded-for","x-auth-request-access-token", "x-auth-request-email", "x-auth-request-groups"]
      opensearch_security.multitenancy.enabled: "true"
```
{% include copy.html %}

可以使用此功能为 OpenSearch Dashboards 配置任何[后端身份验证类型]({{site.url}}{{site.baseurl}}/security-plugin/configuration/configuration/)。

配置必须有效。如果配置无效，OpenSearch Dashboards 实例将无法启动。
{: .note}

## 在 dashboards 配置中存储敏感信息

可能需要在 OpenSearch Dashboards 配置文件中存储敏感信息（例如，OpenID Connect 的客户端密钥）。为了安全地执行此操作，请使用 OpenSearch Dashboards 变量替换。

创建包含敏感信息的 Secret（例如，`dashboards-oidc-config`）并将其作为环境变量挂载到 OpenSearch Dashboards Pod 中。有关说明，请参阅[向 Pod 添加环境变量]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-kubernetes-custom/#向-pod-添加环境变量)。然后可以在 OpenSearch Dashboards 配置中引用该 Secret 的任何键。

以下示例显示了集群 `spec` 的一部分：

```yaml
spec:
  dashboards:
    env:
      - name: OPENID_CLIENT_SECRET
        valueFrom:
          secretKeyRef:
            name: dashboards-oidc-config
            key: client_secret
    additionalConfig:
      opensearch_security.openid.client_secret: "${OPENID_CLIENT_SECRET}"
```
{% include copy.html %}

更改 Secret 中的值不会直接影响 OpenSearch Dashboards 配置。要应用更改，请重启 OpenSearch Dashboards Pod。
{: .note}

## 配置基础路径

在子路径（例如 `/logs`）上的反向代理后面使用 OpenSearch Dashboards 时，通过设置 `basePath` 字段来配置基础路径。操作器会自动将正确的配置选项添加到 OpenSearch Dashboards 配置中：

```yaml
apiVersion: opensearch.org/v1
kind: OpenSearchCluster
metadata:
  name: my-cluster
spec:
  dashboards:
    enable: true
    basePath: "/logs"
```
{% include copy.html %}

这也会将 `server.rewriteBasePath` 选项设置为 `true`。如果使用 ingress 控制器公开 OpenSearch Dashboards，请配置它以匹配此设置。

## OpenSearch Dashboards HTTP

OpenSearch Dashboards 可以使用 HTTP 或 HTTPS 公开其 API 和 UI。默认情况下，连接未加密（HTTP）。要保护连接，可以让操作器生成并签署证书，或提供自己的证书。`OpenSearchCluster` 自定义资源中的以下字段配置 OpenSearch Dashboards 的 TLS：

```yaml
# ...
spec:
  dashboards:
    enable: true # 部署 OpenSearch Dashboards 组件
    tls:
      enable: true # 配置 TLS
      generate: true # 让操作器生成并签署证书
      # 生成的证书有效期（默认：8760h = 1 年）
      duration: "8760h"
      secret:
        name: # 包含提供的证书的 Secret 名称
      caSecret:
        name: # 包含操作器应使用的 CA 的 Secret 名称
# ...
```
{% include copy.html %}

要让操作器生成证书，请设置 `tls.enable: true` 和 `tls.generate: true`（可以省略 `tls` 下的其他字段）。与节点证书一样，可以使用 `caSecret.name` 提供自己的 CA 供操作器使用。

要使用自己的证书，请将其作为 Kubernetes TLS Secret（带有字段 `tls.key` 和 `tls.crt`）提供，并在 `secret.name` 中指定 Secret 名称。

在集群外部公开 OpenSearch Dashboards 时，请在内部使用操作器生成的证书，并让 ingress 控制器提供来自认可 CA（例如 Let's Encrypt）的有效证书。
