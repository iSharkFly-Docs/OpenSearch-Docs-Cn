---
layout: default
title: 高级管理
parent: OpenSearch Kubernetes 操作器
grand_parent: 安装 OpenSearch
nav_order: 70
---

# OpenSearch 操作器高级管理

本页介绍高级集群管理功能，包括监控、索引状态管理（ISM）策略、索引和组件模板以及快照策略。

## OpenSearch 监控

可以在集群上安装并启用 [OpenSearch 的 Prometheus 导出器插件](https://github.com/opensearch-project/opensearch-prometheus-exporter)。启用后，操作器会将插件安装到 OpenSearch Pod 中，并生成 Prometheus `ServiceMonitor` 对象来配置插件进行抓取。

默认情况下，使用 admin 用户访问监控 API。要使用具有有限权限的单独用户，可以使用以下选项之一创建该用户：

- 使用 OpenSearch API 或 Dashboards 创建用户，创建包含 `username` 和 `password` 键的 Kubernetes Secret，并在 `monitoringUserSecret` 字段中提供该 Secret 名称。
- 使用 `OpenSearchUser` CRD 创建用户，并在 `monitoringUserSecret` 字段中提供该 Secret。有关详细信息，请参阅[用户和角色管理]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-security/)。

要配置监控，请在集群 `spec` 中添加以下字段：

```yaml
apiVersion: opensearch.org/v1
kind: OpenSearchCluster
metadata:
  name: my-first-cluster
  namespace: default
spec:
  general:
    version: <YOUR_CLUSTER_VERSION>
    monitoring:
      enable: true # 启用或禁用监控插件
      labels: # 添加到 ServiceMonitor 的标签
        someLabelKey: someLabelValue
      scrapeInterval: 30s # Prometheus 的抓取间隔
      monitoringUserSecret: monitoring-user-secret # 可选，包含用户名/密码的 Secret 名称，供 Prometheus 访问插件指标端点，默认为 admin 用户
      pluginUrl: https://github.com/opensearch-project/opensearch-prometheus-exporter/releases/download/<YOUR_CLUSTER_VERSION>.0/prometheus-exporter-<YOUR_CLUSTER_VERSION>.0.zip # 可选，监控插件的自定义 URL
      tlsConfig: # 可选，使用此选项覆盖生成的 ServiceMonitor 的 tlsConfig，只能设置以下提供的选项
        serverName: "testserver.test.local"
        insecureSkipVerify: true # 操作器目前不允许使用证书配置 ServiceMonitor，因此需要设置此项
  # ...
```
{% include copy.html %}

## 使用 Kubernetes 资源管理 ISM 策略

操作器提供了一个自定义 Kubernetes 资源，允许使用 Kubernetes 对象创建、更新或管理 ISM 策略。

CRD 中的字段直接映射到 OpenSearch ISM 策略结构。操作器不会修改已存在的策略。可以按以下方式创建示例策略：

```yaml
apiVersion: opensearch.org/v1
kind: OpenSearchISMPolicy
metadata:
  name: sample-policy
spec:
  opensearchCluster:
    name: my-first-cluster
  description: Hot-warm-delete lifecycle policy
  policyId: sample-policy
  defaultState: hot
  states:
    - name: hot
      actions:
        - replicaCount:
            numberOfReplicas: 4
      transitions:
        - stateName: warm
          conditions:
            minIndexAge: "10d"
    - name: warm
      actions:
        - replicaCount:
            numberOfReplicas: 2
      transitions:
        - stateName: delete
          conditions:
            minIndexAge: "30d"
    - name: delete
      actions:
        - delete: {}
```
{% include copy.html %}

`OpenSearchISMPolicy` 必须在与 OpenSearch 集群相同的命名空间中创建。`policyId` 字段是可选的；如果未提供，操作器会使用 `metadata.name`。

## 管理索引和组件模板

操作器提供了 `OpensearchIndexTemplate` 和 `OpensearchComponentTemplate` CRD 用于管理索引和组件模板。

这两个 CRD 规范与 OpenSearch API 结构非常相似，但有一些字段名称从 `snake_case` 改为 `camelCase`：

- `index_patterns` → `indexPatterns`（仅限 `OpensearchIndexTemplate`）
- `composed_of` → `composedOf`（仅限 `OpensearchIndexTemplate`）
- `template.aliases.<alias>.is_write_index` → `template.aliases.<alias>.isWriteIndex`

以下示例创建一个组件模板，设置分片和副本数量，并为文档指定时间格式：

```yaml
apiVersion: opensearch.org/v1
kind: OpensearchComponentTemplate
metadata:
  name: sample-component-template
spec:
  opensearchCluster:
    name: my-first-cluster

  template: # 必需
    aliases: # 可选
      my_alias: {}
    settings: # 可选
      number_of_shards: 2
      number_of_replicas: 1
    mappings: # 可选
      properties:
        timestamp:
          type: date
          format: yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis
        value:
          type: double
  version: 1 # 可选
  _meta: # 可选
    description: example description
```
{% include copy.html %}

以下索引模板使用前面定义的组件模板（参见 `composedOf`），适用于所有匹配 `logs-2020-01-*` 模式的索引：

```yaml
apiVersion: opensearch.org/v1
kind: OpensearchIndexTemplate
metadata:
  name: sample-index-template
spec:
  opensearchCluster:
    name: my-first-cluster

  name: logs_template # 索引模板的名称 - 默认为 metadata.name。部署后无法原地更新

  indexPatterns: # 必需的索引模式
    - "logs-2020-01-*"
  composedOf: # 可选
    - sample-component-template
  priority: 100 # 可选

  template: {} # 可选
  version: 1 # 可选
  _meta: {} # 可选
```
{% include copy.html %}

索引模板的 `.spec.name` 字段是不可变的，部署后无法更改。
{: .note}

## 将 ISM 策略应用于现有索引

要将 ISM 策略应用于 OpenSearch 集群中的现有索引，请在 `OpenSearchISMPolicy` CRD 中将 `applyToExistingIndices` 标志设置为 `true`：

```yaml
apiVersion: opensearch.org/v1
kind: OpenSearchISMPolicy
metadata:
  name: test-policy-apply
spec:
  opensearchCluster:
    name: opensearch-cluster
  applyToExistingIndices: true
  description: "ISM policy applied to existing indexes"
  defaultState: "hot"
  ismTemplate:
    indexPatterns:
      - "logs-*"
  states:
    - name: hot
      actions:
        - replicaCount:
            numberOfReplicas: 2
      transitions:
        - stateName: warm
          conditions:
            minIndexAge: "1d"
    - name: warm
      actions:
        - replicaCount:
            numberOfReplicas: 1
```
{% include copy.html %}

如果省略，`applyToExistingIndices` 字段默认为 `false`。
{: .note}

设置为 `true` 时，操作器会将 ISM 策略应用于所有匹配指定索引模式的现有索引。如果多个 ISM 策略以启用此标志的方式针对相同的索引模式，则每个策略必须具有不同的优先级。

## 使用 Kubernetes 资源管理快照策略

操作器提供了一个自定义 Kubernetes 资源，用于使用 Kubernetes 清单创建、更新和管理快照生命周期管理（SLM）策略。这允许在集群资源旁边以声明方式定义和控制快照策略。

CRD 中的字段直接映射到 OpenSearch 快照策略结构。操作器不会修改已存在的策略。可以使用以下示例定义新策略：

```yaml
apiVersion: opensearch.org/v1
kind: OpensearchSnapshotPolicy
metadata:
  name: sample-policy
  namespace: default
spec:
  policyName: sample-policy
  enabled: true
  description: Daily snapshot policy with weekly retention
  opensearchCluster:
    name: my-first-cluster
  creation:
    schedule:
      cron:
        expression: "0 0 * * *"
        timezone: "UTC"
    timeLimit: "1h"
  deletion:
    schedule:
      cron:
        expression: "0 1 * * *"
        timezone: "UTC"
    timeLimit: "30m"
    deleteCondition:
      maxAge: "7d"
      maxCount: 10
      minCount: 3
  snapshotConfig:
    repository: sample-repository
    indices: "*"
    includeGlobalState: true
    ignoreUnavailable: false
    partial: false
    dateFormat: "yyyy-MM-dd-HH-mm"
    dateFormatTimezone: "UTC"
    metadata:
      createdBy: "sample-operator"
```
{% include copy.html %}

请注意以下注意事项：

- `OpensearchSnapshotPolicy` 必须在目标 OpenSearch 集群所在的命名空间中创建。
- `policyName` 是可选的。如果未提供，操作器会使用 `metadata.name`。
- `repository` 字段必须引用 OpenSearch 集群中配置的现有快照仓库。有关配置快照仓库的信息，请参阅[配置快照仓库]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-opensearch-config/#配置快照仓库)。
{: .note}
