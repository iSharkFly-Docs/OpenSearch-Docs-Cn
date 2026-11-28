---
layout: default
title: 摘要报告
nav_order: 40
parent: 指标
---

# 摘要报告

在每次运行结束时，OpenSearch Benchmark 会根据工作负载中定义的指标键显示摘要报告。本页详细介绍了摘要报告的每一行及其关联的指标键。

## 主分片的累计索引时间

**对应指标键**：`indexing_total_time`

Index Stats API 报告的用于索引的累计时间。请注意，这不是挂钟时间，例如，如果 M 个索引线程运行了 N 分钟，则报告 M * N 分钟，而不是 N 分钟。

## 跨主分片的累计索引时间

**对应指标键：** `indexing_total_time`（属性：`per-shard`）

Index Stats API 报告的跨主分片用于索引的最小、中位数和最大累计时间。

## 主分片的累计索引节流时间

**对应指标键：** `indexing_throttle_time`

Index Stats API 报告的索引被节流的累计时间。请注意，这不是挂钟时间，例如，如果 M 个索引线程运行了 N 分钟，则报告 M * N 分钟，而不是 N 分钟。


## 跨主分片的累计索引节流时间

**对应指标键：** `indexing_throttle_time`（属性：`per-shard`）

Index Stats API 报告的跨主分片索引被节流的最小、中位数和最大累计时间。


## 主分片的累计合并时间

**对应指标键：** `merges_total_time`

Index Stats API 报告的主分片合并的累计运行时间。请注意，这不是挂钟时间。

## 主分片的累计合并次数

**对应指标键：** `merges_total_count`

Index Stats API 在 `_all/primaries` 下报告的主分片合并的累计次数。


## 跨主分片的累计合并时间

**对应指标键：** `merges_total_time`（属性：`per-shard`）

Index Stats API 报告的跨主分片合并的最小、中位数和最大累计时间。


## 主分片的累计刷新时间

**对应指标键**：`refresh_total_time`

Index Stats API 报告的主分片索引刷新使用的累计时间。请注意，这不是挂钟时间。

## 主分片的累计刷新次数

**对应指标键：** `refresh_total_count`

Index Stats API 在 `_all/primaries` 下报告的主分片刷新的累计次数。

## 跨主分片的累计刷新时间

**对应指标键：** `refresh_total_time`（属性：`per-shard`）

Index Stats API 报告的跨主分片索引刷新的最小、中位数和最大累计时间。

## 主分片的累计 flush 时间

**对应指标键：** `flush_total_time`

Index Stats API 报告的主分片索引 flush 使用的累计时间。请注意，这不是挂钟时间。

## 主分片的累计 flush 次数

**对应指标键**：`flush_total_count`

Index Stats API 在 `_all/primaries` 下报告的主分片 flush 的累计次数。


## 跨主分片的累计 flush 时间

**对应指标键：** `flush_total_time`（属性：`per-shard`）

Index Stats API 报告的跨主分片索引 flush 的最小、中位数和最大时间。

## 主分片的累计合并节流时间

**对应指标键：** `merges_total_throttled_time`

Index Stats API 报告的合并被节流的累计时间。请注意，这不是挂钟时间。

## 跨主分片的累计合并节流时间

对应指标键：`merges_total_throttled_time`（属性：`per-shard`）

Index Stats API 报告的跨主分片合并被节流的最小、中位数和最大累计时间。

## ML 处理时间

对应指标键：`ml_processing_time`

机器学习（ML）作业处理单个桶所花费的最小、平均、中位数和最大时间（以毫秒为单位）。


## 总年轻代 GC 时间

**对应指标键**：`node_total_young_gen_gc_time`

Node Stats API 报告的整个集群中年轻代（gen）垃圾收集器（GC）的总运行时间。

## 总年轻代 GC 次数

**对应指标键：** `node_total_young_gen_gc_count`

Node Stats API 报告的整个集群中年轻代 GC 的总次数。


## 总老年代 GC 时间

**对应指标键：** `node_total_old_gen_gc_time`

Node Stats API 报告的整个集群中老年代 GC 的总运行时间。

## 总老年代 GC 次数

**对应指标键：** `node_total_old_gen_gc_count`

Node Stats API 报告的整个集群中老年代 GC 的总次数。

## 总 ZGC 周期 GC 时间

**对应指标键**：`node_total_zgc_cycles_gc_count`

Node Stats API 报告的整个集群中 Z 垃圾收集器（ZGC）执行的垃圾收集总次数。

## 总 ZGC 暂停 GC 时间

**对应指标键**：`node_total_zgc_pauses_gc_time`

Node Stats API 报告的整个集群中 ZGC 在 stop-the-world 暂停中花费的总时间。


## 总 ZGC 暂停 GC 次数

**对应指标键**：`node_total_zgc_pauses_gc_count`

Node Stats API 报告的整个集群中 ZGC 执行的 stop-the-world 暂停总次数。


## 存储大小

**对应指标键**：`store_size_in_bytes`

Index Stats API 报告的索引大小（以字节为单位，不包括事务日志）。

## 事务日志大小

**对应指标键**：`translog_size_in_bytes`

Index Stats API 报告的事务日志大小（以字节为单位）。

## X 使用的堆内存

**对应指标键**：`segments_*_in_bytes`

Index Stats API 报告的相应项目使用的字节数。该项目可以是以下任何一项：

- Doc values
- Terms
- Norms
- Points
- Stored fields


## 段数

**对应指标键**：`segments_count`

Index Stats API 报告的段总数。


## 总摄取管道计数

**对应指标键**：`ingest_pipeline_cluster_count`

在测试期间，集群内所有节点摄取的文档总数。

## 总摄取管道时间

**对应指标键**：`ingest_pipeline_cluster_time`

在测试期间，集群内所有节点预处理摄取文档所花费的总时间（以毫秒为单位）。


## 总摄取管道失败数

**对应指标键**：`ingest_pipeline_cluster_failed`

在测试期间，集群内所有节点失败的摄取操作总数。


## 吞吐量

**对应指标键**：`throughput`

报告每个任务的最小、平均、中位数和最大吞吐量。

OpenSearch 在特定时间段内每秒可以执行的操作数。报告包括每个任务的最小、平均、中位数和最大吞吐量。


## 延迟

**对应指标键**：`latency`

从提交请求到接收完整响应之间的时间段。它包括请求在被 OpenSearch 处理之前等待的等待时间。OpenSearch 为每个任务报告多个百分位数。显示哪些百分位数取决于 OpenSearch 在延迟期间可以捕获多少请求。


## 服务时间

**对应指标键**：`service_time`

从发送请求到接收相应响应之间的时间段。它不包括等待时间。虽然许多负载测试工具将此指标称为_延迟_，但它们并不相同。OpenSearch 为每个任务报告多个百分位数。显示哪些百分位数取决于 OpenSearch 在延迟期间可以捕获多少请求。



## 处理时间

只有当 OpenSearch Benchmark 配置文件中的设置 `output.processingtime` 设置为 `true` 时才会报告处理时间。
{: note.}

**对应指标键**：`processing_time`


从请求处理开始到检索完整响应之间的时间段。与 `service_time` 不同，此指标包括 OpenSearch 客户端端的处理开销。`service_time` 和 `processing_time` 之间的差异越大，客户端的开销就越高。根据你的处理目标，这可能指向需要调查的潜在客户端瓶颈。


## 错误率

对应指标键：`service_time`。每个 `service_time` 记录都有一个 `meta.success` 标志。

错误响应相对于总响应数的比率。Python OpenSearch 客户端抛出的任何异常都被视为错误，例如 HTTP 响应代码 4xx、5xx 或网络错误（网络不可达）。你可以通过检查 OpenSearch 和 OpenSearch Benchmark 日志并重新运行基准测试来调查根本原因。


## 磁盘使用量

**对应指标键**：`disk_usage_total`
**指标元数据**：`index` 和 `field`

单个字段在磁盘上使用的总字节数。即使总数为 `0`，也会为 Disk Usage API 返回的每个字段记录。
