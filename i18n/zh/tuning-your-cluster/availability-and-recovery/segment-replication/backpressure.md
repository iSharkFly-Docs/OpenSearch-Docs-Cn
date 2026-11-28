---
layout: default
title: 段复制背压
nav_order: 75
parent: 段复制
has_children: false
grand_parent: 可用性和恢复
---

# 段复制背压

段复制背压是一种分片级别的拒绝机制，当集群中的副本分片落后于主分片时，动态拒绝索引请求。使用段复制背压，当复制组中过时分片的百分比超过 `segrep.pressure.replica.stale.limit`（默认为 50%）时，索引请求将被拒绝。如果副本落后于主分片的检查点数量超过 `segrep.pressure.checkpoint.limit` 设置，并且其当前复制延迟大于定义的 `segrep.pressure.time.limit` 字段，则该副本被视为过时。

还会监控副本分片以确定分片是否卡住或长时间延迟。当副本分片卡住或延迟超过 `segrep.pressure.time.limit` 字段定义的时间量的两倍时，这些分片将被移除并替换为新的副本分片。

## 请求字段

段复制背压默认禁用。要启用它，请将 `segrep.pressure.enabled` 设置为 `true`。你可以使用[集群设置]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-settings/) API 端点更新以下动态集群设置。

字段 | 数据类型 | 描述
:--- | :--- | :---
`segrep.pressure.enabled ` | 布尔值 | 启用段复制背压机制。默认值为 `false`。
`segrep.pressure.time.limit` | 时间单位 | 副本分片从主分片复制的最大时间量。一旦 `segrep.pressure.time.limit` 与 `segrep.pressure.checkpoint.limit` 一起被突破，段复制背压机制就会启动。默认值为 `5 分钟`。
`segrep.pressure.checkpoint.limit` | 整数 | 副本分片从主分片复制时可以落后的最大索引检查点数量。一旦 `segrep.pressure.checkpoint.limit` 与 `segrep.pressure.time.limit` 一起被突破，段复制背压机制就会启动。默认值为 `4` 个检查点。
`segrep.pressure.replica.stale.limit ` | 浮点数 | 复制组中可以存在的最大过时副本分片数量。一旦 `segrep.pressure.replica.stale.limit` 被突破，段复制背压机制就会启动。默认值为 `.5`，即复制组的 50%。

## 路径和 HTTP 方法

你可以使用段复制 API 端点检索段复制背压指标，如下所示：

```bash
GET _cat/segment_replication
```
{% include copy-curl.html %}

#### 示例响应

```json
shardId       target_node    target_host   checkpoints_behind bytes_behind   current_lag   last_completed_lag   rejected_requests
[index-1][0]     runTask-1    127.0.0.1              0              0b           0s              7ms                    0
```

在启动段复制背压时会考虑 `checkpoints_behind` 和 `current_lag` 指标。它们分别与 `segrep.pressure.checkpoint.limit` 和 `segrep.pressure.time.limit` 进行比较。
