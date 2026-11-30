---
layout: default
title: 集群操作
parent: OpenSearch Kubernetes 操作器
grand_parent: 安装 OpenSearch
nav_order: 50
---

# 集群操作

操作器在集群生命周期中自动执行常见的管理任务，包括故障恢复、滚动升级、配置更改和卷扩展。

## 集群恢复

操作器会自动处理常见的故障场景并重启崩溃的 Pod。通常，操作器会逐个重启 Pod 以维持仲裁和集群稳定性。

如果操作器同时检测到某个节点池的多个 Pod 崩溃或丢失，它会切换到特殊的恢复模式，同时启动所有 Pod 并允许集群形成新的仲裁。这种并行恢复模式是实验性的，仅适用于基于 PVC 的存储，因为它使用现有 PVC 的数量来确定丢失 Pod 的数量。

恢复是通过临时更改每个节点池底层的 `StatefulSet` 并将 `podManagementPolicy` 设置为 `Parallel` 来完成的。如果遇到问题，请通过重新部署操作器并在 `values.yaml` 中添加 `manager.parallelRecoveryEnabled: false` 来禁用并行恢复。通过在操作器项目中创建 GitHub issue 来报告任何问题。

如果删除集群但保留 PVC，然后重新安装集群，恢复模式也会激活。

如果每个节点池都使用 `emptyDir` 存储，操作器会在以下故障场景中启动恢复：

1. 超过半数的集群管理器节点丢失或崩溃，导致仲裁中断。
2. 所有数据节点丢失或崩溃，没有数据节点可用。

因为 `emptyDir` 存储是临时的，当 Pod 被删除时数据会丢失且无法恢复。操作器在这种情况下会删除并重新创建整个 OpenSearch 集群。

## 滚动升级

操作器支持自动滚动版本升级。要升级，请更改集群 `spec` 中的 `general.version` 并重新应用：

```yaml
spec:
  general:
    version: 3.0.0
```
{% include copy.html %}

然后操作器执行滚动升级，逐个重启节点，并在每个节点后等待集群稳定并达到绿色状态。根据节点数量和存储的数据大小，这可能需要一些时间。

不支持降级和跨越多个主版本的升级，因为它们会使 OpenSearch 集群处于不受支持的状态。如果对数据节点使用 `emptyDir` 存储，请将 `general.drainDataNodes` 设置为 `true` 以避免数据丢失。

## 配置更改

如果在已安装的集群上更改 OpenSearch 配置，操作器会检测到它并对所有集群节点执行滚动重启以应用新配置。有关添加 OpenSearch 配置的更多信息，请参阅[配置 opensearch.yml]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-opensearch-config/#配置-opensearchyml)。这同样适用于节点池特定的配置，如 `resources`、`annotations` 或 `labels`。

## 卷扩展

如果底层存储支持在线卷扩展，操作器可以为您编排该操作。

要增加磁盘卷大小，请将节点池的 `diskSize` 设置为所需值并重新应用集群 `spec` YAML。此操作没有停机时间，集群保持运行。

增加磁盘大小时请注意以下事项：

- 这仅适用于基于 PVC 的持久化。
- 在扩展集群磁盘之前，备份卷和数据，以便在发生故障时可以通过从备份恢复。
- 在应用新的 `diskSize` 之前，确保集群存储类具有 `allowVolumeExpansion: true`。有关详细信息，请参阅 [Kubernetes 存储类](https://kubernetes.io/docs/concepts/storage/storage-classes/)。
- 验证存储类配置后，将具有新 `diskSize` 值的集群 YAML 应用于所有节点池或单个节点池。
- 不要在卷扩展的同时对集群应用任何其他更改。
- 确保大小单位一致。例如，如果 `diskSize` 是 `30G`，则使用 `G` 进行扩展（如 `50G`）。在扩展期间不要在 `G` 和 `Gi` 之间切换。

要将 `diskSize` 单位从 `G` 更改为 `Gi` 或反向，首先备份数据并计算正确的转换，以便底层卷大小保持不变。然后重新应用集群 YAML。这确保使用 `VolumeClaimTemplates` 中的正确值重新创建 `StatefulSet`。此操作没有停机时间。
{: .note}
