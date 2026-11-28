---
layout: default
title: 远程集群状态
nav_order: 5
parent: 远程支持存储
grand_parent: 可用性和恢复
---

# 远程集群状态

2.10 版本引入
{: .label .label-purple }

远程支持存储的_远程集群状态_功能可防止因集群内大多数集群管理器节点永久丢失而导致的任何集群状态元数据丢失。

_集群状态_是一个内部数据结构，包含集群的元数据，包括以下内容：
- 索引设置
- 索引映射
- 集群中分片的活动副本
- 集群级别设置
- 数据流
- 模板

集群状态元数据由选举的集群管理器节点管理，对于集群正常运行至关重要。当集群永久丢失大多数集群管理器节点时，集群可能会遭遇数据丢失，因为最新的集群状态元数据可能不在幸存的集群管理器节点中。将集群中所有集群管理器节点的状态持久化到远程支持存储可提供更好的持久性。

启用远程集群状态功能后，集群元数据将发布到集群中配置的远程仓库。
灾难恢复后启动任何新的集群管理器节点时，这些节点将使用存储在远程仓库中的最新元数据自动引导。
从最新存储的元数据自动恢复元数据后，如果数据节点在索引数据中保持不变，则丢失的元数据将自动恢复。但是，如果数据节点已被替换，则可以通过调用[远程存储文档]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/remote-store/index/)中描述的 `_remotestore/_restore` API 来恢复索引数据。

## 配置远程集群状态

远程集群状态设置可以在引导集群时启用。启用远程集群状态后，可以通过更新设置并执行所有节点的滚动重启来禁用它。

要为给定集群启用远程集群状态，请将以下集群级别和仓库设置添加到集群的 `opensearch.yml` 文件中：

```yml
# 启用远程集群状态集群设置
cluster.remote_store.state.enabled: true

# 远程集群状态仓库设置
node.attr.remote_store.state.repository: my-remote-state-repo
node.attr.remote_store.repository.my-remote-state-repo.type: s3
node.attr.remote_store.repository.my-remote-state-repo.settings.bucket: <Bucket Name 3>
node.attr.remote_store.repository.my-remote-state-repo.settings.base_path: <Bucket Base Path 3>
node.attr.remote_store.repository.my-remote-state-repo.settings.region: <Bucket region>
```
{% include copy-curl.html %}

除了必需的静态设置外，你还可以根据集群的要求配置以下动态设置：

设置 | 默认值 | 描述
:--- | :--- | :---
`cluster.remote_store.state.index_metadata.upload_timeout` | 20s | 等待索引元数据上传完成的时间量。请注意，不同索引的索引元数据是并行上传的。
`cluster.remote_store.state.global_metadata.upload_timeout` | 20s | 等待全局元数据上传完成的时间量。全局元数据包含全局适用的元数据，如模板、集群设置、数据流元数据和仓库元数据。
`cluster.remote_store.state.metadata_manifest.upload_timeout` | 20s | 等待清单文件上传完成的时间量。清单文件包含为单个集群状态上传的每个文件的详细信息，包括索引元数据文件和全局元数据文件。


## 限制

远程集群状态功能有以下限制：
- 启用远程集群状态时无法运行不安全的引导脚本。当大多数集群管理器节点丢失且集群宕机时，用户需要替换任何剩余的集群管理器节点并重新播种节点以引导新集群。
- 在首先配置远程支持存储之前，无法启用远程集群状态。
