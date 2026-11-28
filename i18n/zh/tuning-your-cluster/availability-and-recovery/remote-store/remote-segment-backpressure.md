---
layout: default
title: 远程段背压
nav_order: 10
parent: 远程支持存储
grand_parent: 可用性和恢复
---

# 远程段背压

2.10 版本引入
{: .label .label-purple }

远程段背压是一种分片级别的拒绝机制，当远程段存储落后于主分片上的本地已提交段时，动态拒绝索引请求。通过远程段背压，你可以防止远程存储和本地主存储之间的延迟。这种延迟可能是由于远程存储交互缓慢或失败、远程存储限流、长时间垃圾收集暂停或高 CPU 利用率造成的。

## 阈值

如果违反以下任何阈值，则激活远程段背压：

- **连续失败**：如果有 _N_ 次或更多连续失败，则激活背压。_N_ 的值可在 `remote_store.segment.pressure.consecutive_failures.limit` 中配置。
- **字节延迟**：字节延迟是通过将存在于本地已提交段中但不在远程存储中的所有文件的大小相加来计算的。如果字节延迟大于 _K_ 乘以每次刷新后上传的文件大小（字节）的移动平均值，则激活背压。方差因子 _K_ 可在 `remote_store.segment.pressure.bytes_lag.variance_factor` 中配置。移动窗口大小可通过 `remote_store.moving_average_window_size` 设置配置。
- **时间延迟**：时间延迟是通过比较最近的本地刷新和最近的远程存储段上传的时间戳来计算的。如果时间延迟大于 _K_ 乘以每次刷新后上传新段和元数据文件所需时间的移动平均值，则激活背压。方差因子 _K_ 可通过 `remote_store.segment.pressure.time_lag.variance_factor` 设置配置。移动窗口大小可通过 `remote_store.moving_average_window_size` 设置配置。

## 处理段合并

在每次段合并时，都会启动相应的刷新。因为此刷新有新的合并段，字节延迟会立即飙升。为了补偿这种飙升，仅当远程存储落后于本地主存储超过一次刷新时，才评估字节延迟和时间延迟。但是，由连续失败引起的背压会激活，无论刷新延迟如何（远程存储落后于本地存储的刷新次数）。

## 远程段背压设置

远程段背压向标准 OpenSearch 集群设置添加了几个设置。这些设置是动态的，因此你可以在不重启集群的情况下更改默认的背压行为。

下表列出了用于激活背压的设置。有关阈值计算，请参阅[阈值](#阈值)。

|设置	|数据类型	|描述	|
|:---	|:---	|:---	|
|`remote_store.segment.pressure.enabled`	|布尔值 | 启用远程段背压。默认值为 `true`。 |
|`remote_store.segment.pressure.consecutive_failures.limit`	|整数 | 激活远程段背压的最小连续失败次数。默认值为 `5`。	|
|`remote_store.segment.pressure.bytes_lag.variance_factor`	|浮点数 | 与移动平均值一起用于计算激活远程段背压的动态字节延迟阈值的方差因子。默认值为 `10`。	|
|`remote_store.segment.pressure.time_lag.variance_factor`	|浮点数 |与移动平均值一起用于计算激活远程段背压的动态时间延迟阈值的方差因子。默认值为 `10`。	|

下表列出了用于统计信息的设置。

|设置	|数据类型	|描述	|
|:---	|:---	|:---	|
| `remote_store.moving_average_window_size` | 整数 | 用于计算通过[远程存储统计 API]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/remote-store/remote-store-stats-api/) 公开的滚动统计值的移动平均窗口大小。默认值为 `20`。最小强制值为 `5`。 |
