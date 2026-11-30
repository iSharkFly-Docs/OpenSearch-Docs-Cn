---
layout: default
title: 用户和角色管理
parent: OpenSearch Kubernetes 操作器
grand_parent: 安装 OpenSearch
nav_order: 60
---

# 用户和角色管理

用户和角色管理对于使用 OpenSearch Security 插件控制对 OpenSearch 集群的访问至关重要。默认情况下，操作器使用包含默认用户的演示安全配置。对于生产安装，请用自己的配置替换它。

可以通过两种方式配置安全性：

- 定义自己的安全配置
- 使用 Kubernetes 资源管理用户和角色

不支持两种方法的组合。开始使用 CRD 后，就无法提供自己的安全配置，因为它们会相互覆盖。
{: .note}

## 定义自己的安全配置

可以提供包含自定义用户和角色的自己的[安全配置]({{site.url}}{{site.baseurl}}/security/configuration/yaml/)。提供包含所有必需安全配置 YAML 文件的 Secret。

使用 `OpenSearchCluster` 自定义资源中的以下字段配置安全性：

```yaml
# ...
spec:
  security:
    config: # 与安全配置相关的所有内容
      securityConfigSecret:
        name: # 包含安全配置文件的 Secret 名称
      adminSecret:
        name: # 包含管理员客户端证书的 Secret 名称
      adminCredentialsSecret:
        name: # 包含管理员访问的用户名/密码的 Secret 名称
# ...
```
{% include copy.html %}

将包含安全配置 YAML 文件的 Secret 名称作为 `securityConfigSecret.name` 提供。此 Secret 充当您管理的权威配置。

操作器创建自己的运行时 Secret，名为 `<cluster-name>-security-config-generated`，并将您的文件复制到其中。如果未提供 Secret，操作器使用捆绑的默认值。操作器在将配置应用于集群之前，会自动更新 admin 和 OpenSearch Dashboards（`kibanaserver`）用户的密码哈希。

您不再需要在安全配置 Secret 中为 `admin` 或 `kibanaserver` 用户提供密码哈希。操作器会自动从凭据 Secret 生成密码哈希，并覆盖您在安全配置 Secret 中为这些用户提供的任何哈希值。这意味着您只需要在一个地方（凭据 Secret）管理密码，而不是在凭据 Secret 和安全配置 Secret 中都管理。
{: .important}

OpenSearch 要求在首次创建集群时应用所有文件。对于您在安全配置 Secret 中未提供的文件，操作器使用 Security 插件中提供的默认文件。
{: .note}

要避免使用默认文件，请为每个文件至少提供最小配置：

```yaml
tenants.yml: |-
  _meta:
    type: "tenants"
    config_version: 2
```
{% include copy.html %}

这些最小配置文件稍后可以从 Secret 中删除，这样在修改其他配置文件时就不会覆盖使用 CRD 或 REST API 创建的资源。

可以将 Secret 作为 `adminCredentialsSecret.name` 提供，其中包含操作器用于与 OpenSearch 通信的用户的 `username` 和 `password` 字段。操作器使用此用户检索集群状态、执行健康检查以及在集群扩展操作期间协调节点清空。

如果省略此字段，操作器会自动创建 `<cluster-name>-admin-password`，使用默认的 `admin` 用户名和随机密码。然后操作器生成密码哈希并将其添加到生成的安全配置中。

如果提供自己的 Secret，操作器会从您的 Secret 读取密码，生成哈希，并将其添加到生成的安全配置中，而不会修改您的源 Secret。

类似地，对于 OpenSearch Dashboards，如果不提供 `dashboards.opensearchCredentialsSecret`，操作器会自动创建 `<cluster-name>-dashboards-password`，为 `kibanaserver` 用户使用随机密码，并自动生成密码哈希并将其添加到生成的安全配置中。

还必须为 HTTP 配置 TLS。可以让操作器生成所有需要的证书，或自己提供。如果使用自己的证书，还必须提供操作器可用于应用安全配置的管理员证书。

如果为 HTTP 上的 TLS 提供自己的证书，还必须提供管理员客户端证书（作为带有字段 `ca.crt`、`tls.key` 和 `tls.crt` 的 Kubernetes TLS Secret）作为 `adminSecret.name`。证书的 DN 必须列在 `security.tls.http.adminDn` 下。

必须定义 `adminDn`，以便管理员证书不能用作或识别为节点证书。否则，OpenSearch 将拒绝使用管理员证书的任何身份验证请求。
{: .important}

要将安全配置应用于 OpenSearch 集群，操作器使用单独的 Kubernetes 作业（名为 `<cluster-name>-securityconfig-update`）。此作业在集群的初始配置期间运行。操作器还会监视包含安全配置的 Secret 是否有任何更改，然后重新运行更新作业以应用新配置。请注意，操作器仅在特定间隔检查更改，因此可能需要一两分钟才能应用更改。如果几分钟后未应用更改，请使用 `kubectl` 检查 `<cluster-name>-securityconfig-update` 作业的 Pod 日志。如果配置中有错误，将在那里报告。

## 使用 Kubernetes 资源管理安全配置

操作器提供了自定义 Kubernetes 资源，允许将用户、角色、操作组和租户等安全配置资源作为 Kubernetes 对象创建、更新或管理。

### OpenSearch 用户

可以在 Kubernetes 中使用操作器管理 OpenSearch 用户。操作器不会修改已存在的用户。可以按以下方式创建示例用户：

```yaml
apiVersion: opensearch.org/v1
kind: OpensearchUser
metadata:
  name: sample-user
  namespace: default
spec:
  opensearchCluster:
    name: my-first-cluster
  passwordFrom:
    name: sample-user-password
    key: password
  backendRoles:
    - kibanauser
```
{% include copy.html %}

`OpenSearchUser` 的命名空间必须是部署 OpenSearch 集群本身的命名空间。

必须在 `default` 命名空间中存在名为 `sample-user-password` 的 Secret，其 `password` 键中包含 Base64 编码的密码。
{: .note}

还可以在同一 Secret 中存储多个用户密码。为此，创建一个 Secret，其中每个键等于用户名，值是用户密码。否则，Secret 中的更改不会触发用户协调。

### OpenSearch 角色

可以在 Kubernetes 中使用操作器管理 OpenSearch 角色。操作器不会修改已存在的角色。可以按以下方式创建示例角色：

```yaml
apiVersion: opensearch.org/v1
kind: OpensearchRole
metadata:
  name: sample-role
  namespace: default
spec:
  opensearchCluster:
    name: my-first-cluster
  clusterPermissions:
    - cluster_composite_ops
    - cluster_monitor
  indexPermissions:
    - indexPatterns:
        - logs*
      allowedActions:
        - index
        - read
```
{% include copy.html %}

### 链接 OpenSearch 用户和角色

操作器允许使用 OpensearchUserRoleBinding 链接任意数量的用户、后端角色和角色。绑定中的每个用户都被授予每个角色：

```yaml
apiVersion: opensearch.org/v1
kind: OpensearchUserRoleBinding
metadata:
  name: sample-urb
  namespace: default
spec:
  opensearchCluster:
    name: my-first-cluster
  users:
    - sample-user
  backendRoles:
    - sample-backend-role
  roles:
    - sample-role
```
{% include copy.html %}

### OpenSearch 操作组

可以在 Kubernetes 中使用操作器管理 OpenSearch 操作组。操作器不会修改已存在的操作组。可以按以下方式创建示例操作组：

```yaml
apiVersion: opensearch.org/v1
kind: OpensearchActionGroup
metadata:
  name: sample-action-group
  namespace: default
spec:
  opensearchCluster:
    name: my-first-cluster
  allowedActions:
    - indices:admin/aliases/get
    - indices:admin/aliases/exists
  type: index
  description: Sample action group
```
{% include copy.html %}

### OpenSearch 租户

可以在 Kubernetes 中使用操作器管理 OpenSearch 租户。操作器不会修改已存在的租户。可以按以下方式创建示例租户：

```yaml
apiVersion: opensearch.org/v1
kind: OpensearchTenant
metadata:
  name: sample-tenant
  namespace: default
spec:
  opensearchCluster:
    name: my-first-cluster
  description: Sample tenant
```
{% include copy.html %}

## 自定义管理员用户

要创建具有不同于默认管理员用户的集群，请提供自己的管理员凭据 Secret。操作器会自动生成密码哈希并将其添加到安全配置中，因此您不再需要手动生成密码哈希并将其包含在安全配置 Secret 中。

首先，创建包含管理员用户配置的 Secret（在此示例中为 `admin-credentials-secret`）：

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: admin-credentials-secret
type: Opaque
data:
  # admin
  username: YWRtaW4=
  # admin123
  password: YWRtaW4xMjM=
```
{% include copy.html %}

> 您不需要在安全配置 Secret 中包含密码哈希。操作器会自动：
> 1. 从您的 `adminCredentialsSecret` 读取密码
> 2. 生成 `bcrypt` 哈希
> 3. 覆盖生成的安全配置 Secret（`<cluster-name>-security-config-generated`）中 `admin` 用户的哈希
{: .important}

如果提供自己的安全配置 Secret，可以选择性地包含管理员用户定义，但您提供的任何哈希都会被操作器自动覆盖：

```yaml
internal_users.yml: |-
  _meta:
    type: "internalusers"
    config_version: 2
  admin:
    # hash 字段是可选的 - 操作器会自动覆盖它
    reserved: true
    backend_roles:
    - "admin"
    description: "Demo admin user"
```
{% include copy.html %}

将以下安全配置添加到 `cluster.yaml` 文件中：

```yaml
security:
  config:
    adminCredentialsSecret:
      name: admin-credentials-secret # 操作器要使用的包含管理员凭据的 Secret
    securityConfigSecret:
      name: securityconfig-secret # 可选：包含自定义安全配置的 Secret
  tls:
    transport:
      generate: true
    http:
      generate: true
```
{% include copy.html %}

至少需要 `security.tls` 部分才能在启用安全性的情况下启动集群。为 `transport` 和 `http` 设置 `generate: true` 会指示操作器自动生成所需的 TLS 证书。当未明确指定时，操作器还会自动创建管理员和 OpenSearch Dashboards 凭据 Secret（`<cluster-name>-admin-password` 和 `<cluster-name>-dashboards-password`）。
{: .note}

### 更改管理员密码

要在创建集群后更改管理员密码，请更新 `admin-credentials-secret` 中的密码。操作器会自动：

1. 检测密码更改。
2. 生成新的密码哈希。
3. 更新生成的安全配置 Secret。
4. 触发安全配置更新作业以将更改应用于 OpenSearch。

您不再需要手动更新安全配置 Secret 中的密码哈希。

## 自定义 OpenSearch Dashboards 用户

OpenSearch Dashboards 需要一个 OpenSearch 用户（通常是 `kibanaserver`）来连接到集群。

如果不提供自定义凭据 Secret，操作器会自动：
1. 创建名为 `<cluster-name>-dashboards-password` 的 Secret，为 `kibanaserver` 用户使用随机密码。
2. 生成密码哈希并自动将其添加到生成的安全配置 Secret 中。
3. 配置 OpenSearch Dashboards 使用这些凭据。

要使用自定义凭据，请创建包含键 `username` 和 `password` 的 Secret，并使用集群 `spec` 将其提供给操作器：

```yaml
spec:
  dashboards:
    opensearchCredentialsSecret:
      name: dashboards-credentials # 这是包含 OpenSearch Dashboards 要使用的凭据的 Secret 名称
```
{% include copy.html %}

> 与配置管理员用户类似，您不需要在安全配置 Secret 中包含 `kibanaserver` 用户的密码哈希。操作器会自动：
> 1. 从您的 `opensearchCredentialsSecret` 读取密码（或如果未提供则使用生成的随机密码）
> 2. 生成 `bcrypt` 哈希
> 3. 覆盖生成的安全配置 Secret 中 `kibanaserver` 用户的哈希
{: .important}
