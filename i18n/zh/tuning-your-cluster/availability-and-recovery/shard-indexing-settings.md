---
layout: default
title: 设置
parent: 分片索引背压
nav_order: 50
grand_parent: 可用性和恢复
redirect_from: 
  - /opensearch/shard-indexing-settings/
---

# 设置

分片索引背压向标准 OpenSearch 集群设置添加了几个设置。它们是动态的，因此你可以在不重启集群的情况下更改此功能的默认行为。

## 高级控制

高级控制允许你打开或关闭分片索引背压功能。

设置 | 默认值 | 描述
:--- | :--- | :---
`shard_indexing_pressure.enabled` | False | 更改为 `true` 以启用分片索引背压。
`shard_indexing_pressure.enforced` | False | 以影子模式或强制模式运行分片索引背压。在影子模式下（值设置为 `false`），分片索引背压跟踪所有粒度级别的指标，但实际上不会拒绝任何索引请求。在强制模式下（值设置为 `true`），分片索引背压会拒绝任何可能导致性能下降的集群请求。

## 节点级别限制

节点级别限制允许你控制节点上的内存使用。

设置 | 默认值 | 描述
:--- | :--- | :---
`shard_indexing_pressure.primary_parameter.node.soft_limit` | 70% | 定义作为节点压力软指标的节点级别内存阈值的百分比。

## 分片级别限制

分片级别限制允许你控制分片上的内存使用。

设置 | 默认值 | 描述
:--- | :--- | :---
`shard_indexing_pressure.primary_parameter.shard.min_limit` | 0.001d | 指定任何角色（协调器、主分片或副本）中新分片的最小分配配额。分片索引背压根据分片的流量情况增加或减少此分配的配额。
`shard_indexing_pressure.operating_factor.lower` | 75% | 指定分片分配内存配额的下限占用率。如果分片的总内存使用低于此限制，分片索引背压会减少该分片当前分配的内存。
`shard_indexing_pressure.operating_factor.optimal` | 85% | 指定分片分配内存配额的最佳占用率。如果分片的总内存使用处于此级别，分片索引背压不会更改该分片当前分配的内存。
`shard_indexing_pressure.operating_factor.upper` | 95% | 指定分片分配内存配额的上限占用率。如果分片的总内存使用超过此限制，分片索引背压会增加该分片当前分配的内存。

## 性能下降因素

性能下降因素允许你控制分片的动态性能阈值。

设置 | 默认值 | 描述
:--- | :--- | :---
`shard_indexing_pressure.secondary_parameter.throughput.request_size_window` | 2,000 | 分片上采样窗口大小中的请求数。分片索引背压将请求的整体性能与采样窗口中的请求进行比较，以检测任何性能下降。
`shard_indexing_pressure.secondary_parameter.throughput.degradation_factor` | 5x | 请求每单位字节的降级因子。此参数确定任何延迟峰值的阈值。默认值为 5x，这意味着如果延迟在历史视图中飙升 5 倍，分片索引背压会将其标记为性能下降。
`shard_indexing_pressure.secondary_parameter.successful_request.elapsed_timeout` | 300000 ms | 请求在集群中等待的时间量。此参数有助于识别任何卡住的请求场景。
`shard_indexing_pressure.secondary_parameter.successful_request.max_outstanding_requests` | 100 | 集群中待处理请求的最大数量。
