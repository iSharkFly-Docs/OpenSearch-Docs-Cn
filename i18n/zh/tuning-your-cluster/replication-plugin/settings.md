---
layout: default
title: 复制设置
nav_order: 40
parent: 跨集群复制
redirect_from:
  - /replication-plugin/settings/
---

# 复制设置

复制插件向标准 OpenSearch 集群设置添加了几个设置。
这些设置是动态的，因此你可以在不重启集群的情况下更改插件的默认行为。要了解有关静态和动态设置的更多信息，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

你可以将设置标记为 `persistent` 或 `transient`。

例如，要更新跟随者集群轮询领导者集群以获取更新的频率：

```json
PUT _cluster/settings
{
  "persistent": {
    "plugins.replication.follower.metadata_sync_interval": "30s"
  }
}
```

这些设置管理远程恢复消耗的资源。我们不建议更改这些设置；默认值应该适用于大多数用例。

设置 | 默认值 | 描述
:--- | :--- | :---
`plugins.replication.follower.index.recovery.chunk_size` | 10 MB | 跟随者集群在文件传输期间请求的块大小。将块大小指定为值和单位，例如 10 MB、5 KB。请参阅[支持的单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。
`plugins.replication.follower.index.recovery.max_concurrent_file_chunks` | 4 | 每次恢复可以并行发送的文件块请求数。
`plugins.replication.follower.index.ops_batch_size` | 50000 | 在复制的同步阶段一次可以获取的操作数。
`plugins.replication.follower.concurrent_readers_per_shard` | 2 | 在复制的同步阶段每个分片从跟随者集群发出的并发请求数。
`plugins.replication.autofollow.fetch_poll_interval` | 30s | 自动跟随任务轮询领导者集群以获取新匹配索引的频率。
`plugins.replication.follower.metadata_sync_interval` | 60s | 跟随者集群轮询领导者集群以获取更新的索引元数据的频率。
`plugins.replication.translog.retention_lease.pruning.enabled` | true | 如果启用，则根据领导者索引上的保留租约修剪 translog。
`plugins.replication.translog.retention_size` | 512 MB | 控制领导者索引上 translog 的大小。
